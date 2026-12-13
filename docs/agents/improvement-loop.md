# The improvement loop

How this repo improves itself, which automation owns which kind of change,
and which model tier each one runs. Read this before adding a new automated
workflow — extend one of these loops instead if it fits.

## The loops

**Status as of 2026-12-13: 9 of the 10 loops below are still paused.**
`bug-patrol.yml`, `sentry-harness.yml`, `health-audit.yml`,
`quality-regrade.yml`, `docs-dream.yml`, `live-drift.yml`, `prod-health.yml`,
`nightly-watch.yml`, and `test.yml` have read `disabled_manually` since
2026-09-29 — confirm with `gh api -X GET
repos/{owner}/{repo}/actions/workflows --jq '.workflows[] | {name, state}'`
(`gh workflow list` / `gh run view` prompt for interactive approval and hang
in this harness; the `gh api` form doesn't). `test.yml` carries 3 of `main`'s
4 required status checks, so **no PR can merge, of any kind, regardless of
content**, until a human re-enables it. This has now held for 75 days
straight. Full detail, including two new facts gathered this week, is in the
2026-12-13 entry under "Durable outcomes" below — read that before trusting
any cadence in the table as this loop's *live* behavior rather than its
design.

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
2026-08-23 retire/revise flag~~ — both superseded 2026-09-29, not resolved.
`bug-patrol.yml` and `sentry-harness.yml` were among the 9 workflows manually
disabled that day (see the status banner above and the 2026-12-13 entry under
"Durable outcomes" below), which moots the fine-grained turn-cap /
permission-denial / noisy-Sentry-signature analysis that used to fill this
space: a disabled workflow produces zero runs, zero PRs, and zero permission
denials by construction, and that blunter fact is the one worth checking
first. Re-open the underlying questions (does the turn cap still bite? is
sentry-fix still dominated by `Unregistered API key` noise?) only after each
workflow is re-enabled and has produced a few live runs to measure against.)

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

**That 08-09 stretch was a 9-day preview of a much larger, still-unresolved
stall — read this entry before trusting any PR-acceptance number in this
file.** Nothing has merged to `main` since #949 (2026-08-23) — **112 days**
as of 2026-12-13, up from 98 at the last reading of this entry (2026-11-29).
The root cause named 2026-10-18 is unchanged: 9 of this doc's 10 loops are
still `disabled_manually` (confirmed again today via the `gh api -X GET`
check in the status banner above), including `test.yml`, so no PR can merge
regardless of content. That human action item — re-enable `test.yml` first,
since it alone gates 3 of `main`'s 4 required checks — is now **75 days**
outstanding (since 2026-09-29). This entry supersedes the 2026-11-29 reading
of the same facts (then carried in now-superseded PRs #986/#987); two things
changed since:

1. **The durable-outcome gate on this very workflow has now missed a third
   time, crossing the escalation bar the 2026-11-29 reading itself set.**
   Misses: 2026-11-01 (`41287674740`), 2026-11-22 (`45041220890`), and
   2026-12-06 (`47675536771`) — each the identical pattern: the `Distill and
   open a docs-only PR` step completes `success`, then `Require durable
   outcome` fails because that step left neither a PR nor `quiet-run.md`.
   That's 3 of the last 6 scheduled runs. The fix — an explicit closing
   guardrail in `feedback-distill.yml`'s prompt, "whatever the outcome, end by
   writing a PR or `quiet-run.md`; a run that does neither fails red," mirror
   of `sentry-harness.yml`'s existing pattern — is the *same* fix
   `bug-patrol.yml` needed for its own 08-03 recurrence of this gap (see the
   condensed note above). Two independent workflows have now hit this
   identical authoring gap; promote the guardrail sentence into both prompts
   in the same change rather than treating either as a one-off. Observable
   behavior: the `Require durable outcome` step's conclusion on
   `feedback-distill.yml` and `bug-patrol.yml` runs. Recurrence signal:
   falsifies once both prompts carry the explicit guardrail and the next
   run of each succeeds; stays open (and the "do it now" framing strengthens
   further) if a fourth miss lands on either workflow before the prompts
   change.
2. **PR-stacking is systemic across every paused loop, not specific to
   feedback-distill.** The 2026-11-29 reading flagged 10 stacked
   `feedback-distill` PRs as a volume problem and proposed a per-label cap.
   Today's count: 31 open PRs total — `bug-patrol` 11 (oldest #952,
   2026-08-25, 110 days open), `feedback-distill` 11 (oldest #959,
   2026-08-30, 105 days open), `quality-regrade` 6, `docs-dream` 1, plus 2
   dependabot bumps — every one of them unreviewable until `test.yml`
   re-enables. The feedback-distill count did *not* grow this week (stayed
   at 11, now including #987), but not because a cap engaged: the would-be
   12th run (12-06) hit the durable-outcome miss above instead of opening a
   PR. Don't read that flat count as the self-throttle working; it's the
   same gap in item 1 producing a different-looking symptom. Escalate the
   cap from "feedback-distill only" to every loop label in the table above:
   once 5+ PRs under one label are open and unmerged for 14+ days, the next
   scheduled run of that loop should write `quiet-run.md` citing the oldest
   open one instead of opening another. Observable behavior: open-PR count
   and oldest-open-age per loop label (the scoreboard has the count; age
   needs one more column). Recurrence signal: falsifies once the cap is
   adopted in each loop's prompt and per-label counts stop growing;
   stays failed if any label's count keeps growing after adoption.
3. **Consolidation recommendation (not a promotion — a one-time cleanup
   note for whoever re-enables the workflows):** #959 through #987 (10 prior
   `feedback-distill` PRs) and this PR all describe the same underlying
   stall with incrementally updated numbers. Once `test.yml` is re-enabled
   and one of these merges, close the rest as superseded duplicates rather
   than reviewing all 11 individually — reviewing each on its own merits
   spends human attention the self-throttle rule was meant to save.

Until `test.yml` is re-enabled, further weekly distillation runs that find no
fact beyond "the stall continues" should write `quiet-run.md` rather than add
a 12th PR — the self-throttle this doc has floated since 2026-10-11 keeps
getting overridden by a genuinely new fact each week (a second miss, then a
third, then the systemic-stacking count above); once those are promoted,
expect the quiet weeks to actually land as `quiet-run.md`, not as PR #13.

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

**Dormant since 2026-09-29, confirmed again 2026-12-13**: steps 1-4 depend on
workflows that are all `disabled_manually` (see "The loops" above), so there
is nothing to merge, no re-grade PR, and no audit issues until a human
re-enables them. Step 5 still applies to any manual session.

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
