# Changelog

## [2026-11-28] — Walk decisions, findings and user steps one item at a time

- **`walk` item kinds**: `walk` now takes a list of decisions, review findings, steps the user must do, or explanation points, one item per turn. Each kind has its own shape and reply: a decision gets its options and a default, or says why none is clear; a finding gets a recommended `fix`, `decline` or `leave`; a user step waits for `done`, `stuck` or `skip`; a point keeps the old explanation behavior. Local, reversible defaults are listed once at the start and applied instead of being walked. An answer authorizes the local, reversible edit it selects; every other action follows `pattern-external-mutation.md` and `git-protocol.md` and waits for an explicit go-ahead. `walk` never does a user step for the user. The walk ends with a summary in the same turn as the last item or reply. The `/walk` workflow is now a plain command mapping.

### Verification

Fragment claims above retain their original scope. Combined-candidate verification remains pending with the assembly owner.

KB consulted: retained in the fragments where supplied; no additional KB verification is claimed by assembly.

## [Unreleased] — 2026-09-22 — Make land deterministically reconcile and clean session worktrees

### Added
- `implement-session-land/scripts/worktree-cleanup.mjs`, a dependency-free planner/executor.
  `plan` inventories every worktree into exactly one of `eligible`, `retained`, or `blocked`, with
  path, branch, HEAD, registry owner and activity, separate dirty counts, preservation ref, ancestry
  results, and reason. It writes no Git state. `apply` re-assesses each eligible entry against live
  state, skips changed entries, repairs a missing `.git` pointer, removes a verified stale admin
  record, re-reads Git after every removal, and requires `git worktree prune --dry-run` to report
  nothing. A rerun over the same plan is a no-op.
- Preservation requires `git merge-base --is-ancestor` against a named retained ref. A branch name
  or patch equivalence is not proof, and the worktree's own branch is skipped. Dirty content is
  eligible only when every changed path is byte-identical in that ref. Useful ignored content and
  unknown owners block removal.
- `worktree-cleanup.test.mjs` covers the eight ticket fixtures plus bucket totality, staged-only
  content, useful ignored content, changed-after-plan skipping, and the CLI. It runs in `npm test`.

### Changed
- `implement-session-land` Phase 3.5 requires a full inventory and the plan artifact before any
  mutation. It no longer says blanket cleanup is unnecessary for completion. Phase 5 reports
  integrated, published, cleaned, and retained separately; `landed` never implies `cleaned`.
  Definition of Done covers every inventoried resource and a clean prune dry-run.
- `implement-session-wrap-up` stays non-destructive and returns a retained-resource receipt naming
  each retained worktree and its next cleanup owner.
- `close` and the `/land` workflow point at the same planner and four-outcome report.

### Verification
- `node --test worktree-cleanup.test.mjs` — PASS: 14 tests. Fixture 2 is red before the target
  holds the change and green after. Fixture 4 asserts a patch-equivalent, non-ancestor branch.
- Windows CI first failed every fixture: the runner's temp directory is an 8.3 short path and Git
  records the long path. Reproduced locally with a short `TEMP`; `pathKey` now canonicalizes through
  the nearest existing ancestor. The same run passes, and a direct short-name test covers it.
- `npm test` on the candidate on top of `7757dae` (Windows, local) — PASS: 444 tests, 443 passed,
  1 skipped, 0 failed. The D2 selection snapshot gained the new script path; that is its only change.
- `agentkit check . --quick` — PASS: all tracked files in sync. `check --content` — PASS.
- Read-only `plan --target main` on this checkout — 0 eligible, 1 retained (primary), 3 blocked
  (`owner-unknown`, no registry supplied). No Git state changed.
- Not exercised: `apply` against a real consumer repository such as ResuMint.

KB consulted: `governance/overlay-contract.md`, `governance/mirror-contract.md`.

## [Unreleased] — 2026-09-14 — Implement opt-in cross-vendor command guard

### Added
- Add bounded, side-effect-free command analysis and a native JSON stdin/stdout launcher for POSIX,
  PowerShell and `cmd`, with protected/broad/unresolved target denials and neutral continuation.
- Add vendor-specific Claude, Codex, Gemini and generated OpenCode registration paths, disabled by
  default, plus the explicit `agentkit guard --capabilities --json` launcher protocol check.

### Changed
- Preserve full native hook group fields, including matchers, timeout and Windows launch fields,
  through merge, legacy ownership, retirement and lock-only check reconstruction.
- Add dangerous/benign fixture pairs, bounded-input/failure tests, vendor protocol tests and adapter
  lifecycle coverage. No destructive fixture is executed.

### Repair and verification boundary
- Parent repair fixes executable/data boundaries, newline/cmd separators, simple assignments,
  effective cwd, encoded PowerShell, protected ancestor resolution and independent redirection.
- Correct Codex denial, Gemini event/matcher/time units, portable native hook launch strings and
  OpenCode's factory/argument contract. OpenCode Windows remains unsupported pending a proved
  direct-launch binding and shell identity; no shell fallback or embedded machine path is emitted.
- Refuse enabled targets in sync, dry-run and quick check while native and bound-launcher proof
  remains pending. Preserve unknown legacy records and complete multi-hook groups.
- Remove the extra Node process and bound the entire stdin envelope before JSON parsing.
- Regression tests cover dangerous/benign pairs, native-shaped payload context, settings lifecycle,
  no-write activation refusal, and packaging through a bound launcher with spaces in its path.
  Copied CLI test fixtures now include both new runtime modules; assertions were not weakened.
- The original worker's 12-test and timing results are superseded. The parent repair evidence and
  final-suite result live in the local implementation handoff. Native client proof, full workflow
  replay and per-client performance remain required before activation/release.
- No client installation, global profile change, project activation, commit or push was performed.

KB consulted: `governance/overlay-contract.md`, `governance/mirror-contract.md`,
`governance/docs-standard.md`, `governance/migration-checklist.md`,
`governance/vendor-capability-matrix.md`, `governance/DECISION-settings-key-merge-scope.md`,
`governance/DECISION-lockfile-state-model.md`, `governance/DECISION-vendor-generation.md`.

## [Unreleased] — 2026-09-14 — Plan destructive protection with no routine prompts

### Changed
- Revise [the command-guard plan](docs/backlog/TICKET-command-guard-cross-vendor.md) around bounded
  destructive-operation detection, neutral native continuation, explicit coverage limits and
  opt-in activation. Replace blanket unknown-syntax denials with scoped target checks.
- Specify existing ownership seams, per-vendor native proof, a zero-false-block workflow corpus,
  latency gates and independent delivery by verified vendor/platform combination.
- Adjudicate the supplied Opus review: replace the unrealistic startup gate with separate analysis
  and session-overhead budgets, enumerate settings/legacy/retirement seams, document old-CLI
  compatibility limits, and remove project-specific identity from the public plan.

### Verification
- Primary hook/plugin documentation reviewed with a Luna research agent; native behavior remains
  pending. Planning changes do not implement or activate a guard.
- Astra's independent review incorporated: scratch cleanup, executable-evidence requirements,
  dry-run precedence, explicit vendor activation and deferred inline-language analysis.
- Reproduced Windows launcher timing with 30 invocations per path: launcher mean 153.1 ms,
  p95 184.9 ms before guard analysis. Native bridge/guard performance remains pending.
- Kit quick drift check reports all tracked files in sync. `git diff --check` passes (whitespace,
  not citation checking); source locations and the changed plan's local Markdown links were checked directly.
  No CLI or adapter code changed, so the implementation test suite was not rerun.

KB consulted: `governance/README.md`, `governance/overlay-contract.md`,
`governance/mirror-contract.md`, `governance/docs-standard.md`,
`governance/migration-checklist.md`, `governance/vendor-capability-matrix.md`,
`governance/DECISION-settings-key-merge-scope.md`, `governance/DECISION-coherent-kit-updates.md`,
`governance/DECISION-vendor-generation.md`, `governance/DECISION-lockfile-state-model.md`,
`governance/DECISION-compiled-manifest.md`.

## [Unreleased] — 2026-09-14 — Add a peer-reviewable cross-vendor command-guard plan

### Added
- A tracked backlog ticket defining a clean-room destructive-command guard for Claude Code,
  OpenCode, Gemini CLI, and Codex. It records the research conclusion, protected-target policy,
  permission boundaries, phased implementation, verification matrix, and unresolved review
  questions.

### Verification
- Plan-only change; no dependency installed, vendor hook enabled, global configuration changed, or
  destructive command executed.

KB consulted: `docs/knowledge-base/README.md`, `docs/working/README.md`, `governance/docs-standard.md`.

## [Unreleased] — 2026-09-09 — Migrate the self-hosted checkout to AgentKit 1.1.1

### Changed
- Fast-forward local `main` to `origin/main` at `40369bc516be263ce525c0167841f74ad5da751d` after
  confirming the requested release is current.
- Sync the local ignored lock and vendor mirrors from the selected 1.1.1 checkout.
- Enroll the legacy `AGENTS.md` and `.codex/config.toml` managed blocks, replace the superseded
  absolute SessionStart hook with one portable `agentkit check . --quick --json` hook, and reconcile
  the 11 legacy Claude permission entries against the 1.1.1 baseline.
- Install the machine-local launcher at `C:\\Users\\davec\\.local\\bin\\agentkit.cmd` and bind it
  to this checkout.

### Verification
- `npm test` — PASS: 363 tests, 362 passed, 1 skipped, 0 failed.
- Repeated `sync . --dry-run --json` — PASS: 0 writes, 0 prunes; 11 preserved permission records
  were re-enrolled or retired under the selected 1.1.1 baseline.
- `agentkit --version` through the refreshed launcher environment — PASS: `1.1.1`.
- Exact `.agent/hooks.json` command in a fresh PATH-refreshed process — PASS: `check --quick --json`
  clean with zero results.
- Native client lifecycle invocation — PENDING: Claude and Codex are discoverable, but this session
  did not start a model client solely to trigger its lifecycle hook.

KB consulted: `docs/knowledge-base/README.md`, `docs/working/README.md`, `governance/docs-standard.md`.

## [1.2.0] — 2026-09-10 — Vendor-specific defaults and policy from one canonical source

### Added
- **Output styles as a canonical asset type.** `.agent/output-styles/*.md` is a sixth entry type; the
  Claude adapter emits `.claude/output-styles/<name>.md` and every other adapter emits nothing. The
  shipped `flat-technical` style asks for a result-first, grade-10, filler-free register. Two
  validations are enforced at plan time because both failures are invisible when authoring: a
  frontmatter `name` must equal its filename stem, and `keep-coding-instructions` must be explicit
  (its native default is `false`, which silently drops Claude Code's built-in coding instructions).
  `force-for-plugin` is never generated. See `governance/DECISION-output-style-surface.md`.
- **`vendorDefaults` in `.agentkit.json`.** Per-project, opt-in, default-off vendor preferences drawn
  from a closed allowlist: `outputStyle` and `model` for Claude; `model`, `modelReasoningEffort`,
  `subagentModel`, `subagentReasoningEffort` and `subagentWaitTimeoutMs` for Codex. A key outside the
  allowlist, or one a selected vendor does not support, is refused with a typed error rather than
  silently dropped. Claude values land in the SHARED `.claude/settings.json`, never
  `settings.local.json`, which Claude Code git-excludes and which outranks the shared file. An
  `outputStyle` naming a style the project does not select is refused. See the amendment in
  `governance/DECISION-settings-key-merge-scope.md`.
- **Communication and delegation defaults in a managed `AGENTS.md` block.** Authored once in
  `.agent/agents-defaults.md` and rendered between `AGENTKIT DEFAULTS` markers, beside the existing
  workflow block. Opt-in: a project without the markers is left untouched, since a managed block must
  not install itself. This is the only always-on prose surface Codex has here, because the Codex
  adapter emits no rules. The delegation guidance is behavioural, with no enforcement guarantee —
  nothing in either runtime prevents a subagent from delegating.

### Fixed
- **A managed TOML block that opens with root scalars is no longer appended at end of file.** TOML
  cannot reopen the root table once a header opens, so an appended `model = …` silently became
  `features.model` after any trailing table, with no diagnostic. Such blocks are now inserted before
  the first table header, and `preflightTomlMerge` asserts every declared key's resolved path against
  the actual parsed document, failing closed on a mismatch. A block made only of table headers —
  every existing MCP block — still appends exactly as before, so no consumer sees its block move.

### Changed
- `pattern-agent-orchestration.md` now says to match the status-check interval to an assignment's
  expected duration rather than using a fixed short tick on long-running delegated work.

### Verification

Combined candidate: `npm test` 382 tests, 381 passed, 0 failed, 1 skipped. The skip is a pre-existing
TOML case needing a Python `tomllib` runtime this checkout does not have; it was skipped before this
change. `agentkit check .` reports all tracked files in sync. `agentkit check . --content` reports no
unresolved citations. Drift detection on the new asset type was exercised directly: a hand edit to a
generated output style reports `[LOCALLY-EDITED]`.

Refusal paths carry violating and conforming fixtures: output-style name/filename disagreement, an
omitted `keep-coding-instructions`, an `outputStyle` naming no selected style, a `vendorDefaults` key
outside the allowlist or unsupported by the selected vendor, a duplicate TOML key or table, and a
declared TOML key path the merged document does not produce. Settings ownership is asserted case by
case for both models: per-key introduced, borrowed, unowned conflict, edited-introduced, pruning and
preservation for Claude JSON; whole-block ownership with external-declaration refusal for Codex TOML.

Not verified, and unchanged by this release: whether Claude loads a generated output style, whether
Codex honours the merged keys, and whether a longer wait window lengthens an orchestrator's check
cycle. Adapter output proves a file was written, not that a vendor read it. Codex project config
additionally applies only in a trusted project, which the kit cannot observe.

## [1.1.1] — 2026-09-09 — Let existing consumers take a release

### Fixed
- Enroll legacy empty `AGENTS.md` and `.codex/config.toml` managed markers as new `introduced`
  ownership after an operator clears only the managed body. Same-release repeats and later releases
  now remain syncable, while ambiguous nonempty legacy blocks and edited managed blocks still refuse.
- Align managed-settings recovery guidance with the ownership guard: introduced and borrowed managed
  blocks are restored to their recorded bytes before rerun, while borrowed, unowned and legacy MCP
  conflicts preserve a keep-local option and require exact removal only when accepting the kit value.
  Legacy blocks use explicit empty-marker enrollment and honor the consumer Git-dirty guard.
- Render current, prior and desired settings hashes in human sync/check diagnostics, labeling desired
  unavailable when syntax failure prevented a proposal from being computed and identifying retained
  prerequisites separately from kit proposals.
- Refresh a `borrowed` managed block when the on-disk bytes still match the lock record. Previously
  only `introduced` blocks were compared against the recorded value; a `borrowed` block was compared
  against the new desired content, so every release refused and the block was permanently wedged. An
  edited block still refuses, and a legacy `unresolved` block still refuses by design: that record
  proves membership only, so the kit must not overwrite content it cannot show it wrote. The operator
  removes that one contribution to re-establish introduction, which the message and the migration
  checklist now state plainly.
- Compare object settings contributions by value rather than by serialization. Key order alone no
  longer conflicts, so a project whose `opencode.json` already declares the same MCP server with
  reordered keys is no longer refused, and reordering an adapter's object literal is not a breaking
  change for consumers.
- Report the value the kit wanted alongside the current value in a settings conflict, identify when a
  retained prerequisite is being reported, and describe the disposition that matches actual ownership.
  The message previously printed two identical hashes and told the operator to restore an edited
  introduced value that did not exist.
- Add `.writing/` to the ignore lines sync maintains in a consumer. The writing store's own ignore
  file lives inside the ignored directory and is therefore never committed.
- Report one `OWNERSHIP-UNRESOLVED` verdict per native file instead of one per record.

### Changed
- State once, in an always-loaded rule, that `governance/`, `integrations/`, `templates/` and
  `reports/` citations resolve against the selected kit checkout rather than the consumer project,
  with an explicit fallback when that checkout is unavailable. 24 of 25 shipped citations previously
  gave a consumer's agent no way to resolve them, and `check --content` cannot detect this because it
  resolves those roots against `kitRoot`.
- Correct the `.ignore` header: sync does not install it.

### Evidence and provenance
- Need: an independent downstream-readiness review judged 1.1.0 not consumable by a 0.3.x project.
  Reproduced on synthetic consumers built from the kit's own historical shapes, not on either real
  project.
- New suite `agentkit.downstream.test.mjs`: six tests, all failing before these repairs except the
  preservation control. The control was additionally verified to fail against a deliberately weakened
  guard, so it detects a regression rather than passing vacuously.
- Not covered: no native client was launched, and neither real consumer has been migrated. Vendor
  surface claims remain file-shape evidence.

## [1.1.0] — 2026-09-09 — Reconcile project upgrades and writing styles

### Added
- Add a project migration kickoff covering preservation, selected kit identity, launcher readiness,
  exact legacy hook retirement, canonical reference resolution and scoped verification.
- Add content, interface-copy and direct-response skills, a writing-quality rule, and project-local
  style management. Retain the public `write-clear` entry point and its ticket/handoff method.
- Add explicit style status, reviewed-context resolution and rollback recovery. New profiles start
  as drafts. Project and style locks cover mutations; private preimages preserve recovery after
  interruption, and intervening edits refuse automatic restoration.

### Fixed
- Show unresolved settings ownership in human sync and dry-run output without exposing settings values.
  Successful file application does not imply completed ownership reconciliation.
- Preserve script shebangs during generation and strip only the generated header during adoption.
- Resolve documentation governance from the selected kit when consumer projects lack that directory.
- Repair writing initialization, rollback, excluded/purged exemplars, alias collisions, CLI sample
  fidelity and false review status. Keep private writing data separate from shipped guidance.
- Retain approved exemplars against every eligible chunk instead of the capped candidate view, so a
  large corpus no longer deletes approvals from still-included sources. The 50-row cap still bounds
  the presented `exemplar-candidates.jsonl`, and approval selects from that presented list. Refuse
  recovery when style-lock ownership changed, before restoring any data, and journal a style lock only
  after acquiring it. Select the journal and lock identity inside the recovery guard so a stale
  operation cannot reverse a later committed mutation. Report operation identity, pending lock cleanup
  and committed-versus-restored disposition when project-lock release fails.
- Clarify nested delegation authority, uncertain wait results and inherited PRD reconciliation.

### Evidence and provenance
- Need: reported project upgrades left duplicate/unavailable hooks, mismatched local source versions
  and dead governance references. A synthetic legacy-hook migration reproduces preservation and exact
  retirement without changing unrelated policy; this is not a real-project migration result.
- Provenance: home-branch writing work, reviewed and adapted on 1.0.1 by the coordinator with independent
  staff Astra/high review. Seven collected writing regression assertions fail on the incoming code;
  repaired-code checks cover those boundaries plus interruption, concurrency and filesystem links.
- Preserve the existing Windows/Linux Node 20/22/24 CI matrix and all four prior suites. New fixture
  routing labels are evaluation inputs, not measured model-routing behavior. Native-client and real
  project rollout results remain separately owned; no fleet migration is claimed by this release note.

What we deliberately did NOT do: replace main with the older branch, change the portable-hook policy,
copy private project settings, remove legacy public skills, or claim external backups are securely erased.

## [1.0.1] — 2026-09-09 — Preserve legacy rule trigger compatibility

### Fixed
- Accept the legacy `trigger: model_decision` spelling during validation and route it with the
  canonical model-decision behavior, preserving existing project-owned rule files.

## [1.0.0] — 2026-09-07 — Comprehensive agent-kit update

### Breaking changes
- Advance each project as one coherent kit on explicit sync. Reject nonempty or malformed legacy
  pins before mutation. Keep absent/empty legacy pins compatible and use explicit asset exclusions
  for opt-outs. No background upgrade, network pull or per-file version resolver is introduced.
- Introduce lock schema 2, explicit source/transform identity and typed settings acquisition.
  Preserve borrowed and ambiguous legacy settings. Known conflicts stop the whole plan before writes;
  force cannot waive invalid schema, containment, routing or unsupported adoption.
- Require a meaningful title for changelog-fragment assembly and retain the original fragments.
  Assembly is not combined verification, archival or permission to discard evidence.
- Require an acquisition ID to release an orchestrator lock. Serialize cooperating local
  acquire/release operations with an exclusive guard; reject foreign, malformed and legacy state.
  Existing callers must retain and supply the acquired ID. Recovery is explicit and ownership-checked.
- Return verifier exit 2 for incomplete declared-check coverage, including under `--warn-only`.
  Preserve readable findings across individual rule read/discovery failures and report coverage,
  exact source errors, exclusions and unautomated obligations separately from findings.

### Added
- Support optional Git-ignored working/backlog index companions. Keep published navigation portable
  while retaining hard missing-link checks, stale-row detection and combined local index coverage.
- Add a machine-local launcher setup and explicit pending-operation recovery. Portable project hooks
  use the launcher without embedding a checkout path. Interrupted operations retain private exact
  before/after bytes; intervening edits stop recovery. Consumer sync does not publish kit metadata.
- Add independent preservation, settings acquisition, metadata adoption, migration and interruption
  regressions. Add parsed native MCP and isolated Gemini discovery tests, and Windows/Linux CI lanes
  for Node 20, 22 and 24. Configured CI lanes remain unexecuted until an authorized CI run.
- Register the concrete agentkit and Tailscale CLI dependencies. Document conditional/native
  capabilities and distinguish version probing from tool, project or deployment readiness.
- Detect raw palette utility candidates across stylesheet and supported source files. Keep
  token-definition exceptions local to their color checks so unrelated checks still run.
- Add lock ownership/race, verifier coverage/fault and actual all-vendor packaging regressions,
  including meaningful missing-target and malformed/unreadable-input negative controls.

### Changed
- Resolve physical Git roots for verification receipts, including Windows short-path and filesystem
  aliases. Retain child-directory exclusion and invalidate receipts when source content changes.
- Preflight the complete Codex TOML file and reject unowned semantic server collisions. Validate
  accumulated canonical metadata and native routes before adoption, and resolve required workflow
  skills against the actual selected tree. Reject raw nonstring MCP scalars without coercion.
- Reject forbidden raw TOML controls before publication, including quoted keys and comments.
  Keep valid escapes, tabs and CRLF; report a redacted source line without adding a parser dependency.
- Include redacted native target, ownership and reconciliation context in settings refusals.
  Parse the documented setup/changelog value flags and report missing-title failures in human output.
- Validate transformed destinations, metadata and native routing collisions. Preserve canonical
  metadata during supported generated-body adoption and reject unsupported inverses. Quote native
  YAML/TOML scalars and translate the supported local-stdio MCP fields explicitly.
- Generate selected Gemini skills without duplicate standard-skill copies in combined Codex/Gemini
  installs. Stop emitting the non-skill template entry point; retain all 71 standard skill names.
- Narrow default command grants and require explicit opt-in for broader runners. Track introduced,
  borrowed and unresolved settings independently so removal cannot claim user-owned values.
- Align documentation consumers with a declared KB-root mapping, proportional records and retained
  evidence. Treat unknown ancestry as incomplete verification, not a clean result.
- Refactor all 71 operational skills and 20 workflow routers. Retain all public skill and workflow
  names, the specialist references and the four already-correct communication mappings.
- Reconcile shared authority, evidence, artifact, orchestration and lifecycle contracts across
  canonical rules, skills, workflows, templates and governance. Preserve public entry points and
  domain expertise while removing conflicting recipes, ritual counts and imported project assumptions.
- Correct 38 of 39 rules; retain the already-contextual UI-copy rule. Preserve compatible heading
  targets and conditional specialist techniques while correcting misleading routing descriptions.
- Make diagnosis, preparation, implementation, integration, publication and paused closure distinct
  outcomes. Preserve local-only evidence, accepted intent and required proof through handoffs.
- Preserve graph/research, security/RLS, WCAG, animation/diagram, React/performance and operational
  methods while correcting examples and making project-specific architecture and styling conditional.
- Route shared references through canonical project resources or an explicit kit-checkout resolver;
  preserve missing-selection and unavailable-tool boundaries in generated instructions.
- Align document/ticket/skill scaffolds, recovery guidance and dependency metadata with their owners.
  Existing historical evidence and public entry points are preserved; no operational skill is removed.

### Evidence and provenance
- Additional need: deployment, documentation and platform reviews demonstrated overwrite, wrong-source
  adoption, containment, settings-ownership and coverage defects. Three Astra/high implementation
  workers follow the reconciled synthesis and independent Astra/high design corrections. User choices
  favor coherent explicit updates and minimal machine-local setup, not customization layers.
- Need: static source reviews found cross-skill contradictions, technical example defects and
  state-preservation gaps. Staff Astra/high reviewers and an independent synthesizer informed the
  design; the coordinator adjudicated recommendations. Predicted behavior improvements require
  candidate testing, not reviewer consensus.
- KB consulted: governance contracts, authoring guidance, docs standard and verification profiles.

### Verification
- After the public-index and receipt-alias corrections, 324/324 tests pass on Windows Node 20,
  22 and 24 with zero skips. A publishable-files-only Windows Node 22 checkout passes self-sync,
  drift and content checks, then npm test: 323 pass, zero fail, one optional installed-Gemini check
  skipped. Both corrections passed independent Astra/high review. This is local rehearsal, not
  hosted CI or Linux/second-machine proof; those and remaining native-client lanes stay pending.
- After the acceptance repairs, combined platform suites pass 317/317 on Windows Node 20.20.2,
  22.19.0 and 24.19.0, with zero skips. Final record/generation reconciliation is coordinator-owned.
  Independent TOML parsing and installed Gemini discovery are included. Isolated native Codex 0.153.4
  project-config loading passes; its retained old-adapter behavioral assertion fails as expected.
- Isolated full-candidate generation across all adapters passes drift checking and a byte-identical
  repeat, including lock and manifest. The approved local Codex-block reconciliation retains an exact
  backup. Local self-sync updates generated mirrors and repeats byte-identically. Existing settings
  remain preserved. A separately approved, backed-up reconciliation clears the three remaining
  legacy ownership files, removes obsolete kit grants/hook and retains user-owned MCP permissions.
  MCP and entry-point bytes are unchanged; normal repeat sync and local drift checking are clean.
- The machine-local launcher resolves the selected checkout without a PATH change. No dependencies
  were installed for that binding, no other fleet project was migrated, and no publication occurred.
- Canonical source, dependency and reference checks pass. Content has no findings with the mapped KB
  included; taxonomy retains three existing dormant-waiver warnings at unchanged baseline three.
- Independent review accepts all six repairs and the CLI correction. Unchanged final reviewer
  probes pass all twelve boundary and five publication cases; the regression oracles are accepted.
  POSIX/CI execution, remaining native discovery/permissions and second-device proof
  remain pending. No integration, publication or broad cross-platform acceptance is claimed.
- The following results belong to the earlier skills-update phase, at its recorded inputs:
- Baseline `npm test`: 150 passed. Expanded suite: 182 passed, including five all-vendor
  packaging tests and lock/coverage fault regressions.
- Canonical YAML, dependency metadata and exact local references checked. All seven detector
  declarations exercised with violating, legitimate and scoped-exclusion fixtures.
- Twenty-three specialist runtime check groups passed in Node/Chrome with pinned React, GSAP and
  React Flow versions. Two paired Astra/high trials covered twelve tasks and nine adverse responses;
  they establish bounded outcomes, not a statistical model-performance or live-deployment claim.
- Exact canvas/Motion JavaScript snippets passed focused Chrome/Node checks; the Python containment
  example passed seven cases. These do not certify deployed consumers or every platform.
- Local implementation candidate only. Publication and consuming-project migration are separate actions.

## [0.3.1] — 2026-09-04 — CI runtime maintenance

### Changed
- Upgraded `actions/checkout` and `actions/setup-node` from v4 to v7. Both actions now use the
  Node.js 24 runtime instead of the deprecated Node.js 20 runtime.

### Evidence and provenance
- Need: keep the public CI workflow on supported action runtimes without changing its Node.js 22
  test matrix.
- Evidence: official action releases identify v7 as the current major; the GitHub-hosted runner is
  v2.337.0, above v7's minimum runner requirement of v2.327.1.
- KB consulted: none.

### Verification
- `node agentkit.mjs sync .` twice — both runs wrote 0 and pruned 0.
- `node agentkit.mjs check . --quick` — passed at kit/lock v0.3.1.
- `node agentkit.mjs check . --content` — all citations resolved.
- `node agentkit.mjs check . --taxonomy` — exit 0 at the existing baseline of 3.
- `npm test` — 150/150 passed.
- `git diff --check` — passed.

## [0.3.0] — 2026-09-04 — session control commands

### Added
- Added `/tldr`, `/huh`, `/walk`, `/remind`, `/close`, and `/todo` as canonical skills with paired
  workflows. Command-capable vendors expose the slash commands; Codex receives the source skills
  plus its `wf-` workflow views.
- Added guarded session-resource cleanup to `/close`: it checks unresolved user decisions,
  session-owned servers, transient memory, worktrees, browser sessions, durable documentation,
  and chat archive readiness without deleting ambiguous or shared state.
- Enabled the Codex vendor for this repository's local self-sync. Generated `.agents/` output
  remains ignored in the public distribution.

### Changed
- Generalized public documentation, governance examples, templates, and agent-infrastructure
  guidance so the kit no longer publishes consuming-project names, private audit artifacts, or
  internal ticket identifiers.
- Clarified the distribution-repository exception: this kit keeps generated vendor mirrors and
  its lockfile local, while consuming projects commit their generated surfaces.
- Added a public contribution guide, pull-request checklist, and CI content-integrity check.
- Sharpened the Supabase RLS verification skill's routing description and portable search fallback.
- Ratcheted the taxonomy baseline from 12 to 3 after the public extraction. The remaining notices
  are dormant waivers for optional, gitignored local knowledge stores.

### Evidence and provenance
- Need: publish a reusable kit without leaking consuming-project details.
- Provenance: repository review and clean public-surface verification.
- Need: direct kit-owner request for compact recap, plain-language repetition, paced explanation,
  session orientation, closeout, and complete progress-list controls.
- Evidence: T3 direct request. Provenance: staff · GPT-5.

### Verification
- `node agentkit.mjs sync .` twice — second run wrote 0 and pruned 0.
- `node agentkit.mjs check . --quick` — passed at kit/lock v0.3.0.
- `node agentkit.mjs check . --content` — all citations resolved.
- `node agentkit.mjs check . --taxonomy` — exit 0; 3 dormant local-store waiver notices,
  baseline 3 with no regression.
- `node --test --test-name-pattern "D2 snapshot" agentkit.test.mjs` — 1/1 passed.
- `npm test` — 150/150 passed.
- `git diff --check` — passed.

What we deliberately did NOT do: delete ignored local knowledge-base or research files. They remain
local by design and are not part of the public distribution.

## [0.2.0] — 2026-08-10 — public extraction

### Added
- Public standalone release of `agentkit` as a vendor-agnostic agent kit under the MIT license.
- Canonical `.agent/` authoring surface with vendor-specific generation and lockfile drift checks.
- Ship-safe templates for local fleet configuration and MCP configuration.
- Test coverage for selection, generation, synchronization, drift detection, adoption, and content
  integrity.

### Changed
- Reorganized the repository as a public distribution kit. Private fleet rosters, local reports,
  working state, generated mirrors, and external source material remain ignored.
- Preserved vendor differences in adapter code instead of mirrored authoring trees.

### Verification
- `npm test` — 150/150 passed.
- `node agentkit.mjs check . --quick` — passed.

Earlier internal development history is intentionally omitted from this public changelog.
