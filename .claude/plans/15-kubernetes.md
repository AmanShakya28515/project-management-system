---
step: 15
slug: kubernetes
spec: .claude/specs/15-kubernetes.md
status: done
created: 2026-11-18
approved: 2026-11-18
---

# Plan 15 — Kubernetes (local cluster)

## Approach
Plain Kubernetes YAML in a new `k8s/` folder, applied with `kubectl apply -k`
(Kustomize is built into `kubectl`, so nothing new is installed). The cluster
is Docker Desktop's `docker-desktop` context. The shape copies
`compose.server.yaml`, so every object has a known Compose equivalent:

| Compose (server) | Kubernetes (this step) |
|---|---|
| `web` service, `restart: unless-stopped` | `Deployment web` (ReplicaSet restarts and replaces pods) |
| `db` service + `postgres-data` volume | `StatefulSet db` + a `PersistentVolumeClaim` |
| service name `db` on `pms_default` | `Service db` (ClusterIP DNS name `db`) |
| `/etc/pms/production.env` | `Secret pms-secrets` (secret values) + `ConfigMap pms-config` (the rest) |
| `depends_on: service_healthy` | an init container that waits for `pg_isready -h db` |
| `healthcheck` | readiness and liveness probes |
| `dc run --rm web migrate` | `Job migrate` |
| `127.0.0.1:8010:8000` + SSH tunnel | `kubectl port-forward` on `127.0.0.1:8020` |
| `mem_limit` / `cpus` | `resources.requests` / `limits` |
| project `-p pms` | namespace `pms` |

Why not Helm or an Ingress: both are out of scope (spec), and plain manifests
show the objects directly, which is the learning goal.

**D-1 — Layout.** Kept apart so that deleting the app never deletes data:
- `k8s/namespace.yaml`: the `pms` namespace, applied once and on its own.
- `k8s/app/`: `kustomization.yaml` (namespace `pms`, `images:` sets the one
  revision tag), `config.yaml` (ConfigMap), `db.yaml` (Service + StatefulSet),
  `web.yaml` (Service + Deployment).
- `k8s/migrate/`: `kustomization.yaml` (same `images:` tag) and `job.yaml`.
  It is separate because a Job can't be re-applied with a new image; the
  routine deletes the old Job first.

Removing: `kubectl delete -k k8s/app` removes the app and keeps the
namespace, the Secret and the database PVC, because a StatefulSet's claims
are kept by default. `kubectl delete namespace pms` is the separate, explicit
"delete everything, including data" command (AC-12).

**D-2 — Image.** `ghcr.io/amanshakya28515/pms-web`, pinned to `a575a93`, the
latest CI-green `main` revision, with `imagePullPolicy: IfNotPresent`. The
package is public, so there's no pull secret. The rolling-update demo moves
between two published revisions (`f4b047d` ↔ `a575a93`). The application
code is the same in both, but the pod template changes, so a real rollout
happens.

**D-3 — Database.** A `StatefulSet` with 1 replica, `postgres:17.11-trixie`,
the same `POSTGRES_INITDB_ARGS`, and `PGDATA` in a subfolder of the mount
(PostgreSQL refuses a mount root that isn't empty). There's a 1 Gi
`volumeClaimTemplate` on the cluster's default storage class. The readiness
and liveness probes run `pg_isready -h 127.0.0.1`, over TCP as in step 09
Q-76. `Service db` is ClusterIP only, never NodePort or LoadBalancer (AC-3).

**D-4 — Configuration and secrets.**
- `ConfigMap pms-config` holds:
  - `DJANGO_DEBUG=0`;
  - `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1`;
  - `DJANGO_DB_HOST=db`, `DJANGO_DB_PORT=5432`;
  - `DJANGO_DB_NAME=pms`, `DJANGO_DB_USER=pms`.
- `Secret pms-secrets` holds `DJANGO_SECRET_KEY` and `DJANGO_DB_PASSWORD`.
  It's created with `kubectl create secret generic --from-env-file` from
  the git-ignored file `.env.k8s.local` (matched by `.env.*` and `*.local`).
  The venv Python's `secrets` module generates that file. It's never in a
  manifest, never printed and never in the image.
- `db` maps these to `POSTGRES_DB`, `_USER` and `_PASSWORD` with `valueFrom`.
  The production settings still reject weak or dev values (AC-4).

**D-5 — Web Deployment.** It starts with 1 replica. The strategy is
`RollingUpdate`, `maxUnavailable: 0`, `maxSurge: 1`, so one new pod becomes
ready before an old one goes (AC-10). `revisionHistoryLimit` stays at the
default.
- **Init container `wait-for-db`** (the postgres image): `until pg_isready
  -h db; do sleep 2; done`. This is the cluster's `depends_on` (AC-6).
- **Probes:** `httpGet /accounts/login/` on port 8000, **with an
  `httpHeaders` `Host: localhost`**. Without it, the kubelet sends the pod
  IP as the host, `ALLOWED_HOSTS` gives 400, and the pod never becomes
  ready.
  - readiness: every 5 s;
  - liveness: every 10 s, failure threshold 3, with a start delay.
- **Security context:** `runAsNonRoot`, UID/GID 10001 (as the image),
  `allowPrivilegeEscalation: false`, all capabilities dropped.
- **`Service web`:** ClusterIP, port 8000.

**D-6 — Migrations.** `Job migrate` uses the same image, `envFrom` the
ConfigMap and Secret, and the same `wait-for-db` init container. It runs
`python manage.py migrate --noinput`, with `backoffLimit: 0` so a failure
shows once and clearly. The routine:
1. delete the old Job;
2. apply `k8s/migrate`;
3. `kubectl wait --for=condition=complete`;
4. then apply or update `k8s/app`.

The web pods never migrate (AC-5).

**D-7 — Access.** `kubectl -n pms port-forward svc/web 8020:8000`.
- `port-forward` binds `127.0.0.1` only by default (AC-7), and 8020 avoids
  dev 8000 and rehearsal 8001.
- It goes to **one** pod, so it isn't used to prove AC-9 or AC-10. Instead,
  a throwaway in-cluster pod (`kubectl run --rm`, using the app image's
  Python and urllib, so no extra image) requests `http://web:8000/accounts/login/`
  with `Host: localhost` every 0.5 s and prints each status. It goes
  through the Service, which spreads requests over the ready pods.

**D-8 — Resources (AC-11).**

| Container | Requests | Limits |
|---|---|---|
| web, migrate | 100m CPU / 256Mi | 1 CPU / 512Mi |
| db | 100m CPU / 256Mi | 1 CPU / 512Mi |
| init `wait-for-db` | 10m / 16Mi | 100m / 64Mi |

**D-9 — Safety.** Every documented command includes
`--context docker-desktop`, or the README starts by checking
`kubectl config current-context`. A future second context can then never
receive these manifests.

**D-10 — Image unchanged (AC-13, AC-15).** Add `k8s/` to `.dockerignore`, so
images built after this step have the same contents as before. No CI change.

## Data model & migrations
None. No model, migration or settings changes. The cluster database starts
empty, and `Job migrate` creates the schema.

## URLs, views, templates
None.

## Implementation steps
- [x] 1. The user enables Kubernetes in Docker Desktop (Settings →
  Kubernetes). Check: `kubectl --context docker-desktop get nodes` shows one
  `Ready` node, and there's a default storage class.
- [x] 2. Write the manifests (D-1 to D-8): `k8s/namespace.yaml`, `k8s/app/*`,
  `k8s/migrate/*`.
- [~] 3. `.dockerignore`: add `k8s/` (D-10). **Skipped at the user's request** (`/build 15 skip the .dockerignore change`): no Docker file changes at all.
- [x] 4. **Static checks:** `kubectl kustomize` renders both folders; then
  `kubectl apply --dry-run=server` against the cluster.
- [x] 5. **First setup on the cluster:** namespace → generate
  `.env.k8s.local` → create the Secret → migrate Job → app. Then
  port-forward and check the login page with `curl`.
- [x] 6. **AC walk-through** (each result recorded in Test results):
  - AC-2: create a user and workspace, delete pod `db-0`, wait, then check
    the data is still there;
  - AC-3, AC-6 and AC-8;
  - AC-9: scale to 2, delete one pod while the probe loop runs;
  - AC-10: roll `f4b047d` → `a575a93` under the probe loop, then
    `rollout undo` and `rollout history`;
  - AC-12: `delete -k k8s/app`, check the PVC and Compose are untouched,
    re-apply, check the data is still there.
- [x] 7. **README:** a "Kubernetes (step 15)" section covering:
  - enabling the cluster and checking the context;
  - first-time setup and the secret;
  - everyday commands (`get`, `logs`, `describe`, `exec`, `port-forward`);
  - the self-healing / scaling / rolling-update / rollback walk-through;
  - updating to a revision (migrate first);
  - removing the app vs deleting everything;
  - "Kubernetes concepts in plain language", with the Compose ↔ Kubernetes
    table.
- [x] 8. Django verification in the standard order: migration drift,
  `check`, full suite (expected 415 OK, unchanged).
- [x] 9. Clean up the cluster only if the user wants (default: leave it
  running for learning). Remove the local secret file only on request.

## Test plan
No Django tests, because the application doesn't change (AC-15). The
verification is a recorded `kubectl` walk-through on the PC, which `/build`
runs itself.

| AC | Where | What it asserts |
|---|---|---|
| AC-1 | `kubectl get deploy web -o jsonpath` on the image; no `build`/pull secret in the manifests | the exact GHCR tag; no `latest` |
| AC-2 | step 6: `psql` version/collation query; delete `db-0`, then check the user and workspace counts | 17.11, `C`/`en_US.utf8`; data survives the pod being recreated |
| AC-3 | `kubectl get svc -n pms` types; a connect from the PC to 5432 fails | only ClusterIP; no outside access |
| AC-4 | `git status` / `git check-ignore .env.k8s.local`; secret keys only via `kubectl get secret` (names, no values); app starts with production settings | secrets are outside Git and the manifests; DEBUG off |
| AC-5 | the Job completes before `web` is applied; a deliberately failed Job (wrong DB password, in a scratch namespace) shows `Failed` | migrations are explicit, and failures are visible |
| AC-6 | a web pod's init container waits while `db` is scaled to 0; readiness probe events in `describe` | no ready web pod before the DB is up; unhealthy pods restart |
| AC-7 | port-forward + `curl` 200 on `/accounts/login/`; anonymous `/` → login redirect; register/workspace/project/task in the browser (user); `netstat` shows `127.0.0.1:8020` only | localhost-only access; access rules unchanged |
| AC-8 | `kubectl delete pod -l app=web`; time until the new pod is `Ready` | replaced in ≤ 1 min with no action |
| AC-9 | `scale --replicas=2` → 2/2 ready; probe loop while one pod is deleted | no failed requests |
| AC-10 | probe loop during `kustomize edit set image` + apply; `rollout undo`; `rollout history` | pods replaced one at a time, no non-200; rollback in one command |
| AC-11 | `kubectl get pod -o jsonpath` on resources | requests and limits set; limits ≤ 512Mi / 1 CPU |
| AC-12 | `delete -k k8s/app` → PVC and Secret remain; `docker compose ls` / volumes unchanged; re-apply → data back | clean removal; data deleted only by the explicit command |
| AC-13 | a fresh namespace from the README commands only; `.dockerignore` contains `k8s/`; `git diff` shows no CI/image changes | declarative, pinned, repeatable |
| AC-14 | README review | every listed topic present |
| AC-15 | drift, `check`, full suite | 415 OK; no app changes |

## Risks
- **Wrong cluster:** commands aimed at another context. Mitigation: D-9,
  and Docker Desktop is the only context today.
- **PC resources:** the cluster uses about 1–2 GB of RAM on the PC. It's
  stopped by turning Kubernetes off in Docker Desktop, and the app's own
  limits are small.
- **Data loss by mistake:** `kubectl delete namespace pms` deletes the PVC.
  The README labels it as the data-deleting command (AC-12). The data is
  local test data, with no backups (out of scope).
- **Probe Host header:** without `Host: localhost`, every probe returns 400
  and the pods never become ready (D-5).
- **Port-forward hides scaling:** handled by the in-cluster probe loop (D-7).
- **Two copies of the revision tag** (`k8s/app` and `k8s/migrate`): updating
  only one would migrate with a different image. The README routine updates
  both, and `/build` checks they match. This is accepted as simpler than a
  shared Kustomize component.
- **`rollout undo` leaves the repo tag out of date:** documented. The repo
  stays the source of truth, so re-apply it afterwards.
- **Docker Desktop provisioner differences** (kubeadm vs kind, storage class
  name): the manifests use the default storage class and no
  provisioner-specific features.

## Decisions needing approval
- (none) No new dependency: `kubectl` and its built-in Kustomize ship with
  Docker Desktop. The images are the existing pins. Kubernetes manifests
  are this step's approved scope (spec 15).

## Files changed
- Created: `k8s/namespace.yaml`; `k8s/app/kustomization.yaml`,
  `config.yaml`, `db.yaml`, `web.yaml`; `k8s/migrate/kustomization.yaml`,
  `job.yaml`.
- Modified: `README.md` ("Kubernetes (step 15)" and "Kubernetes concepts in
  plain language").
- Local only, git-ignored: `.env.k8s.local` (the generated secrets).
- Not changed: the Dockerfiles, the Compose files, `.dockerignore` (D-10
  skipped, user decision), CI, application code, tests.

**Build decisions and deviations (2026-11-18):**
- **D-10 skipped** (user): future images will also contain the `k8s/`
  YAML files (no secrets; `.env.*` is already ignored). AC-13's "app image
  unchanged" holds for the recipe and CI, not byte-for-byte content.
- **`wait-for-db` passes `-U` and takes `envFrom` the ConfigMap:** under
  UID 10001 the postgres image has no user entry, so `pg_isready` answered
  "no attempt" and the init container waited forever.
- **First setup applies `k8s/app -l app!=web` first** (the db, its Service
  and the ConfigMap), then the migrate Job, then the full app, so the app
  never serves before migrations (AC-5). The Deployment and StatefulSet got
  `app` labels for this.
- **No `replicas:` in the Deployment** (default 1): re-applying with
  `replicas: 1` undid `kubectl scale 2` in the middle of the first AC-10
  run.
- **`preStop: sleep 5` on `web`:** the first AC-10 run had 1 connection
  reset in 295 requests while an old pod shut down before the Service had
  stopped routing to it. After the fix: 0 failures.
- **README:** commands with ` -- ` call `kubectl` directly, because
  PowerShell drops a bare `--` passed to a function (the `k` shortcut).
- **`kustomize edit` isn't in `kubectl`:** the walk-through edits `newTag`
  in the file, then applies.

## Test results
Cluster: Docker Desktop `docker-desktop`, Kubernetes v1.34.3 (kind; default
storage class `standard`). The `brandflow` and `emailwarmup` namespaces on
the same cluster were untouched.
- **Static:** both kustomizations render; server dry-run OK.
- **AC-1:** web runs `ghcr.io/amanshakya28515/pms-web:a575a93`, pulled from
  GHCR without credentials.
- **AC-2:** PostgreSQL 17.11, `C`/`en_US.utf8`. Counts users/workspaces/tasks
  `1|1|1` before and after deleting `db-0`; PVC `postgres-data-db-0` Bound.
- **AC-3:** `db` and `web` Services are ClusterIP, with no NodePort or
  LoadBalancer in `pms`. Note: `127.0.0.1:5432` on the PC answers, but it's
  a separately installed Windows PostgreSQL service (`postgres.exe`), not
  the cluster.
- **AC-4:** `.env.k8s.local` is git-ignored (`.gitignore:12 *.local`). The
  Secret holds only `DJANGO_DB_PASSWORD` and `DJANGO_SECRET_KEY` (values
  never printed); no secret values in `k8s/`. The app runs with production
  settings.
- **AC-5:** the migrate Job completed (all migrations OK) before `web`
  existed. A deliberately wrong-password copy of the Job showed `Failed
  0/1` with "password authentication failed"; `web` stayed 1/1. The copy
  was deleted afterwards.
- **AC-6:** with `db` scaled to 0, a new web pod stayed `Init:0/1`
  ("waiting for db") and became ready 4 s after `db` returned. With every
  process in a web pod frozen (SIGSTOP), the liveness probe failed and the
  kubelet restarted the container (restartCount 1) after about 60 s.
- **AC-7:** via `port-forward svc/web 8020:8000`: login 200; `/` → 302
  login; `/dashboard/` → 302 `login/?next=/dashboard/`. A scripted flow
  (register, log in, workspace, project, task) gave 200 at each step.
  `netstat` shows `127.0.0.1:8020` and `[::1]:8020` only. Browser check
  by the user: not done (optional).
- **AC-8:** a deleted web pod's replacement was Ready after 2 s.
- **AC-9:** scaled to 2 (2/2 ready); in-cluster loop through Service
  `web` while one pod was deleted: **200 × 90, 0 failures**; scaled back to
  1.
- **AC-10:** first run, 1 reset in 295 (before the two fixes above). Final
  run, 2 copies, `a575a93` → `f4b047d` → `rollout undo`, loop for the whole
  time: **200 × 335, 0 failures**. `rollout history` listed the revisions;
  the file tag was restored, and `kubectl diff -k k8s/app` showed no
  differences.
- **AC-11:** every container has requests and limits; limits are 1 CPU /
  512Mi (init 100m / 64Mi).
- **AC-12:** `delete -k k8s/app` left the PVC, the Secret and the
  namespace (plus the finished migrate Job from `k8s/migrate`). Docker
  volumes (10), `docker compose ls` and the namespace list were
  identical before and after. After re-applying: counts `1|1|1`, login
  200.
- **AC-13:** set up from an empty namespace with the documented commands
  only; every image pinned; no CI or Dockerfile changes.
- **AC-14:** the README section and the concepts section, with the
  Compose ↔ Kubernetes table. The PowerShell request loop was tested as
  written (`{200: 12}` in a 6 s run).
- **AC-15:** drift "No changes detected"; `check` no issues; full suite
  **415/415 OK**.
- **Left running for learning:** `pms` (web 1, db-0) and a background
  `port-forward` on 8020.

## Review log
### 2026-11-18 — /review 15
Scope: `k8s/` (7 files) and `README.md` (+201 lines); `git diff` shows no
other tracked change. All 15 ACs check out against the recorded
walk-through. The probes don't depend on the database (the anonymous login
page makes no DB query), so a database outage never restarts web pods. No
High or Medium findings.

| ID | Sev | Where | Finding | Suggested fix | State |
|---|---|---|---|---|---|
| S-6 | Low | `k8s/app/web.yaml:39`, `k8s/migrate/job.yaml:14`, `k8s/app/db.yaml:37` | Pod hardening defaults left on: the service-account token is mounted into every pod, there's no `seccompProfile: RuntimeDefault`, and the root filesystem is writable. Local, private cluster; the default service account has no extra permissions. | `automountServiceAccountToken: false`, `seccompProfile: {type: RuntimeDefault}`; `readOnlyRootFilesystem` with an `emptyDir` `/tmp` for Gunicorn. For any non-local cluster. | accepted |
| Q-87 | Low | `k8s/migrate/job.yaml:9` | No `activeDeadlineSeconds`: if the database never comes up, `wait-for-db` loops forever. `kubectl wait` times out, but the Job keeps running until it's deleted. | `activeDeadlineSeconds: 600`, so it ends as `Failed`. | accepted |
| Q-88 | Low | README "First-time setup" step 2 | Re-running the secret generator and recreating `pms-secrets` changes `DJANGO_DB_PASSWORD`, but PostgreSQL keeps the password set on first start (initdb runs once), so migrate and web fail to log in. | Note: generate once; to change it, `ALTER USER` in `db-0` first, or delete the namespace (data loss). | accepted |


Closed 2026-11-18 (/done 15): S-6, Q-87, Q-88 accepted by the user; recorded in CLAUDE.md Known limitations.
