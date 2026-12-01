---
layout: default
title: Nitrous Oxide
parent: Model Prediction Only (L5)
nav_order: 974
evidence_level: L5
indication_count: 1
monitor_inn: "NITROUS OXIDE"
predicted_indications: ["benign prostatic hyperplasia (disease)"]
last_modified_at: 2026-11-24
description: "Nitrous Oxide: predicted new indication Benign prostatic hyperplasia (evidence level L5). Approved use: Not specified in the US license records compiled for this report"
---

# Nitrous Oxide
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

## Nitrous Oxide: From Anesthesia and Analgesia to Benign Prostatic Hyperplasia
{: .text-alpha }

## One-Sentence Summary

Nitrous oxide is an inhaled gas widely used as an anesthetic and analgesic. The TxGNN model predicts it may be effective for **benign prostatic hyperplasia (BPH)**, but only **1 clinical trial** and **1 publication** are linked to this prediction, and neither tests BPH treatment. The evidence is weak and the prediction is not supported by a plausible mechanism.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not specified in the US license records compiled for this report |
| Predicted New Indication | Benign prostatic hyperplasia |
| TxGNN Prediction Score | 0.9952 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 7; OTC monograph / unapproved listings: 6) |
| Number of FDA Applications | 7 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available for this drug in the data compiled for this report. Nitrous oxide is generally understood as an inhaled anesthetic and analgesic with NMDA receptor antagonism and anxiolytic effects.

The review found no credible mechanistic link between nitrous oxide and BPH. It has no known action on prostate growth, androgen signaling, or prostate smooth muscle tone. The very high TxGNN score (0.9952) is a model output and is not backed by pharmacological rationale or clinical data showing disease modification.

The only clinical connection is procedural. Nitrous oxide has been used to reduce anxiety and pain during prostate-related procedures, which is not treatment of BPH itself. The prediction should be treated with caution.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT05803096](https://clinicaltrials.gov/study/NCT05803096) | Phase 4 | Completed | 143 | Self-administered nitrous oxide during transrectal prostate biopsy to reduce anxiety and pain. It addresses procedural comfort, not BPH, and the population is not defined by BPH. It suggests feasibility of use in urologic procedures only. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9223887](https://pubmed.ncbi.nlm.nih.gov/9223887/) | 1997 | Case report | Masui (Japanese Journal of Anesthesiology) | Anesthetic management of a patient with pure autonomic failure undergoing suprapubic prostatectomy. It concerns anesthesia technique, not BPH treatment. |

## US Market Information

The current status of the listed authorizations is shown in the Quick Overview and in the table below, and no approved indication text is recorded for them.

<!-- review:begin us-lic-20261124b-nitrous_oxide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three listed authorizations are valid," Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-nitrous_oxide-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA205704 | NITROUS OXIDE, USP | AIR LIQUIDE AMERICA SPECIALITY GASES | Gas; inhalation | Valid |
| NDA206009 | NITROUS OXIDE, USP | NITROUS OXIDE CORP | Gas; inhalation | Valid |
| NDA206014 | NITROUS OXIDE, USP | NITROUS OXIDE OF CANADA | Gas; inhalation | Valid |
| NDA208069 | NITROUS OXIDE, USP | STRATA MEDICAL INNOVATIONS | Gas; inhalation | Valid |
| NDA209989 | NITROUS OXIDE, USP | MATHESON TRI-GAS INC | Gas; inhalation | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: Five interactions were identified.
  - **Major**: Methotrexate
  - **Moderate**: Morphine, Opium, Codeine, Hydrocodone

Please refer to the package insert for other safety information, including warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score is not supported by a plausible mechanism or by any study of BPH treatment. The one trial and one publication relate only to procedural anesthesia and anxiety. The key safety labeling information could not be obtained.

<!-- review:begin us-lic-20261106-nitrous_oxide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with three valid licenses, and the key safety labeling information could not be obtained." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nitrous_oxide-1 -->

**To proceed, the following is needed:**
- Mechanism of action data and a plausible pharmacological rationale for an effect on BPH
- Preclinical or clinical studies that test BPH outcomes directly
- FDA package insert warnings and contraindications for a full safety review
- Clarification of the original approved indications and current regulatory status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with three valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Corrected: "All three listed authorizations are valid," | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

