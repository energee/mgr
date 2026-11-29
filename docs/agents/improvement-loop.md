# The improvement loop

How this repo improves itself, which automation owns which kind of change,
and which model tier each one runs. Read this before adding a new automated
workflow — extend one of these loops instead if it fits.

## The loops

**Status as of 2026-11-29: 9 of the 10 loops below are paused.** Every
scheduled workflow except `feedback-distill.yml` currently reads
`disabled_manually` (confirmed via `gh api -X GET
repos/{owner}/{repo}/actions/workflows` — `gh workflow list` / `gh run view`
need interactive approval and hang in this harness, so use the API form).
This includes `test.yml`, which carries 3 of `main`'s 4 required status
checks, so no PR can merge regardless of content. The cadences in the table
below describe each loop's design, not its current live state — check the
API before assuming any of them ran this week. Full history in the
2026-11-29 entry near the bottom of this section.

| Loop | Cadence | Owns | Model |
|------|---------|------|-------|
| [Sentry harness](../sentry-harness-setup.md) | Weekdays (17:00 UTC) | Production/runtime bugs → fix PRs | Sonnet |
| [Scheduled health audit](health-audit-and-issue-triage.md#scheduled-automation) | Weekly (Wed 13:37 UTC) | Static correctness audit → deduplicated issues | Default |
| Nightly Bug Patrol (`bug-patrol.yml`) | Daily (07:00 UTC) | One small, high-confidence bug fix → single PR | Sonnet |
| [autoharness](autoharness.md) | On demand (`autoharness optimize`) | Mechanical `src/lib` refactors | Sonnet |
| Quality re-grade (`quality-regrade.yml`) | Weekly (Mon 06:00 UTC) | [quality.md](quality.md) scorecard + trend log → docs-only PR | Sonnet |
| Weekly Feedback Distillation (`feedback-distill.yml`) | Weekly (Sun 08:00 UTC) | Recurring corrections → docs-only PR (this loop) | Default |
| Docs Dream Sweep (`docs-dream.yml`) | Weekly (Sat 04:00 UTC) | Doc rot — broken links, provable doc contradictions → docs-only PR | Sonnet |
| CI gates (`test.yml`, `db-lint.yml`, `make check`) | Every PR (static+unit); weekday nightly (build+E2E) | Coverage ratchets, DB lint, type/lint/test | none |

(The re-grade was rebuilt 2026-07-24: v1 was removed the same day after 10
runs that produced nothing — it lacked `--allowedTools`. The rebuild pins the
allowlist explicitly and, like every scheduled agentic workflow, ends in the
`require-durable-outcome` gate; the once-promised scheduled-agent replacement
was never built and that route is retired.)

(~~Bug Patrol's 07-26 permission-denial pattern~~ and ~~sentry-fix's
2026-08-23 retire/revise flag~~ — both superseded 2026-09-29, not resolved:
`bug-patrol.yml` and `sentry-harness.yml` were manually disabled that day as
part of a 9-workflow pause (see the 2026-11-29 entry below), which moots the
fine-grained turn-cap/permission-denial/noisy-Sentry-signature analysis that
used to live here. A disabled workflow produces zero runs, zero PRs, and
zero permission denials by construction — that's a blunter fact than
anything the removed paragraphs measured, and it's the one worth checking
first. Re-open the underlying questions (does the turn cap still bite? is
sentry-fix still dominated by `Unregistered API key` noise?) only after each
workflow is re-enabled and has produced a few live runs to measure.)

The loops compose: CI gates make the generative loops safe (a bad
automated PR cannot merge green), and the weekly re-grade tells you whether
the week's merges actually moved codebase health — its trend log is the
feedback signal for where to point the next autoharness campaign or manual
session.

## Model-tier policy

Rule of thumb: **the stronger the external gate, the lighter the model.**

- **Sonnet** for anything whose output is mechanically validated before it
  lands: sentry-fix PRs (reproducing test + typecheck/test/lint + `make
  check` + review pass), autoharness proposals (typecheck+vitest screening),
  rubric-driven regrades. A weaker model here costs retries, not correctness.
- **Default/stronger model** for work where the gate is human judgment:
  interactive sessions, design decisions, `@claude` mentions (`claude.yml`
  intentionally stays on default). Automated per-PR review was removed
  2026-07-16 with the CI minutes diet — run `/code-review` locally before
  pushing, or comment `@claude review this` on a PR for an on-demand pass.
  The scheduled health audit also stays on the default model because a schema
  can validate finding shape but cannot mechanically prove the diagnosis.

## Durable outcomes

Every scheduled agentic workflow ends in
`.github/actions/require-durable-outcome`: it must leave a PR, a verifiable
citation, or an evidence-citing `quiet-run.md` — otherwise the run goes red.
Quiet no-op runs are healthy; an *undetectable* no-op run is the failure mode
that killed re-grade v1. The weekly distillation reads a deterministic loop
scoreboard (4-week PR acceptance per loop) so a loop whose output stops being
merged becomes a visible retire/revise candidate instead of silent API spend.

Distillation itself is two-directional: every promotion must name the
observable behavior it should change and the recurrence signal that would mark
it failed, and every weekly PR must also propose retirements (gotchas entries
now enforced by gates, routes to removed things, promotions that changed
nothing). Enforced knowledge accumulates; prose must not.

**A zero-merge stretch on the scoreboard has two different causes — check
which one before naming a retire/revise candidate.** Observed 2026-08-09: 8
automated PRs sat open, green across every check, and unreviewed — spanning
`bug-patrol`, `sentry-fix`, `quality-regrade`, this loop's own #732, and one
dependabot bump, open 0-9 days. #722 was the last PR of any kind to merge, on
07-31, a 9-day gap as of this writing. That is a review-capacity gap,
not a loop-quality signal, and it would produce exactly the same flat merge
line the scoreboard uses to flag a failing loop. Before naming a loop a
retire/revise candidate on a falling merge rate, check `gh pr list --state
open --json number,createdAt,statusCheckRollup` for that loop's label: if the
open PRs are clean and mergeable, the signal is a human backlog, and the
fix is "clear the queue," not "revise the prompt." Falsifies if next week's
scoreboard shows merges resuming without a queue-clearing session; stays a
live risk to scoreboard-reading — recheck it every week — as long as 5+
mergeable automated PRs stay open past 7 days.

**That 08-09 stretch was a 9-day preview of a much larger stall, confirmed
again 2026-11-29.** Nothing has merged to `main` since #949 (2026-08-23) —
98 days as of this entry. 9 of the 10 loops in this doc's own table are
`disabled_manually` (confirmed via `gh api -X GET
repos/{owner}/{repo}/actions/workflows`), including `test.yml`, so no PR can
merge regardless of content; that root cause was first named 2026-10-18 and
is now 42 days outstanding as a human action item. Two new facts this week,
both actionable:

1. **This loop's own durable-outcome gate has now missed twice, not once.**
   The 2026-11-01 scheduled run (`41287674740`) finished its distill step
   `success` but `Require durable outcome` `failure` — clean completion, no
   PR, no `quiet-run.md`. 11-08 and 11-15 were clean. 11-22
   (`45041220890`) repeated the exact same miss. That's 2 of the last 4
   scheduled runs, not the "wait for a third occurrence" bar a prior reading
   set before escalating. Promote now rather than later: `feedback-distill.yml`'s
   prompt should carry an explicit closing guardrail — "whatever the outcome,
   end by writing a PR or `quiet-run.md`; a run that does neither fails red" —
   the same pattern `sentry-harness.yml` already uses, instead of leaving the
   requirement implicit in this doc. Observable behavior: the `Require durable
   outcome` step's conclusion on `feedback-distill.yml` runs. Recurrence
   signal: falsifies once the prompt carries the explicit guardrail and the
   next run after that succeeds; stays open (and escalates further) if a third
   miss lands before the prompt changes.
2. **This loop has stacked 10 same-label PRs with zero merges**
   (#959, #965, #968, #973, #978, #981, #982, #983, #985, #986 —
   2026-08-30 through 2026-11-15), each proposing overlapping edits to these
   same three files, because every run opens a fresh branch/PR regardless of
   how many earlier ones are still open. That's distinct from the
   no-new-fact self-throttle idea floated in #982/#983/#985/#986 (none of
   which have landed, so it isn't in force yet) — this is about volume, not
   content. Propose a cap: once 5+ PRs under one loop's label are open and
   unmerged for 14+ days, the next scheduled run should write `quiet-run.md`
   citing the oldest open one instead of opening another, until a human
   clears the backlog. Observable behavior: open-PR count and oldest-open-age
   per loop label (the scoreboard already has the count; age needs one more
   column). Recurrence signal: falsifies if next week's count stops growing
   while the backlog stays unmerged; fails if it keeps growing after the cap
   is adopted.

## Worker epochs

Two loops (health audit, feedback distillation) deliberately ride the
claude-code-action **default** model; the others pin Sonnet. The durable-
outcome gate echoes `worker-epoch: model=<id>` into every run's step summary.
When that id changes — usually via a dependabot bump of the pinned
claude-code-action SHA, or Anthropic moving the action default — treat it as a
**new worker epoch**: requalify the affected prompts against a recent run or
two, and ask the subtraction question (is any scaffolding now redundant?)
before adding anything new. Current epoch at last review (2026-07-24):
Sonnet loops on `claude-sonnet-5`, default loops on the action default.

## Weekly rhythm

**As of 2026-11-29, steps 1-4 are dormant**: sentry-fix, quality-regrade,
and the health audit all depend on workflows currently `disabled_manually`
(see "The loops" above), so there is nothing to merge, no re-grade PR, and
no audit issues until those are re-enabled. Step 5 still applies to any
manual session.

1. Merged sentry-fix PRs accumulate during the week; review/merge them like
   any PR. `needs-human` label = the harness gave up, finish manually.
2. Monday's re-grade PR shows what shifted. A falling grade names the next
   target.
3. Wednesday's health audit checks recent changes and one rotating correctness
   domain. Review its automated issues before implementation.
4. Point a bounded loop at that target: an autoharness campaign if it's
   mechanical cleanup in `src/lib`, a normal session otherwise.
5. Ratchet what you fixed: bump the vitest coverage floor / shrink an
   allowlist so the gain can't silently regress.
