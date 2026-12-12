# Сборки для компьютера

Последний выпуск: [Releases](https://github.com/impVPN/desktop-builds/releases/latest).

- Windows: `impapp-setup-<версия>.exe`.
- macOS: `impapp-mac-<версия>.dmg`.
- Linux: `impapp-linux-amd64-<версия>.tar.gz`, для ARM `impapp-linux-arm64-<версия>.tar.gz`.

Если программа уже стоит, переустанавливать её не нужно: она обновляется сама и при недоступности сайта берёт обновления отсюда.

Контрольные суммы лежат в `SHA256SUMS-<версия>.txt` рядом с файлами выпуска. Папки `stable`, `core`, `modules` и файл `cfg.bin` читает сама программа. `stable/index.signed` подписан, каждый файл в нём сверяется по подписи.

Сборки для Android: [android-builds](https://github.com/impVPN/android-builds/releases/latest). Профили маршрутизации и файлы для роутеров: [common-files](https://github.com/impVPN/common-files).
