# Android Flight Booking App

A native Android flight-booking application built with **Kotlin**. The app demonstrates a complete booking flow, from account registration and flight search to seat selection, baggage selection, payment screens, and booking management.

## Features

- User registration, login, and email verification screens
- Search flights between Turkish cities
- Browse available flights and view flight details
- Select seats and baggage options
- Complete the booking flow through a payment screen
- View bookings and manage the user profile
- SQLite-based local data persistence
- Email notification flows for verification and booking-related events (requires valid SMTP configuration)

## Tech stack

- **Language:** Kotlin 1.9.22
- **Android:** Android Gradle Plugin 8.2.2
- **Build:** Gradle 8.4
- **UI:** XML layouts, ViewBinding, Material Components
- **Local database:** SQLite
- **Minimum SDK:** 24
- **Target SDK:** 34

## Application flow

1. Register or sign in
2. Verify the email address
3. Search for a flight
4. Choose a flight from the results
5. Select a seat
6. Choose baggage options
7. Continue to the payment screen
8. Review bookings and profile information

## Project structure

```text
app/
  src/main/
    java/com/berat/ucakbileti/
      adapter/       RecyclerView adapters
      data/          Flight data, session, and email helpers
      db/            SQLite database helper
      model/         Flight, booking, seat, and user models
      *Activity.kt   Application screens
    res/
      layout/        XML screen layouts
      drawable/      Icons and drawable resources
      values/        Colors, strings, and themes
gradle/
  wrapper/           Gradle wrapper configuration
```

## Important implementation notes

- Flight listings currently use sample/static data from the app's local repository. A live airline or flight-search API is not configured.
- The payment screen is part of the application flow; this repository does not represent a verified integration with a real payment provider.
- Email delivery requires a properly configured SMTP account. Do not commit real email passwords, app passwords, or other credentials.
- SQLite stores application data locally on the device.

## Getting started

1. Open the project in Android Studio.
2. Allow Android Studio to sync the Gradle project.
3. Configure any required local SDK settings in your own environment.
4. Build and run the app on an Android emulator or a physical device (Android 7.0 / API 24 or newer).

> The repository currently includes the Gradle wrapper properties file. If your Android Studio setup requires the wrapper scripts or wrapper JAR, generate them with the Gradle wrapper task in a compatible Gradle installation.

## Security

Keep machine-specific files such as `local.properties`, IDE settings, build outputs, and private credentials out of version control. Configure email credentials through a secure local configuration rather than hardcoding them in source code.

## Author

**Anıl Pehlivan**

[GitHub](https://github.com/Anilpeh22)
