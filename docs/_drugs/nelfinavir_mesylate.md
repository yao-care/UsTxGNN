---
layout: default
title: Nelfinavir Mesylate
parent: Model Prediction Only (L5)
nav_order: 996
evidence_level: L5
indication_count: 4
drugbank_id: DB00220
monitor_inn: "Nelfinavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
last_modified_at: 2026-12-19
description: "Nelfinavir Mesylate: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In the US: 3 FDA applications (2 active)"
---

# Nelfinavir Mesylate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Nelfinavir Mesylate: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Nelfinavir mesylate is an HIV protease inhibitor marketed in the United States as VIRACEPT.
The TxGNN model predicts it may be relevant to **feline acquired immunodeficiency syndrome**, but **no clinical trials and no publications** were found for this disease in the data compiled for this report, so the prediction rests on the model score and a mechanistic argument alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 3) |
| Number of FDA Applications | 3 (active: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for nelfinavir mesylate: "Nelfinavir is an inhibitor of the HIV-1 protease. […] Nelfinavir is an inhibitor of the HIV-1 protease. Inhibition of the viral protease prevents cleavage of the gag and gag-pol polyprotein resulting in the production of immature, non-infectious virus." ([DailyMed: Viracept (nelfinavir mesylate) prescribing information, AGOURON](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e72c2bc6-9462-4a2e-8e1d-b97592376cbd), label version 2025-12-11; accessed 2026-12-19.) Nelfinavir is known as an HIV-1 protease inhibitor, which blocks the viral enzyme needed to mature new virus particles.

Feline immunodeficiency virus (FIV) is a lentivirus related to HIV, and it has its own protease. That gives a plausible biological reason to test the drug. However, FIV protease differs from the HIV-1 enzyme in substrate specificity and is known to respond poorly to many HIV-1 protease inhibitors, so activity against FIV cannot be assumed.

The very high score of 0.9994 most likely reflects the drug's closeness to HIV-related entities in the model's network rather than direct evidence. It should not be read as proof of efficacy.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for this disease.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA020779 | VIRACEPT | AGOURON PHARMS | Tablet; oral | Valid |
| NDA021503 | VIRACEPT | AGOURON PHARMS | Tablet; oral | Valid |
| NDA020778 | VIRACEPT | AGOURON PHARMS | Powder; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

Two of the three single-ingredient authorizations are valid and one is cancelled.

---

## Safety Considerations

Please refer to the package insert for safety information.

No drug-interaction records were found in the data compiled for this report. Note that HIV protease inhibitors, including nelfinavir, are known to cause lipid abnormalities, which should be kept in mind for any new use.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No study in the compiled data directly addresses feline acquired immunodeficiency syndrome, so the evidence level is L5. The prediction is supported only by a model score and an untested mechanistic argument, and FIV protease is known to respond poorly to many HIV-1 protease inhibitors.

**To proceed, the following is needed:**
- In vitro testing of nelfinavir against FIV protease and FIV replication in feline cells
- Mechanism-of-action data and package insert warnings and contraindications (currently missing)
- A veterinary development and regulatory pathway, since this is an animal disease and the current US authorizations cover human use

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Viracept (nelfinavir mesylate) prescribing information, AGOURON](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e72c2bc6-9462-4a2e-8e1d-b97592376cbd) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

