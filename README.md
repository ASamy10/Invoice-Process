# Delta Trading — Supplier Invoice Validation Process & UiPath Bot

**Sprint 1 Project | Automation & Agentic AI Track (Team 2)**

An end-to-end process analysis, documentation, and Robotic Process Automation (RPA) implementation for Delta Trading's Accounts Payable supplier invoice checking workflow. This repository contains the As-Is and To-Be BPMN 2.0 process maps, Process Definition Document (PDD v1.0), and the `InvoiceValidationBot` UiPath Studio solution.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Deliverables & Scope Alignment](#deliverables--scope-alignment)
3. [Process Maps (BPMN 2.0)](#process-maps-bpmn-20)
4. [Business Rules & Validation Logic](#business-rules--validation-logic)
5. [Scope Boundaries & Exception Handling](#scope-boundaries--exception-handling)
6. [Expected Results & Boundary Case Verification](#expected-results--boundary-case-verification)
7. [UiPath Bot Architecture](#uipath-bot-architecture)
8. [ROI Estimate & Assumptions](#roi-estimate--assumptions)
9. [Repository Structure](#repository-structure)
10. [How to Run & Verify](#how-to-run--verify)
11. [Team & Project Links](#team--project-links)

---

## Project Overview

### Business Context
At Delta Trading, Ahmed in Accounts Payable manually enters each supplier invoice into the ERP and visually cross-checks invoice details against the corresponding Purchase Order (PO). This manual verification creates bottlenecks and increases the risk of human error on high-volume batches.

### Solution Implemented
Team 2 mapped the manual workflow, authored a formal Process Definition Document (`assets/PDD_v1.pdf`), and built `InvoiceValidationBot` in UiPath Studio (Community Edition, Windows / .NET 10.0, Visual Basic). The robot automates the daily batch validation step:
- Reads the daily invoice batch from `Input\invoices.xlsx` (`Invoices` sheet).
- Evaluates each row sequentially against three deterministic business rules (`BR-01`, `BR-02`, `BR-03`).
- Marks each invoice as `READY` (with an empty reason) or `HOLD` (with the first failing rule's exact reason).
- Writes the enriched dataset (`Status` and `Reason` columns appended) to `Output\output.xlsx`.
- Emits one structured `Info` log per invoice and a final summary count (`READY` vs. `HOLD`) so Ahmed only investigates exceptions.

---

## Deliverables & Scope Alignment

| Deliverable | Artifact in Repository | Coverage |
| :--- | :--- | :--- |
| **1. As-Is & To-Be BPMN Maps** | `assets/bpmn/As-Is_Invoice_Process.drawio` / `.png`<br>`assets/bpmn/To-Be_Invoice_Process.drawio` / `.png` | Swimlanes for `Supplier`, `Ahmed / Accounts Payable`, `ERP`, and `Robot` (To-Be); exclusive gateways for `BR-01` through `BR-03`; labelled flows; explicit end events for every exception path. |
| **2. Process Definition Document (PDD v1)** | `assets/PDD_v1.pdf` | Process overview, in-scope vs. out-of-scope boundaries, detailed As-Is steps, exact business rules, business exceptions (`BE-01` to `BE-03`), system exceptions (`SE-01` to `SE-03`), and ROI model. |
| **3. First UiPath Bot** | `InvoiceValidationBot/Main.xaml`<br>`InvoiceValidationBot/Output/output.xlsx` | `For Each` row iteration, sequential `If` branching, named variables, relative configuration paths, `Decimal` precision on `BR-03`, per-row and summary logging, breakpoint debugging, and Git version history. |
| **4. Team & Submission Metadata** | `teamInfo.txt` | Team 2 roster, GitHub repository URL, and presentation link for the 6-minute live demo. |

---

## Process Maps (BPMN 2.0)

### As-Is Process Map (Manual)
In the baseline process, Ahmed receives supplier invoices, manually types them into the ERP, looks up the PO, and visually checks the PO number, approved vendor status, and total amount before posting or placing the invoice on hold.

![As-Is BPMN Map: Delta Trading — Supplier Invoice Entry (Manual)](assets/bpmn/As-Is_Invoice_Process.png)

*Source diagram: [`assets/bpmn/As-Is_Invoice_Process.drawio`](assets/bpmn/As-Is_Invoice_Process.drawio)*

### To-Be Process Map (Automated Validation)
In the target process, the `Robot` lane handles batch reading (`invoices.xlsx`), executes the three-rule validation loop (`BR-01`, `BR-02`, `BR-03`), writes `output.xlsx`, and logs batch totals. Ahmed reviews only `HOLD` exceptions and posts `READY` invoices into the ERP.

![To-Be BPMN Map: Delta Trading — Automated Invoice Checking Bot (UiPath)](assets/bpmn/To-Be_Invoice_Process.png)

*Source diagram: [`assets/bpmn/To-Be_Invoice_Process.drawio`](assets/bpmn/To-Be_Invoice_Process.drawio)*

---

## Business Rules & Validation Logic

The robot evaluates rules in strict order (`BR-01` -> `BR-02` -> `BR-03`) and **short-circuits at the first rule that fails**:

| Rule ID | Condition (`IF`) | Outcome (`THEN`) | Short-Circuit Behavior |
| :--- | :--- | :--- | :--- |
| **BR-01** | `String.IsNullOrWhiteSpace(poNumber)` | `Status = "HOLD"`<br>`Reason = "Missing PO"` | Stops checking `BR-02` and `BR-03` for this row. |
| **BR-02** | `BR-01` passed AND `vendor` is not in `{"Nile Paper", "Cairo Office Supplies", "Delta Packaging"}` | `Status = "HOLD"`<br>`Reason = "Unknown vendor"` | Stops checking `BR-03` for this row. |
| **BR-03** | `BR-01` & `BR-02` passed AND `Math.Abs(invoiceTotal - poTotal) > (poTotal * 0.02D)` | `Status = "HOLD"`<br>`Reason = "Amount differs from PO by more than 2%"` | Fails if absolute variance exceeds 2% of `POTotal` (above or below). |
| **Pass** | All three rules pass | `Status = "READY"`<br>`Reason = ""` (blank) | Increments `readyCount`. |

---

## Scope Boundaries & Exception Handling

### Automation Scope
- **In Scope (Automated):** Reading `invoices.xlsx` from configured relative paths, iterating rows with `For Each`, applying `BR-01` to `BR-03` in order, writing original columns plus `Status` and `Reason` to `output.xlsx`, and logging per-invoice results plus final counts.
- **Out of Scope (Manual):** Receiving supplier invoices, populating `invoices.xlsx`, reviewing `HOLD` exceptions, maintaining the approved vendor list or PO records, sending automated emails, and entering/posting `READY` invoices in the ERP.

### Business Exceptions (`BE`)
| ID | Exception | Detection | Next Step (Accounts Payable) |
| :--- | :--- | :--- | :--- |
| **BE-01** | Missing PO | `BR-01` fails (`PONumber` empty/whitespace) | Robot writes `HOLD` (`Missing PO`) and continues. Ahmed obtains the PO number, re-verifies all rules from `BR-01`, and posts or returns to supplier. |
| **BE-02** | Unknown vendor | `BR-02` fails (`Vendor` not approved) | Robot writes `HOLD` (`Unknown vendor`) and continues. Ahmed verifies vendor details against the approved list or returns the invoice to the supplier. |
| **BE-03** | Amount differs by more than 2% | `BR-03` fails (`|InvoiceTotal - POTotal| > 2%` of `POTotal`) | Robot writes `HOLD` (`Amount differs from PO by more than 2%`) and continues. Ahmed reconciles totals with the supplier or rejects the invoice. |

### System Exceptions (`SE`)
| ID | Error | Detection | Recovery Protocol |
| :--- | :--- | :--- | :--- |
| **SE-01** | Input cannot be read | Empty, missing, locked, or malformed `invoices.xlsx` / sheet | **Implemented in bot:** Before reading `invoices.xlsx`, `If the invoices file is empty` checks `New System.IO.FileInfo(inputPath).Length = 0`; if true, logs an `Error` message (`"Empty Excel File"`) and halts without writing `output.xlsx`. Per PDD v1.0, locked files wait 5 seconds and retry once before alerting the operator/builder. |
| **SE-02** | Input value cannot be processed | Non-numeric totals or `POTotal <= 0` | Stop and log the invoice number and offending field separately from business `HOLD` reasons. |
| **SE-03** | Output cannot be saved | Missing folder, access denied, locked `output.xlsx`, or full disk | Wait 5 seconds and retry once if locked; report success only after `output.xlsx` is saved. |

---

## Expected Results & Boundary Case Verification

Running the bot against the 8-row starter dataset (`InvoiceValidationBot/Input/invoices.xlsx`) produces **4 `READY`** and **4 `HOLD`** invoices:

| InvoiceNo | Vendor | PONumber | InvoiceTotal | POTotal | Expected Status | Expected Reason | Verification Note |
| :--- | :--- | :--- | ---: | ---: | :--- | :--- | :--- |
| `INV-101` | Nile Paper | `PO-501` | 10,000 | 10,000 | `READY` | *(empty)* | Exact match |
| `INV-102` | Cairo Office Supplies | `PO-502` | 5,150 | 5,000 | `HOLD` | `Amount differs from PO by more than 2%` | Variance = `150 / 5000 = 3.0%` (`> 2%`) |
| `INV-103` | Delta Packaging | *(empty)* | 2,400 | *(empty)* | `HOLD` | `Missing PO` | Fails `BR-01` first; `BR-03` is skipped |
| `INV-104` | Giza Prints | `PO-504` | 1,800 | 1,800 | `HOLD` | `Unknown vendor` | Fails `BR-02` (not in approved list) |
| `INV-105` | Nile Paper | `PO-505` | 7,140 | 7,000 | `READY` | *(empty)* | **Boundary case:** `140 / 7000 = 2.0%` exactly; `>` (not `>=`) passes |
| `INV-106` | Delta Packaging | `PO-506` | 12,000 | 12,500 | `HOLD` | `Amount differs from PO by more than 2%` | Bidirectional check: `|-500| / 12500 = 4.0%` (`> 2%`) |
| `INV-107` | Cairo Office Supplies | `PO-507` | 3,030 | 3,000 | `READY` | *(empty)* | Variance = `30 / 3000 = 1.0%` (`<= 2%`) |
| `INV-108` | Nile Paper | `PO-508` | 900 | 900 | `READY` | *(empty)* | Exact match |

### Expected Log Output
1. **8 per-invoice log lines** (`Info` level): `<InvoiceNo> | <Status>` (plus ` | <Reason>` when `HOLD`).
2. **1 final summary log line** (`Info` level): `READY  Invoices 4 |  HOLD Invoices 4`.

---

## UiPath Bot Architecture

Implemented in [`InvoiceValidationBot/Main.xaml`](InvoiceValidationBot/Main.xaml) using `UiPath.Excel.Activities` (`3.6.0-preview`), `UiPath.System.Activities` (`26.10.1`), and `UiPath.UIAutomation.Activities` (`24.10.19`).

### Key Variables & Configuration
- **File Paths (No Hard-Coded Absolute Paths):**
  - `inputPath` (`String`): `"Input\invoices.xlsx"`
  - `outputPath` (`String`): `"Output\output.xlsx"`
- **Batch & Rule State:**
  - `dtInvoices` (`DataTable`): Loaded from sheet `"Invoices"`
  - `approvedVendors` (`String[]`): `{"Nile Paper", "Cairo Office Supplies", "Delta Packaging"}`
  - `readyCount`, `holdCount` (`Int32`): Initialized to `0`
- **Per-Row Variables:**
  - `invoiceNo`, `vendor`, `poNumber`, `status`, `reason` (`String`)
  - `invoiceTotal`, `poTotal` (`Decimal`) — prevents floating-point rounding drift on exact `2%` comparisons (`0.02D`)

### Workflow Execution Flow
1. **Pre-Read Empty File Check:** `If the invoices file is empty` evaluates `New System.IO.FileInfo(inputPath).Length = 0`. If empty, `Log Message : Error Empty File` logs `"Empty Excel File"` at `Error` level and stops processing.
2. **Read Input:** If non-empty, `Read Range` loads `Input\invoices.xlsx` (`Invoices` sheet) into `dtInvoices`, and `Add Data Column` appends `Status` and `Reason`.
3. **Iterate Rows:** `For Each Row in Data Table` extracts column values into typed variables.
4. **Evaluate Rules:** Nested `If` activities (`BR-01 - Check Missing PO`, `BR-02 - Check Approved Vendor`, `BR-03 - Check Amount Difference`) assign `status` and `reason`.
5. **Track & Log Row:** `Update Invoice Counters` increments `readyCount` or `holdCount`; `Log Invoice Result` writes the per-invoice audit line.
6. **Write Output & Summary:** `Write Range` persists `dtInvoices` (including `Status` and `Reason`) to `Output\output.xlsx`, followed by `Log Status Count`.

---

## ROI Estimate & Assumptions

Per Section 5 of `assets/PDD_v1.pdf`, the financial model evaluates time saved strictly on the automated checking step (excluding manual ERP entry and exception resolution):

| Metric | Value / Formula | Notes & Assumptions |
| :--- | :--- | :--- |
| **Current Checking Effort** | `14.67 hours/month` | Assumes 8 invoices/day x 5 min/check x 22 working days / 60 |
| **Straight-Through Share** | `50%` | Matches starter batch (4 `READY` / 8 total); requires pilot measurement |
| **Hours Saved per Month** | `7.33 hours/month` | `14.6667 x 50%` (no saving counted for `HOLD` invoices needing review) |
| **Labor Rate** | `EGP 150 / hour` | Assumed AP hourly cost |
| **Gross Monthly Saving** | `EGP 1,100 / month` | `7.3333 x EGP 150` |
| **One-Time Build Cost** | `EGP 3,000` | Small rule-based checking bot |
| **Monthly Running Cost** | `EGP 200 / month` | Support & operation (UiPath Community Edition: EGP 0 license) |
| **Net Monthly Saving** | `EGP 900 / month` | `EGP 1,100 - EGP 200` |
| **Payback Period** | `3.33 months` | `EGP 3,000 / EGP 900` |
| **1-Year ROI** | `260%` | `(EGP 900 x 12 - EGP 3,000) / EGP 3,000` |

---

## Repository Structure

```text
Invoice-Process/
├── README.md                                  # Project documentation and verification guide
├── teamInfo.txt                               # Team 2 members, GitHub URL, and demo slides link
├── assets/
│   ├── PDD_v1.pdf                             # Process Definition Document (v1.0)
│   └── bpmn/
│       ├── As-Is_Invoice_Process.drawio       # Editable As-Is BPMN 2.0 source
│       ├── As-Is_Invoice_Process.png          # Rendered As-Is BPMN map
│       ├── To-Be_Invoice_Process.drawio       # Editable To-Be BPMN 2.0 source
│       └── To-Be_Invoice_Process.png          # Rendered To-Be BPMN map
└── InvoiceValidationBot/
    ├── Main.xaml                              # Primary UiPath validation workflow
    ├── project.json                           # UiPath project manifest and dependencies
    ├── project.uiproj                         # UiPath Studio project descriptor
    ├── Input/
    │   └── invoices.xlsx                      # 8-row starter input batch
    └── Output/
        └── output.xlsx                        # Generated output with Status and Reason columns
```

---

## How to Run & Verify

1. **Prerequisites:** Install **UiPath Studio Community Edition** (Windows target framework).
2. **Open Project:** Open [`InvoiceValidationBot/project.json`](InvoiceValidationBot/project.json) in UiPath Studio.
3. **Verify Input:** Confirm [`InvoiceValidationBot/Input/invoices.xlsx`](InvoiceValidationBot/Input/invoices.xlsx) contains the `Invoices` sheet with columns `InvoiceNo`, `Vendor`, `PONumber`, `InvoiceTotal`, and `POTotal`.
4. **Run / Debug:**
   - Press **F5** (Run) or **Debug** with a breakpoint inside the `For Each` loop to inspect row variables (`invoiceNo`, `status`, `reason`).
5. **Validate Output:**
   - Open [`InvoiceValidationBot/Output/output.xlsx`](InvoiceValidationBot/Output/output.xlsx) and verify 4 `READY` and 4 `HOLD` rows matching the expected results table above.
   - Check the **Output** panel in UiPath Studio for 8 per-invoice log lines and `READY  Invoices 4 |  HOLD Invoices 4`.

---

## Team & Project Links

**Team 2:**
- Ahmed Samy Mohsen
- Ahmed Magdy
- Mohaned Musallam
- Amira Elsayed
- Maya Ahmed
- Mahfouz Mohamed

**Links:**
- **GitHub Repository:** https://github.com/ASamy10/Invoice-Process
- **Demo Presentation:** https://canva.link/5vay5ceeomf6c24
