---
layout: default
title: Denosumab
parent: Model Prediction Only (L5)
nav_order: 582
evidence_level: L5
indication_count: 2
monitor_inn: "DENOSUMAB"
predicted_indications: ["severe nonproliferative diabetic retinopathy", "diabetic retinopathy"]
last_modified_at: 2026-11-24
description: "Denosumab: predicted new indication Severe nonproliferative diabetic retinopathy (evidence level L5). Approved use: Osteoporosis (postmenopausal osteoporosis, drug-induced osteoporosis)"
---

# Denosumab
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Denosumab: From Osteoporosis to Severe Nonproliferative Diabetic Retinopathy
{: .text-alpha }

## One-Sentence Summary

Denosumab is a RANKL inhibitor antibody, originally used to treat osteoporosis (including postmenopausal and drug-induced osteoporosis).
The TxGNN model predicts it may be effective for **severe nonproliferative diabetic retinopathy**,
but currently there are **0 clinical trials** and **0 directly relevant publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Osteoporosis (postmenopausal osteoporosis, drug-induced osteoporosis) |
| Predicted New Indication | Severe nonproliferative diabetic retinopathy |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 13) |
| Number of FDA Applications | 13 (active: 13) |
| Recommended Decision | Hold |

A second, related prediction, **diabetic retinopathy** (score 0.9923, Evidence Level L4, Hold), is discussed in the evidence sections below because it is the only prediction with any supporting literature.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for denosumab: "Denosumab products bind to RANKL, a transmembrane or soluble protein essential for the formation, function, and survival of osteoclasts, the cells responsible for bone resorption. Denosumab products prevent RANKL from activating its receptor, RANK, on the surface of osteoclasts and their precursors." ([DailyMed: Conexxence (denosumab) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=39a0a789-778f-4695-b3a9-61643e6396cd), label version 2026-11-04; accessed 2026-11-19.) Based on known information, denosumab is a monoclonal antibody that inhibits RANKL, a key signal for bone resorption, and its efficacy in osteoporosis is established. Mechanistically, it may be applicable to diabetic retinopathy only through speculative routes.

RANKL/RANK signaling has been linked to inflammation, vascular calcification and bone-vascular crosstalk. This could plausibly relate to microvascular disease, but this link is **not established for the retina**, and the supplied data do not support any direct retinal mechanism.

The only indirect signal comes from a 2024 cohort analysis with meta-analysis, which suggests denosumab-treated osteoporosis patients had a lower incidence of type 2 diabetes and fewer foot ulcers compared with bisphosphonates. This points to possible diabetes-level benefits, but any retinopathy benefit would be inferred, not demonstrated.

## Clinical Trial Evidence

Currently no related clinical trials registered, for either severe nonproliferative diabetic retinopathy or diabetic retinopathy.

## Literature Evidence

No literature was found for severe nonproliferative diabetic retinopathy. For the related prediction of diabetic retinopathy, two indirect publications were found:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38899553](https://pubmed.ncbi.nlm.nih.gov/38899553/) | 2024 | Likely observational cohort with meta-analysis (design not fully verified) | Diabetes, Obesity & Metabolism | Evaluates denosumab's effect on type 2 diabetes incidence and on microvascular (including retinopathy) and macrovascular complications and mortality, versus bisphosphonates. Suggests reduced diabetes incidence, foot ulceration and mortality; no retinopathy-specific benefit is shown. |
| [36960265](https://pubmed.ncbi.nlm.nih.gov/36960265/) | 2023 | Observational / risk assessment | Cureus | Fracture risk assessment with the FRAX tool in adults with type 2 diabetes. Not specific to denosumab and unrelated to retinopathy efficacy. |

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). Approved indication text was not available.

<!-- review:begin us-lic-20261106-denosumab-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, and all 10 of 10 authorizations are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-denosumab-3 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA125320 | PROLIA | AMGEN | Injectable; subcutaneous | Valid |
| BLA761362 | JUBBONTI | SANDOZ INC | Injectable; subcutaneous | Valid |
| BLA761385 | PONLIMSI | TEVA PHARMACEUTICALS, INC. | Injectable; subcutaneous | Valid |
| BLA761392 | DENOSUMAB-DSSB | SAMSUNG BIOEPIS CO LTD | Injectable; subcutaneous | Valid |
| BLA761398 | CONEXXENCE | FRESENIUS KABI USA LLC | Injection | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in total. The 20 retrieved are all rated Moderate. The main groups are:
  - Corticosteroids: hydrocortisone, triamcinolone (including ophthalmic), dexamethasone, betamethasone, budesonide, prednisolone, prednisone, methylprednisolone
  - Immunosuppressants and immunomodulators: tacrolimus, mercaptopurine, levamisole, dupilumab
  - Radiopharmaceuticals and related agents: ibritumomab tiuxetan, iobenguane (I-131), tositumomab (with and without I-131)
  - Others: trimetrexate, corticotropin, tetracosactide

<!-- review:begin us-lic-20261106-denosumab-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Five further authorizations are also cancelled: XGEVA (BLA125320), OSPOMYV (BLA761392), BOSAYA (BLA761436), Oziltus (BLA761457) and Boncresa (BLA761456)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-denosumab-1 -->

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Both predictions have high TxGNN scores (0.9963 and 0.9923) but no clinical trials and no literature that directly shows a benefit on retinopathy. The mechanistic link is speculative. Evidence is insufficient to advance.

<!-- review:begin us-lic-20261106-denosumab-2 -->

> **Review correction (2026-11-06)**: Originally stated: "The mechanistic link is speculative, and the drug's US authorizations are all cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-denosumab-2 -->

**To proceed, the following is needed:**
- Mechanism of action data, and preclinical evidence on whether RANKL/RANK signaling affects retinal microvasculature
- Targeted literature review for denosumab and diabetic retinopathy, including whether the 2024 cohort study reports retinopathy outcomes separately
- FDA package insert warnings and contraindications (currently blocking for safety screening)
- Clarification of the current US regulatory status (current status shown in the Quick Overview and in the table under US Market Information)
- Assessment of route compatibility (denosumab is injectable; any ocular indication would need route and dosing evaluation)

<!-- review:begin us-lic-20261201s-denosumab-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the current US regulatory status, given that the drug is marketed and all 10 of 10 listed authorizations are valid" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-denosumab-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Five further authorizations are also cancelled: XGEVA (BLA125320), OSPOMYV (BLA761392), BOSAYA (BLA761436), Oziltus (BLA761457) and Boncresa" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "and the drug's US authorizations are all cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "and all 10 of 10 authorizations are valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Conexxence (denosumab) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=39a0a789-778f-4695-b3a9-61643e6396cd) |
| 2026-12-01 | “all 10 of 10 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

