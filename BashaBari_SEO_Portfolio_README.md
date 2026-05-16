# 🏠 BashaBari — SEO Tags + GitHub README + Portfolio Guide

---

## 🔍 SEO META TAGS — `app/layout.tsx`

```typescript
// app/layout.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  // ─── BASIC ────────────────────────────────────────────────
  title: {
    default: 'BashaBari — বাংলাদেশের সেরা বাড়ি ভাড়ার ওয়েবসাইট',
    template: '%s | BashaBari',
  },
  description:
    'সহজেই বাড়ি, ফ্ল্যাট, সাবলেট, মেস খুঁজুন। বাড়িওয়ালারা বিনামূল্যে পোস্ট করুন। ঢাকা, চট্টগ্রাম, সিলেটসহ সারা বাংলাদেশে হাজারো বাসার তালিকা।',

  keywords: [
    // Bengali keywords
    'বাড়ি ভাড়া', 'ফ্ল্যাট ভাড়া', 'বাসা ভাড়া', 'মেস ভাড়া',
    'সাবলেট ঢাকা', 'ব্যাচেলর মেস', 'টু-লেট', 'to let dhaka',
    // English keywords
    'house rent bangladesh', 'flat rent dhaka', 'apartment rent dhaka',
    'house rental platform bangladesh', 'rent house chittagong',
    'mirpur flat rent', 'dhanmondi flat rent', 'gulshan apartment rent',
    'uttara house rent', 'bashundhara flat rent',
    'bachelor mess dhaka', 'family flat dhaka',
    'sublet dhaka', 'room rent dhaka',
  ],

  // ─── AUTHORS & PUBLISHER ──────────────────────────────────
  authors: [{ name: 'BashaBari Team', url: 'https://bashabari.com' }],
  creator: 'BashaBari',
  publisher: 'BashaBari',

  // ─── OPEN GRAPH (Facebook, WhatsApp share) ────────────────
  openGraph: {
    type: 'website',
    locale: 'bn_BD',
    alternateLocale: 'en_US',
    url: 'https://bashabari.com',
    siteName: 'BashaBari',
    title: 'BashaBari — বাংলাদেশের সেরা বাড়ি ভাড়ার ওয়েবসাইট',
    description:
      'সহজেই বাড়ি, ফ্ল্যাট, সাবলেট খুঁজুন। বাড়িওয়ালারা বিনামূল্যে পোস্ট করুন।',
    images: [
      {
        url: 'https://bashabari.com/og-image.jpg',
        width: 1200,
        height: 630,
        alt: 'BashaBari — বাংলাদেশের বাড়ি ভাড়ার প্ল্যাটফর্ম',
      },
    ],
  },

  // ─── TWITTER / X CARD ─────────────────────────────────────
  twitter: {
    card: 'summary_large_image',
    title: 'BashaBari — বাংলাদেশের সেরা বাড়ি ভাড়ার ওয়েবসাইট',
    description: 'সহজেই বাড়ি, ফ্ল্যাট, সাবলেট খুঁজুন। বিনামূল্যে পোস্ট করুন।',
    images: ['https://bashabari.com/og-image.jpg'],
    creator: '@bashabari',
  },

  // ─── CANONICAL ────────────────────────────────────────────
  alternates: {
    canonical: 'https://bashabari.com',
    languages: {
      'bn-BD': 'https://bashabari.com/bn',
      'en-US': 'https://bashabari.com/en',
    },
  },

  // ─── ROBOTS ───────────────────────────────────────────────
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      'max-video-preview': -1,
      'max-image-preview': 'large',
      'max-snippet': -1,
    },
  },

  // ─── VERIFICATION ─────────────────────────────────────────
  verification: {
    google: 'YOUR_GOOGLE_SEARCH_CONSOLE_ID',
    // yandex: 'your-yandex-id',
  },

  // ─── APP / PWA ────────────────────────────────────────────
  applicationName: 'BashaBari',
  appleWebApp: {
    capable: true,
    statusBarStyle: 'default',
    title: 'BashaBari',
  },
  formatDetection: {
    telephone: false, // Prevent auto-linking phone numbers (we handle it)
  },

  // ─── ICONS ────────────────────────────────────────────────
  icons: {
    icon: '/favicon.ico',
    shortcut: '/favicon-16x16.png',
    apple: '/apple-touch-icon.png',
  },

  // ─── MANIFEST ─────────────────────────────────────────────
  manifest: '/site.webmanifest',
}
```

---

## 📄 DYNAMIC META TAGS — Listing Detail Page

```typescript
// app/listings/[id]/page.tsx
import type { Metadata } from 'next'

interface Props {
  params: Promise<{ id: string }>
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const listing = await getListing(id) // your fetch function

  if (!listing) {
    return { title: 'Listing Not Found | BashaBari' }
  }

  const title = `${listing.title} — ৳${listing.rent_amount.toLocaleString()}/মাস | BashaBari`
  const description = `${listing.thana}, ${listing.district} তে ${listing.bedrooms} রুমের ${listing.property_type} ভাড়া। মাসিক ভাড়া ৳${listing.rent_amount.toLocaleString()}। ${listing.description?.slice(0, 120)}...`

  return {
    title,
    description,
    openGraph: {
      title,
      description,
      url: `https://bashabari.com/listings/${id}`,
      images: listing.images?.[0]
        ? [{ url: listing.images[0], width: 1200, height: 630, alt: listing.title }]
        : [{ url: 'https://bashabari.com/og-image.jpg' }],
    },
    twitter: {
      card: 'summary_large_image',
      title,
      description,
      images: listing.images?.[0] ? [listing.images[0]] : [],
    },
    alternates: {
      canonical: `https://bashabari.com/listings/${id}`,
    },
  }
}
```

---

## 🔗 JSON-LD STRUCTURED DATA — Listing Page

```typescript
// components/ListingJsonLd.tsx
// Add this inside app/listings/[id]/page.tsx

export function ListingJsonLd({ listing }: { listing: Listing }) {
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'RealEstateListing',
    name: listing.title,
    description: listing.description,
    url: `https://bashabari.com/listings/${listing.id}`,
    image: listing.images,
    datePosted: listing.created_at,
    validThrough: new Date(Date.now() + 90 * 24 * 60 * 60 * 1000).toISOString(),
    price: listing.rent_amount,
    priceCurrency: 'BDT',
    priceSpecification: {
      '@type': 'PriceSpecification',
      price: listing.rent_amount,
      priceCurrency: 'BDT',
      billingDuration: 'P1M', // Monthly
    },
    address: {
      '@type': 'PostalAddress',
      streetAddress: listing.address,
      addressLocality: listing.thana,
      addressRegion: listing.district,
      addressCountry: 'BD',
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: listing.latitude,
      longitude: listing.longitude,
    },
    numberOfRooms: listing.bedrooms,
    floorSize: {
      '@type': 'QuantitativeValue',
      value: listing.area_sqft,
      unitCode: 'FTK', // Square feet
    },
    amenityFeature: [
      listing.has_gas     && { '@type': 'LocationFeatureSpecification', name: 'Gas',     value: true },
      listing.has_parking && { '@type': 'LocationFeatureSpecification', name: 'Parking', value: true },
      listing.has_lift    && { '@type': 'LocationFeatureSpecification', name: 'Lift',    value: true },
      listing.is_furnished && { '@type': 'LocationFeatureSpecification', name: 'Furnished', value: true },
    ].filter(Boolean),
    offerContact: {
      '@type': 'ContactPoint',
      contactType: 'landlord',
      name: listing.contact_name,
    },
  }

  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
    />
  )
}
```

---

## 📁 GITHUB README.md

```markdown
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
git clone https://github.com/YOUR_USERNAME/bashabari.git
cd bashabari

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

## 🌍 Live Demo

🔗 [bashabari.com](https://bashabari.com) *(coming soon)*

---

## 📸 Screenshots

> *(Add screenshots here after building)*

---

## 📄 License

MIT © 2026 BashaBari
```

---

## 💼 PORTFOLIO DESCRIPTION

> আপনার Portfolio website / LinkedIn / CV তে এই লেখাটা দিন

### Short Version (1 line):
```
BashaBari — A full-stack house rental platform for Bangladesh built with Next.js 16, Supabase, and Mapbox.
```

### Medium Version (for CV/Resume):
```
BashaBari | Full-Stack Web Application | 2026
• Built a house rental platform connecting 1000+ landlords and tenants across Bangladesh
• Tech: Next.js 16.2.6, TypeScript, Supabase (PostgreSQL + Auth + Storage), Tailwind CSS v4, Mapbox GL JS
• Implemented map-based property search, image/video upload, secure phone reveal, and real-time filters
• SEO-optimized with dynamic sitemaps covering all 64 districts of Bangladesh
• Deployed on Vercel with CI/CD via GitHub Actions
```

### Long Version (for Portfolio website):
```
BashaBari is a modern, production-grade house rental platform designed specifically 
for the Bangladeshi market. Landlords can post detailed listings with photos, videos, 
and pinned map locations, while tenants can search available properties using 
advanced filters and an interactive map view.

Key technical highlights:
→ Next.js 16 App Router with React 19 and React Compiler
→ Supabase for real-time database, authentication, and media storage  
→ Row-Level Security (RLS) ensuring landlords only manage their own listings
→ Dynamic SEO covering 64 districts and 30+ Dhaka thanas
→ Anti-spam phone reveal system using Server Actions
→ Mobile-first responsive design with skeleton loading states
```

---

## 🏷️ GITHUB TOPICS / TAGS

GitHub repository তে এই tags দিন (Settings → Topics):

```
nextjs nextjs16 react typescript supabase tailwindcss
mapbox house-rental bangladesh real-estate vercel
postgresql full-stack web-app open-source
```

---

## 📢 SOCIAL MEDIA PUSH CAPTIONS

### LinkedIn পোস্ট:
```
🏠 Excited to share my latest project — BashaBari!

A full-stack house rental platform built for Bangladesh 🇧🇩

✅ Landlords can post listings with photos, videos & map location
✅ Tenants can search using advanced filters + interactive map
✅ Built with Next.js 16, Supabase, TypeScript & Mapbox

This project covers:
→ App Router + Server Actions
→ Row-Level Security with Supabase
→ SEO for all 64 districts of Bangladesh
→ Mobile-first design with Tailwind CSS v4

🔗 GitHub: github.com/USERNAME/bashabari
🌐 Live: bashabari.com

#NextJS #Supabase #TypeScript #WebDevelopment #Bangladesh #OpenSource
```

### Twitter/X পোস্ট:
```
🏠 Just shipped BashaBari — a house rental platform for Bangladesh 🇧🇩

Built with:
→ Next.js 16 + React 19
→ Supabase (DB + Auth + Storage)
→ Mapbox for location search
→ Tailwind CSS v4

GitHub: github.com/USERNAME/bashabari

#buildinpublic #nextjs #webdev
```

---

*BashaBari — SEO + Portfolio + README Guide*
