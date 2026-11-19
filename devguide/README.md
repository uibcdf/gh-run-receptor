# gh-run-receptor developer guide

[Issue tracking](ISSUE_TRACKING.md) records the internal tracker,
GitHub issue mappings and recovery status.

**Published 1.5.0 (2026-11-11):** #78–#83 are resolved and delivered from
immutable tag/source 54a21ddb2d7488fef823cd490ca7d274fd4c6f54. Nine source
workflows, twelve native source cells and twelve same-file installed cells
(732 tests each) pass. Public GitHub assets, normal Conda main/index and clean
user installation, exact-tag extension/minimum gh and source-ZIP DOI
10.5281/zenodo.24148257 are independently verified. The
[public receipt](evidence/release_1_5_0_public.json),
[Conda qualification](evidence/conda_1_5_0_qualification.json) and
[release guide](versioning_and_releases.md) retain exact identities and scope.
Central receiving is uibcdf/molsyssuite#191; no consumer migration is implied.

**Consolidated qualification (2026-10-29):** #76 separates the src runtime,
unshipped explicit-input tooling and complete source/installed scopes. The
[qualification contract](installed_qualification.md), [resolved record](archive/resolved_proposals/consolidate_product_tooling_and_installed_qualification.md)
and [receiving receipt](evidence/issue_76_qualification.json) retain twelve native
source cells and twelve same-file installed cells before adapter retirement.
Shared provider PR uibcdf/molsyssuite#157 is merged; immutable consumer receiving
returns to uibcdf/molsyssuite#144. Historical public 1.3.0 bytes/receipts remain
unchanged. This architecture is subsequently delivered in 1.4.0 as recorded below.

**Watch clarity (2026-10-29):** #74 names completed, in-progress, queued and
other observed job counts in the initial progress line while preserving GitHub
run state. The [resolved record](archive/resolved_proposals/clarify_initial_watch_job_counts.md)
and [source validation](evidence/issue_74_validation.json) retain 842 local
passes, twelve native compatibility cells and a bounded live queued-run probe.
The improvement is delivered in public 1.4.0 as recorded below.

**Published 1.4.0 (2026-10-29):** #74/#76 are delivered from stable tag/source
c2d16255868df5e1f5a7eaaa72d71ac8387cef01. Twelve exact-tag source cells and
twelve same-file installed Conda cells pass; GitHub distributions, public main/
index, isolated public installations, the exact-tag extension and source-ZIP
DOI 10.5281/zenodo.23780283 are independently verified. The
[release record](archive/resolved_proposals/publish_and_verify_gh_run_receptor_1_4_0.md),
[release guide](versioning_and_releases.md) and [public receipt](evidence/release_1_4_0_public.json)
retain the separate administrative correction, artifact hashes and evidence
limits. Canonical guide publication does not automatically migrate clients.

This directory is the development checkpoint for `gh-run-receptor`. It records the
stable product boundary, architectural decisions, rule model, and post-1.0 route.
Documents should distinguish settled decisions from hypotheses that still require
evidence.

**Release 1.2.0 (2026-10-02):** Lightweight tag `1.2.0` points to
`c3df5ad87f7bab95c53be3f7b0b3007f59d7abf3`. The 565-test local gate,
12-cell compatibility run `37073452071`, policy run `37073454392` and
draft-first publication `37073949431` passed. Public wheel/sdist/checksums,
isolated installed-wheel replay of #56/#46, the exact-tag CLI extension,
Pages run `37073952158` and Zenodo DOI `10.5281/zenodo.23112015` were
independently verified. [Versioning and releases](versioning_and_releases.md)
owns the receipt. Central adoption is handed off through `uibcdf/molsyssuite#75`;
registered guide copies and consumer pins remain coordination work.

**Timeout diagnosis (2026-10-02):** `uibcdf/gh-run-receptor#46` adds bounded
job-linked check annotations and explicit unknown cancellation causes. Fresh
capture of the one-minute timeout experiment reports `CANCELLED`, exit 2, and
an unverified execution-limit hint. [Timeout diagnosis](timeout_diagnosis.md)
records the measured audit, additive fields, guard and residual evidence requirement
for `uibcdf/molsyssuite#25`. This improvement is included in release 1.2.0.

**Diagnostic correction (2026-10-02):** `uibcdf/gh-run-receptor#56` excludes
positive `PASS` output from adjacent failure-diagnostic selection. Fresh capture
and replay of the original three-job MolSysViewer failure retain the failed step
and exit-1 marker. The [resolved record](archive/resolved_bugs/positive_verdict_selected_after_silent_failure.md)
documents the regression guard and 470-test local gate. This source correction
is included in release 1.2.0.

**MolSysSuite policy review (2026-09-27):** The suite owns member engineering
policy at `policy-v1.5.2`. Developer-tool and support-library decisions are
complete in the [local applicability record](python_ecosystem_policy_adoption.md)
and [archived review](archive/resolved_proposals/adopt_inherited_python_ecosystem_tooling_in_gh_run_receptor.md)
for `uibcdf/gh-run-receptor#55`. The policy-caller update exposed a stale
version assertion in `tests/test_packaging.py`; its correction passed 464
local tests and exact-commit hosted routine and policy gates.

**Current transition checkpoint (2026-09-21):** Release 1.1.0 published Python 3.14
support after 445 local tests with 12 workers and an exact-commit hosted compatibility
matrix (run 35573910621, 12/12). Draft-first release run 35574071616 passed. The wheel,
sdist and checksum manifest were downloaded and verified independently; a fresh Python
3.14.7 installation of the public wheel and an isolated pinned CLI extension both
reported 1.1.0. The canonical guide, all registered client copies, public badge, and
central admission now describe the delivered contract. The
[`archived transition report`](archive/resolved_proposals/add_verified_python_3_14_support.md)
records the evidence; historical release 1.0.0 remains scoped to 3.11--3.13.
The separate suite-wide release-version rollout in `uibcdf/molsyssuite#32` must repair
its unsupported versioningit filter before this repository adopts that new gate; it does
not revoke the independently verified Python 3.14 product support.

**Resolved defect (2026-09-21):** `uibcdf/gh-run-receptor#50` addressed a compact CI
diagnosis that selected the runner's generic exit line instead of a failed pytest test.
Bounded log-text recognition names the test on the original Ackredit run and a second
SMonitor failure while preserving GitHub's failed conclusion. The 451-test local suite,
Ruff, and developer-guide validation passed; the
[archived bug report](archive/resolved_bugs/pytest_failures_hidden_by_runner_exit.md)
records the evidence boundary and the opt-in artifact alternative.
Release 1.1.1 is now public. Draft-first run `35582734192` passed; the exact tag, all
three GitHub assets and their hashes, isolated public-wheel import, and replay of both
original failure cases were independently verified. Zenodo record
`10.5281/zenodo.22871415` was also verified, with one source ZIP rather than the GitHub
Release assets. See [versioning and releases](versioning_and_releases.md) for that
inventory and the unchanged compatibility boundary.
The 1.1.1 canonical client guide has been byte-synchronized to twelve sibling
repositories, including Ackredit without staging its unrelated code changes.
MolSysViewer was deliberately excluded because its guide already has
uncommitted changes from another workstream and its checkout is behind `origin/main`;
do not overwrite that work. Its 1.1.1 guide sync remains a coordination follow-up.
Manual Pages run `35583954868` built and deployed both documentation jobs, and the
public installation page was fetched independently with the 1.1.1 wheel URL present.

**Additional Conda route (2026-10-06):** uibcdf/gh-run-receptor#60 prepares
an additive `noarch: python` route with an external gh dependency and immutable
shared stage/installed/promotion workflows. No release version, credentials or
public Conda delivery is claimed. The
[active distribution report](archive/resolved_proposals/prepare_additional_noarch_conda_distribution.md)
and [operational handoff](../devtools/conda-build/README.md) separate source
readiness from the first twelve-cell installed qualification.

**Distribution governance (2026-10-09):** The existing pre-publication Member
review contract permits adopted governance with ready CI/recipe and explicitly
unknown Conda access. Central uibcdf/molsyssuite#45 records that disposition;
uibcdf/gh-run-receptor#60 remains partial for its first developer-owned delivery.
The active distribution report retains historical observations and the dated
correction. No version, public archive or installed qualification is selected.

**GitHub archive guards (2026-10-06):** The same distribution review adds a
maintained, bounded wheel/sdist payload guard before upload and within draft/public
verification. It reuses the owner runtime/resource inventory; generated versions,
metadata and frozen schema bytes are checked independently of asset digests.
[Versioning and releases](versioning_and_releases.md) owns the command and limits.
This does not choose the first Conda release or qualify an installed candidate.

**Acquisition resource ownership (2026-10-07):** uibcdf/gh-run-receptor#63
protects aborted capture staging, interrupted refresh rollback and transport child/pipe
cleanup. [Resource review](resource_lifecycle_review.md) separates inspected tools,
executed local regressions, hosted evidence and pending retrospective owner cleanup.
[Data contracts](data_contracts.md) records the unchanged serialized/output boundary.

**Windows recovery (2026-10-24):** uibcdf/gh-run-receptor#69 fixes checkout
conversion of frozen schemas and reviewed workflows and adopts the accepted
portable distribution SDK correction. The [resolved report](archive/resolved_bugs/preserve_frozen_source_bytes_in_windows_checkouts.md)
records the reproduced CRLF failure, original ZIP spelling guard and successful
12-cell native matrix `40122316456` at `8e55485`. Diagnostic ranking issues
#59/#61/#62/#64/#66 are resolved in source as recorded below.

**Diagnostic ranking (2026-10-24):** Issues #59/#61/#62/#64/#66 are resolved
in source `754410e46eb9fb6704b0c960fe129b803f06efa7`, with 707 tests, all twelve
native cells in `40124573976`, exact-source routine/policy/Conda governance and
strict docs/Pages `40124749130` passing. The [selection contract](diagnostic_selection.md)
defines typed pytest groups, solver variants, primary download evidence and
explicit rejection context. Six original-attempt bundles replay deterministically
in all three renderers and generic/CI profiles with native failure/exit 1 retained.
[Local](evidence/diagnostic_ranking_2026-10-24.json) and
[hosted](evidence/diagnostic_ranking_hosted_2026-10-24.json) receipts distinguish
source qualification from a future public artifact. Consumer impact is handed
to `uibcdf/molsyssuite#136`; no new package or consumer pin is claimed.

**Release 1.2.1 (2026-10-24):** Lightweight tag `1.2.1` preserves source
`a23e1910be1c4640135ccfe5a693cca08c1480d9`. The 729-test suite, twelve native
compatibility cells, Action/reusable/CLI gates and strict docs passed. Draft-first
publisher `40132672999` delivered the public wheel, sdist and checksums; independent
downloads, payload guards, a clean Linux/Python 3.14.7 public-wheel installation,
diagnostic/exit-code replays and an isolated exact-tag extension all passed.
Zenodo DOI `10.5281/zenodo.23627112` is verified for one source ZIP. #67 adds safe
failed-request identity without changing source truth or retry budgets; #70 adds
bounded read-only archival recovery. #65 remains partial for broader resource
review. The [release guide](versioning_and_releases.md),
[candidate receipt](evidence/release_1_2_1_candidate.json) and
[public receipt](evidence/release_1_2_1_public.json) distinguish evidence scopes.
Central receiving is handed off through `uibcdf/molsyssuite#138`.

**1.3.0 qualification (2026-10-24):** Component resource review #65 and explicit
completed-job logs #68 are complete. The user authorizes #60's first
verified Conda delivery before publishing 1.3.0. The
[resolved job-log record](archive/resolved_proposals/inspect_completed_job_logs_during_active_workflows.md)
tracks the additive subset/identity contract. Public 1.2.1 remains the delivered
version until all required gates and public evidence are observed.

## Current state

The project has published and independently verified stable `1.0.0` GitHub Release assets,
MolSysSuite dogfooding, and a public Zenodo record. The stable scope is frozen in
`release_readiness_1_0.md`; the additional public Conda delivery is recorded below. All nine published
serialized boundaries are frozen
against their first publishing tags, including the `aggregate@1` boundary introduced in
0.21.0. The 1.0 product boundary is frozen. Release 0.22.0 adds the
public documentation site, freezes adaptive log acquisition, and stabilizes measured
transition-only watch behavior without changing a serialized contract.
The stable product
can capture structured evidence for one GitHub Actions run, replay it offline, and render
human, LLM, or JSON reports without changing the run or hiding its authoritative GitHub
state. Broader log interpretation, deeper profile contracts, package-index distribution,
and wider corpus validation are possible post-1.0 work, not missing stable-release gates.

The current MVP implements:

- `inspect`, `capture`, and offline `replay` for one run attempt;
- authenticated acquisition through `gh api` of run, workflow, paginated jobs, checks,
  artifacts, and policy-selected logs;
- a frozen adaptive log-acquisition truth table with paired full/adaptive request, byte,
  incomplete-retention, and diagnostic measurements;
- SHA-256-validated bundles separated by repository, attempt, and capture policy;
- a shared generic report rendered for `human`, `llm`, or JSON;
- a public task-oriented Sphinx/MyST site covering installation, CLI use, profiles,
  embedded reporting, configuration, contracts, security, limitations, and benchmarks,
  deployed through a least-privilege GitHub Pages workflow;
- numeric IDs and HTTPS run URLs, including repository and hostname extraction;
- authoritative outcome exit codes and bounded terminal-safe text;
- a stable non-overlapping process-status map that distinguishes source failure, other
  terminal non-success, active work, incomplete evidence, receptor error, invalid usage,
  and user interruption;
- bounded log-cause extraction with archive and line limits;
- conservative Conda auto-detection, reusable-platform classification, and cross-job
  cause grouping;
- stable transition-only `watch` with deterministic polling backoff, an explicit per-page
  API formula, identity-checked terminal evidence reuse, and a single final adaptive report;
- machine-readable `bundle@1`, `model@1`, and `report@1` schemas, with strict bundle
  validation and source-referenced normalization;
- sanitized success and partial-failure MolSysMT Conda fixtures plus a successful
  MolSysViewer noarch fixture with deterministic replay and official-conclusion parity
  tests;
- sanitized real cancellation, expired-log incompleteness, and paired failed/successful
  rerun fixtures, with attempt-consistent source validation and exit-code parity;
- strict `config@1` repository rules captured only from the default branch, with exact
  workflow matching, provenance, local validation, Conda platform expectations, and an
  explicit native/noarch package kind;
- a first CI profile that preserves all jobs, assigns bounded presentation roles, and
  groups identical failed-step signatures in LLM output;
- noarch Conda summaries that retain job and artifact identity without inventing a native
  matrix or claiming channel publication;
- a documentation profile that preserves complete step state, distinguishes bounded
  phases, and keeps combined build/deploy evidence indivisible;
- a release profile that preserves observed event/ref/SHA identity, keeps composite work
  indivisible, and distinguishes step success from external delivery verification.
- deterministic local workflow discovery and a non-overwriting `init` command that emits
  strict configuration proposals with visible confidence, ambiguity fallback, and safe
  handling of the known action-internal Conda publication shape.
- structured acquisition-error categories with bounded, control-safe, credential-redacted
  diagnostics and structured optional-404 handling.
- a manually dispatched nine-combination compatibility gate proving the Python console
  command, suite, build, wheel installation, and smoke path on Ubuntu, macOS, and Windows
  with Python 3.11 through 3.13.
- strict repository policy deployed across eleven additional MolSysSuite clients, with 63
  exact workflow rules accepted by the published parser, plus the canonical 0.22.0 guide
  synchronized byte-for-byte across twelve client repositories.
- a first checkout-local composite Action implementation with bounded summaries, scalar
  outputs, canonical JSON artifacts, explicit publisher provenance, and offline tests;
  hosted checkout-local and remote-source validation passing on all three operating systems.
- a live read-only downstream `workflow_run` integration that reports a completed source
  run with exact identity/conclusion parity and no source checkout.
- explicit bounded consumption of one Action report artifact with GitHub digest and fresh
  terminal source-fact verification, validated as an extension on all three operating systems.
- one-command source-first discovery through deterministic attempt-qualified artifacts and
  an exact canonical reporter workflow, validated live and as an extension on all three
  operating systems.
- trusted inline Action `config@1` rules with default-branch caller provenance, stable
  ready/error outputs, exact public permission probes, and live same-repository
  pull-request rejection before acquisition.
- an enforced GitHub CLI 2.48.0 functional floor for network commands, with lazy
  pre-acquisition rejection, offline independence, and checksum-pinned hosted validation
- a hosted exact-tag GitHub Release path with consistent citation/Zenodo metadata,
  draft-first asset verification, public-release revalidation, and completed
  uninterrupted publications through 0.22.0.
- a bounded read-only Zenodo verification gate with distinct absent, invalid, and verified
  states plus an explicit maintainer activation handoff; the 0.22.0 record and both its
  version and concept DOI have been independently observed.
- a first portable live corpus spanning three non-UIBCDF repositories, including native
  conclusion parity, bounded output, and deterministic offline replay.
- one centralized release-claim authority map separating GitHub source facts,
  name-derived presentation facets, workflow-step success, Actions artifact inventory,
  and unavailable external delivery, with adversarial claim-name guards.
- one runtime registry for nine serialized boundaries, formal configuration-capture
  schema, offline compatibility introspection, forward-only migration rules, and a release
  gate retaining the four v1 freezes from 0.18.0, three from 0.19.0, and the producer-event
  freeze from 0.20.0 while assigning only the new aggregate boundary to 0.21.0.
- a first-class offline and remote `compare` command with an independently versioned
  comparison contract, explicit source/commit identity, bounded human and LLM output, and
  descriptive job, duration, artifact-inventory, and matrix-coverage deltas.
- strict opt-in `comparison-policy@1` files with explicit identity, candidate outcome,
  duration, artifact-size, inventory, and matrix rules plus distinct pass, violation, and
  unknown-evidence results.
- a call-only reusable terminal reporter that forwards typed policy to the shared Action,
  exposes durable cross-job outputs, and resolves its Action from the exact same repository
  revision without a checkout or internal moving reference.
- bounded attempt-qualified producer-event acquisition, exact source-identity validation,
  offline normalization, and Conda hidden-platform aggregation, validated end to end with
  two hosted producer jobs on Linux and Windows and a sanitized deterministic replay.
- real downstream adoption in MolSysMT, where the public 0.20.0 wheel consumed a
  failure-safe `events@1` artifact from a non-publishing Linux ABI3 build and reported
  exact platform, build, upload-intent, job, and artifact state.
- a bounded `aggregate` command that preserves independent source truth for
  two to fifty offline or remote runs; its first live cross-repository pilot summarizes
  two workflows, five jobs, and five artifacts with complete successful evidence, and its
  hosted negative case preserves a real MolSysViewer failure.

It does not yet provide a broad cross-workflow corpus beyond that initial external sample;
policy-driven run discovery; pattern rules; or validated private-repository
and fork token behavior. The CI,
documentation, Conda, release, configuration, and Action contracts are initial vertical
slices, not their complete stable forms. Action-internal native matrices now have a hosted
structured per-platform representation and a published 0.20.0 contract freeze.

**Received owner work (2026-11-11):** #78–#83 are implemented/reviewed and
received on source 54a21dd through nine workflows, including twelve native source
cells. Source-preserving diagnostics, consistency warnings, runner hints and
reviewed dependency/publisher adoption retain the existing truth contracts.
The two evidence receipts and archive indexes retain the acceptance scope. #84
owns the subsequently verified 1.5.0 exact-file installed/public delivery.
The published checkpoint and receipt above retain that acceptance. See [runtime minimum review](runtime_dependency_review.md).

## Reading order

1. [Product and scope](product_and_scope.md)
2. [Motivation and measured evidence](motivation_and_evidence.md)
3. [Architecture](architecture.md)
4. [Product, tooling and installed qualification](installed_qualification.md)
5. [GitHub evidence sources](github_evidence.md)
6. [CLI and output contract](cli_and_output_contract.md)
7. [Data contracts](data_contracts.md)
8. [Rules and profiles](rules_and_profiles.md)
9. [Embedded reporting](embedded_reporting.md)
10. [Security](security.md)
11. [Testing strategy](testing_strategy.md)
12. [Development workflow](development_workflow.md)
13. [Reporting protocol](reporting_protocol.md)
14. [Versioning and releases](versioning_and_releases.md)
15. [Pending bugs](pending_bugs/README.md)
16. [Pending proposals](pending_proposals/README.md)
17. [Decisions and open questions](decisions_and_open_questions.md)
18. [MVP validation checkpoint](mvp_validation.md)
19. [MolSysMT Conda pilot benchmark](benchmark_2026-09-04.md)
20. [Watch polling and output benchmark](benchmark_watch_2026-09-19.md)
21. [Development roadmap](development_roadmap.md)
22. [1.0 release readiness](release_readiness_1_0.md)
23. [Timeout and cancellation diagnosis](timeout_diagnosis.md)

These documents and the pending queue indexes are the current checkpoint. The
[archive summary](archive/README.md) is the normal historical entry point. Routine
onboarding does not require reading archived reports; inspect one only when a current
question or document gives a concrete reason.

## Checkpoint coverage

The checkpoint is complete for beginning Phase 0 and Phase 1. Completeness means that a
new contributor can find the current answer or an explicit decision gate for every
known design question; it does not mean that unimplemented behavior has been validated.

| Concern | Authoritative document |
| --- | --- |
| Product boundary and delivery modes | `product_and_scope.md` |
| Origin, baseline, and prior art | `motivation_and_evidence.md` |
| Component boundaries and data flow | `architecture.md` |
| Product/tooling inputs, complete test scopes and installed provenance | `installed_qualification.md` |
| GitHub endpoints, permissions, and limitations | `github_evidence.md` |
| Native termination, annotation hints, and residual producer evidence | `timeout_diagnosis.md` |
| Commands, verdicts, exit codes, and channels | `cli_and_output_contract.md` |
| Bundle, event, report, and producer schemas | `data_contracts.md` |
| Workflow selection, profiles, rules, and precedence | `rules_and_profiles.md` |
| Action and reusable-workflow behavior | `embedded_reporting.md` |
| Threat model and resource limits | `security.md` |
| Corpus, fixtures, differential tests, and token measurement | `testing_strategy.md` |
| Environment, layout, contribution, and validation | `development_workflow.md` |
| Issue/report lifecycle | `reporting_protocol.md` |
| Package versions, tags, and release gate | `versioning_and_releases.md` |
| Settled decisions and unresolved choices | `decisions_and_open_questions.md` |
| Implemented surface and real-run validation | `mvp_validation.md` |
| Measured native baseline and token reduction | `benchmark_2026-09-04.md` |
| Watch polling, API budget, and native comparison | `benchmark_watch_2026-09-19.md` |
| Ordered implementation plan and release gates | `development_roadmap.md` |
| Stable 1.0 scope, exclusions, and evidence map | `release_readiness_1_0.md` |

## Settled direction

- The core is a read-only consumer of GitHub Actions evidence.
- GitHub conclusions remain authoritative; the receptor interprets but never rewrites
  them.
- Complete evidence may be downloaded to disk without being printed. Token economy is
  achieved by bounding stdout, not by discarding the evidence needed for diagnosis.
- The command-line client, GitHub Action, and reusable reporting workflow share one
  normalized evidence model and renderer.
- `human` and `llm` identify the intended reader; JSON is an orthogonal serialization
  format. Interactive text defaults to `human`, redirected text to `llm`.
- Built-in workflow profiles are complemented by safe declarative configuration.
- Arbitrary commands or executable expressions are not part of the rule language.
- Mutation such as rerunning, cancelling, or publishing is outside the initial scope.

## Immediate milestone

The defined 1.0 implementation and evidence gates now have full credit. OD-002 has a
measured stable adaptive capture rule, OD-005 has measured stable watch semantics, and the
released 1.0.0 client guide is synchronized across all twelve tracked repositories.
Phase 1 includes byte-identical CLI replay across temporal, filesystem, renderer,
operating-system, and supported-Python contexts. The release-profile authority map
identifies which facts need structured producer evidence or new capture sources rather
than name inference.

Standard job timeout is measured as cancellation. Exact-source `timed_out` now passes the
complete assessment, renderer, and process-status path under the documented
non-generatable-outcome exception; authentic capture remains visibly absent and
opportunistic. The stable scope, exact-commit gates, 1.0.0 publication, independent
archive verification, client-guide synchronization, and installed public-version
dogfooding now pass, and 1.0.0 is public. New work follows stable compatibility rules.
The assessment in `uibcdf/gh-run-receptor#46` now supplies an independently useful
reader improvement and a concrete residual evidence requirement to
`uibcdf/molsyssuite#25`. Any later producer/trust/compatibility decision remains
central. See [timeout diagnosis](timeout_diagnosis.md) and the
[resolved report](archive/resolved_proposals/integrate_structured_producer_timeout_evidence_after_1_0.md).

The executable task list and release criteria remain in
[development_roadmap.md](development_roadmap.md).


**First Conda delivery (2026-10-24 local):** #60 is complete. Original file
1.3.0-py_0 from source `5a48759` passes all twelve installed cells in 40144989781;
promotion 40145282787 and an independent public download/clean user installation
verify the same bytes in uibcdf/main. [Qualification](evidence/conda_1_3_0_qualification.json)
and [public receipts](evidence/conda_1_3_0_public.json) preserve the separate
producer/administrative identities and failed recovery history. #72 owns the
remaining authoritative GitHub tag/release and archival receiving.


**Published 1.3.0 (2026-10-24 local / 2026-10-25 UTC):** #60/#65/#68 are resolved.
Tag `1.3.0` preserves original source `5a48759`. The draft-first GitHub publisher,
original public wheel/sdist/checksums, twelve source compatibility cells, twelve
same-file Conda installed cells, unchanged-byte public promotion, clean public
installations, pinned extension and public docs are verified. Zenodo version DOI
`10.5281/zenodo.23629443` archives one source ZIP. The
[release guide](versioning_and_releases.md) and [public receipt](evidence/release_1_3_0_public.json)
retain original digests, exact run/attempt/job/step proof, recovery history and
scope limits. Central receiving is `uibcdf/molsyssuite#143`; #144 owns the bounded
administrative helper follow-up. No consumer pins/guide copies change automatically.
