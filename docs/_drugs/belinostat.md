---
layout: default
title: Belinostat
parent: High Evidence (L1-L2)
nav_order: 441
evidence_level: L2
indication_count: 3
monitor_inn: "BELINOSTAT"
predicted_indications: ["myeloid leukemia", "plasma cell myeloma", "indolent plasma cell myeloma"]
last_modified_at: 2026-11-20
description: "Belinostat: predicted new indication Myeloid leukemia (evidence level L2). Approved use: Not listed in the US license record (the literature describes belinos…"
---

# Belinostat
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **3** 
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

## Belinostat: From T-Cell Lymphoma to Myeloid Leukemia
{: .text-alpha }

## One-Sentence Summary

Belinostat is an HDAC inhibitor used as an injectable anticancer drug (US brand name Beleodaq; the product record in the data compiled for this report does not list an approved indication).
The TxGNN model predicts it may be effective for **myeloid leukemia**,
with **6 clinical trials** (all early phase, Phase 1 to Phase 2) and **20 publications** currently supporting this direction, although single-agent activity appears limited.

<!-- review:begin us-lic-20261201s-belinostat-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Belinostat is an HDAC inhibitor that was marketed in the US as an injectable anticancer drug (the product record in the data compiled for this report does not list an approved indication)." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-belinostat-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the US license record (the literature describes belinostat as approved for T-cell lymphomas) |
| Predicted New Indication | Myeloid leukemia |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L2 (see note below) |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

*Evidence level note: the strict rubric calls for a completed Phase 2/3 randomized trial for L2. The only completed Phase 2 study here is single-arm and small (n=12), so L2 is a generous reading, and the evidence is closer to early-phase only.*

## Why is This Prediction Reasonable?

Belinostat is a pan-HDAC (histone deacetylase) inhibitor. According to the Mechanism of Action section of the FDA-approved prescribing information for belinostat: "Beleodaq is a histone deacetylase (HDAC) inhibitor. HDACs catalyze the removal of acetyl groups from the lysine residues of histones and some non-histone proteins. In vitro, belinostat caused the accumulation of acetylated histones and other proteins, inducing cell cycle arrest and/or apoptosis of some transformed cells." ([DailyMed: Beleodaq (belinostat) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2e8ef36b-71fa-4492-a16f-577d5f7d111d), label version 2025-04-07; accessed 2026-11-19.) The class mechanism is well established. In myeloid leukemia, HDAC inhibition promotes histone hyperacetylation, re-expression of silenced tumor suppressor genes, cell-cycle arrest and apoptosis.

Its approved use in T-cell lymphoma and myeloid leukemia are both blood cancers in which epigenetic dysregulation plays a role. Preclinical work shows synergy with:
- proteasome inhibitors (bortezomib),
- NEDD8 inhibitors (pevonedistat),
- WEE1 inhibitors (adavosertib),
- hypomethylating agents (azacitidine),
- EZH2 inhibitors (3-deazaneplanocin A).

The very high TxGNN score fits this picture. However, single-agent activity in AML appears limited, and combination benefit has not been confirmed in randomized studies.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00357032](https://clinicaltrials.gov/study/NCT00357032) | Phase 2 | Completed | 12 | Single-agent belinostat in relapsed/refractory AML or newly diagnosed AML in patients over 60; most direct efficacy signal, but small, and the publication suggests limited single-agent activity |
| [NCT00878722](https://clinicaltrials.gov/study/NCT00878722) | Phase 1/2 | Completed | 41 | Belinostat plus idarubicin in AML patients unsuitable for intensive therapy; safety and preliminary efficacy |
| [NCT01075425](https://clinicaltrials.gov/study/NCT01075425) | Phase 1 | Completed | 41 | Belinostat plus bortezomib in relapsed/refractory acute leukemia or MDS; dose-finding and safety |
| [NCT00351975](https://clinicaltrials.gov/study/NCT00351975) | Phase 1 | Completed | 56 | Belinostat plus azacitidine in advanced hematologic malignancies; mixed population |
| [NCT02381548](https://clinicaltrials.gov/study/NCT02381548) | Phase 1 | Terminated | 20 | Belinostat plus AZD1775 (adavosertib) in relapsed/refractory myeloid malignancies; early termination limits conclusions |
| [NCT03772925](https://clinicaltrials.gov/study/NCT03772925) | Phase 1 | Terminated | 18 | Belinostat plus pevonedistat in relapsed/refractory AML or MDS; early termination limits conclusions |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24369094](https://pubmed.ncbi.nlm.nih.gov/24369094/) | 2014 | Phase 2 trial | Leuk Lymphoma | Single-agent belinostat (1000 mg/m² days 1-5 every 21 days) in relapsed/refractory or older newly diagnosed AML; primary endpoint was complete response rate |
| [33356689](https://pubmed.ncbi.nlm.nih.gov/33356689/) | 2021 | Phase 1 trial | Leuk Lymphoma | Belinostat plus bortezomib in acute leukemia/MDS; QTc prolongation was the only dose-limiting toxicity |
| [36864346](https://pubmed.ncbi.nlm.nih.gov/36864346/) | 2023 | Phase 1 trial | Cancer Chemother Pharmacol | Belinostat plus adavosertib in relapsed/refractory myeloid malignancies |
| [39821392](https://pubmed.ncbi.nlm.nih.gov/39821392/) | 2025 | Phase 1 trial | Cancer Chemother Pharmacol | Belinostat plus pevonedistat in relapsed/refractory AML/MDS; each agent has tolerable safety but limited single-agent activity |
| [26851293](https://pubmed.ncbi.nlm.nih.gov/26851293/) | 2016 | Preclinical | Blood | Pevonedistat and belinostat synergistically induce AML cell apoptosis by disrupting the DNA damage response |
| [27151736](https://pubmed.ncbi.nlm.nih.gov/27151736/) | 2016 | Commentary | Blood | NEDD8 and HDACs as promising co-targets in AML |
| [21375523](https://pubmed.ncbi.nlm.nih.gov/21375523/) | 2011 | Preclinical | Br J Haematol | Bortezomib and belinostat act synergistically in AML and ALL cells |
| [28192098](https://pubmed.ncbi.nlm.nih.gov/28192098/) | 2017 | Preclinical | Eur J Pharmacol | Anti-leukemic effects of belinostat with 3-deazaneplanocin A in acute promyelocytic leukemia cells |
| [24800886](https://pubmed.ncbi.nlm.nih.gov/24800886/) | 2014 | Preclinical | Anti-Cancer Drugs | Epigenetic mechanisms of belinostat in APL cells, alone and with all-trans retinoic acid |
| [26447190](https://pubmed.ncbi.nlm.nih.gov/26447190/) | 2015 | Preclinical | Blood | Genetic and pharmacological dissection of HDAC dependencies in mouse leukemias |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA206256 | BELEODAQ | ACROTECH BIOPHARMA | Powder; intravenous | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted epigenetic therapy (HDAC inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert; the belinostat plus bortezomib study identified QTc prolongation as a dose-limiting toxicity, so ECG monitoring is a reasonable consideration, along with blood counts and liver and renal function |
| Handling Protection | Please refer to the package insert; handle as an antineoplastic agent per institutional policy |

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the DDI screen. Examples of **Major** interactions:
  - Deferiprone
  - Samarium (153Sm) lexidronam
  - Adalimumab

  Examples of **Moderate** interactions include naltrexone, palifermin, strontium chloride Sr-89, fostamatinib, roflumilast, chloramphenicol, zidovudine, alemtuzumab, alpelisib, anakinra, apalutamide, asparaginase and several vaccines (anthrax, tetanus toxoid). Only 20 of the 100 interactions were provided, so the list is incomplete.
- **Clinical trial safety signal**: QTc prolongation was the only dose-limiting toxicity in the belinostat plus bortezomib Phase 1 study.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high and there is a sound mechanistic rationale, but clinical evidence is limited to small, early-phase studies (one single-agent Phase 2 study with n=12 and limited activity, plus Phase 1 combination studies, two of them terminated early). No randomized trial exists. Label safety information is missing.

<!-- review:begin us-lic-20261106-belinostat-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US NDA is cancelled, and label safety information is missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-belinostat-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Efficacy outcomes (response rates) from the combination studies, to identify the most promising partner
- Randomized or larger Phase 2 evidence for a specific combination
- Clarification of the regulatory and commercial availability

<!-- review:begin us-lic-20261106-belinostat-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the regulatory and commercial availability given the cancelled NDA" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-belinostat-2 -->

*Other predicted indications:* plasma cell myeloma (score 0.9927, L3, no registered trials, literature mainly class reviews; Research Question) and indolent plasma cell myeloma (score 0.9908, L5, no trials or literature; Hold) have even weaker support than myeloid leukemia.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The US NDA is cancelled, and l" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given the cancelled NDA" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report, but t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Beleodaq (belinostat) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2e8ef36b-71fa-4492-a16f-577d5f7d111d) |
| 2026-12-01 | “was marketed in the US as an injectable” → injectable, US brand name Beleodaq | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

