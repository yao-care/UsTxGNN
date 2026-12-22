---
layout: default
title: Quinidine
parent: Model Prediction Only (L5)
nav_order: 1102
drugbank_id: DB00908
evidence_level: L5
indication_count: 1
monitor_inn: "QUINIDINE"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
last_modified_at: 2026-11-24
description: "Quinidine: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Atrial fibrillation"
---

# Quinidine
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

## Quinidine: From Atrial Fibrillation to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Quinidine was originally used to treat atrial fibrillation and malaria.
The TxGNN model predicts it may be effective for **Nephrogenic Syndrome of Inappropriate Antidiuresis (NSIAD)**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Atrial fibrillation; malaria |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9927 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 68) |
| Number of FDA Applications | 68 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for quinidine: "In patients with malaria, quinidine acts primarily as an intra-erythrocytic schizonticide, with little effect upon sporozites or upon pre-erythrocytic parasites. Quinidine is gametocidal to Plasmodium vivax and P. malariae, but not to P. falciparum." ([DailyMed: quinidine gluconate prescribing information, Golden State Medical Supply](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ad2ad985-cca2-25b5-e053-2995a90a402f), label version 2024-08-27; accessed 2026-11-19.) Based on known information, quinidine is a class Ia antiarrhythmic (a sodium and potassium channel blocker) and also has antimalarial activity. Its efficacy in atrial fibrillation and malaria is established.

NSIAD is caused by gain-of-function variants in the vasopressin V2 receptor gene (AVPR2) or, in some cases, GNAS. These variants cause the kidney collecting duct to reabsorb water inappropriately even when vasopressin levels are low. A possible link is that quinidine's ion channel activity or off-target effects influence renal water handling or vasopressin signaling. This is speculative, and the data compiled for this report contain no evidence supporting it. The high score (0.9927) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The model's rank for this prediction is 16,214.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261105-quinidine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All five authorizations are valid, and the drug is currently marketed in the US." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-quinidine-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA088072 | QUINIDINE SULFATE | EPIC PHARMA LLC | Tablet; oral | Valid |
| ANDA089338 | QUINIDINE GLUCONATE | SUN PHARM INDUSTRIES | Tablet, extended release; oral | Valid |
| ANDA212589 | QUINIDINE GLUCONATE | ADAPTIS | Tablet, extended release; oral | Valid |
| ANDA202934 | DEXTROMETHORPHAN HYDROBROMIDE AND QUINIDINE SULFATE | ACTAVIS ELIZABETH | Capsule; oral | Valid |
| ANDA204196 | DEXTROMETHORPHAN HYDROBROMIDE AND QUINIDINE SULFATE | SUN PHARM | Capsule; oral | Valid |

Showing 5 of 68 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged as contraindications in the knowledge graph** (not label text): long QT syndrome (including familial), torsades de pointes, heart failure, atrioventricular block, progressive familial heart block, left bundle branch block, digitalis poisoning, hypotensive disorder, myasthenia gravis (including adult-onset) and other neuromuscular junction disease, kidney disease, liver disease, gallbladder disease, thrombocytopenia, potassium deficiency, psoriasis and parapsoriasis, pulmonary emphysema, and esophageal dyskinesia.
- **Drug Interactions**: 100 interactions were identified; the 20 retrieved include the following.
  - **Major**: loperamide, clarithromycin, picosulfuric acid, polyethylene glycol (3350 with electrolytes), dolasetron, eliglustat, palonosetron.
  - **Moderate**: famotidine, ranitidine, cimetidine, metformin, aprepitant, acetylsalicylic acid, bisacodyl, glycopyrronium, chlorpropamide, potassium citrate, eluxadoline, glimepiride, trospium.

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but no clinical trials, literature, or mechanistic data support it (Evidence Level L5). Quinidine also carries significant cardiac and interaction risks, and these matter for a condition like NSIAD, which is a rare disorder.

<!-- review:begin us-lic-20261106-quinidine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 5 of 5 authorizations valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-quinidine-2 -->

**To proceed, the following is needed:**
- Mechanism of action data (MOA) and an evaluation of a plausible link to AVPR2/GNAS signaling or renal water handling
- Preclinical or in vitro evidence showing quinidine's effect on vasopressin V2 receptor signaling or collecting duct water transport
- FDA package insert warnings and contraindications, for formal safety screening
- A literature and trial search for NSIAD treatments to confirm the absence of supporting evidence
- A risk-benefit assessment of QT prolongation and the major drug interactions in the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All five authorizations are valid, and the drug is currently marketed in the US" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 5 of 5 authorizations valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: quinidine gluconate prescribing information, Golden State Medical Supply](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ad2ad985-cca2-25b5-e053-2995a90a402f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

