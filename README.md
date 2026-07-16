# MediSync — Healthcare Application (SDP300)

**MediSync** is a native **Android healthcare application** built with Java — an all-in-one personal health companion combining doctor discovery, appointment booking, lab test browsing, hospital price comparison, personalized health tips, diabetes tracking with charted history, and hydration reminders.

This repository contains the **complete, buildable Android Studio project**.

## Overview

MediSync targets everyday health management for patients. A user registers locally, logs in, and lands on a dashboard that fans out to every feature module.

The app uses a deliberate **hybrid data architecture**: user accounts and health readings stay on-device in SQLite (private and offline-first), while dynamic content — appointments, health tips, hospital pricing — is fetched from **Google Apps Script** web endpoints backed by Google Sheets. This gives a serverless backend that costs nothing to host and lets content be updated without shipping an app release.

### Navigation flow

```
InitialActivity (launcher — onboarding)
       │
       ├──► RegistrationActivity ──┐
       │                            ├──► DashboardActivity (hub)
       └──► LoginActivity ─────────┘            │
                                                ├──► DoctorActivity → DoctorDetails → DoctorFullDetails
                                                ├──► AppointmentActivity
                                                ├──► LabtestActivity
                                                ├──► PriceDetailsActivity
                                                ├──► HealthTipsActivity
                                                ├──► diabeticActivity
                                                └──► WaterReminderActivity
```

## Features

### Authentication
- **Registration** (`RegistrationActivity`) — username, email, and password stored in local SQLite
- **Login** (`LoginActivity`) — credentials validated against the `users` table
- **Onboarding** (`InitialActivity` → `MainActivity`) — splash and intro slider driven by `ViewPagerAdapter`

### Dashboard
`DashboardActivity` — the central hub routing to every feature module.

### Doctor discovery
- `DoctorActivity` — browse doctors by specialization (cardiologists, dentists, and others)
- `DoctorDetailsActivity` → `DoctorFullDetailsActivity` — drill from a summary card into a full profile

### Appointment booking
`AppointmentActivity` — submits booking requests to a **Google Apps Script** endpoint using **Volley** and `HttpURLConnection`.

### Lab tests
`LabtestActivity` with `LabTestAdapter` — a list of available lab tests and their details.

### Hospital price comparison
`PriceDetailsActivity`, backed by the `HospitalPrice` model and `HospitalPriceAdapter` — compare service pricing across hospitals.

### Personalized health tips
`HealthTipsActivity` — collects age, blood pressure, surgery history (spinner), and diabetes status (radio group), posts them to the Apps Script endpoint via **Volley**, and returns tailored recommendations. Uses view animations for transitions.

### Diabetes tracking
`diabeticActivity` — log fasting (`empty_sugar`) and post-meal (`full_sugar`) blood sugar readings against a date. Readings are stored per-user in SQLite and rendered as a **`LineChart`** via **MPAndroidChart**, making trends visible at a glance.

### Water reminder
`WaterReminderActivity` — hydration tracking and reminders.

## Tech stack

- **Language:** Java
- **Platform:** Android — compileSdk 35, minSdk 24, targetSdk 35
- **Build:** Gradle (Kotlin DSL) with a version catalog (`libs.versions.toml`)
- **Local storage:** SQLite via `SQLiteOpenHelper`
- **Networking:** Volley 1.2.1 + `HttpURLConnection`
- **Charts:** MPAndroidChart v3.1.0 (via JitPack)
- **UI:** AppCompat, Material Components, ConstraintLayout, GridLayout, CardView, ViewPager2, EdgeToEdge
- **Backend:** Google Apps Script web endpoints over Google Sheets
- **NDK:** CMake 3.22.1 configured (currently a stub — see notes)
- **Java version:** 11

## Database schema

`Database.java` extends `SQLiteOpenHelper`, managing `medisync.db` (version 1):

```sql
CREATE TABLE users(
    username TEXT PRIMARY KEY,
    email    TEXT,
    password TEXT
);

CREATE TABLE userdiabeticdata(
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    username    TEXT,
    date        TEXT,
    empty_sugar REAL,
    full_sugar  REAL,
    FOREIGN KEY(username) REFERENCES users(username)
);
```

Readings are keyed to their owner by `username`, so each user only sees their own history.

## Project structure

```
sdp300-project/
│
├── app/
│   ├── build.gradle.kts                      # Module build config + dependencies
│   └── src/
│       ├── main/
│       │   ├── java/com/example/medisynchealthcareapplication/
│       │   │   ├── InitialActivity.java          # Launcher / splash
│       │   │   ├── MainActivity.java             # Intro slider host
│       │   │   ├── ViewPagerAdapter.java         # Slider adapter
│       │   │   ├── RegistrationActivity.java     # Sign up
│       │   │   ├── LoginActivity.java            # Sign in
│       │   │   ├── DashboardActivity.java        # Main hub
│       │   │   ├── DoctorActivity.java           # Doctor list
│       │   │   ├── DoctorDetailsActivity.java    # Doctor summary
│       │   │   ├── DoctorFullDetailsActivity.java# Full profile
│       │   │   ├── AppointmentActivity.java      # Booking (Volley → Apps Script)
│       │   │   ├── LabtestActivity.java          # Lab tests
│       │   │   ├── LabTestAdapter.java           # Lab test list adapter
│       │   │   ├── PriceDetailsActivity.java     # Hospital price comparison
│       │   │   ├── HospitalPrice.java            # Price model
│       │   │   ├── HospitalPriceAdapter.java     # Price list adapter
│       │   │   ├── HealthTipsActivity.java       # Personalized tips (Volley)
│       │   │   ├── diabeticActivity.java         # Sugar logging + LineChart
│       │   │   ├── WaterReminderActivity.java    # Hydration reminders
│       │   │   └── Database.java                 # SQLiteOpenHelper
│       │   ├── cpp/                              # CMake native stub
│       │   ├── res/
│       │   │   ├── layout/                       # Activity layouts
│       │   │   ├── values/                       # strings, colors, themes, fonts
│       │   │   ├── drawable/                     # Icons and images
│       │   │   ├── font/                         # Poppins, Aboreto, Autour One, Atomic Age
│       │   │   ├── mipmap-*/                     # Launcher icons
│       │   │   └── xml/                          # Backup + data-extraction rules
│       │   └── AndroidManifest.xml
│       ├── test/                                 # Unit tests
│       └── androidTest/                          # Instrumented tests
│
├── gradle/
│   └── libs.versions.toml                        # Dependency version catalog
├── build.gradle.kts                              # Root build config
├── settings.gradle.kts                           # Repositories + module includes
├── gradle.properties
├── gradlew / gradlew.bat                         # Gradle wrapper
└── README.md
```

## Prerequisites

- **Android Studio** (Ladybug or newer recommended)
- **JDK 11**
- **Android SDK 35**
- **Android NDK + CMake 3.22.1** — required because `build.gradle.kts` declares an `externalNativeBuild` block
- An emulator or physical device running **Android 7.0 (API 24)** or higher

## How to run

### Option A — Android Studio (recommended)

```bash
git clone https://github.com/ayesha099-git/sdp300-project.git
cd sdp300-project
```

1. Open the folder in Android Studio (**File → Open**, select the project root).
2. Let **Gradle sync** finish. The first sync downloads the wrapper, dependencies, and NDK/CMake components — this can take several minutes.
3. If prompted, install any missing SDK, NDK, or CMake components via the SDK Manager.
4. Pick an emulator (API 24+) or connect a device with **USB debugging** enabled.
5. Click **Run ▶** (or `Shift + F10`).

The app launches at `InitialActivity` → register → log in → **Dashboard**.

### Option B — Command line

```bash
./gradlew assembleDebug      # Build the debug APK
./gradlew installDebug       # Build and install on a connected device
./gradlew clean build        # Full clean rebuild
```

On Windows use `gradlew.bat` instead of `./gradlew`.

The APK lands in `app/build/outputs/apk/debug/app-debug.apk`.

### Dependency note

**MPAndroidChart is hosted on JitPack, not Maven Central.** Confirm `settings.gradle.kts` includes it, or the build will fail to resolve the chart library:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

## Permissions

| Permission | Why |
|------------|-----|
| `INTERNET` | Appointment booking, health tips, and hospital price requests to the Apps Script endpoints |

## Backend

Appointment booking and health tips call **Google Apps Script web app endpoints** (deployed `/exec` URLs) that read from and write to a Google Sheet acting as a lightweight backend.

To point the app at your own backend, deploy your own Apps Script web app and replace the `scriptUrl` values in `HealthTipsActivity.java` and `AppointmentActivity.java`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Could not find com.github.PhilJay:MPAndroidChart` | JitPack is missing from `settings.gradle.kts` repositories. |
| `NDK not configured` / CMake errors | Install the NDK and CMake 3.22.1 via SDK Manager — or remove the `externalNativeBuild` blocks from `app/build.gradle.kts`, since the native code is only a stub. |
| Gradle sync fails on first open | Check your internet connection; the wrapper needs to download the Gradle distribution. |
| Multiple app icons appear on the device | Known issue — see below. |
| Appointment / health tips do nothing | The Apps Script deployment may be expired or its access permissions restricted. |

## Known issues & improvements

An honest list of what's worth fixing next:

1. **Every activity has a `MAIN`/`LAUNCHER` intent filter** in `AndroidManifest.xml`, creating 13 separate launcher icons on the device. Only `InitialActivity` should keep the launcher filter; the rest should be plain declarations:
   ```xml
   <activity android:name=".DashboardActivity" android:exported="false" />
   ```

2. **Passwords are stored in plaintext** in the `users` table. Hashing with BCrypt, plus `EncryptedSharedPreferences` for the session, would be the standard fix.

3. **Apps Script URLs are hardcoded** in activity source. Moving them to `res/values/strings.xml` or `local.properties` makes them configurable without a code change.

4. **`onUpgrade()` drops all tables**, wiping user health data on any schema version bump. A proper migration path would preserve it.

5. **The CMake/NDK config is a stub** — `medisynchealthcareapplication.cpp` contains only comments, yet the `externalNativeBuild` blocks still force every developer to install the NDK. Either remove the config or implement the native code.

6. **No input validation** on registration (duplicate usernames, email format, password strength).

7. **`HttpURLConnection` on the main thread** in `AppointmentActivity` risks ANRs on slow connections — it should move fully onto a background executor.

8. **No real tests** beyond the generated `ExampleUnitTest` / `ExampleInstrumentedTest` scaffolds.

## Related repository

A source-only copy of this application exists at [`sanjida-khanom/SDP300-Medisync-Health-Care-Application-`](https://github.com/sanjida-khanom/SDP300-Medisync-Health-Care-Application-). **This repository is the complete, buildable version** — use this one to run the app.

## Contributors

An SDP300 team project developed at **Bangladesh University of Business and Technology (BUBT)**.
