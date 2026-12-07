# Engineering conventions

**Status:** Draft (to be completed at M0)

## Repository layout (planned)
```
backend/     Django project + DRF apps
frontend/    React + TypeScript (Vite) PWA
docs/        documentation
.claude/     AI workflow: skills, agents, hooks
```

## Tooling (decided, see [ADR 0002](../decisions/0002-baseline-stack.md))
| Area | Backend | Frontend |
|---|---|---|
| Tests | pytest | Vitest; Playwright E2E on a phone viewport |
| Lint / format | ruff | ESLint + Prettier |
| Types | mypy | TypeScript strict |
| API contract | OpenAPI schema from DRF | Generated typed client |

Shared tooling: pre-commit hooks, GitHub Actions CI running all checks, Docker Compose for local development.

## Testing and verification
How checks are organised and enforced is decided in [ADR 0004](../decisions/0004-verification-and-enforcement.md). **Status: decided, not yet built.** Until the build order in that ADR is done, only the owner's review and the model-run reviews apply.

### One command
`scripts/check` runs every check, in a fast mode (changed files) and a full mode (everything). Git hooks, Claude Code hooks, and CI all run this same command. Docs checks use only the Python standard library. Code checks join it at M0.

### Test layers (from M0)
| Layer | Backend | Frontend | What it proves |
|---|---|---|---|
| Unit | pytest | Vitest | Pure rules: price warnings, allocation and assignment, merge rules, image preparation, the live-scan trigger on recorded frame sequences |
| Integration | pytest + DRF test client on a real PostgreSQL | Vitest + MSW | Endpoints, permissions, the price cache and its concurrency, idempotent writes |
| Contract | pytest | Vitest | The Brickognize and BrickLink response shapes match the fixtures; the OpenAPI schema and generated client are current |
| End to end | | Playwright on a phone viewport, against the local stack with recorded fixtures | The main flows: scan to price card, waitlist to inventory, a correction |

The database in tests is PostgreSQL, not SQLite, because the price cache relies on its TTL columns and locking.

### Rules that must be tests
Each rule in [AGENTS.md](../../AGENTS.md) that a machine can check has a test:
- **No live third-party calls.** Backend tests fail on any socket that is not the test database or localhost. Frontend tests run MSW with unhandled requests set to error, and Playwright blocks every non-local request. CI has no Brickognize or BrickLink credentials.
- **Caching and load.** A repeated price request makes no upstream call; concurrent requests for one key cause one fetch; TTLs hold at their boundaries with a frozen clock (12 h price, 6 h item lookup and BrickLink thumbnails, 24 h known colors and color list); an expired price is never served; quota exhaustion shows "Price unavailable"; the Brickognize client keeps one request in flight, spaces requests at least 2 s apart in live scan and several-parts photos, never retries on its own, and backs off after errors and `429`.
- **Privacy.** No backend endpoint accepts an image; the only outbound request that carries image bytes goes to Brickognize; image preparation removes EXIF and GPS data (tested with a fixture photo that has them).
- **Security.** Every user-data endpoint is tested for isolation (user A cannot read or change user B's data). The test enumerates the URL patterns, so a new endpoint without an isolation test fails. BrickLink credentials never appear in an API response or in the built frontend.
- **Idempotency.** Repeating a write with the same client ID or operation ID has no further effect.
- **Spec rules.** Allocation never exceeds the need or the free quantity; "Mark as built" is all or nothing; a merge keeps the notes of both entries; the export is a consistent snapshot in which every cross-reference resolves.

### Fixtures
- Recorded API responses live in one fixtures folder, each with a provenance note: the endpoint, the date, and whether it was **recorded** or **synthetic**. BrickLink fixtures are synthetic until spike S-00 replaces them with recordings, and CI lists the synthetic ones.
- Fixtures hold API responses only. Test images are photos the owner took or generated images, with no personal surroundings or location data.
- Fixtures are never refreshed by a test run. They are re-recorded on purpose, by hand, and the change is reviewed.

### Acceptance criteria and tests
Acceptance criteria in a task spec are numbered (`AC1`, `AC2`, …). A test names the criterion it proves, for example `M1-001-AC3`, and `scripts/check` fails when a task in `review` or `done` has a criterion with no test, or a test names a criterion that does not exist. A criterion that only a person can judge is tagged `manual` and goes on the owner's review checklist.

### Docs checks (first to be built)
Relative links and anchors; a valid status line in every document; the feature, ADR, and task indexes match the files; no secret-shaped strings or committed `.env` files; no private references in public files; Conventional Commits with no `Co-Authored-By`; and pinned facts that must agree across documents. The checker has its own tests, using deliberately broken sample documents.

### Coverage
No global coverage threshold at first. Coverage is reported, and a threshold, or a rule on changed lines, is decided after M1 when there is real code to measure.

### What CI runs
The full `scripts/check` on every push to `main` and on pull requests, with no production secrets. A red `main` is fixed before other work.

## Secrets
- Secrets live in a local `.env` file, which is gitignored. A committed `.env.example` lists the variable names with no values.
- BrickLink credentials exist only on the backend.

## Git
- Commit to `main` while the project is solo.
- Small commits using [Conventional Commits](https://www.conventionalcommits.org) (`type(scope): summary`; types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`), with a body stating why when it isn't obvious.
- Every change is reviewed by the owner before it is committed.
- Git hooks live in `.githooks/` and are enabled once per clone with `git config core.hooksPath .githooks`. They give fast feedback and can be skipped with `--no-verify`, so CI is the shared record ([ADR 0004](../decisions/0004-verification-and-enforcement.md)).

## To be specified at M0
Exact versions, commands, Django app layout, frontend folder structure, coding style details.
