# Product Snappp — Phase 1 Complete Functionality Audit Report

**Audit Date:** 2026-12-03  
**Project Path:** `C:\Users\ayush\.gemini\antigravity\scratch\product-snappp`

---

## 1. Environment & External Credentials Audit (`.env.local`)

| Integration | Env Variables Checked | Current Status |
|---|---|---|
| Supabase Auth & PostgreSQL | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | **Missing / Blank** |
| Google Gemini AI | `GEMINI_API_KEY` | **Missing / Blank** |
| Amazon India (PA-API 5.0 / SP-API) | `AMAZON_PAAPI_*`, `SPAPI_*` | **Not Configured** |
| Flipkart (Affiliate / Seller API) | `FLIPKART_AFFILIATE_*`, `FLIPKART_SELLER_*` | **Not Configured** |
| Payment Gateway | `STRIPE_*` / `RAZORPAY_*` | **Not Configured** |

---

## 2. Module-by-Module Codebase Audit

### A. Features That Actually Work (Deterministic Logic)
- **Profit Calculation Math (`src/lib/utils.ts` -> `calculateProfit`):** Computes commission, fixed closing fee, shipping, 18% GST on marketplace fees, tax-inclusive GST, gross/net profit, margin %, ROI %, and break-even price accurately from numeric inputs.
- **Marketplace Catalog Validator & Export (`src/lib/marketplaces.ts`, `src/app/dashboard/export/page.tsx`):** Validates required fields and generates real downloadable `.xlsx` (`xlsx`), `.csv`, and `.pdf` (`jspdf` + `jspdf-autotable`) files.
- **HTML5 Canvas Image Studio Compositor (`src/lib/studio-compositor.ts`):** Performs client-side edge-pixel keying and 1000×1000 PNG rendering for seller-uploaded photos.

### B. Features Using Hardcoded / Mock / Demo Fallback Data (To Be Removed)
1. **Fake Seed Catalog & Auto-Login (`src/lib/demo-data.ts`, `src/context/AppContext.tsx`):**
   - `INITIAL_DEMO_PRODUCTS` pre-loads 3 fabricated products (`ChefCraft Silicone Air Fryer Liner`, `DeskPulse Laptop Stand`, `NeatWeave Lint Remover`).
   - `INITIAL_DEMO_ACTIVITY` pre-loads fake activity timestamps.
   - `DEMO_USER` auto-authenticates without credentials when Supabase is blank.
   - All persistence falls back to browser `localStorage` instead of a real database server.
2. **Seller Dashboard (`src/app/dashboard/page.tsx`):**
   - Renders `DEMO_DASHBOARD_RECOMMENDATIONS` (hardcoded `Magnetic Spice Rack`, `Silicone Dish Drying Mat` with fabricated `91/100` score and `High` demand).
   - Invents fallback `purchaseCost: 200`, `sellingPrice: 599`, `estimatedMonthlyUnits: 60` for products lacking user-entered economics.
3. **AI Product Research (`src/lib/research-specs.ts`, `src/lib/ai-service.ts`):**
   - `DEMO_REFERENCE_PROFILES` returns hardcoded specifications for `Realme Buds T310` and `Air Fryer` when `GEMINI_API_KEY` is blank instead of querying live accessible sources or reporting API unavailability.
4. **AI Listing Generator (`src/lib/ai-service.ts` -> `generateListingWithAI`):**
   - Falls back to static templated marketing copy when `GEMINI_API_KEY` is blank.
5. **AI Recommendations (`src/lib/ai-service.ts` -> `recommendProductsWithAI`):**
   - Returns hardcoded arrays (`demands = ["High", ...]`, `comps = ["Low", ...]`, `recommendationScore = 92 - idx * 5`) in fallback mode.
6. **Product Comparison (`src/app/dashboard/compare/page.tsx`, `src/lib/ai-service.ts` -> `compareProductsWithAI`):**
   - Hardcodes `competitionLevel`, `demandScore`, `marketplaceFit`, and fallback `purchaseCost: 200`; limited to 2–4 items; does not persist comparisons to a database; generates a canned fallback verdict string.
7. **Market Intelligence (`src/app/dashboard/market-intelligence/page.tsx`):**
   - Entire page renders hardcoded `MARKET_BENCHMARKS` arrays (static prices and monthly index numbers `68, 74, 85, 98...`).
8. **Landing Page (`src/app/page.tsx`):**
   - Renders hardcoded `DEMO_TESTIMONIALS` (`Rohan Kulkarni`, `Neha Bansal`, `Vikram Nair`).

### C. Features Missing Completely
- **Similar Product Discovery (Phase 4):** No backend endpoint or UI exists to discover genuinely comparable products (e.g., competing wireless earbuds when researching Realme T310 Buds).
- **Server-Side Database Fallback & Auth Security (Phase 7):** When Supabase credentials are absent, there is no server-side database or real password-hashed session auth—data only lives in browser `localStorage`.
- **Official Marketplace API Integration Status & Guardrails (Phase 8):** No dedicated endpoint checking Amazon India / Flipkart API credentials and surfacing exact missing requirements.
- **Step-by-Step Profit Calculation Explanations (Phase 5):** Calculator shows summary numbers without transparent line-by-line formula explanations.

---

## 3. Remediation Plan (Phases 2–10)
1. **Remove all fake data & mock fallbacks** (`demo-data.ts`, `DEMO_TESTIMONIALS`, hardcoded `MARKET_BENCHMARKS`, fabricated fallback recommendations/listings/comparisons/dashboard economics).
2. **Real Server-Side Database + Auth (`src/lib/server-db.ts` via Node built-in `node:sqlite` + Supabase support):** Real registration (`scrypt` password hashing), login, HTTP-only signed session cookies, seller-isolated product storage, research history, and saved comparisons persisting across browser refreshes and server restarts.
3. **Real Product Research & Similar Product Discovery (`src/lib/live-sources.ts`, `/api/ai/research`, `/api/ai/similar`):** Uses real public open APIs (`Open Beauty Facts`, `Open Products Facts`, `Wikipedia`) + Google Search-grounded Gemini when `GEMINI_API_KEY` is configured; explicitly marks unretrieved fields `"Not Available"` and reports missing credentials cleanly.
4. **Real Profit Calculations (with step-by-step formulas) & Up-to-5 Product Comparison** backed by database persistence.
5. **Data-Driven Recommendations Engine** ranking seller's real products/costs by net profit, margin %, ROI, and spec completeness—no random scores.
6. **Honest Marketplace & AI Status Reporting (`/api/integrations/status`)** across Dashboard, Image Studio, Listings, Research, and Market Intelligence.
