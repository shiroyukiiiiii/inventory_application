# SIASU: Smart Inventory Application for School Uniforms

A full-stack Flutter web app that helps a school manage uniform inventory and orders. Students sign in, place an order, and pick it up with a QR code. Admins track stock and fulfill orders from a separate admin portal.

**Live demo:** https://siasu-223bb.firebaseapp.com

> Status: course project (2024). School administrators requested the source code for a feasibility study on campus-wide use.

## Screenshots

<!-- Add 2 to 3 screenshots to a /screenshots folder, then link them here. -->
| Student sign-in | Admin inventory | QR pickup |
| --- | --- | --- |
| ![Sign-in](screenshots/sign-in.png) | ![Inventory](screenshots/inventory.png) | ![QR](screenshots/qr.png) |

## Features

- **Google sign-in for students** through Firebase Authentication.
- **Separate admin login and portal** for managing the uniform inventory.
- **Role-based access:** students and admins see different pages.
- **Real-time inventory and order status** stored in Cloud Firestore.
- **QR pickup flow:** each order triggers an automated email with a unique QR code. Admins scan it at pickup to find and fulfill the order, which avoids manual verification errors.

## Tech stack

| Area | Tools |
| --- | --- |
| App | Flutter, Dart |
| Auth | Firebase Authentication (Google sign-in) |
| Database | Cloud Firestore |
| Extras | QR codes, automated email |

## How it works

1. A student signs in with Google and lands on the home page.
2. The student places a uniform order.
3. An email with a unique QR code is sent to the student.
4. At pickup, an admin logs in, scans the QR code, and marks the order as fulfilled.
5. Inventory counts update in real time.

## Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- A Firebase project with **Google sign-in** and **Cloud Firestore** enabled

### Run it locally

```bash
git clone https://github.com/shiroyukiiiiii/inventory_application.git
cd inventory_application
flutter pub get
flutter run -d chrome
```

### Use your own Firebase project

The app reads its Firebase settings in `lib/main.dart`. To run it against your own project:

1. Create a Firebase project and add a **Web app**.
2. Copy its config values into the `FirebaseOptions` block in `lib/main.dart`.
3. In **Authentication**, enable the Google provider and add `localhost` to the authorized domains.
4. In **Firestore**, set security rules so only signed-in users can read data and only admins can write.

## Project structure

```text
lib/
  main.dart                # App entry point, routes, student Google sign-in
  homepage.dart            # Student home page after sign-in
  admin_login_page.dart    # Admin login
  uniform_list_page.dart   # Admin inventory page
```

## Author

Christian Karl M. Cortes
[LinkedIn](https://www.linkedin.com/in/christian-cortes-182343396) | [GitHub](https://github.com/shiroyukiiiiii)
