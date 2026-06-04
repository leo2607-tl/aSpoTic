# aSpoTic

ASpoTic is a web-based administration platform built with Next.js and TypeScript for managing sports events, users, and revenue data. The application connects to MongoDB through Mongoose and uses NextAuth for authentication with both credentials and GitHub accounts.

## Overview

The project is designed as the administrative side of a sports event platform, providing tools for managing event categories, tracking business performance, and monitoring registered users. It combines operational workflows, analytics, and authentication into one dashboard-oriented web application.

## Features

- Admin landing page with video-based visual presentation.
- Event management for Pickleball, Tennis, and Marathon.
- Create, update, and delete event records through internal API routes.
- Revenue dashboard with bar, doughnut, and line charts.
- User listing and management overview.
- Authentication with credentials and GitHub through NextAuth.
- Multilingual support.
- Tailwind CSS-based interface with reusable UI components.

## Tech Stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- NextAuth
- MongoDB
- Mongoose
- Chart.js
- react-chartjs-2
- Sonner
- bcryptjs
- i18next
- Radix UI

## Project Structure

```text
src/
├── app/
│   ├── layout.tsx                      # Global layout, metadata, and fonts
│   ├── page.tsx                        # Admin landing page
│   ├── events/page.tsx                 # Event management dashboard
│   ├── buys/page.tsx                   # Revenue dashboard and charts
│   ├── users/page.tsx                  # User management page
│   └── api/
│       ├── auth/[...nextauth]/         # Authentication routes
│       ├── pickleball/                 # Pickleball APIs
│       ├── tennis/                     # Tennis APIs
│       ├── marathon/                   # Marathon APIs
│       ├── buy/                        # Revenue and purchase APIs
│       └── user/                       # User data APIs
├── lib/
│   └── mongodb.ts                      # MongoDB connection via Mongoose
├── models/                             # Data models
└── components/                         # Reusable UI components
```

## Environment Variables

Create a `.env` file in the project root with the following variables:

```bash
MONGO=<mongodb_connection_string>
NEXTAUTH_SECRET=<random_secret_key>
GITHUB_ID=<github_oauth_client_id>
GITHUB_SECRET=<github_oauth_client_secret>
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

### 3. Build for production

```bash
npm run build
```

### 4. Start the production server

```bash
npm run start
```

## Notes

- The application requires a valid MongoDB connection through the `MONGO` environment variable.
- NextAuth requires `NEXTAUTH_SECRET` to be configured correctly.
- Authentication supports both GitHub and credentials-based sign-in.
- Internal APIs are exposed through `/api/pickleball`, `/api/tennis`, `/api/marathon`, `/api/buy`, and `/api/user`.

## Future Improvements

- Add clearer role-based admin authorization.
- Add user creation and deletion workflows.
- Add pagination and search for events and users.
- Improve input validation on both client and server sides.
- Complete dark and light theme support.

## Goal

ASpoTic is designed to provide a centralized administration experience for managing sports events, monitoring revenue performance, and overseeing user activity through a modern web dashboard.
