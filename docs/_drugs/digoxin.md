---
layout: default
title: Digoxin
parent: Model Prediction Only (L5)
nav_order: 608
evidence_level: L5
indication_count: 5
monitor_inn: "DIGOXIN"
predicted_indications: ["Prinzmetal angina", "duodenal obstruction", "duodenal ulcer (disease)", "duodenogastric reflux", "hypoalphalipoproteinemia"]
last_modified_at: 2026-11-24
description: "Digoxin: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Atrial fibrillation"
---

# Digoxin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Digoxin: From Atrial Fibrillation to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Digoxin is a cardiac glycoside, originally used to treat atrial fibrillation and digitalis poisoning.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but there are currently **0 clinical trials** and only **1 indirect publication** (a review on antihypertensive chronopharmacology) supporting this direction. This is a model prediction without clinical support.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Atrial fibrillation; digitalis poisoning |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 20) |
| Number of FDA Applications | 20 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for digoxin: "All of digoxin’s actions are mediated through its effects on Na-K ATPase. This enzyme, the “sodium pump,” is responsible for maintaining the intracellular milieu throughout the body by moving sodium ions out of and potassium ions into cells." ([DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707), label version 2025-10-17; accessed 2026-11-19.) From general pharmacological knowledge, digoxin inhibits Na+/K+-ATPase, which raises intracellular calcium, increases myocardial contractility and slows atrioventricular conduction. This underlies its use in atrial fibrillation rate control.

The link to Prinzmetal (vasospastic) angina is weak. This condition is driven by coronary artery vasospasm. Higher intracellular calcium in vascular smooth muscle could, in theory, worsen rather than relieve vasospasm. The only retrieved publication is a review of chronopharmacology in antihypertensive treatment, which does not address digoxin in vasospastic angina.

The high TxGNN score (0.9981) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. A potential safety concern cannot be excluded.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10736610](https://pubmed.ncbi.nlm.nih.gov/10736610/) | 1999 | Review | Acta Physiol Pharmacol Bulg | Chronopharmacology and its impact on antihypertensive treatment. Indirect; does not address digoxin in vasospastic angina |

## US Market Information

Approved indication text was not available in the compiled data; the current number and status of FDA applications are shown in the Quick Overview and in the table below. The main authorizations are:

<!-- review:begin us-lic-20261201s-digoxin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 11 valid authorizations; approved indication text was not available in the compiled data." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-digoxin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040282 | DIGOXIN | RISING | Tablet; oral | Valid |
| ANDA040481 | DIGOXIN | SANDOZ | Injectable; injection | Valid |
| ANDA076268 | DIGOXIN | STEVENS J | Tablet; oral | Valid |
| ANDA077002 | DIGOXIN | HIKMA | Tablet; oral | Valid |
| ANDA083391 | DIGOXIN | HIKMA | Injectable; injection | Valid |

Showing 5 of 20 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-related cautions (knowledge graph, not label text)**: Digoxin is linked to contraindication or caution signals in several conditions. Notable ones include:
  - Cardiac: myocardial infarction, Wolff-Parkinson-White syndrome, sick sinus syndrome, atrioventricular block, ventricular fibrillation, hypertrophic and restrictive cardiomyopathy, myocarditis, constrictive pericarditis, cor pulmonale
  - Metabolic and renal: kidney disease, potassium deficiency, hypercalcemia, nephrocalcinosis, phosphorus metabolism disease, hypothyroidism and myxedema
- **Drug Interactions**: 100 interactions were identified (DDInter). Examples at Moderate level include acarbose, rabeprazole, doxycycline, tetracycline, epinephrine, metformin, bupropion, amphotericin B, acetylsalicylic acid, cholecalciferol, calcium phosphate and corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone). Minor interactions include atropine, hyoscyamine, glycopyrronium and albiglutide.

Please refer to the package insert for full warnings and contraindications, as label text was not available in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no clinical trials and no relevant literature. The known pharmacology (raised intracellular calcium) may even be unfavorable in vasospastic angina. Label safety data is missing.

<!-- review:begin us-lic-20261201s-digoxin-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 11 valid authorizations, and label safety data is missing." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-digoxin-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data confirmed from DrugBank
- Preclinical or mechanistic evidence on digoxin in coronary vasospasm, including safety assessment
- Systematic literature search specific to digoxin and vasospastic angina
- Clarification of current US marketing status (current status shown in the Quick Overview and in the table under US Market Information)

<!-- review:begin us-lic-20261201s-digoxin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of current US marketing status, given the 11 valid authorizations" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-digoxin-2 -->

**Other predictions reviewed (all L5, Hold):** duodenal obstruction, duodenal ulcer, duodenogastric reflux, obsolete susceptibility to ischemic stroke and hypoalphalipoproteinemia. None has clinical trials or a plausible supporting mechanism, and the stroke entry is an obsolete ontology term that should be excluded.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707) |
| 2026-12-01 | “marketed with 11 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “given 11 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “marketed, 11 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

