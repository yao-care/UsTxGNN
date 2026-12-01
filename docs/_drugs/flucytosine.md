---
layout: default
title: Flucytosine
parent: Model Prediction Only (L5)
nav_order: 714
evidence_level: L5
indication_count: 1
monitor_inn: "FLUCYTOSINE"
predicted_indications: ["bone Paget disease"]
last_modified_at: 2026-11-24
description: "Flucytosine: predicted new indication Bone Paget disease (evidence level L5). Approved use: Not listed in the compiled US license data"
---

# Flucytosine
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

## Flucytosine: From Antifungal Therapy to Bone Paget Disease
{: .text-alpha }

## One-Sentence Summary

Flucytosine is an oral antifungal prodrug that is converted to 5-fluorouracil inside fungal cells.
The TxGNN model predicts it may be effective for **bone Paget disease**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the compiled US license data |
| Predicted New Indication | Bone Paget disease |
| TxGNN Prediction Score | 0.9904 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 8) |
| Number of FDA Applications | 8 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology and Microbiology sections of the FDA-approved prescribing information for flucytosine: "Flucytosine is taken up by fungal organisms via the enzyme cytosine permease. Inside the fungal cell, flucytosine is rapidly converted to fluorouracil by the enzyme cytosine deaminase. Fluorouracil exerts its antifungal activity through the subsequent conversion into several active metabolites, which inhibit protein synthesis by being falsely incorporated into fungal RNA or interfere with the biosynthesis of fungal DNA through the inhibition of the enzyme thymidylate synthetase." ([DailyMed: Ancobon (flucytosine) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aea0df00-a88c-4a16-abcf-750f3ff2004e), label version 2022-02-02; accessed 2026-11-19.) Based on general pharmacology, flucytosine is a fluorinated pyrimidine antifungal prodrug. Fungal cytosine deaminase converts it to 5-fluorouracil (5-FU), which disrupts fungal RNA and DNA synthesis.

Mammalian cells have very little cytosine deaminase activity, so this mechanism has no clear link to Paget disease of bone. That disease involves overactive osteoclasts and abnormal bone remodeling. The only support for the prediction is the high TxGNN model (deep learning) score, and no biological rationale was supplied. Any connection, for example through pyrimidine metabolism or a 5-FU-related cytotoxic pathway, would be speculative and would need independent validation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- review:begin us-lic-20261106-flucytosine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "One further license (ANDA218005, Laurus Labs, capsule) is also cancelled. All six licenses are for oral capsules." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-flucytosine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA201566 | FLUCYTOSINE | SIGMAPHARM LABS LLC | Capsule; oral | Valid |
| ANDA204652 | FLUCYTOSINE | NOVEL LABS INC | Capsule; oral | Valid |
| ANDA212632 | FLUCYTOSINE | STRIDES PHARMA | Capsule; oral | Valid |
| ANDA213665 | FLUCYTOSINE | AUROBINDO PHARMA LTD | Capsule; oral | Valid |
| ANDA218005 | FLUCYTOSINE | PHARMOBEDIENT | Capsule; oral | Valid |

Showing 5 of 8 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from the TxGNN knowledge graph, not from label text): kidney disease, liver disease, gallbladder disease, pyoureter, potassium deficiency, thrombocytopenia, and a broad group of blood-cell disorders including leukopenia, agranulocytosis, neutropenia (acquired and congenital forms), and aplastic anemia. These point mainly to renal, hepatic, and bone marrow toxicity concerns.
- **Drug Interactions**: 85 interactions were found in total. The 20 reviewed include one Major interaction, with **deferiprone**. The rest are Moderate, including:
  - Amphotericin B (conventional, lipid complex, cholesteryl sulfate, and liposomal forms)
  - Aminoglycosides and related antibiotics: kanamycin, neomycin, streptomycin, vancomycin, polymyxin B, bacitracin
  - Aminosalicylates: mesalazine, balsalazide, olsalazine, sulfasalazine
  - Others: deferasirox, pentamidine, ibuprofen, iobenguane (I-131), strontium chloride Sr-89

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score (L5). There are no clinical trials or publications, and no plausible mechanistic link between an antifungal prodrug and Paget disease of bone. Bone marrow, kidney, and liver toxicity are noted as safety concerns.

<!-- review:begin us-lic-20261201s-flucytosine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 6 valid licenses, and bone marrow, kidney, and liver toxicity are noted as safety concerns." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-flucytosine-2 -->

**To proceed, the following is needed:**
- A biological rationale for Paget disease, such as preclinical or mechanistic studies
- Detailed mechanism of action data
- FDA package insert warnings and contraindications, so safety screening can proceed
- A literature and trial search for any real-world or preclinical signal
- A benefit-risk assessment, given the myelosuppression and renal and hepatic risks, against existing Paget disease treatments
- Clarification of current US availability (current status shown in the Quick Overview and in the table under US Market Information)

<!-- review:begin us-lic-20261201s-flucytosine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of current US availability (marketed, 6 valid licenses)" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-flucytosine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "One further license (ANDA218005, Laurus Labs, capsule) is also cancelled. All six licenses are for oral capsules" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ancobon (flucytosine) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aea0df00-a88c-4a16-abcf-750f3ff2004e) |
| 2026-12-01 | “marketed, 6 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “marketed, 6 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

