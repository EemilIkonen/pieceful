# Feature specs

**Status:** Living

One file per feature: `F-xx-short-name.md`, using the template below. Features are listed in [requirements](../requirements.md). Specs describe **what and why**. The **how** goes to the [architecture](../../architecture.md), and buildable slices go to [tasks](../../tasks/README.md).

| ID | Spec | Status |
|---|---|---|
| F-01 | [Image upload → price card](F-01-image-upload.md) | Draft |
| F-02 | [Manual capture](F-02-manual-capture.md) | Draft |
| F-03 | [Live scan](F-03-live-scan.md) | Draft; feasibility in spike S-01 |
| F-04 | [Several parts per photo](F-04-several-parts.md) | Draft; approach pending spike S-02 |
| F-05 | [Match correction](F-05-match-correction.md) | Draft |
| F-06 | Pricing | see [pricing rules](../pricing.md) |
| F-07 | [Waitlist](F-07-waitlist.md) | Draft |
| F-08 | [Inventory](F-08-inventory.md) | Draft |
| F-09 | [Groups](F-09-groups.md) | Draft |
| F-10 | [Minifigure targets](F-10-minifigure-targets.md) | Draft; rules in [target assignment](../target-assignment.md) |
| F-11 | [Export](F-11-export.md) | Draft |
| F-12 | [Settings](F-12-settings.md) | Draft |
| F-13 | Accounts | not written |

## Template
```markdown
# F-xx: <name>
**Status:** Draft

## Goal
What the user achieves and why it matters.

## User stories
- As a <user>, I want <action> so that <outcome>.

## Behavior
Step-by-step flow, states, and edge cases. Phone-sized sketch if UI.

## Acceptance criteria
- [ ] Testable statement…

## Third-party load
Which external calls this causes, and how they are cached, deduplicated, or throttled.

## Out of scope
## Open questions
```
