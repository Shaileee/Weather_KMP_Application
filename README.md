# Weather-KMP 🌤️

![Weather-KMP Logo](composeApp/src/androidMain/ic_launcher-playstore.png) <!-- Replace with your actual logo URL -->

## ✨ Features

- **Cross-Platform Compatibility**: Write once, run on Android and iOS with shared business logic using Kotlin Multiplatform.
- **Real-Time Weather Data**: Fetches up-to-date weather information using the [Open-Meteo API](https://open-meteo.com/) for accurate forecasts.
- **Location-Based Weather**: Automatically detects your current location or allows manual city searches.
- **Detailed Forecasts**: Displays current conditions, hourly, and daily forecasts, including temperature, humidity, wind speed, and more.
- **Modern UI**: Built with **Jetpack Compose** for Android and **SwiftUI** (or equivalent) for iOS, offering a sleek and responsive interface.
- **Offline Support**: Caches recent weather data for offline access.
- **Scalable Architecture**: Follows clean architecture principles with a modular, testable codebase.
- **Customizable Themes**: Supports light and dark modes with dynamic theming.

## 📸 Screenshots

| Android                             | iOS                         | Desktop                             |
|-------------------------------------|-----------------------------|-------------------------------------|
| ![Android](screenshots/android.png) | ![iOs](screenshots/ios.png) | ![Desktop](screenshots/desktop.png) |

## 🛠️ Tech Stack

- **Kotlin Multiplatform (KMP)**: For shared business logic across platforms.
- **Jetpack Compose**: Modern Android UI toolkit for a dynamic and responsive interface.
- **Ktor Client**: Asynchronous HTTP client for API requests.
- **Kotlin Coroutines**: For handling asynchronous operations and data flows.
- **Open-Meteo API**: Free, reliable weather data source with no API key required.
- **Room**: For cross-platform database management and offline caching.
- **Koin**: Dependency injection for modular and testable code.

## 🚀 Getting Started

### Prerequisites

- **Android Studio**: Latest version with Kotlin plugin installed.
- **Xcode**: For iOS development (if targeting iOS).
- **JDK**: Version 17 or higher.
- **Git**: To clone the repository.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md) and ensure your code adheres to the project's style guidelines.

---

Built with ❤️ by [Mammetmyrat](https://github.com/mammetmyrat). Happy coding!
