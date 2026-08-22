# Runtime Dependency Bindings

> **Status: Planned / design.** Nothing described here is implemented yet.
> `platform-scaffolds`' `golang-service` template and the `payments` chart
> scaffolded from it currently carry no database/redis/kafka values or
> templates at all. This document is the design for the
> **Release API** named in the [roadmap](./README.md#roadmap)
> (`ComponentDeployment` or similar) and for extending the `componentRef`
> pattern to `Database`/`Queue` in
> [`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md).

## Goal

A component's Helm chart should be able to *consume* a database connection
from the moment it's scaffolded, without the platform having to know — at
scaffold time — whether a real database will ever be provisioned for it,
or in which environments. Provisioning and enablement are decided later,
per environment, through the Release API. This keeps two concerns apart
that are easy to accidentally merge:

- **Capability**: can this application consume a database connection at all?
- **Enablement**: does *this* environment's deployment of this component
  actually use one right now?

## Two responsibilities, kept separate

| Concern | Owned by | Decided |
|---|---|---|
| Capability — the chart knows how to wire a database Secret into the pod | **Scaffolder** (`platform-scaffolds`) | Once, at scaffold time |
| Enablement — this environment's deployment actually turns it on | **Release CR** + **Release controller** | Per environment, any time after |

## Scaffolded chart

The scaffolder generates the chart with database support present but
disabled by default:

```yaml
# chart/values.yaml
database:
  enabled: false
  secretName: ""
```

The chart already knows how to expose the database Secret to the
application pod once `database.enabled` is set:

```yaml
# chart/templates/deployment.yaml
{{- if .Values.database.enabled }}
envFrom:
  - secretRef:
      name: {{ .Values.database.secretName }}
{{- end }}
```

The scaffolder's job stops here — it makes the application *capable* of
consuming a database connection. It does not imply a database exists, and
it does not reach into any environment's deployment config.

## Release CR

Database enablement is expressed later, per environment, through the
Release API — following the same `spec.componentRef.name` correlation
rule as every other related resource in
[`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md#authoritative-relationship):

```yaml
apiVersion: platform.taskapp.io/v1alpha1
kind: Release
metadata:
  name: payments-dev
  labels:
    platform.taskapp.io/component: payments
spec:
  componentRef:
    name: payments
  environment: dev
  version: 1.0.0

  database:
    enabled: true
    ref: payments-db
```

The Release controller resolves this platform-level intent and updates
the GitOps repository Argo CD watches — it is the only writer that
translates Release intent into Helm values; nothing upstream of it needs
to know Helm exists, and nothing downstream of it needs to know what a
`Release` is.

## GitOps file layout

Each component/environment pair gets two adjacent files:

```text
components/
└── payments/
    ├── dev.yaml
    └── values-dev.yaml
```

`dev.yaml` carries deployment metadata for the ApplicationSet — where the
chart lives, nothing about what's inside it:

```yaml
component: payments
environment: dev

source:
  repoURL: https://github.com/entr0pian/payments
  targetRevision: main
  chartPath: chart

valuesFile: values-dev.yaml
```

`values-dev.yaml` is a real Helm values file, not a wrapper around one:

```yaml
image:
  tag: 1.0.0

database:
  enabled: true
  secretName: payments-db
```

The ApplicationSet reads `dev.yaml` and passes `values-dev.yaml` straight
through to Helm as a values file (`helm.valueFiles`) — it never merges or
reconstructs values field by field, and never holds a YAML values block
as a quoted string inside another YAML file.

## End-to-end flow

```mermaid
flowchart TD
    R["Release CR<br/>payments-dev"] -->|reconciled by| RC["Release controller"]
    RC -->|writes| GF["components/payments/<br/>dev.yaml + values-dev.yaml"]
    GF -->|read by| AS["ApplicationSet"]
    AS -->|chartPath + valuesFile| HC["payments Helm chart"]
    HC -->|renders| DEP["Deployment"]
    DEP -->|envFrom secretRef| SEC[("database Secret<br/>payments-db")]
```

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Rel as Release/payments-dev
    participant RC as Release controller
    participant Git as GitOps repo
    participant ACD as ApplicationSet
    participant Chart as payments chart

    Dev->>Rel: apply Release (database.enabled=true, ref=payments-db)
    RC->>Rel: watch
    RC->>Git: write components/payments/values-dev.yaml<br/>(database.enabled: true, secretName: payments-db)
    ACD->>Git: read dev.yaml + values-dev.yaml
    ACD->>Chart: helm template --values values-dev.yaml
    Chart->>Chart: render envFrom secretRef
    Note over Chart: pod picks up payments-db Secret
```

The controller owns the *translation* step only (Release intent → Helm
values). Everything before it (`Component`, `Release`) stays Helm-agnostic;
everything after it (`ApplicationSet`, chart) stays Release-agnostic — the
ApplicationSet has no idea `database.enabled` means anything, it's just a
key in a values file.

## Extending to more runtime bindings

The same mechanism generalizes to any runtime dependency without touching
the ApplicationSet or the translation architecture — only the Release
spec, the controller's field mapping, and the chart's own template grow:

```yaml
# values-dev.yaml, further down the roadmap
database:
  enabled: true
  secretName: payments-db

redis:
  enabled: true
  secretName: payments-redis

kafka:
  enabled: true
  secretName: payments-kafka

queue:
  enabled: false
```

Each binding follows the identical `enabled` + `secretName` (or
`ref`-resolved-to-`secretName`) shape, so the chart-side pattern
(`{{- if .Values.<binding>.enabled }}`) and the controller-side pattern
(resolve `ref` → write `secretName`) are copy-paste, not bespoke, per
binding.

## Design rationale

- **No YAML embedded inside YAML.** `values-dev.yaml` is a real Helm
  values file on disk, referenced by path (`valuesFile`) — not a string
  value holding a block of YAML text inside another YAML document.
- **No field-by-field translation layer in the ApplicationSet.** The
  ApplicationSet's only job is "read metadata, hand the values file to
  Helm." It does not know what `database.enabled` means, so adding a new
  binding never requires an ApplicationSet change.
- **The Release API stays implementation-agnostic.** `spec.database.ref`
  is a platform-level reference, not a Helm value name — the Release
  controller is the one place that knows `ref` resolves to
  `secretName`, so that mapping can change without changing the CR shape.

## Relationship to what exists today

Two things already running in this stack are directly relevant context
for whoever builds this, and worth resolving explicitly rather than
discovering by surprise mid-implementation:

- **`application-repositories` already tried a CR + controller that
  writes into a GitOps repo, and retired it.** The `ApplicationRepository`
  CR, reconciled by
  [`application-repository-operator`](https://github.com/entr0pian/application-repository-operator),
  patched structured keys into `argocd`'s values files via the GitHub API
  — the same shape this document proposes for `Release`. It was replaced
  by the current direct-PR, no-CR, no-operator `catalog/`/`values/` model
  (see that repo's README `## History` section). The operator's code still
  exists but isn't deployed anywhere. That doesn't mean this design is
  wrong — a controller closing the "no automated `values/` writer" gap
  called out in the [README](./README.md#multi-cluster-delivery) is
  explicitly on the roadmap — but the prior attempt's shape should inform
  this one (conflict retries, GitHub-token write access scoping, the
  operator being a single centralized writer) rather than being
  rediscovered from scratch.
- **Today's `taskapp-catalog` ApplicationSet already merges `catalog/` and
  `values/` by a `name` key** (`argocd`'s `apps/templates/catalog-appset.yaml`,
  an ApplicationSet `merge` generator), and passes the values file's
  content through as a *string* (`helm.values: "{{.values}}"`), where that
  string is itself a YAML block scalar (`values: |`) embedded inside
  `values/<service>/<env>.yaml`. That's the YAML-inside-YAML pattern this
  document explicitly avoids. Moving to `valuesFile` + `helm.valueFiles`
  (a real file reference, no merge generator, no string-embedded YAML) is
  a strict improvement over the current mechanism, not just a database-specific
  addition — worth landing even before any runtime binding uses it.
- **Naming.** This document uses `Release` per the design as given, which
  resolves the `ComponentDeployment` **or similar** naming left open in
  the [roadmap](./README.md#roadmap). If `Release` becomes the settled
  name, `PLATFORM_API_ARCHITECTURE.md`'s references to `ComponentDeployment`
  should be reconciled with it so the two docs don't describe what reads
  as two different resources.

## Responsibilities summary

| Layer | Owns |
|---|---|
| **Scaffolder** | Defines the supported runtime integration points in the Helm chart, disabled by default |
| **Release CR** | Expresses which runtime dependencies are enabled, for a specific component + environment |
| **Release controller** | Resolves that intent, writes the corresponding values into `values-<environment>.yaml` |
| **ApplicationSet** | Reads deployment metadata, passes the adjacent values file straight to Helm |
| **Helm chart** | Converts values into Kubernetes config — Secret references, environment variables |
