# Feedback Application

An Android app for collecting student feedback on faculty — a ten-question rated survey
backed by Firebase Auth and Firestore.

> **Archived university project (Sep – Nov 2019).** Built during my B.Tech at GLA
> University while I was learning Android and Firebase. It is kept public as a record of
> early work and is no longer maintained. For current work see
> [my portfolio](https://shubham-portfolio-opal.vercel.app).

## What it does

The launch screen splits into two paths:

**Students**
- Sign up and sign in with email and password via Firebase Auth
- Reset a forgotten password through an emailed link
- Fill a feedback form: a subject, ten rated questions
  (**Excellent / Very Good / Good / Poor**) and a free-text comment
- Submissions are written to Cloud Firestore

**Administrators**
- Add faculty members so they become available to rate

## Built with

| | |
| :--- | :--- |
| Language | Java |
| Min / target SDK | 21 / 28 |
| Auth | Firebase Authentication (email/password + password reset) |
| Data | Cloud Firestore, Firebase Realtime Database |
| UI | AndroidX, Material Components, ConstraintLayout, RecyclerView |

## Running it

```bash
git clone https://github.com/shubhjain700/Feedback_Application.git
cd Feedback_Application
./gradlew assembleDebug
```

Or open the folder in Android Studio and run the `app` configuration.

You will need your own Firebase project:

1. Create one in the [Firebase console](https://console.firebase.google.com)
2. Register an Android app with the package name `com.appsquadz.feedback_application`
3. Enable **Email/Password** under Authentication, and create a **Firestore** database
4. Download `google-services.json` into `app/`, replacing the committed one — it points
   at a project that is no longer active

## Honest caveats

This is student work from 2019, warts and all:

- Firestore rules were never written, so the original project ran on default test rules.
  If you deploy this, **lock the rules down first** — an open Firestore is readable and
  writable by anyone with the app config.
- Both `Splash` and `MainActivity` declare a `LAUNCHER` intent filter, so the app installs
  two launcher icons.
- Firestore, the Realtime Database and `ProgressDialog` are all pulled in where one data
  layer and a modern loading state would do.
- There is no validation on the feedback form and no protection against a student
  submitting the same survey repeatedly.
