# GhostBuster 👻

**An AI agent that calls insurance-listed providers for you, so you don't have to prove the system failed you.**

Insurance provider directories are full of **"ghost" listings**: providers who are listed but aren't taking
patients, have moved, or never answer. California's timely-access rules require state-regulated plans to offer
appointments within set deadlines, but today the patient has to prove the failure by calling office after office.
GhostBuster does that legwork and builds the evidence.

Built in one weekend by a 4-person team at **SanD Hacks Fall 2026 (UC San Diego)**.

![GhostBuster results while the AI agent is calling](docs/screenshots/03-results-mid-call.png)

## How it works
1. **Search:** insurer, plan type, ZIP, specialty, new or follow-up visit.
2. **Find ghosts:** pull the listed providers and cross-check their public profiles. Listed but not accepting = ghost.
3. **AI calls:** with the user's permission, a voice agent calls the remaining offices and asks for the earliest
   new-patient opening with that plan. It says it's an AI assistant in its first sentence.
4. **Check the law:** convert the answer to business days and compare it to the legal deadline for that specialty.
5. **Result:** a provider who can see you in time, or an **evidence packet**: call log, a letter to the insurer
   requesting timely care, a member-services script, and DMHC complaint info.

| Ending A: someone is available | Ending B: evidence packet |
|---|---|
| ![Ending A](docs/screenshots/04-ending-a.png) | ![Ending B](docs/screenshots/05-ending-b.png) |

**Stack:** FastAPI (Python) · Next.js + Tailwind + TypeScript · Neon Postgres · Bright Data · NPI Registry ·
ElevenLabs Conversational AI + Twilio · Gemini

## My role (Hardik Chopra)
I owned the **AI calling** and the **legal-deadline engine**:
- **AI voice agent** (`backend/calls/`): outbound calls through ElevenLabs Conversational AI and Twilio, with the
  provider's name, plan and visit type passed to the agent for each call. Busy lines, voicemail and API errors all
  resolve to "no answer" with a watchdog timeout, so a live demo never hangs.
- **Transcript extraction** (`backend/calls/webhook.py`): a post-call webhook parses the transcript, and Gemini
  pulls out the earliest appointment date the office offered.
- **Rules engine** (`backend/rules/`): legal appointment deadlines per specialty and visit type, business-day
  math, and the check that marks each provider as meeting or missing the deadline. Covered by tests.
- **Safety by design:** the agent can only dial the team's verified test phones and refuses any other number,
  so it can never call a real office. It discloses that it's an AI in its first sentence.

**Team:** [Ivan Xie](https://github.com/ivanxie0) (scraper, ghost check, database) · Aryan Khanna (frontend, API, packet) ·
Jaideep Gorijuvalu (legal research, packet text, demo) · Hardik (calls, rules). Original repo:
[ivanxie0/ghostbuster](https://github.com/ivanxie0/ghostbuster).

Docs: [ARCHITECTURE](docs/ARCHITECTURE.md) · [DATA_CONTRACT](docs/DATA_CONTRACT.md) · [API](docs/API.md) ·
[RULES](docs/RULES.md) · [DEMO](docs/DEMO.md) · [PITCH](docs/PITCH.md)

## Prerequisites
- **Python 3.12** (`.python-version`; 3.11–3.13 supported — pins verified on 3.11 and 3.14), Node 20+ (tested on 24), npm, make
  - macOS: `brew install python@3.12` · pyenv: `pyenv install 3.12` (picks up `.python-version`)
  - `make setup` auto-picks python3.12 → 3.13 → 3.11 → python3
- For real mode: a Neon Postgres URL; API keys as listed in `.env.example`
- For webhooks: [ngrok](https://ngrok.com/download) (or any tunnel)

## Setup (once)
```bash
git clone https://github.com/hchopra1/ghostbuster.git && cd ghostbuster
```
```bash
make setup
```
`make setup` copies `.env.example` → `.env`, creates `backend/.venv`, installs Python deps and `frontend/node_modules`.
Manual equivalent:
```bash
cp .env.example .env
python3.12 -m venv backend/.venv && backend/.venv/bin/pip install -r backend/requirements.txt
cd frontend && npm install
```

## Run in FAKE_MODE (no keys, no DB) — default
Two terminals:
```bash
make dev-backend
```
```bash
make dev-frontend
```
Open http://localhost:3000 → Start → Search. The backend simulates the whole run in ~20s:
providers appear → ghosts flagged → you approve calls → calls resolve one by one → `done` (Ending B by default).
- `FAKE_ENDING=A` in `.env` → one provider is available in time (Ending A).
- Calls start when you press **Check these for me** (consent). `FAKE_AUTO_VERIFY=true` auto-starts them ~10s in, for curl-only testing.

Quick API check:
```bash
curl -s localhost:8000/api/health
```
```bash
curl -s -XPOST localhost:8000/api/search -H 'content-type: application/json' -d '{"insurer":"Blue Shield of California","plan_type":"hmo","zip":"92103","specialty":"therapist","appointment_type":"new"}'
```

## Run with real keys + Neon
1. Fill `.env`: `DATABASE_URL`, `FAKE_MODE=false`, plus any keys you have (missing ones fall back to stubs).
2. Create tables + seed data (idempotent, safe to re-run):
   ```bash
   make seed
   ```
3. `make dev-backend` and `make dev-frontend` as above. `/api/health` should show `"fake_mode": false`.

## Exposing the backend for ElevenLabs webhooks
Uses your free, fixed ngrok domain, so the webhook URL never changes.
1. `brew install ngrok`, then `ngrok config add-authtoken <token>` once (or put `NGROK_AUTHTOKEN=` in `.env`).
2. Put your domain in `.env`: `NGROK_DOMAIN=name.ngrok-free.dev` (dashboard.ngrok.com → Domains).
3. Run it (keep it running while calls happen):
```bash
make tunnel
```
It writes `PUBLIC_BASE_URL` into `.env`, prints the webhook URL, and runs ngrok. Restart the backend once after
the first run. Set the ElevenLabs agent's post-call webhook to `<PUBLIC_BASE_URL>/api/webhooks/call-complete`.

## Tests
```bash
make test
```

## Troubleshooting
- **`/api/health` says `fake_mode: true` but I set false** — `DATABASE_URL` is empty; config forces fake mode.
- **Frontend shows "Failed to fetch"** — backend not running on :8000, or set `NEXT_PUBLIC_API_URL` in `frontend/.env.local` and restart `npm run dev`.
- **pip can't find a wheel / build fails** — you're probably on Python 3.10 or older: install 3.12, delete the `backend/.venv` folder, re-run `make setup`.
- **`ModuleNotFoundError: app`** — run uvicorn from `/backend` (`make dev-backend` does this).
- **psycopg connection errors** — Neon URL needs `?sslmode=require`; check the project isn't suspended.
- **Seeded demo providers have no phone** — set `TEAMMATE_PHONE_1/2/3` in `.env` and re-run `make seed`.
- **Webhook never arrives** — ngrok URL changed (it does on restart); update ElevenLabs + `PUBLIC_BASE_URL`.
- **Port in use** — `lsof -ti:8000 | xargs kill` (or :3000).

Output is an evidence log + templates, **not legal advice**. In crisis? Call or text **988**.
