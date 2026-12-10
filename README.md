# CHRDK Dynmap (Purpur 26.3)

**CHRDK Dynmap** — динамические карты Minecraft-сервера в браузере: слои
поверхности и пещер, метки игроков и регионов, рендер на лету. Это порт
[Dynmap](https://github.com/webbukkit/dynmap) под **Purpur 26.x** (Java 25),
собранный и оформленный для экосистемы
[CHRDK_F_REGISTER](https://github.com/cherdakmd/CHRDK_F_REGISTER): те же
конвенции версий, метаданные `ru.cherdakmd` и релизные заметки в `docs/`.

> README также сохраняет историю развития и описания прежних выпусков.
> Актуальные правила игрока — в [вики](https://cherdakmd.github.io/CHRDK_F_REGISTER/),
> исходники серверных плагинов — в [CHRDK_F_REGISTER](https://github.com/cherdakmd/CHRDK_F_REGISTER).
> Порядок проверки и выпуска — [RELEASE.md](docs/RELEASE.md),
> релизные заметки — в [docs/releases](docs/releases/).
> Исходный проект Dynmap и его документация остаются в апстриме
> [webbukkit/dynmap](https://github.com/webbukkit/dynmap): этот репозиторий
> держит порт поверх ветки `v3.0`, а не заменяет апстрим.

## Скачать

Готовые JAR всех платформ — в
[релизе `chrdk-dynmap-3.9.0-chrdk`](https://github.com/cherdakmd/CHRDK_dynmap-updated/releases/tag/chrdk-dynmap-3.9.0-chrdk),
контрольные суммы — в [`SHA256SUMS.txt`](https://github.com/cherdakmd/CHRDK_dynmap-updated/releases/download/chrdk-dynmap-3.9.0-chrdk/SHA256SUMS.txt).

| Платформа | Артефакт | Куда ставить |
|---|---|---|
| Spigot / Paper / Purpur 26.x | [`chrdk-dynmap-3.9.0-chrdk-spigot.jar`](https://github.com/cherdakmd/CHRDK_dynmap-updated/releases/download/chrdk-dynmap-3.9.0-chrdk/chrdk-dynmap-3.9.0-chrdk-spigot.jar) | `plugins/` |
| Fabric 1.14.4–26.3 (12 сборок) | `chrdk-dynmap-3.9.0-chrdk-fabric-<версия>.jar` | `mods/` |
| Forge 1.12.2 и 1.14.4–1.21.11 (11 сборок) | `chrdk-dynmap-3.9.0-chrdk-forge-<версия>.jar` | `mods/` |

Установка: положить JAR в `plugins/` (или `mods/` для Forge/Fabric),
перезапустить сервер, открыть карту по адресу `http://<адрес сервера>:8123`.
Подробности — в [вики](https://cherdakmd.github.io/CHRDK_F_REGISTER/).

## CHRDK Dynmap 3.9.0-chrdk — сверка с апстримом и оформление CHRDK

Первая сборка линии CHRDK. Порт сверен с апстримом `webbukkit/dynmap` (ветка
`v3.0`): изменения апстрима включены полностью, ничего не упущено, поверх них
идут восемь коммитов порта под Minecraft 26.x. Версия переведена с
`3.9-SNAPSHOT` на **3.9.0-chrdk** — нумерация следует апстриму (3.9) и несёт
метку линии CHRDK. Артефакты получают имена
`chrdk-dynmap-<версия>-<платформа>.jar`, Maven-группа — `ru.cherdakmd`,
`plugin.yml` и метаданные модов описывают принадлежность CHRDK; имя плагина
остаётся `dynmap` — оно сохраняет папку `plugins/dynmap` и совместимость
внешних интеграций. Код рендера и платформенных модулей не менялся. Статус и
ограничения — [3.9.0-chrdk](docs/releases/3.9.0-chrdk.md).

## Как собрать

Dynmap собирается Gradle; готовые артефакты всех платформ складываются в
`target/`. Из-за модулей Minecraft 26.x (`paper-helper-26x`, `fabric-26.2`,
`fabric-26.3`) основной JDK должен быть **JDK 25** — они компилируются под
Java 25, как и плагины CHRDK; более старые цели получают прежний байткод
(Java 8 для 1.16 и раньше, 16 для 1.17.x, 17 для 1.18–1.20.4, 21 для 1.20.5+),
общие библиотеки собираются под Java 8.

Собрать все JAR в `target/`:

    ./gradlew build

На Windows:

    gradlew.bat build

Модули Forge (ForgeGradle 6.x) не работают на Gradle 9 и подключаются только
под Gradle 8: обёртка репозитория даёт Gradle 9.5.1 и собирает Spigot/Paper,
хелперы и Fabric. Для Forge 1.14.4–1.21.11 запустите те же задачи установленным
Gradle 8.x:

    gradle build

Сборка Forge 1.12.2 (старый ForgeGradle) вынесена в `oldbuilds` и требует
**JDK 8**:

    cd oldbuilds
    ./gradlew build

Точечная сборка одного модуля (например, `./gradlew :spigot:build`) ускоряет
разработку, но перед выпуском обязателен полный прогон всех платформ —
см. [docs/RELEASE.md](docs/RELEASE.md).

## Поддерживаемые платформы

| Тип сервера | Версии | Артефакт |
| ----------- | ------ | -------- |
| Spigot / Paper / Purpur | 1.13 – 1.21.11 и 26.x (включая Purpur 26.3) | `chrdk-dynmap-<версия>-spigot.jar` |
| Forge | 1.12.2 – 1.21.11 | `chrdk-dynmap-<версия>-forge-<версия Minecraft>.jar` |
| Fabric | 1.14.4 – 26.3 | `chrdk-dynmap-<версия>-fabric-<версия Minecraft>.jar` |

Публикация сборок — в [Releases](https://github.com/cherdakmd/CHRDK_dynmap-updated/releases)
этого репозитория (см. [docs/RELEASE.md](docs/RELEASE.md)). Страницы исходного
проекта — в апстриме: [SpigotMC](https://www.spigotmc.org/resources/dynmap%C2%AE.274/),
[Modrinth](https://modrinth.com/plugin/dynmap),
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/dynmapforge).

## Хранение данных

Dynmap поддерживает следующие хранилища:

- файлы по умолчанию (плоская структура) — вариант для новой установки;
- MySQL†;
- SQLite†;
- PostgreSQL (JDBC-драйвер входит в JAR Dynmap);
- MariaDB — совместим с MySQL, указывайте `storage-type: mysql`;
- AWS S3 (хранение тайлов и хостинг сайта).

† Драйверы SQL обычно входят в Spigot и его производные, но не в Forge/Fabric:
для них рекомендуем моды [SQLite](https://www.curseforge.com/minecraft/mc-mods/sqlite-jdbc)
или [MySQL](https://www.curseforge.com/minecraft/mc-mods/mysql-jdbc) от Kosma;
классы драйверов также распознаются, если вшить их в JAR.

## Внесение изменений

Правила вклада — как в апстриме [CONTRIBUTING.md](CONTRIBUTING.md) (они же
описаны в [webbukkit/dynmap](https://github.com/webbukkit/dynmap)): изменения
ядра (`DynmapCore`, `DynmapCoreAPI`) требуют сборки и проверки на всех
платформах, стиль и форматирование отдельно не меняются, код остаётся
совместимым с Java 8 и лицензией Apache 2.0. Отличие линии CHRDK: метаданные,
имена артефактов и документация ведутся в конвенциях
[CHRDK_F_REGISTER](https://github.com/cherdakmd/CHRDK_F_REGISTER).

## Как связаться

- **Телеграм:** [t.me/cherdakmd](https://t.me/cherdakmd)
- **ВК:** [vk.ru/chrdk_reborn](https://vk.ru/chrdk_reborn)
- **Твич:** [twitch.tv/dedworkshop](https://www.twitch.tv/dedworkshop)
