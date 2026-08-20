PLATFORM RESOURCE MODEL
=======================

The platform has one central entity called Component.

Component represents the stable identity and metadata of a piece of
software running on the platform.

Example Component information:
- component name
- repository location
- Helm chart location
- other stable metadata required by platform resources

Component DOES NOT create related platform resources, as a default rule.

Component DOES NOT own related platform resources, as a default rule.

For example, Component does not automatically create:
- ComponentDeployment
- Database
- Queue
- Cache
- Bucket
- other infrastructure resources

The named exceptions are GitHubRepository and ScaffoldRequest — see
OWNERSHIP EXCEPTION below. Every other related resource type follows the
default rule above until a similarly explicit exception is written down
for it.


RELATIONSHIP MODEL
==================

Every resource related to a Component is an independent CR.

Example:

Component:
  name: payments

ComponentDeployment:
  spec:
    componentRef:
      name: payments

Database:
  spec:
    componentRef:
      name: payments

Queue:
  spec:
    componentRef:
      name: payments


AUTHORITATIVE RELATIONSHIP
==========================

spec.componentRef is the authoritative relationship between a related
resource and its Component.

Example:

spec:
  componentRef:
    name: payments

Controllers must use componentRef when determining which Component the
resource belongs to.


LABELS
======

Every related resource must carry the standard Component label.

Example:

metadata:
  labels:
    platform.taskapp.io/component: payments

The label exists for:
- discovery
- filtering
- querying
- observability
- UI/API aggregation

The label is NOT the authoritative relationship.

The value of the label must correspond to spec.componentRef.name.

componentRef is authoritative; the label is derived from it. The
related-resource controller derives and reconciles the label's value
from spec.componentRef.name during reconciliation — it is not left for
users to set or maintain by hand.


CONTROLLER INTERACTION
======================

A controller responsible for a related resource may retrieve the
referenced Component to obtain shared information.

Example:

ComponentDeployment/payments-dev

spec:
  componentRef:
    name: payments

The ComponentDeployment controller performs:

GET Component/payments

and may retrieve information such as:

Component.spec.repository
Component.spec.chartPath

It can then use this information to perform its own reconciliation.


EXAMPLE DEPLOYMENT FLOW
=======================

Component/payments
    |
    | contains repository + chart metadata
    |
    +--------------------------------+
                                     |
ComponentDeployment/payments-dev     |
spec.componentRef.name = payments    |
                                     |
        |                            |
        v                            |
ComponentDeployment Controller ------+
        |
        | GET Component/payments
        |
        | retrieves:
        | - repository
        | - chart path
        |
        v
application-repositories
        |
        v
Argo CD
        |
        v
Target Cluster


RESOURCE GRAPH
==============

                    Component/payments
                          ^
                          |
                    componentRef
                          |
        +-----------------+-----------------+
        |                 |                 |
        |                 |                 |
ComponentDeployment    Database            Queue
 payments-dev        payments-db       payments-events

All related resources additionally contain:

platform.taskapp.io/component=payments


IMPORTANT ARCHITECTURAL RULES
=============================

1. Component is the central identity/metadata resource.

2. Component does not create related resources, as a default rule.
   GitHubRepository and ScaffoldRequest are the named exceptions — see
   OWNERSHIP EXCEPTION below.

3. Component does not maintain a reverse registry of related resources.
   (An ownerReference, where it exists per the exception below, is not a
   registry — Kubernetes tracks it, Component's spec/status does not list
   it.)

4. Related resources are independent CRs, except where an ownerReference
   is explicitly documented (GitHubRepository and ScaffoldRequest today).

5. Every related CR explicitly contains:

   spec.componentRef.name

   This stays true even for GitHubRepository and ScaffoldRequest, both of
   which carry componentRef alongside an ownerReference — componentRef
   remains the queryable/authoritative link (rule 8); the ownerReference
   exists purely for Kubernetes garbage-collection cascade.

6. Related-resource controllers may GET the Component referenced by
   componentRef to retrieve shared metadata.

7. Every related CR also receives a standard component label for
   discovery:

   platform.taskapp.io/component=<component-name>

8. spec.componentRef is the source of truth.
   Labels are derived/query metadata.

9. Avoid ownerReferences between these high-level platform resources,
   as a default rule. GitHubRepository and ScaffoldRequest are the named
   exceptions — see OWNERSHIP EXCEPTION below. Adding another exception
   requires the same explicit write-up, not silent precedent-following.

10. Avoid annotations on Component containing lists of related resources.

11. Controllers should own and reconcile their own resource type and
    should not make Component responsible for orchestrating the lifecycle
    of all platform capabilities — except GitHubRepository and
    ScaffoldRequest, which Component's own controller does create and own
    (see OWNERSHIP EXCEPTION below). Rationale: modeling capabilities as
    independent resources rather than fields on Component lets each one
    (database, deployment, queue, ...) evolve independently, instead of
    turning Component into a monolithic orchestration API.

12. An exception to rules 2/3/9/11 must be named explicitly in this
    document, with its consequences (especially deletion/cascade
    behavior) spelled out, before it's implemented. "We did it for
    GitHubRepository" is not precedent for doing it silently elsewhere.


OWNERSHIP EXCEPTION: GitHubRepository and ScaffoldRequest
===========================================================

GitHubRepository and ScaffoldRequest are the two related-resource types
Component creates and owns, breaking rules 2/3/9/11 above deliberately.
Every other related resource type stays independent, correlated only via
componentRef, until a similarly explicit exception is written here for
it.

Reasoning:

- GitHubRepository: a component's source repository is intrinsic to its
  identity, not an optional capability the way a Database/Queue/Cache/
  ComponentDeployment is — a component that exists without its own repo
  isn't really onboarded yet.
- ScaffoldRequest: originally shipped without an ownerReference,
  specifically so it would survive as an audit record after Component/
  repo deletion. Revised after the first real use: an orphaned
  ScaffoldRequest for a repository that no longer exists isn't a useful
  audit trail on its own, and its deterministic 1:1 name with Component
  (see Mechanics below) meant a Component later recreated under the same
  name would silently inherit the stale ScaffoldRequest's Completed
  status without scaffold-operator ever touching the new repository.
  Owning it the same way as GitHubRepository closes that gap and keeps
  both lifecycles in step.

Mechanics:

- Component's own controller builds and creates the GitHubRepository XR
  from Component.spec (name, visibility, ...), and — once that XR is
  Ready and spec.scaffold is set — the ScaffoldRequest, resolving
  componentName/repositoryName/owner/template/version once (from
  Component.spec and the Ready GitHubRepository XR's status.repoURL) and
  writing them directly into ScaffoldRequest.spec. The ScaffoldRequest is
  self-contained: the scaffold-operator controller that executes it never
  reads Component — everything it needs is already in spec.
- Component's controller sets a Kubernetes ownerReference from Component
  to each (controller-owned, via controllerutil.SetControllerReference).
- Both still also carry spec.componentRef.name and the
  platform.taskapp.io/component label, same as every other related
  resource — the ownerReference is additive, not a replacement for the
  standard correlation mechanism (rule 5). For ScaffoldRequest,
  componentRef remains informational correlation/provenance only, never
  an execution input.
- Component's controller creates at most one ScaffoldRequest per
  Component (deterministic 1:1 naming) and never re-enters once its own
  Scaffolded condition is True — no re-scaffolding or drift correction,
  unlike the continuous reconciliation GitHubRepository gets.

Consequence — read before relying on this:

  kubectl delete component/payments
        |
        v  Kubernetes garbage collection cascades via ownerReference
  GitHubRepository/payments (XR) is deleted
        |
        v  the githubrepository Composition's composed
        |  repo.github.m.upbound.io Repository managed resource has no
        |  deletionPolicy set, so it defaults to Crossplane's `Delete`
        v
  The real GitHub repository is deleted.

  ScaffoldRequest/payments is deleted by the same cascade, in parallel —
  no independent audit-record lifecycle remains once the Component (and
  its repository) are gone.

Deleting a Component is therefore a destructive operation on a real,
external GitHub repository, not just cluster-object cleanup — and it
also erases the record of how that repository was scaffolded. This is
accepted as intentional for both. If either ever needs to be safer or
more durable (an Orphan deletionPolicy for the repo; a GC-independent
audit record for scaffold provenance), the fix is an explicit,
newly-named mechanism for that specific need — not removing the
ownerReference, which would just move the problem back to "cleaning up
an orphan is a manual step" for GitHubRepository, or reintroduce the
stale-record-on-name-reuse gap this exception now avoids for
ScaffoldRequest.


NAMING NOTE
===========

The entity is named Component, not Service, specifically to avoid
colliding with the core Kubernetes v1 Service resource — a different
Kind in a different API group technically disambiguates via
`kubectl get service.platform.taskapp.io/...`, but a distinct name
avoids the ambiguity outright rather than relying on that disambiguation
every time someone reads or types "service" in this platform's context.


The essential mental model is:
             "Who do I belong to?"
                     |
                     v
             spec.componentRef
                     |
                     v
                 Component
                     |
             shared metadata
          repo / chart / etc.


"Show me everything belonging to payments"

        platform.taskapp.io/component=payments
                     |
       +-------------+-------------+
       |             |             |
   Deployment     Database       Queue
