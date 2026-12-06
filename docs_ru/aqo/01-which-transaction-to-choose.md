---
parent: "AQO - настройки"
title: "01 Какую транзакцию выбрать"
nav_order: 10
permalink: /ru/aqo/which-transaction-to-choose/
---

### Какую транзакцию выбрать?
{: .no_toc }

| Где | Изменение | Только просмотр |
|---|---|---|
| SAP GUI | **ZAQO** | **ZAQO_VIEWER_OLD** |
| Браузер | [Веб-редактор](/ru/aqo/web-editor/): отчёт `ZAQO_UI5` или SAP Fiori launchpad | то же, с правами только на просмотр |

**ZAQO_EDITOR_OLD** — старое имя **ZAQO**: та же программа `ZAQO_EDITOR3`, оставлена для существующих ролей.\
Все редакторы работают с одними и теми же опциями, историей и проверками.

В клиенте разработки (**ZCL_AQO_HELPER=\>IS_DEV_MANDT( )**: у клиента в таблице T000 включена автоматическая запись изменений)
можно менять все поля опции.
В остальных клиентах можно менять только поля с отметкой **Editable in prod**, а новые поля добавить нельзя.

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_in_prod_01.png)

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_in_prod_02.png)

### SAP GUI: ZAQO
Основная, наиболее протестированная транзакция. [Видео](/ru/aqo/videos/) показывают её шаг за шагом.

* Дерево: недавно открытые и недавно созданные опции, поиск по структуре, свободный поиск (также внутри сохранённых значений), настройки пользователя
* Своё поле ввода для каждого типа: параметр, диапазон, флажок, выпадающий список, дата, время, длинный текст, таблица
* Таблица таблиц или range внутри таблицы
* Предыдущие значения каждого поля, сравнение и откат
* Простые таблицы в ALV

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_edit_range.png)

* В field catalog поля и строки таблиц можно перемещать мышью (в SORTED TABLE порядок после сохранения изменится)

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/01_drag.png)

### Браузер: веб-редактор
Необязательная надстройка [aqo_ui5](https://github.com/bizhuka/aqo_ui5): те же опции в браузере, из SAP Fiori launchpad,
по ссылке из письма или отчётом `ZAQO_UI5`. См. [Веб-редактор (UI5)](/ru/aqo/web-editor/).

Старые транзакции надстройки **ZAQO_BSP_EDITOR** / **ZAQO_BSP_VIEWER** (BSP в браузере)
и **ZAQO_EDITOR** / **ZAQO_VIEWER** (Internet Explorer внутри SAP GUI) заменены веб-редактором.
