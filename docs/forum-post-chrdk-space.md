# CHRDK Dynmap 3.9.0-chrdk — карта мира сервера в браузере

Вышел первый релиз **CHRDK Dynmap** — динамической карты Minecraft-сервера,
адаптированной для нашего проекта. Теперь карту мира можно смотреть прямо в
браузере: поверхность и пещеры слоями, метки игроков и регионов, рендер на
лету без генерации предпросмотров.

Это порт [Dynmap](https://github.com/webbukkit/dynmap) (ветка `v3.0`) в
оформлении экосистемы CHRDK: те же конвенции версий, метаданные
`ru.cherdakmd`, релизные заметки в `docs/`. Код рендера не менялся — всё
поведение карты совместимо с оригинальным Dynmap.

**Скачать:** https://github.com/cherdakmd/CHRDK_dynmap-updated/releases/tag/chrdk-dynmap-3.9.0-chrdk

В релизе 49 файлов — JAR для всех платформ и контрольные суммы:

- **Spigot / Paper / Purpur 26.x** — `chrdk-dynmap-3.9.0-chrdk-spigot.jar`
- **Fabric 1.14.4–26.3** — 12 сборок `chrdk-dynmap-3.9.0-chrdk-fabric-<версия>.jar`
- **Forge 1.12.2 и 1.14.4–1.21.11** — 11 сборок `chrdk-dynmap-3.9.0-chrdk-forge-<версия>.jar`
- `SHA256SUMS.txt` и `.MD5` к каждому JAR — можно проверить целостность

**Установка:**

1. Скачайте JAR своей платформы (для нашего сервера — `spigot.jar`).
2. Положите его в `plugins/` (для Forge и Fabric — в `mods/`).
3. Перезапустите сервер.
4. Откройте карту: `http://<адрес сервера>:8123`.

**О версии:** `3.9.0-chrdk` — нумерация следует апстриму Dynmap (3.9) и несёт
метку линии CHRDK; имя плагина остаётся `dynmap` (папка `plugins/dynmap` и
внешние интеграции на месте). Исходники и документация — в
[репозитории](https://github.com/cherdakmd/CHRDK_dynmap-updated), порядок
сборки и выпуска — в `docs/RELEASE.md`, правила и вики проекта — на
[cherdakmd.github.io/CHRDK_F_REGISTER](https://cherdakmd.github.io/CHRDK_F_REGISTER/).

Вопросы и багрепорты — в эту тему.
