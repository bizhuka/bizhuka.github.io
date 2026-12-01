---
parent: "AQO - options"
title: "Compare & rollback"
nav_order: 03
permalink: /aqo/compare-and-rollback/
---

### Compare & rollback of option values
See what changed in an option, where it changed, and get it back (4 minutes).

<iframe width="560" height="315" src="https://www.youtube.com/embed/Inx3NtlWqlM" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Versions of a field
**Field settings -> View logs**: every saved value of a field is a version (date and user).
* Select 2 versions and press **Compare** (side by side diff)
* **Compare with system** compares the field with the same field in another system
* **Restore version** puts the selected old value back into the editor. Nothing changes until you save the option, and saving creates a new version, so the rollback stays in the history

### Side by side diff
* Rows are matched like in a text diff: inserted = green, deleted = red, changed = yellow, only cells that really differ are bold
* Rows with the same key (table key or all flat columns) stay side by side even if their details differ
* **Only differences: ON/OFF** hides equal rows and columns. The state is remembered for the next popups
* The compare icon in the middle column drills down into nested tables, ranges and texts (word by word). The title shows the path, e.g. `T_F200_OPT / #28 / LGART`
* Underlined cells open the value itself (range, table or memo text, read only)

### Compare DEV, QAS and PRD
**Transport -> Compare with system**: enter the RFC destination (SM59) of another system to compare the whole option field by field.
* Yellow = values differ, no colour = equal
* **Compare** opens the diff of a field
* **Take remote value** copies the remote values of the selected fields into the current option (save to apply)

Setup: an ABAP connection (type 3) in SM59, AQO installed in the other system with the remote-enabled FM `ZFM_AQO_READ_OPTION` (function group `ZFG_AQO_MENU`), and `S_RFC` for this function group for the RFC user. Use destination `NONE` to try it in one system.
