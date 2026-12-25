# Gradle

Единый источник зависимостей и версий — version catalog; общая настройка
модулей — convention plugins; сборка и проверки — через wrapper.

## Version catalog

- Все зависимости и плагины — в `gradle/libs.versions.toml`; в build-скриптах
  модулей — только ссылки `libs.<alias>`; координаты и версии в модулях
  запрещены.
- Версии только точные: динамические (`+`, `latest.release`) запрещены —
  ломают воспроизводимость и кэш.
- Новые alias — kebab-case, в тематические группы `[versions]`,
  `[libraries]`, `[bundles]`, `[plugins]`.

## Модули и convention plugins

- Общая настройка (плагины, compileSdk/minSdk/targetSdk, kotlin-опции, lint) —
  в convention plugins (включённый билд `build-logic`); `build.gradle.kts`
  модуля короткий: плагин + зависимости + специфика модуля.
- Cross-конфигурация `allprojects {}` / `subprojects {}` запрещена.
- Репозитории — только в `settings.gradle.kts`
  (`dependencyResolutionManagement`, `FAIL_ON_PROJECT_REPOS`).
- Новый модуль: каталог по architecture.md → `include(":module")` в
  settings → `build.gradle.kts` на convention plugin → новые зависимости в
  toml.

## Зависимости

- Всегда `implementation`; `api` не рекомендуется и применяется крайне редко —
  только когда тип из зависимости попадает в публичный API модуля. Сомневаешься
  — `implementation`: лучше лишний раз прописать зависимость в потребителе,
  чем гадать, какие зависимости потекут транзитивно.
- Зависимость кладётся в минимальный нужный модуль; `:app` — точка сборки, а
  не свалка зависимостей.

## Проверки

- Gradle запускай только через wrapper: `./gradlew <task>`.
- Разовые задачи: компиляция модуля — `./gradlew :<module>:compileDebugKotlin`;
  юнит-тесты — `./gradlew :<module>:testDebugUnitTest`; линт —
  `./gradlew :<module>:lintDebug`; сборка — `./gradlew assembleDebug`.
- Порядок обязательных проверок перед сдачей раунда — в
  `references/checkout.md` скилла.

## Производительность

- В `gradle.properties` держи включёнными `org.gradle.caching=true`,
  `org.gradle.configuration-cache=true`, `org.gradle.parallel=true`,
  разумный `org.gradle.jvmargs` — прогоны агента и CI быстрее; отключать без
  причины не надо.
