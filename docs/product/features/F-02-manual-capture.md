# F-02: Manual capture ("Take image")
**Status:** Draft

## Goal
The user points the camera at one piece, presses a button, and sees what it is and what it is worth, then goes on to the next piece without leaving the camera. It works with a phone camera and with a desktop webcam. It is the same recognition and price flow as [F-01](F-01-image-upload.md), with a camera instead of the file picker.

## User stories
- As a collector sorting a pile, I want to press one button per piece and keep the camera open, so that I can go through the pile quickly.
- As a user on a computer, I want to use my webcam and choose which camera, so that scanning works without a phone.
- As a user, I want a clear message when the camera is not available, so that I know what to do instead.

## Behavior

### Flow
1. **Open:** "Take image" opens the camera screen. The browser asks for camera permission the first time.
2. **Preview:** a live view fills the screen, with a shutter button, a camera picker (when more than one camera exists), and a link to the waitlist ([F-07](F-07-waitlist.md)) with its entry count. On a phone the rear camera is the default. On a desktop the default is the browser's default webcam. The choice of camera is remembered on the device.
3. **Capture:** the shutter button takes the current frame. The frame is prepared exactly as in F-01 (long edge at most 1024 px, JPEG, all metadata dropped) and sent to Brickognize. The live view is mirrored only for a front-facing or desktop camera, and only on screen; the captured image is never mirrored.
4. **Result:** the camera **stays on**. The result appears in a sheet over the live view: the price card for the top match, with "Wrong item?" and the labels and states from F-01 and F-05. The scan has already been added to the waitlist as its own entry, as in F-07.
5. **Next:** dismissing the sheet (swipe down or a close button) returns to the live view. The shutter is ready again.

The camera stops when the user leaves the screen or the app goes to the background, and restarts when they come back.

### Rules
- **One request at a time.** The shutter is disabled while a recognition request is in flight (as in F-01, at most one request per user is in flight). The result usually arrives within a couple of seconds, so the pause is short.
- Every capture is its own scan and its own waitlist entry. There is no rescan: pressing the shutter again always creates a new result ([F-05](F-05-match-correction.md)). A no-match result is not kept.
- The price card, labels (such as "Uncertain" and "Any color"), the price rules, and the unavailable states are those of F-01. Nothing is repeated here.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| Permission asked | First use | The browser's own prompt. The app explains in one line why the camera is needed |
| Permission denied | The user blocked the camera | "Camera access is blocked. Allow it in your browser settings, or upload an image instead." with "Upload image" ([F-01](F-01-image-upload.md)) |
| No camera | No camera device found | "No camera found." with "Upload image" |
| Camera busy | Another app is using the camera | "The camera is in use by another app." with a retry |
| Not supported | The browser or context cannot open a camera (for example a page that is not served over HTTPS) | "The camera isn't available here." with "Upload image" |
| Camera lost | The camera is unplugged or stops during use | "The camera stopped." with a retry; waitlist entries stay |
| Recognizing | Request in flight | A busy indicator on the shutter; the shutter is disabled |
| No match, unavailable, image rejected | As in F-01 | The message from F-01 in the sheet; the shutter is ready again |

## Acceptance criteria
- [ ] "Take image" opens a live camera view and asks for permission when needed. Denied, missing, busy, and unsupported cameras each show their message and an "Upload image" alternative, and never leave a blank screen.
- [ ] On a device with several cameras a picker is shown, the choice is remembered on the device, and the phone default is the rear camera.
- [ ] A capture is prepared as in F-01 (at most 1024 px on the long edge, JPEG, no metadata) and is not mirrored.
- [ ] The camera stays on after a capture. The result shows in a sheet over the live view, and dismissing it returns to the live view with the shutter ready.
- [ ] Each capture adds one waitlist entry for the top match; a no-match capture adds none.
- [ ] While a request is in flight the shutter is disabled, so at most one Brickognize request per user is in flight, and no request is retried automatically.
- [ ] The camera stops when the user leaves the screen or the app is hidden, and the browser's camera indicator goes off.
- [ ] Works on a phone camera and on a desktop webcam (NFR-01); the supported browsers are those of NFR-08.
- [ ] The camera logic is tested with a fake camera stream; tests never call Brickognize or BrickLink.

## Third-party load
- **Brickognize:** one `POST /predict/` per press of the shutter, never more than one in flight, no automatic retries, backoff after errors and `429`, as in F-01.
- **BrickLink:** the price of the top match, through the shared price cache, as in F-01. A pile of identical parts costs one price lookup, not one per piece.

## Out of scope
- Several parts in one frame (F-04) and automatic capture (F-03).
- Zoom, flash or torch, focus control, and choosing between a phone's wide and ultra-wide lenses.
- Adding several angles of one piece to one request (see F-05: scanning again creates a new result).
- Saving photos on the device or on the server.
- Offline use.

## Open questions
- **Camera support in an installed app.** Camera access on iOS Safari, including the installed PWA, and on Android Chrome is checked in spike S-01.
- **Queueing captures.** Whether a press during a request could be queued instead of ignored is decided if the pause proves too slow in use.
