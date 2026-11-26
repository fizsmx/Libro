<div align="center">

# 30 Días para Reconectar

**Interactive 30-day couples reflection Progressive Web App (PWA)** powered by **Next.js**, **Supabase**, and **Google Gemini AI** — turning a structured 30-day relationship workbook into a private, synchronized digital experience for couples.

[![Live Demo](https://img.shields.io/badge/Live_Demo-libro--rust.vercel.app-38B2AC?style=for-the-badge&logo=vercel&logoColor=white)](https://libro-rust.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini_AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)

</div>

---

## Key Features

- **Private Couple Spaces** — Individual user authentication with invite-code pairing so each couple shares an isolated, private workspace.
- **Structured 30-Day Journey (300 Prompts)** — 10 progressive questions per day; Day 1 is unlocked as a full free demo, while Days 2–30 unlock via single-use access codes.
- **Privacy-First Answer Reveal** — Each partner answers privately first; shared reflection unlocks only once both partners submit their responses.
- **AI-Assisted Daily Reflections** — Integrates **Google Gemini (`@google/generative-ai`)** via API routes (`/api/reflexion`, `/api/analisis`) to generate thoughtful, non-clinical daily summaries and insights.
- **Connection Tracking** — 1–10 daily connection meter, traffic-light status indicator, progress visualization across all 30 days, and a final completion report.
- **PWA & Admin Panel** — Installable mobile experience (`manifest.json` + Service Worker) plus an `/admin` dashboard to generate/manage single-use access codes and monitor high-level progress without exposing private couple answers.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & App** | Next.js 16 (App Router), React 19, Vanilla CSS (Dark Glassmorphism Design System), PWA |
| **Backend & Database** | Supabase (PostgreSQL, Row-Level Security, Auth), Next.js API Routes |
| **Artificial Intelligence** | Google Gemini API (`@google/generative-ai`) |
| **Deployment** | Vercel |

---

## Project Structure

```text
├── implementation_plan.md         # Architecture & product specification
└── treinta-dias/
    ├── public/
    │   ├── manifest.json          # PWA metadata
    │   ├── sw.js                  # Service Worker
    │   └── recursos/              # Complementary interactive guides
    └── src/app/
        ├── activar/               # Single-use access code activation
        ├── admin/                 # Access code & program administration
        ├── comprar/               # Purchase & activation flow
        ├── dashboard/             # 30-day progress & connection tracker
        └── api/
            ├── auth/register/     # User registration
            ├── reflexion/         # Gemini AI daily reflection endpoint
            └── analisis/          # Journey analysis endpoint
```

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/fizsmx/Libro.git
cd Libro/treinta-dias

# 2. Install dependencies
npm install

# 3. Configure environment variables (.env.local)
# NEXT_PUBLIC_SUPABASE_URL="your-supabase-url"
# NEXT_PUBLIC_SUPABASE_ANON_KEY="your-supabase-anon-key"
# GEMINI_API_KEY="your-gemini-api-key"

# 4. Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

<div align="center">
  Built by <a href="https://github.com/fizsmx"><strong>Fisbert Chavez (@fizsmx)</strong></a>
</div>
