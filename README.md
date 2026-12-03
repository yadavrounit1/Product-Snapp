# Product Snappp
**Tagline:** *Find the match, Maximize the Margins*

An AI-powered SaaS platform for Indian online sellers on **Amazon India**, **Flipkart**, and **Meesho**.

## Features Implemented (All 13 Modules)
1. **Landing Page** (`/`) — Hero, product intro, 8-module feature grid, workflow, marketplaces, pricing, demo testimonials, FAQ, footer.
2. **User Authentication** (`/login`, `/signup`, `/forgot-password`, `/profile`) — Email/password, Google OAuth, password recovery, session/profile management (Supabase + Demo Fallback Mode).
3. **Seller Dashboard** (`/dashboard`) — KPIs, Recharts profit summaries, recent activity timestamps, AI recommendations spotlight, quick actions.
4. **AI Product Research** (`/dashboard/research`) — Gemini API + Demo Fallback with Verified vs. Estimated vs. Unverified badges, editable seller confirmation, source references.
5. **AI Listing Generator** (`/dashboard/listings`) — SEO title, short/detailed descriptions, 5 bullets, highlights, keywords, spec table, and channel-specific copy.
6. **AI Image Studio** (`/dashboard/image-studio`) — Background removal, #FFFFFF studio shot, feature infographic, lifestyle, dimension diagram, marketing banner with real PNG export while preserving product photos.
7. **Marketplace Export** (`/dashboard/export`) — Amazon India, Flipkart & Meesho validation + downloadable Excel (`.xlsx`), CSV (`.csv`), and PDF (`.pdf`).
8. **Find Profitable Products** (`/dashboard/discover`) — Budget-aware AI recommendations separating verified fee structure from AI estimates.
9. **AI Product Comparison** (`/dashboard/compare`) — Multi-product comparison matrix, Recharts charts, and AI verdict.
10. **AI Profit Assistant** (`/dashboard/profit`) — Interactive margin, ROI, break-even, GST, and cross-marketplace comparison.
11. **Market Intelligence** (`/dashboard/market-intelligence`) — Category price bands, seasonal trend curves, timestamps, and explicit benchmark labels.
12. **My Products** (`/dashboard/products`) — Save, edit, duplicate, delete, view research history, recalculate profit.
13. **Subscriptions** (`/dashboard/billing`) — Free, Pro Seller, and Business Scale tiers with configurable quota enforcement and inactive payment gateway notice.

## Running Locally
```bash
npm install
npm run dev
```

## Connecting Live Supabase & Google Gemini
Update `.env.local` (see `.env.example`):
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `GEMINI_API_KEY`

And run `supabase/schema.sql` in your Supabase SQL Editor.
