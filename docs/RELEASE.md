# Подготовка и публикация релиза CHRDK Dynmap

Документ описывает выпуск сборок CHRDK Dynmap. Публикация исходников и
установка на Minecraft-сервер — два отдельных действия.

## 1. Подготовить ветку

1. Убедиться, что рабочая копия чиста, а сборка зелёная.
2. Обновить `plugin_version` в `gradle.properties` (например, `3.9.1-chrdk`).
3. Добавить `docs/releases/<версия>.md` и заметку в начало `README.md`
   (раздел `## CHRDK Dynmap <версия> — <заголовок>`).
4. Не менять ядро (`DynmapCore`, `DynmapCoreAPI`) и платформенные модули
   неявно: такие изменения описываются отдельно, с порядком проверки и отката.

Локальная проверка (JDK 25, для старых платформ — свои JDK):

```bash
./gradlew build                     # Spigot/Paper/Purpur, хелперы, Fabric
gradle build                        # Forge 1.14.4–1.21.11 (установленный Gradle 8)
cd oldbuilds && ./gradlew build     # Forge 1.12.2 (JDK 8)
```

## 2. Проверить артефакты

Все JAR складываются в `target/`. Имена:

- `chrdk-dynmap-<версия>-spigot.jar` — Spigot / Paper / Purpur;
- `chrdk-dynmap-<версия>-forge-<версия Minecraft>.jar` — Forge;
- `chrdk-dynmap-<версия>-fabric-<версия Minecraft>.jar` — Fabric.

Рядом с каждым платформенным JAR сохраняется контрольная сумма (`.md5`).
Для каждого артефакта проверить:

- `plugin.yml` (или метаданные мода) внутри JAR: версия совпадает с
  `plugin_version`, имя плагина `dynmap`, описание и авторы — CHRDK;
- контрольные суммы совпадают с подсчитанными заново.

## 3. Опубликовать

Основной путь — релизный воркфлоу `Release` (`.github/workflows/release.yml`):
он сверяет версию с `gradle.properties`, собирает все платформы, проверяет
`plugin.yml` внутри JAR, считает SHA-256 и создаёт GitHub Release с JAR и
суммами (или прикладывает их к уже существующему релизу). Выпуск запускается
публикацией тега `chrdk-dynmap-<версия>`; кандидаты с суффиксом `-rc.N`
публикуются как prerelease, стабильные — как обычный релиз:

```bash
git tag chrdk-dynmap-<версия> && git push origin chrdk-dynmap-<версия>
```

Обязательный комплект — Spigot/Paper/Purpur и Fabric (12 артефактов);
шаги Forge дополняющие: при их отказе релиз публикуется собранными
артефактами, диагностика попадает в прогон (сводка и check-run
`forge-build-diag`), а Forge-JAR допоставляются в тот же релиз командой
`gh release upload chrdk-dynmap-<версия> target/*.jar SHA256SUMS.txt --clobber`.

Проверочный прогон без публикации (workflow_dispatch, dry-run):

```bash
gh workflow run release.yml --ref v3.0 -f version=<версия> -f dry_run=true
```

Вручную (если Actions недоступны): создать тег `chrdk-dynmap-<версия>` и
GitHub Release с JAR и суммами, в заметке сославшись на
`docs/releases/<версия>.md`; кандидат выпуска публикуется как prerelease с
суффиксом `-rc.N`. Проверить установку на staging-сервере Purpur 26.3:
чистый старт без ошибок, рендер тайлов, открытие веб-карты в браузере.

## 4. Сверка с апстримом

Перед выпуском сверяться с `webbukkit/dynmap` (ветка `v3.0`): изменения
апстрима вливать до сборки, порт под 26.x держать поверх них. Факт сверки
и состав порта фиксировать в релизной заметке.

## 5. Известные особенности CI

- Контекст Forge собирается под Gradle 8.6: MCPRuntime ForgeGradle 6
  использует внутренние API Gradle, ломающиеся на более новых версиях.
- MCP-шаги FG6 запускаются в JDK-тулчейнах под версию Minecraft
  (8 для ≤1.16, 16 для 1.17, 17 для 1.18–1.20.4, 21 для 1.20.5+); воркфлоу
  ставит 8/11/16/17/21 и передаёт их Gradle через
  `org.gradle.java.installations.fromEnv`.
- FG6 резолвит инструменты трансформов (`accesstransformers` и др.) из
  репозиториев проекта — в forge-модулях и в `allprojects` корня они объявлены
  и их нельзя удалять.
- При отказе сборки диагностика пишет check-run `build-diag: *` (лог каждой
  попытки, grep-выжимка ошибок, листинг `target/`) — читается через
  `gh api repos/cherdakmd/CHRDK_dynmap-updated/commits/<sha>/check-runs`.
