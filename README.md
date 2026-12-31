# PathCraft

> **Dynamic Multi-Constraint Last-Mile Route Optimization Platform**  
> Submitted for **Beyond AI Verse – National Level Hackathon 2027** (DVCOE, Pune)  
> **Domain:** Transportation & Logistics — Route Optimisation

---

## Problem Statement

Small and mid-sized delivery fleets, pharmacies, and local logistics operators still plan multi-stop routes manually or rely on static morning schedules. When real-world disruptions occur—unexpected traffic spikes, road closures, urgent same-day orders, or vehicle breakdowns—dispatchers struggle to reassign stops quickly.

The result:
- Avoidable fuel wastage and higher per-delivery costs
- Missed customer delivery time windows (SLA breaches)
- Unbalanced workloads across drivers

---

## Proposed Solution

**PathCraft** is a web-based dynamic route optimization platform that computes and continuously re-optimizes multi-vehicle delivery routes using real road networks and operational constraints.

### Key Features (24-Hour Hackathon Scope)
- **Multi-Constraint VRP Optimizer:** Ingest delivery stops via CSV upload or map pins with time windows, package weights, vehicle capacities, and priority levels to generate near-optimal routes across an entire fleet in seconds.
- **Live Disruption Re-Routing:** Simulate mid-route disruptions (sudden traffic delays, urgent incoming orders, or vehicle breakdowns) and trigger one-click re-optimization to reassign affected stops with minimal disruption.
- **Before-vs-After Impact Dashboard:** Side-by-side map and KPI comparison between naive/static routing and PathCraft-optimized routes—tracking total distance (km), estimated delivery time, estimated fuel/cost savings, CO₂ reduction, and time-window adherence.
- **Driver Route View:** Mobile-friendly stop sequence with ETAs, stop status updates, and direct navigation links.

---

## Planned Architecture

```text
[CSV / Map Pin Input]
        │
        ▼
[React + Leaflet Dispatcher Dashboard] ◄── WebSockets ──► [FastAPI Backend]
        │                                                       │
        │                                      ┌────────────────┴────────────────┐
        │                                      ▼                                 ▼
        │                           [OSRM / OpenStreetMap]              [Google OR-Tools]
        │                           Road distance/time matrix             CVRPTW Solver
        │                                      └────────────────┬────────────────┘
        ▼                                                       ▼
[Driver Mobile View & KPI Analytics]                  [SQLite / PostgreSQL]
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Optimization Engine** | Python, Google OR-Tools (CVRPTW) |
| **Routing & Maps** | OpenStreetMap, OSRM, Leaflet.js |
| **Backend & APIs** | FastAPI, WebSockets, SQLite / PostgreSQL |
| **Frontend Dashboard** | React.js (Vite), Tailwind CSS, Recharts |
| **Tooling & Deployment** | Git & GitHub, Docker (optional), Vercel / Render |

---

## Expected Impact Metrics

During the hackathon demo, PathCraft will benchmark **static/manual routing vs. optimized dynamic routing** on:
- Total fleet distance traveled (km)
- Total estimated route duration
- Estimated fuel cost & CO₂ emissions reduced
- Delivery time-window (SLA) compliance rate
- Recovery time after simulated mid-route disruptions

---

## Status

> **Pre-Hackathon Proposal** — Implementation, datasets, and live demo deployment will be built during the 24-hour offline hackathon (22–23 January 2027).

---

## Team — No Sleep Legends

| Name | Role |
| --- | --- |
| Priyansh |  Frontend & Maps UI/UX & Analytics  |
| Siddhant |  UI/UX & Analytics  |
| Manmath |  API Integration & Simulation  |
| Shreyas |  Backend & OR-Tools  |

**Institution:** MIT Academy Of Engineering
