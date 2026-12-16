An academic project of Fortunato Santiago | USTP BSIT-IT3R6

in partial fulfillment of Mobile Programming

# IsdaOne

**Monitor your ponds. Manage your feeding. Protect your fish.**

IsdaOne is a mobile app for fish farmers. It shows dissolved oxygen (DO) in each pond, manages feeding schedules, and raises alerts about water quality and equipment problems. The name comes from *isda*, the Filipino word for fish.

This is a **student prototype**. The app, database, and login work. The sensors, feeder, and aerator are not connected yet, so readings and feeding are **simulated and labeled as such**.

## Features

- Sign up with email confirmation, log in, and reset a forgotten password with an emailed code
- Farm setup for new users, with each farmer seeing only their own data
- **Home:** farm status, a large DO reading, temperature, aerator state, and active alerts
- **Ponds:** add and edit ponds, with per-pond DO warning and critical levels
- **Feeding:** schedules, "Feed now" with confirmation, and feeding history
- **Alerts:** filter by severity and mark alerts resolved
- **Profile:** edit details, change password, log out, and delete the account

## Safety rules

- A missing or stale (over 5 minutes) sensor reading is never shown as normal
- Feeding is paused for a pond whose oxygen is critical
- A feeding is never shown as successful without confirmation. With no feeder connected, it is recorded as "Simulated"

## Tech stack

React Native (Expo), Zustand for shared state, and Supabase (Postgres, Auth, Row Level Security)

## Getting started

1. Install [Node.js](https://nodejs.org) 18 or newer and the Expo Go app on your phone.
2. Download or clone this repository, open a terminal in the project folder, and run `npm install`.
3. Copy `.env.example` to `.env` and add your Supabase values (Project Settings, then API Keys):
   ```
   EXPO_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=your-publishable-key
   ```
4. In the Supabase SQL Editor, run these files from the `supabase/` folder in order: `schema.sql`, `onboarding.sql`, then `delete-account.sql`.
5. In Supabase, go to Authentication, then Email Templates. In both "Confirm signup" and "Reset password", add `{{ .Token }}` to the email body so the code shows.
6. Run `npx expo start -c` and scan the QR code with Expo Go. Your phone and computer must be on the same Wi-Fi.

Without Supabase keys, the app runs on sample data and skips login. Free Supabase projects pause after about a week of inactivity, so resume the project from its dashboard if the app can't connect.

## Limitations and roadmap

Sensors, feeder, and aerator are simulated. Planned next: connect a real DO sensor (ESP32), run aerator control locally on the device, and connect a real feeder.

Built for Mobile Programming (IT 313).
