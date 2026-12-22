---
layout: default
title: Dextromethorphan
parent: Model Prediction Only (L5)
nav_order: 599
drugbank_id: DB00514
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "DEXTROMETHORPHAN"
predicted_indications: ["nasal cavity disease", "faucial diphtheria", "trigeminal autonomic cephalalgia", "cervical disc degenerative disorder", "allergic urticaria"]
description: "Dextromethorphan: predicted new indication Nasal cavity disease (evidence level L5). In the US: 42 FDA applications (33 active), plus 1754 OTC monograph/unapproved NDC listings"
---

# Dextromethorphan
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

## Dextromethorphan: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Dextromethorphan was originally used for upper respiratory conditions such as allergic rhinitis, vasomotor rhinitis, pharyngitis, common cold and headache disorder.
The TxGNN model predicts it may be effective for **nasal cavity disease**, but **no clinical trials and no publications** currently support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 33 of 42; OTC monograph / unapproved listings: 1754) |
| Number of FDA Applications | 42 (active: 33) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for dextromethorphan hydrobromide, bupropion hydrochloride (a combination product containing dextromethorphan): "Dextromethorphan is an uncompetitive antagonist of the NMDA receptor (an ionotropic glutamate receptor) and a sigma-1 receptor agonist. The mechanism of dextromethorphan in the treatment of MDD and agitation associated with dementia due to Alzheimer’s disease is unclear." ([DailyMed: Auvelity (dextromethorphan hydrobromide, bupropion hydrochloride) prescribing information, Axsome Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dcefda7c-9a68-278e-e053-2995a90aec79), label version 2026-08-17; accessed 2026-11-19.) From general pharmacology, dextromethorphan is an NMDA receptor antagonist and sigma-1 agonist with central antitussive (cough-suppressing) activity. It does not have an established direct effect on nasal mucosal disease.

The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Dextromethorphan is already linked to allergic rhinitis, vasomotor rhinitis and rhinitis, all of which are nasal cavity conditions. The prediction therefore looks like an extension of existing rhinitis-related uses rather than a newly identified mechanism. Any benefit would probably be symptomatic (for example, cough relief), not disease-modifying.

Other predicted indications show a similar pattern:

- **Acute laryngopharyngitis (0.9998)**: Likely driven by overlap with pharyngitis and common cold; at most symptomatic cough relief.
- **Faucial diphtheria (0.9936)**: Implausible as a therapeutic target. It is a bacterial toxin-mediated infection, and dextromethorphan has no antibacterial or antitoxin activity.
- **Trigeminal autonomic cephalalgia (0.9932)**: A plausible but unverified hypothesis via NMDA antagonism and central sensitization in trigeminal pain pathways.
- **Cervical disc degenerative disorder (0.9930)**: Only an indirect link, through possible modulation of neuropathic pain.
- **Allergic urticaria (0.9925)**: No established antihistaminic or mast-cell activity; the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin us-lic-20261105-dextromethorphan-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All five US authorizations are valid, and the drug is currently marketed in the US." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-dextromethorphan-1 -->

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091135 | DEXTROMETHORPHAN POLISTIREX | TRIS PHARMA INC | Suspension, extended release; oral | Valid |
| ANDA203133 | DEXTROMETHORPHAN POLISTIREX | AMNEAL | Suspension, extended release; oral | Valid |
| ANDA218417 | DEXTROMETHORPHAN POLISTIREX | AUROBINDO PHARMA LTD | Suspension, extended release; oral | Valid |
| NDA018658 | DELSYM | RECKITT BENCKISER | Suspension, extended release; oral | Valid |
| ANDA040649 | PROMETHAZINE DM | PAI HOLDINGS | Syrup; oral | Valid |

Showing 5 of 1796 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for safety information.

**Contraindication-related conditions (knowledge graph, not label text):** The knowledge graph links dextromethorphan to contraindications in several disease areas. These should be verified against the label before any development:
- Cardiovascular: hypertension, hypotensive disorder, long QT syndrome (including familial), torsades de pointes
- Hepatic, renal and digestive: liver failure, liver disease, kidney disease, pancreatitis, gallbladder disease, peptic and gastric ulcer, inflammatory bowel disease
- Neurological and respiratory: epilepsy, COPD, bronchitis
- Endocrine and metabolic: diabetes mellitus, diabetic ketoacidosis, hypothyroidism, adrenocortical insufficiency, potassium deficiency
- Other: thrombocytopenia, benign prostatic hyperplasia, dermatitis herpetiformis

**Drug Interactions:** 100 interactions were identified. The major ones are:
- **Serotonergic agents** (serotonin syndrome and related concerns): dexfenfluramine, fenfluramine, lorcaserin, sibutramine
- **5-HT3 antagonists** (listed as major): dolasetron, granisetron, ondansetron, palonosetron

Notable moderate interactions include bupropion, cimetidine, morphine (including liposomal), opium, metoclopramide, dronabinol, nabilone, eliglustat, mazindol, phentermine and glycerol phenylbutyrate.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has the highest model score but no clinical trial or literature support (Evidence Level L5). The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Because no label safety data were available, there is no basis to advance.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data to assess a plausible link to nasal mucosal disease
- A literature and trial search specific to nasal cavity disease, to determine whether any real-world evidence exists
- Clarification of route compatibility for any intranasal or other new formulation
- A safety assessment covering the knowledge-graph contraindications (cardiac QT risk in particular) and serotonergic interactions

<!-- review:begin us-lic-20261106-dextromethorphan-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the cancelled regulatory status and of route compatibility for any intranasal or other new formulation" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dextromethorphan-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All five US authorizations are valid, and the drug is currently marketed in the US" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "of the cancelled regulatory status and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Auvelity (dextromethorphan hydrobromide, bupropion hydrochloride) prescribing information, Axsome Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dcefda7c-9a68-278e-e053-2995a90aec79) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

