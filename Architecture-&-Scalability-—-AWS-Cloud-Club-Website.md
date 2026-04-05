# Architecture & Scalability — AWS Cloud Club Website

## Overview

The AWS Cloud Club website is a **static single-page application (SPA)** built with React + Vite. It has no server, no database, and no backend. All content is hardcoded. The only external runtime dependency is the Spline 3D scene loaded in the hero section.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        USER BROWSER                         │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌────────────────────────┐ │
│  │  Navbar  │    │   Hero   │    │  Spline 3D Scene       │ │
│  │ (fixed)  │    │ Section  │◄───│  (lazy loaded via CDN) │ │
│  └──────────┘    └──────────┘    └────────────────────────┘ │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │  About   │    │ WhatWeDo │    │ ClubAims │              │
│  │ Section  │    │ Section  │    │ Section  │              │
│  └──────────┘    └──────────┘    └──────────┘              │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐              │
│  │   Team   │    │  Events  │    │ JoinForm │              │
│  │ Section  │    │ Section  │    │ (client) │              │
│  └──────────┘    └──────────┘    └──────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                      Footer                         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
              │
              ▼ (HTTP request on first load)
┌─────────────────────────────────────────────────────────────┐
│                    HOSTING LAYER (AWS)                      │
│                                                             │
│   ┌────────────┐       ┌──────────────┐                     │
│   │  Route 53  │──────►│  CloudFront  │  (CDN + HTTPS)      │
│   │  (DNS)     │       │  (Edge Cache)│                     │
│   └────────────┘       └──────┬───────┘                     │
│                               │                             │
│                        ┌──────▼───────┐                     │
│                        │  S3 Bucket   │  (static files)     │
│                        │  dist/       │                     │
│                        │  ├ index.html│                     │
│                        │  ├ assets/   │                     │
│                        │  └ *.js *.css│                     │
│                        └─────────────┘                     │
└─────────────────────────────────────────────────────────────┘
              │
              ▼ (Spline 3D asset only)
┌─────────────────────────────────────────────────────────────┐
│              SPLINE CDN (prod.spline.design)                 │
│         Loads the 3D robot scene file remotely              │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Tree

```
App.tsx
└── Router (Wouter)
    └── Home (pages/home/index.tsx)
        ├── Navbar
        ├── Hero          ← Spline 3D + CTA buttons
        ├── About         ← 4 focus area cards
        ├── WhatWeDo      ← 4 activity cards
        ├── ClubAims      ← 2-col layout with aims list
        ├── Team          ← 6 committee member cards
        ├── Events        ← 3 event cards
        ├── JoinForm      ← React Hook Form + Zod validation
        └── Footer        ← Links, email, socials
```

---

## Data Flow

```
All content is static (hardcoded in component files)
                │
                ▼
        No API calls made
        No database reads
        No authentication
                │
                ▼
        JoinForm submission:
        └── Currently simulated (setTimeout 1.5s → success)
        └── To connect a real backend: replace the setTimeout
            in JoinForm.tsx with a fetch() POST to your API
```

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| UI Framework | React | 19 |
| Build Tool | Vite | 5 |
| Styling | Tailwind CSS | v4 |
| Animation | Framer Motion | 11 |
| 3D Scene | @splinetool/react-spline | 4 |
| Routing | Wouter | 3 |
| Forms | React Hook Form + Zod | 7 / 3 |
| Icons | Lucide React + React Icons | latest |

---

## Scalability Considerations

### Current State (Static Site)
- Zero server cost — only S3 storage (~$0.023/GB/month)
- CloudFront handles unlimited concurrent users globally
- Page load is instant after first CDN cache warm-up
- No backend = no rate limits, no database bottlenecks

### If You Add a Backend (Future)

When the club grows and you want real features (e.g. storing form submissions, member management, event RSVPs), here is the recommended AWS architecture to scale into:

```
Browser
  │
  ▼
CloudFront (CDN)
  ├── /         → S3 (React static site, unchanged)
  └── /api/*    → API Gateway
                      │
                      ▼
                  AWS Lambda (serverless functions)
                      │
                      ▼
                  DynamoDB or RDS (database)
```

**Why this scales:**
- Lambda scales automatically from 0 to thousands of concurrent requests
- DynamoDB handles millions of reads/writes per second
- API Gateway manages rate limiting and authentication
- CloudFront caches static assets at 400+ edge locations worldwide

### Estimated Cost at Scale

| Monthly visitors | Estimated AWS cost |
|---|---|
| 0 – 10,000 | Free tier (effectively $0) |
| 10,000 – 100,000 | ~$1–5/month (S3 + CloudFront) |
| 100,000+ | ~$10–20/month (add Lambda + API Gateway if backend added) |

### Performance Budget

| Metric | Current | Target |
|---|---|---|
| First Contentful Paint | < 1.5s | < 1s |
| Largest Contentful Paint | < 2.5s | < 2s |
| Spline scene load | 2–5s (lazy) | Acceptable — non-blocking |
| Total bundle size | ~350KB gzipped | < 500KB |

---

## Security Notes

- No secrets or API keys exist in this codebase
- The join form does not transmit data anywhere (client-only)
- All external links use `rel="noopener noreferrer"`
- HTTPS is enforced by CloudFront (HTTP → HTTPS redirect)
- S3 bucket is not publicly accessible directly — only through CloudFront
