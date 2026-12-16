# Project Aegis — Geospatial Flood Risk Triage & FinOps Multi-Workflow Engine

> **Production Reference Architecture:** Event-driven climate/geospatial risk triage combining live Open-Meteo Weather & River Flood APIs, parallel intelligence fan-out, deterministic hydrological scoring, FinOps tiered model routing, modular sub-workflow audit logging, and a global error circuit breaker.

[![Architecture](https://img.shields.io/badge/Pattern-Modular%20Multi--Workflow%20%2B%20FinOps-blue)](#architecture-overview)
[![Telemetry](https://img.shields.io/badge/Live%20Data-Open--Meteo%20Weather%20%26%20GloFAS%20Flood-green)](#how-it-works)
[![Resilience](https://img.shields.io/badge/Resilience-Sub--Workflow%20Sink%20%2B%20DLQ%20Circuit%20Breaker-orange)](#3-workflow-modular-architecture)

---

## The Enterprise Problem
Climate risk teams, NGOs, and emergency coordinators need rapid district-level flood triage that blends live hydrological telemetry with local infrastructure exposure (hospitals, shelters, population) and Standard Operating Procedures (SOPs).

However, monolithic AI prototypes break down in production for three reasons:
1. **Unpredictable Safety Thresholds:** Letting an LLM guess whether rainfall or river discharge is "severe" risks silent hallucinations on life-safety alerts.
2. **Runaway Inference Spend (No FinOps):** Routing every routine weather check through a heavyweight reasoning model burns budget with zero operational upside.
3. **Silent Operational Failures:** When an external weather/flood API times out inside a single monolithic flow, alerts drop silently with no Dead-Letter Queue (DLQ) or audit trail.

---

## Architectural Solution (3-Workflow Modular Design)
**Project Aegis** separates orchestration, audit logging, and failure recovery into three decoupled workflows:

1. **Main Orchestrator (`Project_Aegis_MultiAgent_Triage_v1`):**
   * **Parallel 3-Branch Fan-Out & Merge:** Concurrently fetches live 24h precipitation forecasts (**Open-Meteo Weather API**), live river discharge (**Open-Meteo GloFAS Flood API**), and structured **Emergency SOP Rules** before merging all feeds with district infrastructure baselines.
   * **Deterministic Hydrological Risk Engine:** JavaScript policy code calculates exact hazard ratios (`live_precip / critical_rain_threshold` and `live_discharge / critical_river_threshold`) to assign `LOW`, `MODERATE`, or `SEVERE` severity and bind the mandatory SOP (`SOP-LOW-01`, `SOP-MOD-02`, `SOP-SEV-03`).
   * **FinOps Tiered Model Routing:** Routine `LOW`/`MODERATE` runs route to **`TIER_1_FLASH_DIGEST`** (~$0.0004/run concise operational digest); only `SEVERE` threshold breaches escalate to **`TIER_2_REASONING_TACTICAL`** (~$0.0032/run full evacuation plan + mandatory **Commander HITL Approval Gate**).
2. **Reusable Audit & FinOps Sink (`Sub_Aegis_Audit_FinOps_Logger`):**
   * Standalone sub-workflow (`Execute Sub-Workflow`) invoked by both Tier-1 and Tier-2 paths to write standardized telemetry, severity, model tier, estimated USD cost, and commander decisions into `Aegis_Audit_FinOps_Log`.
3. **Global Error Circuit Breaker (`Global_Error_Circuit_Breaker`):**
   * Attached at the workflow settings level via n8n's `Error Trigger`. Captures API timeouts, rate limits, or runtime exceptions and logs execution metadata (`workflow_name`, `execution_id`, `failed_node`, `error_message`) into a `Dead_Letter_Queue`.

---

## Architecture Overview

```mermaid
flowchart TB
    A["Trigger: District Query<br/>e.g. DIST-01 Wayanad"] --> B["District Infra Baseline<br/>Hospitals | Shelters | Thresholds"]
    B --> C1["Branch 1: Live Open-Meteo<br/>24h Precipitation API"]
    B --> C2["Branch 2: Live Open-Meteo<br/>GloFAS River Flood API"]
    B --> C3["Branch 3: Emergency SOP<br/>Policy Rules Lookup"]
    C1 --> D["Merge Context Packet"]
    C2 --> D
    C3 --> D
    D --> E["Deterministic Risk & FinOps Scorer<br/>Hazard Ratios | SOP Binding | Cost Tier"]
    E --> F{"FinOps & Severity Router"}
    F -->|LOW / MODERATE| G["Tier 1: Flash Routine Digest<br/>~$0.0004 / run"]
    F -->|SEVERE| H["Tier 2: Tactical Evacuation Briefing<br/>~$0.0032 / run"]
    H --> I["Commander HITL Approval Gate<br/>Gmail Wait for Response"]
    G --> J[["Sub-Workflow:<br/>Sub_Aegis_Audit_FinOps_Logger"]]
    I --> J
    J --> K[("Aegis Audit & FinOps Log")]
    ERR[["Global_Error_Circuit_Breaker<br/>Error Trigger"]] -.-> DLQ[("Dead-Letter Queue")]
```

## Author
**Dheeraj Ravi** — Enterprise AI & Data Solutions Consultant | [LinkedIn](https://www.linkedin.com/in/dheerajravi995)

