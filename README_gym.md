# 🏋️ Systeam Gym

A **gym management desktop app** built with **Flutter**, for tracking members, subscriptions, payments and daily attendance. It works fully **offline** with local storage, has an Arabic interface and a dark theme, and is designed for a large screen (desktop / tablet).

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-Hive-orange)
![State](https://img.shields.io/badge/State-Bloc%20%2B%20Freezed-blueviolet)
![Platform](https://img.shields.io/badge/Platform-Desktop%20%2F%20Tablet-lightgrey)

---

## ✨ Features

### 👥 Members
- Add new members (name, phone, birth date, gender, emergency phone, notes, photo path)
- Members table with sorting built on **PlutoGrid**
- **Search** by name and **filter** by status (all / active / not active)
- Member profile page with personal info and registration date

### 💳 Subscriptions
- Plans: **1 month, 3 months, 6 months, yearly**
- Start and end date for every subscription, with an optional session limit
- Subscription price and the amount paid at sign-up
- **Instalment payments**: add extra payments later, and the remaining balance is calculated automatically
- Renew a subscription from the member profile
- Subscription history table per member
- Active / expired status and cancellation support

### 📅 Attendance
- Check a member in with one action
- Each check-in increases the attendance counter on the member's current subscription
- **Daily login screen** with a date timeline to browse attendance of any day
- Attendance list shows the member name and subscription details together
- Attendance history per member, plus a calendar view on the profile

### 🎨 General
- Sidebar navigation (`sidebarx`) with a dark red/black theme
- Responsive sizing with `flutter_screenutil` (design size 1440 × 900)
- Toast messages for feedback
- Everything saved locally, no internet connection needed

---

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| Framework | Flutter / Dart |
| State management | `flutter_bloc` (Bloc + Cubit) |
| Code generation | `freezed` / `freezed_annotation` |
| Local database | `hive`, `hive_flutter` (custom type adapters) |
| Tables | `pluto_grid` |
| Date & calendar | `table_calendar`, `easy_date_timeline`, `intl` |
| Navigation | `sidebarx` |
| UI helpers | `flutter_screenutil`, `gap`, `fluttertoast` |

---

## 🏗️ Architecture

The project separates **data**, **business logic** and **UI**:

```text
lib/
├── main.dart                         # Hive init, adapters, boxes, ScreenUtil
├── sidebar.dart                      # Main shell with sidebar navigation
│
├── data/
│   ├── models/
│   │   ├── gym_member/               # GymMember + Gender + Hive adapter
│   │   ├── subscription/             # Subscription + SubscriptionPlan + adapter
│   │   ├── attends/                  # Attendance + adapter
│   │   └── attendance_memberName_subscription/   # joined view model
│   ├── presentation/                 # Blocs (events / states / freezed)
│   │   ├── member/
│   │   ├── subscription/
│   │   └── attends/
│   └── core/
│       ├── hive_constant.dart        # Box names
│       └── toast/
│
├── pages/
│   ├── membersScreens/               # Members list, table, search/filter cubit
│   ├── dialog_add/                   # Add member dialog + cubit
│   ├── profile_member/               # Member profile, subscriptions, payments, calendar
│   └── daliyLogin/                   # Daily attendance screen
│
├── shared/                           # Reusable buttons, text fields, containers
└── core/constants/                   # App colours