# ADR-001: Modular Parallel Fan-Out, FinOps Tiered Routing & Circuit-Breaker Resilience for Geospatial Flood Triage

* **Status:** Accepted
* **Date:** December 2026
* **Author:** Dheeraj Ravi (Enterprise AI & Data Solutions Consultant)
* **Domain:** Geospatial Climate Risk Intelligence, Emergency Response Triage & FinOps AI Governance

---

## 1. Context & Problem Statement
Emergency response coordinators, NGOs, and infrastructure risk teams need timely district-level flood triage that combines live hydrological telemetry, critical infrastructure exposure (hospitals, shelters, population), and official Standard Operating Procedures (SOPs).

However, naïve LLM automation architectures fail in two predictable ways at enterprise scale:
1. **Runaway Token Spend & Latency:** Sending every routine, low-risk weather check through a heavyweight reasoning model wastes inference budget and slows operational alerting.
2. **Monolithic Fragility & Silent Failures:** Wiring ingestion, enrichment, AI synthesis, and audit logging into a single monolithic canvas creates maintenance bottlenecks—and when an external telemetry API times out or returns malformed data, alerts fail silently without an operational paper trail.

## 2. Architectural Decision
We decompose **Project Aegis** into **three modular, microservice-style workflows** governed by deterministic hydrological math and FinOps cost controls:

1. **Main Orchestrator (`Project_Aegis_MultiAgent_Triage_v1`):**
   * **Parallel Fan-Out & Merge:** Concurrently queries live precipitation forecasts (**Open-Meteo Weather API**), live river discharge (**Open-Meteo GloFAS Flood API**), and structured **Emergency SOP Rules** before merging all streams into a single context packet.
   * **Deterministic Hydrological Risk Engine (JavaScript Code Node):** Computes hard hazard ratios (`live_precip / critical_rain_threshold` and `live_discharge / critical_river_threshold`) to classify `LOW`, `MODERATE`, or `SEVERE` severity and bind the exact mandatory SOP (`SOP-LOW-01`, `SOP-MOD-02`, `SOP-SEV-03`)—**preventing LLM hallucination on life-safety thresholds**.
   * **FinOps Tiered Model Routing:** Routes routine `LOW`/`MODERATE` events to **`TIER_1_FLASH_DIGEST`** (~$0.0004/run concise digest) and reserves **`TIER_2_REASONING_TACTICAL`** (~$0.0032/run full evacuation briefing + mandatory **Commander HITL Approval Gate**) exclusively for `SEVERE` threshold breaches.
2. **Reusable Audit & FinOps Sink (`Sub_Aegis_Audit_FinOps_Logger`):**
   * Decoupled sub-workflow (`Execute Sub-Workflow`) invoked by both Tier-1 and Tier-2 branches to write standardized telemetry, severity, model tier, estimated USD cost, and commander decisions to a single immutable audit log.
3. **Production Error Circuit Breaker (`Global_Error_Circuit_Breaker`):**
   * Dedicated `Error Trigger` workflow attached at the orchestrator settings level. Captures any API timeout, rate-limit error, or runtime crash and writes execution metadata (`workflow_name`, `execution_id`, `failed_node`, `error_message`) into a `Dead_Letter_Queue` for immediate ops triage.

## 3. Alternatives Considered

| Option | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- |
| **A. Single Monolithic LLM Agent (LLM fetches APIs & decides severity)** | Fast initial prototype | Unpredictable severity thresholds; expensive reasoning calls on routine weather; single point of failure with no DLQ | **Rejected** |
| **B. Purely Rule-Based Alerting (No LLM)** | Deterministic and cheap | Produces rigid raw alerts; fails to synthesize multi-factor infrastructure exposure + SOP action plans for commanders | **Rejected** |
| **C. Modular Parallel Fan-Out + Deterministic Scoring + FinOps Tiered Routing + DLQ (Chosen)** | Deterministic safety thresholds, ~8x inference cost savings on routine runs, selective HITL for severe events, and zero silent failures | Requires orchestrating 3 modular workflows and maintaining explicit threshold baselines | **Accepted** |

## 4. Production Enterprise Scaling Path (Phase 2)
* **Spatial Data Plane:** Upgrade Google Sheets infrastructure baselines to **GCP BigQuery GIS** or **PostGIS** exposed via a **Model Context Protocol (MCP)** tool server for polygon-level building footprint intersection.
* **Policy RAG:** Move SOP rule lookup to a vector store (**Supabase `pgvector`** or **Vertex AI Vector Search**) to retrieve clauses across multi-page municipal disaster manuals with verbatim citations.
* **Automated Regression Evals:** Add an automated evaluation harness running historical extreme-weather payloads against the orchestrator to verify severity classification accuracy, SOP faithfulness, and token-cost ceilings before prompt/model updates.
