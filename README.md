# CS-079-PS-030

## NPS Accumulation, Asset Allocation and Annuity Engine

**10 SECONDS Capstone Project · PS-030 · BFSI — Pensions · Difficulty: High**

A deterministic, command-file-driven record-keeping engine for National Pension System (NPS) subscribers. The engine will credit contributions into scheme units at daily Net Asset Value (NAV), apply charges, manage asset allocation and lifecycle rebalancing, process eligible withdrawals and exits, and generate statements with annuity and tax computations.

The team has selected **Python 3.10+** as its single implementation language. The application is a **command-line batch engine with no user interface**. Calculations follow the assignment's business rules and supplied reference tables.

**Current stage:** Week 1 design and repository setup, as of 9 December 2026. The repository currently contains this README and placeholder directories; the modules, tests and supporting files below are the agreed target structure. Architecture and interface details are the Week 1 implementation plan. Week 2 input files, command schemas and expected outputs are still awaited.

## Team and module ownership

| Member | Subsystem | Responsibilities | Rule coverage |
| --- | --- | --- | --- |
| **Debayan Ghose** | Core Accounting & Contribution | Subscriber registration, accounts, NAV/calendar selection, contribution processing, unit allotment and redemption, transaction ledger, POP/CRA/custodian charges, contribution minimums, freeze/unfreeze, contribution provenance and basic-pay records; compile the design document. | BR-01–03; accounting data for BR-07 and BR-11 |
| **Gauri Lekshmi** | Asset Allocation & Lifecycle | ACTIVE allocation validation, AUTO glide paths, birthday rebalancing, allocation-change counters, command processing, lifecycle scheduling, holding and transaction statements; maintain the README and coordinate integration. | BR-04–06 |
| **Divya** | Withdrawal, Exit & Taxation | Partial withdrawals, exit eligibility and split, annuity rates, GST and monthly pension, Tier II FIFO taxation, employer-contribution excess reporting and exit statements; maintain the decision log. | BR-07–12 |
| **All members** | Tests, data and documentation | Unit tests for owned modules, integration tests, reference fixtures, output comparison, code review, final documentation and demo. | Cross-module acceptance |

Debayan provides source-aware accounting and redemption functions used by Divya's withdrawal and tax modules. Gauri's dispatcher and scheduler coordinate events across all three subsystems. Every member commits their own work and prepares to explain their module during the individual viva.

## Architecture

The planned architecture is a **modular monolith**: one Python application with three business subsystems, one canonical account store and one transaction ledger. Business modules calculate and validate operations; only the shared ledger applies committed unit mutations.


```mermaid
flowchart TD
    INPUT["Input files and command stream"] --> DISPATCH["Command processor and lifecycle scheduler"]
    TABLES["NAV, glide-path and annuity tables"] --> DISPATCH
    DISPATCH --> CORE["Core accounting and contribution"]
    DISPATCH --> ALLOC["Asset allocation and lifecycle"]
    DISPATCH --> EXIT["Withdrawal, exit and taxation"]
    CORE --> LEDGER["Shared account store and ledger"]
    ALLOC --> LEDGER
    EXIT --> LEDGER
    LEDGER --> REPORTS["Holding, transaction and exit statements"]
```

### Processing model

1. Load and validate subscriber data, NAVs, glide paths, annuity rates and commands.
2. Process commands and automatic jobs on a common ordered event timeline, with a documented same-date priority and stable tie-breaker.
3. Validate eligibility, account status and business constraints before committing an operation.
4. Resolve the effective NAV date, calculate charges and unit changes, and commit through the shared ledger.
5. Generate statements from ledger records and exit results.

Rejected commands return a deterministic reason and leave account state unchanged. Same-date ordering, non-business-day automatic jobs and pending-fee settlement must be finalized against the reference outputs.

### Shared data models

| Model | Main fields and purpose |
| --- | --- |
| Subscriber / Account | Subscriber ID, date of birth, joining date, tier, nominee, allocation mode and targets, frozen/exited status, financial-year counters and withdrawal count. |
| Holding / Lot | Scheme E/C/G/A, units, acquisition date, unit cost and contribution source; FIFO lots for Tier II taxation. |
| Transaction | Event ID, subscriber ID, command timestamp, effective NAV date, transaction type, gross/net amounts, fees, scheme NAVs, unit deltas and status/rejection reason. |
| Reference tables | NAV by date and scheme, lifecycle targets by completed age, annuity rate by completed age and option, and the applicable business-day calendar. |
| Accounting state | Gross contributions by source and financial year, pending CRA fees, daily custodian accrual, basic-pay history, residual cash and tax events. |

### Proposed cross-module contracts

| Provider | Planned operations | Consumers |
| --- | --- | --- |
| Core | `resolve_nav_date(...)`, `value_account(...)`, `allot_units(...)`, `redeem_units(...)`, `post_transaction(...)` | Allocation, exit engine and dispatcher |
| Allocation | `target_weights(...)`, `validate_active_change(...)`, `rebalance(...)` | Contributions, commands and scheduler |
| Exit engine | `validate_withdrawal(...)`, `compute_exit(...)`, `calculate_tax(...)` | Commands and exit statements |

These names describe intended contracts, not implemented APIs. Agree exact signatures, result models, Decimal precision and input schemas before implementation.

## Repository structure

The target layout uses root-level `core/`, `allocation/` and `exit_engine/` packages.


```text
CS-079-PS-030/
├── core/                       # Debayan
│   ├── subscriber.py
│   ├── nav.py
│   ├── contribution.py
│   ├── charges.py
│   ├── ledger.py
│   └── account.py
├── allocation/                 # Gauri
│   ├── active.py
│   ├── lifecycle.py
│   ├── rebalance.py
│   ├── scheduler.py
│   ├── commands.py
│   └── statements.py
├── exit_engine/                # Divya
│   ├── withdrawal.py
│   ├── exit.py
│   ├── annuity.py
│   ├── taxation.py
│   └── exit_statement.py
├── tests/                      # All members
│   ├── test_core.py
│   ├── test_allocation.py
│   ├── test_exit.py
│   └── test_integration.py
├── data/
├── docs/
├── main.py
├── README.md
├── DECISION_LOG.md
└── requirements.txt
```

| Path | Purpose |
| --- | --- |
| `core/` | Subscriber/account state, NAV selection, contributions, charges and ledger operations. |
| `allocation/` | ACTIVE/AUTO strategies, rebalancing, event scheduling, command dispatch and account statements. |
| `exit_engine/` | Withdrawal and exit validation, annuity calculations, taxation and exit statements. |
| `tests/` | Module unit tests and end-to-end integration tests, maintained by all members. |
| `data/` | Supplied reference inputs, synthetic fixtures and expected outputs. |
| `docs/` | Week 1 design PDF, supporting architecture and submission documentation. |
| `main.py` | Planned CLI entry point, coordinated by Gauri with all module owners. |
| `DECISION_LOG.md` | Decisions, assumptions and unresolved interpretation questions; maintained by Divya. |
| `requirements.txt` | Agreed dependencies, including the planned pytest test dependency. |

The existing `src/` placeholder is not part of this target layout. This README update documents the structure; implementation files have not yet been created.

## Technology and calculation conventions

| Area | Choice |
| --- | --- |
| Runtime | Python 3.10+ |
| Architecture | Modular monolith; command-file-driven CLI |
| Arithmetic | `decimal.Decimal`, constructed from source strings |
| Dates and time | `datetime`, `calendar` and `zoneinfo`; NAV cut-off evaluated in `Asia/Kolkata` |
| Data models | `dataclasses` |
| Input/output | Standard-library `csv` / `json`, according to supplied formats |
| CLI parsing | `argparse` |
| Testing | `pytest` |
| Version control | Git and GitHub |

Units are truncated to **four decimal places**. Preserve calculation precision internally and record residual cash explicitly. Monetary rounding, residual handling and fee-settlement details remain subject to the expected outputs.

## Business rules

All values below are **assignment-prescribed**. Supplied problem statements and reference tables govern implementation; changing public NPS rules must not silently change the engine.

### Accumulation and allocation

| ID | Requirement | Owner |
| --- | --- | --- |
| BR-01 | Tier I: minimum ₹500 per contribution and ₹1,000 per financial year. Tier II: minimum ₹250 per contribution. A Tier I annual shortfall freezes the account until arrears and a ₹100 unfreeze charge are paid. | Debayan |
| BR-02 | POP charge = `min(25000, max(30, 0.005 × contribution))`, deducted before allotment. CRA charge = ₹3.75 per transaction, recovered by unit redemption at the next NAV. Custodian charge = 0.0032% per annum on AUM, accrued daily and recovered quarterly. | Debayan |
| BR-03 | Receipt strictly before 09:30 IST on a business day uses that day's NAV. Receipt at or after 09:30, or on a non-business day, uses the next business-day NAV. Scheme units = allocated net amount / NAV, truncated to four decimals. | Debayan |
| BR-04 | ACTIVE weights must be non-negative and total 100%. E is capped at 75% through completed age 50, reducing by 2.5 percentage points per completed year thereafter to 50% at 60. A is capped at 5%. Allow at most four successful ACTIVE allocation changes per financial year. | Gauri |
| BR-05 | AUTO uses supplied LC75, LC50 or LC25 E/C/G targets by completed age, with A = 0. Birthday rebalancing redeems and re-allots at the applicable NAV; no POP charge, but CRA applies. Use table values without unapproved interpolation. | Gauri |
| BR-06 | Skip a scheme only if its absolute actual-versus-target weight deviation is strictly less than 1.0 percentage point. A deviation of exactly 1.0 point is eligible for rebalancing. | Gauri |

### Withdrawals, exits and taxation

| ID | Requirement | Owner |
| --- | --- | --- |
| BR-07 | Tier I partial withdrawals are allowed from the third joining anniversary for prescribed purposes, up to three times in a lifetime. The ceiling is 25% of own contributions (employee and voluntary), excluding employer contributions and returns. Employer holdings remain untouched. No five-year interval is required. | Divya |
| BR-08 | Superannuation from completed age 60 normally requires at least 40% annuity and permits at most 60% lump sum. Corpus ≤ ₹5,00,000 permits 100% lump sum. Support lump-sum deferment up to age 75; instalment mechanics await clarification. | Divya |
| BR-09 | Premature exit before age 60 requires at least five years of membership: normally at least 80% annuity and at most 20% lump sum. Corpus ≤ ₹2,50,000 permits 100% lump sum subject to eligibility. Death exit pays the full corpus to the nominee. | Divya |
| BR-10 | Support LIFE, LIFE_WITH_ROP and JOINT_LIFE using supplied age/option rates. For annual rate `r` per ₹1,000, monthly pension = `floor((annuity_purchase / 1000) × r / 12)`. GST is 1.8% of annuity purchase price; funding and rounding interpretation remain open. | Divya |
| BR-11 | Report prescribed exempt lump sums. Tier II withdrawals use FIFO gains: holding period > 36 months attracts 12.5% LTCG; otherwise 30%. Employer contribution above 10% of supplied basic pay is taxable in the contribution year. | Divya, with source/basic-pay data from Debayan |
| BR-12 | Exit validation follows: freeze check → age/years eligibility → corpus threshold → annuity minimum → lump-sum amount → tax lines. Rejected operations must not mutate account state. | Divya |

### Main processing flows

- **Contribution:** validate status and minimum → resolve NAV date → deduct POP → obtain target weights → calculate/truncate units → post lots and ledger entries → enqueue CRA recovery → update contribution and financial-year totals.
- **Rebalancing:** value holdings at a common NAV date → obtain validated ACTIVE or table-driven AUTO targets → apply tolerance → redeem overweight holdings → allot underweight holdings through the ledger → apply relevant charges and record deltas.
- **Partial withdrawal:** validate tier, tenure, purpose, count and own-contribution ceiling → identify source-eligible units → preserve employer holdings → commit redemption and increment the count only on success.
- **Exit:** follow BR-12 → settle applicable pending charges under the agreed policy → validate split → calculate annuity, GST and tax → produce the exit statement and close or defer the account as required.

## Expected outputs

| Output | Required information |
| --- | --- |
| Holding statement | Scheme units, NAV, scheme value and total corpus. |
| Transaction statement | Commands, effective NAV dates, gross/net amounts, charges, per-scheme unit changes and lifecycle events. |
| Exit computation | Eligibility, corpus, lump sum, annuity purchase, GST, monthly pension and taxable/exempt lines. |

Exact column names, ordering and formatting will follow the Week 2 reference files.

## Testing and acceptance

Each member writes tests for their module. Shared integration tests exercise the dispatcher, scheduler, account store and ledger together.

| Boundary case | Expected outcome | Owner |
| --- | --- | --- |
| Contribution received at exactly 09:30:00 IST | Use next business-day NAV. | Debayan |
| Tier I annual gross contributions total ₹999 | Freeze at financial-year validation; apply arrears/unfreeze rules. | Debayan |
| ACTIVE E = 75% on the 50th birthday | Valid if all other allocation constraints pass. | Gauri |
| Weight deviation exactly 1.0 percentage point | Eligible for rebalancing. | Gauri |
| Fifth ACTIVE change in the same financial year | Reject without changing holdings or the successful-change counter. | Gauri |
| Partial withdrawal on the third joining anniversary | Tenure check passes; other eligibility checks still apply. | Divya |
| Corpus exactly ₹5,00,000 at age 60 | Permit 100% lump sum under the threshold exception. | Divya |
| Exit on the 60th birthday | Apply superannuation rules. | Divya |
| Exit one day before the 60th birthday | Apply premature rules and reject if tenure is insufficient. | Divya |

Additional coverage includes charge bounds, missing NAVs, holidays, truncation/residuals, fee recovery, financial-year resets, age transitions, duplicate lifecycle events, contribution provenance, withdrawal limits, all annuity options, FIFO at exactly 36 months and beyond, and exit validation precedence.

Planned integration data includes **12 subscribers**, **five years of daily NAVs**, **three glide-path tables**, an annuity-rate table, **300 contributions** and **20 lifecycle events**. Compare all **seven visible expected statements** exactly; five subscriber outputs are hidden for evaluation.

Acceptance requires mandatory boundary tests to pass, ledger unit deltas to reconcile with holdings, rejected commands to preserve account state, and visible reference outputs to match exactly. No test results are claimed at the current scaffold stage.

## Getting started

Clone the repository and verify that Python 3.10+ is available:


```bash
git clone https://github.com/gouri2006-tech/CS-079-PS-030.git
cd CS-079-PS-030
python --version
```

The CLI, dependency manifest, input files and tests are pending implementation. Installation instructions, executable command examples and the test command will be added when those files exist and the input schema is finalized.

## Development plan

| Week | Deliverable |
| --- | --- |
| 1 | Confirm Python and module ownership; document BR-01–12; agree shared models, interfaces, precision and decision log. |
| 2 | Submit the repository link on the required email thread; ingest supplied inputs, establish fixtures and implement initial modules. |
| 3 | Complete business logic; integrate dispatcher and ledger; run boundary tests and compare visible reference statements. |
| 4 | Complete regression checks, README, design PDF, decision log and five-minute demo video; prepare final submission and individual viva. |

These are internal week-based targets. Checkpoint, final-submission and viva dates have not yet been announced.

## Open design decisions

Record resolutions in `DECISION_LOG.md` before relying on them in implementation.

| Area | Clarification required |
| --- | --- |
| Input and event timeline | Command/data schemas, exact output format, calendar/holidays, missing NAVs, leap-day birthdays, same-date event priority and end-of-file pending fees. |
| Accounting and fees | Financial-year convention (proposed: 1 April–31 March), freeze timing/arrears, money rounding, CRA event scope and allocation, custodian day-count/recovery basis and residual-cash handling. |
| Allocation | Redistribution when schemes are skipped by tolerance, birthdays without NAV, ageing ACTIVE caps, change-count semantics and ACTIVE rebalance charges. |
| Withdrawals and exits | Allowed purposes, previous-withdrawal cap basis, source-preserving redemption, Tier II command/exit semantics, GST funding, death/freeze interaction, fee settlement and deferred instalments. |
| Tax and precision | Lot acquisition basis, losses/fees, completed-month convention, basic-pay aggregation and monetary/pension rounding. |

## Submission deliverables

- Repository `CS-079-PS-030`, with individual contributions from all three members.
- README with architecture, ownership, setup and execution instructions.
- Week 1 design document PDF under `docs/`.
- Unit and integration test suite.
- Decision log covering assumptions and resolved questions.
- Five-minute demo video link, to be added when recorded.
- Final submission on the original email thread with subject **CS-079 – Final Submission**.

Optional extensions are a one-way Tier II → Tier I switch and systematic NAV-based lump-sum instalments up to age 75. Mandatory exit deferment and reference-output matching take priority.
