# AGENTS.md

Instructions for agent sessions working in this repository. `README.md` is the human-facing document: the app list, the credential-rotation table, and the 1Password rate-limit note live there.

This cluster is Talos + Argo CD app-of-apps. Kubernetes is reached with `kubectl`; TLS and DNS are declarative; secrets come from 1Password through the External Secrets Operator.

## Before you touch anything

### Credentials

The operator runs `loadk8s` in an interactive shell before the session. It is an alias in `~/.zshrc` for `source ~/src/chealion-infra.git/k8s/sourcehack.sh` and exports:

| Variable | Value |
|---|---|
| `KUBECONFIG` | `~/src/chealion-infra.git/k8s/metal/kubeconfig` (context `admin@notsodefault`) |
| `TALOSCONFIG` | `~/src/chealion-infra.git/k8s/metal/talosconfig` |
| `SOPS_AGE_KEY` | from `op://k8s/topf sops key/secret-key` |
| `CLICKSTACK_MCP_TOKEN` | from `op://k8s/clickstack/hyperdx-api-key` |

`CLICKSTACK_MCP_TOKEN` is the ClickStack team API key, the same value as `clickstack-secret/HYPERDX_API_KEY` in namespace `clickstack` — not the ingestion key in the `k8s / Otel API Key` item. No ExternalSecret covers it: `loadk8s` reads it into the shell environment, so an agent already running keeps the old value after a re-source and must be restarted before `clickstack_*` tools work again.

Verify with `kubectl config current-context`. It must return `admin@notsodefault`.

If the context is unset or the call fails, **stop and ask the operator to run `loadk8s`**. Do not run `sourcehack.sh`, `op signin`, or any other `op` command: they prompt for a password or 2FA and will hang a non-interactive session. Every 1Password operation is the operator's action.

With `KUBECONFIG` present but `CLICKSTACK_MCP_TOKEN` absent, `kubectl` and the ClickHouse `exec` path still work. Report the limitation instead of working around it.

### Hard rules

- **Git is the only write path.** No `kubectl apply`, `create`, `patch`, `edit`, or `delete` against live resources. No `helm upgrade`. No `kustomize build | kubectl apply`.
- **Never run the `argocd` CLI here.** The binary on this machine is configured against Cybera work clusters (`argo-tnd.rsoc.cybera.ca`) with a signed-in work token. Run against this cluster it fails with `configmap "argocd-cm" not found`, and depending on context it can target a work cluster.
- **Never trigger a sync.** Commit the change and read status until it settles. Human-initiated syncs happen in the Argo CD UI at `argo.k8s.notsodefault.ca`.
- **Never write a value equal to a field's default into an `Application`.** Argo CD normalizes defaults out of live state, so an explicit default reports as a permanent difference and the app never reaches `Synced`. Record the intent as commented lines with a one-line reason — see `argocd/apps/homeassistant-objects.yaml`.
- **Do not assume backups or an auth proxy exist.** Neither does; see [Known gaps](#known-gaps).
- **Do not make a commit or push code** with the user's express permission they wish to do so. Stage changes and ask the user.

### Vocabulary

| Term | Meaning |
|---|---|
| **app** | One Argo CD `Application`, one `argocd/apps/<name>.yaml` file, and the workloads it renders |
| **objects app** | The `<name>-objects` Application that applies `argocd/objects/<name>/`: namespace, ExternalSecrets, ServiceMonitor, routes |
| **db slice** | The `<name>-db` Application applying `argocd/objects/<name>/cluster/`: a CloudNativePG `Cluster` and its credentials |
| **slice** | One of the ordered Applications that together install a single application (db, chart, objects, listener) |
| **sync wave** | The `argocd.argoproj.io/sync-wave` annotation; lower numbers apply first. See [waves](#sync-waves) |
| **listener** | One hostname entry on `l2-gateway`, the single Gateway API object in `kube-system` that every app routes through |
| **route** | The `HTTPRoute` that binds a service to a listener |

## Debugging the cluster

### Which surface answers which question

| Question | Surface |
|---|---|
| Why is this pod failing? | ClickStack logs, `default.otel_logs` in ClickHouse |
| What did this request do? | ClickStack traces, `default.otel_traces` |
| Is this pod hot or slow? | ClickStack OTel metrics, or Prometheus |
| Did my change deploy? | Argo CD `Application` status. **Never** from logs |

Logs and metrics arrive from the OTel collector DaemonSet in namespace `monitoring`, which ships to the ClickStack collector, which writes ClickHouse with a 45-day TTL. Prometheus retains 15 days.

### Reading logs

Two paths. Both return the same data.
**MCP (needs `CLICKSTACK_MCP_TOKEN`)** — `clickstack_list_sources` → `clickstack_describe_source` → `clickstack_search` / `clickstack_table` / `clickstack_timeseries`. `describe_source` returns the real column list, attribute keys, and the low-cardinality values actually present, so filters are not guesses. `clickstack_sql` is the server's own last resort: use it only for JOINs, CTEs, window functions, or summary-type metrics the builder tools cannot express.

**Direct (needs only `KUBECONFIG`)** — the container is `clickhouse-server`, not `clickhouse`:

```bash
kubectl exec -i -n clickstack clickstack-clickhouse-clickhouse-0-0-0 -c clickhouse-server -- \
  sh -c 'clickhouse-client --user app --password "$CLICKHOUSE_APP_PASSWORD"'
```

Prefer the `__hdx_materialized_*` columns for filters; they are indexed `LowCardinality`. Metric tables have none — use `ResourceAttributes['k8s.pod.name']` there.

**`SeverityText` is a transport artifact, not a judgement.** Applications that write everything to stderr are recorded as `error` regardless of content — `unpoller` emits `[INFO]` lines tagged `error`. Filter on `LogAttributes['level']` where the app emits structured levels, or on `Body`. The values are also inconsistent: both `warn` and `warning`, both `fatal` and `critical` — match with `IN (...)` sets.

```sql
-- Everything in one namespace, newest first
SELECT Timestamp, SeverityText, ServiceName, Body FROM default.otel_logs
WHERE `__hdx_materialized_k8s.namespace.name` = 'readeck'
ORDER BY Timestamp DESC LIMIT 50;

-- One pod over a window
SELECT Timestamp, SeverityText, Body FROM default.otel_logs
WHERE `__hdx_materialized_k8s.pod.name` = '<pod>'
  AND Timestamp >= now() - INTERVAL 30 MINUTE
ORDER BY Timestamp DESC LIMIT 100;

-- Structured error level across the cluster, last hour
SELECT Timestamp, `__hdx_materialized_k8s.namespace.name` AS ns, ServiceName, Body
FROM default.otel_logs
WHERE LogAttributes['level'] IN ('error','fatal','critical')
  AND Timestamp >= now() - INTERVAL 1 HOUR
ORDER BY Timestamp DESC LIMIT 100;

-- Substring search in the message body
SELECT Timestamp, `__hdx_materialized_k8s.pod.name` AS pod, Body FROM default.otel_logs
WHERE Timestamp >= now() - INTERVAL 30 MINUTE
  AND positionCaseInsensitive(Body, 'timeout') > 0
ORDER BY Timestamp DESC LIMIT 100;

-- Pods that stopped producing logs (>15 min silent in a 6h lookback)
SELECT `__hdx_materialized_k8s.namespace.name` AS ns,
       `__hdx_materialized_k8s.pod.name` AS pod,
       max(Timestamp) AS last_seen,
       dateDiff('minute', max(Timestamp), now()) AS mins_silent
FROM default.otel_logs
WHERE Timestamp >= now() - INTERVAL 6 HOUR
GROUP BY ns, pod HAVING mins_silent > 15
ORDER BY mins_silent DESC LIMIT 50;
```

Completed Jobs and intentionally quiet daemons appear in the last query; cross-check `kubectl get pods -n <ns>`.

Escape hatch when a container crash-loops before its logs ship: `kubectl logs -n <ns> <pod> --previous`.

### Symptom to first command

| Symptom | First command | What it tells you |
|---|---|---|
| App not syncing or unhealthy | `kubectl get application -n argocd <app> -o jsonpath='{.status.sync.status} {.status.health.status}'` | git-side (`OutOfSync`) versus cluster-side (`Degraded`) |
| Need the culprit resource | `kubectl get application -n argocd <app> -o jsonpath='{range .status.resources[*]}{.kind}/{.name} {.health.status} {.status}{"\n"}{end}'` | which individual resource is unhealthy |
| ExternalSecret failing | `kubectl describe externalsecret -n <ns> <name>` | missing 1Password item or field, or an auth/rate-limit error |
| Secret present but stale | `kubectl annotate es <name> force-sync=$(date +%s) --overwrite -n <ns>` | forces a re-read (announce before doing this) |
| Certificate not issued | `kubectl get certificate -n kube-system <app>-listener-cert` | `Ready` reason; then `describe` for the ACME error |
| Route not serving | `kubectl get httproute -n <ns> -o yaml`, read `status.parents` | whether a listener accepted it; usual cause is a missing `shared-gateway-access: "true"` label or a `sectionName` mismatch |
| Pod crash-looping | `kubectl logs -n <ns> <pod> --previous` | the previous container's output |
| Pod running, no logs anywhere | silent-pod query above, then `kubectl get pods -n monitoring -o wide` | pod is genuinely quiet, or the collector on that node is not shipping |
| New app file ignored | `kubectl get application -n argocd <app>` | the file must be top-level in `argocd/apps/`; `directory.recurse` defaults to false |
| Database cluster unhealthy | `kubectl get cluster -n <ns> <app>-db-cluster`, then `describe` it | instance readiness and reported phase |
| Node not ready | `kubectl get nodes`, `kubectl describe node <node>` | node remediation is `talosctl`, which agents never run — hand back to the operator |

### What you may do without asking

| Rung | Actions |
|---|---|
| **Silently** | `get`, `describe`, `logs`, `events`, `top`, `helm template`, `git` reads, ClickHouse read-only `SELECT` via `kubectl exec`, `clickstack_*` query tools, reading `Application` / `ExternalSecret` / `Certificate` / `HTTPRoute` status |
| **Announce, then do** | `kubectl annotate es <name> force-sync=...`; deleting and recreating a pod of an app you changed in the same session |
| **Ask first** | `rollout restart`, `rollout undo`, scaling any Deployment or StatefulSet, deleting a Namespace, PVC, or CNPG `Cluster`, anything touching `clickstack`, `authentik`, `argocd`, or `kube-system` |
| **Never** | `kubectl apply`-class writes, `talosctl` anything, editing a Secret's contents, any `op` command, any `argocd` command, `git push --force` to `main`, `helm upgrade` |

### Ask before touching

| Component | Failure mode if bounced |
|---|---|
| `cilium` | all pod networking |
| `cert-manager` | TLS issuance and renewal |
| `external-secrets` | every app's secret refresh |
| `argocd` | self-heal and sync stop |
| `cnpg` operator | database failover handling |
| `authentik` / `authentik-db` | OIDC login for Argo CD, Grafana, Headlamp, Readeck |
| `local-path-provisioner` | PVC binding for new pods |

## Adding an application

Work in this order: database slice, chart, gateway listener, objects, then verify. That is the authoring order. The order things reach the cluster is set by sync waves (§2), and an app whose Secret is produced by its own objects app will start, fail, and retry until the ExternalSecret syncs.

The operator creates the 1Password item before any of this: one item per app, fields referenced as `<name>/<field>` — for example item `throwaway`, field `echo-text`. While the item does not exist the ExternalSecret reports an error and the workload does not start.

### 1. Files

| Path | Required when |
|---|---|
| `argocd/apps/<name>.yaml` | always — the `Application` rendering the chart |
| `argocd/values/<name>.yaml` | always — Helm values, referenced as `$values/argocd/values/<name>.yaml` |
| `argocd/apps/<name>-objects.yaml` | whenever `argocd/objects/<name>/` exists |
| `argocd/objects/<name>/namespace.yaml` | always — carries `shared-gateway-access: "true"` |
| `argocd/objects/<name>/external-secret.yaml` | when the app needs secrets |
| `argocd/objects/<name>/httproute.yaml` | only when the chart cannot render its own route (see step 4) |
| `argocd/objects/<name>/servicemonitor.yaml` | when the app exposes metrics |
| `argocd/apps/<name>-db.yaml` + `argocd/objects/<name>/cluster/{cluster,external-secret}.yaml` | when the app needs Postgres |

No registration step: the app-of-apps globs `argocd/apps/` and `argocd/infra/`. Only top-level `*.yaml` files are picked up.

Copy `argocd/apps/readeck.yaml` and `argocd/apps/readeck-objects.yaml` as the starting shape. Every `Application` carries `ServerSideDiff=true` and the `resources-finalizer.argocd.argoproj.io` finalizer.

### 2. Sync waves

| Wave | Contents |
|---|---|
| 20 | Argo CD itself, Renovate |
| 40 / 41 | core infra / their objects |
| 50 / 51 | Authentik / its objects |
| 60 | cert-manager, external-dns |
| 90 | kube-prometheus-stack |
| 140 | an objects app that must precede its own app |
| 150 | anything the 160 app depends on: database, operator, secret-producing objects |
| 160 | the app and its objects |

150 is "whatever 160 needs", not "database". Databases are its usual occupant.

### 3. Chart and values

Default chart: `app-template` from `https://bjw-s-labs.github.io/helm-charts`, currently `5.3.0`. Use an official chart when the project publishes one that fits Kubernetes — record the exception in the ticket.

The `$values` source is a second entry with `repoURL: https://github.com/chealion/homelab` (no `.git`) and `ref: values`. The app-of-apps source uses `.git`.

`syncOptions` by app type:

| Option | When |
|---|---|
| `CreateNamespace=true` | only when no `argocd/objects/<name>/namespace.yaml` exists. Never both |
| `PrunePropagationPolicy=foreground` + `PruneLast=true` | objects and db apps |
| `ServerSideApply=true` | db apps, vendor-chart apps, and most infra apps — check the existing files for the current set |

Application data uses the chart's `persistence:` block: `type: persistentVolumeClaim`, `accessMode: ReadWriteOnce`, `storageClass: local-path`, `globalMounts[].path`. There is no backup: a deleted PVC is deleted data (see [Known gaps](#known-gaps)).

`CreateNamespace=true` and a namespace manifest must not both appear for a new app. `searxng`, `clickstack`, and `homeassistant` predate this rule and set both; do not copy that.

### 4. Exposure

Three steps, and they are easy to miss because two of them live outside the app's directory.

1. **Add a listener** to the shared gateway in `argocd/objects/cilium/gateway.yaml`. That file holds two Gateways — `cluster-gateway` first, then `l2-gateway`. Add the listener to `l2-gateway`, mirroring an existing one:

```yaml
    - protocol: HTTPS
      port: 443
      name: <name>-listener
      hostname: <name>.k8s.notsodefault.ca
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              shared-gateway-access: "true"
      tls:
        mode: Terminate
        certificateRefs:
          - name: <name>-listener-cert
```

2. **Label the namespace** `shared-gateway-access: "true"`, or the listener refuses the route.

3. **Create the route.** No `Certificate` manifest is needed: the gateway carries `cert-manager.io/cluster-issuer`, which issues `<name>-listener-cert` from the `certificateRefs` name. No DNS record is needed either: external-dns watches `gateway-httproute` and creates it from the route's hostname.

Route ownership follows the chart: bjw-s apps declare `route:` in values and the chart renders it; vendor charts use their native block if they have one (`headlamp`, `homeassistant`); otherwise add `argocd/objects/<name>/httproute.yaml` (as `authentik` and `clickstack` do).

### 5. Secrets

External Secrets Operator reads 1Password through the `1password-sdk` `ClusterSecretStore`. Use `external-secrets.io/v1`.

- `refreshPolicy: OnChange` on every ExternalSecret. 1Password personal accounts allow 1000 API calls per 24 hours; a one-minute poll on a single item is 1440 calls a day.
- `target.creationPolicy: Owner` so the ExternalSecret owns and deletes the Secret.
- Remote refs are `key: <1password-item>/<field>`.
- Containers consume the resulting Secret with `envFrom.secretRef` (all keys) or `env.<VAR>.valueFrom.secretKeyRef` (one key). Vendor charts differ — the `envList` shape in `argocd/values/renovate.yaml` will not render under `app-template`.
- `metadata.namespace` on objects manifests is optional: the objects `Application` sets `destination.namespace`. Existing files disagree; either works.
- **Database passwords must be URL-safe:** `[A-Za-z0-9.~_-]`. They are interpolated into `postgresql://` connection strings.
- CNPG user secrets template `type: kubernetes.io/basic-auth` with `username` and `password`. A composed DSN uses a second ExternalSecret with `template.engineVersion: v2` and a `postgresql://{{ .username }}:{{ .password }}@<name>-db-cluster-rw.<ns>.svc:5432/<db>` string.
- Force a re-read after rotating a value in 1Password: `kubectl annotate es <name> force-sync=$(date +%s) --overwrite -n <ns>`.

### 6. Database slice

`argocd/objects/<name>/cluster/cluster.yaml` mirrors `argocd/objects/atuin/cluster/cluster.yaml`: `instances` (1, or 3 for HA), `storage.storageClass: local-path`, `postgresql.pg_hba` allowing `10.244.0.0/16`, `bootstrap.initdb` naming the database, owner, and credential secret, `enableSuperuserAccess: false`, pod anti-affinity, `runAsUser: 26`, `readOnlyRootFilesystem: true`.

The db app sources `argocd/objects/<name>/cluster/`; the objects app sources `argocd/objects/<name>/` and must not reach into `cluster/`. Do not add `directory.recurse: true` to the objects app: it would apply and then prune the CNPG cluster the db app owns.

### 7. Renovate

Image bumps use an annotation on the line immediately above `tag:`:

```yaml
        image:
          repository: codeberg.org/readeck/readeck
          # renovate: datasource=docker depName=readeck/readeck registryUrl=https://codeberg.org
          tag: 0.23.5
```

Chart bumps come from the `argocd` manager, which reads `targetRevision` in `argocd/apps/*.yaml` — no annotation.

Quote any tag YAML would parse as a number (`tag: "1.0"`). Unquoted, it renders `image: hashicorp/http-echo:1` — a wrong image reference, not an error.

### 8. Verify

```bash
kubectl get application -n argocd <name> <name>-objects
kubectl get certificate -n kube-system <name>-listener-cert
kubectl get httproute -n <name> -o yaml | grep -A3 status.parents
kubectl get externalsecret -n <name>
kubectl get gateway -n kube-system l2-gateway -o jsonpath='{.spec.listeners[*].name}'
dig +short <name>.k8s.notsodefault.ca

# only when the app has a database slice
kubectl get application -n argocd <name>-db
kubectl get cluster -n <name> <name>-db-cluster
```

Name conventions: `<name>`, `<name>-objects`, `<name>-db`; CNPG `<name>-db-cluster`; RW service `<name>-db-cluster-rw`; user secret `<name>-db-user`; certificate `<name>-listener-cert`.

## Removing an application

1. Delete `argocd/apps/<name>*.yaml` and `argocd/values/<name>.yaml`, and `argocd/objects/<name>/`, in one commit.
2. The `resources-finalizer` prunes the workloads; `PruneLast=true` defers pruning until the rest of the sync completes.
3. Decide PVC retention explicitly. Deleting a PVC destroys data permanently, and this cluster has no backup.
4. Remove the `<name>-listener` block from `argocd/objects/cilium/gateway.yaml`.
5. Confirm the DNS record is gone after external-dns reconciles.
6. Delete the 1Password item, by name: `<name>-db-user`, `oidc-<name>`, or whatever the ExternalSecrets referenced.

## Known gaps

- **No backup system exists.** There are no PVC snapshots, no `ScheduledBackup`, no offsite copy. Deleting a PVC or a CNPG cluster destroys data. Do not describe or imply a backup procedure.
- **No OIDC or forward-auth proxy layer exists.** Apps either carry native OIDC or their own local login. There is no Authentik proxy in front of anything.

## Where to look next

- `README.md` — app list, credential-rotation table, 1Password rate limit, MCP server config.
- [Wayfinder: Home Assistant in the homelab](https://github.com/Chealion/homelab/issues/151) — a closed map whose tickets are a worked five-slice install.
- `.agents/mcp_config.json` — the ClickStack MCP server definition and its excluded tools.
- `argocd/objects/cilium/gateway.yaml` — every existing listener, as a reference.
