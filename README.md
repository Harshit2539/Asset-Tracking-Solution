# Asset Tracking Solution

An admin interface for tracking field assets at an electricity distribution company.

> This repository contains the frontend. Screens use sample data and are not connected to an API.

## Screens

- Sign in and password recovery
- Dashboard
- User list, user creation and user changes
- SDO, Lineman, ETG and CES views
- CES audit
- Reports

## Tech stack

React, Vite, Tailwind CSS, React Router, Lucide and React Icons

## Setup

```bash
git clone https://github.com/Harshit2539/Asset-Tracking-Solution.git
cd Asset-Tracking-Solution
npm ci
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
├── components/   Header, sidebar and shared layout
├── layout/       Layout wrapped around the signed-in pages
├── pages/        One file per screen
└── App.jsx       Routes
```
