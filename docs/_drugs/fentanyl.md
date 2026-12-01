---
layout: default
title: Fentanyl
parent: Model Prediction Only (L5)
nav_order: 700
evidence_level: L5
indication_count: 2
monitor_inn: "FENTANYL"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "Tourette syndrome"]
last_modified_at: 2026-11-24
description: "Fentanyl: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not specified in the available data"
---

# Fentanyl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Fentanyl: From Opioid Analgesia to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Fentanyl is a potent mu-opioid receptor agonist, and the data compiled for this report do not list a specific approved indication for it.
The TxGNN model predicts it may be effective for **Nephrogenic Syndrome of Inappropriate Antidiuresis (NSIAD)**,
but there are currently **0 clinical trials** and **0 publications** supporting this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not specified in the available data |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 9 of 39) |
| Number of FDA Applications | 39 (active: 9) |
| Recommended Decision | Hold |

A second prediction, Tourette syndrome (score 0.9905), was also evaluated. It likewise has no supporting trials or literature, and its recommendation is also Hold (see the conclusion).

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fentanyl: "Fentanyl Citrate Injection is an opioid agonist, whose principal actions of therapeutic value are analgesia and sedation." ([DailyMed: fentanyl citrate prescribing information, Phlow Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58dcd3f7-e3d8-4929-a186-8f680a51ff11), label version 2026-10-23; accessed 2026-11-19.) Fentanyl is generally known as a mu-opioid receptor agonist, but this report does not rely on any more detailed mechanistic data.

**The mechanistic link is weak.** Opioids can influence vasopressin (ADH) release and may cause antidiuresis through central mechanisms. NSIAD, however, is caused by gain-of-function variants in the vasopressin V2 receptor (AVPR2) or, in some cases, GNAS-related signaling. In this condition ADH is low or undetectable and the defect lies in the kidney. Modulating central ADH release with an opioid would not be expected to correct a constitutively active receptor. Opioid-induced antidiuresis would be an adverse effect, not a therapeutic benefit.

The high TxGNN score (0.9946) is a computational prediction only. No trial or publication in the data supports it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- review:begin us-lic-20261105-fentanyl-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One further authorization (ANDA212086, Fresenius Kabi, injection solution) is also valid. All six authorizations are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-fentanyl-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076258 | FENTANYL-37 | MYLAN TECHNOLOGIES | Film, extended release; transdermal | Valid |
| ANDA077154 | FENTANYL-75 | SPECGX LLC | Film, extended release; transdermal | Valid |
| ANDA077449 | FENTANYL-75 | DIFGEN PHARMS | Film, extended release; transdermal | Valid |
| ANDA202097 | FENTANYL-100 | KINDEVA | Film, extended release; transdermal | Valid |
| ANDA210762 | FENTANYL CITRATE PRESERVATIVE FREE | FRESENIUS KABI USA | Injectable; injection | Valid |

Showing 5 of 39 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

**Contraindication signals from the knowledge graph (not label text).** The TxGNN knowledge graph links fentanyl to the following conditions through contraindication edges. These come from the graph, not from package insert text:
- **Cardiovascular:** hypertension, hypotensive disorder, orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy, long QT syndrome (including familial), torsades de pointes
- **Respiratory:** COPD (including severe early onset), asthma (intrinsic and allergic)
- **Hepatic, renal and gastrointestinal:** liver failure, liver disease, kidney disease, pyoureter, pancreatitis, gallbladder disease, inflammatory bowel disease
- **Neurological and psychiatric:** basal ganglia disease, focal hand dystonia, blepharospasm, anxiety disorder, neurotic disorder, dysthymic disorder, substance abuse/dependence
- **Other:** potassium deficiency disease, benign prostatic hyperplasia

**Drug interactions.** The interaction query returned 100 records, and 20 are shown in the data compiled for this report.
- **Major:** alvimopan, aprepitant, bupropion, clarithromycin, clotrimazole, dexamethasone, dexfenfluramine, dolasetron, fenfluramine, granisetron, lorcaserin
- **Moderate:** atropine, cimetidine, clidinium, dicyclomine, dronabinol, eluxadoline, glycerol phenylbutyrate, glycopyrronium, hyoscyamine

Please refer to the package insert for formal warnings and contraindications. These were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5). No clinical trials or literature support it, and the proposed mechanism is not plausible. NSIAD is a receptor-level defect in the kidney, and opioid-related antidiuresis would be an adverse effect. Fentanyl also carries high risks of respiratory depression, dependence and abuse.

<!-- review:begin us-lic-20261106-fentanyl-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Fentanyl also carries high risks of respiratory depression, dependence and abuse, and it is marketed in the US with six valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fentanyl-2 -->

The second prediction, Tourette syndrome, is also held. The link there is speculative. Small studies have explored opioid antagonists or partial agonists, not full mu agonists like fentanyl, and no supporting trials or literature were provided.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data (for example, from DrugBank)
- Any preclinical or clinical evidence linking fentanyl to NSIAD, such as AVPR2 or GNAS signaling studies
- A clear original indication from the approval records
- A risk-benefit assessment given the abuse liability

<!-- review:begin us-lic-20261106-fentanyl-3 -->

> **Review correction (2026-11-06)**: Originally stated: "A risk-benefit assessment given the abuse liability and the cancelled market status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fentanyl-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All six authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with six valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "and the cancelled market status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fentanyl citrate prescribing information, Phlow Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58dcd3f7-e3d8-4929-a186-8f680a51ff11) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

