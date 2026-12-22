---
layout: default
title: Imatinib Mesylate
parent: Model Prediction Only (L5)
nav_order: 816
evidence_level: L5
indication_count: 10
drugbank_id: DB00619
monitor_inn: "Imatinib"
predicted_indications: ["heart fibrosarcoma", "fibroblastic neoplasm", "conventional fibrosarcoma", "kidney fibrosarcoma", "low grade fibromyxoid sarcoma", "liposarcoma", "liver fibrosarcoma", "autosomal recessive familial Mediterranean fever", "ovarian myxoid liposarcoma", "familial rhabdoid tumor"]
last_modified_at: 2026-12-19
description: "Imatinib Mesylate: predicted new indication Heart fibrosarcoma (evidence level L5). In the US: 19 FDA applications (15 active)"
---

# Imatinib Mesylate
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

## Imatinib Mesylate: Heart fibrosarcoma
{: .text-alpha }

## One-Sentence Summary

Imatinib mesylate is a tyrosine kinase inhibitor that blocks ABL, KIT and PDGFR signalling. The TxGNN model predicts it may be effective for **heart fibrosarcoma**, but the data compiled for this report contain **no clinical trials** and only **1 general commentary article** on this specific prediction, so the evidence is limited to the model's prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heart fibrosarcoma |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 15 of 19) |
| Number of FDA Applications | 19 (active: 15) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for imatinib mesylate: "Imatinib mesylate is a protein-tyrosine kinase inhibitor that inhibits the BCR-ABL tyrosine kinase, the constitutive abnormal tyrosine kinase created by the Philadelphia chromosome abnormality in CML. Imatinib inhibits proliferation and induces apoptosis in BCR-ABL positive cell lines as well as fresh leukemic cells from Philadelphia chromosome positive chronic myeloid leukemia." ([DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b), label version 2026-12-08; accessed 2026-12-19.) Based on what is generally known, imatinib inhibits the PDGFR, KIT and ABL kinases. This gives a plausible rationale for fibroblastic sarcomas, in which growth-factor receptor signalling can drive tumour growth.

The link to heart fibrosarcoma is nevertheless thin. No cardiac-specific data were found. The only publication attached to this prediction is a 2008 commentary on new imatinib indications, and it explicitly describes the supporting evidence as not robust. The prediction should therefore be treated as a hypothesis, not as an established use.

Other fibroblastic and sarcoma-type entries in the model output (for example dermatofibrosarcoma protuberans, discussed in the literature) have a clearer PDGFB-driven mechanism, but that evidence does not transfer directly to heart fibrosarcoma.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18623899](https://pubmed.ncbi.nlm.nih.gov/18623899/) | 2008 | Review | Prescrire international | General commentary on the expansion of imatinib's indications (chronic myeloid leukaemia, GIST, Philadelphia-positive acute lymphoblastic leukaemia). It concludes that the evidence for the new indications is not robust. It contains no cardiac fibrosarcoma data. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA079179 | IMATINIB MESYLATE | APOTEX | Tablet; oral | Valid |
| ANDA204285 | IMATINIB MESYLATE | TEVA PHARMS USA | Tablet; oral | Valid |
| ANDA204644 | IMATINIB MESYLATE | MYLAN | Tablet; oral | Valid |
| ANDA206547 | IMATINIB MESYLATE | DR REDDYS | Tablet; oral | Valid |
| ANDA207818 | IMATINIB MESYLATE | NATCO PHARMA LTD | Tablet; oral | Valid |

Showing 5 of 19 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The US list includes 19 records in total, of which 15 are valid and 4 are cancelled.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count, liver and renal function (general practice for kinase inhibitors; confirm against the package insert) |
| Handling Protection | Please refer to the package insert and local cytotoxic-drug handling regulations |

## Safety Considerations

Please refer to the package insert for safety information.

One related item appears in the literature compiled for other predictions: a case report describes imatinib-induced drug reaction with eosinophilia and systemic symptoms (DRESS) in a patient with dermatofibrosarcoma protuberans, who was managed successfully with desensitisation. This is a hypersensitivity signal worth keeping in mind.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score (0.9994), but it rests on a single general commentary with no cardiac-specific data and no registered trials. No study directly addresses heart fibrosarcoma, so the evidence level is L5.

**To proceed, the following is needed:**
- Case reports, series or registry data on imatinib use in primary cardiac sarcomas, including fibrosarcoma
- Tumour molecular profiling (PDGFB fusion, KIT/PDGFR alterations) to establish whether the target pathway is active
- Mechanism-of-action data and package insert warnings and contraindications, which are currently missing
- A safety review covering cardiac effects and drug interactions in this patient population

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

