# F-09: Groups
**Status:** Draft

## Goal
Groups let the user label inventory entries in their own way ("Technic", "For sale", "Box 3") and find them again by that label. A group is only a label: it does not split quantities, set goals, or change prices.

## User stories
- As a user, I want to put an entry in a group, so that I can find related pieces together.
- As a user, I want one entry to be in several groups, so that I can label it in more than one way.
- As a user, I want to add or remove many entries from a group at once, so that sorting a large inventory is quick.
- As a user, I want to list the inventory by group, combined with search and filters, so that I can find a piece inside a group.
- As a user, I want to rename or delete a group without losing any entries.

## Behavior

### Groups and membership
- A **group** has a **name** and a **color**. Names are unique per user, ignoring case and surrounding spaces, and have a maximum length set in the architecture.
- The color is chosen from a small fixed palette. A new group gets the first palette color not yet used, and the user can change it. The color is only a marker: the group's name is always shown with it, so the color alone never carries meaning.
- An entry can be in **any number of groups**, including none. Membership is **for the whole entry**: the entry's quantity is not split between groups. A bin or drawer that holds only part of an entry's quantity stays in the entry's notes (F-08).
- Groups do not nest and have no order other than by name.
- Groups belong to a user, like all user data. Before accounts exist (F-13), a single local user owns them.
- Groups apply to **inventory entries** only. Waitlist entries (F-07) have no groups, and targets (F-10) are not put in groups in this version.

### Managing groups
A **Groups** screen lists the user's groups by name. Each row shows the color, the name, the number of entries, and the total number of pieces (the sum of the quantities); neither needs any BrickLink data. From it the user can:
- **Create** a group (name, color).
- **Rename** a group or change its color.
- **Delete** a group. Its entries stay in the inventory and only lose the label. Deleting shows a short undo that restores the group and its memberships. There is no confirmation dialog.
- **Open** a group, which shows the inventory filtered to that group.

A group can also be created on the spot while assigning entries (see below), so the user never has to leave the inventory to start one.

### Putting entries in groups
- **One entry:** the entry's detail view shows its groups as chips. The user can add the entry to an existing group, create a new group, or remove a chip.
- **Several entries:** with **Select** on, the inventory's bulk actions (F-08) gain **Add to group** and **Remove from group**. "Add to group" offers the existing groups and "New group". "Remove from group" offers the groups that at least one selected entry is in. "Select all" works as in F-08: it selects every entry matching the current search and filters.
- Adding an entry to a group it is already in changes nothing. The operation is all or nothing and safe to repeat.
- Each row in the inventory list shows the color dots of its groups (a few, then "+n"), with the names in the detail view.

### Finding entries by group
The inventory list (F-08) gets a **Group** filter:
- The user can pick one or more groups, or **No group**. Several groups match an entry that is in **any** of them.
- The filter combines with search, type, condition, and color, like the other filters. It is applied on the server, so paging and sorting work as in F-08.
- An entry in several groups appears once in the list, never once per group.
- The list has no grouped (sectioned) view and no group-by.

### What other features do with groups
- **Adding from the waitlist (F-07):** a new inventory entry starts with no groups. When quantities are added to an existing entry, its groups stay unchanged.
- **Merging two entries** (F-08, when an edit makes them identical): the merged entry is in the **union** of both entries' groups. The merge preview shows this, and the undo restores both memberships.
- **Change item, edits to quantity, condition, and notes:** the entry keeps its groups.
- **Deleting an entry** removes its memberships. Undoing the delete restores them, as long as the group still exists.
- **Targets (F-10):** groups do not affect allocation or suggestions, and a target is not shown in a group.

### Saving
Like the waitlist and the inventory: saved on the server for the user, with every change saved as it happens, client-created IDs for groups, and write requests that are safe to repeat (creating the same group twice does nothing). A failed save marks the item "Not saved" with a retry, and leaving the page with an unsaved change shows a warning.

### States and edge cases
| State | Trigger | Shown |
|---|---|---|
| No groups | The user has not created a group | The Groups screen says "No groups yet." with "New group". The Group filter is hidden |
| Empty group | A group has no entries | "No entries in this group." |
| Name already used | Create or rename to an existing name (ignoring case and spaces) | "You already have a group with this name." Input kept; nothing changed |
| Empty name | Name is empty after trimming | The save is not offered |
| Group limit reached | The user has the maximum number of groups | "You have reached the maximum number of groups." The existing groups can still be used |
| Group deleted elsewhere | A selected group no longer exists when an action is applied | The action is not applied and the list refreshes |
| Group removed while filtered | The user deletes the group the list is filtered by | The filter is cleared |
| Not saved | A change could not be saved | The item is marked "Not saved" with a retry; leaving warns |

## Acceptance criteria
- [ ] A group has a name and a color. Names are unique per user ignoring case and surrounding spaces; a duplicate or empty name is rejected without changes.
- [ ] An entry can be in several groups, and its quantity is never split between them.
- [ ] Creating, renaming, recoloring, and deleting a group work from the Groups screen. Deleting a group leaves all its entries in the inventory, and an undo restores the group and its memberships.
- [ ] The Groups screen shows each group's entry count and total pieces without any BrickLink request.
- [ ] A single entry's groups can be added and removed in its detail view, and a new group can be created there.
- [ ] Bulk "Add to group" and "Remove from group" apply to the selected entries only. "Select all" selects the entries matching the current search and filters. Repeating a request does not change anything a second time.
- [ ] The Group filter accepts several groups (matching any of them) and "No group", combines with search and the other filters, and lists each matching entry once.
- [ ] Group filtering, sorting, and paging are done on the server, and a large inventory loads only its first page.
- [ ] Adding from the waitlist leaves the groups of an existing entry unchanged, and a new entry has none.
- [ ] Merging two entries gives the merged entry the union of their groups, shows it in the preview, and an undo restores both.
- [ ] Deleting an entry removes its memberships, and undoing the delete restores them while the group exists.
- [ ] Group colors come from a fixed palette, and a group's name is always shown next to its color.
- [ ] A failed save marks the item "Not saved", and leaving the page with an unsaved change shows a warning.
- [ ] All tests use recorded fixtures; none call Brickognize or BrickLink.

## Third-party load
None. Groups are the user's own labels and make no Brickognize or BrickLink request. Counts and filters are computed from the user's inventory on the server.

## Out of scope
- Nested groups, and splitting an entry's quantity between groups or bins.
- Filing targets in groups. Membership is designed so that it can be added later without a migration, but it is not built here.
- A grouped (sectioned) view or group-by in the inventory list.
- Groups on waitlist entries, or choosing a group when adding to the inventory.
- A group value or total price. Prices are not stored, and an inventory total is not offered (F-08).
- Sharing groups between users, manual ordering of groups, and group descriptions or icons.
- Exporting groups in a spreadsheet format. The full JSON export ([F-11](F-11-export.md)) includes groups.

## Open questions
- **Maximum sizes.** The group name length, the number of groups per user, and the palette are set in the architecture.
- **Groups on the waitlist.** If sorting a bag at a time proves tedious, a group picker on "Add to inventory" could be added later (it needs a rule for entries that merge into an existing one).
