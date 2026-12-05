# Git and GitHub Governance

This document is the canonical Git and GitHub workflow policy for the active
InKCre repositories. Repository-local documentation owns implementation,
verification, and release details; it may extend this policy but must not weaken
it silently.

This policy defines the required baseline. Enforcement is rolled out and
verified one repository at a time. An approved migration may differ temporarily
only when it has a bounded plan, owner, verification, and rollback; missing
enforcement is never permission to bypass the policy.

## Scope and ownership

The enforcement scope is:

- `InKCre/impl-py` — Python implementation (peer, schema/migrations authority, `inkcre-cli`, first-party Python extensions);
- `InKCre/impl-ts` — TypeScript implementation (web peer, browser-extension peer, first-party TypeScript extensions);
- `InKCre/impl-swift` — Swift implementation (Apple platforms);
- `InKCre/impl-kotlin` — Kotlin implementation (Android);
- `InKCre/ui` — design system and UI package;
- `InKCre/docs` — shared product Hub and documentation site;
- `InKCre/ext-reg` — public Extension Registry service and catalog.

`InKCre/.github` owns this organization policy and the default contribution
files. It does not replace product or system truth in `InKCre/docs`.
Organization-wide verification and test selection is owned separately by
[Verification and Test Policy](TESTING.md).

InKCre uses GitHub Free. Common rules are therefore applied to each repository
instead of through an organization ruleset.

## Protected main

Each scoped `main` branch must:

- change through a pull request, including changes made by administrators;
- require its repository-specific checks against the latest base revision;
- bind each required check to its expected GitHub App source when the setting
  supports it, so an identically named check from another source cannot satisfy
  the gate;
- require every review conversation to be resolved;
- reject force pushes and branch deletion; and
- require linear history.

The initial two-maintainer baseline requires zero approving reviews. A pull
request, required checks, and resolved conversations are mandatory; a human
approval is not. Requiring approvals or CODEOWNERS review is a future policy
decision, not an implied rule.

## Merge policy

Merge commits are disabled. Squash and rebase merge remain available:

- Use **squash** by default. One pull request then becomes one `main` commit,
  which keeps routine history and reverts easy to scan.
- Use **rebase merge** intentionally when a curated commit series improves
  review, blame, or diagnosis. GitHub rewrites the commit identities, so this is
  not a way to preserve a branch's original SHAs.

Automatic branch deletion stays disabled while the team learns stacked pull
requests.

### Stacked pull requests

1. Name the immediate parent and known children in every dependent pull request.
2. Merge bottom-up: merge the parent first.
3. Restack the child onto the new `main`, update its base, and rerun strict
   checks.
4. Never merge a child that still includes an unmerged parent's changes.

Stacking tools are optional. The ancestry and latest-base rules apply regardless
of the tool or merge method.

## Workflow authorities

### Pull-request validation

A pull-request validation workflow proves a candidate change but does not
produce a preview delivery input. A preview workflow may run after
successful validation, but it must check out the exact pull-request head and
own its preview build and upload. Preview delivery requires all of these
controls:

- the pull request comes from the same repository;
- a trusted controller verifies the workflow, pull request, and exact head SHA;
- credentials are scoped to the preview environment;
- names and resources are deterministic, isolated, and short-lived; and
- cleanup and concurrency are explicit.

A pull-request workflow must not publish a canonical package or artifact, mutate
a shared staging or production environment, or receive production authority.
Fork pull requests receive no preview or production credentials.

Pull-request CI may upload failure-only diagnostics needed to investigate a
failed run. Successful build outputs must not become preview or release inputs,
and must not be retained without an identified diagnostic consumer.

### Upstream dependency admission

Some repositories validate a released artifact owned by another
repository. A consumer may intentionally trail an additive upstream release;
compatibility with its declared contract revision is the authority, not equality
with the newest moving delivery. Synchronize generated projections when the
consumer adopts a newer revision, and coordinate every breaking revision by
delivering the expanded upstream surface, migrating consumers, then removing the
old surface in a later change.

Prefer an existing behavior or end-to-end check against the admitted upstream
artifact over a polling workflow, per-pull-request generated-diff gate,
dependency-update pull request, or cross-repository write credential. A merge
queue and `merge_group` checks are useful only when final synthetic-merge
validation outweighs the queue's fixed merge method; they are not an
organization-wide requirement.

### Protected-main release

Protected `main` is the canonical release authority. A release workflow selects
an exact current-main source SHA, builds the release output, verifies it, and
deploys or publishes the artifact produced by that release run. It records enough
source, artifact, run, and deployment identity to diagnose or roll back the
release.

For impl-py, the Demo follows the current verified `main` artifact. A Version PR
merged into protected `main` authorizes publication of its exact artifact to the
selected channel, `stable` by default. Publication and recovery use that
version's source SHA even when `main` has advanced.

When `main` requires strict latest-base pull-request checks and has no bypass,
do not rerun the same validation on a `main` push. Main-push workflows invoke
release, deployment, and release-reconciliation owners directly; those owners
still verify and build the exact current-main source they deliver.

For repositories that separate feature intent from release preparation, follow
the optional [Release lifecycle guidance](RELEASING.md). Repository-local
documentation remains authoritative for exact tools, project mapping, and commands.

Independent builds from the same source are not assumed to be byte-identical.
Each repository owns dependency and toolchain pinning and must describe artifact
identity accurately. A persistent shared staging environment belongs to the
release lane, not the pull-request preview exception.

## Repository profiles

### Check and delivery names

Repository-owned GitHub contexts use a short, lowercase public name:

- `<scope> checks` for an aggregate workspace, static, build, or package contract;
- `<scope> tests` for a focused automated test suite;
- `<scope> e2e tests` for an end-to-end runtime test;
- `<scope> preview` and `<scope> preview cleanup` for pull-request delivery evidence; and
- `<scope> deployment` for canonical delivery from protected `main`.

The scope is the repository name unless a package or application is independently
understood inside a monorepo. Reproducibility, hermeticity, portability, and other
implementation properties belong in step names and repository documentation rather
than the public context name. Required contexts remain bound to their expected GitHub
App source.

Repositories adopt this naming convention when their workflow is next changed for a
substantive reason. A cosmetic rename alone does not justify invalidating an existing
required context.

| Repository | Pull-request evidence | Main authority |
| --- | --- | --- |
| `impl-py` | Hermetic repository, dependency security, portable peer database, and isolated database-branch contracts | Schema-bearing images from protected main, exact-image Demo deployment, and Version PR-directed channel publication |
| `impl-ts` | `Workspace contract`, `Dependency review`, `client-web E2E`, and `client-webext E2E`; isolated Pages preview | Focused web release build and same-run production Pages delivery |
| `ui` | `ui-web checks`; isolated runner-pushed Histoire preview | Changesets package publication and runner-pushed Histoire deployment |
| `docs` | Website contract | Website release build and production Pages delivery |
| `ext-reg` | `ext-reg checks`; CI-orchestrated trusted-controller CPython image preview built from the exact head, with per-PR Neon branches and R2 buckets for same-repository PRs | Exact-current-main native Registry verification and deployment through the protected production environment |

For `ext-reg`, the preview workflow owns its build and transfers only built
OCI images to a separate trusted delivery runner. The controller owns provider
credentials; the candidate service receives only its own PostgreSQL branch and
R2 bucket credentials. Closing the PR retires its app and deletes those resources.

Check names and commands remain repository-local implementation truth. The
profiles standardize authority and evidence semantics, not identical jobs.
The legacy `client-web E2E` and `client-webext E2E` context identifiers remain
bound to branch protection during the Web/WebExt naming migration. They are
compatibility identifiers, not product names; changing them requires coordinated
workflow and protection updates without a gap in required evidence.

For `impl-ts`, required E2E owns a fresh, data-free PostgreSQL runtime and
runs the real immutable core service selected through the Core release
`stable` channel. This proves current delivery remains compatible without
requiring every unrelated pull request to regenerate the consumer's declared
database projection. The human Pages preview proves the checked
environment-neutral web artifact and deterministic preview alias; it does not
imply a cloned production database or an automatically configured full-stack
environment.

`InKCre/.github` is a non-product governance carrier outside the active
repository enforcement scope. It owns no required check, release workflow, or
deployment workflow.

## Pull-request evidence

Every pull request should make these facts easy to review:

- intent, scope, and related issue or task;
- repository-local verification evidence;
- risk and a practical rollback;
- preview, release, deployment, migration, or credential effects; and
- parent and child pull requests when the change is stacked.

Repository-local templates may add profile-specific fields. GitHub uses this
repository's default only when a repository has no local file of the same type.

## Actions and credentials

- GitHub Actions owns triggers, permissions, concurrency, environments, job
  dependencies, platform Actions, and invocation of versioned repository
  commands. Project checks, builds, release selection, provider reconciliation,
  polling, and deployment convergence belong in checked-in commands that can be
  run outside Actions with the same explicit inputs. Keep multiline control flow
  out of workflow and composite-action YAML; short setup, command invocation,
  and GitHub input/output translation are acceptable glue.
- Preserve useful job and step boundaries when extracting logic so failures stay
  observable. Do not replace inline workflow logic with a custom workflow
  framework or a repository gate that merely checks YAML shape.
- Default workflow-token permission must be read-only; write-capable jobs must
  declare the minimum permissions they need.
- GitHub Actions must not approve pull-request reviews. GitHub's repository setting combines
  creation and approval in one capability, so a repository-owned release workflow may enable it
  to create a pull request only; the workflow must not execute a review approval.
- Every external fork contributor requires maintainer approval before Actions
  may start read-only, secret-free CI. Approval grants no preview or production
  credentials.
- Third-party Actions must use immutable commit SHAs after the repository's pin
  audit is complete.
- Jobs that consume production credentials must declare a production
  environment restricted to `main`. Preview delivery jobs must declare the
  preview environment, and fork workflows receive neither credential set.
- Cross-repository write tokens are outside this baseline.

## Exceptions and break glass

There is no standing administrator bypass. An emergency rule change requires
explicit authorization and a record of the repository, owner, reason,
compensating control, and review date. Restore the baseline immediately after
recovery and follow the emergency change with a pull request.

Any longer-lived exception must be documented here with the same fields. Outside
an approved migration, an undocumented difference between this policy and live
GitHub state is governance drift, not an exception.
