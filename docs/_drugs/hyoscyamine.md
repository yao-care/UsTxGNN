---
layout: default
title: Hyoscyamine
parent: Model Prediction Only (L5)
nav_order: 783
evidence_level: L5
indication_count: 1
monitor_inn: "HYOSCYAMINE"
predicted_indications: ["gastroduodenitis"]
last_modified_at: 2026-11-24
description: "Hyoscyamine: predicted new indication Gastroduodenitis (evidence level L5). Approved use: Peptic ulcer disease"
---

# Hyoscyamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Hyoscyamine: From Peptic Ulcer Disease to Gastroduodenitis
{: .text-alpha }

## One-Sentence Summary

Hyoscyamine is an antimuscarinic (anticholinergic) drug, originally used to treat peptic ulcer disease.
The TxGNN model predicts it may be effective for **Gastroduodenitis**,
but currently there are **0 registered clinical trials** and only **1 publication** (a general review with little direct relevance), so the prediction rests almost entirely on computational inference.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Peptic ulcer disease |
| Predicted New Indication | Gastroduodenitis |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 77) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for hyoscyamine: "Hyoscyamine sulfate inhibits specifically the actions of acetylcholine on structures innervated by postganglionic cholinergic nerves and on smooth muscles that respond to acetylcholine but lack cholinergic innervation. These peripheral cholinergic receptors are present in the autonomic effector cells of the smooth muscle, cardiac muscle, the sinoatrial node, the atrioventricular node, and the exocrine glands." ([DailyMed: Nulev (hyoscyamine sulfate) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ae2a78b2-b811-11e2-9e96-0800200c9a66), label version 2025-07-15; accessed 2026-11-19.) Based on known information, hyoscyamine is a non-selective antimuscarinic agent. Gastric acid secretion and gastrointestinal motility and spasm are both modulated by muscarinic receptors, which is the basis of its use in peptic ulcer disease.

Gastroduodenitis is an inflammatory condition of the same anatomical region. Reduced secretion and reduced spasm could therefore plausibly relieve symptoms. However, this link is symptomatic only: antimuscarinics do not treat the underlying inflammation or causes such as *H. pylori* infection. The high TxGNN score (0.9959) is a computational prediction, not clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10696836](https://pubmed.ncbi.nlm.nih.gov/10696836/) | 2000 | Review | Endoscopy | A general review of premedication, sedation (e.g., propofol), and patient surveillance for endoscopy. It does not directly evaluate hyoscyamine for gastroduodenitis. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0615-8537 | Hyoscyamine Sulfate | NCS HealthCare of KY, LLC dba Vangard Labs | Tablet | NDC listing, no FDA application (unapproved drug other) |
| NDC 0615-8554 | Hyoscyamine Sulfate | NCS HealthCare of KY, LLC dba Vangard Labs | Tablet | NDC listing, no FDA application (unapproved drug other) |
| NDC 16477-738 | Hyoscyamine Sulfate | Laser Pharmaceuticals, LLC | Tablet, extended release | NDC listing, no FDA application (unapproved drug other) |
| NDC 17856-0511 | Hyosyne | ATLANTIC BIOLOGICALS CORP. | Elixir | NDC listing, no FDA application (unapproved drug other) |
| NDC 17856-0514 | Hyosyne | ATLANTIC BIOLOGICALS CORP. | Elixir | NDC listing, no FDA application (unapproved drug other) |

Showing 5 of 77 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Other dosage forms recorded for hyoscyamine include oral tablets, orally disintegrating tablets, elixir, and injectable solution.

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text)**: The TxGNN knowledge graph links hyoscyamine to contraindications in several conditions, including:
  - Cardiovascular: hypertension, congestive heart failure
  - Respiratory: chronic obstructive pulmonary disease
  - Hepatic and renal: liver failure, liver disease, cirrhosis, hepatic coma and encephalopathy, kidney disease
  - Gastrointestinal: gastritis, gastric ulcer
  - Genitourinary: benign prostatic hyperplasia
  - Metabolic: diabetes mellitus, diabetic ketoacidosis, porphyria
  - Haematological: thrombocytopenia, neutropenia, agranulocytosis, blood coagulation disorders, haemophilia
  - Psychiatric: anxiety disorder, substance abuse or dependence

  Notably, gastritis and gastric ulcer appear in this list, which warrants clarification before any use in gastroduodenitis.

- **Drug Interactions**: 100 interactions were recorded; the 20 reviewed are mostly Moderate, with a few Minor.
  - Opioids: fentanyl, alfentanil, codeine, dihydrocodeine, tramadol
  - Other anticholinergic or antimuscarinic agents: aclidinium, amitriptyline, amoxapine, amantadine
  - Antihistamines: chlorpheniramine, acrivastine, phenyltoloxamine
  - Others: botulinum toxin type A, phenylephrine, acebutolol, acetylcholine, ambenonium, ethanol
  - Minor: acetaminophen, hydrochlorothiazide

Package insert warnings and contraindications were not available for this report; please refer to the package insert for authoritative safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no registered clinical trials and no directly relevant literature (L5, model prediction only). The mechanism is plausible but only symptomatic, and the knowledge graph lists gastritis and gastric ulcer among its contraindications.

<!-- review:begin us-lic-20261201s-hyoscyamine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The mechanism is plausible but only symptomatic, no FDA-approved application is on record (only NDC listings without an FDA application), and the knowledge graph" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-hyoscyamine-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- A targeted literature search on antimuscarinics in gastroduodenitis or gastritis, and review of whether any trials exist
- Clarification of the knowledge-graph gastritis and gastric ulcer contraindication signals
- Confirmation of the regulatory pathway and of route and formulation compatibility

<!-- review:begin us-lic-20261201s-hyoscyamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the regulatory pathway, given the cancelled US status, and of route and formulation compatibility" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-hyoscyamine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nulev (hyoscyamine sulfate) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ae2a78b2-b811-11e2-9e96-0800200c9a66) |
| 2026-11-24 | Corrected: "the only US authorization on record is cancelled," | Superseded by the program-generated license table (was: Corrected) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “given cancelled status” → premise removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “no FDA-approved application” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

