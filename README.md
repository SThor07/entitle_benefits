# Entitle — Benefits Navigator

A privacy-first conversational guide to US safety-net benefits, powered by **Gemma 4**.

Describe your household in plain language. Entitle turns it into a ranked checklist of benefits you may qualify for — with estimated monthly value, required documents, and application links — running fully offline on your laptop.

![Entitle showing real eligibility results for a single mom of 2 in San Antonio, TX — 10 programs, $1,838/month estimated value](docs/MainScreenWorking.png)

---

## The problem

One in five Americans is eligible for a benefit they never claim. The forms are long, the rules are state-specific, and the eligibility websites are intimidating. The people who would gain the most — single parents, low-wage workers, seniors, immigrants — are also the most reluctant to type sensitive financial details into a website they don't trust. Roughly **$140 billion in federal benefits goes unclaimed every year**. This isn't a resources problem. It's a navigation problem.

Entitle is the navigation layer.

## What Entitle does

A user describes their household in plain language — *"single mom, two kids, $1,400 a month, San Antonio, no insurance"* — and Gemma 4 does the rest:

1. **Extracts** a structured household profile: size, income, state, children with ages, disability, pregnancy, veteran status, housing.
2. **Asks** only the questions still missing, in plain conversational language, in the user's language.
3. **Reasons** about eligibility against a curated database of **15 federal programs** and **state-specific overlays for all 50 states + DC**.
4. **Returns** a ranked checklist with estimated monthly value, required documents, and step-by-step application paths.
5. **Reads** official notices — denial letters, renewal forms, utility bills — via Gemma 4's vision model and explains them in plain language.

End-to-end round-trip on an Apple Silicon laptop is under 30 seconds, fully local.

![Entitle's clean intake screen — the agent introduces itself and asks for state, household size, and monthly income](docs/MainScreen.png)

## Why Gemma 4 — and why offline

Sensitive benefit information should not leave the user's device. Entitle runs fully locally via **Ollama** by default (`gemma4:e4b`) — no cloud calls, no logs, no account, no telemetry. A **Gemini API** fallback (`gemma-4-26b-a4b-it`) is provided for the Kaggle demo so judges can try it without installing Ollama, but the production posture is local-first.

Gemma 4 specifically because:

- **Multilingual reach** — 140+ languages out of the box, including the Spanish demo path.
- **Vision** — the same model reads photos and PDFs of benefit notices. No separate OCR pipeline.
- **Small enough to run on a laptop** — `gemma4:e4b` (9.6 GB) is the right size for an offline-first tool real people can actually run.
- **Nuanced eligibility reasoning** — rules like "138% FPL for Medicaid in expansion states vs. 18% in Texas" or "CHIP up to 400% FPL in NY" need per-program logic that pattern-matching can't fake.

## Engineering decisions that mattered

**Disabling Gemma 4's thinking mode on Ollama.** The single biggest reliability win. With thinking on, `gemma4:e4b` would silently consume the entire `num_predict` budget on hidden reasoning and emit zero visible characters. Passing `"think": false` in the Ollama chat payload made profile extraction first-try reliable.

**Pre-computed eligibility prompts on Ollama, full reasoning on Gemini.** Programs are pre-filtered by confirmed household demographics, then sent to Gemma in batches of 3. On Ollama, batches run sequentially with a 600s timeout each; prompts include pre-computed income-vs-FPL comparisons so the model only confirms and writes a reason. On Gemini, full reasoning runs concurrently via `asyncio.gather()`. This cut typical local response time from 13+ minutes to under 6 minutes on Apple Silicon — and to seconds on Gemini.

**Deterministic follow-up questions.** The next question after intake is rule-based, not model-generated — Gemma's thinking tokens would blow the budget for a one-liner like *"How old are your kids?"* and the user would see a blank screen.

**PDFs rendered page-by-page to images** before vision prompts. Pages are stacked top-to-bottom with labelled separators so the vision model understands page order, preserving tables and form layouts that pure text extraction destroys.

**State metadata for all 51 jurisdictions** — Medicaid expansion status, CHIP income limits, TANF max benefits, agency portals — injected into the system prompt so eligibility reasoning uses accurate state rules even when the state-specific program file is generic.

## Programs covered

**15 federal programs:** SNAP, Medicaid, CHIP, LIHEAP, WIC, SSI, TANF, ACA Subsidies, Lifeline, Section 8 Housing, Earned Income Tax Credit, Child Tax Credit, Free School Meals (NSLP), Child Care Subsidy (CCDF), Medicare Savings Programs.

**State overlays for all 50 states + DC** with state-specific program names, income limits, and application portals: CalFresh, MassHealth, TennCare, BadgerCare Plus, SoonerCare, Apple Health, KanCare, Reach Up, K-TAP, and the rest.

## Stack

- **Backend:** Python 3.11, FastAPI, Pydantic
- **Frontend:** React 18, Vite, Tailwind CSS
- **Model:** Gemma 4 via Ollama (default, offline) or Gemini API (hosted fallback)
- **Storage:** Static JSON benefits data and browser `localStorage` only. No database, no telemetry, no accounts.

## Run locally

Pull the model and start Ollama:

```bash
ollama pull gemma4:e4b
ollama serve
```

Backend:

```bash
cd backend
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Environment

Copy `.env.example` to `.env` at the repo root. Local-first default:

```bash
MODEL_BACKEND=ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=gemma4:e4b
MODEL_TIMEOUT_SECONDS=600
```

For Kaggle or hosted demos:

```bash
MODEL_BACKEND=gemini_api
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemma-4-26b-a4b-it
```

## API checks

```bash
curl http://localhost:8000/health
```

```bash
curl -X POST http://localhost:8000/api/eligibility \
  -H "Content-Type: application/json" \
  -d '{
    "profile": {
      "household_size": 3,
      "adults": 1,
      "children": 2,
      "monthly_income_usd": 1400,
      "state": "TX",
      "has_children_under_5": true,
      "has_health_insurance": false,
      "profile_complete": true
    }
  }'
```

## Disclaimer

Entitle provides estimates and preparation help only. It is **not a government service**, does not submit applications, and does not provide legal advice. Official eligibility decisions are made by the relevant agencies.

## License

MIT — see `LICENSE` if present, otherwise treat as MIT.

## Built for

The **Gemma 4 Good Hackathon** on Kaggle.
