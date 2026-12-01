---
layout: default
title: Famciclovir
parent: Model Prediction Only (L5)
nav_order: 691
evidence_level: L5
indication_count: 9
monitor_inn: "FAMCICLOVIR"
predicted_indications: ["post-infectious neuralgia", "sequela of COVID-19", "hepatitis C induced liver cirrhosis", "malignant pleural mesothelioma", "AIDS-related disorder", "malignant epithelioid mesothelioma", "chickenpox", "sarcomatoid mesothelioma", "malignant visceral pleura tumor"]
last_modified_at: 2026-11-24
description: "Famciclovir: predicted new indication Post-infectious neuralgia (evidence level L5). Approved use: Herpes zoster"
---

# Famciclovir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Famciclovir: From Herpes Zoster to Post-Infectious Neuralgia
{: .text-alpha }

## One-Sentence Summary

Famciclovir is an oral antiviral prodrug of penciclovir, originally used to treat herpes zoster (shingles).
The TxGNN model predicts it may be effective for **post-infectious neuralgia** (postherpetic neuralgia), but the only clinical trial found tests a different drug (oxycodone), and **no publications** directly support this prediction.
Evidence is therefore limited to model prediction and indirect mechanistic reasoning.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Herpes zoster |
| Predicted New Indication | Post-infectious neuralgia |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 9) |
| Number of FDA Applications | 9 (active: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for famciclovir: "Famciclovir is an orally administered prodrug of the anti-alpha herpes viral agent penciclovir." ([DailyMed: famciclovir prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2c44b8d2-3b70-4e8b-af03-2e917178f761), label version 2026-11-13; accessed 2026-11-19.) Based on known pharmacology, famciclovir is a prodrug of penciclovir, whose triphosphate form inhibits varicella-zoster virus (VZV) DNA polymerase.

Postherpetic neuralgia is the most common complication of herpes zoster. Starting antiviral treatment early in acute shingles may limit viral replication and nerve damage, which could in turn reduce the risk or severity of subsequent neuralgia.

This link is indirect. Famciclovir is already used for the acute zoster episode, and no study retrieved here shows that it prevents or treats postherpetic neuralgia once established.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT03120962](https://clinicaltrials.gov/study/NCT03120962) | Not applicable | Unknown | 140 | Tests early oxycodone during acute herpes zoster to prevent postherpetic neuralgia. Famciclovir is not the investigational agent, so this offers background context only. |

---

## Literature Evidence

Currently no related literature available for this predicted indication.

---

## US Market Information

The current number and status of the US authorizations are shown in the Quick Overview and in the table below. No approved indication text is recorded for them.

<!-- review:begin us-lic-20261201s-famciclovir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Famciclovir is marketed in the US, and 4 US authorizations are currently valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-famciclovir-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077487 | FAMCICLOVIR | TEVA PHARMS | Tablet; oral | Valid |
| ANDA091114 | FAMCICLOVIR | AUROBINDO PHARMA LTD | Tablet; oral | Valid |
| ANDA201022 | FAMCICLOVIR | MACLEODS PHARMS LTD | Tablet; oral | Valid |
| ANDA202438 | FAMCICLOVIR | HETERO LABS LTD V | Tablet; oral | Valid |
| ANDA078278 | FAMCICLOVIR | CIPLA | Tablet; oral | Discontinued in Drugs@FDA |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindications (model-derived associations, not label text)**: kidney disease and pyoureter are flagged for famciclovir by the TxGNN model (deep learning). This output may reflect similarities the model learned between related diseases, not biological evidence.
- **Drug Interactions**: 84 potential interactions were identified, but severity levels are unclassified. Examples include calcitriol, doxycycline, metformin, omeprazole, morphine, prednisone, simvastatin and vancomycin.

For warnings and full safety information, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but the supporting evidence is only a model prediction plus an indirect mechanistic argument. The sole trial found studies oxycodone rather than famciclovir, and no literature was retrieved.

**To proceed, the following is needed:**
- Clinical studies or systematic reviews testing whether famciclovir reduces the incidence or severity of postherpetic neuralgia
- Detailed mechanism of action data
- Package insert warnings and contraindications (not yet obtained, and required for safety screening)
- Clarification of current US market and supply status
- Renal safety assessment, given the knowledge-graph link to kidney disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: famciclovir prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2c44b8d2-3b70-4e8b-af03-2e917178f761) |
| 2026-12-01 | “4 currently valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

