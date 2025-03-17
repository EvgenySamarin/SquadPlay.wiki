# Short description
An Android application to organise game sessions with friends. The core functionality is a voting system combined with a calendar.

# Architecture section
* **MVVM (Model-View-ViewModel)**: Architectural pattern providing separation of concerns between application components.
* **Unidirectional data flow**: To support predictable app behaviour. see more: https://developer.android.com/develop/ui/compose/architecture#udf

## Layers:
Classic layering:
- Data
- Domain + models
- Presentation

# Technologies Used in the Project
## Database
* **Firebase Realtime Database**: Cloud-based NoSQL database for storing simple data.
* **Firebase Firestore Database**: Cloud-based NoSQL database for storing reach user's data (friends, profile etc.).

## Authentication
* **Firebase Authentication**: Service for user authentication using Google accounts.
* **Google Sign-In SDK**: SDK for integrating Google Sign-In authentication.

## Notifications
* **FirebaseCloudMessaging**: was selected for its reliable, cross-platform messaging capabilities, enabling efficient delivery of notifications and data messages to enhance user engagement.
* **NotificationManager**: Standard Android API for displaying notifications.

## Testing
* **JUnit**: Framework for unit testing code.

## Analytics and Monitoring
* **Firebase Crashlytics**: Service for collecting crash and error reports.
* **Firebase Analytics**: For future implementation

## Libraries and Frameworks

* **Android compose**: for UI implementation
* **Koin**: Library for working with dependency injection
* **Kotlin Coroutines/Flow** for rx approach implementation
* **Gradle**: Project build system.
* **Markdown**: Markup language for documentation.
* **Squircle-shape**: Source code of library to support squircle shape. see original repository [squircle-shape](https://github.com/stoyan-vuchev/squircle-shape)
* **Coil-compose**: To load async images, see [coil-compose](https://coil-kt.github.io/coil/compose/)

## Other
* **GitHub Pages** to support deep links for application [GitHub Pages project](https://github.com/EvgenySamarin/EvgenySamarin.github.io)
