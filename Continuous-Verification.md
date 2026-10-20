# Continuous Verification

Palazzo consumes the pinned public Clouseau action. Shared scoring and review
logic live in Clouseau; `.github/clouseau.json` selects Palazzo's real checks,
purpose contract, models, repair bound and deployment workflow.

## Required path

1. A ready PR starts read-only unit/coverage and real runtime jobs in parallel.
   Unit tests include all application sources with exact 100% line/branch
   coverage, type-checking, dependency audit and workflow-security tests. The
   pinned container validates real media, Liquidsoap, Icecast, lifecycle, output
   bytes and bounded Prometheus metrics.
2. The combined `verify` job requires both jobs to succeed. It loads coverage
   only from its own run and attempt. Clouseau validates the original `src/`
   inventory and native Istanbul counters, including unloaded source files.
3. A separate read-only metadata job loads only main and the pinned reviewer.
   It waits for the exact PR revision's required checks to succeed. A stamped PR
   then receives signature, source, policy, expiry and score verification without
   AI credentials or calls. A malformed stamp holds approval without a paid retry.
4. For an unstamped PR, the examiner and independent challenger assess each material capability and
   mechanism. Fit, Need and Proportionality must each reach 80. A causal technical
   finding at 70 or higher blocks; integrity and completeness gates cannot be
   averaged away. The PR receives scored findings and their source evidence.
5. For that CI AI route, Jev handles domain fit, excess abstraction and excess authority when its
   evidence is decisive. DeepSeek grades remaining and unresolved factors in a
   combined batch. Settled negatives remain in the evidence ledger; automated
   investigation must establish resolution rather than sample again for a pass.
6. A separate credentialed job verifies the completed record, approves the exact
   head and enables GitHub's native auto-merge. Main requires passing native
   checks, fresh approval after the last push, current base and resolved review
   conversations, with no deletion/force-push bypass.

## Human decisions and bounded repairs

Ordinary bug fixes, meaningful tests and proportionate maintenance can merge
without human review. A change in product direction, authority or protected
review controls requires gaulatti's decision. A commit-bound `/approve-intent`
confirmation acknowledges purpose only; it cannot waive failed tests, coverage,
test integrity or blocking technical findings. It triggers metadata reassessment,
not another container build.

Automatic repairs are limited to two attempts, with an independent author
credential and a new CI/review on the new head. Fork PRs never receive that
credential. External contributors use the same coverage and scoring policy;
GitHub may separately require a maintainer to authorize a first fork workflow
run. All contributor code runs without provider, repair or approval secrets.

Private bastille access is optional: checked-in managed snapshots keep agent
execution available to contributors without central access.

## Deployment handoff

A GITHUB_TOKEN merge does not normally start push-triggered workflows. Clouseau's
separate finalizer verifies the merge and dispatches `deploy.yml` when runtime
paths changed. The deployment workflow accepts both main pushes and explicit
dispatch, keeps deployments serialized, and retains the existing on-premises or
Cumulus candidate/rollback path.

Documentation-only changes do not rebuild production. A merged PR, a successful
deployment workflow, and actual live playback are separate milestones. Do not
report the station deployed or healthy from a green CI or merge alone.

## Required local review for agents

Before creating any PR, agents must run the current shared Clouseau skill using
their authenticated coding harness, fix its reported findings, and rerun review
after repairs against the final committed change. The review must pass before
the agent creates a ready PR. Preserve negative results and follow the shared
repair bound; unresolved findings stop PR creation.

Publish the passing signed receipt and put its returned marker in the initial
PR body. The protected CI verifier checks the enrolled public key, matching
author, exact source/base, reviewer, policy, evidence, expiry and deterministic
scores. That path has no AI provider credentials and makes no additional AI
review calls. Invalid receipts hold approval without a paid fallback.

Manual and dependency-bot PRs without a stamp use the independent CI AI reviewer.
Every contribution still runs the real tests, exact 100% line/branch coverage and
container checks. Agent setup needs the local harness login; it remains separate
from CI installation and API credentials. `AGENTS.md` owns the mandatory agent
rule and `CLAUDE.md` points to it. Never push directly to protected `main`.

## Reading the review report

The initial report shows a plain-language decision, one scorecard with the
lowest product scores across both reviewers, and one entry per causal technical
finding. Each finding states its consequence, blocking score, affected area,
evidence and required outcome. Rework, reviewer disagreements, owner questions,
integrity holds and unresolved prior blockers remain visible.

Expand **Scoring and evidence** for the unchanged formulas, individual grades,
both reviews, source excerpts and persistent finding history. Large audits keep
lossless linked evidence pages. This formatting uses the existing review record
and spends no additional model tokens. Review, approval, merge, deployment and
live playback remain separate results.
