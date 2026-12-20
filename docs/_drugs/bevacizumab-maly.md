---
layout: default
title: Bevacizumab-Maly
parent: Model Prediction Only (L5)
nav_order: 479
evidence_level: L5
indication_count: 10
drugbank_id: DB00112
monitor_inn: "Bevacizumab"
predicted_indications: ["epiglottis neoplasm", "benign neoplasm of tongue", "tumor of testis and paratestis", "benign neoplasm of hypopharynx", "benign neoplasm of floor of mouth", "cervical neuroblastoma", "cystic neoplasm", "nasal cavity inverting papilloma", "mesenchymoma", "schwannoma of jugular foramen"]
last_modified_at: 2026-12-20
description: "Bevacizumab-Maly: predicted new indication Epiglottis neoplasm (evidence level L5). In the US: 8 FDA applications (8 active)"
---

# Bevacizumab-Maly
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

## Bevacizumab-Maly: Epiglottis neoplasm
{: .text-alpha }

## One-Sentence Summary

Bevacizumab-maly is a biologic that blocks vascular endothelial growth factor A (VEGF-A) and is marketed in the United States.
The TxGNN model predicts it may be effective for **epiglottis neoplasm**, but no clinical trials and only **1 publication** (a case report on a different laryngeal condition) are linked to this prediction.
This is a model-driven hypothesis with very limited direct support.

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

According to the Mechanism of Action section of the FDA-approved prescribing information for bevacizumab-maly: "Bevacizumab binds VEGF and prevents the interaction of VEGF to its receptors (Flt-1 and KDR) on the surface of endothelial cells. The interaction of VEGF with its receptors leads to endothelial cell proliferation and new blood vessel formation in in vitro models of angiogenesis." ([DailyMed: Avastin (bevacizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=939b5d1f-9fb2-4499-80ef-0607aa6b114e), label version 2026-10-06; accessed 2026-12-20.) Based on what is known about the drug class, bevacizumab products neutralize VEGF-A, a key driver of new blood vessel formation. Tumors and vascular-dependent lesions often rely on this signal to grow.

The only linked publication is a 2026 case report on multistep surgical management of recurrent laryngeal papillomatosis. That is a benign, HPV-driven disease of the larynx, not a neoplasm of the epiglottis, so it offers only indirect support. The anti-angiogenic rationale is plausible for vascularized upper-airway lesions, but the very high TxGNN score is a model prediction and not clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [43005615](https://pubmed.ncbi.nlm.nih.gov/43005615/) | 2026 | Case report | Journal of Medicine and Life | Multistep surgical management of a 29-year-old man with juvenile-onset recurrent laryngeal papillomatosis (HPV-related, benign); a different disease from epiglottis neoplasm |

## US Market Information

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

Other valid authorizations are on file, including ALYMSYS, VEGZELMA and LYTENAVA.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (monoclonal antibody against VEGF-A); not a conventional cytotoxic agent |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Low (typical for this antibody class) |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for epiglottis neoplasm rests on the model score and one indirect case report on a different laryngeal condition. No trial studies this disease, so the evidence level is L5.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for the bevacizumab-maly products (a blocking gap for safety screening)
- Mechanism of action data to support a mechanistic-link analysis
- Any direct clinical or preclinical evidence in epiglottic or laryngeal neoplasms
- Expert review of whether the prediction is biologically meaningful for this rare site

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Avastin (bevacizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=939b5d1f-9fb2-4499-80ef-0607aa6b114e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

