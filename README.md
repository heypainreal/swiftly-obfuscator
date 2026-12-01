<div align="center">

# ⚡ Swiftly

### Обфускатор Swift-кода и движок бинарной защиты

**Автор: [heypain](https://t.me/heypaintech)** · Telegram: **[@heypaintech](https://t.me/heypaintech)**

![Version](https://img.shields.io/badge/version-1.0.0-5B8DEF)
![macOS](https://img.shields.io/badge/macOS-12%2B-111111?logo=apple)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20arm64-6E56CF)
![Swift](https://img.shields.io/badge/Swift-5.9%2B-F05138?logo=swift)
![Status](https://img.shields.io/badge/status-release-2EA043)

**Русский · [English](README.en.md)**

**Скомпилированная подписанная сборка — исходного кода в этом репозитории нет.**

</div>

---

## Скачать

| Пакет | Что это | Скачать |
| :--- | :--- | :--- |
| **Swiftly CLI** | Universal-бинарник для macOS + документация | [**swiftly-1.0.0-macos.zip**](https://github.com/heypainreal/swiftly-obfuscator/releases/latest/download/swiftly-1.0.0-macos.zip) |
| **Swiftly.app** | App bundle с `CFBundleIdentifier = com.heypain.swiftly` | [**Swiftly-1.0.0-macos.app.zip**](https://github.com/heypainreal/swiftly-obfuscator/releases/latest/download/Swiftly-1.0.0-macos.app.zip) |

Оба пакета содержат **universal binary** для:

```text
x86_64  (Intel)
arm64   (Apple Silicon)
```

Минимальная версия macOS: **12.0**.

### SHA-256

```text
1dab085a3e2005d3ae953d2ec3f578b734b4cf9135093584972e9742e01d5859  swiftly-1.0.0-macos.zip
ae678c9e593befc1c5a0133797fd008b41551124ca8c2712606244e3e809924e  Swiftly-1.0.0-macos.app.zip
```

Проверка на macOS:

```bash
shasum -a 256 swiftly-1.0.0-macos.zip
```

---

## Что такое Swiftly?

Swiftly — **обфускатор Swift-кода и помощник бинарной защиты** для разработчиков
на macOS. Он переписывает Swift-исходники до компиляции:

- переименовывает объявления проекта;
- шифрует строковые литералы;
- применяет Mixed Boolean-Arithmetic (MBA) к доказуемо целочисленным операциям;
- выполняет blinding целочисленных констант;
- разворачивает подходящий control flow в state machine;
- направляет выбранные вызовы через косвенные trampoline-диспетчеры;
- опционально виртуализирует безопасные целочисленные операции в собственный байткод;
- встраивает watermark, honeypot и runtime anti-tamper проверки;
- может усиливать build settings Xcode для релизных сборок.

Это **не** упаковщик, **не** DRM и **не** серверная граница безопасности.
Подробности — в [LIMITATIONS.md](LIMITATIONS.md).

---

## Установка

### CLI

```bash
unzip swiftly-1.0.0-macos.zip
cd swiftly
sudo install -m 755 swiftly /usr/local/bin/swiftly
swiftly --version
```

### App bundle

```bash
unzip Swiftly-1.0.0-macos.app.zip
open Swiftly.app
```

`.app` — это background-обёртка; сама команда находится здесь:

```bash
Swiftly.app/Contents/MacOS/swiftly --help
```

Bundle ID:

```text
com.heypain.swiftly
```

---

## Быстрый старт

### Xcode-проект

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --seed 42 \
  --ignore-public \
  --verbose
```

### Swift Package или папка

```bash
swiftly obfuscate \
  --project-file ./MyPackage \
  --profile balanced \
  --seed 42 \
  --ignore-public \
  --verbose
```

После обфускации:

1. собери проект в Xcode / SwiftPM;
2. прогони тесты;
3. проверь бинарник через `strings`, `nm`, `otool`;
4. выпускай сборку.

Перед изменениями Swiftly создаёт бэкап:

```text
swiftly-backups/<timestamp>/manifest.txt
swiftly-output/<scheme>_<date>.txt
```

Восстановление:

```bash
swiftly restore --backup swiftly-backups/20260101-120000
```

Держи `swiftly-output/` в секрете — там лежит карта деобфускации.

---

## Профили

| Профиль | Слои |
| :--- | :--- |
| **fast** | Переименование символов + шифрование строк |
| **balanced** | fast + MBA + trampolines + anti-debug |
| **maximum** | balanced + control-flow flattening + blinding констант + honeypots + integrity checks + ghost decoys + VM-виртуализация |

`maximum` по умолчанию включает anti-debug termination. Во время разработки
используй `report`:

```bash
--anti-debug-reaction report
```

---

## Примеры

### Dry run

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --dry-run
```

Ничего не записывается.

### Воспроизводимая сборка

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --seed 123456
```

Один и тот же seed даёт одинаковые исходники и conversion map.

### Исключить имена и строки

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --ignore-names "AppDelegate,SceneDelegate" \
  --ignore-strings "com.apple.security"
```

### Указать runtime entry point вручную

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --entrypoint applicationDidFinishLaunching
```

### Watermark

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --watermark "LICENSE-ACME-2026-0192"
```

Извлечение:

```bash
swiftly extract-watermark --path MyApp.app/MyApp
```

### Деобфускация crash log

```bash
swiftly deobfuscate \
  --crash-file crash.txt \
  --conversion-map swiftly-output/MyApp_2026-01-01_12-00-00.txt
```

### Усиление build settings

```bash
swiftly harden --project-file MyApp.xcodeproj --reflection-mode safe
```

---

## Вывод в терминале

Swiftly показывает live progress bar с:

- текущим файлом;
- индексом `N/M`;
- процентом;
- elapsed;
- ETA;
- заметками по файлу: `strings`, `CFF`, `MBA`, `VM`, `bootstrap`;
- финальной сводкой с количествами, путями backup и conversion map.

Флаги:

```bash
--no-color       # для CI-логов
--no-progress    # без live-шкалы
--verbose        # подробный лог
```

---

## CLI

```text
swiftly obfuscate       Обфускация проекта или папки
swiftly deobfuscate     Деобфускация символов в crash log
swiftly extract-watermark
swiftly restore         Восстановление из бэкапа
swiftly harden          Усиление build settings Xcode
swiftly --version
```

Основные опции:

| Опция | Описание |
| :--- | :--- |
| `-p, --project-file` | `.xcodeproj`, `.xcworkspace`, папка пакета или `.swift` файл |
| `-s, --scheme` | Scheme для Xcode-проекта |
| `--profile` | `fast`, `balanced`, `maximum` |
| `--seed` | Детерминированный 64-битный seed |
| `--ignore-public` | Сохранить `public`/`open` объявления |
| `-t, --ignore-targets` | Пропустить targets |
| `-n, --ignore-names` | Сохранить имена символов |
| `--encrypt-strings` | Шифровать строковые литералы |
| `--ignore-strings` | Строки, которые не шифровать |
| `--flatten-control-flow` | Преобразование в state machine |
| `--mba` | Mixed Boolean-Arithmetic |
| `--blind-constants` | Blinding целочисленных констант |
| `--trampolines` | Косвенные call-диспетчеры |
| `--honeypots` | Decoy-рутины |
| `--vm` / `--virtualize` | Виртуализация целочисленных операций |
| `--watermark` | Provenance-метка |
| `--integrity-check` | Mach-O / breakpoint проверки |
| `--anti-debug` | Проверки debugger/hook |
| `--anti-debug-reaction` | `report` или `terminate` |
| `--entrypoint` | Функция для runtime bootstrap |
| `--ghost-classes` | Синтетические decoy-классы |
| `--junk-code` | Пресет ghost decoys |
| `--strip-reflection` | Усилить `.pbxproj` |
| `--reflection-mode` | `safe`, `aggressive`, `disabled` |
| `--homoglyphs` | Unicode-гомоглифы вместо имён |
| `-d, --dry-run` | Только анализ, без записи |
| `-v, --verbose` | Подробный лог |
| `--no-color` | Отключить ANSI-цвета |
| `--no-progress` | Отключить live progress |

---

## От чего защищает

| Слой | Против чего помогает |
| :--- | :--- |
| Переименование символов | Class-dump, поиск по символам, discovery API |
| Шифрование строк | Plaintext `strings` в Mach-O |
| Control-flow flattening | Линейный дизассемблер, восстановление CFG |
| MBA | Pattern matching и простое декомпилирование |
| Blinding констант | Поиск magic numbers |
| Trampolines | Прямые xref и восстановление call graph |
| Anti-debug / hooks | LLDB, Frida, Substrate |
| Integrity checks | Патчинг и inline hooks |
| Ghost decoys | Автоматический поиск классов и типов |
| VM-виртуализация | Декомпиляция нативного машинного кода |
| Watermark | Происхождение утечки и атрибуция |

**Реальность:** клиентскую защиту всегда можно обойти при достаточном времени
и ресурсах. Swiftly повышает стоимость атаки, но не делает приложение
невзламываемым. Секреты должны жить на сервере.

---

## Требования

- macOS 12+
- Xcode 15+ / Swift 5.9+ для Xcode-проектов
- `xcodebuild` для `.xcodeproj` / `.xcworkspace`
- Intel или Apple Silicon

Для библиотек и бинарных фреймворков используй `--ignore-public`.

---

## Безопасность и ограничения

- Прочитай [**LIMITATIONS.md**](LIMITATIONS.md) перед релизом.
- Держи `swiftly-output/` и `swiftly-backups/` в секрете.
- Не поставляй dSYM.
- Используй короткоживущие серверные токены вместо долгоживущих секретов в бинарнике.
- Тестируй с `--anti-debug-reaction report` перед `terminate`.

---

## Автор

**heypain**

- Telegram: [@heypaintech](https://t.me/heypaintech)
- Copyright © 2026 heypain. All rights reserved.

Сделано с любовью к Swift-сообществу.

---

## Лицензия

См. [LICENSE](LICENSE) в скачанном пакете.

По вопросам коммерческой лицензии, поддержки и кастомной работы:
[@heypaintech](https://t.me/heypaintech).
