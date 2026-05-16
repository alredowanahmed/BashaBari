# 🏠 BashaBari — বাংলাদেশের বাড়ি ভাড়ার প্ল্যাটফর্ম

> Bangladesh's modern house rental platform — connecting landlords and tenants across 64 districts.

[![Next.js](https://img.shields.io/badge/Next.js-16.2.6-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Database-green?logo=supabase)](https://supabase.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)
[![Vercel](https://img.shields.io/badge/Deployed-Vercel-black?logo=vercel)](https://vercel.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ Features

### For Landlords (বাড়িওয়ালা)
- 📸 Upload up to 10 photos + video of the property
- 📍 Pin exact location on interactive map
- 📞 Secure phone number reveal system (anti-spam)
- ✏️ Full listing management dashboard
- 📊 View count analytics per listing

### For Tenants (ভাড়াটিয়া)
- 🗺️ Map-based search — see available properties visually
- 🔍 Advanced filters: area, price, bedrooms, bachelor/family
- ❤️ Save favorite listings
- 💬 Send inquiry to landlord directly
- 📱 Mobile-first, works perfectly on phone

### Platform
- 🔐 Secure auth (Email + Google OAuth)
- 🌐 SEO optimized — Bengali + English keywords
- ⚡ Super fast — Next.js 16 + Turbopack
- 📦 64 districts of Bangladesh covered

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16.2.6 (App Router) |
| Language | TypeScript 5.x |
| Styling | Tailwind CSS v4 + shadcn/ui |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| Storage | Supabase Storage |
| Maps | Mapbox GL JS |
| Deployment | Vercel |
| SEO | Next.js Metadata API + JSON-LD |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 20.9+
- Supabase account
- Mapbox account

### Installation

```bash
# Clone the repo
git clone https://github.com/alredowanahmed/BashaBari.git
cd BashaBari

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
# Fill in your Supabase + Mapbox keys

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 📁 Project Structure

```
app/
├── (auth)/login, register
├── listings/[id]          # Listing detail
├── listings/              # Browse + filter
├── dashboard/             # Landlord tools
└── actions/               # Server Actions
components/
├── ListingCard, MapView, ImageUploader...
lib/supabase/              # DB client
```

---

## 🧩 Templates

This project includes the following templates:

- **Listing Card Template** — Reusable component for displaying property listings
- **Dashboard Template** — Landlord management interface
- **Auth Template** — Login/Registration pages
- **Map View Template** — Interactive map component for property search
- **Image Uploader Template** — Multi-image upload with preview

---

## 🌍 Live Demo

🔗 [bashabari.com](https://bashabari.com) *(coming soon)*

---

## 📸 Screenshots

> *(Add screenshots here after building)*

---

## 📄 License

MIT © 2026 BashaBari
