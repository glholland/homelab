# US Law, Plainly

Kustomize deployment of US Law, Plainly ([glholland/us-legislation-for-laypeople](https://github.com/glholland/us-legislation-for-laypeople), private) on the OKD cluster: plain-language answers about the US Code and summaries of bills in Congress, with Milvus as the vector DB. Adapted from that repo's generic `deploy/kubernetes/` example. The OKD-specific parts (Route, SCC, storage, secrets) live only here.

Synced by the `uslaw-plainly` Argo app (`kubernetes/argocd/applications/uslaw-plainly.yaml`), manual sync for now.

Live at https://uslaw.garrettholland.com (LAN only, external-dns to Pi-hole).

## What runs

| Pod | Image | SCC | Volume (`truenas-nfs-retain`) |
|---|---|---|---|
| `uslaw-plainly` (Deployment, 1 replica, `Recreate`) | `harbor.lab.garrettholland.com/library/uslaw-plainly:<sha>` | `restricted-v2` | `uslaw-data` 20Gi: SQLite, USLM XML, saved settings/summaries |
| `milvus-0` | `milvusdb/milvus:v3.0.8` standalone | `nonroot-v2` (uid 999) | 20Gi |
| `etcd-0` | `quay.io/coreos/etcd:v3.5.25` (Milvus's own, not the cluster's) | `restricted-v2` | 2Gi |
| `minio-0` | `milvusdb/minio:RELEASE.2024-12-18T13-15-44Z` | `restricted-v2` | 20Gi |

## Image

Built by Tekton PAC from the app repo's `.tekton/build-and-push.yaml` on every push to `main` (paths `app/**`, `Dockerfile`, `requirements.txt`), pushed as `library/uslaw-plainly:<commit sha>`. PRs get a build-only run (`build-test.yaml`). The PAC `Repository` CR is `kubernetes/tekton/components/pipelines-as-code/repository-uslaw-plainly.yaml`.

To roll out a build, bump `newTag` in `kustomization.yaml` to the commit SHA and sync.

## First deploy

1. GSM secrets (project `home-26300`). `congress_api_key` already exists.
   ```bash
   gcloud secrets create uslaw-admin-token --replication-policy=automatic
   openssl rand -hex 24 | gcloud secrets versions add uslaw-admin-token --data-file=-
   gcloud secrets create uslaw-minio-root-password --replication-policy=automatic
   openssl rand -hex 24 | gcloud secrets versions add uslaw-minio-root-password --data-file=-
   ```
2. Install the PAC GitHub App on `glholland/us-legislation-for-laypeople` (github.com/settings/installations > the PAC app > Repository access), then create the new `Repository` (Tekton isn't an Argo app yet; applying just this file skips the AVP-templated secrets in that component):
   ```bash
   oc apply -f kubernetes/tekton/components/pipelines-as-code/repository-uslaw-plainly.yaml
   ```
3. Merge something to the app repo's `main` that touches `app/**` or `Dockerfile` (or re-run with `/retest` on a PR), wait for the push run, and put its SHA in `newTag`.
   ```bash
   tkn pipelinerun list -n tekton-ci
   ```
4. Merge this, let `root` pick up the new Application, review the diff in Argo (`kustomize build . | argocd-vault-plugin generate -`), and sync by hand. The `gitops-operator` app has to sync first so the controller gets the new RBAC (configmaps, PVCs, statefulsets, networkpolicies, rolebindings, `bind` on `nonroot-v2`).
5. Check:
   ```bash
   oc -n uslaw-plainly get pods,pvc
   curl -s https://uslaw.garrettholland.com/readyz
   ```
6. Open the Setup tab, enter the admin token (`gcloud secrets versions access latest --secret=uslaw-admin-token`), and pick the AI provider. The US Code titles in `AUTO_INGEST_TITLES` start indexing on first boot; progress is on the Setup tab.

## Notes

- **Storage is NFS for now.** The cluster has no block storage class (Rook/Ceph isn't installed), so all four volumes are on `truenas-nfs-retain`. etcd and SQLite would rather have block storage; vectors and US Code text rebuild from public sources, but snapshot the `uslaw-data` dataset on TrueNAS for the saved settings and bill summaries. Volumes are `Retain`, so deleting PVCs leaves the data on TrueNAS. Changing a StatefulSet's storage class later means deleting the StatefulSet and its PVCs and re-syncing.

- **One replica only.** SQLite has a single writer and the bill-sync/index threads run in-process.
- **Milvus runs as uid 999** through `nonroot-v2` on its own `milvus` ServiceAccount (`rbac.yaml`). Its image keeps `/milvus/configs` and `/milvus/lib` at mode 754, so restricted-v2's random uid can't read them. That's narrower than `anyuid`: still non-root, caps dropped.
- **No Attu.** The bundled Milvus has no login, so `networkpolicy.yaml` keeps Milvus, etcd and MinIO reachable only from inside the namespace. For a look: `oc -n uslaw-plainly port-forward svc/milvus 9091` then http://localhost:9091/webui.
- **Streaming.** The Ingress raises the router timeout to 10m; the default 30s cuts off answers while the model thinks.
- **AI provider.** Set on the Setup tab and saved in `/data`. LM Studio on the LAN: `openai_compatible`, `http://<pc ip>:1234/v1`, with "serve on local network" on. In-cluster ollama (`http://ollama.ollama.svc:11434/v1`) once its GPU node is back.
- **Backups.** Vectors and US Code text rebuild from public sources (re-index). What can't be rebuilt is in `uslaw-data`: saved AI settings and bill summaries. Snapshot that PVC, or add a `sqlite3 .backup` CronJob, if the summaries start to matter.
- **Hostname.** `uslaw.garrettholland.com` on the default router like `armory`. To move it to `*.lab.garrettholland.com` instead, add the `type: lab` label (see the lab IngressController in `okd/config`).

## Files

| File | Contents |
|---|---|
| `kustomization.yaml` | Resource list, namespace, image tag |
| `namespace.yaml` | `uslaw-plainly` |
| `rbac.yaml` | `milvus` ServiceAccount + `nonroot-v2` RoleBinding |
| `secret.yaml` | AVP placeholders: Congress.gov key, admin token, MinIO credentials |
| `configmap.yaml` | Milvus URL/db, embeddings, titles to index, bill sync settings |
| `pvc.yaml` | `uslaw-data` 20Gi |
| `deployment.yaml` | App: readiness `/readyz`, liveness `/healthz`, read-only root fs |
| `service.yaml` | ClusterIP on 8000 |
| `milvus.yaml`, `etcd.yaml`, `minio.yaml` | Milvus standalone + its etcd and MinIO, StatefulSets with volumeClaimTemplates |
| `networkpolicy.yaml` | Same-namespace traffic + router to the app only |
| `certificate.yaml` | Let's Encrypt cert → `uslaw-plainly-tls` |
| `ingress.yaml` | Ingress → edge Route + external-dns, 10m timeout |
