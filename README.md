# Domjan

Cross-platform Flutter app for bus drivers. Drivers sign in with their email address and see the schedule of assignments: who drives which vehicle, when, and for which assignment. The app's interface is in Polish.

## Features

- Account registration and sign-in with Firebase Authentication, email verification and password reset
- Linking an account to a driver profile with a personal driver code
- "Remember me" sign-in
- Calendar of assignments for a driver or vehicle chosen from the side menu, with colour-coded entries and start and end times
- List of drivers with their assigned vehicles
- List of vehicles with registration numbers, regions and the responsible driver
- Detail views of each driver and vehicle

## Tech stack

Flutter, Dart, Firebase (Authentication, Core, Analytics), MySQL/MariaDB (`mysql_client`), Riverpod, `table_calendar`.

## Requirements

- [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart 3.0.5 or newer
- A Firebase project with **Email/Password** sign-in enabled
- A MySQL or MariaDB database reachable from the device

## Setup

```bash
git clone https://github.com/xnrado/domjan.git
cd domjan
flutter pub get
```

### Firebase

Connect the app to your Firebase project with the [FlutterFire CLI](https://firebase.google.com/docs/flutter/setup). This regenerates `lib/firebase_options.dart`:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

### Database

Create a `.env` file in the project root:

```env
HOST=127.0.0.1
USER=domjan
PASSWORD=password
DB=domjan
```

The app connects on port 3306 and uses three tables:

| Table | Columns used |
| --- | --- |
| `drivers` | `driver_id`, `driver_name`, `driver_surname`, `driver_code`, `driver_mail` |
| `buses` | `bus_id`, `bus_name`, `bus_region`, `bus_plate`, `bus_owner` (driver ID) |
| `assignments` | `assignment_id`, `driver_id`, `bus_id`, `assignment_name`, `assignment_datetime`, `assignment_end_datetime`, `assignment_color` |

To link an account, a driver signs in and enters the `driver_code` from their row in `drivers`. The app then saves their email address in `driver_mail`.

## Running

```bash
flutter run
```

Build for a specific platform, for example:

```bash
flutter build apk        # Android
flutter build windows    # Windows
flutter build web        # Web
```

## Project structure

```
lib/
├── main.dart            app start, Firebase and database initialisation
├── globals.dart         shared database connection and preferences
├── palette.dart         colours
└── views/
    ├── classes.dart     data models and database queries
    ├── login/           sign-in, driver code, password reset
    └── home/            schedule, calendar, drivers, vehicles
```

## License

[GPL-3.0](LICENSE)
