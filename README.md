# Darul Arqum — Full-Site Redesign (v3, production build)

Next.js 15 (App Router) · TypeScript · Tailwind · shadcn structure · Motion (Framer Motion)

## Run it

```bash
npm install
npm run dev          # http://localhost:3000
npm run build        # production build
```

Optional env for direct email delivery of all forms:

```bash
RESEND_API_KEY=re_xxx   # activates Resend delivery to admin@darularqum.org
```

Without the key, every form still works: it validates, records, and offers the visitor a one-click prefilled "send via your email app" fallback — no dead UI.

## Route map (new IA)

| Route | Replaces (301 in next.config.mjs) |
|---|---|
| `/` | Home |
| `/prayer-times` | `/salat` |
| `/programs` | `/programs` |
| `/programs/quran-classes` | `/madrasa` |
| `/programs/aalim` | `/contact-1`, `/services-4` |
| `/programs/kids-arabic` | `/kidslearnarabic` |
| `/programs/welearn` | `/welearn` |
| `/give` | `/donate`, `/contribute` |
| `/give/pledge` | `/pledge` |
| `/give/tax-receipt` | `/tax-receipt` |
| `/story` | `/thestory` |
| `/gallery` | `/masjid-gallery`, `/fundraising-event-march-7th-2020-ga`, `/taraweeh-ramadhan-2021` |
| `/community` | `/volunteer`, `/copy-of-volunteer`, `/subscribe`, `/register`, `/eid` |
| `/newsletters` | `/newsletters` |
| `/contact` | `/contact` |

Every legacy slug 301s to its new home.

## Architecture

- `lib/links.ts` — every external URL, email, bank detail, board member and org fact in one file
- `lib/prayer.ts` — iqama fallback schedule + next-prayer/active-prayer math
- `app/actions/submit.ts` — one server action powering all 8 forms with honeypot spam guard
- `components/site/*` — design system: Ambient, PageHero, SectionIntro, QuoteBlock, CTABand, FormSystem, ProgramDetail, SafeImage, motion primitives
- `components/prayer/prayer-modules.tsx` — NextPrayerBand, PrayerScreen, IqamaCards
- `app/template.tsx` — route-level page transitions
- `prefers-reduced-motion` disables all motion site-wide

## Admin Follow-ups

1. **PayPal button** — `lib/links.ts → EXT.paypalPledgeLegacy` → replace with hosted button URL from Wix admin
2. **Email delivery** — set `RESEND_API_KEY` + verify sending domain in host
3. **Gallery images** — `components/sections/gallery-grid.tsx → ALBUMS[].photos[].src` → paste URLs from live gallery
4. **Newsletter archive** — `app/newsletters/page.tsx → ISSUES` → migrate legacy issues
5. **Prayer data proxy (optional)** — replace fallback schedule with server proxy to Mawaqit mosque API
