# Definition of Done

**Status:** Draft

A task is done when all of these hold.

## Always
- [ ] Every acceptance criterion in the task spec is met, and each one is proved by a test that names it or is tagged `manual` for the owner's review ([ADR 0004](../decisions/0004-verification-and-enforcement.md)).
- [ ] Nothing outside the task's scope was changed. Unrelated findings were captured as ideas.
- [ ] Docs, feature specs, and ADRs affected by the change are updated. A changed decision has a new ADR.
- [ ] The task status and board in `docs/tasks/` are updated.
- [ ] The design reviewer agent found no unresolved issues.
- [ ] The owner has reviewed the change before it is committed.

## For code (from M0)
- [ ] Tests added or updated, and all tests pass.
- [ ] Lint, format, and type checks are clean.
- [ ] `scripts/check` passes in full mode, locally and in CI (the command exists once the build order in ADR 0004 is done).
- [ ] CI is green.
- [ ] New third-party calls are cached, deduplicated, or throttled, as described in the task.
- [ ] UI works on a phone viewport and on desktop.
