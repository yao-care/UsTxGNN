---
layout: default
title: Metaxalone
parent: Model Prediction Only (L5)
nav_order: 904
evidence_level: L5
indication_count: 3
monitor_inn: "METAXALONE"
predicted_indications: ["infectious otitis media", "endocarditis", "endocardial fibroelastosis"]
last_modified_at: 2026-11-24
description: "Metaxalone: predicted new indication Infectious otitis media (evidence level L5). In the US: 10 FDA applications (7 active)"
---

# Metaxalone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Metaxalone: Infectious otitis media
{: .text-alpha }

## One-Sentence Summary

Metaxalone is an oral skeletal muscle relaxant. The original indication text is not available in the data compiled for this report.
The TxGNN model predicts it may be effective for **infectious otitis media**, but **0 clinical trials** and **0 publications** currently support this direction.
The prediction comes from the TxGNN model (deep learning) alone and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Infectious otitis media |
| TxGNN Prediction Score | 0.9906 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 10) |
| Number of FDA Applications | 10 (active: 7) |
| Recommended Decision | Hold |

Two other predictions were also reviewed: **endocarditis** (0.9902) and **endocardial fibroelastosis** (0.9900). Both are L5 with no trials or literature, and both are also recommended as Hold.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for metaxalone: "The mechanism of action of metaxalone in humans has not been established, but may be due to general central nervous system (CNS) depression. Metaxalone has no direct action on the contractile mechanism of striated muscle, the motor end plate, or the nerve fiber." ([DailyMed: metaxalone prescribing information, Misemer Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d0276e7b-a1c9-61f3-e053-2a95a90ae3aa), label version 2026-11-12; accessed 2026-11-19.) Metaxalone is a centrally acting skeletal muscle relaxant, and its mechanism is not well defined. It is thought to act through general central nervous system depression rather than a direct effect on muscle.

No established mechanistic link to infectious otitis media was identified. Metaxalone has no known antimicrobial, anti-inflammatory, or Eustachian tube-modulating activity. The high TxGNN score comes from the TxGNN model (deep learning) and most likely reflects similarities the model learned between related diseases, not biological evidence or plausibility. Standard otitis media therapy (antibiotics and analgesics) is well established, so there is no clear unmet need that metaxalone would address.

The other two predictions fare no better:
- **Endocarditis:** A serious infection treated with prolonged targeted antimicrobials and sometimes surgery. Metaxalone has no antimicrobial or cardiovascular activity, and its 53 recorded drug interactions would add complexity in the polypharmacy typical of these patients.
- **Endocardial fibroelastosis:** A rare pediatric condition. Metaxalone has no known antifibrotic or cardioprotective activity and is not recommended under age 12.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040445 | METAXALONE | SANDOZ | Tablet; oral | Valid |
| ANDA040486 | METAXALONE | MOUNTAIN | Tablet; oral | Valid |
| ANDA203399 | METAXALONE | AMNEAL PHARMS | Tablet; oral | Valid |
| ANDA203695 | METAXALONE | ACTAVIS LABS FL INC | Tablet; oral | Valid |
| ANDA204770 | METAXALONE | LANNETT CO INC | Tablet; oral | Valid |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-metaxalone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, and four valid authorizations remain." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-metaxalone-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from drug-disease edges in the TxGNN knowledge graph, not label text): liver failure, acute liver failure, hepatitis, and hemolytic anemia.
- **Drug Interactions:** 53 interactions are recorded in total. Major-level interactions include:
  - Morphine (including liposomal morphine)
  - Codeine
  - Hydrocodone

  Moderate-level interactions include:
  - Cannabinoids: dronabinol, nabilone
  - Opioid-related: naltrexone, opium
  - Antihistamines: promethazine, chlorpheniramine, cetirizine, brompheniramine, carbinoxamine, clemastine, mepyramine, doxylamine
  - Others: ethanol, metoclopramide, sibutramine, dextromethorphan

  Most of these involve additive central nervous system depression.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, with no clinical trials, no literature, and no plausible mechanistic link to infectious otitis media. In addition, well-established standard therapies already exist, so there is no practical development pathway.

<!-- review:begin us-lic-20261106-metaxalone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed with four valid US licenses and well-established standard therapies already exist, so there is no practical development pathway." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-metaxalone-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data, to assess any biological link to the predicted indication
- Preclinical or mechanistic evidence supporting a role in otitis media
- Confirmation of the original approved indication and a feasible regulatory pathway given the cancelled licenses

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "and four valid authorizations remain" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with four valid US licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: metaxalone prescribing information, Misemer Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d0276e7b-a1c9-61f3-e053-2a95a90ae3aa) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

