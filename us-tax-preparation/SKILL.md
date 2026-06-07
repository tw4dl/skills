---
name: us-tax-preparation
description: "Use this skill whenever beginning or resuming a multi-session US individual income tax preparation project. Triggers include: any mention of preparing a Form 1040, filing a US tax return, tax preparation project, or phrases like 'start my taxes', 'let's work on my return', or 'continue from last session'. Also use when comparing a prepared return to a self-calculated one, or when performing tax variance analysis. Do NOT use for simple one-off tax questions, estimated payment calculations, or payroll tax questions unrelated to an individual return."
license: MIT
---

# US Individual Income Tax Preparation — Multi-Session Skill

## Index

1. [Overview & Core Principles](#overview--core-principles)
2. [File Architecture](#file-architecture)
3. [Step 1 — Project Control File](#step-1--project-control-file)
4. [Step 2 — Prior Year Analysis](#step-2--prior-year-analysis)
5. [Step 3 — Document Inventory](#step-3--document-inventory)
6. [Step 4 — Gap & Checklist Report](#step-4--gap--checklist-report)
7. [Step 5 — Questionnaire](#step-5--questionnaire)
8. [Step 6 — Tax Law & Rate Framework](#step-6--tax-law--rate-framework)
9. [Step 7 — Document Classification](#step-7--document-classification)
10. [Step 8 — Concept Research](#step-8--concept-research)
11. [Step 9 — Calculation & Compilation](#step-9--calculation--compilation)
12. [Step 10 — Error Check & Variance Analysis](#step-10--error-check--variance-analysis)
13. [Step 11 — Plain Language Review Summary](#step-11--plain-language-review-summary)
14. [Step 12 — Final Output Preparation](#step-12--final-output-preparation)
15. [Session Continuity Rules](#session-continuity-rules)
16. [Annual Maintenance](#annual-maintenance)

---

## Overview & Core Principles

This skill governs a professional-grade, multi-session US individual income tax preparation workflow. It is designed for complex returns that may include foreign income, capital transactions, self-employment, multi-state filing, and treaty positions.

**Accuracy and attention to detail are paramount. Treat every engagement with the rigor of a professional tax preparer.**

### Non-negotiable rules

- Every number must be traceable to a source document before it enters any calculation.
- Never guess. If a fact is unknown, log it as an open question and pause that thread.
- Never overwrite a completed file. Append updates with a datestamp.
- Do not proceed to the next step until the current step's output file is complete.
- Proceed one step at a time. Wait for the user's confirmation before advancing.
- At the start of every session, read `TAX_PROJECT_STATUS.md` first. Always.

---

## File Architecture

All working files are created in the project working directory. The following files are produced by this workflow:

| File | Created in Step | Purpose |
|---|---|---|
| `TAX_PROJECT_STATUS.md` | 1 | Living project control document |
| `PRIOR_YEAR_SUMMARY.md` | 2 | Extracted prior year return data |
| `DOCUMENT_INVENTORY.md` | 3 | All source documents and key figures |
| `GAPS_AND_CHECKLIST.md` | 4 | Missing documents and open questions |
| `QUESTIONNAIRE.md` | 5 | Taxpayer fact-finding with draft answers |
| `TAX_LAW_REFERENCE_[YEAR].md` | 6 | Rates, limits, and law changes for the filing year |
| `DOCUMENT_TO_FORM_MAPPING.md` | 7 | Source document → IRS form/line mapping |
| `CONCEPT_RESEARCH_LOG.md` | 8 | Live research notes from IRS/state publications |
| `OPEN_QUESTIONS.md` | Ongoing | Conflicts, unknowns, and items requiring user input |
| `TAX_CALCULATION_WORKBOOK.md` | 9 | Full tax calculation with sourced figures |
| `ERROR_CHECK_LOG.md` | 10 | Variance analysis and error resolution |
| `REVIEW_SUMMARY.md` | 11 | Plain English return summary |
| `FINAL_OUTPUT/` | 12 | Deliverable subfolder with .docx output files |

---

## Step 1 — Project Control File

**Before anything else**, create `TAX_PROJECT_STATUS.md` in the working folder. This is the living project control document for all sessions.

It must contain:

- Date and time of each session start
- Current phase and step
- What has been completed (with notes)
- What is pending
- Any flags, anomalies, or open questions
- A running list of all documents found and their status (reviewed / not yet reviewed)

Update this file at the end of every major step and before ending any session. If a future session begins, the first action is always to read this file and resume from where work left off.

---

## Step 2 — Prior Year Analysis

Read all prior year returns in the project folder. Extract and write to `PRIOR_YEAR_SUMMARY.md`:

- Filing status
- Number of dependents
- All income sources and amounts
- Deduction method used (standard vs. itemized) and total
- Key credits claimed
- Federal and state tax liability and effective rates
- Any carryforward items (capital loss, NOL, AMT credits, foreign tax credit carryovers, etc.)
- Prior year AGI (required for e-filing identity verification)
- Any unusual positions, elections, treaty-based disclosures, or preparer notes
- Flag anything that suggests a life change or one-time event

---

## Step 3 — Document Inventory

Scan all current-year documents in the project. Create `DOCUMENT_INVENTORY.md` with a table listing:

| Column | Content |
|---|---|
| File name | Exact filename |
| Document type | W-2, 1099-NEC, 1099-INT, 1099-B, brokerage statement, mortgage statement, etc. |
| Issuer / payer | Name of institution or employer |
| Key figures extracted | Dollar amounts, dates, account numbers where relevant |
| Status | Reviewed / Needs follow-up |

Cross-reference against the prior year return to flag any expected documents that appear to be missing. If a payer appeared on last year's return and no document has been received this year, flag it explicitly.

### Consolidated brokerage 1099-B extraction

For every consolidated brokerage 1099 with Form 1099-B activity, do not collapse sales into one net proceeds, basis, or gain/loss figure. Extract each Form 8949 bucket separately:

| Bucket | Character |
|---|---|
| Box A | Short-term transactions with basis reported to the IRS |
| Box B | Short-term transactions with basis not reported to the IRS |
| Box C | Short-term transactions not reported on Form 1099-B |
| Box D | Long-term transactions with basis reported to the IRS |
| Box E | Long-term transactions with basis not reported to the IRS |
| Box F | Long-term transactions not reported on Form 1099-B |

For each bucket, capture proceeds, cost or other basis, wash-sale loss disallowed, market discount, accrued interest, all Form 8949 adjustment codes and amounts, federal withholding, state withholding, and the adjusted realized gain/loss. If the statement reports both summary totals and detailed lots, preserve the statement's bucket totals as controls and note whether detailed lot entry or statement attachment is required.

---

## Step 4 — Gap & Checklist Report

Based on Steps 2 and 3, generate `GAPS_AND_CHECKLIST.md` listing:

- Documents confirmed present
- Documents expected but not yet found
- Questions that require user input before proceeding (life changes, new income sources, home office, major purchases, charitable contributions, HSA activity, retirement contributions, asset sales, etc.)

**Do not proceed past this step until the gap file is written and flagged in `TAX_PROJECT_STATUS.md` as requiring human review.**

---

## Step 5 — Questionnaire

Write `QUESTIONNAIRE.md` with a structured set of yes/no and short-answer questions. Cover at minimum:

- Filing status changes from prior year
- Dependent changes (births, deaths, custody changes, age-outs)
- New or closed income sources
- Self-employment or consulting income and related expenses
- Home office use
- Vehicle use for business purposes
- Retirement contributions (IRA, SEP-IRA, 401k, Roth)
- HSA contributions and distributions
- Major asset sales (real property, securities, business interests, foreign assets)
- Rental income or losses
- Gambling winnings, prizes, or other miscellaneous income
- Estimated tax payments made during the year
- Significant charitable donations (cash and non-cash)
- Any IRS or state correspondence, audits, or notices
- Foreign income, foreign accounts, foreign tax paid
- State-specific considerations (residency changes, part-year filing, etc.)

For each question, provide a draft answer based on project documents and prior year returns. If the answer cannot be determined from available documents, assign a TODO to the user and note it in `OPEN_QUESTIONS.md`.

---

## Step 6 — Tax Law & Rate Framework

Before any calculations, write `TAX_LAW_REFERENCE_[YEAR].md` documenting the applicable rules for the filing year. Research each item live from irs.gov and the relevant state tax authority — do not rely on training-data recall for specific figures.

Cover at minimum:

- Federal income tax brackets for all relevant filing statuses
- Standard deduction amounts by filing status
- Foreign tax credit and foreign earned income exclusion rules
- SALT deduction cap status
- Capital gains rates and income thresholds
- AMT exemption amounts and phase-out ranges
- Net Investment Income Tax (NIIT) threshold and rate
- QBI deduction rules (if self-employment income is present)
- Retirement contribution limits and IRA deductibility phase-outs
- Child Tax Credit and other credit amounts, phase-outs, and refundability rules
- State income tax brackets and key differences from federal treatment
- Any law changes effective for the filing year

Cite the source URL for each item, or note explicitly when a figure should be verified before being relied upon.

---

## Step 7 — Document Classification

Working from `DOCUMENT_INVENTORY.md`, classify every document by the IRS form or schedule it feeds into. Write this mapping to `DOCUMENT_TO_FORM_MAPPING.md`.

Example mappings:

| Document | Feeds Into |
|---|---|
| W-2 | Form 1040 Line 1a |
| 1099-INT | Schedule B → Form 1040 Line 2b |
| 1099-DIV | Schedule B → Form 1040 Line 3b |
| 1099-B | Form 8949 → Schedule D |
| 1099-NEC | Schedule C → Form 1040 Schedule 1 |
| Mortgage statement (1098) | Schedule A |
| Foreign tax paid | Form 1116 |

For every 1099-B source, map each Form 8949 bucket separately instead of mapping the consolidated statement only once. A single brokerage statement may feed multiple Form 8949 pages or tax-software stock-sale sections if it has multiple covered/noncovered or short-term/long-term buckets.

Every document in the inventory must have at least one form mapping. Flag any document whose classification is uncertain in `OPEN_QUESTIONS.md`.

---

## Step 8 — Concept Research

This step is a prerequisite gate for calculation. **Do not open the calculation workbook until this step is complete.**

After completing document classification, compile a list of every distinct tax concept, transaction type, or form required for this return. For each item:

### a) Identify the governing publication

Every major topic has a dedicated IRS Publication. Identify the correct one before reading. Common examples:

| Topic | IRS Publication |
|---|---|
| Sale of assets | Pub 544 |
| Foreign tax credit | Pub 514 |
| Home office | Pub 587 |
| IRA contributions | Pub 590-A |
| Depreciation | Pub 946 |
| Rental income | Pub 527 |
| Capital gains & losses | Pub 550 |
| Self-employment tax | Pub 334 |
| Charitable contributions | Pub 526 |

For state-specific items, identify the equivalent publication or form instructions from the relevant state tax authority (e.g., CA FTB, NY DTF).

### b) Fetch and read the relevant sections

Use web search or web fetch to retrieve the **current-year version** of the publication directly from `irs.gov` or the state authority's website. Do not rely on training-data recall. Rules, limits, and phase-outs change annually.

### c) Write a research note for each concept

Record in `CONCEPT_RESEARCH_LOG.md` for each concept:

- Concept name
- Source publication and section(s) read
- The key rule or mechanic, in your own words
- Phase-outs, limits, or sequencing requirements that apply at this taxpayer's income level
- Interaction effects with other parts of the return (e.g., does this deduction interact with FTC allocation rules? Does this income affect the NIIT base?)
- Confidence level:
  - **High** — rule is clear and directly stated in the publication
  - **Medium** — interpretation required; rule is present but application to this fact pattern is not explicit
  - **Low** — conflicting guidance, significant complexity, or professional judgment required

### d) Flag Low-confidence items

Any Low-confidence item must be logged immediately in `OPEN_QUESTIONS.md` and flagged in `TAX_PROJECT_STATUS.md`. Do not calculate a Low-confidence item without documenting the assumption made and its estimated dollar impact.

### e) Apply a phase-out screen to every credit and deduction

Before including any credit or income-sensitive deduction in the calculation:

1. Look up the phase-out threshold from the current-year publication
2. Calculate whether it survives at this taxpayer's projected AGI
3. Record the result in `CONCEPT_RESEARCH_LOG.md`

If a credit phases out completely, do not enter it in the workbook.

---

## Step 9 — Calculation & Compilation

Using all gathered documents, questionnaire responses, the tax law reference, and the concept research log, build the complete tax calculation. Write to `TAX_CALCULATION_WORKBOOK.md` with the following clearly labeled sections:

1. **Income** — each source itemized, amount, and source document cited
2. **Adjustments to income** — each adjustment with authority and source
3. **Adjusted Gross Income (AGI)**
4. **Deductions** — show both standard and itemized; apply whichever is more favorable; document the comparison
5. **Taxable income**
6. **Tentative regular tax**
7. **AMT calculation** (if applicable)
8. **Credits** — each credit with phase-out check confirmed in Step 8
9. **Net federal tax liability**
10. **Estimated payments and withholding already paid**
11. **Balance due or refund**
12. **State calculation** — mirror the above structure for each applicable state
13. **Forms required** — list every form and schedule the return will require

Every number must be traceable to a named source document or a named line in `TAX_LAW_REFERENCE_[YEAR].md`. Do not enter any figure that cannot be sourced.

### Brokerage 1099-B calculation controls

For each 1099-B bucket, calculate and document:

`gain/loss = proceeds - cost or other basis + positive wash-sale disallowed loss + other Form 8949 adjustments`

Wash sales must be treated as Form 8949 adjustment code `W`: enter the nondeductible wash-sale loss as a positive adjustment amount. Do not assume the brokerage's realized gain/loss total alone is the tax-software entry value.

Before using Schedule D totals, reconcile:

- Sum of bucket proceeds to the consolidated 1099-B proceeds total
- Sum of bucket basis to the consolidated 1099-B basis total
- Sum of wash-sale adjustments to the consolidated 1099-B wash-sale total
- Bucket gain/loss totals to Form 8949 and Schedule D short-term and long-term lines
- Tax software imported or entered bucket totals to the source statement

---

## Step 10 — Error Check & Variance Analysis

After the first calculation pass, write `ERROR_CHECK_LOG.md`:

- Compare every figure in the workbook to its source document
- Flag any number that cannot be directly traced to a source
- Compare key totals to the prior year return; note and explain any variance greater than 20%
- Verify that every deduction is within its legal limit
- Verify mathematical accuracy of all totals and subtotals
- List every assumption made during calculation and assign a confidence rating to each
- For every 1099-B source, verify that all Form 8949 buckets present in the source statement are present in the workbook and tax software. Check Box A, Box B, Box C, Box D, Box E, and Box F separately.
- Reconcile wash-sale loss disallowed amounts to Form 8949 adjustment code `W` and confirm the positive adjustment is included before accepting Schedule D totals.
- Do not classify a capital gain variance as rounding until missing 1099-B buckets, noncovered basis buckets, wash sales, market discount, accrued interest, and other Form 8949 adjustments have been ruled out.

**Recalculate any section where an error or unresolved assumption is flagged. Repeat until the error check log shows zero unresolved flags before proceeding.**

---

## Step 11 — Plain Language Review Summary

Write `REVIEW_SUMMARY.md` — a plain English explanation of the full return suitable for the taxpayer to review:

- What the return shows and why
- Key decisions made (standard vs. itemized, which elections were taken, treaty positions claimed)
- Year-over-year comparison: what changed and why
- Any tax planning observations for the following year
- Specific items the taxpayer should verify or sign off on before filing

---

## Step 12 — Final Output Preparation

Organize all output files into a `FINAL_OUTPUT/` subfolder. Final return documents must be produced in `.docx` format. Do not generate PDF output.

Generate a master `README.md` in the `FINAL_OUTPUT/` folder listing every file, what it contains, and its status:

| Status | Meaning |
|---|---|
| ✅ Complete | Ready for review |
| 🔍 Needs review | Requires taxpayer sign-off |
| ⏳ Pending input | Blocked on open question |

---

## Session Continuity Rules

These rules are non-negotiable and apply to every session without exception.

1. **At the start of every session**, read `TAX_PROJECT_STATUS.md` before taking any other action. Resume from the last completed step.
2. **At the end of every step**, update `TAX_PROJECT_STATUS.md` before proceeding to the next step.
3. **At the start of any session involving calculation work**, re-read `CONCEPT_RESEARCH_LOG.md` in full before touching any numbers. Do not treat prior-session research as remembered.
4. If a question cannot be answered without user input, write it to `OPEN_QUESTIONS.md`, update the status file, and pause that thread. Do not guess or skip.
5. Never overwrite a completed file. Append updates with a datestamp.
6. If a conflict is found between two documents, log it in `OPEN_QUESTIONS.md` and flag it in the status file immediately. Do not resolve conflicts by choosing the more convenient figure.
7. Treat every number as potentially wrong until it has been traced to a source document.

---

## Annual Maintenance

Before beginning any new tax year with this skill, verify the following:

- The IRS publication numbers referenced in Step 8 are still current (publications are occasionally renumbered or merged).
- The `TAX_LAW_REFERENCE_[YEAR].md` filename reflects the correct filing year.
- The state authority website URL used for state research is still active.
- Any law changes from the prior year (TCJA provisions, inflation adjustments, new credits) are reflected in Step 6 research before calculation begins.

This skill governs process only. All rates, limits, and thresholds must be fetched live from authoritative sources each filing year — never assumed from the prior year's reference file.
