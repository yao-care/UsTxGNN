---
layout: default
title: Nilotinib Hydrochloride Monohydrate
parent: Model Prediction Only (L5)
nav_order: 1109
evidence_level: L5
indication_count: 1
drugbank_id: DB04868
monitor_inn: "Nilotinib"
predicted_indications: ["dermatofibrosarcoma protuberans"]
last_modified_at: 2026-12-20
description: "Nilotinib Hydrochloride Monohydrate: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). In the US: 7 FDA applications (7 active)"
---

# Nilotinib Hydrochloride Monohydrate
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

## Nilotinib Hydrochloride Monohydrate: Dermatofibrosarcoma protuberans
{: .text-alpha }

## One-Sentence Summary

Nilotinib is an oral tyrosine kinase inhibitor that acts on BCR-ABL and also inhibits PDGFR and KIT.
The TxGNN model predicts it may be effective for **dermatofibrosarcoma protuberans**, with a score of **0.9931**.
Currently **0 clinical trials** and **1 publication** (a general review of PDGFR inhibitors, not a study of nilotinib in this disease) relate to this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9931 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 7) |
| Authorization Number | 7 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Dermatofibrosarcoma protuberans (DFSP) is typically driven by a COL1A1-PDGFB fusion, which causes constant activation of the PDGFR-beta receptor. Nilotinib is a BCR-ABL tyrosine kinase inhibitor that also inhibits PDGFR and KIT, so it could plausibly act on this driver.

The same biological logic applies to imatinib, a PDGFR inhibitor with established activity in unresectable or metastatic DFSP. The high TxGNN score is consistent with this shared-target reasoning.

However, the data compiled for this report contain no nilotinib-specific clinical data in DFSP. According to the Mechanism of Action section of the FDA-approved prescribing information for nilotinib hydrochloride monohydrate: "Nilotinib is an inhibitor of the BCR::ABL1 kinase. Nilotinib binds to and stabilizes the inactive conformation of the kinase domain of ABL protein. In vitro, nilotinib inhibited BCR::ABL1 mediated proliferation of murine leukemic cell lines and human cell lines derived from patients with Ph+ CML." ([DailyMed: Tasigna (nilotinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6093952a-5248-45cb-ad17-33716a411146), label version 2026-12-03; accessed 2026-12-20.) The mechanistic link rests on the known target profile rather than on direct evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29408302](https://pubmed.ncbi.nlm.nih.gov/29408302/) | 2018 | Review | Pharmacological Research | Reviews small-molecule PDGFR inhibitors in neoplastic disorders; it covers the PDGF/PDGFR signalling family but is not a study of nilotinib in DFSP |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203640 | NILOTINIB HYDROCHLORIDE | APOTEX | Capsule; oral | Valid |
| ANDA209651 | NILOTINIB HYDROCHLORIDE | HETERO LABS LTD V | Capsule; oral | Valid |
| ANDA218350 | NILOTINIB HYDROCHLORIDE | DR REDDYS | Capsule; oral | Valid |
| ANDA218532 | NILOTINIB HYDROCHLORIDE | TORRENT | Capsule; oral | Valid |
| ANDA218544 | NILOTINIB HYDROCHLORIDE | MSN | Capsule; oral | Valid |

Showing 5 of 7 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by a plausible shared-target mechanism (PDGFR inhibition), but no clinical trial or publication in the compiled data directly studies nilotinib in dermatofibrosarcoma protuberans, so the evidence level is L5. Safety label data are also missing.

**To proceed, the following is needed:**
- Nilotinib-specific clinical or preclinical data in DFSP (for example, case series, or activity in COL1A1-PDGFB fusion models)
- A comparison with imatinib, the established PDGFR inhibitor in DFSP
- FDA package insert warnings and contraindications for safety screening
- Detailed mechanism-of-action data

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are also not available, so t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tasigna (nilotinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6093952a-5248-45cb-ad17-33716a411146) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

