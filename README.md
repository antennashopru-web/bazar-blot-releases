# Базар блот — обновления

Здесь лежат готовые версии Android-приложения «Базар блот». Приложение (с версии 2.2) при запуске читает `version.json` и, если там версия новее, предлагает скачать и установить её.

**Скачать последнюю версию:** [BazarBlot-3.5.apk](https://github.com/antennashopru-web/bazar-blot-releases/raw/main/BazarBlot-3.5.apk)

**Windows:** [BazarBlot-3.5-Windows.zip](https://github.com/antennashopru-web/bazar-blot-releases/raw/main/windows/BazarBlot-3.5-Windows.zip) — распаковать целиком и запустить BazarBlot.exe.

Все версии подписаны одним ключом: Android установит обновление только поверх приложения с той же подписью.

Как выпустить новую версию: увеличить `versionCode`/`versionName` в `app/build.gradle.kts`, собрать, положить сюда `BazarBlot-X.Y.apk` и обновить в `version.json` поля `versionCode`, `versionName`, `apk`, `sha256` (`sha256sum BazarBlot-X.Y.apk`) и `notes`.
