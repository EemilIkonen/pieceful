# F-04: Several parts per photo
**Status:** Draft (approach pending spike S-02)

## Goal
The user photographs a handful of pieces laid out on a plain surface, and each piece is recognized and priced separately. It saves taking one photo per piece when sorting a pile. This spec fixes what the user sees and the load limits; the way the pieces are found in the photo is decided by spike S-02.

## User stories
- As a collector, I want to photograph several pieces at once and get a result for each, so that I sort faster than one by one.
- As a user, I want to see which result belongs to which piece in the photo, so that I can check and correct them.
- As a user, I want to remove a result that is not a piece (or covers two), so that mistakes don't reach my waitlist.

## Behavior

### Entry
"Upload image" ([F-01](F-01-image-upload.md)) and "Take image" ([F-02](F-02-manual-capture.md)) get a **Several items** option. Without it, the flow stays the single-item flow of F-01. Whether the option can later become automatic is decided after S-02, when it is known how reliably pieces can be found.

### Flow
1. **Pick or capture** a photo, as in F-01 and F-02.
2. **Find the pieces:** the browser finds the pieces in the photo and cuts out one crop per piece. The photo and the crops stay on the device. The approach (and its limits, such as a plain background and pieces that do not touch) is set by S-02.
3. **Show:** the photo is shown with each found piece marked and numbered, and a list of results below it, one row per piece, filling in as results arrive.
4. **Recognize:** each crop is prepared as in F-01 (long edge at most 1024 px, JPEG, no metadata) and sent to Brickognize one at a time, under the request cap below.
5. **Result:** each recognized piece is added to the waitlist as its own entry ([F-07](F-07-waitlist.md)), with the top match, and its price is requested like any scan. A piece with no match shows "No match" in its row and adds nothing.
6. **Correct:** tapping a result, or its mark on the photo, opens its price card with "Wrong item?" ([F-05](F-05-match-correction.md)). A result that is not a piece, or that covers two pieces, can be removed, which deletes its waitlist entry.

If no pieces are found, the app says so and suggests a plain background and spaced-out pieces.

### Limits
- **A maximum number of pieces per photo** (a configuration value; its default is set from S-02). If more pieces are found, the app uses the largest ones up to the maximum and says that more were found.
- **A piece that was missed** is not added by hand in this version. The user takes another photo.
- **Request cap:** one request in flight, at most one per 2 seconds, as in [F-03](F-03-live-scan.md#request-cap), unless Brickognize's answer to R-04 allows more. A photo with 8 pieces therefore takes about 16 seconds to finish; results appear as they arrive.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| Finding pieces | Photo prepared, detection running | The photo and a busy indicator |
| No pieces found | Detection finds nothing | "No pieces found. Try a plain background and spread the pieces out." |
| Too many pieces | More than the maximum | The largest pieces are used; "Showing the first N of M pieces. Take another photo for the rest." |
| Waiting | A piece is queued behind the request cap | Its row shows "Waiting" |
| No match | Brickognize returns no candidates for a crop | "No match" in the row; nothing is added |
| Recognition unavailable | Network error, `5xx`, or `429` | "Recognition is unavailable right now." The pieces not yet sent stay on the screen with a retry; those already recognized are kept |
| Not a piece | A found region is wrong | The user removes the result; its waitlist entry is deleted |

## Acceptance criteria
- [ ] The "Several items" option is available for both upload and camera capture, and without it the single-item flow of F-01 is unchanged.
- [ ] Each piece found gets its own crop, its own request, its own result row, and its own waitlist entry for the top match; a no-match crop adds nothing.
- [ ] The photo shows the found pieces marked and numbered, and a result can be matched to its piece.
- [ ] A result can be corrected with "Wrong item?" and removed, and removing it deletes its waitlist entry.
- [ ] No more than one Brickognize request is in flight and at most one is sent every 2 seconds (configurable), and none is retried automatically.
- [ ] The number of pieces per photo is capped, and the screen says so when pieces were left out.
- [ ] The photo and the crops are never sent to our server, and Brickognize receives only the prepared crops.
- [ ] The "no pieces found" and "recognition unavailable" states keep what was already recognized.
- [ ] The piece-finding logic is tested with recorded sample photos; tests never call Brickognize or BrickLink.

## Third-party load
- **Brickognize:** one request per found piece, so one photo costs up to the maximum number of pieces. One in flight, at most one per 2 seconds, no automatic retries. This is the reason for the cap on pieces per photo.
- **BrickLink:** one price lookup per distinct item and color among the results, through the shared price cache, paced as in [F-07](F-07-waitlist.md#prices). Several identical pieces in one photo cost one lookup. See the [usage budget](../../architecture.md#bricklink-usage-budget).

## Out of scope
- Adding a missed piece by drawing a region, and moving or resizing a found region.
- Pieces that touch or overlap, and photos on a patterned or cluttered background, unless S-02 shows they work.
- Counting identical pieces into one entry with a quantity. Each piece is its own entry.
- Using this on the live camera feed (F-03 handles one object at a time).
- Offline use.

## Open questions
- **How pieces are found.** Options for S-02: classic image segmentation against a plain background, an object-detection model in the browser (it would be a new dependency and needs the owner's OK and probably an ADR), or sending the whole photo if Brickognize can handle several objects (not verified). S-02 measures bundle size, speed, and accuracy on a phone.
- **Maximum pieces per photo** and the exact crop size, set from S-02.
- **Automatic mode.** Whether "Several items" can be replaced by automatic detection.
- **Brickognize's limits.** Whether a faster rate than the cap above is allowed is part of R-04.
