# CareTrail

CareTrail is a patient-held maternal-health companion: a **Done / Now / Next** timeline of a woman's care journey from pregnancy through postpartum. It helps a patient track and stay compliant with antenatal care — upcoming visits, reports due, results that need review, and plain-language guidance in her own language — while giving her clinician a workspace to review records and sign off on progress.

Built by Team Vanquishers for Health-a-thon 2026 (Maternal & Child Health track, "Patient Health Journey Progress"). CareTrail is a prototype under active development. It is **not** a diagnostic tool, not an electronic medical record, and not a substitute for a clinician. Use synthetic demo data only until clinical, security and retention reviews are complete.

## What it does

**For patients**

- A pregnancy journey generated from LMP / due date: 14 antenatal milestones across three trimesters shown as Done / Now / Next, with overdue labels and a next-up card.
- Report upload (text, PDF, or photo): values are extracted and *proposed*, never silently accepted. The patient compares each value, unit and date with the original and confirms before it appears on the journey.
- Rule-based risk flags: out-of-range results (Hb, BP, glucose, TSH by trimester) are flagged from doctor-set threshold rules, not from a language model. A flag means "review with your doctor", never a diagnosis.
- Reminders and alerts: appointment reminders, missed-care and abnormal-result alerts in an in-app inbox.
- Eight Indian languages — English, Malayalam, Hindi, Tamil, Telugu, Kannada, Bengali, Marathi — chosen from a drop-down at login, with voice narration. Machine-translated clinical text is flagged in-app pending native-speaker and doctor review.
- A help assistant that answers general questions from a curated guidance library (no generative medical advice; warning-sign questions always say "contact your doctor") and can pass a question to the patient's linked doctor.
- On Android: postpartum mode after a birth is recorded (WHO growth charts, the India UIP vaccine schedule, 42-day checkup, family planning, and a wellbeing hub with mental-health check-in and SOS helplines: Tele-MANAS 14416, KIRAN, 112), a patient community room, a nearby-facility and blood-bank locator (OpenStreetMap), medication and hydration reminders, and structured data export. Account deletion is self-serve from the web account page.

**For clinicians**

- Real clinician accounts with server-side role checks; a patient explicitly grants a clinician access to her journey.
- A clinician web workspace: patient roster, per-patient record review, EHR document upload (PDF/images), sign-off shown on the patient's timeline as a verified badge, and doctor-to-patient instructions the patient acknowledges.
- A specialist-referral demo section (clearly labelled, fictional hospitals). The product principle: a referral sends the patient to the right care at a place she can afford — never a business between doctors.

## Architecture

- `frontend/` — Next.js mobile-first web/PWA: patient app and clinician workspace.
- `backend/` — Python FastAPI: journey engine, report extraction, threshold rules, reminders, multilingual services, and patient-scoped AI traces (provider metadata only).
- `android-native/` — native Android app (Kotlin + Jetpack Compose) on the same backend API; the newest Android features store data locally and server sync is in progress.
- Database and auth: PostgreSQL on Supabase with Row Level Security on every table; only the backend role touches the database.
- AI providers (server-side keys only, never committed): Sarvam for translation and voice, Gemini for report extraction and guideline retrieval (embeddings + pgvector). The LLM never makes clinical decisions — threshold rules and curated content do.
- Hosting: Vercel for web and API (auto-deploy from `main`), Supabase for the database. Live web app: https://caretrail-web.vercel.app

## Run locally

Requires Python 3.10+ and Node 22. From the repository root:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

In another terminal:

```bash
cd frontend
npm ci
NEXT_PUBLIC_API_URL=http://localhost:8000 npm run dev
```

Open `http://localhost:3000/login` and click "Try the demo (Anjali)". That button resets the **synthetic** demo patient; do not use it as a real patient's workspace. Local development uses SQLite when `DATABASE_URL` is unset; set it to a PostgreSQL connection string for a persistent deployment. Configure `SARVAM_API_KEY` and `GEMINI_API_KEY` on the server only if you need provider calls.

Tests and production build:

```bash
cd backend && python3 -m pytest -q
cd ../frontend && npm ci && npm run build
```

The debug Android APK builds via GitHub Actions (`.github/workflows/`); set `APK_API_URL` to a phone-reachable deployed API before building and verify it on a real device. The APK is sideload-only, not a Play Store release.

## Safety, privacy and status

- CareTrail is a prototype, not an electronic medical record or emergency service. Do not use real patient reports in demos.
- Clinical content is developed with input from a consulting doctor and remains under review: threshold wording, translations and the guidance corpus need clinician and native-speaker sign-off before real use. The in-app guidance corpus is a demo summary, not a licensed guideline collection.
- Privacy: AI traces retain provider metadata only and are patient-scoped; text masking before cloud AI calls is partial, especially for images and unusual report layouts. See the in-app `/data-safety` page for the current data-safety statement.
- Detailed known limitations, verification history and evolving decisions live in [the development log](docs/development-log.md).

## Team

Team Vanquishers, with clinical review by Dr. Jyotsna Sharma.
