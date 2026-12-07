# F-03: Live scan
**Status:** Draft

## Goal
The user holds pieces in front of the camera one after another, with no button presses, and each piece is recognized, priced, and added to the waitlist. It is the fastest way through a pile. It works with a phone camera and with a desktop webcam. Whether it works well on iOS Safari and Android Chrome, installed PWA included, is decided by spike S-01, which orders this feature in the roadmap.

## User stories
- As a collector sorting a pile, I want to show one piece after another and have each one recognized without touching the screen, so that my hands stay free.
- As a user, I want to see what was recognized as I go, and fix a wrong one, so that mistakes don't pile up.
- As a user, I want scanning to stop sending images when nothing new is in front of the camera, so that it doesn't waste data or drain the battery.

## Behavior

### Flow
1. **Open:** "Live scan" opens the camera screen, with the same camera permission, picker, and error states as [F-02](F-02-manual-capture.md). Scanning starts as soon as the camera is on. A **Pause / Resume** button stops and restarts it.
2. **Watch:** the browser watches the camera frames on the device. Nothing is sent while the picture is moving, empty, or unchanged since the last piece.
3. **Trigger:** a frame is sent for recognition when the picture has been **steady** for a short moment and it follows **movement** since the last frame that was sent. Holding one piece still sends one frame. Moving a piece away and showing the next one (a new steady period after movement) counts as a new object, even when it looks like the last one.
4. **Recognize:** the frame is prepared as in F-01 (long edge at most 1024 px, JPEG, no metadata) and sent to Brickognize, subject to the request cap below.
5. **Result:** the top match is added to the waitlist as its own entry ([F-07](F-07-waitlist.md)) and appears in the **result strip**.
6. **Feedback:** a short haptic pulse where the device supports it, or otherwise a short beep, confirms each recognized item. It can be turned off in Settings (F-12).

### Request cap
A safety limit on top of the trigger, as configuration values:
- **One request in flight.**
- **At most one request every 2 seconds.**
- No automatic retries. After errors and `429`, the next request waits for a backoff delay, and repeated failures pause scanning with "Recognition is unavailable right now." and a Resume button.

### Result strip
A compact strip over the camera view shows the latest few recognized items, newest first: thumbnail, name, and price (the price may arrive after the row, with a placeholder meanwhile). Each row carries the "Uncertain" label when it applies.
- Tapping a row opens its price card with "Wrong item?" ([F-05](F-05-match-correction.md)). **Scanning pauses while a card is open** and resumes when it is closed.
- The strip is not the full list. The waitlist (F-07) is, and a link to it with the entry count is always on screen.
- A frame with no match shows a brief "No match" hint and adds nothing.
- Duplicates are fixed in the waitlist: delete the extra entry, or raise the quantity of one.

### Stopping
Scanning pauses when the user leaves the screen, when the app goes to the background, and after a period without any steady object (a configuration value, for battery). The camera stops with it, and "Resume" restarts it.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| Camera states | Permission denied, no camera, busy, not supported, lost | As in F-02, with "Upload image" as the alternative |
| Watching | Camera on, nothing steady | The live view and a small "Scanning" indicator |
| Recognizing | A request in flight | The indicator shows activity; scanning continues to watch but sends nothing until the request ends |
| No match | Brickognize returns no candidates | A brief "No match" hint; no entry |
| Recognition unavailable | Network error, `5xx`, or repeated `429` | "Recognition is unavailable right now." Scanning pauses with Resume |
| Idle | No steady object for the idle period | "Paused. Tap Resume to keep scanning." The camera is off |
| Paused for a card | The user opened a price card | Scanning is paused until the card is closed |

## Acceptance criteria
- [ ] Opening Live scan starts scanning without any button press, and Pause / Resume works.
- [ ] A piece held still produces one request; no request is sent while the picture is moving, and none while it stays unchanged after a send.
- [ ] Showing a new piece after movement produces a new request and a new waitlist entry, even if it looks like the previous piece.
- [ ] No more than one request is in flight, and at most one is sent every 2 seconds, however the picture changes (the cap is configurable).
- [ ] No request is retried automatically, errors cause a backoff, and repeated failures pause scanning with a message.
- [ ] Each recognized item becomes its own waitlist entry for the top match; a no-match frame adds none and shows a brief hint.
- [ ] The result strip shows the latest items with name and price, a row opens its price card with "Wrong item?", and scanning is paused while the card is open.
- [ ] Haptic (or beep) feedback is given on success and can be turned off in Settings.
- [ ] Scanning and the camera stop when the user leaves the screen, when the app is hidden, and after the idle period.
- [ ] The trigger logic is tested with recorded frame sequences (still piece, moving piece, a new piece, an empty view); tests never call Brickognize or BrickLink.

## Third-party load
- **Brickognize:** the trigger sends a frame only for a new steady object, and the cap bounds the rate: one in flight, at most one per 2 seconds, so at most 30 requests per minute even with a faulty trigger. No automatic retries. Whether Brickognize accepts this rate is part of R-04 (still open).
- **BrickLink:** the price of each recognized top match, through the shared price cache and paced as in [F-07](F-07-waitlist.md#prices). Identical items cost one lookup. Scanning a large pile of different items can use many uncached lookups, so the [usage budget](../../architecture.md#bricklink-usage-budget) applies.

## Out of scope
- Several pieces in view at once (F-04).
- Counting identical pieces automatically.
- Scanning while the app is in the background, and offline use.
- A hard limit on items per session or per day. See the open questions.

## Open questions
- **Trigger values.** The steady time, the amount of movement, the idle period, and how to skip an empty view (for example by comparing against the background seen when scanning starts) are tuned on real devices in spike S-01. S-01 also checks how often an empty or half-empty view still gets sent.
- **Which frame is sent.** Whether the app sends the first steady frame or the sharpest one from the steady period is decided in S-01.
- **Camera on iOS Safari and the installed PWA.** Checked in S-01.
- **Protecting the BrickLink budget.** Whether a session or daily limit on live-scan items is needed is decided once S-00 and S-01 give real numbers.
- **Feedback defaults.** The default and the options of the feedback setting (off, haptic, sound) are set in F-12.
