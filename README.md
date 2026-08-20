# Internal Developer Platform

A Kubernetes-native platform engineering project exploring how higher-level developer
APIs can orchestrate repository creation, infrastructure provisioning, application
deployment, and multi-cluster GitOps delivery — so that onboarding a new piece of
software is "apply a CR," not "hand-assemble Terraform, Helm, and Argo CD config." A
small task-management app (`backend` / `frontend`) is the reference workload used to
exercise the platform end-to-end.

This repo (`platform-architecture`) is the platform's architecture hub: the
[resource model](./PLATFORM_API_ARCHITECTURE.md) plus this overview. The implementation
lives across the repos in the [map below](#repository-map).

**Key capabilities**

- **Self-service software onboarding** through a `Component` API, reconciled by a Go
  ([Kubebuilder](https://book.kubebuilder.io/)) operator
- **Automated repository provisioning and scaffolding** — a new GitHub repo, seeded from
  a versioned template, created from a single CR
- **Infrastructure as Kubernetes APIs** via [Crossplane](https://www.crossplane.io/)
  Compositions, so infra is `kubectl apply`, not a console click
- **Multi-cluster GitOps delivery** with [Argo CD](https://argo-cd.readthedocs.io/)
  ApplicationSets across `dev`, `prod`, and a `management` control-plane cluster
- **Supporting cluster infrastructure**: Prometheus/Grafana observability, KEDA
  autoscaling, Atlas schema migrations, External Secrets
- **[Backstage](https://backstage.io/)** (planned) as the eventual developer-facing
  catalog and single pane of glass

---

## Architecture

```mermaid
flowchart TD
    Dev(["Developer"]) --> C["Component CR"]
    BS["Backstage catalog (planned)"] -.-> C

    C -->|reconciled by| CO["component-operator"]
    CO -->|owns| GHR["GitHubRepository XR"]
    CO -->|owns| SR["ScaffoldRequest"]

    subgraph XP["Crossplane"]
        GHR
    end

    GHR --> GH[("GitHub repository")]
    SR --> SO["scaffold-operator"]
    SO -->|renders template, one commit| GH

    GH -.->|"manual onboarding PR (today)"| AR["application-repositories<br/>(catalog + values)"]
    AR --> ACD["Argo CD<br/>ApplicationSets"]
    ACD --> DEVC[("dev cluster")]
    ACD --> PRODC[("prod cluster")]
```

Solid arrows are automated and deployed today; the dashed arrows are the two points
where a human is still in the loop — Backstage isn't wired to create `Component`
resources yet, and there's no operator that turns a scaffolded repo into an
`application-repositories` onboarding PR (see [Roadmap](#roadmap)). Everything else in
the diagram is real: `component-operator` and `scaffold-operator` are both running in
the `management` cluster today.

---

## How It Works

What happens between "a developer wants a new service" and "it's running in `dev`":

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant CO as component-operator
    participant XP as Crossplane
    participant GH as GitHub
    participant SO as scaffold-operator
    participant AR as application-repositories
    participant ACD as Argo CD

    Dev->>CO: apply Component/payments
    CO->>XP: create owned GitHubRepository XR
    XP->>GH: provision repository
    CO->>SO: create ScaffoldRequest (repo Ready)
    SO->>GH: render platform-scaffolds template, commit
    Note over Dev,AR: Manual today — no operator does this yet
    Dev->>AR: PR: catalog/values entry for the service
    ACD->>AR: read catalog + values
    ACD->>ACD: sync Application to dev / prod
```

The first half of this flow (`Component` → repository → scaffold) is fully automated.
The second half (getting the new repo into `application-repositories` so Argo CD can
find it) is still a hand-written PR — the same gap called out in
[Multi-Cluster Delivery](#multi-cluster-delivery).

---

## Platform APIs

A small API layer above raw Crossplane/Kubernetes resources: onboarding new software is
"create a CR," not "hand-author a Composition claim." Full rules, including the two
named exceptions below, live in [`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md).

`Component` is deliberately just an identity record (name, owner, repository) — every
related capability is its own CR, correlated back via `spec.componentRef.name`, rather
than a field on `Component`. That keeps databases, deployments, and queues free to
evolve independently instead of turning `Component` into a monolithic orchestration API.

```mermaid
flowchart LR
    CD["ComponentDeployment"] -->|componentRef| Comp["Component"]
    DB["Database"] -->|componentRef| Comp
    Q["Queue"] -->|componentRef| Comp
    Comp -->|owns| GHR["GitHubRepository XR"]
    Comp -->|owns| SR["ScaffoldRequest"]
```

Two deliberate, explicitly-documented exceptions to "no ownership, no orchestration" — both
owned via `ownerReference`, so deleting a `Component` cascades to both:

- **`GitHubRepository`** — `Component` creates *and owns* it, because a component's source
  repo is intrinsic to its identity, not an optional capability. Deleting a `Component`
  therefore cascades to deleting the real GitHub repo.
- **`ScaffoldRequest`** — `Component` creates *and owns* it once the repo is ready. It's
  cascade-deleted along with the `Component` and its repo, so there's no independent
  audit-record lifecycle once either is gone.

**Abstraction boundary** — a developer only ever touches the top layer:

| Layer | Examples |
|---|---|
| Developer API | `Component`, `ComponentDeployment`, `Database`, `Queue` |
| Implementation API | `GitHubRepository` XR, `RDSInstance` XR, `SQSQueue` XR |
| Provider API | Crossplane managed resources |
| External systems | GitHub, AWS, Kubernetes |

---

## Architecture Principles

**Kubernetes-native APIs** — platform capabilities are exposed as CRDs, not as a bespoke
CLI or web form. A developer already fluent in `kubectl` doesn't need to learn a
separate platform tool.

**Operators as orchestrators** — higher-level controllers coordinate platform
capabilities while keeping each responsibility in its own controller. `component-operator`
provisions identity/repository; `scaffold-operator` renders templates; neither reaches
into the other's job.

**GitOps for deployment state** — desired deployment state lives in
`application-repositories`, and Argo CD reconciles it into target clusters. No `kubectl
apply` against a live cluster for application delivery, and no cluster URLs hardcoded
anywhere — clusters are matched purely by an `environment` label.

**Crossplane for infrastructure APIs** — Compositions expose reusable infrastructure
abstractions (a GitHub repo, eventually a database or queue) as Kubernetes CRs instead of
requiring application teams to manage cloud-specific resources directly.

**Separation of concerns** — orchestration (`component-operator`), repository
provisioning (Crossplane), repository scaffolding (`scaffold-operator`), infrastructure
provisioning (Crossplane), deployment configuration (`application-repositories`), and
GitOps reconciliation (Argo CD) are six different systems on purpose, joined only by
`componentRef` and Git.

---

## Platform Components

| Component | Does | Status |
|---|---|---|
| **component-operator** | Reconciles `Component` → owned `GitHubRepository` XR, creates `ScaffoldRequest` | Implemented — deployed to `management` |
| **scaffold-operator** | Executes `ScaffoldRequest`: renders a `platform-scaffolds` template into the new repo as one commit | Implemented — deployed to `management` |
| **platform-scaffolds** | Versioned repository templates (`golang-service` today) | Implemented — one template, used in production |
| **crossplane-compositions** | Crossplane `Configuration` packages, released as OCI artifacts | Implemented — `GitHubRepository` package |
| **backend-operator** | Alternative `Backend` CR → Deployment/Service/RDSInstance/SQSQueue reconciler | Implemented — code-complete, disabled in every environment today |
| **Argo CD + ApplicationSets** | GitOps delivery across `dev`/`prod`/`management` | Implemented |
| **Backstage** | Developer portal / software catalog | Planned — stock `create-app` scaffold, Kubernetes plugin not wired to any cluster or entity |

`backend-operator` predates the `Component` API — it was the platform's first
proof-of-concept for "one CR owns several heterogeneous children," and its results
directly informed the ownership-exception design above. It's fully built but currently
toggled off (`operator.enabled: false`) everywhere; the `backend` component runs off the
plain Helm chart instead.

---

## Repository Map

| Repository | Responsibility |
|---|---|
| [platform-architecture](https://github.com/entr0pian/platform-architecture) | This repo — architecture overview and the `Component` resource model |
| [component-operator](https://github.com/entr0pian/component-operator) | Reconciles `Component` → owned `GitHubRepository` XR, creates `ScaffoldRequest` |
| [scaffold-operator](https://github.com/entr0pian/scaffold-operator) | Executes `ScaffoldRequest` against a `platform-scaffolds` template |
| [platform-scaffolds](https://github.com/entr0pian/platform-scaffolds) | Versioned application-repository templates |
| [crossplane-compositions](https://github.com/entr0pian/crossplane-compositions) | Crossplane `Configuration` packages, published as OCI artifacts |
| [application-repositories](https://github.com/entr0pian/application-repositories) | GitOps source of truth — `catalog/`, `infra/`, `packages/` |
| [argocd](https://github.com/entr0pian/argocd) | Bootstraps the 3 ApplicationSets; no per-app config lives here |
| [backend-operator](https://github.com/entr0pian/backend-operator) | Alternative `Backend` CR reconciler — built, not currently enabled |
| [backstage](https://github.com/entr0pian/backstage) | Planned developer portal — early scaffold |
| [helm-charts](https://github.com/entr0pian/helm-charts) | Helm charts for every app + cluster-infrastructure component |
| [backend](https://github.com/entr0pian/backend) / [frontend](https://github.com/entr0pian/frontend) | Reference workload used to exercise the platform end-to-end |

---

## Multi-Cluster Delivery

Three [kind](https://kind.sigs.k8s.io/) clusters. A single, centralized Argo CD instance
runs on `management` and reaches *out* to `dev`/`prod` — there's no per-environment Argo
CD install, and no cluster URL is hardcoded anywhere. Each cluster is registered with an
`environment: <name>` label on its cluster Secret, which is the only thing tying GitOps
config to a physical cluster.

[`argocd`](https://github.com/entr0pian/argocd) itself does almost nothing beyond
bootstrapping three ApplicationSets that read directly from
[`application-repositories`](https://github.com/entr0pian/application-repositories):

| ApplicationSet | Reads | Generates |
|---|---|---|
| `taskapp-catalog` | `catalog/<service>/<env>.yaml` | one Application per onboarded service × environment |
| `taskapp-infra` | `infra/<component>/<env>.yaml` | one per cluster-infra component × environment |
| `taskapp-packages` | `packages/<package>/<env>.yaml` | one per Crossplane platform-API package × environment |

```
application-repositories/catalog/backend/dev.yaml   (identity: repo, chart, namespace)
application-repositories/values/backend/dev.yaml    (what changes every deploy: image tag)
        ↓  taskapp-catalog ApplicationSet: merges catalog+values by name,
        ↓  matrixes against Argo CD's registered clusters by `environment` label
Argo CD Application "backend-dev" → synced to the `dev` cluster
```

Identity (`catalog/`/`infra/`) and deploy-time values are split on purpose, so CI write
access can eventually be scoped to `values/` alone. **Known gap:** CI no longer
auto-writes image tags into `values/` — that mechanism was retired and not yet replaced,
so it's hand-edited today. A planned release operator (see [Roadmap](#roadmap)) is meant
to close this.

---

## Infrastructure Provisioning

Crossplane turns cloud/external infrastructure into Kubernetes CRs. A `Composition` maps
a namespaced XR onto real provider resources, so provisioning is `kubectl apply`, not a
console click. Compositions ship as versioned OCI packages from
[`crossplane-compositions`](https://github.com/entr0pian/crossplane-compositions) and are
deployed by the `taskapp-packages` ApplicationSet — publishing a new package version
never deploys it anywhere by itself; only editing its `application-repositories` package
file does.

Today's implemented package is `GitHubRepository` (backs the `Component` ownership
exception above). Older RDS/SQS compositions, used by `backend-operator` when enabled,
predate this OCI/namespaced-XR model and stay cluster-scoped until reworked into the
same pattern.

Supporting cluster infrastructure, deployed the same GitOps way through the
`taskapp-infra` ApplicationSet:

| Infra component | Purpose |
|---|---|
| kube-prometheus-stack | Cluster + platform observability (Prometheus, Grafana) |
| KEDA | Event-driven autoscaling |
| Atlas Operator | Declarative schema migrations (backs `backend-operator`'s `AtlasSchema`) |
| External Secrets | Syncs AWS Secrets Manager into cluster Secrets |

---

## Project Status

| Capability | Status |
|---|---|
| `Component` API | **Implemented** — `component-operator` deployed and reconciling in `management` |
| GitHub repository provisioning | **Implemented** — Crossplane `GitHubRepository` XR, owned by `Component` |
| Repository scaffolding | **Implemented** — `scaffold-operator` deployed; one template (`golang-service`) live |
| Multi-cluster Argo CD delivery | **Implemented** — 3 ApplicationSets across dev/prod/management |
| Crossplane infrastructure APIs | **Implemented** — `GitHubRepository` on the OCI/namespaced-XR model; legacy RDS/SQS pending rework |
| `backend` Kubebuilder operator | **Implemented**, disabled in every environment today |
| Automated `application-repositories` onboarding | **Planned** — currently a hand-written PR after scaffolding |
| `ComponentDeployment` / release API | **Planned** — would also close the CI write-back gap |
| Backstage developer portal | **Planned** — scaffolded only, not wired to the cluster or catalog |

---

## Roadmap

- **Release API** (`ComponentDeployment` or similar) to replace hand-edited `values/*.yaml` files
  — design in [`RUNTIME_DEPENDENCIES.md`](./RUNTIME_DEPENDENCIES.md)
- **Onboarding automation** — close the gap between a scaffolded repo and its `application-repositories` entry
- **Backstage integration** — real catalog entities backed by `Component`, Kubernetes plugin wired to live objects
- **More scaffold templates** beyond `golang-service`
- **Database / Queue APIs** — extend the `componentRef` pattern beyond `GitHubRepository`
- **Rework legacy RDS/SQS Compositions** onto the namespaced-XR/OCI model
- **Policy and governance** once more than one team is onboarding components

---

## Documentation

- [`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md) — the full `Component`
  resource model: relationship rules, the ownership/creation exceptions, and their
  cascade-delete consequences
- [`RUNTIME_DEPENDENCIES.md`](./RUNTIME_DEPENDENCIES.md) — design for the `Release` API:
  how scaffolded charts carry disabled-by-default runtime bindings (database, and later
  redis/kafka/queue) that a `Release` CR enables per environment
- [`platform-scaffolds`](https://github.com/entr0pian/platform-scaffolds) — scaffold
  manifest format and the templates it ships
- [`application-repositories`](https://github.com/entr0pian/application-repositories) —
  exact file shape for onboarding a service, infra component, or package
