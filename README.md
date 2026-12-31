<div align="center">
  <h1>Holmium Bell v1.0.9</h1>
  <p><b>A fast, minimalist, Windows-only commercial file manager built with Python & PySide2.</b></p>

  <p>
    <b><a href="#english">English</a></b> | <b><a href="#russian">Русский</a></b>
  </p>

  <a href="docs/assets/icons/logo/holmium-logo.png">
    <img src="docs/assets/icons/logo/holmium-logo.png" alt="Holmium Logo" width="200"/>
  </a>

  <!-- БЕЙДЖИ -->
  <a href="https://github.com/TermoRadiactiveCat/Holmium-Bell/releases">
    <img src="https://img.shields.io/badge/Version-1.0.9-blue.svg" alt="Version">
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.8%2B-blue.svg" alt="Python">
  </a>
  <a href="https://www.qt.io/qt-for-python">
    <img src="https://img.shields.io/badge/Framework-PySide2-green.svg" alt="PySide2">
  </a>
  <a href="https://pypi.org/project/WinMTP/">
    <img src="https://img.shields.io/badge/WinMTP-PyPI-blue.svg" alt="WinMTP">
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
  <img src="docs/screenshots/holmium-dual-pane.png" alt="Holmium Dual-Pane" width="800"/>
  <p><i>VSCode Dark+/VSCode Light+ like theme and TC like functional.</i></p>
</div>

### What's new in version 1.0.9:
- **Dual-Pane** — A dual-pane mode, styled after Total Commander, has been added, featuring two-way folder synchronization:
  - `Ctrl+U` — toggles dual-pane mode (shows/hides the right pane).
  - `Ctrl+Shift+O` — opens the current folder in the other pane.
  - `Alt+P` — toggles the preview pane.
  - `F5` — copies selected items from the active pane to the other pane.
  - `F6` — moves selected items to the other pane.
- **RAR Compressor** — RAR archive packing has been added. Please note: creating RAR archives requires the WinRAR utility to be installed on the system; Holmium cannot create RAR archives on its own. RAR *unpacking* is built-in and does not require WinRAR. If WinRAR is not in your `PATH`, follow these steps:
  - Open the `holmium_utils.txt` config file:
    - `cd Holmium-Bell/config`
    - `holmium_utils.txt`
  - Add the path to WinRAR:
    - `rar=<your path to WinRAR>\rar.exe`

### ✨ Key Features
- **Blazing Fast** — Instant folder opening with tens of thousands of files (built on QListView + background threads).
- **Tabs & History** — Multiple tabs with independent navigation history.
- **Built-in Search** — Recursive search by mask (`r_*.ext`, `r_**.ext`, `search .ext`, `search .ext --recursive`) without relying on the heavy Windows indexer.
- **Command Palette** — Invoke system windows and commands via `holmium://settings`, `holmium://about`, `holmium://search ...`, `holmium://ftp`.
- **Archive Handling** — Built-in packing/unpacking of ZIP / 7-Zip / TAR, built-in RAR unpacking, and RAR packing via the installed WinRAR — all with a progress bar.
- **Text Editor** — Built-in editor with syntax highlighting for Python & JSON (more languages planned), with a line-number panel.
- **Advanced Drag & Drop** — Custom "ghost" visualization with `Ctrl` support for copying.
- **FTP Client** — Transfer files between PC and smartphone; supports FTP/FTPS/SFTP protocols, DNS, IPv4/IPv6.
- **Media Transfer Protocol (MTP)** — Connect to a smartphone via USB cable (use `Ctrl+Shift+R` to force reset the COM thread).
- **HACM/ACM (YPACMv2)** — Custom access color marking for system folders and files (*Settings → Enable ACM*).
- **Bulk Rename** — Bulk renaming of selected files with template support.
- **File (Content) Search** — Search for occurrences of entered text (`Ctrl+Shift+S`), integrated with the text editor. Navigate matches with `F3` (forward) and `Shift+F3` (backward).
- **TaskBar Progress** — Progress display on the taskbar button: green for an ongoing process, red for an error.
- **Quiet Mode** — `Ctrl+Shift+Q` suppresses error display (MessageWindow), showing only CRITICAL-level messages.
- **System Tray** — Application icon in the system tray with a context menu (hide / close).
- **Preview Pane** — A classic right-hand side panel for quick viewing of image and text files, including `.py` files.
- **Favorites List** — Frequently used folders in the sidebar. Right-click to *Add to Favorites* or *Remove from Favorites*.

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
11. [Holmium Bell v1.0.8-01A57](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8-01A57)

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
  <img src="docs/screenshots/holmium-dual-pane.png" alt="Holmium Dual-Pane" width="800"/>
  <p><i>Тёмная и светлая тема в стиле VSCode Dark+/VSCode Light+, функционал в духе Total Commander.</i></p>
</div>

### Что нового в версии 1.0.9:
- **Двухпанельный режим (Dual-Pane)** — Добавлен двухпанельный режим в стиле Total Commander с двусторонней синхронизацией папок:
  - `Ctrl+U` — переключает двухпанельный режим (показать/скрыть правую панель).
  - `Ctrl+Shift+O` — открывает текущую папку в соседней панели.
  - `Alt+P` — переключает панель предпросмотра.
  - `F5` — копирует выделенные элементы из активной панели в соседнюю.
  - `F6` — перемещает выделенные элементы в соседнюю панель.
- **RAR-компрессор** — Добавлена упаковка RAR-архивов. Обратите внимание: для создания RAR-архивов требуется установленный в системе WinRAR; Holmium не умеет создавать RAR-архивы самостоятельно. Распаковка RAR встроена и WinRAR не требует. Если WinRAR не добавлен в `PATH`, выполните:
  - Откройте конфигурационный файл `holmium_utils.txt`:
    - `cd Holmium-Bell/config`
    - `holmium_utils.txt`
  - Укажите путь к WinRAR:
    - `rar=<ваш путь к WinRAR>\rar.exe`

### ✨ Ключевые возможности
- **Молниеносная скорость** — Мгновенное открытие папок с десятками тысяч файлов (на базе QListView и фоновых потоков).
- **Вкладки и история** — Несколько вкладок с независимой историей навигации.
- **Встроенный поиск** — Рекурсивный поиск по маске (`r_*.ext`, `r_**.ext`, `search .ext`, `search .ext --recursive`) без использования тяжёлого индексатора Windows.
- **Командная палитра** — Вызов системных окон и команд через `holmium://settings`, `holmium://about`, `holmium://search ...`, `holmium://ftp`.
- **Работа с архивами** — Встроенная упаковка/распаковка ZIP / 7-Zip / TAR, встроенная распаковка RAR и упаковка RAR через установленный WinRAR — с индикатором прогресса.
- **Текстовый редактор** — Встроенный редактор с подсветкой синтаксиса Python и JSON (другие языки планируются), с панелью нумерации строк.
- **Продвинутый Drag & Drop** — Собственная визуализация «призрака» файла с поддержкой `Ctrl` для копирования.
- **FTP-клиент** — Передача файлов между ПК и смартфоном; поддержка протоколов FTP/FTPS/SFTP, DNS, IPv4/IPv6.
- **Протокол передачи данных (MTP)** — Подключение к смартфону через USB-кабель (при ошибках сессию можно сбросить через `Ctrl+Shift+R`).
- **HACM/ACM (YPACMv2)** — Пользовательская цветовая маркировка прав доступа для системных папок и файлов (*Настройки → Включить ACM*).
- **Групповое переименование (Bulk Rename)** — Массовое переименование выделенных файлов по шаблонам.
- **Поиск по содержимому** — Поиск вхождений введённого текста (`Ctrl+Shift+S`), интегрирован с текстовым редактором. Навигация по совпадениям: `F3` — вперёд, `Shift+F3` — назад.
- **Прогресс на панели задач** — Отображение прогресса на кнопке приложения: зелёный — идёт процесс, красный — ошибка.
- **Тихий режим (Quiet Mode)** — `Ctrl+Shift+Q` подавляет показ ошибок (MessageWindow), оставляя только сообщения уровня CRITICAL.
- **Системный трей** — Иконка приложения в системном трее с контекстным меню (скрыть / закрыть).
- **Панель предпросмотра** — Классическая правая боковая панель для быстрого просмотра изображений и текстовых файлов, включая `.py`.
- **Список избранного** — Часто используемые папки в сайдбаре. Правый клик → *Добавить в избранное* / *Удалить из избранного*.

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
11. [Holmium Bell v1.0.8-01A57](https://github.com/TermoRadiactiveCat/Holmium-Bell/releases/v1.0.8-01A57)

> **Примечание для macOS/Linux:** Не поддерживается. Основная цель — Windows 7/8/10/11.

### 🧬 Связь с YellowPather-Lite
Holmium — прямой преемник **[YellowPather-Lite](https://github.com/TermoRadiactiveCat/YellowPather-Lite)**.

Проект Lite теперь **заморожен** и не получает новых функций. Он остаётся доступным для исторического ознакомления и для пользователей, которым нужна старая кодовая база на PyQt5/GPLv3. Все новые разработки, функции и обновления сосредоточены исключительно на Holmium.

### ⚖️ Лицензия и правовая информация
Holmium — это **проприетарное коммерческое программное обеспечение**. Условия использования определены в **[EULA.md](EULA.md)**.

Однако Holmium динамически связывается со сторонними библиотеками с открытым исходным кодом. Все необходимые уведомления об авторских правах и тексты лицензий предоставлены в следующих документах:
- **[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)** — Полный список сторонних компонентов и их лицензий.
- **[LGPL-3.0.txt](LGPL-3.0.txt)** — Полный текст GNU Lesser General Public License v3.0 (применимо к PySide2/Qt).

В соответствии с LGPL-3.0 пользователи имеют право заменять библиотеки PySide2, используемые в Holmium, на совместимые версии. Исходный код самого Holmium остаётся закрытым.

### ✉️ Контакты
По вопросам коммерческого лицензирования, сообщениям об ошибках или запросам функций:
- **GitHub Issues:** [Создать issue](https://github.com/TermoRadiactiveCat/Holmium-Bell/issues)
- **Email:** [verrysillvereagle@gmail.com](mailto:verrysillvereagle@gmail.com)

---
<p align="center">Made with ❤️ and Python</p>