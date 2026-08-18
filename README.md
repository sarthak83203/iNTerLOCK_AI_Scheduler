# 🚆 INTERLOCK

> AI-powered conflict detection and optimized scheduling for railway maintenance operations.


---

## 📌 About the Project

**INTERLOCK** is a decision-support platform that coordinates railway maintenance scheduling across departments. It intakes block/possession requests from P.Way (track), Signal & Telecom, and OHE/Electrical teams, automatically detects scheduling conflicts, packs compatible requests into shared corridor blocks, and proposes clear, explainable alternatives whenever a request can't be granted as submitted — all while keeping final authorization in human hands.

Built for the **Smart India Hackathon** problem statement: *"AI Maintenance Scheduling"* (Sector: Indian Railways).

---

## 🎯 Problem Statement

Railway maintenance planning today relies on manual, phone-and-register coordination between departments. Different teams — track, signaling, electrification — often request overlapping maintenance windows on the same section, and reconciling these conflicts is slow, error-prone, and doesn't scale as traffic and maintenance demand grow.

**INTERLOCK addresses this by:**
- 🔍 **Detecting** scheduling conflicts the instant a request is submitted
- 🧩 **Packing** compatible requests into the fewest possible shared corridor blocks, instead of scheduling each in isolation
- 💡 **Proposing** ranked, costed alternatives when a request can't be placed as-is
- ✅ **Keeping a human in the loop** — the Section Controller authorizes every final schedule; INTERLOCK proposes and reconciles, it never decides autonomously

---

## 🏗️ System Architecture

```
                    ┌─────────────────────────────────────────────────────┐
                    │   INPUTS: P.Way / S&T / OHE Requests                 │
                    │   + Legacy Data (TMS / TMMS / IRPSM)                 │
                    └──────────────────────┬────────────────────────────--┘
                                            ▼
                              ┌──────────────────────────┐
                              │  CRIS Integration Layer   │
                              └──────────────┬────────────┘
                                             ▼
   ┌────────┐   ┌───────────────┐   ┌───────────────┐   ┌──────────────────┐   ┌──────────────┐   ┌─────────────────────┐
   │ Intake │──▶│   Conflict    │──▶│    Demand     │──▶│   Corridor-Block  │──▶│   CP-SAT     │──▶│  Alternatives &     │
   │        │   │   Detector    │   │  Forecasting  │   │     Composer      │   │  Optimizer   │   │    Explainer        │
   └────────┘   └───────────────┘   └───────────────┘   └──────────────────┘   └──────────────┘   └─────────────────────┘
                                                                                                              │
                                                                                                              ▼
                                        ┌──────────────────────────────────┐   ┌──────────────────────────────┐
                                        │  Section Controller              │   │  Rolling Published Block      │
                                        │  (Human Authorization)           │   │  Calendar                     │
                                        └──────────────────────────────────┘   └──────────────────────────────┘
```

**Design principle:** the scheduling/optimization logic (conflict detection, compatibility-graph packing, CP-SAT assignment) is fully deterministic and auditable. The only AI/LLM component sits in the Alternatives & Explainer stage, and its job is strictly limited to *parsing free-text intake* and *translating solver output into plain language* — it never makes or influences a scheduling decision.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Structured + NL Intake** | Submit requests via a form, or free text ("need 2hr block, KM 45–52, rail renewal, prefer Tuesday") parsed automatically |
| **Real-Time Conflict Detection** | Sweep-line interval-overlap + resource-overlap checks flag clashes the moment a request lands |
| **Compatibility-Graph Packing** | Novel corridor-block composer packs compatible requests into the fewest shared blocks (set-partitioning over a compatibility graph), rather than scheduling each request in isolation |
| **CP-SAT Optimization** | Google OR-Tools assigns packed jobs to time slots, maximizing a priority-weighted objective (safety-criticality, statutory due-dates, defect severity) |
| **Explainable Alternatives** | When a request can't be placed, get 2–3 ranked alternatives with quantified trade-offs, not just a rejection |
| **Human-in-the-Loop Authorization** | Every final schedule requires explicit Section Controller sign-off |
| **Full Audit Trail** | Every request, conflict, resolution, and authorization is logged |

---

## 🛠️ Tech Stack

**Backend**
- Python 3.11+ · FastAPI · PostgreSQL
- Node.js · Express.js *(auxiliary services, if applicable)*

**Optimization Engine**
- Google OR-Tools (CP-SAT solver)
- NetworkX (compatibility-graph construction)
- Redis (caching / async job queue)

**Frontend**
- React 18 · TypeScript · Tailwind CSS

**AI/NLP**
- LLM API — scoped strictly to free-text intake parsing and plain-language explanation generation

**Infrastructure**
- Docker · Docker Compose

---

## 📂 Project Structure

```
interlock/
├── backend/            # FastAPI services — intake, conflict detection, auth, audit
├── optimizer/           # OR-Tools CP-SAT models, compatibility-graph packing, alternatives generator
├── frontend/            # React dashboard
├── data/
│   ├── raw/              # Reference data (network/timetable sources)
│   ├── synthetic/        # Version-controlled synthetic request datasets
│   └── processed/
├── docs/                 # Architecture notes, diagrams, research references
└── docker-compose.yml
```

*(Adjust to match your actual repo layout as it develops.)*

---

## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Docker & Docker Compose (recommended)

### Setup

```bash
# Clone the repo
git clone https://github.com/<your-username>/interlock.git
cd interlock

# Backend
cd backend
pip install -r requirements.txt --break-system-packages
uvicorn main:app --reload

# Frontend
cd ../frontend
npm install
npm run dev

# Or, spin up everything with Docker
docker compose up --build
```

*(Update commands once your actual entry points and package files are in place.)*

---

## 🗺️ Roadmap

- [ ] Core intake + conflict detection service
- [ ] Compatibility-graph corridor-block composer
- [ ] CP-SAT optimization engine
- [ ] Alternatives & plain-language explainer
- [ ] React dashboard with timeline/Gantt view
- [ ] Demand-forecasting model (gradient-boosted trees)
- [ ] Real TMS / TMMS / IRPSM integration (pending CRIS/IR IT access)
- [ ] Pilot deployment with a sponsoring division

---


---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [Google OR-Tools](https://developers.google.com/optimization) — CP-SAT constraint solver
- Smart India Hackathon — problem statement sponsor: Ministry of Railways