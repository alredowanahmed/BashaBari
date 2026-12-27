<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,45:172554,100:2563EB&height=180&section=header&text=BashaBari&fontSize=48&fontColor=F8FAFC&fontAlignY=38&desc=Bangladesh%20House%20Rental%20Platform&descAlignY=60&descSize=15" width="100%" alt="BashaBari — Bangladesh house rental platform" />
  <p><strong>বাসা খুঁজুন সরাসরি। বাড়িওয়ালার সঙ্গে যোগাযোগ করুন। দালাল কমিশন ছাড়া।</strong></p>
  <p><a href="https://bashabari.pro.bd">Live Platform</a> · <a href="https://github.com/alredowanahmed/BashaBari">Source</a></p>
  <p><img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript" alt="TypeScript" /> <img src="https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=flat-square&logo=supabase" alt="Supabase" /> <img src="https://img.shields.io/badge/Vite-Build-646CFF?style=flat-square&logo=vite" alt="Vite" /></p>
</div>

## Overview

**BashaBari** is a Bangladesh-focused house-rental platform concept designed to connect tenants and landlords directly. Its product direction emphasizes accessible property discovery, location-aware search, listing details, and direct communication—without a broker-commission model.

The platform is intended for Bangladesh's rental market and aims to support property discovery across the country's districts. Availability, verification and listing details depend on the data currently published on the live platform.

## Platform features

### For landlords

- Create and manage property listings.
- Add property photos and location details.
- Manage listing availability through a dashboard.
- Review listing activity where analytics are enabled.
- Receive direct enquiries from prospective tenants.

### For tenants

- Browse rental properties with map-based discovery.
- Filter listings by location, rent, bedrooms and rental preference.
- Save favourite properties.
- View property information and contact landlords directly.
- Use a mobile-friendly interface.

### Platform capabilities

- Supabase authentication, database and storage.
- Bengali and English-oriented search content.
- AI-assisted listing description support through Google Gemini.
- Leaflet-based location discovery.
- SEO assets such as robots instructions and sitemap.

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript 5 |
| Build | Vite |
| Styling | Tailwind CSS 4 |
| Database and auth | Supabase |
| Storage | Supabase Storage |
| Maps | Leaflet |
| AI-assisted writing | Google Gemini API |
| SEO | React Helmet Async and sitemap assets |

## Local development

**Requirements:** Node.js 18+ and npm.

```bash
git clone https://github.com/alredowanahmed/BashaBari.git
cd BashaBari
npm install
```

Configure Supabase and Gemini credentials using local environment variables before starting features that depend on those services. Never commit private keys.

Start the application using the development command configured in `package.json`:

```bash
npm run dev
```

## Project structure

```text
src/
├── components/    # Reusable interface components
├── pages/         # Home, listings, dashboard and other routes
├── services/      # Supabase and Gemini service integrations
├── utils/         # Shared helpers
└── types/         # TypeScript interfaces
public/
├── robots.txt     # Crawler instructions
└── sitemap.xml    # Search engine sitemap
```

## Trust and safety

- Confirm landlord identity and property ownership before describing a listing as verified.
- Never send deposits or advance rent without independently checking the property and owner.
- Protect phone numbers, identity documents and private messages.
- Keep authentication and database permissions enforced by Supabase policies—not only by frontend UI.
- Rental availability and prices can change; confirm details directly before making decisions.

## Live platform

[bashabari.pro.bd](https://bashabari.pro.bd)

## Author

Created by **Protex** · [GitHub profile](https://github.com/alredowanahmed)
