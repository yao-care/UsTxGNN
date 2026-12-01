---
layout: default
title: Gadodiamide
parent: Model Prediction Only (L5)
nav_order: 743
evidence_level: L5
indication_count: 1
monitor_inn: "GADODIAMIDE"
predicted_indications: ["rheumatoid arthritis"]
last_modified_at: 2026-11-24
description: "Gadodiamide: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not available in the data compiled for this report (a diagnostic MRI…"
---

# Gadodiamide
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

## Gadodiamide: From Contrast-Enhanced MRI Imaging to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Gadodiamide is a gadolinium-based contrast agent for magnetic resonance imaging (MRI); its US brand name is OMNISCAN.
The TxGNN model predicts it may be effective for **Rheumatoid Arthritis**, but there are **0 clinical trials** and only **3 publications**, all of which use the drug as an imaging aid rather than as a treatment.
This prediction is most likely a computational artifact and is not supported as a therapeutic direction.

<!-- review:begin us-lic-20261201s-gadodiamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Gadodiamide is a gadolinium-based contrast agent for magnetic resonance imaging (MRI), marketed in the US as OMNISCAN." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-gadodiamide-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (a diagnostic MRI contrast agent) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9916 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 2) |
| Number of FDA Applications | 2 (active: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of gadodiamide as: Diagnostic agent ([ChEMBL CHEMBL1200346 (gadodiamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200346), CC BY-SA 3.0; accessed 2026-11-19.) Gadodiamide is a gadolinium-based MRI contrast agent. It enhances image contrast and has no known therapeutic target or anti-inflammatory activity.

The three retrieved publications used gadolinium-enhanced MRI to visualize inflamed joints in rheumatoid arthritis and other inflammatory joint diseases, for example to assess synovitis and predict bone erosions. They support a **diagnostic or imaging-assessment role**, not treatment of the disease.

The high TxGNN score (0.9916) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No disease-modifying mechanism is supported.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11669155](https://pubmed.ncbi.nlm.nih.gov/11669155/) | 2001 | Cohort (diagnostic imaging) | The Journal of Rheumatology | MRI features of wrist and finger joints compared across early RA, established RA, other arthritis and arthralgia |
| [11976868](https://pubmed.ncbi.nlm.nih.gov/11976868/) | 2002 | Cohort (longitudinal imaging) | European Radiology | In 84 patients, MRI synovial volume and bone marrow oedema were assessed for predicting bone erosion progression at 1 year |
| [11419149](https://pubmed.ncbi.nlm.nih.gov/11419149/) | 2001 | Comparative imaging study | European Radiology | Low-field extremity MRI (0.2 T) compared with high-field MRI (1.5 T) in 103 patients with arthritic small joints, including patient acceptance |

All three studies concern imaging diagnosis, not therapeutic efficacy.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA020123 | OMNISCAN | GE HEALTHCARE | Injectable; injection | Valid |
| NDA022066 | OMNISCAN | GE HEALTHCARE | Injectable; injection | Discontinued in Drugs@FDA |

<!-- licenses:end -->

---

## Safety Considerations

- **Drug Interactions**: The interaction query returned 100 records. Most are of unknown severity, and one is rated Moderate (acebutolol). Others listed include calcitriol, pantoprazole, omeprazole, vancomycin, prednisone, simvastatin and dexamethasone. The clinical significance of these entries is not established.
- **Class-level concern**: Gadolinium retention and nephrogenic systemic fibrosis risk are known concerns for gadolinium-based agents and would weigh heavily against any chronic therapeutic use.

Please refer to the package insert for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Gadodiamide is a diagnostic contrast agent with no known therapeutic mechanism. The available literature supports only an imaging role in rheumatoid arthritis, there are no clinical trials. The high TxGNN score is probably a TxGNN model (deep learning) artifact.

<!-- review:begin us-lic-20261106-gadodiamide-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The available literature supports only an imaging role in rheumatoid arthritis, there are no clinical trials, and the license is cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-gadodiamide-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data, and any evidence of a therapeutic pharmacological effect in inflammatory arthritis
- Preclinical evidence of anti-inflammatory or disease-modifying activity
- A risk assessment of gadolinium retention and nephrogenic systemic fibrosis for any therapeutic use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "and the license is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200346 (gadodiamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200346) |
| 2026-12-01 | “marketed in the US as OMNISCAN” → US brand name OMNISCAN | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

