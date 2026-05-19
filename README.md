# 🏠 BashaBari — বাংলাদেশের বাড়ি ভাড়ার প্ল্যাটফর্ম

> Bangladesh's modern house rental platform — connecting landlords and tenants across 64 districts.

[![React](https://img.shields.io/badge/React-18.x-61dafb?logo=react)](https://reactjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Database-green?logo=supabase)](https://supabase.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Build-Vite-646cff?logo=vite)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ Features

### For Landlords (বাড়িওয়ালা)
- 📸 Upload up to 10 photos of the property
- 📍 Pin exact location on interactive map
- 📞 Direct contact system
- ✏️ Full listing management dashboard
- 📊 View count analytics per listing

### For Tenants (ভাড়াটিয়া)
- 🗺️ Map-based search — see available properties visually
- 🔍 Advanced filters: area, price, bedrooms, bachelor/family
- ❤️ Save favorite listings
- 💬 Direct contact with landlords
- 📱 Mobile-first, works perfectly on phone

### Platform
- 🔐 Secure auth (Email + Google OAuth via Supabase)
- 🌐 SEO optimized — Bengali + English keywords
- ⚡ Super fast — React 18 + Vite
- 📦 64 districts of Bangladesh covered

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18.x (Vite) |
| Language | TypeScript 5.x |
| Styling | Tailwind CSS v4 |
| Database | Supabase (Postgres) |
| Auth | Supabase Auth |
| Storage | Supabase Storage |
| Maps | Leaflet |
| AI | Google Gemini API (AI Description Generator) |
| SEO | React Helmet Async + Sitemap.xml |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Supabase account & Project URL/Anon Key
- Google Gemini API Key (for AI features)




---

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
├── pages/               # Page components (Home, Listings, Dashboard, etc.)
├── services/            # API & DB services (Supabase, Gemini)
├── utils/               # Helper functions
└── types/               # TypeScript interfaces
public/
├── robots.txt           # SEO bot instructions
└── sitemap.xml          # Search engine sitemap
```

---

## 🌍 Live Demo

🔗 [bashabari.pro.bd](https://bashabari.pro.bd)

---

## 📄 License

MIT © 2026 BashaBari
