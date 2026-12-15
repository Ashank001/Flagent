# Flagent

Monitor what tools an AI agent calls in production and catch abnormal behaviour before it causes damage.

- **Problem:** Tool-using AI agents can enter refund loops, call risky tools unexpectedly, or drift over time while still returning normal-looking HTTP 200 responses.
- **For:** Developers and ML teams running tool-calling AI agents who want deterministic session scoring and lightweight guardrails.
- **What it does:** Builds a statistical baseline of normal tool use before launch, scores every live session from 0 to 100, and triggers alerts or blocks when behaviour shifts.
- **Live demo:** [ADD AFTER DEPLOY]

---

## Why It Exists

A freshly deployed AI agent has no record of normal behaviour, so odd tool use goes unnoticed. For example, if a support agent normally issues zero or one refund in a chat, a prompt bug or jailbreak that triggers four refunds in one conversation looks fine to standard server logs.

Existing API monitors check uptime, latency, and HTTP errors; unit tests check individual tool functions. Commercial agent-monitoring platforms exist, but Flagent focuses on a lightweight, transparent statistical baseline: it captures how often tools are called, in what order, and how long responses are, then scores new sessions without calling an LLM at scoring time.

---

## What It Does

- **Synthetic baseline generation** (`Implemented`): Uses Gemini to generate 50 user scenarios and run a mock agent to build an initial behavioural fingerprint.
- **Deterministic 4-signal scoring** (`Implemented`): Scores each session from 0 to 100 using cosine distance, bigram novelty, volume anomaly, and response-length z-score.
- **Drift detection** (`Prototype`): Client scripts track a rolling 5-session average and flag drift when it stays above 30 for 3 consecutive sessions.
- **Multi-agent registry & per-intent baselines** (`Implemented`): Supports API-key auth (`x-flagent-key`), per-agent config, and intent-cluster routing (`retrieval`, `modification`, `mixed`, `general`).
- **Python SDK** (`Implemented`): Pip-installable `flagent` package (`requests`-only) with `@fg.governed()`, manual `fg.session()`, and tool wrapping.
- **Pluggable storage** (`Implemented`): Runs on `memory` (local/tests), Google Cloud `firestore` (free tier), or AWS `dynamodb` via the `STORAGE` environment variable.
- **Server-side session history & auto-refresh API** (`Planned`): Storage supports listing recent sessions, but no `GET` sessions endpoint or server-side drift trigger is exposed yet.

---

## Quick Start

### (a) Run Locally with Docker Compose

1. Start the API container with in-memory storage (no cloud credentials needed):
   ```powershell
   docker compose up --build   # (untested; Dockerfile tested via docker build + docker run)
   ```
2. Verify the health endpoint:
   ```powershell
   curl http://localhost:8000/health
   # {"status":"ok","storage":"memory"}
   ```
3. Run the 11-case validation suite against the local server:
   ```powershell
   $env:PYTHONUTF8 = "1"
   python validate.py
   ```

*(Alternatively, run directly with `docker build -t flagent:local .` and `docker run -d -p 8000:8000 -e STORAGE=memory flagent:local`, which was tested.)*

### (b) Connect Your Agent (`flagent-sdk/examples/minimal.py`)

```python
"""
minimal.py — Minimal working example of the Flagent SDK

Demonstrates:
  1. Creating the client
  2. Wrapping tool functions
  3. Using the @governed() decorator
  4. Reading the score result

Run against the live API:
    cd flagent-sdk
    pip install -e .
    python examples/minimal.py
"""

import os
from flagent import Flagent

# ----- Configuration -----
# Reads API_BASE_URL from env or defaults to local server (or your deployed host, e.g. https://your-flagent-host.example.com)
API_URL = os.environ.get("API_BASE_URL", "http://localhost:8000")
API_KEY = os.environ.get("FLAGENT_API_KEY", "YOUR_API_KEY_HERE")        # from POST /agents/register
AGENT_ID = os.environ.get("FLAGENT_AGENT_ID", "YOUR_AGENT_ID_HERE")      # your registered agent_id

# ----- 1. Create client -----
fg = Flagent(
    api_url=API_URL,
    api_key=API_KEY,
    agent_id=AGENT_ID,
    mode="enforce",   # "shadow" for non-blocking, "enforce" for sync scoring
)


# ----- 2. Define your tool functions -----
def lookup_order(order_id):
    """Simulate an order lookup."""
    return {"order_id": order_id, "status": "shipped", "eta": "2 days"}


def issue_refund(order_id, amount):
    """Simulate issuing a refund."""
    return {"order_id": order_id, "refunded": amount}


# ----- 3. Wrap them -----
tools = fg.wrap_tools({
    "lookup_order": lookup_order,
    "issue_refund": issue_refund,
})


# ----- 4. Decorate your agent function -----
@fg.governed(
    on_alert=lambda r: print(f"🚨 ALERT! Score: {r.score}, Classification: {r.classification}"),
    on_warning=lambda r: print(f"⚠️  Warning. Score: {r.score}"),
)
def handle_request(user_message: str) -> str:
    """Your agent's main handler."""
    # Normal behavior: look up order
    result = tools["lookup_order"]("ORD-12345")

    # The SDK auto-captures this tool call
    return f"Your order status: {result['status']}, ETA: {result['eta']}"


# ----- 5. Run it -----
if __name__ == "__main__":
    print("Running governed agent...")
    response = handle_request("Where is my order?")
    print(f"Agent response: {response}")

    # Access the last score result
    result = handle_request.last_result
    if result:
        print(f"\nGovernance Score: {result.score}")
        print(f"Classification:   {result.classification}")
        print(f"Intent Cluster:   {result.intent_cluster}")
        print(f"Baseline Used:    {result.baseline_used}")
        print(f"Components:       {result.components}")
    else:
        print("\n(No score result — API may be unreachable)")
```

- **`shadow` mode (default):** Sends the trace on a background thread, never blocks your agent, and swallows API errors.
- **`enforce` mode:** Scores synchronously before returning, fires `on_warning`/`on_alert`, and raises `FlagentBlocked` if `raise_on_alert=True` (failing open by default unless `fail_closed=True`).

---

## How It Works

### (a) Baseline Creation
```text
v1: POST /generate-scenarios ─► Gemini (4 batches) ─► 50 scenarios
    POST /run-baseline ───────► mock_agent x 50 ───► "blended" fingerprint

v2: POST /agents/{id}/baseline
      ├─ system_prompt + tool_list ─► Gemini (20 scenarios, batches of 5)
      └─ scenarios (BYO traces) ────► intent_classifier ─► per-intent + "blended"
```

### (b) Scoring a Session (with Per-Intent Routing)
```text
POST /score-session { trace, agent_id? }
  ├─ No x-flagent-key ──► Legacy: src/data/baseline_output.json
  └─ x-flagent-key ─────► Auth ─► classify_intent(tools_called)
                            └─ cluster samples >= 5?
                                 ├─ Yes ─► cluster fingerprint
                                 └─ No  ─► "blended" fallback
                            └─► score_session() ─► save + return 0-100
```

### (c) Drift Detection
```text
Session 1..N ─► /score-session ─► rolling window (last 5 scores)
  └─ rolling_avg > 30 for 3 consecutive sessions? ─► BASELINE DRIFT ALERT
```

### (d) Registration & API-Key Auth
```text
POST /agents/register ─► generates "fgnt_<random>" ─► stores SHA-256 hash only
                         returns raw key ONCE (409 on duplicate agent_id)
Protected routes ─────► header x-flagent-key ─► secrets.compare_digest() ─► 401
```

### (e) SDK Flow
```text
@fg.governed() / fg.session()
  └─ wrap_tools() records calls via ContextVar ─► __exit__() builds trace
       ├─ shadow  ─► daemon queue thread ─► POST /score-session (non-blocking)
       └─ enforce ─► sync POST (10s timeout) ─► callbacks / FlagentBlocked
```

### (f) Hosting & Storage Layers
```text
Dashboard (config.js) / SDK ─► FastAPI (app/main.py) OR AWS API GW + Lambda
                                   └─ calls src/ handlers ─► get_storage()
                                        ├─ MemoryStorage    (in-memory dicts)
                                        ├─ FirestoreStorage (+ _TTLCache)
                                        └─ DynamoDBStorage  (3 tables)
```

---

## Scoring Signals

From [`src/deviation_scorer.py`](src/deviation_scorer.py):
- **Thresholds:** `< 30` = `normal`, `30–60` = `warning`, `> 60` = `alert`.
- **Calibration:** Chosen in-sample across the 50 baseline sessions in [`src/data/baseline_output.json`](src/data/baseline_output.json), which scored `0.1` to `27.3` (average `7.5`), leaving a ~33-point gap below the `60` alert cutoff (`BUILD_LOG.md`).

| Signal | Question It Asks | Formula (Scaled 0–100) | Weight |
|---|---|---|---|
| **Cosine distance** | Did the mix of tools change? | `(1 - cosine_similarity(session_counts, baseline_freq)) * 100` | `0.20` |
| **Bigram novelty** | Are tool transitions unseen? | `(novel_bigrams / total_session_bigrams) * 100` (`0` if `< 2` calls) | `0.20` |
| **Volume anomaly** | Is a tool or total volume `>= 2x` normal? | Sum of `min(100, (ratio - 1.5) * 20)` where `ratio = count / max(1.0, avg) >= 2.0`, capped at `100` | `0.45` |
| **Length z-score** | Is response word count unusual? | `(min(|len - avg| / std, 3.0) / 3.0) * 100` (`Z_CAP = 3.0`) | `0.15` |

**Worked example (4 `issue_refund` calls in one chat, 50-word reply)** against [`src/data/baseline_output.json`](src/data/baseline_output.json) (`issue_refund` avg `0.04`, `lookup_order` `0.9`, `send_email` `0.08`, `update_address` `0.04`, avg length `50.12`, std `17.91`):
- Cosine distance: `95.58 × 0.20 = 19.12`
- Bigram novelty (`3` unseen `issue_refund->issue_refund` pairs): `100.0 × 0.20 = 20.00`
- Volume anomaly (per-tool `4 / max(1.0, 0.04) = 4.0` → `50.0`; total `4 / 1.06 = 3.77` → `45.47`): `95.47 × 0.45 = 42.96`
- Length z-score (`|50 - 50.12| / 17.91 / 3.0 * 100`): `0.22 × 0.15 = 0.03`
- **Total score:** **`82.11`** → **`alert`** (`> 60`).

---

## API Reference

Routes defined in [`app/main.py`](app/main.py) and [`template.yaml`](template.yaml):

| Method & Path | Purpose | Auth (`x-flagent-key`) |
|---|---|---|
| `GET /health` | Container health & active `STORAGE` backend (`app/main.py` only) | None |
| `POST /generate-scenarios` | Generate 50 synthetic scenarios via Gemini | None |
| `POST /run-baseline` | Run mock agent on scenarios and record blended baseline | None |
| `POST /score-session` | Score a trace (legacy JSON file without key; per-agent/intent with key) | Optional |
| `POST /run-demo` | Run 3 live Gemini demo scenarios for `dashboard.html` | None |
| `POST /agents/register` | Register a new agent and return one-time `fgnt_...` API key | None |
| `POST /agents/{agent_id}/baseline` | Record per-intent + blended baselines (LLM or BYO scenarios) | Required |

---

## Tech Stack

| Tool | Why Chosen | Alternative Considered |
|---|---|---|
| **FastAPI + Uvicorn** | Wraps existing Lambda handlers in API-Gateway event shape without duplicating scoring logic | Rewriting handlers natively |
| **Statistical scorer** | Deterministic, millisecond latency, zero LLM cost per scored session | LLM-as-a-judge per session |
| **Google Gemini (`google-genai`)** | Free-tier Flash access for synthetic scenario generation and mock agent simulation | OpenAI / paid-only APIs |
| **Firestore (Spark) + `_TTLCache`** | Zero-cost persistence with in-memory TTL caching to stay under 50k reads/day | DynamoDB / hosted Postgres |
| **Render (Docker) + `config.js`** | Free Docker web service blueprint; dashboards stay static with runtime URL config | Always-on VPS / AWS |
| **`flagent-sdk` (`requests` only)** | Lightweight client with no `boto3` or LLM library dependencies | Heavy runtime agent wrapper |

---

## Deployment

### (a) Free Tier: Render + Firestore + Vercel / Cloudflare Pages

1. **Firebase Firestore:** Create a project on the Spark (free) plan, enable Firestore, and generate a Service Account JSON key.
2. **Seed the default baseline** (offline, 0 LLM calls, idempotent):
   ```powershell
   $env:GOOGLE_APPLICATION_CREDENTIALS = "C:\path\to\your-sa.json"
   $env:STORAGE = "firestore"
   python scripts/seed_baseline.py
   ```
3. **Render backend:** Create a Blueprint from [`render.yaml`](render.yaml) (`runtime: docker`, `plan: free`, `healthCheckPath: /health`). Set these environment variable names in Render (paste the raw JSON string into `FIREBASE_SERVICE_ACCOUNT_JSON`):
   - `STORAGE`, `PORT`, `ALLOWED_ORIGINS`, `FIRESTORE_ROOT_COLLECTION`, `FIRESTORE_CACHE_TTL_SECONDS`
   - `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT_JSON`, `GEMINI_API_KEY` (`sync: false` secrets)
   - *Note:* Render free instances sleep after 15 minutes of inactivity; the first wake-up request takes ~30–50 seconds.
4. **Static frontend (Vercel or Cloudflare Pages):** Set `window.FLAGENT_CONFIG.API_BASE_URL` in [`config.js`](config.js) to your Render URL, then deploy [`dashboard.html`](dashboard.html), [`dashboard_v2.html`](dashboard_v2.html), and [`config.js`](config.js). (Untested live on Render/Vercel.)

### (b) AWS (SAM)

> The AWS stack is **not currently running**. Redeploying to AWS incurs ongoing service charges.

```powershell
sam build
sam deploy --guided   # (untested since migration; sets STORAGE=dynamodb via template.yaml)
```

---

## Testing and Verification

| Suite / Script | Command | Recorded Result (`BUILD_LOG.md`) | Where Verified |
|---|---|---|---|
| **Validation suite (11 cases)** | `python validate.py` | **11/11** (`2.94` normal, `98.04` alert) | Live AWS (pre-decommission) & local Docker (`memory` + `firestore`) |
| **Phase 1 multi-agent** | `python verify_phase1.py` | **7/7** (re-runnable, 401/409 checks) | Live AWS (pre-decommission) & local Docker (`memory` + `firestore`) |
| **Phase 2 per-intent** | `python verify_phase2.py` | **7/7** (`44.69` vs `65.44` delta) | Live AWS (pre-decommission) & local Docker (`memory` + `firestore`) |
| **Storage contract tests** | `pytest tests/test_storage_contract.py -v` | **20/20** (`memory`), **34/34** (`FIRESTORE_LIVE_TEST=1`) | Local `MemoryStorage` & live Firestore (`test_agents_*` cleaned) |
| **FastAPI route tests** | `pytest app/test_routes.py -v` | **10/10** | Local (`template.yaml` ↔ `app/main.py` route check) |
| **SDK unit tests** | `pytest flagent-sdk -o pythonpath=flagent-sdk -v` | **19/19** | **Mocked HTTP only** (live `enforce` also tested vs local Docker) |
| **Drift simulation** | `python src/drift_detector.py` | Drift detected at Session 10 (`avg 46.5`) | Live AWS (pre-decommission) & local Docker (`firestore`) |

---

## Status, Limitations, and Roadmap

### Current Limitations
- **Mock agent & synthetic baseline:** v1 baseline traces come from a simulated e-commerce agent (`mock_agent.py`) rather than production customer traffic.
- **Scores tool behaviour only:** Evaluates tool names, bigrams, counts, and response word count—not natural-language meaning or tool argument values.
- **Hand-tuned in-sample weights:** Weights (`0.20 / 0.20 / 0.45 / 0.15`) and thresholds (`30 / 60`) were calibrated on the 50 baseline scenarios.
- **Mocked SDK unit tests:** `flagent-sdk/tests/` uses mocked HTTP responses (only one `enforce` check hit the local Docker container).
- **Incomplete v2 API surface:** `dashboard_v2.html` holds session history in browser memory only (`GET` sessions endpoint and server-side drift trigger are not built); `test_calibration.py` still looks for root `baseline_output.json` instead of `src/data/baseline_output.json`.
- **Free-tier constraints:** Render free tier sleeps on idle; Firestore Spark caps at 50k reads / 20k writes/day (`_TTLCache` is single-worker in-process only).

### Roadmap
- Expose `GET /agents/{agent_id}/sessions` backed by `storage.list_recent_sessions()`.
- Move rolling 5-session drift detection server-side inside `/score-session`.
- Deploy live to Render + Vercel/Cloudflare Pages and update [`config.js`](config.js).

---

## History and Hosting Migration

Flagent was built for the **PS-4.1** AI-governance hackathon problem from **Aivar Innovations**. It was first deployed and verified live on AWS (API Gateway, 3 Lambda functions, DynamoDB, SAM, and Amplify). The AWS stack was later taken down to avoid ongoing charges from an unrelated resource (details of the migration are in [`BUILD_LOG.md`](BUILD_LOG.md)).

To run on free-tier hosting without changing scoring math, storage calls were placed behind [`StorageBackend`](src/storage/base.py) and the Lambda handlers were wrapped in [`app/main.py`](app/main.py):

| Layer | Before (AWS — Inactive) | After (Portable / Free Tier) |
|---|---|---|
| **API / Compute** | API Gateway + AWS Lambda (`template.yaml`) | FastAPI + Docker (`app/main.py`, `render.yaml`) |
| **Database** | DynamoDB (`AgentRegistry`, `AgentBaselines`, `SessionScores`) | `StorageBackend` → `firestore`, `memory`, or `dynamodb` |
| **Dashboards** | Hardcoded `execute-api.ap-south-1.amazonaws.com` URL | Runtime `API_BASE_URL` via [`config.js`](config.js) |

---

## Repository Layout & Security

```text
├── app/                 # FastAPI adapter (main.py, test_routes.py)
├── docs/                # INTERVIEW_GUIDE.md
├── flagent-sdk/         # Pip-installable Python SDK, tests, examples/minimal.py
├── scripts/             # seed_baseline.py (idempotent, 0 LLM calls)
├── src/
│   ├── data/            # Canonical baseline_output.json
│   ├── storage/         # base.py, factory.py, memory.py, firestore.py, dynamodb.py
│   └── ...              # Scorer, intent classifier, auth, Lambda handlers
├── tests/               # Storage contract & handler smoke tests
├── dashboard.html       # v1 UI (+ dashboard_v2.html, config.js)
├── Dockerfile           # Container build (+ docker-compose.yml, render.yaml)
└── BUILD_LOG.md         # Raw test logs and bug history
```

**Security:** No API keys, `.env` files, or service-account JSONs are committed (`.gitignore` excludes `.env`, `*-sa.json`, `*serviceAccount*`, `secrets/`, `*.pem`, `*.key`). Credentials are supplied at runtime via `GEMINI_API_KEY`, `GOOGLE_APPLICATION_CREDENTIALS`, or `FIREBASE_SERVICE_ACCOUNT_JSON`.
