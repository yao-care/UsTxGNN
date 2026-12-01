---
layout: default
title: Benralizumab
parent: Model Prediction Only (L5)
nav_order: 445
evidence_level: L5
indication_count: 5
monitor_inn: "BENRALIZUMAB"
predicted_indications: ["thrombocytopenia due to immune destruction", "dermatitis", "acne keloid", "neonatal dermatomyositis", "amyopathic dermatomyositis"]
last_modified_at: 2026-11-20
description: "Benralizumab: predicted new indication thrombocytopenia due to immune destruction (evidence level L5). Approved use: Eosinophilic pneumonia"
---

# Benralizumab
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

## Benralizumab: From Eosinophilic Pneumonia to thrombocytopenia due to immune destruction
{: .text-alpha }

## One-Sentence Summary

Benralizumab is an anti-IL-5 receptor alpha antibody. Its original indications are eosinophilic pneumonia and pulmonary eosinophilia, and its US labeled uses include severe eosinophilic asthma and eosinophilic granulomatosis with polyangiitis (US brand name Fasenra).
The TxGNN model's top-scoring predictions have no supporting studies. The best-supported prediction is **Dermatitis** (rank 2), backed by **3 clinical trials** and **20 publications**, but the key placebo-controlled trial was terminated and the published results report no benefit in atopic dermatitis.

<!-- review:begin us-lic-20261201s-benralizumab-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Its original indications are eosinophilic pneumonia and pulmonary eosinophilia, and it is marketed in the US for severe eosinophilic asthma and eosinophilic granulomatosis with polyangiitis." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-benralizumab-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Eosinophilic pneumonia; pulmonary eosinophilia (US label indication text was not available) |
| Predicted New Indication | Dermatitis (the rank 1 prediction, thrombocytopenia due to immune destruction, has no supporting evidence, so the best-supported prediction is evaluated here) |
| TxGNN Prediction Score | 0.9916 (dermatitis); 0.9934 (rank 1, immune thrombocytopenia) |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for benralizumab: "Benralizumab is a humanized afucosylated, monoclonal antibody (IgG1, kappa) that directly binds to the alpha subunit of the human interleukin-5 receptor (IL-5Rα) with a dissociation constant of 11 pM. The IL-5 receptor is expressed on the surface of eosinophils and basophils." ([DailyMed: Fasenra (benralizumab) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=da6aca1a-19ed-44a4-abb7-696c7d58b784), label version 2026-05-13; accessed 2026-11-19.) From the pharmacology data, benralizumab binds the IL-5 receptor alpha subunit (IL5RA) and depletes eosinophils and basophils through antibody-dependent cell-mediated cytotoxicity. Its original indications, eosinophilic pneumonia and pulmonary eosinophilia, are eosinophil-driven diseases.

Eosinophils, basophils and type 2 innate lymphoid cells contribute to type 2 inflammation in atopic dermatitis and related skin diseases, so a plausible mechanistic link to dermatitis exists. However, blocking the IL-5 pathway has shown limited clinical benefit in atopic dermatitis compared with blocking IL-4/IL-13 (for example, dupilumab). The Phase 2 HILLIER trial was terminated, and its published report is titled "Lack of effect of benralizumab on signs and symptoms of moderate-to-severe atopic dermatitis."

The other predictions are weaker. Immune thrombocytopenia (rank 1), acne keloidalis (rank 3), neonatal dermatomyositis (rank 4) and amyopathic dermatomyositis (rank 5) have no trials or literature. Their disease mechanisms (autoantibody-mediated platelet destruction, follicular fibrosis, interferon-driven autoimmunity) have no evident link to eosinophil depletion.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT03563066](https://clinicaltrials.gov/study/NCT03563066) | Phase 2 | Completed | 20 | Mechanistic study of benralizumab's effects on eosinophils, basophils and type 2 innate lymphoid cells in atopic dermatitis; small and not a pivotal efficacy trial |
| [NCT04605094](https://clinicaltrials.gov/study/NCT04605094) | Phase 2 | Terminated | 194 | HILLIER: randomized, double-blind, placebo-controlled 16-week study with a 36-week extension in moderate-to-severe atopic dermatitis despite topical treatment; published results report no effect |
| [NCT06734884](https://clinicaltrials.gov/study/NCT06734884) | Phase 2 | Not yet recruiting | 96 | Efficacy and safety in drug reaction with eosinophilia and systemic symptoms (DRESS); planned start January 2027, no results |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37178404](https://pubmed.ncbi.nlm.nih.gov/37178404/) | 2023 | Phase 2 RCT report | J Eur Acad Dermatol Venereol | HILLIER trial: lack of effect of benralizumab on signs and symptoms of moderate-to-severe atopic dermatitis (no abstract available) |
| [34642091](https://pubmed.ncbi.nlm.nih.gov/34642091/) | 2021 | Review | Ann Allergy Asthma Immunol | Guidance on choosing biologics for asthma, urticaria, nasal polyps, atopic dermatitis and eosinophilic esophagitis |
| [31690400](https://pubmed.ncbi.nlm.nih.gov/31690400/) | 2019 | Review | Allergy Asthma Proc | Anti-IL-5 agents (including benralizumab), omalizumab and dupilumab in severe asthma, atopic dermatitis and chronic urticaria |
| [37170653](https://pubmed.ncbi.nlm.nih.gov/37170653/) | 2023 | Review | Clin Transl Sci | Evolving biologic immunotherapies for allergic conditions, including atopic dermatitis |
| [33236428](https://pubmed.ncbi.nlm.nih.gov/33236428/) | 2020 | Review | Pediatr Allergy Immunol | Anti-IL-5 therapy in pediatric allergic diseases such as asthma, atopic dermatitis and eosinophilic esophagitis |
| [35987486](https://pubmed.ncbi.nlm.nih.gov/35987486/) | 2022 | Review | J Allergy Clin Immunol Pract | Safety of seven biologics, including benralizumab, in pregnancy |
| [36411004](https://pubmed.ncbi.nlm.nih.gov/36411004/) | 2023 | Review | Immunol Allergy Clin North Am | Biologics for allergic rhinitis, asthma and atopic dermatitis during pregnancy and lactation |
| [39600395](https://pubmed.ncbi.nlm.nih.gov/39600395/) | 2024 | Review | Allergologie Select | Update on biologics for atopic diseases, urticaria and angioedema, with safety aspects of hypersensitivity reactions |
| [42383238](https://pubmed.ncbi.nlm.nih.gov/42383238/) | 2026 | Review | Curr Ther Res | Efficacy and safety of monoclonal antibodies in pediatric atopic dermatitis |
| [37259416](https://pubmed.ncbi.nlm.nih.gov/37259416/) | 2023 | Review | Pharmaceuticals (Basel) | Biologic therapies for asthma and allergic disease |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA761070 | FASENRA | ASTRAZENECA AB | Injectable; injection | Valid |

<!-- licenses:end -->

---

## Safety Considerations

- **Drug Interactions**: The only interaction record is a pharmacology entry: benralizumab targets the IL-5 receptor alpha subunit (IL5RA). No drug-drug interactions are listed.
- **Other Information**: Safety is supported by extensive use in asthma, and a published review covers its use in pregnancy and lactation. For warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The best-supported prediction (dermatitis) has only one terminated Phase 2 placebo-controlled trial, and its published report describes no benefit in atopic dermatitis. The remaining predictions, including the top-ranked immune thrombocytopenia, rest on model scores alone (L5) with no mechanistic support. The model scores are very high (above 99%), but they are not evidence of efficacy.

**To proceed, the following is needed:**
- The FDA package insert warnings and contraindications (a blocking data gap for safety screening)
- Detailed mechanism of action data
- The reason the HILLIER trial was terminated and its full results
- Results from the DRESS trial (NCT06734884), a more eosinophil-dependent condition than atopic dermatitis, once available
- Clarification of the US license status

<!-- review:begin us-lic-20261106-benralizumab-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the US license status, since the data list the BLA as cancelled while pharmacology data describe approved uses" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-benralizumab-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "since the data list the BLA as cancelled while pharmacology data describe approved uses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fasenra (benralizumab) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=da6aca1a-19ed-44a4-abb7-696c7d58b784) |
| 2026-12-01 | “marketed in the US for” → US labeled uses include … (Fasenra) | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

