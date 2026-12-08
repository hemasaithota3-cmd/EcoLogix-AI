# EcoLogix AI

**EcoLogix AI** is a presentation-ready command center for autonomous Indian supply-chain and ESG resilience, built for the **Woxsen University Hackathon**. It demonstrates how multiple AI agents detect a disruption, evaluate business impact, identify lower-carbon transport alternatives, and prepare a human-approved response.

Each crisis scenario runs locally in deterministic client state—requiring no external APIs, venue Wi-Fi, or live model responses during a live demo.

---

## What the Demo Shows

The application simulates three Indian logistics crises:

* **Cyclone at Visakhapatnam Port** — Coastal-to-rail re-routing.
* **Landslide on NH-48** — Mumbai–Pune cargo splitting across transport modes.
* **JNPT Mumbai Terminal Strike** — Urgent pharma air-bridge routed through Hyderabad RGIA.

---

## Main Views

### 1. Live Demo
The primary command center includes:
* **Three clickable crisis scenarios** to switch disruptions on demand.
* **Six-stage autonomy tracker:** Perceive, Reason, Plan, Act, Evaluate, and Adapt.
* **Six Indian shipment records** displaying routes, PIN codes, pickup times, ETAs, countdowns, and status badges.
* **Four business KPIs:** Response speed, protected cargo, avoided penalties, and prevented $\text{CO}_2$.
* **Multi-agent conversation log** in plain English for quick stage readability.
* **Developer Log toggle** showing timestamped JSON-style agent events.
* **Human-in-the-Loop approval card** triggered for plans above **₹5,00,000**.
* **Presentation Zoom** for clear stage visibility.

### 2. How It Works
Explains the five collaborating agents and their roles:
1. **Spotter** — Reads disruption signals.
2. **Cost & Inventory** — Calculates financial exposure and penalties.
3. **Eco / Carbon** — Selects lower-carbon transport modes.
4. **Lead Orchestrator** — Checks second-order problems and composes the response plan.
5. **Route Executor** — Prepares draft carrier orders.

Each agent card expands to show its core responsibility and hallucination-prevention guardrails.

### 3. Impact & ROI
Compares **Manual Team**, **Standard Chatbot**, and **EcoLogix AI**. An interactive priority slider lets judges explore **cost-first**, **balanced**, and **carbon-first** trade-offs.

---

## Design Direction

* **Visual theme:** Dark slate-and-emerald palette accented with cyan, amber, violet, and rose for individual agents.
* **Layout clarity:** Dense operational data is separated into focused blocks so judges and first-time viewers grasp the crisis, AI response, and human approval step within seconds.

---

## Tech Stack

* **Frontend:** React, Vite, JavaScript (JSX)
* **Styling & Icons:** Tailwind-inspired custom CSS design system, Lucide React icons
* **State & Execution:** Client-side deterministic simulation state

---

## Run Locally

### Prerequisites
* **Node.js** 18 or newer
* **npm**

### Install and Start Dev Server
```bash
npm install
npm run dev