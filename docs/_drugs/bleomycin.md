---
layout: default
title: Bleomycin
parent: Model Prediction Only (L5)
nav_order: 464
evidence_level: L5
indication_count: 5
monitor_inn: "BLEOMYCIN"
predicted_indications: ["cauda equina neoplasm", "adult astrocytic tumour", "primary pulmonary lymphoma", "pulmonary blastoma", "well-differentiated fetal adenocarcinoma of the lung"]
last_modified_at: 2026-11-24
description: "Bleomycin: predicted new indication cauda equina neoplasm (evidence level L5). In the US: 9 FDA applications (4 active)"
---

# Bleomycin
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

## Bleomycin: DNA strand-breaking cytotoxic antibiotic → cauda equina neoplasm
{: .text-alpha }

## One-Sentence Summary

Bleomycin is a cytotoxic antibiotic that damages tumour-cell DNA and has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **cauda equina neoplasm**.
The data compiled for this report contain **no registered clinical trials** and **1 publication**, and that publication does not study bleomycin for this disease, so support rests on the model prediction alone.

<!-- review:begin us-lic-20261201m-bleomycin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Bleomycin is a cytotoxic antibiotic that damages tumour-cell DNA and is already marketed in the United States." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-bleomycin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | cauda equina neoplasm |
| TxGNN Prediction Score | 0.9930 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 9) |
| Number of FDA Applications | 9 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for bleomycin: "Although the exact mechanism of action of bleomycin is unknown, available evidence indicates that the main mode of action is the inhibition of DNA synthesis with some evidence of lesser inhibition of RNA and protein synthesis. Bleomycin is known to cause single, and to a lesser extent, double-stranded breaks in DNA." ([DailyMed: Bleomycin (bleomycin sulfate) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=640602f9-a7df-46f0-a9b1-19c471008bee), label version 2026-04-17; accessed 2026-11-19.) Bleomycin is generally understood to cause DNA strand breaks, which gives a broad antineoplastic rationale. Cauda equina neoplasms are tumours of the nerve roots at the lower end of the spinal canal.

No specific mechanistic or clinical link between bleomycin and cauda equina tumours was found. The only retrieved paper is a retrospective cohort on radiation therapy for relapsed CNS germinoma after a carboplatin, etoposide and bleomycin chemotherapy regimen. It studies radiotherapy, not bleomycin, and not this disease. The high TxGNN score is a computational prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9440744](https://pubmed.ncbi.nlm.nih.gov/9440744/) | 1998 | Cohort | Journal of Clinical Oncology | Retrospective evaluation of radiation therapy as salvage for CNS germinoma that relapsed after primary chemotherapy including carboplatin, etoposide and bleomycin. It does not evaluate bleomycin for cauda equina neoplasm. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065031 | BLEOMYCIN SULFATE | HOSPIRA | Injectable; injection | Valid |
| ANDA065042 | BLEOMYCIN SULFATE | HIKMA | Injectable; injection | Valid |
| ANDA065185 | BLEOMYCIN SULFATE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA205030 | BLEOMYCIN SULFATE | MEITHEAL | Injectable; injection | Valid |
| ANDA064084 | BLEOMYCIN SULFATE | TEVA PARENTERAL | Injectable; injection | Discontinued in Drugs@FDA |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Approved indication text is not recorded in the local data for these authorizations.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (glycopeptide antibiotic, DNA strand-breaking) |
| Myelosuppression Risk | Low (bleomycin is generally regarded as marrow-sparing; please refer to the package insert) |
| Emetogenicity Classification | Low |
| Monitoring Items | Pulmonary function and chest imaging (pulmonary toxicity is the key concern), renal function, CBC |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 records. The sample reviewed lists levofloxacin as a minor interaction. Most others have no severity assigned, including pantoprazole, palonosetron, aprepitant, morphine, omeprazole, vancomycin, prednisone, hydrocortisone, ondansetron and clarithromycin.
- **Pulmonary toxicity**: The retrieved literature repeatedly identifies lung toxicity as a major bleomycin concern. This matters for any new use and calls for careful monitoring.

Please refer to the package insert for label warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies bleomycin in cauda equina neoplasm, so the evidence level is L5 and the case rests only on a model prediction.

**To proceed, the following is needed:**
- Preclinical or clinical studies that directly evaluate bleomycin in cauda equina or comparable spinal tumours
- Detailed mechanism of action data
- Label warnings and contraindications from the package insert, including a pulmonary toxicity risk assessment
- A delivery-route assessment for access to this tumour site

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bleomycin (bleomycin sulfate) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=640602f9-a7df-46f0-a9b1-19c471008bee) |
| 2026-12-01 | “Bleomycin is a cytotoxic antibiotic that damages tumour-cell DNA and i…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

