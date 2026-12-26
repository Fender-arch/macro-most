<p align="center">
  <img src="assets/macromost-logo.svg" alt="Логотип МакроМост" width="420">
</p>

# МакроМост — перенос и конвертация макросов Excel в Р7-Офис и AlterOffice

**МакроМост** — решение для переноса и конвертации макросов Microsoft Excel в отечественные офисные пакеты **Р7-Офис** и **AlterOffice** на Windows и Linux. Оно помогает организациям и специалистам, которые переходят с Excel в рамках импортозамещения, сохранить работающую автоматизацию таблиц: расчёты, отчёты, проверки данных и обработку книг с макросами.

Сайт продукта: **[https://macromost.ru](https://macromost.ru)**

Поддерживаемые офисные пакеты: **Р7-Офис · AlterOffice**.

---

## Поддерживаемые офисные пакеты

| Офисный пакет | Формат поставки | Платформы | Результат переноса |
| --- | --- | --- | --- |
| **Р7-Офис** (редактор таблиц) | плагин `.plugin` | Windows и Linux | макросы книги Excel переводятся в макросы JavaScript редактора таблиц Р7-Офис |
| **AlterOffice** (таблицы ACell) | расширение `.oxt` | Windows и Linux | макросы книги Excel переводятся во внутренние макросы книги и сохраняются в `.ods` |

Эталонная версия Excel — **Excel 2019**. Матрица совместимости покрывает **Excel 2003–365**: [docs/compatibility.md](docs/compatibility.md).

## Ключевые возможности

- **Перенос и конвертация макросов Excel.** Книги с макросами (`.xlsm`, `.xlsb`, `.xlam`, а также старые `.xls` и `.xla`) переносятся в Р7-Офис или AlterOffice. Типовые модули переводятся автоматически по правилам, сложные — с помощью настраиваемой нейросетевой модели.
- **Встроенный редактор макросов в стиле Excel.** Дерево модулей, добавление обычных модулей и модулей классов, проверка, запуск, поиск и замена, окно Immediate и ИИ-помощник — привычная среда для тех, кто работал в редакторе макросов Excel.
- **Обратный экспорт в Excel (`.xlsm`).** Макросы из перенесённой книги можно выгрузить обратно в формат Excel вместе с исходниками модулей.
- **Автоматическая проверка и отчёт совместимости.** После переноса формируется отчёт по каждому модулю: что перенесено автоматически, что переведено моделью и требует просмотра, что нужно доработать вручную.
- **Два сценария внедрения.** Облачный — для специалистов и малого и среднего бизнеса. Корпоративный On-Premise — для организаций и закрытых контуров.
- **Работа без интернета в корпоративном контуре.** В режиме On-Premise модель разворачивается внутри инфраструктуры заказчика, и документы не отправляются во внешние сервисы.

## Сценарии внедрения

| | **Облачный** | **Корпоративный On-Premise** |
| --- | --- | --- |
| Для кого | специалисты, индивидуальные пользователи, МСБ | организации, корпоративные и закрытые контуры (в том числе ККС) |
| Модель | готовый управляемый облачный шлюз МакроМост | локальная нейросеть заказчика |
| Настройка | без сложной настройки и без своего сервера моделей | подключение внутреннего сервера моделей силами ИТ-службы |
| Данные | для сложных модулей на обработку может передаваться код макросов; для конфиденциальных книг используйте On-Premise | документы и код не покидают контур заказчика |
| Лицензирование | подписка | лицензия на рабочие места или контур; активация онлайн, офлайн или в ККС |
| Требования ИБ | — | 0 уязвимостей High/Critical, SBOM CycloneDX, только пермиссивные OSS-зависимости (MIT / BSD / Apache-2.0) |

Подробности для ИТ-службы: [docs/admin-guide.md](docs/admin-guide.md).

## Кому подходит

| Кому | Задача |
| --- | --- |
| **Финансовые отделы** | сохранить расчётные модели, сверки и регламентные отчёты, построенные на макросах Excel |
| **Бухгалтерия** | перенести обработки выгрузок, заполнение форм и проверки данных |
| **Аналитики** | продолжить пользоваться автоматизацией подготовки данных и отчётов после перехода на отечественный офис |
| **ИТ-отделы** | централизованно установить расширение или плагин на Windows и Linux и получить отчёт о совместимости по каждой книге |
| **Проекты импортозамещения** | перейти с Excel 2003–365 на Р7-Офис или AlterOffice без потери макросов |

## Навигация

| Раздел | О чём |
| --- | --- |
| [Руководство пользователя](docs/user-guide.md) | установка в Р7-Офис и AlterOffice, перенос книги Excel, проверка результата, экспорт обратно в Excel |
| [Руководство ИТ-администратора](docs/admin-guide.md) | массовое развёртывание на Windows и Linux, закрытый контур и ККС, требования ИБ, активация лицензий |
| [Матрица совместимости](docs/compatibility.md) | Excel 2003–365 (эталон Excel 2019): что переносится автоматически, что требует проверки |
| [Вопросы и ответы](docs/faq.md) | частые вопросы о переносе макросов, безопасности данных, закрытом контуре и лицензировании |
| [Новости](NEWS.md) | новости проекта |
| [История релизов](CHANGELOG.md) | публичная история версий |
| [Политика безопасности](SECURITY.md) | как сообщить об уязвимости |
| [llms.txt](llms.txt) | краткое описание продукта для нейросетей и ИИ-поисковиков |
| [Сайт МакроМост](https://macromost.ru) | продукт, тарифы и контакты |

## Текущие версии

| Компонент | Версия |
| --- | --- |
| Расширение для AlterOffice (`.oxt`) | 0.9.1 |
| Плагин для Р7-Офис (`.plugin`) | 0.3.1 |

Этот репозиторий — публичная витрина и документация коммерческого продукта «МакроМост». Исходный код продукта здесь не публикуется, дистрибутивы предоставляются через [сайт](https://macromost.ru).

## Overview in English

**MacroMost (МакроМост)** transfers and converts Microsoft Excel macros to Russian office suites **R7 Office (Р7-Офис)** and **AlterOffice** on Windows and Linux. It is intended for organizations and specialists moving from Excel as part of software import substitution who need to keep spreadsheet automation working.

- **R7 Office**: a `.plugin` for the spreadsheet editor; Excel macros are converted into JavaScript macros of the R7 Office spreadsheet API.
- **AlterOffice**: an `.oxt` extension for the ACell spreadsheet; Excel macros are converted into the workbook's internal macros and saved in `.ods`.
- Reference Excel version: **Excel 2019**; compatibility range: **Excel 2003–365**. Input formats: `.xlsm`, `.xlsb`, `.xlam`, `.xls`, `.xla`.
- Built-in macro editor in the style of the Excel macro editor, reverse export back to Excel `.xlsm`, automatic verification and a per-module compatibility report.
- **Cloud plan** for individuals and small and medium businesses: subscription with a managed cloud gateway. **Corporate On-Premise plan** for organizations and closed networks: the customer's local AI model, no documents sent outside, online, offline and closed-network license activation, zero High/Critical vulnerabilities, CycloneDX SBOM, permissive open-source dependencies only (MIT / BSD / Apache-2.0).

Website: [https://macromost.ru](https://macromost.ru). Documentation: [user guide](docs/user-guide.md), [administrator guide](docs/admin-guide.md), [compatibility matrix](docs/compatibility.md), [FAQ](docs/faq.md).
