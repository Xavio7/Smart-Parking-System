# SPPU Smart Parking System

An Android app, built in 2016 as a semester project, that helps commuters at Savitribai Phule Pune University (SPPU) find parking close to the campus department or building they are heading to.

## Features

| Screen | Description |
|---|---|
| **Login** | Email and password sign-in, with a progress indicator. |
| **Registration** | Collects name, email, password, address and user role. |
| **Check availability** | Autocomplete search over 18 campus destinations (departments, library, canteens, C-DAC, IUCCA and more) to pick where to park. |

## Tech stack

- Java, Android SDK 23 (min SDK 16)
- AppCompat v7 support library
- Gradle build

## Project layout

```
app/src/main/
├── java/com/example/savio/sppusmartparkingsystem/
│   ├── LoginForm.java           # launcher activity
│   ├── RegistrationForm.java
│   └── CheckAvailability.java   # destination search
└── res/layout/                  # one layout per activity
```
