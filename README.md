# Platform Architecture

A Kubernetes-native internal developer platform that provides declarative APIs for
software onboarding, infrastructure provisioning, and multi-cluster GitOps delivery. A
small task-management application serves as the reference workload used to exercise the
platform end-to-end.

```
                              Developer
                                  │
                                  ▼
                        Backstage / kubectl
                                  │
                                  ▼
                           Platform API
                                  │
                  ┌───────────────┼───────────────┐
                  ▼               ▼               ▼
             Component        Database        Deployment
             Controller       Controller       Controller
                  │               │               │
                  ▼               ▼               ▼
             Crossplane       Crossplane       GitOps Repo
                  │               │               │
                  ▼               ▼               ▼
               GitHub            AWS            Argo CD
                                                    │
                                              ┌─────┴─────┐
                                              ▼           ▼
                                             dev         prod
```

| Capability | Status |
|---|---|
| Multi-cluster Argo CD delivery | ✅ Implemented |
| Crossplane infrastructure APIs | ✅ Implemented |
| Backend operator | ✅ Implemented |
| Component API / operator | 🚧 In development |
| ComponentDeployment / release API | 📋 Planned |
| Backstage developer portal | 🚧 Early development |

Deeper reference: [`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md) — the
formal `Component` resource model.

---

## 1. Building Blocks

| System | Role |
|---|---|
| **Kubernetes** | Runtime substrate for everything else. |
| **[Crossplane](https://www.crossplane.io/)** | Turns cloud infra (AWS RDS, SQS, GitHub repos) into Kubernetes CRs. A `Composition` maps a namespaced XR onto real provider resources — provisioning is `kubectl apply`, not a console click. Compositions ship as versioned OCI packages from [`crossplane-compositions`](https://github.com/entr0pian/crossplane-compositions). |
| **[Argo CD](https://argo-cd.readthedocs.io/)** | GitOps delivery engine. One centralized instance on the `management` cluster pushes to every environment — see [§4](#4-deployment-mechanics). |
| **[Backstage](https://backstage.io/)** | Intended developer portal / software catalog — see [§5](#5-backstage). |

---

## 2. Platform API — the `Component` Resource Model

A small API layer above raw Crossplane/Kubernetes resources: onboarding new software is
"create a CR," not "hand-author a Composition claim." Full rules in
[`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md).

**Why `Component` doesn't orchestrate everything:** related capabilities are modeled as
independent resources rather than fields on `Component`, so databases, deployments,
queues, and future capabilities can evolve independently without turning `Component`
into a monolithic orchestration API. `Component` itself is only the identity record
(name, owner, repository); everything else is a separate CR correlated back to it via
`spec.componentRef.name` (authoritative) plus a derived `platform.taskapp.io/component=<name>`
label (for discovery).

```
Component
   │
   ├── reconciles → GitHubRepository XR → Crossplane → GitHub
   │
   └── referenced by
          ├── ComponentDeployment
          ├── Database
          └── Queue
```

Repository ownership is the one deliberately documented exception to that rule —
`Component`'s controller creates and owns the `GitHubRepository` XR directly, so
deleting a `Component` cascades to delete the real GitHub repository. See
`PLATFORM_API_ARCHITECTURE.md`'s *Ownership Exception* section for the full reasoning
and consequences.

**Abstraction boundary** — a developer only ever touches the top layer:

| Layer | Examples |
|---|---|
| Developer API | `Component`, `ComponentDeployment`, `Database`, `Queue` |
| Implementation API | `GitHubRepository` XR, `RDSInstance` XR, `SQSQueue` XR |
| Provider API | Crossplane managed resources |
| External systems | GitHub, AWS, Kubernetes |

Implemented today: [`component-operator`](https://github.com/entr0pian/component-operator)
(in development) reconciles `platform.taskapp.io/v1alpha1 Component` against the
`GitHubRepository` XR in
[`crossplane-compositions/apis/githubrepository`](https://github.com/entr0pian/crossplane-compositions/tree/main/apis/githubrepository).
Its `spec.componentRef.name` field is the pattern every future related-resource XRD
reuses, regardless of whether it ends up Component-owned.

---

## 3. Cluster Topology

Three [kind](https://kind.sigs.k8s.io/) clusters:

| Cluster | Role |
|---|---|
| `management` | Runs the single Argo CD instance, plus Crossplane and its providers. Nothing application-facing runs here. |
| `dev` / `prod` | Workload clusters — where onboarded components actually run. |

Argo CD on `management` reaches *out* to `dev`/`prod`; there's no per-environment Argo CD
install. Each cluster is provisioned via kind + per-environment Terraform (IAM,
Secrets Manager, ESO credentials) and registered with Argo CD via an `environment: <name>`
label on its cluster Secret — the only thing tying GitOps config to a physical cluster.

---

## 4. Deployment Mechanics

How a `git push` becomes a running pod. [`taskapp-argocd`](https://github.com/entr0pian/argocd)
itself does almost nothing — it bootstraps three ApplicationSets that read directly from
[`application-repositories`](https://github.com/entr0pian/application-repositories), the
actual source of truth for *what deploys where*:

| ApplicationSet | Reads | Generates |
|---|---|---|
| `taskapp-catalog` | `catalog/<service>/<env>.yaml` | one Application per onboarded service × environment |
| `taskapp-infra` | `infra/<component>/<env>.yaml` | one per cluster-infra component × environment |
| `taskapp-packages` | `packages/<package>/<env>.yaml` | one per Crossplane platform-API package × environment |

```
PR to apps/backend → CI builds + pushes image
        ↓
application-repositories/catalog/backend/dev.yaml   (identity: repo, chart, namespace)
application-repositories/values/backend/dev.yaml    (what changes every deploy: image tag)
        ↓  taskapp-catalog ApplicationSet: merges catalog+values by name,
        ↓  matrixes against Argo CD's clusters by `environment` label
Argo CD Application "backend-dev" → synced to the `dev` cluster
```

Identity (`catalog/`/`infra`) and deploy-time values are kept in separate files on
purpose, so CI write access can eventually be scoped to `values/` alone — no cluster URL
is ever hardcoded anywhere. Onboarding something new is a PR of one or two files there;
nothing in `taskapp-argocd` changes. One known gap: CI no longer auto-writes image tags
into `values/`; that file is hand-edited until it's repointed.

That hand-edit step is a gap the planned release operator is meant to close — see [§6](#6-operators).

---

## 5. Backstage

Goal: every onboarded `Component` shows up as a Backstage catalog entity, with its
[Kubernetes plugin](https://backstage.io/docs/features/kubernetes/overview/) surfacing
the live objects belonging to it (Deployments, the owned `GitHubRepository`, future
`Database`/`Queue`) on that entity's page — turning "show me everything belonging to
`payments`" from a label query into a page load.

**Current state:** `backstage` (in development) is still the stock
`@backstage/create-app` scaffold — the Kubernetes plugin is present but not yet pointed
at any real cluster, and the catalog has no real entities. Not wired up yet.

---

## 6. Operators

### Backend Operator

Predates the `Component` API — the platform's first proof-of-concept for "one CR owns
several heterogeneous children," and its results directly informed the ownership-exception
design in §2. [`taskapp-backend-operator`](https://github.com/entr0pian/backend-operator)
reconciles a `Backend` CR — image/replicas plus optional `database`/`queue` specs — into
a full set of owned resources (`ownerReference`):

- a `Deployment` + `Service`,
- an `RDSInstance` Crossplane claim (+ an `AtlasSchema` XR for inline SQL) when
  `database` is set,
- an `SQSQueue` claim when `queue` is set,
- an `ExternalSecret` wiring connection details into the Deployment.

It's the working proof that one controller can safely own both plain Kubernetes objects
and Crossplane XRs together. Toggled via `operator.enabled` per environment.

### Component Operator

[`component-operator`](https://github.com/entr0pian/component-operator) reconciles
`platform.taskapp.io/v1alpha1 Component` against the `GitHubRepository` XR, per §2 — the
first controller in the platform API layer. In development, about to be pushed.

### Release Operator (planned)

Would close the hand-edit gap in §4: reconcile a CR (e.g. a `ComponentDeployment`, per
§2) into a commit against `application-repositories/values/<service>/<env>.yaml`,
turning "release `payments` to `dev` at tag `abc123`" into a CR apply instead of a
hand-written file edit. Not built yet.
