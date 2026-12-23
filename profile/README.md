<img src="./logo.svg" width="72" height="72" alt="Логотип BimContour">

# BimContour

Открытые инструменты для Autodesk Revit и локальной BIM-аналитики: от плагинов и выгрузки модели до отчётов, 3D-просмотра и MCP-доступа для ИИ-агентов.

**Все проекты организации, их связи и подробные веб-обзоры собраны на [bimcontour.github.io](https://bimcontour.github.io/).** Английская версия портала — [bimcontour.github.io/en](https://bimcontour.github.io/en/).

## BIM-аналитика

### BimContour BI

Локальный сервис BIM-отчётности: загружает модели из Tangl Cloud или BimContour Storage в SQLite, считает объёмы по настраиваемым позициям, строит матрицы и детальные листы, а также связывает строки отчёта с 3D-элементами. Публичная версия использует синтетические демо-данные.

[Исходный код](https://github.com/BimContour/bimcontour-bi) · [Веб-обзор](https://bimcontour.github.io/projects/bimcontour-bi/) · [Сайт проекта](https://bimcontour.github.io/bimcontour-bi/)

### BimContour Exporter

Открытый add-in для Revit: публикует видимые элементы активного вида, параметры экземпляров и типов, материалы, количественные показатели и геометрию в BimContour Storage. Модель Revit при выгрузке не изменяется.

[Исходный код](https://github.com/BimContour/revit-data-exporter) · [Веб-обзор](https://bimcontour.github.io/projects/revit-data-exporter/)

### BimContour Storage

Локальное версионируемое хранилище выгрузок Revit и REST API. Принимает данные от Exporter, хранит неизменяемые версии моделей в SQLite и отдаёт строки, параметры и геометрию для BI и Viewer.

[Исходный код](https://github.com/BimContour/bimcontour-storage) · [Веб-обзор](https://bimcontour.github.io/projects/bimcontour-storage/)

### BI Platform

Общее серверное и Vue-ядро линейки BimContour BI. Продукт подключает платформу как `platform` submodule, добавляет адаптеры источников и UI-профиль, а `node platform/build.mjs` собирает готовое приложение.

[Исходный код](https://github.com/BimContour/bi-platform) · [Веб-обзор](https://bimcontour.github.io/projects/bi-platform/)

## Revit-разработка

### BimContour Revit Plugins

Производственные плагины для Autodesk Revit 2022–2027 и общий установщик. В публичном каталоге — 18 инструментов: классификация и спецификации, работа с параметрами, проверка модели, ТЭП, сопровождение модели и моделирование. Последний релиз — [v1.0.2](https://github.com/BimContour/bimcontour-revit-plugins/releases/latest).

[Исходный код](https://github.com/BimContour/bimcontour-revit-plugins) · [Веб-обзор](https://bimcontour.github.io/projects/bimcontour-revit-plugins/) · [Каталог плагинов](https://bimcontour.github.io/bimcontour-site/)

### BimContour Revit Template

Стартовая платформа для собственных плагинов Autodesk Revit 2022–2027: host, общая лента и окна, Debug hot reload, настройки ленты, Sample-модуль и встроенный MCP-мост. Производственный репозиторий плагинов подключает шаблон как `template` submodule.

[Исходный код](https://github.com/BimContour/bimcontour-revit-template) · [Веб-обзор](https://bimcontour.github.io/projects/bimcontour-revit-template/)

### BimContour MCP

MCP-мост между ИИ-клиентом и активной моделью Revit: локальный TCP-мост только на loopback и stdio-сервер для Claude Desktop, Claude Code, Cline и других клиентов. Агент может читать модель, вызывать навыки плагинов и 101 инструмент ядра `revit_*`.

Проект входит в состав Revit Template: исходники находятся в `src/BimContour.Revit.Mcp`, `.Mcp.Core` и `.Mcp.Server`. Перед подключением ИИ проверьте вкладку «Команды»: документированный профиль по умолчанию «Режим силы» разрешает изменять модель и выполнять C#-код через `send_code`.

[Исходный код](https://github.com/BimContour/bimcontour-revit-template/tree/main/src/BimContour.Revit.Mcp) · [Веб-обзор](https://bimcontour.github.io/projects/mcp/)

## 3D-просмотр

### BimContour Viewer 3D

Открытый Vue 3 и Three.js просмотрщик BIM-геометрии из BimContour Storage. Поддерживает меши и ограничивающие боксы, несколько версий в одной сцене, выбор элементов и двустороннюю синхронизацию с таблицами BI. Работает как самостоятельное демо и как встроенный компонент BI.

[Исходный код](https://github.com/BimContour/bim-viewer) · [Веб-обзор](https://bimcontour.github.io/projects/bim-viewer/)

## Веб-экосистема

### Сайт-каталог плагинов

Публичный статический сайт на Astro 7 с каталогом 18 открытых плагинов для Revit на русском и английском языках. Страницы инструментов, ссылки на релизы, контакты разработчика; без backend и пользовательских данных.

[Исходный код](https://github.com/BimContour/bimcontour-site) · [Веб-обзор](https://bimcontour.github.io/projects/bimcontour-site/) · [Открыть сайт](https://bimcontour.github.io/bimcontour-site/)

## Как связаны проекты

- **Данные:** Revit → Exporter → Storage → BI и Viewer 3D. BI также может брать данные из Tangl Cloud, а Viewer встроен в BI и работает отдельно.
- **Разработка:** Revit Template → Revit Plugins и MCP; BI Platform → BimContour BI.
- **Вход для пользователей:** сайт-каталог ведёт к описаниям плагинов и установщику, а [портал организации](https://bimcontour.github.io/) — ко всем проектам и их веб-обзорам.

Исходный код проектов распространяется под лицензией MIT. Инструкции по запуску, участию и безопасности — в README соответствующего репозитория.
