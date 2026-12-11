# TQM Course Project Review 1–4 Consolidation Report

**Course:** BBAT104 – Total Quality Management (Batch 2024–2025)  
**Student Name:** Himanshu Bhardwaj  
**Roll Number:** 2410301028  
**Serial No.:** 27  
**Branch / Section:** CSE – A  
**Allotted Project:** Parking Management System — `[Q03: Improve Usability]`  
**GitHub Repository:** `https://github.com/bhardwajhimanshu8958-wq/BBAT104_TQM_2410301028`

---

## 1. Review 1 & Review 2 Corrections & Incorporations

All requirements, architectural refinements, and Q03 usability enhancements from **Review 1** and **Review 2** have been verified against the live codebase (`backend/`, `frontend/index.html`, `docs/`):

| Review Stage | Scope / Feedback Incorporated | Verification Artifact |
|---|---|---|
| **Review 1** | IEEE-830 SRS, OOD Vehicle-to-Stall Matrix, 2-Portal RBAC (`ADMIN` & `OPERATOR`), Concurrency Lock (`RLock` + `with_for_update`), SQLite WAL | [docs/SRS.md](../docs/SRS.md), [docs/SYSTEM_ARCHITECTURE.md](../docs/SYSTEM_ARCHITECTURE.md), [backend/models.py](../backend/models.py) |
| **Review 1 Sync** | Aligned tiered tariff documentation in `SRS.md` and `SYSTEM_ARCHITECTURE.md` with seeded backend rates (`₹40` / `₹35` / `₹25`, `1.5x` overstay, `₹500` lost ticket) | [backend/main.py](../backend/main.py) (`seed_database`, `calculate_ticket_fee`) |
| **Review 2 UX Fix** | **Retired 3rd Portal (`CUSTOMER`) & Guided 3-Step Entry/Exit**: Removed separate driver portal; streamlined into **Admin Portal** & **Gate Operator Portal** with `#inboundStallSelect`, Entry Ticket Slip, unified Plate/Ticket exit scan, stale ticket reconciliation, and Operator Live Lot Map | [frontend/index.html](../frontend/index.html), [backend/main.py](../backend/main.py) |
| **Review 2 (Q03-1)** | **Dark Mode**: Persistent Dark/Light mode toggle (`toggleThemeMode()`) saved via `localStorage('ui_mode')` | [frontend/index.html](../frontend/index.html) |
| **Review 2 (Q03-2)** | **Custom Themes**: 3 industrial palettes (`Siemens Slate`, `Bosch Amber`, `Emerald Eco`) via `setThemePalette()` & CSS custom properties | [frontend/index.html](../frontend/index.html) |
| **Review 2 (Q03-3)** | **Dashboard Overview**: Sticky glanceable KPI telemetry strip (`updateUnifiedKpiStrip()`) with live occupancy bar, status pills, revenue, and gate state | [frontend/index.html](../frontend/index.html) |
| **Review 2 (Q03-4)** | **Search Filters**: Real-time multi-criteria search & filters (plate, stall, vehicle category, status, match badge, and empty-state reset) | [frontend/index.html](../frontend/index.html) |
| **Review 2 (Q03-5)** | **Calendar**: Audit Ledger & Shift Reconciliation calendar picker (`Today`, `Yesterday`, `Last 7 Days`) querying `/api/admin/audit-ledger` | [frontend/index.html](../frontend/index.html), [backend/main.py](../backend/main.py) |

---

## 2. Review 3 & Review 4 TQM Deliverables

### 2.1 Stakeholder Analysis Excel Sheet
* **File:** [Stakeholder_Analysis_2410301028.xlsx](../tqm/Stakeholder_Analysis_2410301028.xlsx)
* **Sheets Included:**
  1. `Stakeholder_Register` — 10 stakeholders (`SH-01` to `SH-10`) scored on Power (1–5) and Interest (1–5) with formula-calculated Priority Score (`P × I`) and Power-Interest Quadrant (`IF(AND(...))`).
  2. `Power_Interest_Matrix` — Formula-driven quadrant distribution (`5` Manage Closely, `1` Keep Satisfied, `3` Keep Informed, `1` Monitor; Avg Priority Score = `15.9`, Peak = `25`) + Q03 Feature-to-Stakeholder Alignment + Column Chart.
  3. `Communication_Plan` — Channels, cadence, owners, artifacts, and PDCA continuous-improvement feedback loops.

### 2.2 FMEA (Failure Mode and Effects Analysis) Excel Sheet with Calculated RPN
* **File:** [FMEA_Risk_Analysis_2410301028.xlsx](../tqm/FMEA_Risk_Analysis_2410301028.xlsx)
* **Sheets Included:**
  1. `FMEA_Master_Matrix` — 16 failure modes (`FM-01` to `FM-16`) mapped directly against **12 individual project modules & code processes** (`M1`–`M12`) with live Excel formulas for `Initial RPN = S × O × D`, `Initial Risk Level`, `Residual RPN = S' × O' × D'`, `Residual Risk Level`, and `RPN Reduction (%)`.
  2. `Module_Risk_Summary` — Dynamic `COUNTIF` / `SUMIF` / `AVERAGEIF` module-level aggregation and embedded **Initial vs Residual RPN Column Chart**.
  3. `FMEA_Rating_Scales` — 1–10 Severity, Occurrence, and Detection scoring criteria and action thresholds.

**Key FMEA Metrics (Verified from Excel):**
* **Total Failure Modes Analyzed:** `16` across `12` system & Q03 usability modules (`100%` mitigated)
* **Critical Initial Risks (`RPN >= 200`):** `5` (`FM-01`–`FM-05`) | **High+Critical (`RPN >= 120`):** `15`
* **Portfolio Average Initial RPN:** `166.6` → **Average Residual RPN:** `19.1` (**`88.5%`** overall risk reduction)

| FMEA ID | Module | Process | Initial RPN | Residual RPN | Reduction | Implemented Code Control |
|---|---|---|---:|---:|---:|---|
| `FM-01` | M2: Reservation & Concurrency | `POST /api/operator/check-in` & `/demo/concurrency-attempt` | **324** (Critical) | **18** (Low) | 94.4% | `threading.RLock` + `with_for_update()` + `409 Conflict` |
| `FM-02` | M7: Database & Persistence | `database.py` SQLite Engine | **240** (Critical) | **32** (Low) | 86.7% | `PRAGMA journal_mode=WAL`, `busy_timeout=5000` |
| `FM-03` | M1: Authentication & RBAC | `require_role()` & 2-Portal Login | **216** (Critical) | **18** (Low) | 91.7% | HS256 JWT + BCrypt + 2-portal `require_role` (`403`) |
| `FM-04` | M3: OOD Vehicle Compatibility | `is_vehicle_compatible()` | **200** (Critical) | **16** (Low) | 92.0% | `VEHICLE_SPOT_COMPATIBILITY` matrix (`400 Size Mismatch`) |
| `FM-05` | M5: Tariff, Billing & POS | `/api/operator/scan-fee` & `/check-out` | **200** (Critical) | **16** (Low) | 92.0% | Ticket/Plate lookup, startup stale-ticket cleanup, duplicate entry guard |

### 2.3 House of Quality (HOQ / QFD Matrix) Excel Sheet
* **File:** [House_of_Quality_HOQ_2410301028.xlsx](../tqm/House_of_Quality_HOQ_2410301028.xlsx)
* **Sheets Included:**
  1. `HOQ_Matrix` — Full 6-Room QFD Matrix:
     * **Room 1 (WHATs):** 10 Customer Requirements (`CR-01` to `CR-10`) prioritizing Q03 Usability features and core reliability/billing/safety.
     * **Room 2 (HOWs):** 10 Engineering Characteristics (`TR-01` to `TR-10`) with improvement directions (`↑`, `↓`, `◎`).
     * **Room 3 (Relationship Matrix):** Strong (`9`), Moderate (`3`), Weak (`1`) weights.
     * **Room 4 (Roof):** Correlation synergy & trade-off analysis (`++`, `+`, `-`).
     * **Room 5 (Competitive Benchmark):** AS-PMS `[Q03]` (`5.0` avg) vs Manual Register (`1.3` avg) vs Legacy Toll App (`2.5` avg).
     * **Room 6 (Bottom Room):** Formula-calculated Absolute Importance (`SUMPRODUCT`), Relative Weight (`%`), `RANK`, and target specifications.
  2. `Technical_Priority_Chart` — Ranked engineering priorities and embedded Column Charts for Technical Importance and Competitive Benchmarking.

**Top 5 Engineering Priorities from HOQ:**
1. **`TR-10`**: Sub-100ms FastAPI & Clean 2-Portal UX — Importance **`115`** (`14.0%`)
2. **`TR-03`**: Sticky KPI Telemetry Dashboard (`Q03`) — Importance **`112`** (`13.6%`)
3. **`TR-04`**: Multi-Criteria Instant Search & Filters (`Q03`) — Importance **`91`** (`11.1%`)
4. **`TR-08`**: 2-Portal RBAC & OOD Matrix Guard — Importance **`87`** (`10.6%`)
5. **`TR-06`**: Pessimistic Concurrency Lock (`RLock` + SQLite WAL) — Importance **`80`** (`9.7%`)
