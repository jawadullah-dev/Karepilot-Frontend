# KarePilot Frontend

Frontend for **KarePilot**, a hospital operations platform — live maps, floor plans, asset tracking and alerts for facility teams.

**Live:** https://karepilot-frontend.vercel.app (sign-in required)

## What's inside

- Operations dashboard
- Alerts and geofencing
- Asset tracking
- Map manager with points of interest
- Analytics
- Organizations, users and roles management
- Settings

## Stack

- Next.js 15 + React 19 + TypeScript
- Tailwind CSS 4
- Redux Toolkit + TanStack Query
- Google Maps (`@react-google-maps/api`) and Konva canvas for floor-plan work
- Formik + Yup, Recharts

## Getting started

```bash
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

> Note: this frontend talks to a separate KarePilot backend API, which is not part of this repository.

## Author

Built by [Jawad Ullah](https://github.com/jawadullah-dev) — full-stack engineer.
Portfolio: https://jawad-ullah.vercel.app
