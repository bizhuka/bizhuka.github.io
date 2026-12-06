---
parent: "AQO - options"
title: "Web editor (UI5)"
nav_order: 06
permalink: /aqo/web-editor/
---

### AQO web editor
{: .no_toc }
Edit options in the browser: from the SAP Fiori launchpad, from a link in an e-mail or with the report `ZAQO_UI5`.\
The optional add-on [aqo_ui5](https://github.com/bizhuka/aqo_ui5) (SAPUI5 1.120, OData V2) uses the same options, history and checks as SAP GUI.
The core package gets only one new method `ZCL_AQO_HELPER=>IS_UI5_MODE`.
Changes: [CHANGELOG](https://github.com/bizhuka/aqo_ui5/blob/master/CHANGELOG.md), what the web editor can do compared with SAP GUI: [ROADMAP](https://github.com/bizhuka/aqo_ui5/blob/master/ROADMAP.md).

1. TOC
{:toc}

![Values]({{ '/assets/images/aqo-web/values.png' | relative_url }})

---

### What you can do
* **Find** an option: tree by package, recent options, all options with grouping. Search in descriptions or **In values**
* **Edit values**: texts, numbers, dates, times, check boxes, fixed values, search helps (by **TABLE-FIELD**), ranges, long texts, tables with nested tables. The same checks as in SAP GUI, an error opens the cell with the problem
* **History** of every field: compare 2 versions side by side and restore an old value
* **Compare with system**: another system by RFC destination (SM59, type 3), take the remote values
* **Technical** (DEV only): description, TABLE-FIELD, editable in PROD, **order of the fields** (drag & drop by the handle), delete a field or the whole option, **field catalog** of a table
* **BAdI options** ([FIND_BADI](/aqo/badi-04/)) have their own puzzle icon in the lists and in the title
* **Transport**: requests and tasks that contain the option. **Info**: description, number of previous values, menu in ZAQO, the last call of the option (program, include, line) and **Scan ABAP code** for usages
* Excel export of a table, **Share** (link or e-mail), English and Russian

![Table]({{ '/assets/images/aqo-web/table.png' | relative_url }})

### History and comparison
The history button of a field shows all saved values. Rows are matched like in a text diff, nested tables, ranges and long texts can be opened.
**Restore** puts the old value back into the editor: nothing changes until you save.

![History]({{ '/assets/images/aqo-web/history.png' | relative_url }})

**Compare with system** (scales icon in the title) compares the whole option with the same option in another system: values that differ, exist only here or only there, or have another declaration.

![Compare with system]({{ '/assets/images/aqo-web/compare.png' | relative_url }})

### Technical settings and field catalog
Tab **Technical** in the development system: description of a field, TABLE-FIELD (for value helps), editable in PROD, delete a field.
Drag a field by its handle to change the **order of the fields**: after the save the Values tab and SAP GUI show the new order.

![Technical]({{ '/assets/images/aqo-web/technical.png' | relative_url }})

For a table the column TABLE-FIELD opens the **field catalog**, as in SAP GUI:
* table kind: standard, sorted or hashed, unique key, key definition (default, user-defined, empty) and key fields
* every column: description, TABLE-FIELD, **F4 internal table** (another sorted or hashed table of the option)
* nested tables have their own catalog

The current value must fit into the new key: duplicates are reported and nothing is saved.
The program declares the table, so its table kind and key are taken from the program again when it runs. Descriptions, TABLE-FIELD and F4 tables stay.

![Field catalog]({{ '/assets/images/aqo-web/catalog.png' | relative_url }})

### Info, usages and ADT links
Tab **Info** shows the last call of the option with a link to ABAP Development Tools (Eclipse). **Scan ABAP code** finds programs and classes that read the option.

![Info]({{ '/assets/images/aqo-web/info.png' | relative_url }})

The links `adt://` open the code in Eclipse. To enable them:
1. **Window > Preferences > ABAP Development**: switch on the option in the section **ADT Link Handling** (Windows)
2. Newer Eclipse versions: **Window > Preferences > General > Link Handlers**: `adt` and `eclipse+command` are checked and handled by this Eclipse (important with several Eclipse installations)
3. Restart Eclipse. The browser asks once whether it may open the link: allow it

On macOS ADT registers the handler during the installation.

### Locks
The web editor works like every Fiori app: each request is independent, no stateful BSP is needed.
* When an option is opened, a lock of another user (for example in SAP GUI) is shown with the name and the login
* **Save** locks the option, checks that nobody saved it in the meantime, saves and unlocks it in one request
* If somebody else saved it, you get "The option was changed by another user. Please reload it" with the last change of a value (name, login, date): nothing is overwritten

### New options
The web editor does not create options. An option is created by the program that uses it (`ZCL_AQO_OPTION=>CREATE`), in the development client only:
in SAP GUI, in a background job or directly in Eclipse ADT (`F9` on a class with `IF_OO_ADT_CLASSRUN`, ABAP Unit) without a dialog.
In other clients `CREATE` raises `ZCX_AQO_EXCEPTION` for an option that does not exist.
An option is read once per session: repeated calls of `CREATE` and `FIND_BADI` use a cache without database access.
It is written only when it is new or its declaration has changed.

### Installation
Install [abapGit](https://docs.abapgit.org/guide-install.html), then (online repository or offline ZIP):
1. [EUI](https://github.com/bizhuka/eui)
2. [AQO](https://github.com/bizhuka/aqo)
3. [aqo_ui5](https://github.com/bizhuka/aqo_ui5) in its own package, for example `$AQO_UI5`. It contains the classes, the reports and the UI5 application `ZAQO_UI5` (BSP)
4. Run the report `ZAQO_UI5_SETUP`: first in test mode, then without it. It registers and activates the OData service `ZAQO_UI5_SRV`. With a separate Gateway hub use `/IWFND/MAINT_SERVICE` there
5. Run `/UI5/APP_INDEX_CALCULATE` for the application `ZAQO_UI5` (needed by the launchpad)
6. Start: report `ZAQO_UI5` or `/sap/bc/ui5_ui5/sap/zaqo_ui5/index.html`

| Right | Authorization objects |
|---|---|
| Start | `S_SERVICE` for `ZAQO_UI5_SRV` |
| View | `S_TCODE` `ZAQO_VIEWER_OLD`, or any edit right |
| Edit | `S_TCODE` `ZAQO_EDITOR_OLD` or `ZAQO` |
| Compare with system | `S_RFC` for `ZFM_AQO_READ_OPTION` in the other system |

Outside of the development client only fields marked **editable in PROD** can be changed.

### Launchpad tile
The application has the inbound `ZAqoOption-manage` (URL `/sap/bc/ui2/flp#ZAqoOption-manage`):
1. `/UI2/SEMOBJ`: create the semantic object `ZAqoOption`
2. `/UI2/FLPD_CUST` (or the launchpad content manager), a catalog, **Target mapping**: semantic object `ZAqoOption`, action `manage`, application type **SAPUI5 Fiori App**,
   URL `/sap/bc/ui5_ui5/sap/zaqo_ui5`, ID `zaqo.ui5`, all device types, additional parameters allowed
3. **Tile**: static app launcher, title "ABAP Quick Options", navigation `ZAqoOption` / `manage`
4. Group (or space and page), then a PFCG role with the catalog and the group for the users

### Hooks
`BEFORE_OPTION_SAVE` gets `IV_IN_EDITOR = X` on the web too. No dialogs: return the text of an error in `CV_ERROR_TEXT`.
