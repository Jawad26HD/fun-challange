I’m checking the repository structure and any existing setup files before writing the README.I found a small Expo/React Native app rather than just an empty challenge repository. I’m reading the app structure and configuration now so the README matches what is actually implementable.I’m tracing the app structure and integration setup so the README documents the real features, commands, and configuration rather than only repeating the title.## What this is

**Student Hub** is an Expo/React Native student planner for organizing academic schedules, courses, degree progress, reminders, and university account information. It supports English and Arabic, mobile and web layouts, demo/live modes, and optional Microsoft Outlook synchronization.

### Stack

- **Language:** TypeScript
- **Framework / runtime:** Expo 58, React 19, React Native 0.88
- **Backend:** Supabase and Deno Edge Functions
- **Notable libraries:** `@supabase/supabase-js`, React Native Async Storage, Expo Notifications, Expo Secure Store
- **Testing:** TypeScript test runner and Playwright

## Features

- Today dashboard with classes, exams, and upcoming deadlines
- Academic event planner
- Course management
- Degree and study-course tracking
- English and Arabic interface with RTL support
- Light and dark themes
- Push reminders and home-screen widgets
- Demo data and Yarmouk University email authentication
- Microsoft Outlook calendar synchronization
- Responsive mobile, tablet, and desktop layouts

## How it's organized

```text
App.tsx                 Main application and navigation
index.ts                Expo entry point
src/
  components/           Reusable UI components and forms
  data/                 Demo data and seed content
  lib/                  Authentication, planner, i18n, and integrations
  screens/              Today, Planner, Courses, Degree, Updates, Settings
  state/                Central application provider and state
  types.ts              Shared application types
  widgets/              Native home-screen widget layouts
supabase/
  migrations/           Database schema and worker migrations
  functions/            Outlook connect, sync, status, and worker functions
tests/                  Unit and Playwright browser tests
```

## Getting started

### Prerequisites

- Node.js
- npm
- Expo CLI or `npx expo`

### Installation

```bash
git clone https://github.com/Jawad26HD/fun-challange.git
cd fun-challange
npm install
cp .env.example .env
npm run web
```

For a native development session:

```bash
npm run android
# or
npm run ios
```

## Environment variables

Configure `.env` using `.env.example`:

```text
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
EXPO_PUBLIC_UNIVERSITY_EMAIL_DOMAIN=
EXPO_PUBLIC_AUTH_REDIRECT_URL=
```

Supabase and Outlook credentials are managed separately in `supabase/.env.example` when deploying the backend.

## Scripts

```bash
npm run web          # Start the web app
npm run android      # Start on Android
npm run ios          # Start on iOS
npm run typecheck    # Run TypeScript validation
npm test             # Run unit tests
npm run export:web   # Export the web application
npm run export:native
```

## Supabase setup

```bash
supabase db push
supabase functions deploy outlook-connect
supabase functions deploy outlook-disconnect
supabase functions deploy outlook-status
supabase functions deploy outlook-sync
supabase functions deploy outlook-worker
```

Run these only after configuring the Supabase project and required secrets.

## Testing

The test suite covers authentication callbacks, planner behavior, Outlook parsing, pagination, security, encryption, database behavior, workers, and browser UI flows.

```bash
npm test
npx playwright test
```

## Outlook integration

The Outlook integration includes:

- Microsoft OAuth connection and disconnection
- Secure token handling
- Event synchronization
- Pagination and duplicate prevention
- Conservative exam-update handling
- Scheduled and manual worker execution
- Automatic cleanup of outdated events

Live Outlook and Supabase services can remain unconfigured while the app is used in demo mode.

## Project status

This is an experimental student-planner prototype developed for Yarmouk Challenge, Fun-Day, and Alibaba Day. The repository currently has no license declared.
