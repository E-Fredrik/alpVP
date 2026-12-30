# alpVP

Android app built with Kotlin and Jetpack Compose for food logging, daily activity tracking, place visits, EMA prompts, and friend activity sharing.

## Tech Stack

- Kotlin with Jetpack Compose (Material 3, Navigation Compose, Material Icons Extended)
- Android Gradle (`compileSdk = 36`, `minSdk = 24`, `targetSdk = 36`, Java 11)
- Architecture: ViewModel (`lifecycle-viewmodel-compose`), Repository pattern, manual DI (`AppContainer`)
- Networking: Retrofit 2.9.0, OkHttp 4.11.0, Gson converter, OkHttp logging interceptor
- Location and maps: Google Play Services Location 21.3.0, Google Maps 18.2.0, Maps Compose 4.3.3
- Background work and storage: WorkManager (`work-runtime-ktx` 2.9.0), DataStore Preferences 1.0.0
- Images and async: Coil Compose 2.4.0, Kotlinx Coroutines 1.7.1, Coroutines Play Services 1.7.3

## Project Structure

```text
app/src/main/java/com/example/alpvp/
├── MainActivity.kt
├── data/
│   ├── Repository/        # Auth, daily summary, food, friend, and user repositories
│   ├── repository/        # Activity log, dashboard, EMA log, place, preferences, visit log
│   ├── Service/           # Retrofit service definitions (AAR, dashboard, food, location, user)
│   ├── container/         # Dependency injection container
│   ├── dto/               # API request and response models
│   ├── enums/             # Activity recognition enums
│   └── utils/             # AuthInterceptor and TokenManager
├── notification/          # NotificationReceiver, NotificationScheduler, SmartNotificationManager
├── ui/
│   ├── components/        # Dialogs (add food, context detection, EMA prompt), cards, progress indicator
│   ├── model/             # UI state and domain models
│   ├── route/             # AppRouting
│   ├── theme/             # Color, Theme, Type
│   ├── view/              # Food, Friends, Home, Login, Places, Profile, Register, Settings
│   └── viewModel/         # AAR, Auth, Dashboard, Food, Notification, Place ViewModels
└── worker/                # LocationCheckScheduler and LocationCheckWorker
```

## Setup and Run

1. Clone the repository (default branch: `master`):
   ```bash
   git clone https://github.com/E-Fredrik/alpVP.git
   cd alpVP
   ```
2. Open the project in Android Studio. A Gradle wrapper (`gradlew`) is not included in the repository tree, so use Android Studio's Gradle sync or a local Gradle installation.
3. Configure your backend API base URL and Google Maps API key if required by the app source before running. Those configuration values are not documented in the repository manifests.
4. Select an Android emulator or device running API 24 or higher and run the `app` configuration.

## Notes

- Note that the source tree contains both `data/Repository/` and `data/repository/` as well as both `AppContainer.kt` and `appContainer.kt`. On case-insensitive filesystems (macOS, Windows), check for path conflicts after cloning.
- Tests exist under `app/src/androidTest/java/com/example/alpvp/ExampleInstrumentedTest.kt`.
