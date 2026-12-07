# F-12: Settings
**Status:** Draft

## Goal
A single place where the user sets how prices are shown, what a new scan starts as, how target suggestions work, and how scanning gives feedback. Until Settings exist, the app uses the defaults below. Settings are few, have sensible defaults, and take effect immediately.

## User stories
- As a user outside the EU, I want prices for my region and currency, so that the numbers mean something to me.
- As a seller, I want to see new-condition prices first, so that I see what I need without opening each card.
- As a collector, I want new scans to start as Used (or New), so that I don't change every entry by hand.
- As a collector, I want to choose how scanned parts are suggested to my targets, or turn suggestions off.
- As a user, I want to turn the scan feedback off, so that scanning is quiet when I need it to be.

## Behavior

### The settings
| Section | Setting | Choices | Default |
|---|---|---|---|
| Prices | **Region** | EU, North America, Worldwide | EU |
| Prices | **Currency** | EUR, USD, GBP | EUR |
| Prices | **VAT** | Excluded, Included | Excluded |
| Prices | **Price shown first** (headline condition) | Used, New | Used |
| Scanning | **Default condition for new scans** | Used, New | Used |
| Scanning | **Scan feedback** (live scan) | Auto, Off, Haptic, Sound | Auto |
| Targets | **Target suggestions** | Closest to completion first, Highest value first, Off | Closest to completion first |

The choices for region, currency, and VAT are short on purpose: every combination is its own entry in the shared price cache, so a short list keeps cache hits high and BrickLink load low ([pricing](../pricing.md)). More choices can be added later without changing anything else.

### What each setting does
- **Region** maps to the BrickLink price guide's region (EU = `region=eu`, North America = `region=north_america`, Worldwide = no region filter; the values are **to verify** in spike S-00). **Currency** maps to `currency_code`, and **VAT** to `vat=Y` (included) or `vat=N` (excluded). The price card shows the active parameters in small text, for example "EU sellers, EUR, excl. VAT" ([F-01](F-01-image-upload.md)).
- **Price shown first** picks which condition is the headline price on the **price card** ([F-01](F-01-image-upload.md)), including a card opened from the waitlist or the inventory. The other condition is still shown on the card. Rows in the waitlist and the inventory are different: they show the price for the entry's own condition ([F-07](F-07-waitlist.md), [F-08](F-08-inventory.md)), so this setting does not change them. Both conditions are already in the price cache, so changing this costs no BrickLink calls.
- **Default condition for new scans** is the condition a new waitlist entry starts with ([F-07](F-07-waitlist.md)). It does not change existing entries.
- **Scan feedback** is the confirmation for each item recognized in live scan ([F-03](F-03-live-scan.md)). **Auto** gives a short haptic pulse where the device supports it, and otherwise a short beep. **Haptic** and **Sound** use only that one, and **Off** gives none. Where a device does not support the chosen kind, nothing is given.
- **Target suggestions** sets the strategy of [target assignment](../target-assignment.md#auto-assignment-decided). **Off** shows no suggestion on waitlist entries; allocating by hand and "Use pieces you already own" still work ([F-10](F-10-minifigure-targets.md)).

### Changing a setting
- A change is saved on the server for the user as soon as it is made, and applies to every device the user signs in on. Settings are owned by a user from the start; before accounts exist (F-13), a single local user owns them. The **camera chosen on a device** is not a setting: it is remembered on that device only ([F-02](F-02-manual-capture.md)).
- **Price settings** (region, currency, VAT) change which prices are looked up. Prices already on screen are requested again for the new parameters, through the shared price cache and paced like any price request. They are never converted in the browser. The "Prices as of" time reflects the new data.
- **Existing data** is never rewritten by a setting: entries keep their condition, and nothing stored depends on a price.
- Invalid values are rejected by the server and the previous value stays.

### The Settings screen
Sections in the order of the table above, one control per setting. Below them: **Download my data** ([F-11](F-11-export.md)) and the account actions of F-13. No "save" button, no "reset to defaults" in this version.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| Not saved | A change could not be saved | The control is marked "Not saved" with a retry; the previous value is kept on the server |
| Loading | Settings not yet loaded | The defaults are used for prices and scanning until they load |
| Unsupported feedback | The chosen feedback kind is not supported on this device | The control shows a note ("Not supported on this device"); no feedback is given |
| Prices reloading | A price setting changed | Prices on screen show a placeholder until the new ones arrive |

## Acceptance criteria
- [ ] Settings shows exactly the settings in the table, each with its choices and default, and a new user starts with the defaults.
- [ ] A change is saved at once on the server and applies on another device after the next load.
- [ ] Changing region, currency, or VAT requests prices for the new parameters through the shared price cache, never converts prices in the browser, and the price card shows the active parameters.
- [ ] Changing the headline condition changes the headline price on the price card without any BrickLink request, and does not change the price shown on a waitlist or inventory row, which follows the entry's own condition.
- [ ] The default condition applies to new waitlist entries only and leaves existing entries unchanged.
- [ ] "Target suggestions: Off" removes suggestions from waitlist entries and does not change allocation by hand or "Use pieces you already own". "Highest value first" and "Closest to completion first" follow the rules in the target assignment doc.
- [ ] Scan feedback follows the chosen setting, and a device that does not support the chosen kind gives none and says so in Settings.
- [ ] The server rejects invalid setting values and keeps the previous value.
- [ ] A failed save marks the control "Not saved" with a retry.
- [ ] The settings are included in the full data export ([F-11](F-11-export.md)).
- [ ] All tests use recorded fixtures; none call Brickognize or BrickLink.

## Third-party load
- **Brickognize:** none.
- **BrickLink:** changing a setting makes no call by itself. Changing region, currency, or VAT means the rows on screen are priced again for the new parameters; that goes through the shared price cache, is paced, and identical lookups are merged. The short lists above bound the number of distinct cache keys. See the [usage budget](../../architecture.md#bricklink-usage-budget).

## Out of scope
- Account settings such as email and password (F-13).
- Language, theme, and other display preferences.
- Per-item or per-group price settings, and more regions, currencies, or the `O` (Norway) VAT mode.
- "Reset to defaults", and importing or exporting settings on their own (they are part of the full export, F-11).
- Settings for the camera, such as a default camera (remembered on the device instead).
- Settings for waitlist and inventory behavior, such as a default group.

## Open questions
- **Region and currency values.** The exact BrickLink values for each choice are verified in S-00 (see Q-11). If a currency has no data, the choice is dropped from the list.
- **Settings and the cache key.** The cache key already includes region, currency, and VAT mode ([pricing](../pricing.md)); the headline condition and the default condition are not part of it.
