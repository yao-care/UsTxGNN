---
layout: default
title: Sorafenib Tosylate
parent: Model Prediction Only (L5)
nav_order: 1383
evidence_level: L5
indication_count: 6
drugbank_id: DB00398
monitor_inn: "Sorafenib"
predicted_indications: ["liposarcoma", "ovarian myxoid liposarcoma", "female breast carcinoma", "renal pelvis carcinoma", "vulva sarcoma", "dermatofibrosarcoma protuberans"]
last_modified_at: 2026-12-20
description: "Sorafenib Tosylate: predicted new indication Liposarcoma (evidence level L5). In the US: 7 FDA applications (6 active)"
---

# Sorafenib Tosylate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Sorafenib Tosylate: Liposarcoma
{: .text-alpha }

## One-Sentence Summary

Sorafenib tosylate is an oral multi-kinase inhibitor marketed in the United States as tablets.
The TxGNN model predicts it may be effective for **liposarcoma**, with a score of 0.9982.
Direct evidence is limited: **1 clinical trial** in advanced soft tissue sarcomas (not liposarcoma-specific) and **8 publications**, mostly reviews, preclinical work and sarcoma-wide studies.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Liposarcoma |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 7) |
| Authorization Number | 7 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for sorafenib tosylate: "Sorafenib is a kinase inhibitor that decreases tumor cell proliferation in vitro. Sorafenib was shown to inhibit multiple intracellular (c-CRAF, BRAF and mutant BRAF) and cell surface kinases (KIT, FLT- 3, RET, RET/PTC, VEGFR-1, VEGFR- 2, VEGFR- 3, and PDGFR-ß)." ([DailyMed: Nexavar (sorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b50667e4-5ebc-4968-a646-d605058dbef0), label version 2023-08-28; accessed 2026-12-20.) Based on what is known, sorafenib is a multi-kinase inhibitor acting on the RAF/MEK/ERK pathway and on VEGFR, PDGFR and KIT. Angiogenic signaling, PDGFR signaling and MAPK pathway activity are plausible drivers in soft tissue sarcomas, which gives a reasonable mechanistic basis for testing the drug in liposarcoma.

Support is indirect. A preclinical study of dedifferentiated liposarcoma xenografts pointed to pathway relevance (PTEN down-regulation and PI3K pathway inhibition), and a cell-line study of sorafenib included dedifferentiated liposarcoma lines alongside malignant peripheral nerve sheath tumor lines. Reviews note that drug activity in sarcoma is strongly histology-dependent, and the best-established liposarcoma agents named there are not sorafenib. Liposarcoma-specific efficacy of sorafenib has therefore not been established.

Because no cited study directly examines sorafenib in liposarcoma as a defined population, the evidence level is capped at L5 (model prediction with only indirect support).

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00217620](https://clinicaltrials.gov/study/NCT00217620) | Phase 2 | Completed | 51 | Sorafenib in advanced soft tissue sarcomas; liposarcoma likely one of several subtypes, not liposarcoma-specific; no results summarized |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21751200](https://pubmed.ncbi.nlm.nih.gov/21751200/) | 2012 | Phase 2 trial (SWOG S0505) | Cancer | Sorafenib, a multi-targeted kinase inhibitor, studied in advanced soft tissue sarcomas |
| [24554062](https://pubmed.ncbi.nlm.nih.gov/24554062/) | 2014 | Phase 1 trial | Ann Surg Oncol | Neoadjuvant conformal radiotherapy plus sorafenib in locally advanced extremity soft tissue sarcoma |
| [22987955](https://pubmed.ncbi.nlm.nih.gov/22987955/) | 2012 | Review | Ann Oncol | Sarcoma treatment is histology-driven; trabectedin is highlighted for liposarcoma |
| [24712007](https://pubmed.ncbi.nlm.nih.gov/24712007/) | 2014 | Review | Magy Onkol | Medical treatment of soft tissue sarcomas by histological subtype |
| [23416162](https://pubmed.ncbi.nlm.nih.gov/23416162/) | 2013 | Preclinical | Am J Pathol | Dedifferentiated liposarcoma xenograft models; PTEN down-regulation and response to PI3K pathway inhibition |
| [18413802](https://pubmed.ncbi.nlm.nih.gov/18413802/) | 2008 | Preclinical | Mol Cancer Ther | Sorafenib inhibits growth and MAPK signaling in MPNST and dedifferentiated liposarcoma cell lines |
| [36003796](https://pubmed.ncbi.nlm.nih.gov/36003796/) | 2022 | Review | Front Oncol | Sarcoma patient-derived xenograft models and palbociclib combinations; not sorafenib-focused |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA207012 | SORAFENIB TOSYLATE | MYLAN | Tablet; oral | Valid |
| ANDA209050 | SORAFENIB TOSYLATE | YABAO PHARM | Tablet; oral | Valid |
| ANDA209567 | SORAFENIB TOSYLATE | TEVA PHARMS USA INC | Tablet; oral | Valid |
| ANDA216073 | SORAFENIB TOSYLATE | DR REDDYS | Tablet; oral | Valid |
| ANDA217095 | SORAFENIB TOSYLATE | TORRENT | Tablet; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (multi-kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only trial is a small, completed Phase 2 study in mixed soft tissue sarcomas, and no cited study examines liposarcoma directly. The high TxGNN score and the plausible kinase-pathway rationale are not enough on their own, and sarcoma activity is known to vary by histology.

**To proceed, the following is needed:**
- Subtype-level results from the soft tissue sarcoma Phase 2 trials (NCT00217620 and SWOG S0505) showing outcomes specifically in liposarcoma
- Detailed mechanism-of-action data
- Package insert warnings and contraindications, which are currently missing
- A comparison against established liposarcoma options such as trabectedin

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nexavar (sorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b50667e4-5ebc-4968-a646-d605058dbef0) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

