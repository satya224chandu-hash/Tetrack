# Recall: An Incident Response Agent That Learns From Every Outage

> An on-call AI agent powered by **Hindsight memory**. It remembers every past incident (symptoms, root cause, which fixes worked, which failed) and uses that memory to resolve new incidents faster.

Built for the **Hack with Hyderabad 4.0** hackathon: *AI Agents That Learn Using Hindsight*.

---

## The Problem

When production breaks at 2 AM, the on-call engineer usually has to:

- Search old Slack threads, tickets and postmortems by hand
- Rediscover fixes the team already found months ago
- Repeat mistakes, such as restarting pods that never fixed the problem the last two times

Incident knowledge lives in people's heads and scattered documents. Generic chatbots can't help because they know nothing about **your** systems or **your** history.

## The Solution

**Recall** is an on-call agent with persistent memory. For each new alert it:

1. Recalls similar past incidents from Hindsight memory
2. Explains the likely root cause based on what happened before
3. Recommends the fix that worked, and warns about fixes that failed
4. Learns from engineer feedback ("worked / partial / didn't work") so it improves with every incident

**Without memory** the agent gives generic advice. **With memory** it behaves like a teammate who has been on call for six months.

---

## How Hindsight Memory Is Used

Memory is the core of this project, not an add-on.

| Hindsight operation | How Recall uses it |
|---|---|
| **Retain** | 20 historical incident postmortems are retained into a Hindsight memory bank at startup, with timestamps, tags (root-cause family, service) and a document ID per incident. Every engineer feedback click is retained as new memory. |
| **Recall** | Each new alert triggers a recall query. The retrieved incidents are injected into the LLM prompt and shown to the user in the **Memory used** panel. |
| **Reflect** | The **Pattern insights** panel asks Hindsight to synthesize recurring root causes and which first-response actions usually fail. |
| **Memory bank** | A dedicated bank (`shopnest-oncall`) with a mission describing the team's on-call memory. |

### The learning curve

1. **Incident 1:** the agent has little to go on and gives generic advice.
2. **Incident 5:** it recognizes the pattern, cites past incident IDs and warns about fixes that already failed.
3. **Incident 20:** it knows the team's services and quirks, and adapts to feedback from engineers.

### Before / After toggle

A **Memory ON / OFF** switch in the UI runs the same alert both ways, so the effect of memory is visible immediately.

---

## Features

- **Alert analysis:** paste an alert with logs and get a structured answer (Likely cause, Do this first, Avoid, Confidence)
- **Memory panel:** shows exactly which past incidents were recalled
- **Feedback loop:** "Worked / Partial / Didn't work" buttons retain outcomes into memory
- **Memory ON/OFF toggle** for a clear before/after comparison
- **Pattern insights:** recurring root causes, commonly failed first fixes, MTTR per incident, plus a Hindsight reflection
- **Resilient by design:** model fallback chain, retries and local recall fallback so the demo keeps working if an API call fails

---

## Architecture

```
 Alert (paste / example)
          │
          ▼
   FastAPI backend ──────────────► Hindsight Memory
          │                          (retain / recall / reflect)
          │   recalled incidents          ▲
          ▼                               │ feedback + outcomes
   Agent (Groq LLM)  ◄────────────────────┘
   gpt-oss-120b → qwen3-32b → llama-3.3-70b (fallback chain)
          │
          ▼
   Web UI: answer · memory panel · feedback · insights
```

**Design choice:** memory is retrieved in application code and passed to the LLM as context, rather than through LLM tool calls. This avoids function-calling errors from smaller or open models.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Memory | Hindsight (Vectorize), Python client |
| LLM | Groq (`openai/gpt-oss-120b`, `qwen/qwen3-32b`, `llama-3.3-70b-versatile`) |
| Backend | Python, FastAPI, Uvicorn |
| Frontend | Vanilla HTML, CSS and JavaScript (no build step) |
| Data | Synthetic incident history in JSON |

---

## Project Structure

```
recall-agent/
├── app.py               # FastAPI routes
├── agent.py             # LLM calls, model fallback, retries
├── memory.py            # Hindsight retain / recall / reflect + local fallback
├── gen_incidents.py     # Generates the synthetic incident history
├── incidents.json       # 20 realistic ShopNest incidents
├── static/index.html    # Web UI
├── requirements.txt
├── .env.example         # Template for environment variables
└── README.md
```

---

## Synthetic Data

The demo uses a fictional e-commerce company, **ShopNest**, with services `checkout-api`, `payments-svc`, `inventory-svc`, `search-svc`, `redis-cache` and `postgres-primary`.

The dataset contains **20 incidents** from June to November 2026. Root causes recur with variations, as they do in real systems:

| Root-cause family | Incidents |
|---|---|
| Database connection pool exhaustion | 5 |
| Redis eviction and timeout storms | 4 |
| Bad deploy or config | 4 |
| Payment gateway timeouts | 3 |
| Certificate expiry | 2 |
| Memory leaks / OOMKilled | 2 |

Each incident includes realistic error logs, the root cause, the fixes attempted **with outcomes (worked / failed / partial)**, the resolution, time to resolve, responder and runbook ID. Recording failed fixes lets the agent learn what **not** to do.

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- A [Hindsight Cloud](https://ui.hindsight.vectorize.io) account and API key
- A [Groq](https://groq.com/) API key (free tier is enough)

### Setup

```bash
# 1. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Mac / Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment variables
cp .env.example .env           # then edit .env and add your keys

# 4. Run
uvicorn app:app --reload
```

Open **http://localhost:8000**. On startup the 20 incidents are retained into Hindsight automatically.

### Environment variables

| Variable | Description |
|---|---|
| `HINDSIGHT_API_KEY` | Your Hindsight Cloud API key |
| `HINDSIGHT_BASE_URL` | Hindsight API URL (default `https://api.hindsight.vectorize.io`) |
| `GROQ_API_KEY` | Your Groq API key |
| `BANK_ID` | Hindsight memory bank name (default `shopnest-oncall`) |
| `AUTO_SEED` | `1` to retain the sample incidents on startup |

If a key is missing, the app falls back to local recall and offline answers so the UI still works.

---

## Demo Walkthrough

1. **Open the app.** The top chips show `memory: hindsight` and `llm: groq`.
2. **Select** the example *"Checkout 504s + DB errors"*.
3. **Turn Memory OFF** and click **Analyze incident**. The answer is generic ("check logs, restart pods").
4. **Turn Memory ON** and analyze again. The agent cites past incidents `INC-0412` and `INC-0498`, recommends the fix that worked (PgBouncer pooling or rollback) and warns that restarting pods and scaling replicas failed before.
5. **Click "Worked"** to save the outcome into memory, then run the alert again to show feedback shaping the answer.
6. **Scroll to Pattern insights** to see recurring root causes, commonly failed first fixes and MTTR per incident.

---

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/status` | Backend, LLM and feedback status |
| `GET` | `/api/examples` | Example alerts for the demo |
| `POST` | `/api/seed` | Re-retain the incident history into Hindsight |
| `POST` | `/api/analyze` | Analyze an alert (`memory_on` toggles memory) |
| `POST` | `/api/feedback` | Retain engineer feedback on a suggested fix |
| `GET` | `/api/insights` | Pattern statistics and Hindsight reflection |

---

## Edge Cases Handled

- **No matching memory:** the agent says so and gives general guidance instead of inventing incidents
- **LLM errors or rate limits:** retries, then falls back through three models
- **Reasoning-model output:** `<think>` blocks are stripped from responses
- **Hindsight unavailable:** local keyword recall keeps the demo working
- **Missing API keys:** offline mode with a clear status indicator in the UI

---

## Why It Matters

- **Faster resolution:** less time hunting through old tickets and chats
- **Fewer repeated mistakes:** the agent warns about fixes that already failed
- **Faster onboarding:** new on-call engineers get team knowledge from day one
- **Knowledge that doesn't leave:** postmortem learning stays with the team, not with individuals

---

## Future Work

- Slack bot interface for on-call channels
- Live integrations: PagerDuty, Datadog and Sentry alerts, plus deploy history from CI/CD
- Deploy correlation ("3 of the last 4 incidents followed a release")
- Automatic postmortem drafting that is retained back into memory
- Per-team memory banks and role-based access

---

## Team

- *Add team name and members here*

## License

MIT
