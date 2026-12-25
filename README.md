# AMGOI Campus - 3D Campus Navigation System

Interactive 3D campus navigation web application for AMGOI Campus built with **React**, **Vite**, **TypeScript**, **Three.js**, and **Supabase**.

## Features

- **Interactive 3D Campus (`/`):** Three.js entrance scene with smooth camera transitions across **Left Wing**, **Centre Wing**, and **Right Wing**.
- **Global Room Directory:** All room records and images are served from **Supabase** (Postgres + Storage) with **Supabase Realtime** live sync across devices, tabs, and incognito sessions.
- **Protected Admin Portal:**
  - Supabase Auth sign-in supporting username mapping or full email address.
  - Role-based authorization enforced independently in Postgres RLS.
  - Full room CRUD with compressed direct image uploads to the `room-images` Storage bucket.
  - Built-in **Change Admin Password** card backed by Supabase Auth.
- **AI Assistant Shortcut:** Floating button linking to the Campus AI Assistant.

# -> Developed by @peakycodez aka Sairaj Pingale
