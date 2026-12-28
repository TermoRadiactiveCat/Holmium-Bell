<div align="center">
  <h1>Holmium Bell v1.0.8 (micro update 01A57)</h1>
  <p><b>A fast, minimalist, Windows-only commercial file manager built with Python & PySide2.</b></p>

  <p>
    <b><a href="#english">English</a></b> | <b><a href="#russian">Русский</a></b>
  </p>

  <a href="docs/assets/icons/logo/holmium-logo.png">
    <img src="docs/assets/icons/logo/holmium-logo.png" alt="Holmium Logo" width="200"/>
  </a>

  <!-- БЕЙДЖИ -->
  <a href="https://github.com/TermoRadiactiveCat/Holmium-Bell/releases">
    <img src="https://img.shields.io/badge/Version-1.0.8-blue.svg" alt="Version">
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.8%2B-blue.svg" alt="Python">
  </a>
  <a href="https://www.qt.io/qt-for-python">
    <img src="https://img.shields.io/badge/Framework-PySide2-green.svg" alt="PySide2">
  </a>
  <a href="https://learn.microsoft.com/en-us/windows/">
    <img src="https://img.shields.io/badge/OS-Windows%207%2F8%2F10%2F11-0078D6.svg" alt="Windows">
  </a>
  <a href="EULA.md">
    <img src="https://img.shields.io/badge/License-Proprietary-red.svg" alt="License">
  </a>
</div>

---

<a name="english"></a>
## 🇬🇧 English

### 📸 Screenshots
<div align="center">
  <img src="docs/screenshots/holmium-search.png" alt="Holmium Search" width="800"/>
  <img src="docs/screenshots/holmium-settings.png" alt="Holmium Settings" width="800"/>
  <img src="docs/screenshots/holmium-winsxs.png" alt="Holmium WinSxS" width="800"/>
  <p><i>VSCode Dark+/VSCode Light+ like theme and TC like functional.</i></p>
</div>

### What's new in version 1.0.8:
- **WinMTP** - Using the built-in `winmtp` library allows you to quickly copy, move, or delete folders and files between a phone and a PC, all within a single session. You can download the library at https://pypi.org/project/WinMTP or git clone from https://github.com/TermoRadiactiveCat/python-winmtp.git.
- **File (Content) Search** - A search system (Ctrl+Shift+S) for finding occurrences of entereted text on inner file data, has been implemented and integrated into the file redactor. Navigation between matches is performed using the F3 (forward) and Shift+F3 (backward) key combinations.
- **Redactor Lines Panel** - A side panel that displays the line number for each row in the file editor.
- **Reset MTP Session** - Ctrl+Shift+R RESET_MTP_SESSION key combination is used to force the termination of COM threads (works only in the event of errors).
- **TaskBar Progress** - Progress display on the taskbar: green for an ongoing process, red for an error.
- **Quiet Mode** - Ctrl+Shift+Q HOLMIUM_QUIET_MODE/Quiet mode that suppresses the display of errors (MessageWindow), showing only those at the CRITICAL level.
- **System tray** - Application icon display on the system tray + context menu with close and hide buttons.

### ✨ Key Features
- **Blazing Fast** — Instant folder opening with tens of thousands of files (built on QListView + background threads).
- **Tabs & History** — Multiple tabs with independent navigation history.
- **Built-in Search** — Recursive search by mask (`r_*.ext`, `r_**.ext`, `search .ext`, `search .ext --recursive`) without relying on the heavy Windows indexer.
- **Command Palette** — Invoke system windows and commands via `holmium://settings`, `holmium://about`, `holmium://search ...`, `holmium://ftp`.
- **Archive Handling** — Built-in packing/unpacking ZIP/7-Zip, RAR (unpacking-only), TAR (.tar, .tar.gz, .tar.bz2, .tar.xz) with a progress bar.
- **Text Editor** — Built-in editor with syntax highlighting for Python & JSON. Other languages will be supported later (with lines number panel now).
- **Advanced Drag & Drop** — Custom "ghost" visualization with `Ctrl` support for copying.
- **FTP Client** — Transfering files between PC and smartphone with support FTP/FTPS/SFTP protocols, support DNS, IPv4/IPv6.
- **Media Transfer Protocol (MTP)** - Connecting with smartphone troughting USB cabel (use Ctrl+Shift+R for force reset COM THREAD).
- **HACM/ACM (YPACMv2)** — Custom access color marking for system folders and files (*Settings → Enable ACM*).
- **Bulk Rename** - Bulk renaming for selected files group with support templates.
- **File (Content) Search** - A search system (Ctrl+Shift+S) for finding occurrences of entereted text has been implemented and integrated into the file redactor. Navigation between matches is performed using the F3 (forward) and Shift+F3 (backward) key combinations.
- **TaskBar Progress** - Progress display on the taskbar: green for an ongoing process, red for an error.
- **Quiet Mode** - Ctrl+Shift+Q HOLMIUM_QUIET_MODE/Quiet mode that suppresses the display of errors (MessageWindow), showing only those at the CRITICAL level.
- **System tray** - Application icon display on the system tray + context menu with close and hide buttons.

### 📦 Installation & Usage
1. Go to the [Releases](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases) page.
2. Download the latest `Holmium.zip` archive and extract it to any convenient folder.
3. Run `Holmium.exe`. **No Python installation is required.**

### Logo:
1. [Logo](docs/assets/icons/logo/holmium-logo.png)

### Previous versions:
1. [Holmium Bell v1.0.0](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.0)
2. [Holmium Bell v1.0.1](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.1)
3. [Holmium Bell v1.0.2](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.2)
4. [Holmium Bell v1.0.3](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.3)
5. [Holmium Bell v1.0.4](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.4)
6. [Holmium Bell v1.0.5](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.5)
7. [Holmium Bell v1.0.6](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.6)
8. [Holmium Bell v1.0.7](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.7)
9. [Holmium Bell v1.0.8](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8)

10. [Holmium Bell v1.0.8-01A56](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8-01A56)

> **Note for macOS/Linux:** Not supported. The primary target is Windows 7/8/10/11.

### 🧬 Relationship to YellowPather-Lite
Holmium is the direct successor to **[YellowPather-Lite](https://github.com/TermoRadiactiveCat/YellowPather-Lite)**. 
The Lite project is now **frozen** and receives no new features. It remains available for historical reference and for users who need the older PyQt5/GPLv3-based codebase. All new development, features, and updates are focused exclusively on Holmium.

### ⚖️ License & Legal
Holmium is **proprietary commercial software**. The terms of use are defined in the **[EULA.md](EULA.md)**.

However, Holmium dynamically links against third-party open-source libraries. All required copyright notices and license texts are provided in the following documents:
- **[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)** — Full list of third-party components and their licenses.
- **[LGPL-3.0.txt](LGPL-3.0.txt)** — Full text of the GNU Lesser General Public License v3.0 (applicable to PySide2/Qt).

In accordance with the LGPL-3.0, users have the right to replace the PySide2 libraries used by Holmium with compatible versions. The source code of Holmium itself remains closed.

### ✉️ Contact
For commercial licensing inquiries, bug reports, or feature requests:
- **GitHub Issues:** [Create an issue](https://github.com/TermoRadiactiveCat/Holmium-Bell/issues)
- **Email:** [verrysillvereagle@gmail.com](mailto:verrysillvereagle@gmail.com)

---
---

<a name="russian"></a>
## 🇷🇺 Русский

### 📸 Скриншоты
<div align="center">
  <img src="docs/screenshots/holmium-search.png" alt="Поиск в Holmium" width="800"/>
  <img src="docs/screenshots/holmium-settings.png" alt="Настройки Holmium" width="800"/>
  <img src="docs/screenshots/holmium-winsxs.png" alt="Holmium WinSxS" width="800"/>
  <p><i>Тёмная и светлая тема в стиле VSCode Dark+/VSCode Light+, функционал в духе Total Commander.</i></p>
</div>

### Что нового в версии 1.0.8:
- **WinMTP** - Использование встроенной библиотеки winmtp позволяет быстро копировать, перемещать, удалять папки и файлы между телефоном и ПК всего за одну сессию. Скачать библиотеку можно по ссылке: https://pypi.org/project/WinMTP или клонировать по ссылке https://github.com/TermoRadiactiveCat/python-winmtp.git.
- **Поиск по содержимому** - Поисковая система вхождений на основе введённого текста по внутренним данным файлов, интегрированная в файловый (текстовый) редактор. Навигация (прыжок по выделениям) осуществляется комбинацией клавиш Ctrl+Shift+S (вызов поискового виджета), F3 - вперёд, Shift+F3 - назад.
- **Нумерация строк (Текстовый редактор)** - Боковая панель с порядковой нумерацией строк в редакторе.
- **Сброс COM потоков (Reset MTP Session)** - Комбинация клавиш Ctrl+Shift+R для принудительного завершения MTP сессии в случае зависаний, долгих откликов и т.д. Работает только после возникновения ошибок в целях безопасности.
- **Прогресс на панели задач** - Отображение прогресса на кнопке запуска: зелёный - идёт процесс, красный - ошибка.
- **Тихий режим (Quiet Mode)** - Отображает только критические ошибки (CRITICAL level), блокируя сообщения более низкого уровня.
- **Системный трей** - Отображение значка приложения в системном трее + контекстное меню с выходом и скрытием окна.

### ✨ Ключевые возможности
- **Молниеносная скорость** — Мгновенное открытие папок с десятками тысяч файлов (на базе QListView и фоновых потоков).
- **Вкладки и история** — Несколько вкладок с независимой историей навигации.
- **Встроенный поиск** — Рекурсивный поиск по маске (`r_*.ext`, `r_**.ext`, `search .ext`, `search .ext --recursive`) без использования тяжелого индексатора Windows.
- **Командная палитра** — Вызов системных окон и команд через `holmium://settings`, `holmium://about`, `holmium://search ...`, `holmium://ftp`.
- **Работа с архивами** — Встроенная упаковка/распаковка ZIP/7-Zip/TAR, распаковка RAR с индикатором прогресса.
- **Текстовый редактор** — Встроенный редактор с подсветкой синтаксиса для Python и JSON. Другие языки будут добавлены позже. Добавлена боковая панель с нумерацией строк.
- **Продвинутый Drag & Drop** — Собственная визуализация «призрака» файла с поддержкой `Ctrl` для копирования.
- **FTP-клиент** — Передача файлов между ПК и телефоном, поддержка протоколов FTP/FTPS/SFTP, и DNS/IPv4/IPv6.
- **Протокол передачи данных (MTP)** - Соединение со смартфоном через USB кабель (при ошибках сессию можно сбросить через RESET_MTP_SESSION).
- **HACM/ACM (YPACMv2)** — Пользовательская цветовая маркировка прав доступа для системных папок и файлов (*Настройки → Включить ACM*).
- **Групповая замена (Bulk Renaming)** - Групповое переименовывание выделенных файлов, по заданным шаблонам.
- **Поиск по содержимому** - Поисковая система вхождений на основе введённого текста по внутренним данным файлов, интегрированная в файловый (текстовый) редактор. Навигация (прыжок по выделениям) осуществляется комбинацией клавиш Ctrl+Shift+S (вызов поискового виджета), F3 - вперёд, Shift+F3 - назад.
- **Прогресс на панели задач** - Отображение прогресса на кнопке запуска: зелёный - идёт процесс, красный - ошибка.
- **Тихий режим (Quiet Mode)** - Отображает только критические ошибки (CRITICAL level), блокируя сообщения более низкого уровня.
- **Системный трей** - Отображение значка приложения в системном трее + контекстное меню с выходом и скрытием окна.

### 📦 Установка и использование
1. Перейдите на страницу [Релизов](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases).
2. Скачайте последний архив `Holmium.zip` и распакуйте его в любую удобную папку.
3. Запустите `Holmium.exe`. **Установка Python не требуется.**

### Логотип:
1. [Logo](docs/assets/icons/logo/holmium-logo.png)

### Предыдущие версии:
1. [Holmium Bell v1.0.0](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.0)
2. [Holmium Bell v1.0.1](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.1)
3. [Holmium Bell v1.0.2](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.2)
4. [Holmium Bell v1.0.3](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.3)
5. [Holmium Bell v1.0.4](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.4)
6. [Holmium Bell v1.0.5](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.5)
7. [Holmium Bell v1.0.6](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.6)
8. [Holmium Bell v1.0.7](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.7)
9. [Holmium Bell v1.0.8](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8)

10. [Holmium Bell v1.0.8-01A56](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8-01A56)

> **Примечание для macOS/Linux:** Не поддерживается. Основная цель — Windows 7/8/10/11.

### 🧬 Связь с YellowPather-Lite
Holmium — прямой преемник **[YellowPather-Lite](https://github.com/TermoRadiactiveCat/YellowPather-Lite)**. 

Проект Lite теперь **заморожен** и не получает новых функций. Он остается доступным для исторического ознакомления и для пользователей, которым нужна старая кодовая база на PyQt5/GPLv3. Все новые разработки, функции и обновления сосредоточены исключительно на Holmium.

### ⚖️ Лицензия и правовая информация
Holmium — это **проприетарное коммерческое программное обеспечение**. Условия использования определены в **[EULA.md](EULA.md)**.

Однако Holmium динамически связывается со сторонними библиотеками с открытым исходным кодом. Все необходимые уведомления об авторских правах и тексты лицензий предоставлены в следующих документах:
- **[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)** — Полный список сторонних компонентов и их лицензий.
- **[LGPL-3.0.txt](LGPL-3.0.txt)** — Полный текст GNU Lesser General Public License v3.0 (применимо к PySide2/Qt).

В соответствии с LGPL-3.0 пользователи имеют право заменять библиотеки PySide2, используемые в Holmium, на совместимые версии. Исходный код самого Holmium остается закрытым.

### ✉️ Контакты
По вопросам коммерческого лицензирования, сообщениям об ошибках или запросам функций:
- **GitHub Issues:** [Создать issue](https://github.com/TermoRadiactiveCat/Holmium-Bell/issues)
- **Email:** [verrysillvereagle@gmail.com](mailto:verrysillvereagle@gmail.com)

---
<p align="center">Made with ❤️ and Python</p>