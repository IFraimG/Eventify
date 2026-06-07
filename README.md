# Eventify

Android-приложение для просмотра и поиска мероприятий.

## Технологии

### Android / UI
- Kotlin
- Jetpack Compose + Material 3
- Jetpack Navigation Compose
- Jetpack ViewModel + Lifecycle
- Accompanist SwipeRefresh
- Coil 3 (загрузка изображений)
- Splash Screen API

### Сеть
- Retrofit + OkHttp
- Gson (converter-gson)
- OkHttp Logging Interceptor
- kotlinx.serialization

### Безопасность и хранение
- EncryptedSharedPreferences
- JWT-токены

### DI
- Hilt

### Аналитика и пуши
- Yandex AppMetrica (аналитика + crash reporting)
- Firebase Cloud Messaging (FCM)

### Сборка и качество
- Gradle Kotlin DSL + Version Catalog (`libs.versions.toml`)
- Gradle Convention Plugins (`build-logic`)
- GitHub Actions (CI — запуск unit-тестов при PR в `main`)

## Архитектурные решения

### Мультимодульный проект с convention plugins
Проект разбит на 20+ Gradle-модулей, сгруппированных по слоям:
`:app`, `:uikit`, `:core:common`, `:core:featureManager`, `:data`, `:domain`, и отдельный модуль на каждую фичу в формате `:feature:<name>:api` + `:feature:<name>:impl`.

Общие конфигурации модулей (compileSdk, зависимости, настройки Compose) вынесены в convention-плагины через `build-logic` (`android-common-convention`, `core-convention`, `feature-convention`)

### Архитектура api/impl для фич
Каждая фича делится на два модуля: `:api` — публичный контракт (интерфейс навигации, публичные модели), `:impl` — реализация (UI, ViewModel, UseCase). Зависимый модуль подключает только `:api`, не зная о деталях реализации.

### Слоистая Clean Architecture
Слои разделены на отдельные Gradle-модули:
- **`:data`** — Retrofit-клиент, DTO, Repository implementation, OkHttp-перехватчики
- **`:domain`** — доменные модели, интерфейсы репозиториев, UseCase'ы
- **`:feature:*/impl`** — ViewModel, Compose-экраны, маппинг в UI-модели
- **`:uikit`** — переиспользуемые UI-компоненты, общая дизайн-система

### Централизованная навигация через FeatureManager
Модуль `:core:featureManager` управляет маршрутизацией между фичами через `NavController`. Фичи регистрируют свои маршруты через `:api`-контракты, а конкретные переходы не зависят от реализации соседних экранов.

### JWT-аутентификация с зашифрованным хранилищем
Токены хранятся в `EncryptedSharedPreferences` (androidx.security.crypto). Разбор и валидация JWT выполняются на клиенте через `com.auth0:java-jwt`. OkHttp Interceptor автоматически добавляет заголовок `Authorization` к запросам.

### AppMetrica + FCM как аналитика и пуш-стек
Вместо Firebase Analytics используется Yandex AppMetrica: аналитика событий, crash reporting (настраивается через `buildConfigField` отдельно для debug и release сборок через `.properties`-файлы). Пуш-уведомления доставляются через AppMetrica Push поверх Firebase Cloud Messaging.

### GitHub Actions CI
При каждом pull request и push в `main` запускается `run-unit-tests.yml`: checkout, JDK 17, кэш Gradle, подстановка `google-services.json` из GitHub Secrets, выполнение `./gradlew testDebugUnitTest`.
