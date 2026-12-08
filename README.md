# Commercial Plumbing & Mechanical Bid Estimating Excel Template & Project Tracking Toolkit

<img width="1218" height="790" alt="Commercial Plumbing and Mechanical Bid Estimating Excel Workbook Overview" src="https://github.com/user-attachments/assets/d958ab70-96c7-4ee4-acf8-d2ec0878f984" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Format: Excel Workbook + Browser Trial](https://img.shields.io/badge/Format-Excel%20Workbook%20%2B%20Browser%20Trial-informational.svg)](#browser-demo-vs-full-excel-workbook-at-a-glance)
[![Tool Type: MEP Estimating + Bid Tracking](https://img.shields.io/badge/Tool%20Type-MEP%20Estimating%20%2B%20Bid%20Tracking-success.svg)](#what-it-helps-you-track)

**A structured commercial plumbing estimating spreadsheet and mechanical contractor bid management Excel workbook.** Built for MEP (Mechanical, Electrical, and Plumbing) estimators, commercial plumbing contractors, and preconstruction teams, this toolkit turns raw quantity takeoff data into a traceable direct cost build-up, governed commercial pricing baseline, and multi-project bid pipeline dashboard—offline in Excel, without recurring software subscriptions.

Unlike ad-hoc bid sheets where engineering quantities and pricing markups get tangled in the same cells, this workbook enforces a strict separation between **project takeoff facts**, **centralized commercial assumptions**, and **automated calculation outputs**.

> **Try the workflow:** [Open the interactive browser trial experience](https://hyvoid.github.io/commercial-plumbing-estimating/) — Explore a representative commercial plumbing and mechanical estimating flow in your browser. This browser experience demonstrates how the estimating logic works; it does not include the full multi-tab Excel analysis, reusable trade libraries, or permanent bid-tracking workbook capabilities.
>
> **Use the full Excel workbench:** [Get the Commercial Plumbing & Mechanical Estimating Excel Workbook](https://www.theseusworkshop.com/l/sbazzz?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=commercial-hvac-plumbing-estimating) — Full offline `.xlsx` template for permanent job costing and multi-tender pipeline tracking, backed by a 30-day, no-questions-asked money-back guarantee.

---

## Browser Demo vs. Full Excel Workbook at a Glance

This product provides one complete offline Excel estimating workbook alongside an interactive browser trial experience on GitHub Pages. The browser demo lets you step through a representative MEP cost build-up to evaluate the methodology before deciding whether the full Excel workbook fits your bidding workflow.

| Capability / Component | Browser Demo (GitHub Pages Trial) | Full Excel Workbook (`.xlsx`) |
|---|---|---|
| **Best For** | Evaluating the estimating workflow and cost build-up logic in a browser | Permanent offline MEP bid estimating, commercial job costing, and multi-project tender tracking |
| **Access & Commercial Terms** | Free interactive browser walkthrough; no signup or installation required | One-time purchase via Theseus Workshop (30-day money-back guarantee) |
| **Offline Use & Data Handling** | Runs in browser; intended for synthetic/sample testing only (see [Privacy & Data Handling Notice](#privacy--data-handling-notice)) | Runs locally offline in Microsoft Excel; all project files stay on your own machine |
| **Save & Reuse Across Tenders** | Limited to previewing a representative workflow; not designed for permanent job archiving | Full local file saving, project-level reuse, and ongoing tender portfolio management |
| **Centralized Commercial Assumptions (`02_Assumptions`)** | Representative parameter preview | Full master control sheet for currency, overhead, target markup, contingency, standard trade labor rates, and equipment rates |
| **Project Master & Takeoff Layer (`03_Project_Setup`, `04_Quantity_Takeoff`)** | Guided sample inputs | Structured project registry linked by `Project ID` to line-item MEP quantity takeoffs with automated trade-to-labor-rate lookup |
| **Automated Calculation Engine (`05_Estimate_Engine`)** | Simplified web demonstration of the cost chain | Formula-only dynamic-array calculation layer (`MAP`, `LAMBDA`, `XLOOKUP`, `IF`) separating direct costs from overhead, contingency, and markup |
| **Project Bid Summary (`06_Bid_Summary`)** | Illustrative cost summary | Automated project-level cost aggregation and commercial breakdown filtered by selected `Project ID` |
| **Portfolio Bid Pipeline & Dashboard (`07_Bid_Tracker`, `08_Dashboard`)** | — | Multi-project bid status tracking (`Draft`, `Submitted`, `Won`, `Lost`, `Pending`), win-rate analytics, and management KPI dashboard |

- **Explore the methodology first:** [Launch the Browser Trial Experience](https://hyvoid.github.io/commercial-plumbing-estimating/)
- **Deploy on real tenders:** [Get the Full Excel Workbook](https://www.theseusworkshop.com/l/sbazzz?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=commercial-hvac-plumbing-estimating)

---

## What It Helps You Track

Instead of scattering manual rates and hardcoded formulas across disconnected tabs, the Excel workbook maps recurring mechanical and plumbing bidding pain points directly to governed calculations and decision views:

| User Question / Bidding Pain Point | What the Workbook Handles | Result or Decision Supported |
|---|---|---|
| **Blind Bid Totals** — *What is actually driving our final tender price?* | Separates direct material, direct labor, equipment/subcontract cost, overhead, contingency, and markup inside `05_Estimate_Engine`. | Transparent project-level cost build-up where every dollar in the final bid traces back to a specific cost layer. |
| **Disconnected Takeoffs** — *Which quantities belong to which project and trade?* | Links `Project ID`, `Division / Trade`, item description, unit, quantity, material rate, labor-hours-per-unit, and equipment rate in `04_Quantity_Takeoff`. | Permanent audit trail connecting engineering takeoff quantities directly to commercial pricing outputs. |
| **Outdated Trade Labor Costs** — *Are we applying current trade hourly rates consistently?* | Maintains standard HVAC and plumbing trade labor rates in `02_Assumptions` and applies them automatically via formula lookup. | Consistent labor costing across all divisions; updating a trade rate once updates every linked takeoff line. |
| **Broken Pricing Formulas** — *Did a last-minute margin edit corrupt the sheet?* | Controls overhead, contingency, and target markup centrally in `02_Assumptions`, keeping `05_Estimate_Engine` strictly calculation-only. | Safe, rapid commercial pricing adjustments right before bid submission without overwriting line-item formulas. |
| **Lost Bid History** — *How much work is pending, won, or lost across tenders?* | Consolidates project bids and controlled status values (`Draft`, `Submitted`, `Won`, `Lost`, `Pending`) in `07_Bid_Tracker`. | Portfolio-level pipeline visibility, awarded tender value, lost opportunities, and historical win-rate analytics. |
| **No Executive Overview** — *How healthy is our overall bidding pipeline?* | Aggregates project summaries in `06_Bid_Summary` and management KPIs in `08_Dashboard` directly from the single calculation engine. | Decision-ready management view of active bids, cost composition, and commercial bid structure. |

---

## Quick Start Workflow

Follow these four steps in the Excel workbook to turn raw piping, ductwork, and equipment takeoffs into an auditable bid baseline and live pipeline tracker.

### Step 1: Set Commercial Assumptions (`02_Assumptions`)
Configure your global commercial controls in one place before pricing any project: Currency Symbol, Overhead Rate, Target Markup, Contingency Rate, Standard Trade Labor Rates, and Standard Equipment Rates. *Keep commercial policy in this tab rather than typing rates into individual estimate formulas.*

### Step 2: Create the Project Record (`03_Project_Setup`)
Register each tender by entering `Project ID`, Project Name, Client Name, Bid Date, Lead Estimator, and Bid Status (`Draft`, `Submitted`, `Won`, `Lost`, or `Pending`). The **`Project ID`** serves as the primary key linking your project metadata to quantity takeoffs, bid summaries, and pipeline reports.

### Step 3: Enter the MEP Quantity Takeoff (`04_Quantity_Takeoff`)
Log your engineering facts line by line: `Project ID`, `Division / Trade`, Item Description, Unit, Quantity, Material Unit Rate, Labor Hours / Unit, and Equipment Unit Rate. The **Applied Labor Rate** populates automatically from your Step 1 trade-rate table—no manual rate entry required.

### Step 4: Review Bid Pricing & Track the Pipeline (`05_Estimate_Engine` → `06_Bid_Summary` → `07_Bid_Tracker` → `08_Dashboard`)
Let `05_Estimate_Engine` calculate direct material, labor, equipment, overhead, contingency, markup, and final line-item bids automatically. Then inspect:
- **`06_Bid_Summary`** for a selected project's complete cost structure and commercial margins.
- **`07_Bid_Tracker`** to update bid statuses and monitor awarded value and win rate across all tenders.
- **`08_Dashboard`** for management-level pipeline and cost-composition visibility.

> **Browser Trial vs. Excel Workbook Scope:** In the [Browser Trial Experience](https://hyvoid.github.io/commercial-plumbing-estimating/), you can explore a representative input-to-pricing sequence to see how engineering quantities flow through commercial assumptions into a bid build-up. Full multi-project records (`03_Project_Setup`), reusable trade libraries (`02_Assumptions`), persistent takeoffs (`04_Quantity_Takeoff`), project summaries (`06_Bid_Summary`), and multi-tender tracking (`07_Bid_Tracker`, `08_Dashboard`) require the [Full Excel Workbook](https://www.theseusworkshop.com/l/sbazzz?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=commercial-hvac-plumbing-estimating).

---

## The Business Logic & Methodology

### The Industry Logic Behind Commercial MEP Bid Estimating (and 3 Costly Blind Spots)

Commercial estimating rarely fails because an estimator cannot multiply quantity by unit rate. It becomes unreliable when **engineering facts, commercial assumptions, and final pricing decisions get mixed together**.

> **Core Principle:** Engineering facts should be entered once. Commercial assumptions should be controlled centrally. The construction calculation must remain reproducible.

For example, a takeoff line such as `4" Copper Pipe Type L` carries its project ID, trade, unit, quantity, material unit rate, labor hours per unit, and equipment/subcontract rate as measurable engineering facts. The calculation engine converts those facts into direct costs first, then layers operational overhead, risk contingency, and commercial markup in a clear, auditable chain:

```text
MEP Quantity Takeoff
      ↓
Base Material / Labor / Equipment Cost
      ↓
Direct Construction Cost
      ↓
Operational Overhead
      ↓
Risk Contingency
      ↓
Commercial Markup
      ↓
Final Bid Submission
```

When estimators skip this separation, three recurring blind spots distort bid decisions:

1. **Blind Spot 1 — The Single-Number Bid ("Blended Selling Price")**
   - **What happens in practice:** A bid is reviewed and submitted based primarily on the final total and an informal sense of whether the number "feels competitive."
   - **Why it fails:** Direct production costs (material, labor, equipment) are blended with overhead recovery, risk contingency, and target profit. You cannot see whether a price swing came from a supplier copper quote, labor-hour productivity, or an omitted risk allowance.
   - **Consequence:** Bids appear competitive only because operating overhead or risk contingency was understated, omitted, or inconsistently applied across sections.
   - **How this workbook addresses it:** `05_Estimate_Engine` explicitly separates Direct Material, Direct Labor, Direct Equipment, Direct Cost Subtotal, Overhead Allocation, Contingency Amount, Markup Amount, and Final Bid on every line item.

2. **Blind Spot 2 — Uncontrolled Trade-to-Labor Matching ("Stale Labor Rate Drift")**
   - **What happens in practice:** Labor costs look competitive on a mixed plumbing and HVAC project, supporting a lower target selling price.
   - **Why it fails:** Labor quantity (`Labor Hours / Unit`) and labor price (`Hourly Rate`) are independent variables. Manually typing hourly rates across hundreds of rows frequently leaves specialized plumbing, sheet metal, or mechanical piping lines carrying generic or outdated rates.
   - **Consequence:** Direct labor exposure is silently understated even when takeoff quantities and labor-hour productivity factors are accurate.
   - **How this workbook addresses it:** Trade-to-rate mapping lives centrally in `02_Assumptions`, and `04_Quantity_Takeoff` derives `Applied Labor Rate` automatically from `Division / Trade` using dynamic `MAP` / `LAMBDA` / `XLOOKUP` formulas.

3. **Blind Spot 3 — Isolated Estimate Files ("Pipeline Blindness")**
   - **What happens in practice:** Estimators save each tender as an isolated workbook. When leadership asks how much work is currently being pursued or what the team's hit rate is, someone has to manually open files and compile a summary.
   - **Why it fails:** An estimate answers a *project-level pricing question*; a bid tracker answers a *portfolio-level commercial question*. Treating estimates as disconnected files breaks the link between pricing and commercial outcomes.
   - **Consequence:** Management lacks reliable visibility into pending bid volume, awarded value, lost tenders, and actual win rate.
   - **How this workbook addresses it:** `03_Project_Setup` enforces controlled bid statuses (`Draft`, `Submitted`, `Won`, `Lost`, `Pending`) tied to `Project ID`, feeding `07_Bid_Tracker` and `08_Dashboard` automatically from the same estimate outputs.

---

### Why Separating Facts from Commercial Assumptions Sounds Simple — But Breaks Down in DIY Spreadsheets

Keeping direct costs, trade rates, and commercial markups separate looks straightforward on a five-line quote. On real commercial plumbing and mechanical bids—spanning multiple divisions, shifting vendor quotes, last-minute margin revisions, and concurrent tenders—several interacting factors cause manual spreadsheets to break down:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Trade-to-Labor Rate Synchronization** | Hourly rates are typed directly into rows; when union, crew, or trade rates change, stale rates remain buried in older line items. | Centralizes standard trade rates in `02_Assumptions!B11:C20` and auto-populates `Applied Labor Rate` in `04_Quantity_Takeoff` via `MAP`/`LAMBDA`/`XLOOKUP`. |
| **Compounding Commercial Layers** | Overhead, contingency, and markup are hardcoded inside ad-hoc formulas (`=G2*1.10`) or applied on inconsistent bases across tabs. | Enforces one transparent sequence (`Direct Cost` → `Overhead` → `Contingency` → `Markup`) referencing locked parameter cells (`02_Assumptions!$B$5:$B$7`). |
| **Growing Takeoff Line Counts** | Copying formulas down hundreds of rows introduces missed rows, broken relative references, or inconsistent rounding. | Uses dynamic-array spill formulas in `04_Quantity_Takeoff` and `05_Estimate_Engine` (`A2:A1000`) configured once in the top row. |
| **Input vs. Formula Overwrites** | Last-minute bid adjustments get typed directly over calculated totals, destroying auditability for future revisions or post-award review. | Separates manual input sheets (`03_Project_Setup`, `04_Quantity_Takeoff`) from a strictly calculation-only `05_Estimate_Engine` with visual color coding (blue inputs, gray formulas, yellow parameters). |
| **Project-Key Referential Integrity** | Multi-project tabs drift out of sync when project names are retyped slightly differently across takeoff and summary sheets. | Uses `Project ID` as a single primary key connecting `03_Project_Setup`, `04_Quantity_Takeoff`, `05_Estimate_Engine`, `06_Bid_Summary`, `07_Bid_Tracker`, and `08_Dashboard`. |
| **Post-Submission Status Tracking** | Bid totals sit in estimating folders while win/loss tracking happens in a separate spreadsheet that quickly falls behind revised bid values. | Connects `05_Estimate_Engine` totals directly to controlled project statuses in `07_Bid_Tracker` and `08_Dashboard` without duplicating calculations. |

---

### Everyday DIY Estimating Spreadsheets vs. This Workbook

Manual spreadsheets can work well for quick, one-off quotes. The difference becomes clear when you need repeatable, auditable pricing across multiple commercial tenders:

| Real-World Estimating Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
|---|---|---|
| **Revising Overhead or Markup Before Submission** | Hunt through formula columns or adjust a manual bottom-line plug, risking broken links or hidden discrepancies. | Update `Overhead Rate`, `Contingency Rate`, or `Target Markup` once in `02_Assumptions`; every line item and project summary recalculates automatically. |
| **Auditing a Bid with a Senior Estimator or PM** | Click through individual cells to decipher which rates are supplier quotes, which are standard trade assumptions, and where margin was added. | Inspect `06_Bid_Summary` for the full cost-layer share (material, labor, equipment, overhead, contingency, markup) backed by traceable line items in `04_Quantity_Takeoff` and `05_Estimate_Engine`. |
| **Maintaining Standard Trade Labor Rates** | Copy rates from a previous job's spreadsheet, increasing the risk of carrying forward outdated hourly rates. | Maintain one master trade-rate table in `02_Assumptions` that feeds every matching `Division / Trade` automatically. |
| **Tracking Active Bids & Win Rate** | Maintain a separate bid log by manually re-entering final totals whenever an addendum or revision changes a quote. | Pulls project bid totals directly from `05_Estimate_Engine` into `07_Bid_Tracker` and `08_Dashboard`, keeping pipeline value and win rate aligned with the latest estimate. |

---

## Who This Toolkit Is Built For (Roles & Supported Scenarios)

### Intended Users
- **Mechanical Estimators (HVAC Bidding):** Price ductwork, RTUs, piping, and mechanical equipment in a clean Excel structure that separates takeoff quantities from commercial markup rules.
- **Commercial Plumbing Contractors (Plumbing Takeoffs):** Apply standardized trade labor rates consistently across linear feet of copper, PVC, fixtures, and specialty assemblies without rebuilding formulas per job.
- **Construction Project Managers (Bid Tracking):** Monitor multiple active tenders across `Draft`, `Submitted`, `Won`, `Lost`, and `Pending` states with portfolio-level awarded value and win-rate visibility.
- **Preconstruction Managers (MEP Estimating Governance):** Standardize how estimating teams separate supplier material quotes, labor productivity assumptions, overhead, contingency, and target markup.

### Supported Scenarios vs. Scope Boundaries
- **Well suited for:** Commercial plumbing, HVAC, and mechanical subcontract bid estimating; multi-project tender pipeline tracking; estimators using modern Microsoft Excel (Microsoft 365 / Excel supporting dynamic array functions `MAP`, `LAMBDA`, and `XLOOKUP`) who want an offline, subscription-free workbook.
- **Outside current scope (requires separate tools or adaptation):** Automated blueprint PDF/CAD quantity extraction (enter measured takeoff quantities from your takeoff tool into `04_Quantity_Takeoff`), live ERP/supplier price-book API feeds, post-award progress billing or job-cost accounting, and legacy Excel versions that do not support `MAP`, `LAMBDA`, or `XLOOKUP`.

---

## Technical Details

<details>
<summary>Workbook architecture, worked example, formula reference, validation rules, implementation notes, and reproducibility checklist</summary>

### Workbook Architecture & Data Flow

The Excel workbook is organized into a one-directional dependency chain so management views never become disconnected second models:

```text
02_Assumptions (Commercial Policy & Standard Trade/Equipment Rates)
        │
        ▼
03_Project_Setup (Project ID Master & Controlled Bid Status)
        │
        │ Project ID
        ▼
04_Quantity_Takeoff (Engineering Facts + Automated Applied Labor Rate)
        │
        │ Project ID
        ▼
05_Estimate_Engine (Calculation-Only Direct & Commercial Cost Layers)
        │
        ├────────► 06_Bid_Summary (Selected Project Cost Breakdown)
        ├────────► 07_Bid_Tracker (Portfolio Pipeline & Win-Rate View)
        └────────► 08_Dashboard (Executive Management View)
```

**Visual input convention:** Blue cells represent manual user inputs, gray cells represent formula-generated outputs, and yellow cells represent centralized parameter controls.

**Browser Demo technical boundary:** The GitHub Pages browser trial (`https://hyvoid.github.io/commercial-plumbing-estimating/`) implements a lightweight client-side walkthrough of the cost build-up logic for evaluation purposes. It does not replicate the multi-sheet Excel architecture, dynamic-array calculation engine, or persistent multi-project tracking workbooks documented below.

---

### Illustrative Worked Example

Consider a commercial mechanical project line item with the following takeoff inputs:

| Input | Value |
|---|---:|
| Project ID | `PRJ-2026-014` |
| Division / Trade | `Plumbing-Piping` |
| Item | `4" Copper Pipe Type L` |
| Quantity | `1,200 LF` |
| Material Unit Rate | `$18.50 / LF` |
| Labor Hours / Unit | `0.12 hr / LF` |
| Applied Labor Rate (lookup) | `$48.00 / hr` |
| Equipment Unit Rate | `$1.50 / LF` |

**Direct cost build-up:**
- Direct Material Cost: `1,200 × $18.50 = $22,200.00`
- Direct Labor Cost: `1,200 × 0.12 × $48.00 = $6,912.00`
- Direct Equipment Cost: `1,200 × $1.50 = $1,800.00`
- **Direct Cost Subtotal:** `$22,200.00 + $6,912.00 + $1,800.00 = $30,912.00`

**Commercial adjustments** (assuming Overhead = `10%`, Contingency = `5%`, Target Markup = `15%` in `02_Assumptions`):
- Overhead: `$30,912.00 × 10% = $3,091.20`
- Contingency: `($30,912.00 + $3,091.20) × 5% = $1,700.16`
- Markup: `($30,912.00 + $3,091.20 + $1,700.16) × 15% = $5,355.50`
- **Line Item Final Bid:** `$30,912.00 + $3,091.20 + $1,700.16 + $5,355.50 = $41,058.86`

**Resulting traceable cost structure:**

| Cost Layer | Amount | Share of Final Bid |
|---|---:|---:|
| Direct Material | $22,200.00 | 54.09% |
| Direct Labor | $6,912.00 | 16.84% |
| Direct Equipment | $1,800.00 | 4.38% |
| Overhead | $3,091.20 | 7.53% |
| Contingency | $1,700.16 | 4.14% |
| Markup | $5,355.50 | 13.05% |
| **Final Bid** | **$41,058.86** | **100.00%** |

---

### Formula Reference

#### `02_Assumptions` — Global Commercial Parameters

| Cell / Range | Parameter | Purpose |
|---|---|---|
| `B4` | Currency Symbol | Controls global currency presentation |
| `B5` | Overhead Rate | Controls overhead allocation |
| `B6` | Target Markup | Controls commercial markup |
| `B7` | Contingency Rate | Controls risk allowance |
| `B11:B20` | Trade Name | Standard trade lookup keys |
| `C11:C20` | Labor Rate / Hr | Standard labor cost rates |
| `E11:E20` | Equipment Type | Standard equipment categories |
| `F11:F20` | Equipment Rate / Hr | Standard equipment rates |

*Rule:* Downstream calculation formulas reference these parameter cells rather than hardcoding rates (for example, `=G2*'02_Assumptions'!$B$5` instead of `=G2*10%`).

#### `04_Quantity_Takeoff` — Trade-Based Labor Rate Lookup (`H2`, spilling `H2:H1000`)

```excel
=MAP(
    B2:B1000,
    LAMBDA(
        trade,
        IF(
            trade="",
            "",
            XLOOKUP(
                trade,
                '02_Assumptions'!$B$11:$B$20,
                '02_Assumptions'!$C$11:$C$20,
                '02_Assumptions'!$C$11
            )
        )
    )
)
```

#### `05_Estimate_Engine` — Calculation-Only Cost Chain

- **Source Data Inheritance (`Project ID`, `Division`, `Item Description`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    '04_Quantity_Takeoff'!A2:C1000
)
```

- **Direct Material Cost (`D2:D1000` — `Quantity × Material Unit Rate`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    '04_Quantity_Takeoff'!E2:E1000
    * '04_Quantity_Takeoff'!F2:F1000
)
```

- **Direct Labor Cost (`E2:E1000` — `Quantity × Labor Hours / Unit × Applied Labor Rate`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    '04_Quantity_Takeoff'!E2:E1000
    * '04_Quantity_Takeoff'!G2:G1000
    * '04_Quantity_Takeoff'!H2:H1000
)
```

- **Direct Equipment Cost (`F2:F1000` — `Quantity × Equipment Unit Rate`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    '04_Quantity_Takeoff'!E2:E1000
    * '04_Quantity_Takeoff'!I2:I1000
)
```

- **Direct Cost Subtotal (`G2:G1000`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    D2:D1000 + E2:E1000 + F2:F1000
)
```

- **Overhead Allocation (`H2:H1000` — `Direct Cost Subtotal × Overhead Rate`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    G2:G1000 * '02_Assumptions'!$B$5
)
```

- **Contingency Amount (`I2:I1000` — `(Direct Cost + Overhead) × Contingency Rate`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    (G2:G1000 + H2:H1000) * '02_Assumptions'!$B$7
)
```

- **Markup Amount (`J2:J1000` — `(Direct Cost + Overhead + Contingency) × Target Markup`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    (G2:G1000 + H2:H1000 + I2:I1000) * '02_Assumptions'!$B$6
)
```

- **Line Item Final Bid (`K2:K1000`):**
```excel
=IF(
    '04_Quantity_Takeoff'!A2:A1000="",
    "",
    G2:G1000 + H2:H1000 + I2:I1000 + J2:J1000
)
```

#### `06_Bid_Summary` — Project-Level Aggregation Pattern

Aggregates each cost layer from `05_Estimate_Engine` for a selected `Project ID` (illustrative `SUMIFS` pattern representing the sheet's aggregation logic):

```excel
=SUMIFS(
    '05_Estimate_Engine'!$G:$G,
    '05_Estimate_Engine'!$A:$A,
    Selected_Project_ID
)
```

The same `SUMIFS` pattern applies across Direct Material, Direct Labor, Direct Equipment, Direct Cost Subtotal, Overhead Allocation, Contingency Amount, Markup Amount, and Final Bid.

#### `07_Bid_Tracker` & `08_Dashboard` — Pipeline Aggregation Logic

Controlled statuses: `Draft`, `Submitted`, `Won`, `Lost`, `Pending`. Intended KPI calculation patterns consuming project master status and `05_Estimate_Engine` outputs:

```excel
Active / Open Bids = COUNTIFS(Bid_Status_Range, "Submitted") + COUNTIFS(Bid_Status_Range, "Pending") + COUNTIFS(Bid_Status_Range, "Draft")
Won Value          = SUMIFS(Final_Bid_Range, Bid_Status_Range, "Won")
Won Count          = COUNTIFS(Bid_Status_Range, "Won")
Lost Count         = COUNTIFS(Bid_Status_Range, "Lost")
Win Rate           = IFERROR(Won_Count / (Won_Count + Lost_Count), 0)
```

---

### Validation Rules

| Field | Rule | Error Behavior |
|---|---|---|
| `Project ID` | Must identify the project master record in `03_Project_Setup`. | Unmatched project IDs create broken project-to-takeoff links and unreliable summaries. |
| `Project Name` | Entered as project master data. | Missing name weakens project-level reporting and identification. |
| `Client Name` | Entered as project master data. | Missing client information limits client-level review. |
| `Bid Date` | Valid date in `YYYY-MM-DD` format. | Invalid dates compromise bid scheduling and period analysis. |
| `Estimator` | Text field identifying the responsible estimator. | Missing ownership weakens review accountability. |
| `Bid Status` | Controlled values: `Draft`, `Submitted`, `Won`, `Lost`, `Pending`. | Non-standard values break consistent pipeline grouping and win-rate calculations. |
| `Division / Trade` | Should correspond to the standard trade list in `02_Assumptions`. | Unmatched values fall back to the default lookup rate (`'02_Assumptions'!$C$11`). |
| `Item Description` | Required descriptive takeoff text. | Missing descriptions reduce auditability of line-level estimates. |
| `Unit` | Valid estimating unit such as `LF`, `EA`, or `SQFT`. | Incorrect units invalidate the quantity-to-rate relationship. |
| `Quantity` | Numeric measured takeoff quantity. | Blank or invalid quantities prevent meaningful direct-cost calculation. |
| `Material Unit Rate` | Numeric material cost basis. | Missing or incorrect rates distort direct material cost. |
| `Labor Hours / Unit` | Numeric labor-effort assumption. | Missing or incorrect hours distort direct labor cost. |
| `Applied Labor Rate` | Formula-generated from centralized trade labor-rate table. | Unexpected rates should trigger review of the trade mapping and assumptions table. |
| `Equipment Unit Rate` | Numeric equipment or subcontract cost basis. | Missing values produce incomplete equipment/subcontract exposure. |
| `Overhead Rate` | Percentage maintained in `02_Assumptions!B5`. | Incorrect value affects all estimates referencing the parameter. |
| `Target Markup` | Percentage maintained in `02_Assumptions!B6`. | Incorrect value shifts the commercial selling-price layer. |
| `Contingency Rate` | Percentage maintained in `02_Assumptions!B7`. | Incorrect value changes the risk allowance. |
| `Currency Symbol` | Maintained centrally in `02_Assumptions!B4`. | Incorrect configuration affects presentation rather than numeric calculation. |
| `Calculation Layer` | `05_Estimate_Engine` must contain no manual entries. | Manual overrides break reproducibility and downstream consistency. |
| `Formula Spill Area` | Destination cells must remain clear of manual values. | Blocked dynamic-array spill causes Excel `#SPILL!` errors. |
| `Assumption Cells` | Commercial parameters must be numeric percentages or valid values. | Invalid assumptions propagate broken or unusable results. |
| `Project-to-Takeoff Link` | Every takeoff row must carry a valid `Project ID`. | Orphaned takeoff lines are excluded from project-level reporting. |

---

### Implementation Notes

- **Dynamic-array compatibility:** Requires modern Excel functions (`MAP`, `LAMBDA`, `XLOOKUP`, `IF`, `SUMIFS`). Formulas are entered once in the top calculation row and spill across the working range rather than being manually copied row by row.
- **Calculation-layer discipline:** Never type manual overrides directly into `05_Estimate_Engine`. Scope changes belong in `04_Quantity_Takeoff`; policy changes belong in `02_Assumptions`.
- **Separation of facts vs. assumptions:** Project facts (`Project ID`, `Division / Trade`, `Item Description`, `Unit`, `Quantity`, `Material Unit Rate`, `Labor Hours / Unit`, `Equipment Unit Rate`) are maintained independently from commercial assumptions (`Currency Symbol`, `Overhead Rate`, `Target Markup`, `Contingency Rate`, `Standard Labor Rates`, `Equipment Rates`).

---

### Pre-Submission Reproducibility Checklist

```text
[ ] Project ID exists in 03_Project_Setup
[ ] Project master fields are complete
[ ] Bid Status uses a controlled value (Draft / Submitted / Won / Lost / Pending)
[ ] Division / Trade matches the standard trade list where applicable
[ ] Quantity values are numeric
[ ] Material rates are current
[ ] Labor-hours-per-unit assumptions are reviewed
[ ] Applied Labor Rate is generating accurately from 02_Assumptions
[ ] Equipment / subcontract rates are current
[ ] Overhead Rate, Contingency Rate, and Target Markup are confirmed
[ ] No calculation cells in 05_Estimate_Engine have been manually overwritten
[ ] Dynamic-array spill areas are clear (no #SPILL! errors)
[ ] 06_Bid_Summary reflects the intended Project ID
[ ] 07_Bid_Tracker reflects the current bid status
[ ] 08_Dashboard reflects the latest calculation state
```

</details>

---

## Questions, Feedback & Ongoing Product Updates

This toolkit is maintained and improved through practical estimating use and user feedback. If you use the workbook or try the browser experience, you can ask questions, suggest workflow improvements, report technical issues, or follow product updates below:

- **Questions & workflow fit:** [Open a discussion](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & workflow suggestions:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a technical bug:** [Open the product issue form](https://github.com/HyVoid/commercial-plumbing-estimating/issues/new/choose) (please include the workbook/tool version, affected tab or workflow area, expected vs. actual result, and reproducible steps)
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy reminder: Use synthetic takeoff lines and fictitious commercial assumptions only. Do not submit live tender packages, building plans, customer or site identifiers, subcontractor quotes, supplier pricing, raw workbooks, or screenshots containing confidential commercial data in public GitHub issues or discussions.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Commercial Plumbing & Mechanical Bid Estimating Workbook](https://www.theseusworkshop.com/l/sbazzz?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=commercial-hvac-plumbing-estimating)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If this estimating workbook covers your preconstruction and bidding stage, these adjacent Theseus Workshop tools support downstream construction planning, field staffing, and job-cost control:

- **[Schedule-Driven-Construction-Cash-Curve-Workbook](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook)** — Convert construction schedules and bid-item registers into automated S-curves, time-phased cost forecasts, and planned progress trackers once a project moves into execution planning.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — Forecast field crew demand and staffing gaps across a 12-month horizon when awarded project dates shift and overlap.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — Track actual project labor cost allocation, time drift, and margin performance across active project portfolios.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — Consolidate payroll spending, contracted hours, overtime ratios, and workforce utilization across departments.

---

## Privacy & Data Handling Notice

When reporting issues or testing workflows publicly, use synthetic or thoroughly de-identified data only. Do not publish raw workbooks, client/supplier/subcontractor records, confidential pricing, credentials, or screenshots containing sensitive project details.

For the browser-based trial experience, do not infer data storage, transmission, or retention behavior from the user interface alone. Review the current implementation and applicable data-handling notes before testing with real business data; when uncertain, use synthetic data only.

## License

The documentation, source files, and repository assets in this GitHub repository are released under the **Apache License 2.0**. Use, modification, distribution, and derivative works of repository contents are permitted subject to the terms and conditions of the [LICENSE](LICENSE) file.

The separately distributed commercial Excel workbook package obtained through Theseus Workshop is governed by the applicable product purchase and usage terms shown on the product page.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your bid estimating and project tracking clearer, smoother, and more rewarding.
