---
layout: default
title: Bevacizumab-Tnjn
parent: Model Prediction Only (L5)
nav_order: 480
evidence_level: L5
indication_count: 10
drugbank_id: DB00112
monitor_inn: "Bevacizumab"
predicted_indications: ["epiglottis neoplasm", "benign neoplasm of tongue", "tumor of testis and paratestis", "benign neoplasm of hypopharynx", "benign neoplasm of floor of mouth", "cervical neuroblastoma", "cystic neoplasm", "nasal cavity inverting papilloma", "mesenchymoma", "schwannoma of jugular foramen"]
last_modified_at: 2026-12-20
description: "Bevacizumab-Tnjn: predicted new indication Epiglottis neoplasm (evidence level L5). In the US: 8 FDA applications (8 active)"
---

# Bevacizumab-Tnjn
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Bevacizumab-Tnjn: Epiglottis neoplasm
{: .text-alpha }

## One-Sentence Summary

Bevacizumab-TNJN is a marketed monoclonal antibody that neutralizes VEGF-A, the signal that drives new blood vessel growth.
The TxGNN model predicts it may be useful for **epiglottis neoplasm**.
Support is very thin: **0 registered clinical trials** and **1 publication**, a case report on a related benign laryngeal condition.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottis neoplasm |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 8) |
| Authorization Number | 8 (active: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for bevacizumab-tnjn: "Bevacizumab binds VEGF and prevents the interaction of VEGF to its receptors (Flt-1 and KDR) on the surface of endothelial cells. The interaction of VEGF with its receptors leads to endothelial cell proliferation and new blood vessel formation in in vitro models of angiogenesis." ([DailyMed: Avastin (bevacizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=939b5d1f-9fb2-4499-80ef-0607aa6b114e), label version 2026-10-06; accessed 2026-12-20.) Bevacizumab products are known to bind and neutralize VEGF-A, which limits the blood supply that many tumors and vascular lesions depend on.

Anti-VEGF therapy is used off-label in recurrent respiratory papillomatosis, a benign, HPV-driven disease of the airway. The single publication retrieved is a 2026 case report on a patient with recurrent laryngeal papillomatosis. That condition is not an epiglottic neoplasm, so the mechanistic link to the predicted indication is plausible but indirect. No study retrieved directly examines bevacizumab in epiglottis neoplasm, so the prediction currently rests mainly on the model score.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [43005615](https://pubmed.ncbi.nlm.nih.gov/43005615/) | 2026 | Case report | Journal of Medicine and Life | A 29-year-old man with juvenile-onset recurrent respiratory papillomatosis developed progressive dysphonia and exertional dyspnea. The report describes his multistep surgical management. The disease is benign and HPV-driven, not an epiglottic neoplasm. |

## US Market Information

Bevacizumab-TNJN is currently marketed in the United States, and all eight licences in the local records are valid. They are biologic licences (BLAs) held by several manufacturers. The local licence records contain no approved-indication text.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA125085 | AVASTIN | GENENTECH | Vial; intravenous | Valid |
| BLA761028 | MVASI | AMGEN INC | Injectable; injection | Valid |
| BLA761099 | ZIRABEV | PFIZER INC | Injectable; injection | Valid |
| BLA761175 | JOBEVNE | BIOCON BIOLOGICS INC | Injectable; injection | Valid |
| BLA761198 | AVZIVI | BIO-THERA SOLUTIONS LTD | Injectable; injection | Valid |

Showing 5 of 8 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (anti-VEGF antibody), not a conventional cytotoxic agent |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial and no publication directly studies bevacizumab in epiglottis neoplasm. The only publication concerns a related benign laryngeal condition, so the prediction rests largely on the model score (0.9990) and sits at evidence level L5.

**To proceed, the following is needed:**
- Studies that directly examine anti-VEGF therapy in epiglottic or laryngeal neoplasms
- Mechanism-of-action data for the product
- Full package insert warnings and contraindications for a safety review
- Clinical input on whether the benign papillomatosis experience applies to epiglottis neoplasm

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Avastin (bevacizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=939b5d1f-9fb2-4499-80ef-0607aa6b114e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

