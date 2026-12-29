# argo-apps

Argo CD configuration for the **martin** cluster (k3s). Every workload currently running in the
cluster is declared here, reverse-engineered from the live objects — the previous deployment
method was `kubectl apply` by hand (plus four Helm releases), so there was no prior source.

Every plain manifest in `apps/` was verified to produce a **zero-diff** server-side apply against
the live cluster at time of writing. Nothing here is aspirational; it is what is running.

## Layout

```
bootstrap/            Synced by `root`, which manages itself; applied by hand only on a new install
  projects.yaml       AppProjects (bootstrap / infra / media / projects / games)
  repositories.yaml   Chart repositories Argo CD must be told about (OCI)
  root.yaml           The app-of-apps root -> everything under bootstrap/, itself included
  apps/               media/games/minecraft/projects ApplicationSets, the infra group Application, static

apps/
  media/<app>/        Plain manifests — one Application generated per directory
  games/<app>/        Plain manifests — one Application generated per directory
  minecraft/<server>/ values.yaml for charts/minecraft, one Application per directory
  projects/<namespace>/<app>/
                      Plain manifests — namespace taken from the path
  infra/
    <app>.yaml        Hand-written Application (Helm chart + version + values)
    <app>/            Its Helm values (and any extra manifests)

charts/
  minecraft/          In-repo chart for one Minecraft server (see "Minecraft servers")

static/
  manifests/          Shared cluster resources no single app owns
    reference/        Verbatim `kubectl get -o yaml` dumps, NOT synced (kept for diffing)
```

### Adding an app

For **media**, **games** and **projects**, create a directory of manifests and push it. Nothing
else is needed. Each group is an ApplicationSet (`bootstrap/apps/<group>.yaml`) with a git
directory generator, so every directory matching its glob becomes an Application named after the
directory:

| ApplicationSet | Glob | Namespace |
|---|---|---|
| `media` | `apps/media/*` | `media` |
| `games` | `apps/games/*` | `games` |
| `minecraft` | `apps/minecraft/*` (values for `charts/minecraft`) | `games` |
| `projects` | `apps/projects/*/*` | the `<namespace>` path segment (`rebnz`, `russell`, `default`, `bushline`) |

A new projects namespace also needs adding to the `projects` AppProject's `destinations` and
to `static/manifests/namespaces.yaml`.

Directory names must be unique across all groups, because they become Application names.

Deleting a directory does **not** delete its Application (`applicationsSync: create-update`).
This is deliberate: a typo'd rename can't cascade-delete a workload and its PVCs. To retire an
app, remove its directory, then delete the Application by hand.

**infra** stays as hand-written Applications under `apps/infra/`, picked up by the `infra-apps`
Application (non-recursive, so it sees only the `<app>.yaml` files). Each infra app has its own chart, version and release name,
so there is nothing to generate.

## What is where

| Group | Namespace(s) | Apps |
|---|---|---|
| `apps/media` | `media` | plex, jellyfin, sonarr, radarr, prowlarr, nzbget, qbittorrent, overseerr, jellyseerr, tautulli, cleanuparr, storyteller, tdarr |
| `apps/games` | `games` | caleb-mc, vanilla-mc, divine-journey, mc-router |
| `apps/minecraft` | `games` | craft |
| `apps/projects/<ns>` | `rebnz`, `russell`, `default`, `bushline` | docuseal, domainmod, grafana, uptime-kuma, pingvin-share, stirling-pdf, tailscale, falderia, mcp-servers, ghost, bushline |
| `apps/infra` | various | cert-manager, gpu-operator, ingress-nginx, traefik, keel, sealed-secrets, nextcloud, democratic-csi ×2, cloudflared, kubeslop, kube-prometheus-stack |

`tdarr` is one Application covering the `tdarr` and `tdarr-node` StatefulSets, the two
pause/unpause CronJobs, and the `tdarr-scaler` ServiceAccount/Role/RoleBinding they use.

## Minecraft servers

New servers are a `values.yaml` in `apps/minecraft/<name>/`, rendered by `charts/minecraft` (an
`itzg/minecraft-server` StatefulSet). Copy `apps/minecraft/craft/` and edit it. The chart's
`values.yaml` documents every option. Each server gets:

- **Routing by hostname.** `hostname` annotates the Service for **mc-router**
  (`apps/games/mc-router`), which holds the one public Minecraft port, 25565, on a LoadBalancer.
  No per-server NodePort or router port-forward. The older servers keep their NodePorts below.
- **Mods from git.** `curseforge.manifest` is the `manifest.json` from a CurseForge profile export
  (Export Profile in the CurseForge app), written as YAML, with file IDs pinning each mod. No
  published pack is needed. `curseforge.excludeMods` drops client-only mods, and `mods` adds jars by
  URL (GitHub releases). Changing either rolls the pod.
- **A file browser** at `files.hostname`, on the server's data. On first start it creates
  `admin` with a random password, printed once in its log:
  `kubectl --context martin -n games logs <name>-0 -c files | grep -i password`.
- **Backups** by `itzg/mc-backup`: daily tarballs on `app-data` (TrueNAS), 14 days kept. The
  world itself is on `local-path`, so the backups are what get it off the node.
- **Ports other than Minecraft** (`extraPorts`, such as Simple Voice Chat's UDP port) each get their
  own LoadBalancer Service, because mc-router only proxies the Minecraft protocol.

The RCON password, used by backups and graceful shutdown, is a SealedSecret in the values:

```sh
kubectl create secret generic <name>-rcon -n games \
  --from-literal=password="$(openssl rand -hex 24)" --dry-run=client -o yaml \
  | kubeseal --context martin --format yaml | grep -A1 encryptedData
```

Console: `kubectl --context martin -n games exec -it <name>-0 -c server -- rcon-cli`.

### craft

**craft.qinnovate.nz**: NeoForge 1.21.1, a Create-based pack, Simple Voice Chat and
[Language Enforcer](https://github.com/questionable-innovations/mc-language-enforcer). The mod's
speech judge runs as a sidecar on `127.0.0.1:7860` with one of the GTX 1080's time-sliced slots, so
the server is pinned to quentin. Voice chat is UDP 24454 on its own LoadBalancer.

Before the first sync:

1. Make the `mc-language-enforcer-sidecar` ghcr package public, or the judge sidecar can't pull.
2. Point DNS for `craft.qinnovate.nz` and `files-craft.qinnovate.nz` at the house.
3. Forward 25565/tcp and 24454/udp on the router to 192.168.1.251.

## Bushline

`apps/projects/bushline/bushline` serves the maps for [Bushline](https://github.com/Fallstop/Bushline):
`tiles` answers `/v1` and `topo` (Caddy) serves the vector packs under `/topo/`, behind one Ingress.
Both are pinned to quentin, whose SSD holds the files:

| Path on quentin | What | Size |
|---|---|---|
| `/mnt/k3s_appdata/bushline/tiles` | tile store (releases, objects, live alerts) | 304 GiB |
| `/mnt/k3s_appdata/bushline/topo-packs` | vector Topo packs and their JSON pointers | 4 GiB |

The DNS record must stay proxied by Cloudflare. Its requests always accept gzip; for a client that doesn't say,
Traefik unpacks the tiles itself and drops their length.

These are `hostPath` volumes, mounted read-only. The files are built on another machine and copied in over
SSH, and are not backed up here.

Bushline's CI publishes `ghcr.io/fallstop/bushline-tiles`, and keel rolls the Deployment when the tag
`main` changes. To go back, put a commit's tag (its first eight characters) in the manifest and sync.

## Helm

Apart from `cloudflared`, which is plain manifests, the `apps/infra` Applications consume **upstream charts directly** — nothing is forked or
vendored. Each uses Argo's two-source pattern: the chart from its own repo, plus this repo
mounted as `$values` so the values file stays editable here.

| App | Chart | Version | Notes |
|---|---|---|---|
| cert-manager | `charts.jetstack.io/cert-manager` | `v1.18.2` | Matches the live Helm release exactly |
| gpu-operator | `helm.ngc.nvidia.com/nvidia/gpu-operator` | `v25.3.4` | Matches the live release; see below |
| democratic-csi-app-data | `democratic-csi/democratic-csi` | `0.15.1` | Driver image is `latest` (pulled on every pod start) |
| democratic-csi-bulk-storage | `democratic-csi/democratic-csi` | `0.15.1` | See "bulk-storage StorageClass" below |
| ingress-nginx | `kubernetes.github.io/ingress-nginx` | `4.6.0` | **Migration** — was static manifests |
| traefik | `traefik.github.io/charts/traefik` | `42.4.1` | Replacing ingress-nginx; see below |
| keel | `charts.keel.sh/keel` | `1.2.3` | **Migration** — was a hand-rolled Deployment |
| sealed-secrets | `bitnami.github.io/sealed-secrets/sealed-secrets` | `2.22.0` | New install, in `kube-system`; see "Secrets" |
| nextcloud | `nextcloud.github.io/helm/nextcloud` | `9.4.5` | New install; see "Nextcloud" below |
| kubeslop | `ghcr.io/laspruca/charts/kubeslop` (OCI) | `0.3.0` | **Migration** — was plain manifests; see "kubeslop" below |
| kube-prometheus-stack | `prometheus-community.github.io/helm-charts/kube-prometheus-stack` | `94.5.0` | New install, in `monitoring`; see "Prometheus" below |

Charts from an OCI registry, such as kubeslop's, also need an entry in
`bootstrap/repositories.yaml`, and the registry address without a scheme in the project's
`sourceRepos`. Both are synced by `root`, so pushing them is enough.

`gpu-operator` sets `helm.releaseName: gpu-operator-1722298273` to preserve the generated names
of the node-feature-discovery sub-chart resources already in the cluster. Do not "tidy" this —
renaming the release renames those objects.

`gpu-operator` also syncs `apps/infra/gpu-operator/manifests/` as a third source, which holds
the `nvidia-device-plugin-config` ConfigMap (GPU time-slicing: the one GPU is advertised as 4
`nvidia.com/gpu` slots). `devicePlugin.config` in its values points at it. Its values also set
`validator.plugin: null`. Without that, chart v25.3.4 renders `plugin: null` into the ClusterPolicy,
which server-side apply rejects.

Chart 4.6.0 of ingress-nginx ships controller `v1.7.0`, i.e. the exact image already running, so
adopting it does not upgrade the controller.

`traefik` (v3.7.19) is taking over from ingress-nginx, which is retired upstream and will not be
patched for the nginx HTTP/2 bugs CVE-2026-123007 / CVE-2026-123633. Its ingress-nginx provider
serves the existing `ingressClassName: nginx` Ingresses and their `nginx.ingress.kubernetes.io/*`
annotations unchanged, so both controllers can run side by side. ingress-nginx stays deployed as
a fallback until Traefik has proven itself. Traefik's Service is the LoadBalancer on
192.168.1.251; the old hand-made ingress-nginx one is demoted to ClusterIP. The fallback steps
are in the comments of `apps/infra/traefik/values.yaml`.

### Nextcloud

`nextcloud` (Nextcloud 35.0.3) is served at **https://next.qinnovate.nz**. It is under
`apps/infra` only because that is where the Helm-based Applications live. The chart owns just the
Deployment, Service and Ingress; `apps/infra/nextcloud/manifests/` is synced as a third source
and holds everything stateful:

| What | Where | Storage |
|---|---|---|
| User files (`/var/www/html/data`) | PVC `nextcloud-data`, 2Ti | `bulk-storage` (TrueNAS NFS) |
| Code, config, apps (`/var/www/html`) | PVC `nextcloud-app`, 10Gi | `app-data` (TrueNAS NFS) |
| PostgreSQL 17 (`nextcloud-postgres`) | StatefulSet claim `data-nextcloud-postgres-0` | `local-path` (node disk) |
| Redis 8 (`nextcloud-redis`): file locks, cache, sessions | Deployment | none (disposable) |
| Collabora Online (`nextcloud-collabora`): document editing | Deployment (chart subchart) | none (stateless) |
| Nightly `pg_dump`, 14 days kept | PVC `nextcloud-db-backup`, 20Gi | `app-data` (TrueNAS NFS) |

The database is on local disk because PostgreSQL should not run on NFS; the 02:30 dump CronJob
is what gets it onto TrueNAS. Restore a dump with `pg_restore --clean --if-exists -d nextcloud`.

The admin, database, Redis, SMTP and Collabora admin-console credentials are the SealedSecrets
`nextcloud-admin`, `nextcloud-db`, `nextcloud-redis`, `nextcloud-smtp` and `nextcloud-collabora`. Mail goes out through Mailgun as
`nextcloud@mg.qinnovate.nz`.
The admin password is only used for the first install. Read it with:

```sh
kubectl --context martin get secret nextcloud-admin -n nextcloud \
  -o jsonpath='{.data.nextcloud-password}' | base64 -d
```

#### Nextcloud Office

Documents are edited with Collabora Online at **https://office.qinnovate.nz**, through the
Nextcloud Office (`richdocuments`) app. The app and its settings live in Nextcloud's database,
not in git; on a rebuild, set them again:

```bash
occ() { kubectl --context martin -n nextcloud exec deploy/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c "php occ $*"; }
occ app:install richdocuments
occ config:app:set richdocuments wopi_url --value=http://nextcloud-collabora:9980
occ config:app:set richdocuments public_wopi_url --value=https://office.qinnovate.nz
# Collabora's callbacks hairpin through the router, so that is the address Nextcloud sees.
occ config:app:set richdocuments wopi_allowlist --value=192.168.1.1
occ richdocuments:activate-config
```

Chart upgrades move Nextcloud itself: it only supports upgrading one major version at a time, so
do not skip chart versions that span more than one.

### Prometheus

`kube-prometheus-stack` runs Prometheus in `monitoring`, keeping metrics for **30 days, capped at
45GiB**, on a 50Gi `local-path` volume on k3s (Prometheus does not support NFS, so not TrueNAS).
It is pinned to k3s so the data never strands on quentin. It scrapes the nodes (node-exporter),
kube-state-metrics, the kubelets and cAdvisor (per-container CPU/memory), the API server and
CoreDNS. Grafana and Alertmanager are switched off.

There is no Ingress, because Prometheus has no sign-in. From inside the cluster (e.g. a Grafana
data source) it is `http://kube-prometheus-stack-prometheus.monitoring.svc:9090`; from a laptop:

```sh
kubectl --context martin -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090
```

It also scrapes the **GPUs** (NVIDIA's dcgm-exporter, which gpu-operator already runs on both GPU
nodes: utilisation, memory, temperature, power, and which pod is using the card) and **Traefik**
(requests, status codes and latency per entrypoint and backend service). Their ServiceMonitor and
PodMonitor are in `apps/infra/kube-prometheus-stack/manifests/`, synced as a third source, rather
than switched on in the traefik and gpu-operator charts. Those apps then don't depend on the
prometheus-operator CRDs. The traefik chart would refuse to render without them, breaking the
cluster entrypoint's Application. Don't also turn on the charts' own monitors, or everything is
scraped twice.

It picks up every ServiceMonitor, PodMonitor and PrometheusRule in any namespace, not only ones
labelled for the chart. To scrape a new app, give it a ServiceMonitor next to its manifests.

k3s builds the controller manager, scheduler and kube-proxy into its own binary with their metrics
on 127.0.0.1, and this cluster has no etcd, so those scrape jobs and their rules are disabled.

The metrics are not backed up: losing the k3s disk loses the history.

## Cloudflare tunnel

`cloudflared` is one pod holding one tunnel for every service published through Cloudflare. It dials
out, so these services need no port-forward, Ingress or certificate. The routes are not in git: the
tunnel is managed in the Cloudflare dashboard. To add a service, add a public hostname to the tunnel
there, with this as its service:

```
http://<service>.<namespace>.svc.cluster.local:<port>
```

Cloudflare creates the DNS record, and the running pod picks the route up without a sync. Everything
routed here is on the public internet, with only the service's own sign-in, or a Cloudflare Access
application, in front of it.

| Hostname | Service |
|---|---|
| `kubeslop.qinnovate.nz` | `http://kubeslop.kubeslop.svc.cluster.local:80` |

The tunnel's token is the SealedSecret `cloudflared-token`. To replace it, copy the token from the
dashboard and run this on a Mac, then sync and restart the pod:

```sh
pbpaste | grep -oE 'eyJ[A-Za-z0-9+/=_-]+' | head -1 | tr -d '\n' \
  | kubectl create secret generic cloudflared-token -n cloudflared \
    --from-file=token=/dev/stdin --dry-run=client -o yaml \
  | kubeseal --context martin --format yaml > apps/infra/cloudflared/token.sealed.yaml
```

### kubeslop

[kubeslop](https://github.com/LaSpruca/kubeslop) is served at **https://kubeslop.qinnovate.nz**,
behind **Cloudflare Access**. The Cloudflare Access extension checks the token Access adds to each
request, and kubeslop acts as that person in the cluster (impersonation, as `cf:<email>` and
`cf:<group>`), so the role bindings in `apps/infra/kubeslop/manifests/rbac.yaml` decide what each
person may do:

| Access group | Role | May |
|---|---|---|
| `admin` | `cluster-admin` | everything: edits, Secrets, shells |
| `cf-access` | `kubeslop-cf-viewer` | read every kind except Secrets; no edits, shells, attach, port-forwards |

Anyone Access lets through who is in neither group is refused by kubeslop. Groups come from the
token's `custom.groups` claim, so the identity provider must pass a `groups` claim through Access.
`cf-access` can still read ConfigMaps, pod logs and plain `env` values, so credentials must be in
Secrets, never in a plain `env` value or a ConfigMap, and must not be logged.

It is kubeslop's own chart with `apps/infra/kubeslop/values.yaml`. `signIn.host` must be the
tunnel's public hostname: the server refuses browsers that open it under any other name. The
`audience` there is the Access application's AUD tag; recreating that application changes it.
`kubeslop-cf-viewer` names its API groups one by one (`*` in the core group would include Secrets),
so a new CRD group isn't readable by `cf-access` until it is added there. Helm releases are stored
as Secrets, so only `admin` sees them.

**Moving from the old plain manifests**, once:

1. The OCI repository and the `infra` project's `sourceRepos` entry are synced by `root`; check it is
   Synced.
2. The chart labels the Deployment differently, and a Deployment's selector can't be changed, so
   the first sync fails on it unless it is replaced. Sync with **Replace** ticked (or
   `kubectl --context martin -n kubeslop delete deployment kubeslop` just before syncing). kubeslop
   is down for the few seconds the new pod takes to start.
3. Sync with **Prune** ticked: the ClusterRole and ClusterRoleBinding are now called
   `kubeslop-kubeslop`, and the old `kubeslop` ones go. The Service keeps its name, so the tunnel's
   route needs no change.

## Secrets

**No plaintext secrets are in this repo.** New secrets go in as SealedSecrets (below). The
older ones predate that: they already exist in the cluster and are left alone. If the cluster is
ever rebuilt from scratch, these must be recreated by hand:

| Secret | Namespace | Used by |
|---|---|---|
| `app-data-democratic-csi-driver-config` | `storage` | democratic-csi — holds the TrueNAS API key |
| `bulk-storage-democratic-csi-driver-config` | `storage` | democratic-csi — holds the TrueNAS API key |
| `tailscale-auth` | `rebnz` | tailscale — `TS_AUTHKEY` |
| `tailscale-state` | `rebnz` | tailscale — written by the pod itself, do not pre-create |
| `mcp-servers-env` | `russell` | mcp-servers — env file |
| `ghcr-russell` | `russell` | falderia, mcp-servers — ghcr.io pull secret |
| `ghcr-keel` | `keel` | keel — ghcr.io credentials for polling private images |
| `storyteller-secret` | `media` | storyteller |

The democratic-csi Applications use the chart's `driver.existingConfigSecret` to read the whole
driver config from the secret already in the cluster, so the TrueNAS API key never enters git.
Verified: with that set, the chart emits no config Secret, so a sync cannot clobber the live one.

All `*-tls` secrets are cert-manager output and regenerate themselves from the Ingresses.

### Sealed Secrets

The `sealed-secrets` app runs the controller as `sealed-secrets-controller` in `kube-system`,
which is where `kubeseal` looks by default. To add a secret, seal it against the cluster and
commit the result next to the app that uses it:

```sh
kubectl create secret generic my-secret -n my-namespace \
  --from-literal=password=... --dry-run=client -o yaml \
  | kubeseal --context martin --format yaml > my-secret.sealed.yaml
```

A SealedSecret is bound to its name and namespace; it will not decrypt under a different one.

**Back up the sealing key.** It lives only in the cluster. Without it, a rebuilt cluster cannot
decrypt anything sealed here. Keep the output somewhere outside the cluster and outside git,
and repeat after key renewals (a new key is added every 30 days; old ones are kept):

```sh
kubectl --context martin get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key.backup.yaml
```

To restore, apply that file to the new cluster before syncing `sealed-secrets`.

## Adopting the live cluster

Auto-sync is **deliberately off** on every app Application. The root app and the group
Applications/ApplicationSets self-sync (they only manage Argo objects); the leaf apps do not, so that the first diff of each can
be eyeballed before anything is written to a live workload.

`root` syncs all of `bootstrap/`, including its own Application, so the AppProjects, the chart
repositories and the group Applications all change by pushing to `main`. Nothing is applied by
hand again. The two commands below are only for a brand-new Argo CD install:

```sh
kubectl --context martin create namespace argocd
# install Argo CD itself, then:
kubectl --context martin apply -n argocd -f bootstrap/projects.yaml
kubectl --context martin apply -n argocd -f bootstrap/root.yaml
```

`projects.yaml` goes first because `root` belongs to the `bootstrap` project. `root` then syncs
`repositories.yaml` and the rest itself.

`root` and the AppProjects are `Prune=false`. Removing one from git leaves it in the cluster;
delete it by hand if that was meant. (`root` pruning itself would delete every Application
through its finalizer.) A change that widens the `bootstrap` project and also adds an object only
the wider project allows fails its first sync, because the live project is checked first: push
the project change on its own, or apply `projects.yaml` by hand that once.

The root app creates the ApplicationSets and the infra group Application, which together create
the 35 leaf Applications. They will
all report `OutOfSync` initially — that is expected, because Argo has not yet stamped its
tracking label on anything. Sync them one at a time and confirm the diff is only labels.

Once satisfied, enable auto-sync by adding the following to the `syncPolicy`. For an infra app,
add it in its `apps/infra/<app>.yaml`. For media, games or projects, add it in the ApplicationSet
`template`, which turns it on for the whole group:

```yaml
    automated:
      selfHeal: true
```

Don't toggle auto-sync on a generated app in the UI. The ApplicationSet owns those Applications
and reverts the change on its next reconcile.

Leave `prune: false` (the default) on the leaf apps. Pruning is how a typo in a path deletes a
24Ti PVC.

`ServerSideApply=true` is set on every app. This matters for adoption: these objects carry large
`kubectl.kubernetes.io/last-applied-configuration` annotations from years of manual applies, and
client-side apply conflicts with them.

## Known issues found while capturing this

These are pre-existing conditions in the cluster, not problems introduced by this repo.

**keel cannot be adopted in place.** The chart's Deployment selector is
`{app: keel, release: keel}`; the live hand-rolled one is `{app: keel}`. Deployment selectors are
immutable, so the first sync will fail with `spec.selector: field is immutable` until the old
Deployment is removed:

```sh
kubectl --context martin delete deployment keel -n keel
```

keel is a stateless image-update poller, so this costs nothing but a short gap in polling. The
hand-made `keel` ClusterRole/ClusterRoleBinding/ServiceAccount are superseded by the chart's.

**ingress-nginx will roll once.** Adopting the chart adds Helm labels and the `--publish-service`
flag, and drops the dead `--tcp-services-configmap` flag (see below), which restarts the
controller pod. The image is unchanged. Delete the old `tcp-services` ConfigMap by hand afterwards.
The admission ServiceAccount/RBAC and the two `ingress-nginx-admission-*` Jobs are Helm hooks in
the chart, but were permanent objects in the old static install, so Argo flags them for pruning
until the first sync. Their `before-hook-creation` delete policy replaces them during the sync,
so Job immutability is not a blocker.

**The `bulk-storage` StorageClass is missing from the cluster.** Its Helm release declares it, but
it is not present — something deleted it. `media/data` (24Ti) is already bound so it still works,
but new `bulk-storage` claims would fail. Syncing `democratic-csi-bulk-storage` recreates it.

**Two default StorageClasses.** Both `app-data` and `local-path` are marked
`is-default-class: true`. A PVC with no `storageClassName` gets whichever the API server picks.
Worth fixing, but out of scope here — `local-path` is k3s-managed, not in this repo.

**The TCP passthrough was dead and has been dropped.** The live `tcp-services` ConfigMap mapped
25565/25566 to the Minecraft Services, but no traffic could reach it: the LoadBalancer Service
only exposes 80/443, the controller never listened on those ports, and the game Services don't
expose them. Players connect on the NodePorts (31115-31117).

**`plex` has `serviceName: ''`** on its StatefulSet, and the `plex-0` Service was hand-made with
pod labels pasted onto it (the stale ones were stripped here). Both reproduced as-is.

## Deliberately excluded

- **Orphaned leftovers.** The `terriblehack` (dribdat) and `podinate-quick-start` namespaces hold
  Services/Ingresses/PVCs with no workloads behind them. Also orphaned: the `clickhouse-http`,
  `clickhouse-native` and `trilium` Services and the `trilium` Ingress in `rebnz`, and the
  `data-superset-postgresql-0`, `local-config-plex-0`, `config-sonarr-0` (media) and
  `config-nzbget-0`, `data-clickhouse-0`, `logs-clickhouse-0` (rebnz) PVCs. These can be deleted.
- **StatefulSet-generated PVCs.** Claims like `config-plex-0` come from `volumeClaimTemplates` and
  must not be declared separately. Only the three standalone shared claims (`media`, `data`,
  `local-data`) are in `static/manifests/`, with `volumeName` pinned so they adopt their existing
  PVs rather than provisioning empty ones.
- **k3s-managed components.** coredns, metrics-server, local-path-provisioner, klipper-lb, and the
  `kube-system` nvidia device plugin. These are managed by k3s itself.
- **Cluster CRDs and RuntimeClasses** not owned by an app in this repo.

## Argo CD UI

Argo CD itself is installed from upstream manifests and is not managed here, with two
exceptions in `static/manifests/`:

- `argocd-server-route.yaml` serves it at **https://argocd.qinnovate.nz**: a Traefik
  IngressRoute, the HTTP→HTTPS redirect, and the `argocd-ingress-tls` Certificate.
- `argocd-cmd-params-cm.yaml` sets `server.insecure: "true"` (just that key, via server-side
  apply), so argocd-server serves plain HTTP inside the cluster.

Traefik terminates the Let's Encrypt cert and forwards over cleartext. Requests with
`Content-Type: application/grpc` go to a separate h2c service, so native gRPC reaches
argocd-server as HTTP/2. Everything else (the UI, gRPC-web) goes over HTTP/1.1. The old setup
re-encrypted to argocd-server's own TLS. That TLS only negotiates HTTP/1.1, so native gRPC got
a 404 and the CLI fell back to gRPC-web with a warning.

The CLI needs no flags:

```sh
argocd login argocd.qinnovate.nz
```

This is a Traefik CRD, not an `ingressClassName: nginx` Ingress, so the ingress-nginx fallback
does not cover Argo CD. argocd-server reads `argocd-cmd-params-cm` only at startup: after
changing it, run `kubectl --context martin -n argocd rollout restart deployment argocd-server`.

## Pinned NodePorts

Several Services pin `nodePort` equal to `port` deliberately, and these are externally
meaningful — do not let them be reallocated:

| Service | Port |
|---|---|
| `games/caleb-mc` | 31115 |
| `games/vanilla-mc` | 31116 |
| `games/divine-journey` | 31117 |
| `media/plex-0` | 32400 |
| `rebnz/kumanp` | 30400 |
