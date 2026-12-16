# lean-six-sigma-operations-qms-quality-poc-engine
Closed-loop Lean Six Sigma DMAIC &amp; Poka-Yoke Proof-of-Concept Engine built with Python, SQLite Star Schema, Excel VBA, Power BI SPC Control Tower, and MS Project
# Lean Six Sigma & Operations Proof-of-Concept Engine

An end-to-end operational excellence, statistical process control (SPC), and error-proofing (Poka-Yoke) framework built using **Python**, **SQLite Star Schema**, **Excel VBA**, **Power BI**, and **MS Project**.

## Repository Structure
* `00_Control/Control.xlsx` — Single-source-of-truth parameter workbook (`ACTIVE`, `SPINE`, `FACTS`, `PLAN90`).
* `00_Master_PoC_Engine.ipynb` — Synthetic transaction generator (60-day dataset), SQLite star schema ETL, 3-sigma SPC calculator, and automated report generator.
* `03_Build/C.A.L.M_PokaYoke_Gate.xlsm` — Table-driven Excel VBA Variant-Array validation gate (`R01`–`R06`) with real-time `Audit_Log` quarantine.
* `PoC_Orchestrator_SOP_Checklist.xlsx` — End-to-end execution checklist with in-workbook setup/linking instructions and reusable tracking templates.
* `PoC_Engine_Setup_and_User_Guide_v1.pdf` — Step-by-step architecture and cross-file linking guide (`SOP-POC-001`).
* `Sample_Outputs/` — Generated DMAIC Executive Summary, Root Cause Analysis, L1–L3 Process Map, SQL Data Model, 90-Day MS Project Roadmap, and Power BI Control Tower visuals.

> **Note for Windows Excel Macro Users:** After downloading `.xlsm` files, right-click the file -> **Properties** -> check **Unblock** -> **OK** before clicking **Enable Content**.

---

## Author & License
**Tarun Sreeramulu** — Certified Lean Six Sigma Green Belt | PAHM  
Copyright © 2026 Tarun Sreeramulu. Released under the [MIT License](./LICENSE).
