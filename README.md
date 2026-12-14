# Angel Tour Guide

**A Flutter and Firebase travel-booking app for Malaysia, built around travellers with disabilities: choose a destination, budget, duration and tour guide, with an in-app voice assistant.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![State](https://img.shields.io/badge/state-GetX-purple)](https://pub.dev/packages/get)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/Angel_Tour_Guide)](https://github.com/Syf-Almjd/Angel_Tour_Guide/commits)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/Angel_Tour_Guide?style=flat)](https://github.com/Syf-Almjd/Angel_Tour_Guide/stargazers)

> **Academic project (2023).** Built as a student project around a Malaysian travel-agency scenario. It is a working prototype of the booking flow, not a production service. The payment screen only displays transfer details and a reference code; no payment is processed in the app.

## What it does

A traveller signs up, states their profile (including the type of disability, if any), and walks through a short wizard to request a trip. The request is stored in Cloud Firestore as an order that an admin account can review.

## Features

- **Onboarding slider** and **email/password authentication** (Firebase Auth).
- **Three-step sign-up flow** that records the user's profile and disability type (blind, deaf, paralysis, intellectual, other, or none) in Firestore.
- **Trip wizard** - pick a destination (seven Malaysian locations such as Kundasang, Kuching, Penang, Langkawi, Miri), a budget (RM100 to RM5000, or open) and a duration (one day to three weeks).
- **Packages A to E** as an alternative to a custom trip, and **tour-guide profiles** to choose from.
- **Payment and receipt step** - generates a reference code, collects receipt contact details and writes the order to the Firestore `Orders` collection.
- **Feedback page** and **admin page** that lists and deletes orders.
- **Voice assistant** via the Alan AI SDK (`alan_voice`), activated from the home screen.

## Screenshots

| | | | |
|---|---|---|---|
| <img src="assets/screenshots/1.png" width="150"> | <img src="assets/screenshots/2.png" width="150"> | <img src="assets/screenshots/3.png" width="150"> | <img src="assets/screenshots/4.png" width="150"> |
| <img src="assets/screenshots/5.png" width="150"> | <img src="assets/screenshots/6.png" width="150"> | <img src="assets/screenshots/7.png" width="150"> | <img src="assets/screenshots/8.png" width="150"> |

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart `>=2.18.4 <3.0.0`) |
| State / navigation | GetX (`get`) controllers |
| Backend | Firebase Auth, Cloud Firestore |
| Voice | Alan AI (`alan_voice`) |
| UI | `google_fonts`, `hexcolor`, `intro_slider`, `percent_indicator` |
| Utilities | `email_validator`, `clipboard`, `url_launcher`, `permission_handler` |

## Architecture

```mermaid
flowchart TD
    A["main.dart<br/>Firebase init + GetMaterialApp"] --> B{"AuthPage<br/>authStateChanges()"}
    B -->|"signed out"| C["IntroSlider"]
    C --> D["Login / Sign-up flow (3 steps)"]
    D -->|"Firebase Auth"| FA[("Auth")]
    D -->|"profile + disability type"| FU[("Firestore: Users")]
    B -->|"signed in"| E["Home"]
    B -->|"admin account"| ADM["Admin: orders list"]
    E --> W["Trip wizard<br/>destination, budget, duration"]
    W --> P["Package / tour guide"]
    P --> PAY["Payment + receipt code"]
    PAY --> FO[("Firestore: Orders")]
    ADM --> FO
    E -.-> V["Alan AI voice assistant"]
```

`mainpageController` (GetX) holds the wizard selections and writes the final order in `postFinishDetails()`.

## Project structure

```text
Angel_Tour_Guide/
├── lib/
│   ├── main.dart
│   ├── api/firebase_options.dart
│   ├── controller/                 # GetX controllers (wizard state, sign-up, flow)
│   ├── components/                 # shared widgets, Alan AI wrapper
│   ├── intro/                      # onboarding slider
│   └── Screens/
│       ├── login/  signup/         # auth and 3-step sign-up flow
│       ├── homepage/
│       └── main_pages/             # destination, budget, duration, package,
│                                   # tour guide, payment, feedback, admin
├── assets/                         # images, GIFs, screenshots
├── android/ ios/ web/ ...          # platform runners
└── pubspec.yaml
```

## Getting started

**Prerequisites:** Flutter SDK (this project targets the Dart 2.18 era, so a recent SDK may need `flutter pub upgrade` and minor migration) and your own Firebase project.

```bash
git clone https://github.com/Syf-Almjd/Angel_Tour_Guide.git
cd Angel_Tour_Guide
flutter pub get
```

**Firebase setup.** The repository currently contains the original project's client configuration (`lib/api/firebase_options.dart`, `GoogleService-Info.plist`). Client config values are public identifiers, but you should **use your own Firebase project** rather than the original one:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --out=lib/api/firebase_options.dart
```

Enable Email/Password sign-in and Firestore, update the project name passed to `Firebase.initializeApp` in `main.dart`, and replace the hard-coded admin user ID in `lib/Screens/login/components/auth_page.dart` with your own. Create your own Alan AI project key for `lib/components/AlanAITalk.dart` if you want the voice assistant.

```bash
flutter run
```

I have not built this project against a current Flutter SDK.

## Status

Student prototype; no further development planned. Destinations, packages and tour-guide profiles are static sample content.

## Author

**Saif Almajd** - full-stack / Flutter engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd)

Released under the [MIT License](LICENSE).
