# 0004: Verification and enforcement

**Status:** Accepted
**Date:** 2026-12-07

## Context
Until now, changes are checked only by written rules ([AGENTS.md](../../AGENTS.md), the [Definition of Done](../process/definition-of-done.md)), by review prompts that an AI session runs when asked (`/sync-docs`, `/tech-review`, the `design-reviewer` agent), and by the owner's review before each commit. There are no tests, no CI, no git hooks, and no Claude Code hooks beyond one that prints the progress log. A rule that exists only as text can be skipped by mistake, by an AI session, or by habit, and a regression is found only if someone happens to look.

The project has rules that matter and can be checked by a machine: user images never reach the backend, Brickognize and BrickLink calls are cached and throttled, no live calls in tests, no secrets in files, no `Co-Authored-By` lines, relative links that resolve, and facts that must agree across documents (the BrickLink freshness drift of 2026-11 is an example). Other problems are about meaning, such as one spec contradicting another, and need a reviewer.

[ADR 0002](0002-baseline-stack.md) already chose the code tooling (pytest, ruff, mypy, Vitest, ESLint, Prettier, TypeScript strict, Playwright, pre-commit hooks, GitHub Actions). This ADR decides how checks are organised and **where they are enforced**, so that they cannot be bypassed by accident.

## Options
1. **Written rules and owner review only (the status quo):** no cost. Nothing runs, so regressions and rule violations are found late or never, and an AI session can skip any step.
2. **Local checks only (git hooks, a script):** fast feedback. `git commit --no-verify` skips every hook, so it is not a gate.
3. **One check command, run in three places, with CI as the shared record:** the same script is run by git hooks (fast feedback), by Claude Code hooks (which block an AI session's commit or push when checks fail, and cannot be skipped by the model), and by GitHub Actions on every push. `main` stays open for direct commits, so CI reports failure and does not block.
4. **Protect `main` with required status checks and pull requests:** the only option that blocks a bad change from reaching `main` even when the owner pushes. It replaces the commit-to-main rule with a pull-request flow, which is overhead for a solo project.

## Decision
**Option 3**, and the following design.

**One entry point.** A single command, `scripts/check`, runs every check. It has a fast mode (changed files, used by commit hooks) and a full mode (used before a push and in CI). Locally, in git hooks, in Claude Code hooks, and in CI it is always the same command, so there is no second definition of "passing". At first it runs docs checks only; the code checks (tests, lint, types) are added to it at M0. The docs checks are written with the **Python standard library only**, so they add no dependency.

**Layers** (each layer is a safety net for the one before it):
| Layer | Purpose | Can it be bypassed? |
|---|---|---|
| Claude Code hooks and permission rules | Block an AI session's `git commit` and `git push` when `scripts/check` fails; deny `--no-verify` and force-push; ask the owner before an AI edit to the checks themselves (the check script, hooks, CI workflow, Claude settings); run the fast docs check right after a doc is edited | Not by the model. The owner can still use git directly. A shell command can still change a protected file, so CI is the backstop |
| Git hooks (`commit-msg`, `pre-commit`, `pre-push`) | Fast feedback for everyone: Conventional Commits, no `Co-Authored-By`, fast checks on commit, full checks on push | Yes, with `--no-verify` |
| GitHub Actions CI | Runs the full check on every push to `main` and on pull requests, over the pushed commit range. No credentials for Brickognize or BrickLink exist in CI | It reports failure but does not block, because `main` is not protected (Option 4 is rejected for now) |
| The owner's review | The only gate for meaning: scope, design, contradictions between specs | It is the owner's decision |

**Policy.** A red CI on `main` is fixed before any other work. Protecting `main` with required checks is revisited when someone other than the owner gets write access, and at the start of closed alpha 2.

**What is checked** (details and rationale in [engineering conventions](../process/engineering.md#testing-and-verification)):
- **Docs (now):** relative links and anchors resolve; every document has a valid status line; the feature, ADR, and task indexes match the files; no secret-shaped strings or committed `.env` files; no private references (the notes repository, `CLAUDE.local.md`, home paths) in public files; commit messages follow Conventional Commits with no `Co-Authored-By`; and **pinned facts**: a short list of values that must agree across documents (for example the cache lifetimes in `pricing.md`, F-01, F-05, and the architecture), so a change to one without the others fails.
- **Code (from M0):** the tests and linters of ADR 0002, plus a migration check and a check that the generated OpenAPI schema and TypeScript client are current.
- **Third-party rules as tests:** tests cannot reach the network; a contract test pins the Brickognize response shape; tests assert caching, stampede protection, TTLs with a frozen clock, "an expired price is never served", throttling and no automatic retries, that no user image reaches the backend, that image preparation strips EXIF, that every user-data endpoint is isolated per user, and that write requests are idempotent.
- **Traceability:** each acceptance criterion in a task spec gets a stable ID, and a test names the criterion it proves. A check fails when a task in `review` or `done` has a criterion with no test and no `manual` tag, or a test names an unknown criterion. Criteria that can only be judged by a person (for example "works on a phone") are tagged `manual` and stay on the owner's review checklist.
- **The checker is tested too.** `scripts/check` has its own tests with deliberately broken sample documents, so a check that silently stops working is noticed.

**Model-run reviews stay advisory.** `/sync-docs`, `/tech-review`, and the `design-reviewer` agent find problems of meaning and are still run at phase and task checkpoints. A "review receipt" that a push would require was considered and rejected: the model would write its own receipt, so it would look like a gate without being one.

## Consequences
- **Easier:** regressions and rule violations are found when they are made. The Definition of Done becomes mostly a command to run. An AI session cannot commit or push through a failing check, or quietly weaken a check.
- **Harder:** the checks have to be maintained. The pinned-facts list can go stale, and strict checks produce false positives that have to be tuned. A failing check on an unrelated file blocks a commit until it is fixed or the check is corrected.
- **Not solved:** problems of meaning (one spec contradicting another, a wrong design) still depend on the model-run reviews and the owner. The owner can bypass every layer by using git directly, and `main` is not protected.
- **Third-party load:** none from checks. Tests cannot make network calls, and CI has no BrickLink or Brickognize credentials, so a live call fails instead of authenticating. The load rules (cache, dedupe, throttle, no retries) become tests.
- **Privacy:** tests assert that user images do not reach the backend and that metadata is stripped. Test fixtures contain only recorded API responses and images that the owner took or generated for the purpose; they carry no personal surroundings or location data. The secrets scan runs on every commit and in CI.
- **Security:** CI and test jobs hold no production secrets. The checks themselves are protected by the permission rules above.
- **Reversibility:** high. The script, hooks, and workflow are plain files. Protecting `main` later is a repository setting plus a change to the commit rule.
- **New dependencies:** none now. Candidates for M0 and later, each needing the owner's approval: a network guard for pytest, a dependency audit (`pip-audit`, `npm audit`), coverage reporting, property-based tests, and the `pre-commit` framework in place of native hooks. A separate ADR before closed alpha 2 covers security tooling (static analysis, dependency and vulnerability scanning, an OWASP-based checklist).

### To verify
- The exact Claude Code settings for permission rules on file paths and for hooks that block a tool call (checked against the Claude Code documentation when implementing).
- That GitHub secret scanning and push protection are available for this repository (owner setting; **to verify**).
- Whether commit-range checks in CI need extra handling for the first push and for forced updates.

## Build order
Tracked as tasks once the roadmap is settled. Nothing in this ADR is built yet.
1. `scripts/check` with the docs checks and its own tests.
2. Git hooks, enabled with `git config core.hooksPath .githooks` (documented in engineering conventions).
3. Claude Code hooks and permission rules in `.claude/settings.json`.
4. A GitHub Actions workflow that runs `scripts/check` in full mode.
5. At M0: code checks, the network guard, contract tests and fixtures with provenance, and the criterion-to-test traceability check, all joining the same command and workflow.
