---
layout: default
title: Cabozantinib S-Malate
parent: Model Prediction Only (L5)
nav_order: 513
evidence_level: L5
indication_count: 5
drugbank_id: DB08875
monitor_inn: "Cabozantinib"
predicted_indications: ["liposarcoma", "ovarian myxoid liposarcoma", "amyotrophic lateral sclerosis", "bilateral parasagittal parieto-occipital polymicrogyria", "angiolipoma"]
last_modified_at: 2026-12-23
description: "Cabozantinib S-Malate: predicted new indication Liposarcoma (evidence level L5). In the US: 4 FDA applications (3 active)"
---

# Cabozantinib S-Malate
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

## Cabozantinib S-Malate: Liposarcoma
{: .text-alpha }

## One-Sentence Summary

Cabozantinib S-malate is an oral multi-target tyrosine kinase inhibitor marketed in the United States.
The TxGNN model predicts it may be useful for **liposarcoma**, with **1 clinical trial** (in soft tissue sarcoma more broadly) and **1 publication** (in extremity soft tissue sarcoma) in the data compiled for this report.
No cited study isolates liposarcoma itself, so the evidence remains at the model-prediction level.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Liposarcoma |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 4) |
| Authorization Number | 4 (active: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for cabozantinib s-malate: "In vitro biochemical and/or cellular assays have shown that cabozantinib inhibits the tyrosine kinase activity of RET, MET, VEGFR-1, -2 and -3, KIT, TRKB, FLT-3, AXL, ROS1, TYRO3, MER, and TIE-2. These receptor tyrosine kinases are involved in both normal cellular function and pathologic processes such as oncogenesis, metastasis, tumor angiogenesis, drug resistance, and maintenance of the tumor microenvironment." ([DailyMed: Cometriq (cabozantinib) prescribing information, Exelixis, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a0c3bea-c87b-4d25-bb44-5f0174da6b34), label version 2026-11-30; accessed 2026-12-20.) Based on the known pharmacology of cabozantinib, it inhibits several receptor tyrosine kinases, including MET, VEGFR2, AXL, RET and KIT.

Soft tissue sarcomas, including liposarcoma subtypes, are thought to depend on angiogenesis and receptor tyrosine kinase signalling. AXL and MET signalling can also contribute to tumour progression and immune evasion. This gives a plausible rationale for VEGFR/MET/AXL inhibition, alone or together with immune checkpoint blockade.

The very high TxGNN score (0.9983) is consistent with this rationale, but it is a computational prediction and not clinical proof.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT05836571](https://clinicaltrials.gov/study/NCT05836571) | Phase 2 | Active, not recruiting | 66 | Randomized trial comparing ipilimumab + nivolumab alone versus with cabozantinib in advanced soft tissue sarcoma. Liposarcoma is probably only one of several enrolled subtypes. No results reported. The combination regimen makes it hard to attribute any effect to cabozantinib. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41770651](https://pubmed.ncbi.nlm.nih.gov/41770651/) | 2026 | Phase 1 trial | American Journal of Clinical Oncology | Evaluated the safety of neoadjuvant cabozantinib combined with radiation therapy in extremity soft tissue sarcoma. The study notes that cabozantinib has activity in several soft tissue sarcoma subtypes, and that combining it with radiation has been limited by concern about fistula or perforation. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA213878 | CABOZANTINIB S-MALATE | MSN | Tablet; oral | Valid |
| ANDA217870 | CABOZANTINIB S-MALATE | CIPLA | Tablet; oral | Discontinued in Drugs@FDA |
| NDA203756 | COMETRIQ | EXELIXIS | Capsule; oral | Valid |
| NDA208692 | CABOMETYX | EXELIXIS INC | Tablet; oral | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (multi-target tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only cited trial and publication address soft tissue sarcoma as a group, not liposarcoma specifically, and the trial uses a combination regimen with no reported results. Evidence therefore rests mainly on the model prediction and a plausible kinase and angiogenesis rationale.

**To proceed, the following is needed:**
- Liposarcoma-specific efficacy data, such as subtype-level results from NCT05836571 or a dedicated liposarcoma study
- Package insert warnings and contraindications, which are currently missing
- Detailed mechanism-of-action data
- A safety plan addressing the fistula and perforation concern when cabozantinib is combined with radiation

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cometriq (cabozantinib) prescribing information, Exelixis, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1a0c3bea-c87b-4d25-bb44-5f0174da6b34) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

