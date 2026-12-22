---
layout: default
title: Ipratropium Bromide
parent: Model Prediction Only (L5)
nav_order: 835
evidence_level: L5
indication_count: 9
drugbank_id: DB00332
monitor_inn: "Ipratropium"
predicted_indications: ["nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "respiratory malformation", "papillary conjunctivitis", "Rienhoff syndrome", "tracheal disease", "anaphylaxis", "food-dependent exercise-induced anaphylaxis"]
last_modified_at: 2026-12-19
description: "Ipratropium Bromide: predicted new indication Nasal cavity disease (evidence level L5). In the US: 45 FDA applications (22 active)"
---

# Ipratropium Bromide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Ipratropium Bromide: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Ipratropium bromide is an inhaled and intranasal anticholinergic that blocks muscarinic receptors to reduce airway secretions and smooth muscle tone. The TxGNN model predicts it may be useful for **nasal cavity disease**, with a very high prediction score. Currently there are **no registered clinical trials** and **2 publications** for this prediction, and neither directly tests the drug for nasal cavity disease as a category.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 22 of 45) |
| Number of FDA Applications | 45 (active: 22) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ipratropium bromide: "Ipratropium bromide is an anticholinergic (parasympatholytic) agent which, based on animal studies, appears to inhibit vagally-mediated reflexes by antagonizing the action of acetylcholine, the transmitter agent released at the neuromuscular junctions in the lung. Anticholinergics prevent the increases in intracellular concentration of Ca++ which is caused by interaction of acetylcholine with the muscarinic receptors on bronchial smooth muscle." ([DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884), label version 2025-11-05; accessed 2026-12-19.) Based on known pharmacology, ipratropium is a muscarinic antagonist. By blocking cholinergic signalling it reduces glandular secretion, which plausibly explains relief of runny nose (rhinorrhea).

Intranasal ipratropium is already used in clinical practice for rhinitis, so this prediction partly rediscovers a known use. However, "nasal cavity disease" is a broad category. The retrieved literature consists of a preclinical hydrogel delivery study for allergic rhinitis and a review of intranasal therapies in Parkinson's disease. Neither provides direct clinical evidence for the predicted category, so the evidence level is capped at L5 under the ceiling rule, even though the mechanism is credible.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39047643](https://pubmed.ncbi.nlm.nih.gov/39047643/) | 2024 | Preclinical (drug delivery) | Colloids and Surfaces B: Biointerfaces | A ROS-responsive hydrogel was developed as a new delivery strategy for ipratropium bromide in allergic rhinitis, aiming to inhibit MUC5AC and reduce the need for frequent nasal spraying and nasal mucosal irritation. |
| [42524014](https://pubmed.ncbi.nlm.nih.gov/42524014/) | 2026 | Review | Advanced Pharmaceutical Bulletin | Review of clinical studies on intranasal delivery for Parkinson's disease; it concerns the nasal route, not ipratropium for nasal disease. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## US Market Information

The drug is marketed in the United States. The licence records include valid single-ingredient and combination-product licences as well as cancelled ones; the current counts are shown in the Quick Overview and in the table under US Market Information. The licence records carry no approved-indication text. Representative single-ingredient products:

<!-- review:begin us-lic-20261222-ipratropium_bromide-1 -->

> **Review correction (2026-12-22)**: Originally stated: "Of the 45 licence records, 17 single-ingredient licences and 5 combination-product licences are valid, and 23 are cancelled." 更正：正文寫死的張數跟 FDA 資料不符（批次補收證據包後張數改變）。改成不寫死數字，指向概覽表與程式許可證表。. Source: [Drugs@FDA（openFDA，本站證據包）](https://open.fda.gov/apis/drug/drugsfda/).

<!-- review:end us-lic-20261222-ipratropium_bromide-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075562 | IPRATROPIUM BROMIDE | NEPHRON | Solution; inhalation | Valid |
| ANDA075693 | IPRATROPIUM BROMIDE | RITEDOSE CORP | Solution; inhalation | Valid |
| ANDA076025 | IPRATROPIUM BROMIDE | BAUSCH | Spray, metered; nasal | Valid |
| ANDA076103 | IPRATROPIUM BROMIDE | BAUSCH | Spray, metered; nasal | Valid |
| ANDA076155 | IPRATROPIUM BROMIDE | APOTEX INC | Spray, metered; nasal | Valid |

Showing 5 of 45 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. One case report in the retrieved literature describes severe anaphylaxis after inhaled ipratropium bromide, which is a safety signal worth noting for any new use.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible and intranasal use in rhinitis is established, but no cited study directly evaluates ipratropium for "nasal cavity disease" as a category, and no clinical trials are registered. Safety label data and mechanism data are also missing.

**To proceed, the following is needed:**
- Narrow the broad "nasal cavity disease" label to a specific condition (for example, allergic or non-allergic rhinitis with rhinorrhea) and gather direct clinical evidence
- Package insert warnings and contraindications (currently a blocking gap)
- Detailed mechanism of action data from DrugBank
- Evaluation of the hydrogel delivery approach in clinical studies, if the nasal route is pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884) |
| 2026-12-22 | 張數改成不寫死 | Corrected | [Drugs@FDA（openFDA，本站證據包）](https://open.fda.gov/apis/drug/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

