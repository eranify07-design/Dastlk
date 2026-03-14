# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains Dastak Mobile — a full-featured Android billing app built with Expo React Native and Firebase.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5 (shared backend)
- **Mobile**: Expo SDK 54 + Expo Router (file-based routing)
- **Database**: Firebase Firestore (real-time)
- **Auth**: Firebase Authentication
- **Storage**: Firebase Storage (product photos)

## Dastak Mobile App

Located at `artifacts/dastak-mobile/`

### Features
- Splash screen with animations
- Login/Signup with Firebase Auth
- Home screen with shop management (max 2 shops)
- Shop Dashboard with 6 menu options
- Add Product (with photo upload to Firebase Storage)
- My Products (with stock badges)
- Generate Bill (cart system, stock auto-decrease)
- Sales Analyzer (daily/monthly/yearly charts)
- Profit Analyzer (daily/monthly/yearly charts)
- Most Selling Products (ranking)
- Settings (Dark/Light mode toggle)
- Contact Us (Email + WhatsApp with auto message)
- Credits page
- About Developer page

### Firebase Collections
- `users` — user profiles
- `shops` — shops per user (max 2)
- `products` — products per shop
- `sales` — transactions per shop

### Color Palette
- Primary: #FF6B35 (orange)
- Accent: #2EC4B6 (teal)
- Dark background: #0D0D0D
- Light background: #F8F9FA

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server
│   ├── dastak-mobile/      # Expo mobile app
│   └── mockup-sandbox/     # UI prototyping
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas
│   └── db/                 # Drizzle ORM schema
└── scripts/
```

## Firebase Config

Project ID: `dev-aaryan-s-billing-app`
App ID: `1:7646596283:android:d74d56eaa3b663c2c1ed9e`
API Key: `AIzaSyCcB8A3Z3jOguXzGWBxhBtGx_2_njxACP8`
