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

Before specifying the chart, the Secret it consumes needs a fixed *shape*
— not a fixed *name*. Whatever provisions a database — today's
`RDSInstance` Crossplane composition in `helm-charts/crossplane-compositions`,
a future CloudSQL composition, or an ESO-synced externally managed secret
— **MUST publish a connection Secret with exactly these five keys**:

| Secret key | Meaning |
|---|---|
| `endpoint` | Database host/address |
| `port` | Database port |
| `username` | Connection username |
| `password` | Connection password |
| `dbname` | Database/schema name |

The contract stops at the keys. It does **not** mandate a naming
convention such as `<database-name>-database-connection-details` — a
provisioner is free to name the Secret however its own tooling prefers.
What it must do instead is publish a pointer to that Secret through
`Database.status`:

```yaml
apiVersion: platform.taskapp.io/v1alpha1
kind: Database
metadata:
  name: payments-db
  labels:
    platform.taskapp.io/component: payments
spec:
  componentRef:
    name: payments
status:
  connectionSecretRef:
    name: payments-db-connection
    namespace: payments
```

> A Database provisioner is free to choose how the Secret is named, but
> it MUST publish a Secret reference through `Database.status.connectionSecretRef`,
> and the referenced Secret MUST conform to the database connection Secret
> key contract.

This is a deliberate departure from naming-convention-as-contract: a
fixed name string is itself an implicit coupling — the moment two
provisioners disagree on it, or one needs to change it, every consumer
that reconstructs the name from a pattern breaks silently, with no error
until a pod fails to start. A `status` field is the platform's own
mechanism for "here is where the thing you asked for actually ended up,"
and it's exactly how Crossplane XRs already report where their own
composed resources landed — reusing that mechanism here is a smaller,
more consistent addition than inventing a naming rule everything else has
to honor forever.

Namespace is part of the same problem. A Kubernetes `secretKeyRef` cannot
reach across namespaces, so the Secret named in `connectionSecretRef`
**must already be sitting in the workload's own namespace** by the time a
Release enables it — nothing in this flow copies Secrets between
namespaces. That responsibility belongs to whatever creates the Secret:
the Database-provisioning composition/controller must publish (or
republish — the same way the RDS composition's `connection-secret`
`Object` resource already does today) directly into the target
namespace, never into some shared or provider-internal one.
`Database.status.connectionSecretRef.namespace` is therefore not
free-form — it must equal the environment's own `namespace` (the same
value `environments/<env>.yaml` declares below), and the Release
controller should treat a mismatch as a hard error rather than writing a
`secretName` that can never actually resolve at runtime.

None of this is a new invention for the *keys* — it's already the shape
the RDS composition's `connection-secret` `Object` resource republishes
into, and the shape `backend-operator` already reads via its
`secretKeyRefEnv` helper (`internal/controller/backend_controller.go`).
This document promotes that key shape from "one composition's
implementation detail" to a **platform contract**. The Secret's *name*
was never worth standardizing the same way: provisioners already
disagree on naming today (Crossplane's own internal connection secret
vs. the republished app-facing one carry different names in the same
composition), and forcing one convention onto every provisioner just
relocates the coupling from "the chart knows the shape" (fine,
documented, stable) to "the chart knows the name" (a string every
current and future provisioner would have to agree to forever).
`backend-operator` itself hardcodes exactly this kind of naming
convention today (`connSecretName()` computes `{rdsXRName}-database-connection-details`
directly, rather than reading it from anywhere) — a reasonable choice
when there was only ever one provisioner, but precisely the coupling
`Database.status.connectionSecretRef` is meant to remove going forward.

Other runtime bindings get their own key contract, not this one — a
`redis` or `kafka` connection Secret has a different natural shape (no
`dbname`, possibly a different auth model). "One fixed, documented key
shape per binding type, resolved through that binding's own resource's
status, owned by whatever provisions it" is the pattern; the five keys
above are specifically the database one.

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
would ever need to change. Note that `.Values.database.secretName` is
just a plain string by the time it reaches the chart — whatever
`Database.status.connectionSecretRef.name` actually was gets resolved
upstream, by the Release controller (see [Release CR](#release-cr)
below); the chart never looks the name up itself.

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
[`PLATFORM_API_ARCHITECTURE.md`](./PLATFORM_API_ARCHITECTURE.md#authoritative-relationship).
Runtime dependencies live under a single `spec.bindings` field, not as
top-level `spec` fields — this is the stable namespace the API grows into
as more binding types (`redis`, `kafka`, `queue`, ...) get added, without
`Release`'s own spec shape changing every time one does:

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

  bindings:
    database:
      enabled: true
      ref: payments-db
```

The Release controller resolves this platform-level intent and updates
the GitOps repository Argo CD watches — it is the only writer that
translates Release intent into Helm values; nothing upstream of it needs
to know Helm exists, and nothing downstream of it needs to know what a
`Release` is.

Resolving `spec.bindings.database.ref` is a lookup chain, never a string
transform:

```text
Release.spec.bindings.database.ref
        ↓
Database CR
        ↓
Database.status.connectionSecretRef
        ↓
values-<env>.yaml database.secretName
```

`ref: payments-db` names a `Database` CR — the controller `GET`s
`Database/payments-db`, reads its `status.connectionSecretRef.name`
(and verifies `.namespace` matches the target environment's own
`namespace`, per the contract above), and writes *that* string into
`secretName`. **The Release controller must never reconstruct or guess
the Secret name from the `Database` resource's own name** —
`ref: payments-db` and `secretName: payments-db-connection` are
deliberately different strings throughout this document to make that
point concrete: nothing about `payments-db-connection` is derivable from
`payments-db` without actually reading `Database.status`.

## GitOps file layout

Each component/environment pair gets two files, in two different
subdirectories — not two adjacently-named files in one directory:

```text
components/
└── payments/
    ├── environments/
    │   ├── dev.yaml
    │   └── prod.yaml
    └── values/
        ├── dev.yaml
        └── prod.yaml
```

The split isn't cosmetic — it's what lets the ApplicationSet's generator
glob target deployment metadata *only*, structurally, rather than
matching a values file it then has to be trusted not to act on (see
[ApplicationSet reshape](#applicationset-reshape) below). The invariant
to keep in mind everywhere else in this document:

```text
components/<component>/environments/<environment>.yaml   → consumed by the ApplicationSet generator
components/<component>/values/<environment>.yaml         → consumed by Helm
```

The values file must never itself be treated as a generator input.

`components/payments/environments/dev.yaml` carries deployment metadata
for the ApplicationSet — where the chart lives, nothing about what's
inside it:

```yaml
component: payments
environment: dev
namespace: payments

source:
  repoURL: https://github.com/entr0pian/payments
  targetRevision: main
  chartPath: chart
```

There's no `valuesFile` field pointing at the paired values file — the
path is a pure structural convention (same component, same environment,
fixed `values/` subdirectory), so the ApplicationSet derives it without
needing to read it out of the metadata file first.

`components/payments/values/dev.yaml` is a real Helm values file, not a
wrapper around one:

```yaml
image:
  tag: 1.0.0

database:
  enabled: true
  secretName: payments-db-connection
```

The ApplicationSet reads `environments/dev.yaml` for metadata and passes
`values/dev.yaml` straight through to Helm as a values file
(`helm.valueFiles`) — it never merges or reconstructs values field by
field, and never holds a YAML values block as a quoted string inside
another YAML file.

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
and don't carry over to `components/<name>/{environments,values}/<env>.yaml`:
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
                - path: "components/*/environments/*.yaml"
          - clusters:
              selector:
                matchLabels:
                  environment: "{{ .environment }}"
  template:
    metadata:
      name: "{{ index .path.segments 1 }}-{{ .environment }}"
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
            releaseName: "{{ index .path.segments 1 }}"
            valueFiles:
              - "$values/components/{{ index .path.segments 1 }}/values/{{ .environment }}.yaml"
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

- **One `git` generator instead of a `merge` of two.** `components/*/environments/*.yaml`
  only needs to enumerate the identity files (`dev.yaml`, `prod.yaml`,
  ...) — the paired values file is referenced by a structural path
  convention, not joined as a separate generator input. This also
  sidesteps a real bug in today's `merge` generator, documented in
  `argocd`'s own README: it does a flat top-level key lookup, not a
  nested-path walk, so every file needs an explicit flat `name: <svc>-<env>`
  field purely to be a valid join key — a structural workaround for the
  generator, not a fact about the deployment. No merge, no workaround
  field needed.
- **The generator glob targets metadata files only, by construction.**
  `files: [{path: "components/*/environments/*.yaml"}]` cannot match
  anything under a sibling `components/<name>/values/` directory — the
  two file kinds live at genuinely different paths, not just differently
  *named* paths in the same directory.
- **Component name comes from `{{ index .path.segments 1 }}`, not
  `.path.basename`.** For a nested path like
  `components/payments/environments/dev.yaml`, `.path.basename` — the
  directory *immediately* containing the file — resolves to
  `"environments"`, not `"payments"`. That field only picked out the
  component correctly in the old, shallower `catalog/<service>/<env>.yaml`
  layout; it doesn't survive adding a directory level. `.path.segments`
  is the indexed list of path components (`["components", "payments",
  "environments"]` for this file's directory, in `goTemplate: true`
  mode); segment `1` is always the component name, however deep
  `environments/`/`values/` nest things beneath it.
- **Cluster matching reads `.environment` directly** — the file's own
  declared field — instead of re-deriving it from the filename via
  `trimSuffix ".yaml" .path.filename`. Now that `environment: dev` is a
  guaranteed field in every `environments/<env>.yaml` (see
  [GitOps file layout](#gitops-file-layout) above), trusting the field is
  strictly more robust than re-parsing it from the filename a second
  time — the two could only diverge if a file were misnamed relative to
  its own declared `environment`, which is exactly the class of bug
  reading the field avoids.
- **`sources` (plural) instead of `source`, and `helm.valueFiles`
  instead of `helm.values`.** The chart lives in the component's own repo
  (`payments`); the values file lives in `application-repositories`. A
  single-source `Application` can't reference a values file from a
  different repo at all — this needs Argo CD's multi-source `Application`
  (`spec.sources[]`, one entry `ref: values`, the chart's
  `helm.valueFiles` pointing at it via `$values/...`), and a real file
  reference instead of a Go-template string holding a YAML block. This is
  a real prerequisite to verify against the deployed Argo CD version, not
  just a template rewrite — multi-source `Application`s need Argo CD ≥
  2.6.
- **Application name is computed, not read from a `name:` field.**
  `{{ index .path.segments 1 }}-{{ .environment }}` reproduces
  `payments-dev` from the file's path and content alone, matching the
  Release CR's own naming (`payments-dev`) without a redundant field to
  keep in sync.

Two things worth flagging before this gets built, not just template
syntax:

- **The old glob-overlap risk is gone by construction, not by luck.** The
  previous single-directory layout (`components/<name>/{<env>.yaml,values-<env>.yaml}`)
  relied on the outer `clusters` matrix silently dropping a false-positive
  match on the values file (its trimmed filename matched no real
  environment label). Splitting into sibling `environments/`/`values/`
  directories removes that reliance entirely — `components/*/environments/*.yaml`
  structurally cannot match anything under `components/<name>/values/`,
  so there's nothing left to filter.
- **A `values/<env>.yaml` that doesn't exist yet is not "no overrides,"
  it's a sync error.** Today's `values: ""` default (an empty string,
  always present in the identity file) means a service with no paired
  `values/` file just gets no overrides — safe by construction.
  `valueFiles` has no such fallback: if `environments/dev.yaml` exists
  but `values/dev.yaml` doesn't yet (e.g. a service onboarded before its
  first `Release` ever ran), Helm fails to resolve the referenced file
  and the `Application` goes unhealthy. Either onboarding must always
  create an initial `values/<env>.yaml` alongside `environments/<env>.yaml`
  (even if near-empty), or the Release controller must be the thing that
  creates `environments/<env>.yaml` in the first place — so the two files
  are never allowed to exist independently. This needs a decision before
  implementation, not after.

## End-to-end flow

```mermaid
flowchart TD
    R["Release CR<br/>payments-dev<br/>spec.bindings.database.ref: payments-db"] -->|reconciled by| RC["Release controller"]
    DB["Database CR<br/>payments-db<br/>status.connectionSecretRef"] -.->|GET + resolved by| RC
    RC -->|writes secretName| GF["components/payments/<br/>environments/dev.yaml (unchanged)<br/>values/dev.yaml (written)"]
    GF -->|environments/*.yaml read by| AS["ApplicationSet"]
    AS -->|chartPath + values/dev.yaml| HC["payments Helm chart"]
    HC -->|renders 5x secretKeyRef| DEP["Deployment"]
    DEP -->|DB_HOST, DB_PORT, DB_USER,<br/>DB_PASSWORD, DB_NAME| SEC[("payments-db-connection<br/>(endpoint/port/username/<br/>password/dbname)")]
```

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Rel as Release/payments-dev
    participant RC as Release controller
    participant DBCR as Database/payments-db
    participant Git as GitOps repo
    participant ACD as ApplicationSet
    participant Chart as payments chart

    Dev->>Rel: apply Release (bindings.database.enabled=true, ref=payments-db)
    RC->>Rel: watch
    RC->>DBCR: GET Database/payments-db
    DBCR-->>RC: status.connectionSecretRef = {name: payments-db-connection, namespace: payments}
    RC->>Git: write components/payments/values/dev.yaml<br/>(database.enabled: true,<br/>secretName: payments-db-connection)
    ACD->>Git: read environments/dev.yaml + values/dev.yaml
    ACD->>Chart: helm template --values values/dev.yaml
    Chart->>Chart: render 5x secretKeyRef<br/>(endpoint→DB_HOST, port→DB_PORT, ...)
    Note over Chart: pod picks up real DB credentials
```

The controller owns the *translation* step only (Release intent → Helm
values). Everything before it (`Component`, `Release`, `Database`) stays
Helm-agnostic; everything after it (`ApplicationSet`, chart) stays
Release-agnostic — the ApplicationSet has no idea `database.enabled`
means anything, it's just a key in a values file.

## Extending to more runtime bindings

The same mechanism generalizes to any runtime dependency without touching
the ApplicationSet or the translation architecture — only `spec.bindings`,
the controller's per-binding resolution, and the chart's own template
grow:

```yaml
spec:
  bindings:
    database:
      enabled: true
      ref: payments-db

    redis:
      enabled: true
      ref: payments-cache

    kafka:
      enabled: true
      ref: payments-events
```

```yaml
# components/payments/values/dev.yaml, further down the roadmap
database:
  enabled: true
  secretName: payments-db-connection

redis:
  enabled: true
  secretName: payments-cache-creds

kafka:
  enabled: true
  secretName: payments-events-auth

queue:
  enabled: false
```

The `secretName`s above are deliberately unrelated-looking strings, not
`payments-<binding>-connection-details` variants — that's the point: each
one came from that binding's own resource's status, not from a pattern.
Each binding follows the identical `enabled` + `ref` shape under
`spec.bindings`, and the identical `enabled` + `secretName` shape in the
values file, so the chart-side pattern (`{{- if .Values.<binding>.enabled }}`)
and the controller-side pattern (resolve `ref` → some CR → its own
status → `secretName`) are copy-paste, not bespoke, per binding. What's
*not* copy-paste is the Secret's own key names inside `secretName` —
`redis` and `kafka` each need their own documented key contract (own
table of keys, own "MUST publish exactly these"), the same way the
[Database Connection Secret Contract](#database-connection-secret-contract)
above pins down `database`'s five keys. Skipping that step per binding is
exactly how the chart ends up silently coupled to one provisioner's field
names again — the naming-convention mistake this document just spent two
sections undoing for `database` specifically.

This is not, yet, a fully generic "arbitrary binding list" API — `database`,
`redis`, `kafka`, `queue` are typed fields under `bindings`, not a
map/array a caller could put anything into. That's a deliberate scope
limit for this design, not an oversight: a typed field per binding keeps
the Release controller's resolution logic (and each binding's own key
contract) explicit and reviewable per binding, rather than generic code
that has to dispatch on an arbitrary string. Generalizing further is a
later decision, if it's ever needed.

## Design rationale

- **No YAML embedded inside YAML.** `values/<env>.yaml` is a real Helm
  values file on disk, referenced by a structural path convention — not a
  string value holding a block of YAML text inside another YAML document.
- **No field-by-field translation layer in the ApplicationSet.** The
  ApplicationSet's only job is "read metadata, hand the values file to
  Helm." It does not know what `database.enabled` means, so adding a new
  binding never requires an ApplicationSet change.
- **The Release API stays implementation-agnostic.** `spec.bindings.database.ref`
  is a platform-level reference, not a Helm value name — the Release
  controller is the one place that knows how `ref` resolves to
  `secretName` (via that binding's own resource's status), so that
  resolution can change without changing the CR shape.
- **No fixed Secret-naming convention.** The contract fixes what's
  *inside* the Secret, never what it's *called* — `Database.status.connectionSecretRef`
  is the one legitimate way to learn the name, so no provisioner is ever
  locked into (or can accidentally break) a naming string nothing at the
  Kubernetes level actually enforces.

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
  document explicitly avoids. Moving to `helm.valueFiles` (a real file
  reference, no merge generator, no string-embedded YAML) is a strict
  improvement over the current mechanism, not just a database-specific
  addition — worth landing even before any runtime binding uses it.
- **Naming.** This document uses `Release` per the design as given, which
  resolves the `ComponentDeployment` **or similar** naming left open in
  the [roadmap](./README.md#roadmap). If `Release` becomes the settled
  name, `PLATFORM_API_ARCHITECTURE.md`'s references to `ComponentDeployment`
  should be reconciled with it so the two docs don't describe what reads
  as two different resources.
- **The Database Connection Secret Contract formalizes an existing,
  working pattern for the *keys*, but deliberately diverges from existing
  precedent on the *name*.** `helm-charts/crossplane-compositions`'
  `RDSInstance` composition already republishes AWS's raw RDS connection
  info into an `endpoint`/`port`/`username`/`password`/`dbname`-shaped
  Secret (its `connection-secret` `Object` resource), and
  `backend-operator` already consumes exactly that shape via
  `secretKeyRefEnv`, remapping it to `DB_HOST`/`DB_PORT`/`DB_USER`/
  `DB_PASSWORD`/`DB_NAME` in `internal/controller/backend_controller.go`
  — that part carries over directly. But `backend-operator` also
  *computes* the Secret's name itself (`connSecretName()` builds
  `{rdsXRName}-database-connection-details` from the XR's own name,
  rather than reading it from anywhere) — a naming-convention coupling
  that worked when `backend-operator` was the only consumer of the only
  provisioner. `Database.status.connectionSecretRef` replaces that
  pattern going forward, specifically so a second provisioner (or a
  renamed composition) never has to match `backend-operator`'s string
  convention to keep working.

## Responsibilities summary

| Layer | Owns |
|---|---|
| **Database composition/controller** | Provisions the real database, publishes its connection Secret in the fixed contract key-shape into the workload's own namespace, and reports it via `status.connectionSecretRef` — never a fixed Secret name |
| **Scaffolder** | Defines the supported runtime integration points in the Helm chart, disabled by default |
| **Release CR** | Expresses which runtime dependencies are enabled, under `spec.bindings`, for a specific component + environment |
| **Release controller** | Resolves each binding's `ref` through its resource's `status` (never by reconstructing a name), writes the corresponding values into `components/<component>/values/<environment>.yaml` |
| **ApplicationSet** | Reads `components/<component>/environments/<environment>.yaml` metadata, passes the paired `values/<environment>.yaml` straight to Helm |
| **Helm chart** | Maps the contract's fixed Secret keys onto the application's own env var names |
