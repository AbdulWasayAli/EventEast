<div align="center">
  <img src="docs/banner.webp" alt="EventEast — Discover. Organize. Celebrate." width="100%" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Material%203-Design%20System-007E7B?style=for-the-badge&logo=materialdesign&logoColor=white" alt="Material 3" />
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android" />
  <img src="https://img.shields.io/badge/Version-1.0.0-0F172A?style=for-the-badge" alt="Version 1.0.0" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#screenshots"><b>Screenshots</b></a> &nbsp;·&nbsp;
  <a href="#download"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#user-roles"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#tech-stack"><b>Tech Stack</b></a> &nbsp;·&nbsp;
  <a href="#quick-start"><b>Quick Start</b></a>
</p>

---

## Overview

**EventEast** is a complete, role-based event management mobile application built with **Flutter** and **Firebase**. One codebase delivers three tailored experiences across the full event lifecycle:

| 🎟️ Attendee | 🎪 Organizer | 🛡️ Admin |
| :--- | :--- | :--- |
| Discover events, register instantly, get QR passes, navigate venues, download certificates, and share feedback. | Create and manage events, track live registrations, scan QR check-ins, send announcements, and review attendee feedback. | Oversee platform activity, manage users, moderate events and content, approve organizers, and resolve reports. |

<p align="center">
  <a href="https://github.com/AbdulWasayAli/EventEast/releases/latest">
    <img src="https://img.shields.io/badge/Download%20APK-v1.0.0%20%C2%B7%2076%20MB-007E7B?style=for-the-badge&logo=android&logoColor=white" alt="Download EventEast APK" />
  </a>
</p>

---

## Screenshots

<p align="center">
  <img src="docs/screens/banner_01_get_started.webp" width="100%" alt="EventEast — Onboarding, Sign In and Create Account" />
</p>

<p align="center">
  <img src="docs/screens/banner_02_attendee.webp" width="100%" alt="EventEast — Dashboard, Explore Events, Event Details, Venue Map, Feedback and Certificate" />
</p>

<p align="center">
  <img src="docs/screens/banner_03_organize_admin.webp" width="100%" alt="EventEast — Organizer Dashboard, QR Scanner, Admin Dashboard, Manage Users, Manage Events, Approvals and Analytics" />
</p>

<details>
<summary><b>🖼️ View individual screens</b></summary>

### Onboarding

| Discover Events | Instant Registration | Stay Updated | Role-Based Access |
| :---: | :---: | :---: | :---: |
| <img src="docs/screens/onboarding_1.webp" width="185" alt="Onboarding: Discover Events" /> | <img src="docs/screens/onboarding_2.webp" width="185" alt="Onboarding: Instant Registration" /> | <img src="docs/screens/onboarding_3.webp" width="185" alt="Onboarding: Stay Updated" /> | <img src="docs/screens/onboarding_4.webp" width="185" alt="Onboarding: Role-Based Access" /> |

### Authentication

| Sign In | Create Account |
| :---: | :---: |
| <img src="docs/screens/login.webp" width="230" alt="Sign In screen" /> | <img src="docs/screens/register.webp" width="230" alt="Create Account screen" /> |

### Attendee Flow

| Dashboard | Explore Events | Event Details |
| :---: | :---: | :---: |
| <img src="docs/screens/attendee_dashboard.webp" width="230" alt="Attendee Dashboard" /> | <img src="docs/screens/explore_events.webp" width="230" alt="Explore Events" /> | <img src="docs/screens/event_details.webp" width="230" alt="Event Details" /> |

| Venue Map & Route | Leave Feedback | My Certificate |
| :---: | :---: | :---: |
| <img src="docs/screens/event_map.webp" width="230" alt="Venue Map & Route" /> | <img src="docs/screens/feedback.webp" width="230" alt="Leave Feedback" /> | <img src="docs/screens/certificate.webp" width="230" alt="My Certificate" /> |

### Organizer Flow

| Organizer Dashboard | QR Attendance Scanner |
| :---: | :---: |
| <img src="docs/screens/organizer_dashboard.webp" width="230" alt="Organizer Dashboard" /> | <img src="docs/screens/qr_scanner.webp" width="230" alt="QR Attendance Scanner" /> |

### Admin Flow

| Admin Dashboard | Manage Users | Manage Events |
| :---: | :---: | :---: |
| <img src="docs/screens/admin_dashboard.webp" width="230" alt="Admin Dashboard" /> | <img src="docs/screens/manage_users.webp" width="230" alt="Manage Users" /> | <img src="docs/screens/manage_events.webp" width="230" alt="Manage Events" /> |

| Pending Approvals | Analytics & Reports |
| :---: | :---: |
| <img src="docs/screens/approvals.webp" width="230" alt="Pending Approvals" /> | <img src="docs/screens/analytics_reports.webp" width="230" alt="Analytics & Reports" /> |

</details>

---

## Download

Try the latest release of **EventEast** on your Android device:

- **Latest Release:** [Download APK from GitHub Releases](https://github.com/AbdulWasayAli/EventEast/releases/latest)
- **File:** `app-release.apk` (~76 MB)
- **Version:** `v1.0.0`
- **Platform:** Android — enable *"Install from unknown sources"* if prompted

---

## User Roles

### 1. 🎟️ Attendee (General User)
- **Onboarding** — Smooth onboarding screens on first install.
- **Home Dashboard** — Browse upcoming, trending, and nearby events with banners and category filters.
- **Search & Filter** — Filter events by category, date range, location, and keywords.
- **Event Details** — Full event view with description, agenda, pricing, capacity, and organizer info.
- **Interactive Map** — View exact venue location on OpenStreetMap (`flutter_map`).
- **Register & QR Pass** — Instant QR pass generation (`qr_flutter`) stored in Firestore.
- **My Events** — Track registered, upcoming, and past events.
- **Favorites** — Bookmark events to a personal wishlist.
- **Certificate** — Download or preview attendance certificate (PDF via `pdf` & `printing`).
- **Gallery** — Browse event highlight photos uploaded by organizers.
- **Feedback & Rating** — Submit multi-star reviews and comments (`flutter_rating_bar`).
- **Notifications** — Receive push and local alerts for event updates.

### 2. 🎪 Organizer
- **Organizer Dashboard** — Real-time stats for total events, registrations, attendance, and check-ins.
- **Create & Edit Events** — Set title, description, category, date/time, capacity, and banner image.
- **Location Picker** — Drop a pin on the interactive map to set exact GPS coordinates.
- **Participants Roster** — View and search registered attendees and their status.
- **QR Attendance Scanner** — Scan attendee QR passes for real-time check-in (`mobile_scanner`).
- **Broadcast Announcements** — Send instant push notifications to all registered attendees.
- **Gallery Upload** — Upload post-event photos for attendees to browse.
- **Feedback Review** — View attendee ratings and comments on your events.

### 3. 🛡️ Platform Administrator
- **Admin Dashboard** — Platform-wide metrics for users, organizer approvals, and total events.
- **User & Role Management** — View, activate, suspend, or update user permissions.
- **Event Moderation** — Edit or remove events that violate platform guidelines.
- **Organizer Approvals** — Review and approve or reject organizer verification requests.
- **Content Moderation** — Inspect flagged gallery uploads, reviews, or comments.
- **Reports & Escalations** — Resolve user complaints and policy violation reports.

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | Flutter (Material 3) |
| **Backend** | Firebase Authentication, Cloud Firestore, Cloud Storage |
| **Push Notifications** | Firebase Cloud Messaging (FCM) + `flutter_local_notifications` |
| **State Management** | `provider: ^6.1.5+1` |
| **Maps** | `flutter_map: ^7.0.2` (OpenStreetMap) + `latlong2` + `geolocator` |
| **Image Hosting** | Cloudinary via `ImageUploadService` |
| **QR Code** | `qr_flutter` (generation) + `mobile_scanner` (camera scan check-in) |
| **PDF / Certificates** | `pdf: ^3.10.4` + `printing: ^5.11.1` |
| **Google Sign-In** | `google_sign_in: 6.2.1` |
| **Image Picker** | `image_picker: ^1.1.2` + `cached_network_image` |
| **Ratings** | `flutter_rating_bar: ^4.0.1` |
| **Connectivity** | `connectivity_plus: ^6.0.5` |
| **Sharing** | `share_plus: ^13.3.0` |
| **Persistence** | `shared_preferences: ^2.3.2` |
| **Networking** | `http: ^1.6.0` + `googleapis_auth: ^2.3.3` |

---

## Quick Start

### Prerequisites
- **Flutter SDK** `^3.11.4` — verify with `flutter --version`
- **Android Studio / VS Code** with Flutter & Dart plugins
- **Connected device** or emulator/simulator

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/AbdulWasayAli/EventEast.git
cd EventEast

# 2. Install dependencies
flutter pub get

# 3. Verify Firebase config files are present:
#    android/app/google-services.json
#    lib/firebase_options.dart
#    assets/service-account.json

# 4. Check connected devices
flutter devices

# 5. Run the app
flutter run

# 6. Build release APK
flutter build apk --release
```

> **Note:** Cloud features require valid Firebase credentials. Make sure the configuration files point to your own Firebase project (`assets/service-account.json` is not tracked in Git).

---

## Firebase Services

| Service | Purpose |
| :--- | :--- |
| **Firebase Auth** | Email/password login, Google Sign-In, role-based session management |
| **Cloud Firestore** | Events, users, registrations, notifications, feedback, and gallery data |
| **Cloud Storage** | Event banner images and gallery photo uploads |
| **Firebase Cloud Messaging** | Push notifications for event updates and announcements |

---

## Maps

EventEast uses **OpenStreetMap** (free, no billing key required):

- **`LocationPickerScreen`** — Organizers drop a pin to set event GPS coordinates.
- **`EventMapScreen`** — Attendees view the venue on a map and open navigation apps via `url_launcher`.

---

## Screens at a Glance

| Screen | Role | Description |
| :--- | :--- | :--- |
| Splash Screen | All | Animated intro that auto-routes by login state and role |
| Onboarding | Guest | 4-slide first-launch introduction (shown once) |
| Login / Register | Guest | Email + Google Sign-In with role selection |
| Home Dashboard | Attendee | Event feed, banners, and categories |
| Event Details | Attendee | Full event info with map and registration |
| QR Pass | Attendee | Digital QR pass for event check-in |
| My Events | Attendee | Registered and past events tracker |
| Certificate | Attendee | PDF attendance certificate download |
| Organizer Dashboard | Organizer | Analytics for events, registrations, and check-ins |
| Create/Edit Event | Organizer | Full event creation form with map pin |
| QR Scanner | Organizer | Live camera QR scan for attendee check-in |
| Admin Dashboard | Admin | Platform-wide stats and control panel |
| Manage Users | Admin | User role and status management |
| Approvals | Admin | Organizer verification request review |

---

## Project Structure

<details>
<summary><b>📂 View full project structure</b></summary>

```text
EventEast/
├── android/                        # Native Android build configs & manifests
├── docs/
│   ├── banner.webp                 # README hero banner
│   └── screens/                    # Showcase banners & framed phone mockups
├── ios/                            # Native iOS build configs & plists
├── screenshots/                    # Raw app screenshots
├── assets/
│   ├── images/
│   │   └── logo.jpg                # App logo used for launcher icon
│   └── service-account.json        # Firebase admin service account (FCM notifications)
│
├── lib/
│   ├── main.dart                   # App entry point — Firebase init, MultiProvider, MaterialApp
│   ├── firebase_options.dart       # Auto-generated Firebase multi-platform configuration
│   │
│   ├── models/                     # Data models with JSON serialization
│   │   ├── event_model.dart        # Event entity & metadata
│   │   ├── user_model.dart         # User profile & role definitions
│   │   ├── registration_model.dart # Registration records & QR payload
│   │   └── notification_model.dart # In-app & push notification schema
│   │
│   ├── providers/                  # State management (Provider pattern)
│   │   ├── auth_provider.dart      # Auth state, login/logout, role resolution
│   │   ├── event_provider.dart     # Event listings, search, filtering & creation
│   │   ├── admin_provider.dart     # Admin stats, user & approval states
│   │   └── theme_provider.dart     # Dark/Light mode toggle & persistence
│   │
│   ├── screens/
│   │   ├── auth/                   # Authentication & onboarding flow
│   │   │   ├── splash_screen.dart          # Animated splash → role-based routing
│   │   │   ├── onboarding_screen.dart      # First-launch onboarding slides
│   │   │   ├── login_screen.dart           # Email/password & Google Sign-In
│   │   │   └── register_screen.dart        # New account registration with role selection
│   │   │
│   │   ├── attendee/               # Attendee-facing screens
│   │   │   ├── home_dashboard_screen.dart          # Home feed with banners & categories
│   │   │   ├── discover_events_screen.dart         # Full event listing with filters
│   │   │   ├── search_filter_screen.dart           # Advanced search & filtering
│   │   │   ├── event_details_screen.dart           # Event detail view
│   │   │   ├── registration_confirmation_screen.dart # Registration success & QR
│   │   │   ├── qr_pass_screen.dart                 # QR code pass display
│   │   │   ├── my_events_screen.dart               # Registered & past events
│   │   │   ├── favorites_screen.dart               # Bookmarked events
│   │   │   ├── gallery_view_screen.dart            # Event photo gallery
│   │   │   ├── feedback_screen.dart                # Rate & review an event
│   │   │   └── certificate_preview_screen.dart     # Attendance certificate PDF preview
│   │   │
│   │   ├── organizer/              # Organizer-facing screens
│   │   │   ├── organizer_dashboard_screen.dart     # Analytics & stats dashboard
│   │   │   ├── create_edit_event_screen.dart       # Create / edit event form
│   │   │   ├── participants_screen.dart            # Registered attendees list
│   │   │   ├── attendance_scanner_screen.dart      # Live QR scanner for check-in
│   │   │   ├── announcements_screen.dart           # Broadcast push notifications
│   │   │   ├── gallery_upload_screen.dart          # Upload post-event photos
│   │   │   └── organizer_feedback_screen.dart      # View attendee ratings & reviews
│   │   │
│   │   ├── admin/                  # Admin-facing screens
│   │   │   ├── admin_dashboard_screen.dart         # Platform-wide metrics command center
│   │   │   ├── manage_users_screen.dart            # User role & status management
│   │   │   ├── manage_events_screen.dart           # Event moderation panel
│   │   │   ├── approvals_screen.dart               # Organizer approval requests
│   │   │   ├── content_moderation_screen.dart      # Flagged content review
│   │   │   └── reports_screen.dart                 # User complaints & escalations
│   │   │
│   │   ├── common/                 # Shared screens for all roles
│   │   │   ├── profile_screen.dart                 # User profile view & edit
│   │   │   ├── settings_screen.dart                # App settings (theme, account)
│   │   │   └── notifications_screen.dart           # In-app notification history
│   │   │
│   │   ├── shared/                 # Cross-role utility screens
│   │   │   ├── event_map_screen.dart               # OpenStreetMap event venue viewer
│   │   │   └── location_picker_screen.dart         # Interactive pin-drop location picker
│   │   │
│   │   ├── about_us_screen.dart    # About the app & team
│   │   └── contact_us_screen.dart  # Contact form & support info
│   │
│   ├── services/                   # Backend & infrastructure services
│   │   ├── auth_service.dart               # Firebase Auth helper methods
│   │   ├── notification_service.dart       # FCM & local notification setup
│   │   ├── image_upload_service.dart       # Cloudinary image upload handling
│   │   ├── certificate_service.dart        # PDF certificate generation logic
│   │   ├── pdf_report_service.dart         # PDF report generation for organizers
│   │   └── page_transitions.dart           # Custom animated route transitions
│   │
│   ├── theme/
│   │   └── app_theme.dart          # Light & dark theme definitions (Material 3)
│   │
│   └── widgets/
│       ├── premium_ui.dart         # Reusable premium UI components & cards
│       └── network_aware_wrapper.dart  # Connectivity-aware wrapper widget
│
├── pubspec.yaml                    # Project dependencies and asset registry
└── README.md
```

</details>

---

<div align="center">

### 👨‍💻 Developed by Abdul Wasay Ali

[GitHub](https://github.com/AbdulWasayAli) &nbsp;·&nbsp; [EventEast Repository](https://github.com/AbdulWasayAli/EventEast)

<sub>Built with Flutter & Firebase — if you find this project useful, consider giving it a ⭐</sub>

</div>
