# Smart TV Assistant — Official Releases

Локальный Windows-помощник для диагностики, ускорения и безопасной настройки **Android TV / Google TV / Fire TV / Android-приставок** с откатом в 1 клик, живым скриншотом экрана ТВ и опциональным локальным ИИ (`Qwen3.5`).

A local Windows utility for diagnosing, speeding up, and safely configuring **Android TV / Google TV / Fire TV / Android TV boxes** with 1-click rollback, live TV screenshots, and optional local AI (`Qwen3.5`).

---

## Скачать / Download

👉 **[Скачать последнюю версию (Windows 10/11 x64, Portable)](https://github.com/MrKartozka/smart-tv-assistant-releases/releases/latest)**

### Как запустить (Windows 10/11 x64)
1. Скачайте `SmartTVAssistant-win-x64-portable.zip` и распакуйте в любую папку.
2. Запустите `Smart TV Assistant.exe` (.NET 10 уже встроен — ничего дополнительно устанавливать не нужно).
   > **Если Windows SmartScreen показал синее окно («Windows защитила ваш компьютер»):** это стандартное предупреждение для независимых программ без платного корпоративного EV-сертификата. Нажмите **«Подробнее» → «Выполнить в любом случае»**.
3. Нажмите **«Установить Platform Tools»**, если на ПК ещё нет `adb.exe` (официальный пакет Google скачивается и проверяется по SHA-256 автоматически).
4. Подключите телевизор по инструкции внутри приложения (ТВ и ПК должны быть в одной домашней сети).

### How to run (English)
1. Download `SmartTVAssistant-win-x64-portable.zip` and extract it to any folder.
2. Run `Smart TV Assistant.exe` (self-contained .NET 10 — no extra runtime required).
   > **If Windows SmartScreen warns you ("Windows protected your PC"):** click **More info → Run anyway** (standard warning for unsigned independent portable builds).
3. Click **Install Platform Tools** if ADB is not installed yet (downloaded from official Google servers with SHA-256 verification).

---

## Поддерживаемые устройства / Compatibility
- **Полная поддержка:** TCL, Xiaomi / Mi Box, Sony Bravia, Philips, Haier, KIVI, NVIDIA Shield, Ugoos и любые ТВ/приставки на Android TV / Google TV.
- **Частичная поддержка:** Amazon Fire TV / Fire Stick (диагностика, кеш, анимации, APK).
- **Не поддерживаются:** Samsung Tizen, LG webOS, Hisense VIDAA, Apple TV (закрытые ОС без Android ADB).

## Free vs Pro
- **Free (бесплатно навсегда):** автопоиск ТВ, полная диагностика, живой скриншот экрана ТВ, очистка кеша, ручная настройка анимаций/шрифта/DNS/лаунчера, установка APK с проверкой криптоподписи v2/v3, журнал и откат в 1 клик, базовый локальный ИИ, RU/EN интерфейс.
- **Pro:** готовые 1-клик пресеты («Максимальная плавность», «Кинотеатр без рекламы», «Крупный интерфейс»), экспорт и импорт JSON-профилей между телевизорами.

## Безопасность / Safety
- Все изменения на ТВ проходят цикл `Snapshot → Preconditions → Consent → Apply → Verify → 1-Click Rollback`.
- Критические системные пакеты и штатный экран «Домой» защищены от отключения.
- Приложение работает локально в вашей домашней сети и не отправляет ваши данные с ТВ наружу.
