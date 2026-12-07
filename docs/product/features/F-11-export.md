# F-11: Export
**Status:** Draft

## Goal
Two exports. A **full data export** gives users a copy of everything they own in the app, so their collection is never locked in (NFR-06). A **wanted-list export** turns the parts a minifigure target is still missing into a file the user can upload to BrickLink, so they can go and buy them.

## User stories
- As a user, I want to download all my data, so that I have a backup and can leave with my collection.
- As a collector, I want to export the missing parts of a figure as a BrickLink wanted list, so that I can shop for them without typing them in.
- As a collector, I want one wanted list for all the figures I am building, so that I can shop for them in one go.

## Behavior

### Full data export (JSON)
A **Download my data** action (in Settings, F-12) generates one JSON file for the signed-in user and downloads it to the device. Nothing is emailed, and no copy is kept on the server.

**What the file contains** (everything the user owns):
- **Inventory entries:** item type, item number and name, the catalog image address, color (ID and name; empty for "Color not set"), condition, quantity, notes, the groups the entry is in, and when it was created (F-08).
- **Groups:** name and color (F-09).
- **Targets:** the figure (item type and number), status, and created and built times (F-10).
- **Allocations:** which inventory entry and which part of which target, and how many pieces (F-10).
- **Waitlist entries:** the selected item, color, condition, quantity, and target (with whether it was suggested or chosen by the user). The scan's candidate list and predicted colors are not included, since they are not user data and are not needed to restore an entry.
- **Settings:** the user's settings (F-12).
- **Account:** the email address and the creation time. Never the password hash, session data, or tokens (F-13).

**What it does not contain:** prices (they are not stored), photos (they never reach the server), and data derived from BrickLink catalog caches, such as a figure's part list.

**Format:**
- A single UTF-8 JSON file with a header: `format` (`pieceful-export`), `version` (an integer), and `exported_at`.
- IDs are the client-created UUIDs the app already uses, and entries refer to each other by those IDs (an entry lists group IDs; an allocation names an entry and a target). This keeps the file self-consistent and importable later.
- **Versioning:** adding a field does not change the version; renaming, removing, or changing the meaning of a field does. The format is documented in the repository, with an example file.
- The export is a **consistent snapshot**: it is read in one database transaction, so a change made while it is generated is either fully in or fully out.
- File name: `pieceful-export-<date>.json`.

### Missing parts as a BrickLink wanted list (XML)
A target's **missing parts** list ([F-10](F-10-minifigure-targets.md#target-detail)) is the parts the figure needs, minus what is allocated to it. It can be exported in BrickLink's wanted-list XML format, for upload to a BrickLink wanted list.

- **One target:** an **Export missing parts** action on the target detail view.
- **All in-progress targets:** the same action on the target list. The missing quantities of every in-progress target are added together per item and color, so a part needed by two figures appears once with the summed quantity. Complete and built targets add nothing.
- **Content of each item:** the item type, the item number, the BrickLink color ID, and the missing quantity as the minimum wanted. No condition is set, since allocation ignores condition ([F-10](F-10-minifigure-targets.md#effects-on-the-inventory)) and BrickLink then treats the item as wanted in any condition. No price limit and no remarks are written.
- The file is generated in the browser from the part lists the app already has, or on the server from the cached part lists, and downloaded. It contains no user data other than the parts themselves.
- Pieces the user owns but has not allocated are **not** subtracted, because progress counts allocations only (F-10). The export screen says so, and offers "Use pieces you already own" for the target first.
- File names: `pieceful-wanted-<figure number>.xml` and `pieceful-wanted-all-targets-<date>.xml`.
- The format is BrickLink's: an `INVENTORY` root with one `ITEM` per part, containing `ITEMTYPE`, `ITEMID`, `COLOR`, and `MINQTY`. **To verify** against BrickLink's own help pages (the site was unavailable when this was written): the exact tags and item-type codes, whether an XML declaration is allowed, and how a missing condition is read.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| Nothing to export | No data at all | The JSON export still works and gives a file with empty lists |
| Generating | The export takes more than a moment | "Preparing your export…" and the other controls stay usable |
| Export failed | A server error | "The export couldn't be created. Try again." Nothing is downloaded |
| Too many requests | The user asks for exports repeatedly | "Please wait a moment before exporting again." |
| Nothing missing | The target (or all in-progress targets) has no missing parts | The wanted-list action is disabled with "Nothing is missing" |
| No in-progress targets | The list has none | The all-targets action is not offered |
| Part list not loaded | A target's part list is not cached and cannot be loaded | "The part list can't be loaded right now." No file is created, and the targets that failed are named |
| Part list loading | Combined export, lists still loading | A progress indicator; the file is created when all lists are loaded |

## Acceptance criteria
- [ ] "Download my data" downloads one JSON file with the header (`format`, `version`, `exported_at`) and all of: inventory entries, groups, targets, allocations, waitlist entries, settings, and the account email and creation time.
- [ ] The JSON file contains no prices, no scan candidate lists, no password hash, session data, or tokens.
- [ ] Every cross-reference in the file (entry to group, allocation to entry and target, waitlist entry to target) points to an ID that exists in the file.
- [ ] The export is a consistent snapshot of the user's data, and contains only the signed-in user's data.
- [ ] An account with no data produces a valid file with empty lists.
- [ ] The file format and its versioning rule are documented in the repository, with an example.
- [ ] A target's wanted-list export lists each missing part with item type, item number, BrickLink color ID, and the missing quantity, and lists no part that is fully allocated.
- [ ] The all-targets export sums the missing quantities of in-progress targets per item and color, and includes nothing from complete or built targets.
- [ ] The wanted-list export is disabled when nothing is missing, and creates no file when a part list cannot be loaded, naming the failed targets.
- [ ] The wanted-list export makes no price request and no BrickLink call beyond loading part lists that are not cached.
- [ ] Repeated exports are rate-limited per user.
- [ ] All tests use recorded fixtures; none call Brickognize or BrickLink.

## Third-party load
- **Brickognize:** none.
- **BrickLink, JSON export:** none. The file is built from the user's own data.
- **BrickLink, wanted list:** no price calls. It reads the targets' part lists from the shared catalog cache (see [F-10](F-10-minifigure-targets.md#third-party-load)); a part list that is not cached costs one catalog call, with one fetch per key and identical requests merged, as when a target is opened. The all-targets export may need several lists, so they are loaded paced, in the same way as when scanning with several targets. Nothing is fetched for complete or built targets.
- **Own server:** the full export reads all of a user's data in one request, so it is rate-limited per user (DRF throttles, with the Deploy + accounts milestone). It is streamed, and nothing is stored.

## Out of scope
- **Import**, from this format or from other services (BrickLink, Rebrickable). The format is designed so that an import can be added later.
- A CSV or spreadsheet export of the inventory.
- Exporting a subset (one group, a filtered list, selected entries).
- Exporting wanted lists for sets or collectible series, or lists that subtract unallocated inventory pieces.
- Exports in other services' formats (for example BrickOwl) and sending the file anywhere.
- A scheduled or automatic backup, and exporting prices or price history.
- Account deletion (F-13), which is separate from export.

## Open questions
- **Part list freshness.** The wanted list uses the targets' part lists from the catalog cache. Which cache lifetime applies to a part list under the BrickLink freshness limits is set with the architecture (item content: 6 hours).
- **Account fields.** Which account fields are listed in the export is settled in F-13.
- **Settings.** The settings that exist, and so appear in the file, are set in F-12.
- **Size.** If a very large inventory makes the file too big to build in one request, the export moves to a background job; the limit is set in the architecture.
