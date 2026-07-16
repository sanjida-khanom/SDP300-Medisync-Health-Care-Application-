# MediSync — Healthcare Application (Android)

**MediSync** is a native **Android healthcare application** built with Java, designed as an all-in-one personal health companion. It brings doctor discovery, appointment booking, lab test browsing, diabetes tracking with charted history, and hydration reminders into a single app, backed by a local SQLite database and a Google Apps Script cloud endpoint.

Built as an SDP300 software development project.

## Overview

MediSync targets everyday health management for patients rather than clinical use by providers. A user registers locally, logs in, and lands on a dashboard that fans out to the app's feature modules. Health data (diabetes readings) is persisted locally in SQLite and visualised as a trend line, while appointment booking and health-tip recommendations call out to a Google Apps Script web endpoint over HTTP.

## Features

### Authentication
- **Registration** (`RegistrationActivity`) — username, email, and password stored in local SQLite
- **Login** (`LoginActivity`) — validates credentials against the `users` table
- **Onboarding** (`InitialActivity`, `MainActivity`) — intro/splash screens with a `ViewPagerAdapter`-driven slider

### Dashboard
`DashboardActivity` is the central hub, routing to every feature module.

### Doctor discovery
- `DoctorActivity` — browse doctors by specialization (cardiologists, dentists, and more)
- `DoctorDetailsActivity` → `DoctorFullDetailsActivity` — drill down from a summary card to a full profile

### Appointments
`AppointmentActivity` — book an appointment, submitting the request to a **Google Apps Script** endpoint using **Volley** and `HttpURLConnection`.

### Lab tests
`LabtestActivity` — browse available lab tests and their details.

### Diabetes tracking
`diabeticActivity` — log fasting (`empty_sugar`) and post-meal (`full_sugar`) blood sugar readings with a date. Readings are stored per-user in SQLite and rendered as a **line chart** using **MPAndroidChart**, so trends over time are visible at a glance.

### Water reminder
`WaterReminderActivity` — hydration tracking and reminders.

## Tech stack

- **Language:** Java
- **Platform:** Android (minSdk 24, targetSdk 35)
- **Local storage:** SQLite via `SQLiteOpenHelper`
- **Networking:** Volley + `HttpURLConnection`
- **Charts:** MPAndroidChart v3.1.0
- **UI:** AppCompat, Material Components, ConstraintLayout, GridLayout, CardView, ViewPager2
- **Backend:** Google Apps Script web endpoint
- **Fonts:** Poppins, Aboreto, Autour One, Atomic Age (downloadable fonts)

## Database schema

`Database.java` extends `SQLiteOpenHelper`, managing `medisync.db` (version 1) with two tables:

```sql
CREATE TABLE users(
    username TEXT PRIMARY KEY,
    email    TEXT,
    password TEXT
);

CREATE TABLE userdiabeticdata(
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    username     TEXT,
    date         TEXT,
    empty_sugar  REAL,
    full_sugar   REAL,
    FOREIGN KEY(username) REFERENCES users(username)
);
```

Diabetes readings are linked to their owner by `username` as a foreign key, so each user only sees their own history.

## Project structure

```
MediSync/
│
└── src/
    ├── main/
    │   ├── java/com/example/medisynchealthcareapplication/
    │   │   ├── InitialActivity.java          # Launcher / onboarding
    │   │   ├── MainActivity.java             # Intro slider host
    │   │   ├── ViewPagerAdapter.java         # Slider adapter
    │   │   ├── RegistrationActivity.java     # Sign up
    │   │   ├── LoginActivity.java            # Sign in
    │   │   ├── DashboardActivity.java        # Main hub
    │   │   ├── DoctorActivity.java           # Doctor list
    │   │   ├── DoctorDetailsActivity.java    # Doctor summary
    │   │   ├── DoctorFullDetailsActivity.java# Full doctor profile
    │   │   ├── AppointmentActivity.java      # Booking (Volley → Apps Script)
    │   │   ├── LabtestActivity.java          # Lab tests
    │   │   ├── diabeticActivity.java         # Sugar logging + MPAndroidChart
    │   │   ├── WaterReminderActivity.java    # Hydration reminders
    │   │   └── Database.java                 # SQLiteOpenHelper
    │   ├── res/
    │   │   ├── layout/                       # All activity layouts
    │   │   ├── values/                       # strings, colors, themes, fonts
    │   │   ├── drawable/                     # Icons and images
    │   │   ├── font/                         # Poppins, Aboreto, Autour One, Atomic Age
    │   │   ├── mipmap-*/                     # Launcher icons
    │   │   └── xml/                          # Backup and data-extraction rules
    │   └── AndroidManifest.xml
    ├── test/                                 # Unit tests
    └── androidTest/                          # Instrumented tests
```

## Prerequisites

- **Android Studio** (Ladybug or newer recommended)
- **JDK 11**
- **Android SDK 35** (compileSdk 35, minSdk 24)
- An Android emulator or a physical device running **Android 7.0 (API 24)** or higher

## ⚠️ Important: this repository contains source files only

This repo holds the `src/` folder but **not the Gradle build files** (`build.gradle.kts`, `settings.gradle.kts`, `gradle/`, `gradlew`), so it cannot be opened and built directly as an Android Studio project.

**The complete, buildable version of this project — including all Gradle files — is available here:**
👉 **https://github.com/ayesha099-git/sdp300-project**

### To run this code, choose one of the following:

**Option A — use the complete repository (recommended)**

```bash
git clone https://github.com/ayesha099-git/sdp300-project.git
cd sdp300-project
```
Then open the folder in Android Studio and run.

**Option B — reconstruct the project around this source**

1. In Android Studio: **File → New → New Project → Empty Views Activity**
2. Set **Package name** to `com.example.medisynchealthcareapplication` and **Language** to **Java** (the package name must match exactly, or every import will break)
3. Set **Minimum SDK** to **API 24**
4. Once the project is created, replace the generated `app/src/` folder with the `src/` folder from this repository
5. Add the required dependencies to `app/build.gradle.kts`:

   ```kotlin
   dependencies {
       implementation(libs.appcompat)
       implementation(libs.material)
       implementation(libs.activity)
       implementation(libs.constraintlayout)
       implementation(libs.gridlayout)
       implementation("com.github.PhilJay:MPAndroidChart:v3.1.0")
       implementation("com.android.volley:volley:1.2.1")
       testImplementation(libs.junit)
       androidTestImplementation(libs.ext.junit)
       androidTestImplementation(libs.espresso.core)
   }
   ```

6. Add JitPack to your repositories in `settings.gradle.kts` — **MPAndroidChart will not resolve without it**:

   ```kotlin
   dependencyResolutionManagement {
       repositories {
           google()
           mavenCentral()
           maven { url = uri("https://jitpack.io") }
       }
   }
   ```

7. **Sync Gradle**, then **Run ▶**.

## How to run (once the project is set up)

1. Open the project in Android Studio and let Gradle sync finish.
2. Select an emulator (API 24+) or connect a physical device with USB debugging enabled.
3. Click **Run ▶** (or press `Shift + F10`).
4. The app launches at `InitialActivity` → register a new account → log in → **Dashboard**.

### Build from the command line

```bash
./gradlew assembleDebug                    # Build the APK
./gradlew installDebug                     # Build and install on a connected device
```
The APK is output to `app/build/outputs/apk/debug/app-debug.apk`.

## Permissions

Declared in `AndroidManifest.xml`:

| Permission | Why |
|------------|-----|
| `INTERNET` | Appointment booking and health-tip requests to the Google Apps Script endpoint |

## Known issues & improvements

Worth addressing if this project is developed further:

1. **Every activity is declared with `MAIN`/`LAUNCHER` intent filters** in the manifest. This creates a separate launcher icon for each screen. Only `InitialActivity` should have the launcher filter — the rest should just be plain `<activity>` entries.

2. **Passwords are stored in plaintext** in the `users` table. Hashing with **BCrypt** (or Android's `EncryptedSharedPreferences` for the session) would be the standard fix.

3. **The Apps Script endpoint URL is hardcoded** in the activity source. Moving it into `res/values/strings.xml` or `local.properties` would make it configurable.

4. **`onUpgrade()` drops all tables**, wiping user data on any schema version bump. A migration path would preserve it.

5. **No input validation** on registration (duplicate usernames, email format, password strength).

6. **Networking on the main thread** — `HttpURLConnection` in `AppointmentActivity` should move fully to a background executor to avoid ANRs on slow connections.

## Tech notes

- The app deliberately uses **SQLite for health data** (private, offline-first) and **Apps Script for appointments** (needs to reach the clinic side) — a hybrid local/cloud split.
- **MPAndroidChart** is pulled from **JitPack**, not Maven Central, which is why the JitPack repository entry above is mandatory.
