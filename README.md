# Vastu Prop — case study

**Vastu Prop** is a home-check app from Dhyaan Enterprises. A user photographs a floor plan, confirms the rooms and the facing direction, and gets a Vastu score, room-by-room results and practical remedies. They can also ask follow-up questions to **Disha**, a chat assistant that answers only from Vastu Prop's knowledge base.

I built the whole system: the app, the backend, the AI service and the admin console (Oct–Nov 2026).

> The backend, AI service and admin console are private repositories. This repo explains how they fit together. The app's test build is public: **[live PWA](https://harshadpawar950.github.io/vastu-prop-test/)** · [source](https://github.com/HarshadPawar950/vastu-prop-test).

---

## The one design rule

**The AI never calculates the score.** A vision model only *reads* the rooms from the plan photo and returns a draft. The user confirms it, and then a fixed, deterministic rule engine (a versioned rule book of 64 rules and 17 remedies) calculates the score. The app can't write a score itself: only the server-side engine can.

So the same home always gets the same score, the AI can't make one up, and the rules can be checked by an expert.

## Architecture

```
Android app / PWA ──upload──▶ Supabase Storage (private bucket, 5 MB, images only)
                  ──POST───▶ Edge Function read-plan   → vision model reads rooms → DRAFT (no score)
                  (user confirms rooms + direction)
                  ──POST───▶ Edge Function score-check → rule engine → score + remedies, saved
                  ──GET────▶ checks table (row-level security: users see only their own)
                  ──POST───▶ Vastu AI service /v1/chat → Disha (retrieval + engine what-ifs + guardrails)
Daily cron ──────▶ cleanup-photos (photos deleted after 90 days; results kept)
Admin console ───▶ admin_overview (live funnel, usage, score spread, AI usage per day)
```

## The four parts

| Part | What it does | Stack |
|---|---|---|
| **App** (public test build) | Floor-plan check, room camera check, compass with a GPS + sun-position fallback for phones without a compass sensor, home numerology, saved checks. Installable PWA, wrapped as an Android app (Trusted Web Activity). | HTML/CSS/JavaScript · PWA · PWABuilder |
| **Backend** | Database tables, row-level security, private photo storage, three Edge Functions, a daily usage limit, photo retention. **52 Node tests + 1 Deno test**, run against a real Postgres 16. | Supabase · PostgreSQL · TypeScript · Deno |
| **Vastu AI service** | The deterministic engine plus **Disha**. Answers are grounded in the knowledge base through retrieval, and what-if questions ("what if I move the kitchen?") are re-run through the engine. The language model is swappable through config (an API model now, a self-hosted model later), and an "extractive" mode works with no model at all. **50 tests** plus a 20-question evaluation set. | TypeScript · Hono · Vitest |
| **Admin console** | Live funnel (app open → compass → plan check → PDF → chat), checks per day, average score, score spread, most common problem placements, AI health and usage | Plain HTML/CSS/JS (no build step) |

## Android app features (Capacitor build)

- **Vastu compass:** reads the phone's magnetometer and shows the direction on an 8-sector Vastu wheel with 16 zones and 32 padas, plus tilt, reading quality and sun exposure. It asks for a figure-eight calibration and warns that the reading is indicative.
- **Property calculators:** EMI, home-loan eligibility, an area converter, and a cost sheet with floor rise, GST and stamp duty. The calculation engine has **138 automated tests**.
- **Lead capture:** an enquiry from the app reaches Dhyaan as a lead.
- **3D Vastu layout prototype:** shows which zone each room falls in as the flat rotates.

## Guardrails on the assistant

- Answers only from the knowledge base and engine output. Otherwise it says "I don't have that information" and offers an expert review.
- No guarantees about health, wealth or success. No fear words, no urgency, no "demolish it" advice.
- No medical, legal or financial advice; it refers the user to a professional.
- Remedies are suggested from least to most effort: declutter → light and ventilation → repairs → furniture → orientation → colour → symbolic.

## Privacy

- Plan photos sit in a private bucket and are deleted after 90 days.
- Usage events are anonymous and insert-only.
- Only the public anon key is in the app. The service key never leaves the server.

## How it was built

I wrote the plan and the product rules, and approved changes one diff at a time. An AI coding assistant (Claude Code) wrote much of the code under those rules. Tests and evaluation results were the proof for each step. The rule book is still a draft waiting for expert approval.

---

**Harshad Pawar** · Full-Stack Developer · Navi Mumbai · [LinkedIn](https://www.linkedin.com/in/harshad-pawar-101958300/) · [GitHub](https://github.com/HarshadPawar950)
