# Hi, I'm Alexandru Stroia 👋

**Senior Fullstack Engineer — Flutter | Android | iOS | Spring**

I'm a senior full stack engineer, consultant and contractor with 10+ years of experience shipping production apps. I've delivered 20+ applications end to end, from architecture and implementation to App Store / Google Play release and maintenance, across fintech, health, education, social and mobility.

I focus on scalable architecture, real-time features, Bluetooth Low Energy integrations, applied cryptography for authentication, and exceptional user experience.

## 🛠 Skills

### ✔️ Flutter
- Dart, Flutter Web
- BLoC / Cubit, Riverpod, Provider, Redux, Freezed
- Dependency Injection (GetIt)
- Sqflite, Hydrated Bloc
- Flutter Intl plugin

### ✔️ Android
- Kotlin, Java
- Coroutines, RxJava, Retrofit, Jetpack components
- Dependency Injection (Dagger, Koin)
- SQLite, Room

### ✔️ iOS (native)
- Swift, UIKit
- Core Data, Core Bluetooth
- PushKit push notifications
- XCTest

### ✔️ Software Architecture
- Clean Architecture, SOLID principles
- MVVM, MVP
- Details in [How I architect apps](#-how-i-architect-apps)

### ✔️ Backend & APIs
- Firebase (Auth, Firestore, Cloud Functions, FCM)
- REST, GraphQL, OAuth 2.0
- Stripe payments, LiveKit real-time audio/video

### ✔️ Testing & Delivery
- Unit, widget, golden and integration tests (bloc_test, mockito, XCTest)
- GitLab CI/CD, Git (GitHub, GitLab)
- Agile / Scrum

## 🏛 How I architect apps

**Clean Architecture, layered by responsibility**
- **Presentation:** UI plus state holders (BLoC/Cubit or Riverpod in Flutter, ViewModels in Android MVVM, presenters in MVP). Widgets and views stay thin and only render state.
- **Domain:** entities, use cases and repository contracts in pure Dart/Kotlin, with no framework or SDK imports, so business rules are testable in isolation.
- **Data:** repository implementations, remote sources (REST, GraphQL, Firebase) and local sources (Room, Sqflite, Core Data), with DTO-to-entity mapping at the boundary.
- Dependencies point inward only: the domain layer knows nothing about the UI, the network or the database.

**SOLID in practice**
- Single-purpose use cases instead of "god" services or managers.
- Features depend on abstractions, so an API, database or SDK can be swapped without touching business logic.
- Small, focused interfaces per feature rather than one large shared contract.

**State management**
- Unidirectional data flow: events in, immutable states out.
- BLoC/Cubit for explicit, traceable state transitions; Riverpod where compile-safe dependency scoping fits better.
- Immutable models and sealed/union states with Freezed, so loading, success and error cases are handled exhaustively.
- Persisted state (Hydrated Bloc) and local caching for offline-friendly flows.

**Dependency injection**
- GetIt in Flutter, Dagger and Koin in Android.
- Constructor injection throughout, which keeps every class mockable and makes module boundaries explicit.

**Platform and SDK isolation**
- BLE, push notifications (FCM, PushKit), payments (Stripe), calling (LiveKit) and cryptography sit behind interfaces in the data layer, so native and third-party code never leaks into business logic.

**Testing strategy built into the architecture**
- Unit tests for use cases and repositories, bloc_test for state transitions, widget and golden tests for UI, integration tests for critical flows.
- Tests run in CI (GitLab CI/CD) on every merge request.

**Modernising legacy codebases**
- Incremental migration rather than big-bang rewrites: introduce layers and BLoC/Cubit feature by feature, replace deprecated code, and add test coverage first so refactors are safe (the approach used on SKIPR).

**Technical leadership**
- Defining the architectural vision for new products, setting code-review standards, and mentoring developers so the architecture holds as the team grows.

## 🚀 Selected Work

- **Passwordless Authenticator (iOS & Android)** — Flutter app with Clean Architecture and BLoC: push-based passwordless login with biometric confirmation, BLE cross-device login (including offline Windows sign-in), and privacy-preserving cryptography for zero-knowledge credential exchange.
- **Social media app, real-time calling** — In-app video/audio calling with LiveKit and Picture-in-Picture, with FCM (Android) and PushKit (iOS) for low-latency incoming-call notifications.
- **Pison, health & performance analytics** — Interactive charts for mind, body and sleep metrics, with optimised real-time fetching of large datasets.
- **Questo** — Location-based city-games app (GraphQL, Hydrated Bloc, Firebase, SQLite), solo-delivered to both app stores in 5 months.
- **SKIPR** — Re-architected a legacy mobility app: migrated to BLoC/Cubit and added a full unit/golden/integration test suite.
- **Tootor** — Led a Flutter Web product with Cubit state management and Stripe payments.
- **Picnic** — Lead/Senior Flutter Engineer on community features in a GraphQL-backed app.

## 🎓 Education & Certifications

- B.Sc. Software Engineering — Ștefan cel Mare University of Suceava
- Udacity React Developer Nanodegree
- Udacity Android Developer Nanodegree

## 🌎 Availability

Only interested in remote work. Based in Abu Dhabi, UAE.

## 🤝 Let's connect

Want to see how my expertise can help your business? Get in touch:

- 📞 Phone: +971501856599
- 📧 Email: alexandru.stroia95@gmail.com
