---
parent: "AQO - настройки"
title: "04 Сложные типы данных"
nav_order: 40
permalink: /ru/aqo/complex-data-types/
---

### Range или таблица внутри другой таблицы
{: .no_toc }

Настройка может содержать поля с типом таблица (**Standard|Sorted|Hashed**).\
В свою очередь поля этой таблицы в свою очередь могут быть таблицами или range.

### Объявление в коде

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/04_complex_decl.png)

***

###  В ZAQO

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/04_old_ui_01.png)

или сразу тут

![](https://raw.githubusercontent.com/wiki/bizhuka/aqo/src/04_old_ui_02.png)

***

###  В ZAQO: Edit all
Поле-таблица отображается кнопкой с количеством строк
![](/assets/images/aqo-video/02_07.png)

Вложенная таблица открывается из своей строки (здесь колонка EMAILS строки ALT_LAND_TEXT)
![](/assets/images/aqo-video/02_08b.png)

[Веб-редактор](/ru/aqo/web-editor/) показывает вложенные таблицы и диапазоны в браузере.

