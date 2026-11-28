<img width="1280" height="796" alt="photo_2026-11-28 20 01 00" src="https://github.com/user-attachments/assets/3118034b-a0d3-411a-b796-a90d754355ed" />
# SP STUDIO — скачать

Рабочая станция для Roland SP-404MKII на Mac. Здесь лежат только готовые сборки и обновления.

**[Скачать последнюю версию](https://github.com/PUNKPOZER/sp-studio-releases/releases/latest)** → файл `SP-STUDIO-arm64.dmg`.

## Что нужно
* Mac с Apple Silicon (M1 и новее). На Intel эта сборка не запустится.
* macOS 14 или новее. Само приложение рассчитано на macOS 12+, но движку разбора треков (SP LEARN) нужна 14+. Проверялось пока на одном Mac с macOS 27.
* Около 1,1 ГБ места: внутри движок анализа. Загрузка — примерно 475 МБ.

## Установка
1. Откройте DMG и перетащите **SP STUDIO** в «Программы».
2. Запустите. macOS скажет, что не может проверить разработчика: приложение не подписано сертификатом Apple Developer ID и не проходило нотаризацию.
3. Откройте **Системные настройки → Конфиденциальность и безопасность**, внизу нажмите **«Всё равно открыть»** и подтвердите. Это нужно один раз.
4. Для записи звука с SP разрешите доступ к микрофону (так macOS называет любой аудиовход).

Скачивайте приложение только с этой страницы.

## Обновления
Приложение само проверяет новую версию при запуске и раз в 6 часов. Когда она есть, оно предлагает обновиться: кнопка «Обновить и перезапустить». Пакет проверяется подписью, зашитой в приложение. Проверку можно выключить: «Главная → версия · Обновления». После обновления macOS может ещё раз спросить доступ к микрофону.

## Важно
SP STUDIO — неофициальный инструмент. Он не связан с Roland Corporation и не одобрен ею. «Roland», «SP-404» и «SP-404MKII» — товарные знаки их владельцев. С настоящей SP-404MKII проверена только часть функций (MIDI Mode A, банк A, канал 1, и базовая запись звука по USB). Перед работой с важными проектами сделайте копии.

Лицензии сторонних компонентов: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) и папка [licenses](licenses).

---
**English:** SP STUDIO is an unofficial Mac workstation for the Roland SP-404MKII (not affiliated with Roland). Apple silicon, macOS 14+. The app is not notarised: after the first launch, allow it in System Settings → Privacy & Security → Open Anyway. It checks for updates by itself and asks before installing.
