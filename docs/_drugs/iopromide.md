---
layout: default
title: Iopromide
parent: Model Prediction Only (L5)
nav_order: 806
evidence_level: L5
indication_count: 9
monitor_inn: "IOPROMIDE"
predicted_indications: ["osteoarthritis", "rheumatoid arthritis", "brachyolmia", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "alopecia", "myosclerosis", "hemoglobinopathy", "pseudoachondroplasia"]
last_modified_at: 2026-12-01
description: "Iopromide: predicted new indication Osteoarthritis (evidence level L5). Approved use: Not available"
---

# Iopromide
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

## Iopromide: From Diagnostic Contrast Imaging to Osteoarthritis
{: .text-alpha }

## One-Sentence Summary

Iopromide is an iodinated, non-ionic contrast agent that has been marketed in the United States as Ultravist for injection (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be relevant to **osteoarthritis**, but there are **0 clinical trials** and **0 publications** supporting this prediction, so it is a model output only.

<!-- review:begin us-lic-20261201m-iopromide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Iopromide is an iodinated, non-ionic contrast agent marketed in the United States as Ultravist for injection." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-iopromide-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (the US license record contains no approved indication text) |
| Predicted New Indication | Osteoarthritis |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Number of FDA Applications | 2 (active: 2) |
| Number of approvals | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for iopromide: "Intravascular injection of iopromide opacifies those vessels where the contrast agent is present, permitting radiographic visualization of the internal structures through attenuation of photons. In imaging of the body, iodinated contrast agents diffuse from the vessels into the extravascular space." ([DailyMed: Ultravist (iopromide) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df917c3a-59a2-4ed1-8470-8a5394c73325), label version 2026-03-02; accessed 2026-11-19.) Iopromide is an iodinated, non-ionic contrast agent. It has no known disease-modifying, anti-inflammatory or immunomodulatory pharmacology.

The only plausible link to osteoarthritis is diagnostic: contrast agents are used in joint imaging (arthrography). That is imaging, not treatment. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence or a pharmacological rationale. Other top-ranked predictions are similarly implausible, including rheumatoid arthritis, rare skeletal dysplasias (brachyolmia, pseudoachondroplasia, acromesomelic dysplasia), alopecia, myosclerosis and hemoglobinopathy. This pattern suggests the scores reflect learned similarities rather than a true therapeutic signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA020220 | ULTRAVIST 300 | BAYER HLTHCARE | Injectable; injection | Valid |
| NDA021425 | ULTRAVIST (PHARMACY BULK) | BAYER HLTHCARE | Injectable; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: The interaction screening returned 100 interacting drugs in total. Those listed in the data compiled for this report are mostly rated Major, including:
  - Metformin
  - Amphotericin B (conventional, lipid complex, cholesteryl sulfate and liposomal forms)
  - Aminoglycosides and related antibiotics (kanamycin, neomycin, streptomycin), plus vancomycin and polymyxin B
  - Aminosalicylates (mesalazine, balsalazide, olsalazine, sulfasalazine)
  - Mannitol is rated Moderate.
  - Clotrimazole, acetylsalicylic acid, bupropion, dexamethasone and pantoprazole have an unknown interaction level.
- For warnings and contraindications, please refer to the package insert, as label text was not available for this report.
- For hemoglobinopathies specifically, iodinated contrast agents are generally used with caution in some conditions such as sickle cell disease. This is a safety consideration, not a benefit.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no clinical trials or publications for osteoarthritis, no known mechanism, and the drug is a diagnostic agent rather than a therapeutic one. The package insert warnings and contraindications are also missing.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis for therapeutic activity in osteoarthritis, and mechanism of action data
- Any preclinical or clinical study directly addressing osteoarthritis
- FDA package insert warnings and contraindications, to allow safety screening
- Confirmation of the approved indications from the Ultravist label

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ultravist (iopromide) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df917c3a-59a2-4ed1-8470-8a5394c73325) |
| 2026-12-01 | “Iopromide is an iodinated, non-ionic contrast agent marketed in the Un…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

