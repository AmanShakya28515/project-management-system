---
step: 15
slug: kubernetes
status: done
created: 2026-11-16
approved: 2026-11-18
---

# 15 — Kubernetes (local cluster)

## Goal
The operator can run the Project Management System on a local Kubernetes
cluster on the development PC, using the exact image CI published, with a
PostgreSQL database that keeps its data, and can see Kubernetes' core ideas
work on the real app: self-healing, scaling, rolling updates and rollback.

## Context / why now
- Steps 08–13 run the app with Docker Compose. Since step 13 CI publishes a
  verified, public, revision-tagged production image to GHCR, so a
  Kubernetes cluster can pull it without any build or credentials.
- Kubernetes is the next DevOps stage (CLAUDE.md order; monitoring was
  postponed to the end on 2026-11-15, so step 14 stays approved but not
  done, and this step goes ahead as 15 by the user's decision).
- Decided with the user (2026-11-16):
  - **Where:** Docker Desktop's built-in single-node cluster on the PC. The
    shared VPS is not touched and keeps running Compose (its RAM and
    networking rules must not change while 5–6 live sites run there).
  - **What:** the app **and** PostgreSQL in the cluster, the same shape as
    the server, so each Kubernetes idea maps to something already known.
- Like the step 11 rehearsal, this is a local learning environment, not a
  public deployment.

## User stories
- As the operator, I want to start the whole app on a local cluster from
  configuration kept in the repository, so the setup is repeatable and
  reviewable.
- As the operator, I want the cluster to replace a crashed or deleted app
  container by itself, so I can see self-healing.
- As the operator, I want to change the number of app copies and move
  between published revisions without downtime, and go back if a revision
  is bad, so I learn scaling, rolling updates and rollback.
- As the operator, I want the data to survive restarts and the setup to be
  removable cleanly, so experiments are safe.

## Acceptance criteria
- **AC-1 Image:** the cluster runs the app from the CI-published GHCR image
  at an exact revision tag (no `latest`, no build on the PC or in the
  cluster, no registry login).
- **AC-2 Database:** PostgreSQL runs in the cluster at the same pinned
  version, collation and ctype as Compose (17.11, `C`/`en_US.utf8`). Its
  data is on persistent storage: after the database container is deleted
  and recreated, previously created users and workspaces are still there.
- **AC-3 Database isolation:** the database is reachable only from inside
  the cluster; nothing outside the cluster (including the PC's browser) can
  connect to it.
- **AC-4 Secrets:** the Django secret key and database password are
  generated on the PC, held as cluster secrets and never committed to Git
  or printed in docs. The app runs with its production settings (DEBUG
  off), which still refuse development or weak values.
- **AC-5 Migrations:** migrations run as an explicit one-off action before
  the app serves, never as part of the app's start; a failed migration is
  visible and the app is not updated by it.
- **AC-6 Readiness:** an app copy receives traffic only once it answers
  correctly, and the app does not report ready before the database accepts
  connections. An app copy that stops answering is restarted automatically.
- **AC-7 Access:** the operator opens the app in the browser on the PC's
  localhost only (not reachable from the local network). The login page
  answers 200; register, log in, create a workspace, project and task
  work; anonymous users are still redirected to login (the app's existing
  access rules are unchanged).
- **AC-8 Self-healing:** given the app is running, when an app container
  is deleted by hand, then the cluster starts a replacement within about a
  minute without any other action, and the app keeps working.
- **AC-9 Scaling:** the operator can scale the app to 2 copies and back to
  1 with one command; with 2, both copies are ready and requests still
  succeed while one copy is deleted.
- **AC-10 Rolling update and rollback:** given 2 copies on one published
  revision, when the operator switches to another published revision, then
  copies are replaced one at a time and the login page keeps answering
  throughout (checked with repeated requests). The operator can roll back
  to the previous revision with one command, and the cluster shows the
  revision history.
- **AC-11 Resources:** each container declares CPU and memory requests and
  limits; limits are no higher than the server's caps (512 MB, 1 CPU per
  service).
- **AC-12 Clean boundaries:** everything for this step lives in its own
  dedicated namespace. Removing it is one documented command that leaves
  Docker Compose projects (dev, `pms-production`), their volumes and the
  VPS untouched; deleting the database data is a separate, explicitly
  documented action.
- **AC-13 Declarative and pinned:** all cluster configuration lives in the
  repository, every image is pinned to an exact version, and it applies
  cleanly to a fresh cluster with the documented commands. The app image
  (and so CI) is unchanged.
- **AC-14 Docs:** the README gets a "Kubernetes (step 15)" section:
  enabling the cluster, first-time setup (including generating secrets),
  everyday commands, opening the app, the self-healing / scaling /
  rolling-update / rollback walk-through, removal, and "Kubernetes concepts
  in plain language" mapping each concept to its Compose equivalent.
- **AC-15 No regressions:** no application code, migrations, tests, images
  or CI jobs change; the full suite stays green (415 tests).

## Out of scope
- Kubernetes on the VPS or in a cloud (EKS, ECR); multi-node clusters.
- Helm, operators, an ingress controller, a service mesh, autoscaling,
  cert-manager, HTTPS or a domain (S-2 stays open).
- CI changes (no cluster or manifest checks in CI) and automatic deployment.
- Backups of the cluster database (the data is local test data).
- Monitoring (postponed, step 14).
- Any change to the Django application or its images.

## Open questions
- None. No new project dependency: Docker Desktop's built-in Kubernetes and
  the bundled `kubectl` (v1.34.1, already on the PC) are enough. The user
  enables Kubernetes once in Docker Desktop's settings; that setting is not
  part of the repository.
