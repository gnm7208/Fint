# Fint — School Management Android App

A native Android school-management app written **100% in Kotlin** with **Jetpack Compose**. Built as the capstone project of the Mobile Internet Technology (MIT) programme at eMobilis Technology Institute, Nairobi.

Fint gives students and staff a single mobile hub for school life: authentication, exam results, contacts, and school information — backed by Firebase.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 2.0 |
| UI | Jetpack Compose (Material 3) |
| Architecture | MVVM — ViewModels + Repository pattern |
| Dependency injection | Hilt (with KSP annotation processing) |
| Navigation | Navigation Compose |
| Backend | Firebase Auth, Cloud Firestore, Realtime Database, Storage, Analytics |
| Local persistence | Room (KSP) |
| Images | Coil |
| Maps | Google Maps Compose |
| Build | Gradle (Kotlin DSL) with version catalogs |

## Features

- Email/password sign-in and registration via Firebase Auth
- Exam results browsing per student
- School contacts directory
- School location via Google Maps
- Offline-friendly local caching with Room

## Project structure

```
app/src/main/java/com/example/fint/
├── MainActivity.kt          # Single-activity Compose entry point
├── MyApplication.kt         # Hilt application class
├── FirebaseModule.kt        # Hilt DI providers for Firebase services
├── UserRepository.kt        # Data access layer
├── model/                   # ViewModels (Auth, Exam, Contact) + data classes
├── navigation/              # Navigation graphs
└── ui/theme/                # Compose Material 3 theme
```

## Getting started

1. Clone the repo and open it in Android Studio (Ladybug or newer).
2. Add your own `app/google-services.json` from a Firebase project with Auth, Firestore, Realtime Database, and Storage enabled.
3. Build and run:

   ```bash
   ./gradlew assembleDebug
   ```

Requires JDK 17 and Android SDK 35. Min SDK is 29 (Android 10).

## Roadmap

- **M-Pesa integration** (Safaricom Daraja API) for school-fee payments
- Push notifications for exam results and announcements
- Role-based dashboards (student / teacher / admin)
- Migration of `applicationId` off the `com.example` namespace for Play Store release

## License

MIT — see [LICENSE](LICENSE) if present, or the repository settings.
