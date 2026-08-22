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

## Database Connection Secret Contract

Before specifying the chart, the Secret it consumes needs a fixed shape.
Whatever provisions a database — today's `RDSInstance` Crossplane
composition in `helm-charts/crossplane-compositions`, a future CloudSQL
composition, or an ESO-synced externally managed secret — **MUST publish
the connection Secret with exactly these five keys**:

| Secret key | Meaning |
|---|---|
| `endpoint` | Database host/address |
| `port` | Database port |
| `username` | Connection username |
| `password` | Connection password |
| `dbname` | Database/schema name |

in a Secret named `<database-name>-database-connection-details`, in the
same namespace as the consuming workload (Secrets are namespace-scoped;
`secretKeyRef` cannot reach across namespaces).

This isn't a new invention — it's already the shape the RDS composition's
`connection-secret` `Object` resource republishes into, and the shape
`backend-operator` already reads via its `secretKeyRefEnv` helper
(`internal/controller/backend_controller.go`). This document promotes it
from "one composition's implementation detail" to a **platform contract**:
any current or future database-provisioning path is free to change
everything about *how* it provisions the underlying database (engine,
cloud, module version) — it is never free to change *what it publishes*.
The contract is enforced at exactly one layer, the
Database-provisioning composition/controller — nothing downstream
(scaffolded chart, Release controller, ApplicationSet) is ever touched
when a provisioner changes, as long as the contract holds. A manually
created Secret (e.g. for local/kind development) must conform to the same
five keys to be a valid stand-in.

Other runtime bindings get their own contract, not this one — a `redis`
or `kafka` connection Secret has a different natural shape (no `dbname`,
possibly a different auth model). "One fixed, documented shape per
binding type, owned by whatever provisions that binding" is the pattern;
the five keys above are specifically the database one.

## Scaffolded chart

The scaffolder generates the chart with database support present but
disabled by default:

```yaml
# chart/values.yaml
database:
  enabled: false
  secretName: ""
```

The chart maps the contract's five keys onto the application's own
env var names — this mapping is an application concern (what does
`payments`' code actually call these things?), so it belongs in the
chart, not in the contract:

```yaml
# chart/templates/deployment.yaml
        {{- if .Values.database.enabled }}
          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.secretName }}
                  key: endpoint
            - name: DB_PORT
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.secretName }}
                  key: port
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.secretName }}
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.secretName }}
                  key: password
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.secretName }}
                  key: dbname
        {{- end }}
```

Explicit `secretKeyRef` per variable, not a blanket `envFrom`, on
purpose: `envFrom` would import the Secret's own key names (`endpoint`,
`password`, ...) verbatim as env vars, which don't match what application
code actually reads. The five `key:` values above are fixed by the
contract and never change; the five `name:` values are the one thing a
different scaffold template (a different language's env var conventions)
would ever need to change.

If this five-line block gets copy-pasted into enough scaffolded charts,
promote it to a shared Helm named template
(`{{ include "platform.databaseEnv" . }}` in `_helpers.tpl`) — same
visibility for anyone reading the rendered chart, no per-chart drift risk.
Not required for a first version.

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
`Release` is. Resolving `database.ref` is not a string echo: `ref` names
a `Database` CR, and the controller writes *that Database's* published
connection-secret name (per the contract above,
`<database-name>-database-connection-details`) into `secretName` — so
`values-dev.yaml` never has to guess the naming convention its own
provisioner used.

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
namespace: default

source:
  repoURL: https://github.com/entr0pian/payments
  targetRevision: main
  chartPath: chart

valuesFile: values-dev.yaml
```

(`namespace` isn't in the original sketch of this file but has to live
somewhere — it's an onboarding-time identity fact like `repoURL`/
`chartPath`, not something that changes per deploy, so it belongs here
and not in `values-dev.yaml`, same as `catalog/<service>/<env>.yaml`'s
`namespace` field today.)

`values-dev.yaml` is a real Helm values file, not a wrapper around one:

```yaml
image:
  tag: 1.0.0

database:
  enabled: true
  secretName: payments-db-database-connection-details
```

The ApplicationSet reads `dev.yaml` and passes `values-dev.yaml` straight
through to Helm as a values file (`helm.valueFiles`) — it never merges or
reconstructs values field by field, and never holds a YAML values block
as a quoted string inside another YAML file.

## ApplicationSet reshape

`argocd`'s real `apps/templates/catalog-appset.yaml` today — for reference,
fetched from `main`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: taskapp-catalog
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - matrix:
        generators:
          - merge:
              mergeKeys:
                - name
              generators:
                - git:
                    repoURL: "https://github.com/entr0pian/application-repositories.git"
                    revision: main
                    files:
                      - path: "catalog/*/*.yaml"
                - git:
                    repoURL: "https://github.com/entr0pian/application-repositories.git"
                    revision: main
                    files:
                      - path: "values/*/*.yaml"
          - clusters:
              selector:
                matchLabels:
                  environment: "{{ trimSuffix \".yaml\" .path.filename }}"
  template:
    metadata:
      name: "{{.name}}"
      namespace: argocd
      annotations:
        argocd.argoproj.io/sync-wave: "5"
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      project: default
      source:
        repoURL: "{{.repoURL}}"
        targetRevision: "{{.targetRevision}}"
        path: "{{.chartPath}}"
        helm:
          releaseName: "{{.path.basename}}"
          values: "{{.values}}"
      destination:
        server: "{{.server}}"
        namespace: "{{.namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

Three things about it are specific to the `catalog/`+`values/` split layout
and don't carry over to `components/<name>/{<env>.yaml,values-<env>.yaml}`:
a `merge` generator joining two separate globs by a `name` key each file
must carry explicitly, a single-source `Application` (chart and values
live in the same repo today), and `helm.values` as a *templated string* —
the YAML-in-YAML this whole design avoids. Here's the same ApplicationSet
reshaped for the new layout:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: taskapp-catalog
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - matrix:
        generators:
          - git:
              repoURL: "https://github.com/entr0pian/application-repositories.git"
              revision: main
              files:
                - path: "components/*/*.yaml"
          - clusters:
              selector:
                matchLabels:
                  environment: "{{ trimSuffix \".yaml\" .path.filename }}"
  template:
    metadata:
      name: "{{ .path.basename }}-{{ trimSuffix \".yaml\" .path.filename }}"
      namespace: argocd
      annotations:
        argocd.argoproj.io/sync-wave: "5"
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      project: default
      sources:
        - repoURL: "{{ .source.repoURL }}"
          targetRevision: "{{ .source.targetRevision }}"
          path: "{{ .source.chartPath }}"
          helm:
            releaseName: "{{ .path.basename }}"
            valueFiles:
              - "$values/components/{{ .path.basename }}/{{ .valuesFile }}"
        - repoURL: "https://github.com/entr0pian/application-repositories.git"
          targetRevision: main
          ref: values
      destination:
        server: "{{.server}}"
        namespace: "{{.namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

What changed, and why each change is forced rather than stylistic:

- **One `git` generator instead of a `merge` of two.** `components/*/*.yaml`
  only needs to enumerate the identity files (`dev.yaml`, `prod.yaml`,
  ...) — `values-dev.yaml` is referenced by relative path from inside the
  matched file's own directory, not joined as a separate generator input.
  This also sidesteps a real bug in today's `merge` generator, documented
  in `argocd`'s own README: it does a flat top-level key lookup, not a
  nested-path walk, so every file needs an explicit flat `name: <svc>-<env>`
  field purely to be a valid join key — a structural workaround for the
  generator, not a fact about the deployment. No merge, no workaround
  field needed.
- **`sources` (plural) instead of `source`.** The chart lives in the
  component's own repo (`payments`); the values file lives in
  `application-repositories`. A single-source `Application` can't
  reference a values file from a different repo at all — this needs Argo
  CD's multi-source `Application` (`spec.sources[]`, one entry `ref:
  values`, the chart's `helm.valueFiles` pointing at it via `$values/...`).
  This is a real prerequisite to verify against the deployed Argo CD
  version, not just a template rewrite — multi-source `Application`s
  need Argo CD ≥ 2.6.
- **`helm.valueFiles` instead of `helm.values`.** A real file reference,
  resolved by Argo CD/Helm directly from `application-repositories` at
  sync time — not a Go-template string holding a YAML block, so nothing
  needs escaping and there's no `values: |` wrapper to strip.
- **Application name is computed, not read from a `name:` field.**
  `{{ .path.basename }}-{{ trimSuffix ".yaml" .path.filename }}` reproduces
  `payments-dev` from the file path alone, matching the Release CR's own
  naming (`payments-dev`) without a redundant field to keep in sync.

Two things worth flagging before this gets built, not just template
syntax:

- **`components/*/*.yaml` also matches `values-dev.yaml` itself** — it's
  in the same directory as `dev.yaml` and fits the same two-segment glob.
  This is harmless, not accidental-safe: `values-dev.yaml`'s own filename
  trims to environment `"values-dev"`, which matches no real cluster's
  `environment` label, so the outer `matrix`'s `clusters` generator drops
  that combination before it ever reaches the template — zero Applications
  generated from it. Worth a one-line comment in the real file so the next
  person doesn't "fix" the glob.
- **A `values-<env>.yaml` that doesn't exist yet is not "no overrides,"
  it's a sync error.** Today's `values: ""` default (an empty string,
  always present) means a service with no paired `values/` file just
  gets no overrides — safe by construction. `valueFiles` has no such
  fallback: if `dev.yaml` exists but `values-dev.yaml` doesn't yet (e.g.
  a service onboarded before its first `Release` ever ran), Helm fails to
  resolve the referenced file and the `Application` goes unhealthy. Either
  onboarding must always create an initial `values-<env>.yaml` alongside
  `dev.yaml` (even if near-empty), or the Release controller must be the
  thing that creates `dev.yaml` in the first place — so the two files are
  never allowed to exist independently. This needs a decision before
  implementation, not after.

## End-to-end flow

```mermaid
flowchart TD
    R["Release CR<br/>payments-dev<br/>database.ref: payments-db"] -->|reconciled by| RC["Release controller"]
    DB["Database CR<br/>payments-db"] -.->|resolved by| RC
    RC -->|writes secretName| GF["components/payments/<br/>dev.yaml + values-dev.yaml"]
    GF -->|read by| AS["ApplicationSet"]
    AS -->|chartPath + valuesFile| HC["payments Helm chart"]
    HC -->|renders 5x secretKeyRef| DEP["Deployment"]
    DEP -->|DB_HOST, DB_PORT, DB_USER,<br/>DB_PASSWORD, DB_NAME| SEC[("payments-db-database-<br/>connection-details<br/>(endpoint/port/username/<br/>password/dbname)")]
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
    RC->>RC: resolve ref → Database/payments-db's<br/>connection-secret name (the contract)
    RC->>Git: write components/payments/values-dev.yaml<br/>(database.enabled: true,<br/>secretName: payments-db-database-connection-details)
    ACD->>Git: read dev.yaml + values-dev.yaml
    ACD->>Chart: helm template --values values-dev.yaml
    Chart->>Chart: render 5x secretKeyRef<br/>(endpoint→DB_HOST, port→DB_PORT, ...)
    Note over Chart: pod picks up real DB credentials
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
  secretName: payments-db-database-connection-details

redis:
  enabled: true
  secretName: payments-redis-connection-details

kafka:
  enabled: true
  secretName: payments-kafka-connection-details

queue:
  enabled: false
```

Each binding follows the identical `enabled` + `secretName` (or
`ref`-resolved-to-`secretName`) shape at the Release/values-file level, so
the chart-side pattern (`{{- if .Values.<binding>.enabled }}`) and the
controller-side pattern (resolve `ref` → write `secretName`) are
copy-paste, not bespoke, per binding. What's *not* copy-paste is the
Secret's own key names inside `secretName` — `redis` and `kafka` each need
their own documented contract (own table of keys, own provisioning-side
"MUST publish exactly these"), the same way the Database Connection
Secret Contract section above pins down `database`'s five keys. Skipping
that step per binding is exactly how the chart ends up silently coupled
to one provisioner's field names again.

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
- **The Database Connection Secret Contract formalizes an existing,
  working pattern rather than inventing one.** `helm-charts/crossplane-compositions`'
  `RDSInstance` composition already republishes AWS's raw RDS connection
  info into an `endpoint`/`port`/`username`/`password`/`dbname`-shaped
  Secret (its `connection-secret` `Object` resource), and
  `backend-operator` already consumes exactly that shape via
  `secretKeyRefEnv`, remapping it to `DB_HOST`/`DB_PORT`/`DB_USER`/
  `DB_PASSWORD`/`DB_NAME` in `internal/controller/backend_controller.go`.
  What's new here is only naming that shape a **contract** every current
  and future database-provisioning path must honor, instead of it being
  one composition's private implementation detail that a scaffolded
  chart would otherwise have to reverse-engineer.

## Responsibilities summary

| Layer | Owns |
|---|---|
| **Database composition/controller** | Provisions the real database, publishes its connection Secret in the fixed contract shape — never anything else |
| **Scaffolder** | Defines the supported runtime integration points in the Helm chart, disabled by default |
| **Release CR** | Expresses which runtime dependencies are enabled, for a specific component + environment |
| **Release controller** | Resolves that intent (including `ref` → the provisioner's actual `secretName`), writes the corresponding values into `values-<environment>.yaml` |
| **ApplicationSet** | Reads deployment metadata, passes the adjacent values file straight to Helm |
| **Helm chart** | Maps the contract's fixed Secret keys onto the application's own env var names |
