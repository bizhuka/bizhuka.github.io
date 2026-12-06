---
parent: "AQO - options"
title: "01 Which transaction to choose"
nav_order: 10
permalink: /aqo/which-transaction-to-choose/
---

### Which transaction to choose?
{: .no_toc }

| Where | Edit | View only |
|---|---|---|
| SAP GUI | **ZAQO** | **ZAQO_VIEWER_OLD** |
| Browser | [Web editor](/aqo/web-editor/): report `ZAQO_UI5` or the SAP Fiori launchpad | the same, with view rights only |

**ZAQO_EDITOR_OLD** is the old name of **ZAQO**: the same program `ZAQO_EDITOR3`, kept for existing roles.\
All editors work with the same options, the same history and the same checks.

In the development client (**ZCL_AQO_HELPER=\>IS_DEV_MANDT( )**: the client has "Automatic recording of changes" in table T000)
all fields of an option can be changed.
In all other clients only the fields marked **Editable in prod** can be changed, and new fields cannot be added.

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_in_prod_01.png)

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_in_prod_02.png)

### SAP GUI: ZAQO
The main, most tested transaction. The [videos](/aqo/videos/) show it step by step.

* The tree: recently opened and recently created options, structure search, free search (also inside the stored values), user preferences
* An input for every type of field: parameter, range, check box, drop down list, date, time, long text, table
* A table of tables, or a range inside a table
* Previous values of every field, compare and rollback
* Simple tables in ALV

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_range.png)

* In the field catalog, fields and the rows of tables can be moved with the mouse (in a SORTED TABLE the order changes after the save)

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_drag.png)

### Browser: web editor
The optional add-on [aqo_ui5](https://github.com/bizhuka/aqo_ui5): the same options in the browser, from the SAP Fiori launchpad,
from a link in an e-mail or with the report `ZAQO_UI5`. See [Web editor (UI5)](/aqo/web-editor/).

The old add-on transactions **ZAQO_BSP_EDITOR** / **ZAQO_BSP_VIEWER** (BSP in the browser)
and **ZAQO_EDITOR** / **ZAQO_VIEWER** (Internet Explorer inside SAP GUI) are replaced by the web editor.
