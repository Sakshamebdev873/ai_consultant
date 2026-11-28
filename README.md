# AI Consultant Platform: Frontend

The Next.js frontend for an AI business-consulting platform. A company fills in a structured intake form and gets an AI-generated report and implementation roadmap.

**Live:** https://ai-consultant-woad.vercel.app

## Pages

| Route | What it does |
|---|---|
| `/` | Animated landing page: hero, product mockup, industry matrix, "cognitive bridge", result engine |
| `/report` → `/report/result` | Multi-section intake form with validation, then the generated report |
| `/roadmap` | AI implementation roadmap |
| `/consultant` | Talk to the AI consultant |
| `/dashboard` | Saved reports and activity |
| `/marketplace`, `/integration`, `/enterprise`, `/pricing` | Product pages |
| `/feedback` | Feedback form |
| `/login`, `/register` | Auth |

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Framer Motion · Lucide

Form logic is kept in custom hooks (`useReportForm`, `useRoadmap`, `useLoginForm`, `useRegisterForm`, `useFeedbackForm`). The API client (`app/api/authApi.ts`) talks to a **FastAPI** backend and turns its `detail` errors into readable messages.

## Getting started

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1" > .env.local
npm run dev
```
