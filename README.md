HealthLap – Crowdsourced Public Health App
=========================================

An open, community-driven Flutter app that helps people report, view, and act on local public‑health information. HealthLap empowers communities to log health incidents, visualize trends on a map, receive alerts, and collaborate with local organizations in real time.

Badges
------

![Flutter](https://img.shields.io/badge/Flutter-3.x-blue)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-green)

Table of contents
-----------------

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environments](#environments)
- [Builds](#builds)
- [Quality](#quality)
- [Contributing](#contributing)
- [Security](#security)
- [Roadmap](#roadmap)
- [License](#license)
- [Contact](#contact)

Overview
--------

HealthLap is a crowdsourced public‑health platform where anyone can:

- Report incidents (e.g., symptoms, hazards, outbreaks)
- View a live map and trends of recent reports
- Get location‑based alerts and guidance
- Share resources and coordinate with organizations

This project focuses on privacy, transparency, and usefulness for communities with limited resources.

Features
--------

- Geotagged incident reporting with media attachments
- Real‑time feed and map of community reports
- Location‑based push notifications and alerts
- Anonymous mode and privacy controls
- Localization/i18n ready
- Offline‑first submission queue with background sync
- Admin/moderation tools (role‑based access)

Screenshots
-----------

Add screenshots to `assets/screenshots/` and reference below.

| Home | Map | Report | Alerts |
| --- | --- | --- | --- |
| ![Home](assets/screenshots/home.png) | ![Map](assets/screenshots/map.png) | ![Report](assets/screenshots/report.png) | ![Alerts](assets/screenshots/alerts.png) |

Architecture
------------

- Flutter app with clean feature modules
- State management: Riverpod/Provider (pluggable)
- Data layer: Repository pattern over REST/GraphQL (pluggable)
- Storage: Local cache for offline queue
- CI/CD: Configurable for Firebase/App Store/Play Store

Tech stack
----------

- Flutter 3.x, Dart 3.x
- Android, iOS, Web, Windows/macOS/Linux (Flutter desktop)
- Recommended services (optional):
  - Firebase (Auth, Firestore, FCM)
  - Map provider (Mapbox/Google Maps/OpenStreetMap)

Getting started
---------------

Prerequisites

- Flutter SDK installed and on PATH (`flutter --version`)
- Java 17+ for Android builds
- Xcode 15+ for iOS (on macOS)
- Chrome for Web builds (optional)

Install

1. Clone the repo
   
       git clone https://github.com/dinuwa2500/HealthLab.git
       cd healthlap

2. Fetch dependencies
   
       flutter pub get

Run

- Android
  
      flutter run -d android

- iOS (on macOS)
  
      flutter run -d ios

- Web
  
      flutter run -d chrome

- Windows/macOS/Linux
  
      flutter run -d windows   # or macos/linux

Environments
------------

Use Dart defines for environment configuration. Example:

    flutter run -d android \
      --dart-define=API_BASE_URL=https://api.healthlap.org \
      --dart-define=SENTRY_DSN=YOUR_DSN

Create a `.env.example` in the repo root (optional) to document required keys.

Builds
------

- Android APK (debug)
  
      flutter build apk --debug

- Android AppBundle (release)
  
      flutter build appbundle --release

- iOS (release, on macOS)
  
      flutter build ios --release

- Web (release)
  
      flutter build web --release

Quality
-------

- Format
  
      flutter format .

- Lint
  
      flutter analyze

- Test
  
      flutter test

Contributing
------------

We welcome contributions! Please:

1. Open an issue describing the change
2. Fork and create a feature branch
3. Write tests where applicable
4. Submit a PR linking the issue

For larger proposals, add an RFC in `docs/rfcs/`.

Security
--------

If you discover a vulnerability, please email the maintainers (see Contact) and avoid filing public issues until a fix is available.

Roadmap
-------

- MVP: Incident reporting, feed, map, alerts
- v1: Moderation tools, basic analytics, multilingual support
- v2: Advanced analytics, org dashboards, resource directory

License
-------

This project is licensed under the MIT License. See `LICENSE` (or add one) for details.

Contact
-------

- Project: HealthLap
- Maintainers: Add your names/emails here
- Issues: Use GitHub Issues


