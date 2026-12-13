# SPPU Smart Parking System

An Android app prototype, built in 2016 as a university course project, to help commuters at Savitribai Phule Pune University (SPPU) find parking close to the campus department or building they are heading to.

> **Status:** archived student project, kept for reference. It targets Android 6.0 (API 23) and the Android Studio 2.x / Gradle plugin 2.1 toolchain, so it needs a toolchain upgrade to build today.

## What it does

| Screen | Description |
|---|---|
| **Login** | Email and password sign-in, with a progress indicator. Uses a demo check (`admin` / `admin`); there is no backend. |
| **Registration** | Collects name, email, password, address and user role. |
| **Check availability** | Autocomplete search over 18 campus destinations (departments, library, canteens, C-DAC, IUCCA and more) to pick where to park. |

**Planned, not built:** a parking-availability backend, real authentication and stored registrations, and map-based directions to the nearest free spot.

## Tech stack

- Java, Android SDK 23 (min SDK 16)
- AppCompat v7 support library
- Gradle build (Android Gradle plugin 2.1.0)

## Project layout

```
app/src/main/
├── java/com/example/savio/sppusmartparkingsystem/
│   ├── LoginForm.java           # launcher activity
│   ├── RegistrationForm.java
│   └── CheckAvailability.java   # destination search
└── res/layout/                  # one layout per activity
```

## Running it

Open the project in Android Studio. When prompted, let it upgrade the Gradle wrapper and Android Gradle plugin, and replace the `compile` / `testCompile` dependency configurations with `implementation` / `testImplementation`. Then run it on an emulator or device.
