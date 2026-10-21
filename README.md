# TRACE – SSG Attendance System

This repository contains the Flutter source for TRACE, a student-organization attendance app with event management, QR scanning, and attendance records.

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-Mobile%20App-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=black)

</div>

## Features

- Role-based user access
- Event creation and management
- QR attendance scanning
- Attendance dashboards and records
- Location verification
- Local storage and data synchronization
- PDF and spreadsheet-related utilities

## Technology Stack

| Category | Technologies |
|---|---|
| Language and framework | Dart, Flutter |
| Backend | Firebase Core, Firebase Authentication, Cloud Firestore, Firebase Storage |
| State management | Provider |
| QR code tools | mobile_scanner, qr_flutter |
| Location | geolocator |
| Local storage | Hive, hive_flutter |
| Charts and reports | fl_chart, pdf, printing, excel |
| File handling and sharing | file_picker, path_provider, share_plus, http, image_picker |
| Utilities | intl, flutter_svg |
| Development tools | Flutter SDK, Android SDK, Android Studio, VS Code, Git, GitHub |

## Run Locally

Requirements: Flutter SDK, Android SDK, Android Studio, and a configured Firebase project.

```powershell
git clone https://github.com/msreaamparo-wq/atttendance.git
cd atttendance
flutter pub get
flutter run
```

Configure the Firebase files and platform settings for your own environment before running the app.

