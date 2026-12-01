---
layout: default
title: Febuxostat
parent: Moderate Evidence (L3-L4)
nav_order: 693
evidence_level: L4
indication_count: 3
monitor_inn: "FEBUXOSTAT"
predicted_indications: ["hypouricemia, renal", "hypoxanthine guanine phosphoribosyltransferase partial deficiency", "Lesch-Nyhan syndrome"]
last_modified_at: 2026-11-24
description: "Febuxostat: predicted new indication Hypouricemia, renal (evidence level L4). In the US: 16 FDA applications (13 active)"
---

# Febuxostat
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **3** 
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

## Febuxostat: Hypouricemia, renal
{: .text-alpha }

## One-Sentence Summary

Febuxostat is a xanthine oxidase inhibitor originally used to treat hyperuricemia (gout).
The TxGNN model predicts it may be effective for **renal hypouricemia**, but the supporting evidence is thin: **1 clinical trial** (of doubtful relevance) and **2 publications**, none of which show proven benefit.
Because renal hypouricemia is a condition of already low uric acid, the high model score is likely a network-proximity artifact rather than a true therapeutic signal.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypouricemia, renal |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L4 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 16) |
| Number of FDA Applications | 16 (active: 13) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for febuxostat: "ULORIC, a xanthine oxidase inhibitor, achieves its therapeutic effect by decreasing serum uric acid. ULORIC is not expected to inhibit other enzymes involved in purine and pyrimidine synthesis and metabolism at therapeutic concentrations." ([DailyMed: Uloric (febuxostat) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=54de10ef-fe5f-4930-b91d-6bbb04c664bd), label version 2025-12-24; accessed 2026-11-19.) Based on known pharmacology, febuxostat is a non-purine selective xanthine oxidase inhibitor that lowers serum uric acid, and its efficacy in hyperuricemia is established.

Renal hypouricemia, however, is the opposite problem. It is caused by loss-of-function of urate transporters (URAT1/GLUT9), which leaves serum urate already low. Lowering urate further is mechanistically counterproductive and could be harmful. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The only plausible link is indirect. A 2023 case report (PMID 36754409) describes a young football player with familial renal hypouricemia and recurrent exercise-induced acute kidney injury, and discusses xanthine oxidoreductase inhibitors as a possible preventive measure. This is a hypothesis-level proposal, not demonstrated clinical efficacy.

Two other lower-ranked predictions are mechanistically more coherent, although both rest on case-level evidence only:
- **Partial HPRT deficiency** (score 0.9998): the purine overproduction and hyperuricemia can plausibly be controlled by xanthine oxidase inhibition. Allopurinol is the standard, and febuxostat could be an alternative in allopurinol-intolerant patients.
- **Lesch-Nyhan syndrome** (score 0.9968): febuxostat could control hyperuricemia and prevent urate nephropathy, but it does not address the neurobehavioral features, which are the main unmet need.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04398251](https://clinicaltrials.gov/study/NCT04398251) | Phase 4 | Unknown | 100 | Studies the effect of uric acid control on stone recurrence and renal function in patients with calculi and hyperuricemia. This is likely a hyperuricemia study matched through the drug and has no usable evidence for renal hypouricemia. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36754409](https://pubmed.ncbi.nlm.nih.gov/36754409/) | 2023 | Case report (classified as Review) | Internal Medicine | Proposes non-purine selective xanthine oxidoreductase inhibitors (febuxostat) to prevent exercise-induced acute kidney injury in a 16-year-old with familial renal hypouricemia (URAT1 mutations) where hydration alone failed. |
| [31650389](https://pubmed.ncbi.nlm.nih.gov/31650389/) | 2020 | Review | Clinical Rheumatology | Narrative review of hypouricemia (serum urate < 2 mg/dL), its causes and clinical handling for rheumatologists. It is background information and does not test febuxostat. |

---

## US Market Information

The drug has been marketed in the US, and the approved indication text was not available (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-febuxostat-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 10 valid authorizations, and the approved indication text was not available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-febuxostat-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA205374 | FEBUXOSTAT | DR REDDYS | Tablet; oral | Valid |
| ANDA205414 | FEBUXOSTAT | HIKMA | Tablet; oral | Valid |
| ANDA205421 | FEBUXOSTAT | ALEMBIC | Tablet; oral | Valid |
| ANDA205443 | FEBUXOSTAT | ZYDUS LIFESCIENCES | Tablet; oral | Valid |
| ANDA205467 | FEBUXOSTAT | SUN PHARM | Tablet; oral | Valid |

Showing 5 of 16 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Knowledge-graph contraindication signals** (from the TxGNN knowledge graph, not label text): stroke disorder, cerebrovascular disorder, cerebral infarction, myocardial infarction, coronary thrombosis, and hemoglobinopathy.
- **Drug Interactions**: 22 interactions were recorded. The **Major** ones are:
  - Mercaptopurine
  - Azathioprine
  - Leflunomide
  - Teriflunomide

  Moderate interactions include methotrexate, theophylline and related xanthines (aminophylline, dyphylline, oxtriphylline), tioguanine, clofarabine, epirubicin, trabectedin, asparaginase, pegaspargase, brentuximab vedotin, naltrexone, and interferon beta products.
- **Additional considerations for the predicted indications**: xanthine accumulation and the risk of xanthine nephrolithiasis require monitoring in HPRT-related disorders. Safety in children is not established.

Please refer to the package insert for label warnings and contraindications, which were not available in the compiled data.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Further urate lowering in renal hypouricemia is mechanistically counterproductive. The only supporting evidence is a single hypothesis-level case report, and the one registered trial is unrelated to the condition. The data are limited to the model prediction plus weak literature (L4). The knowledge graph flags cardiovascular and cerebrovascular contraindication signals.

<!-- review:begin us-lic-20261106-febuxostat-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Market status is cancelled only, and the knowledge graph flags cardiovascular and cerebrovascular contraindication signals." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-febuxostat-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism-of-action data from DrugBank
- Evidence beyond single case reports that xanthine oxidase inhibition prevents exercise-induced acute kidney injury in renal hypouricemia
- Safety assessment, including cardiovascular risk, for this population
- Consideration of the HPRT deficiency or Lesch-Nyhan indications as alternative research questions, where the mechanism is more coherent, though pediatric safety and access (cancelled licenses) must be resolved first

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Market status is cancelled only, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Uloric (febuxostat) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=54de10ef-fe5f-4930-b91d-6bbb04c664bd) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

