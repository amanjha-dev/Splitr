# Splitr

A Splitwise-style expense sharing app built with Next.js, Clerk, and Convex.

## Overview

Splitr helps friends and groups track shared expenses, split bills, and settle balances quickly. It uses:

- **Next.js 15** for the frontend
- **Clerk** for authentication
- **Convex** for backend data and real-time queries
- **Tailwind CSS** and **Radix UI** for polished UI components

## Features

- User sign up / sign in flows
- Expense creation and editing
- Group management and shared balances
- Contact lists and member tracking
- Settlement flows for paying owed balances
- Responsive, modern dashboard experience

## Tech stack

- `next`
- `react`
- `convex`
- `@clerk/nextjs`
- `resend`
- `inngest`
- `recharts`
- `tailwindcss`
- `zod`

## Getting started

1. Open the project root:

   ```bash
   cd BIllsplit
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file with the required environment variables:

   ```env
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   NEXT_PUBLIC_CONVEX_URL=your_convex_url
   CLERK_JWT_ISSUER_DOMAIN=your_clerk_jwt_issuer_domain
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open your browser at `http://localhost:3000`.

## Scripts

- `npm run dev` - Start the Next.js development server
- `npm run build` - Build the production app
- `npm run start` - Run the production build
- `npm run lint` - Run ESLint

## Convex backend

The `convex/` directory contains backend functions and schema definitions.

- Use `npx convex dev` during local development if you want to run Convex locally.
- See `convex/README.md` for Convex-specific guidance.

## Notes

- The app is configured to use Clerk for auth and Convex for data storage.
- If you add email or webhook features, confirm the required service credentials and secrets.

## Folder layout

- `app/` - Next.js app routes and pages
- `components/` - Shared UI components
- `convex/` - Convex functions, data model, and generated API code
- `hooks/` - Custom React hooks
- `lib/` - Utility helpers and static data
- `public/` - Static assets and images

## License

This repository currently has no license file.
