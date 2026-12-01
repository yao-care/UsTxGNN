---
layout: default
title: Acetaminophen Caffeine
parent: Model Prediction Only (L5)
nav_order: 100
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-12
predicted_indications: []
---

# Acetaminophen Caffeine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **0** 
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

## Acetaminophen + Caffeine: Drug Repurposing Candidate Assessment
{: .text-alpha }

---

## One-Sentence Summary

Acetaminophen + Caffeine is a fixed-dose analgesic combination in which caffeine acts as an adjuvant to enhance the pain-relieving effect of acetaminophen. The TxGNN model **did not generate any repurposing predictions** for this drug pair in the current pipeline run. This report documents the critical data gaps and outlines the remediation steps required before a full evaluation can be conducted.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | No predictions generated |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — model prediction only; no supporting studies |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 28) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

<!-- review:begin us-lic-20261201h-acetaminophen_caffeine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / Not available (no regulatory records retrieved)" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_caffeine-1 -->

---

## US Market Information

The data compiled for this report contain no FDA application (NDA, ANDA or BLA) for the combined entity "ACETAMINOPHEN; CAFFEINE," only NDC listings, which are not FDA approval; the current status is shown in the Quick Overview. Both active ingredients are individually available over-the-counter in the United States.

<!-- review:begin us-lic-20261105-acetaminophen_caffeine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "No US market authorizations were retrieved for the combined entity "ACETAMINOPHEN; CAFFEINE." The TFDA query returned 0 results (query ID 1, 2026-03-24). Although both active ingredients are individually available over-the-counter in the United States, no NDA record for this fixed-dose combination was found in the current data pull." Removed: leftover template text about Taiwan's TFDA, which does not apply to this US page. Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-acetaminophen_caffeine-1 -->

> **Note:** The FDA Orange Book lists numerous acetaminophen + caffeine OTC products (e.g., Excedrin Tension Headache).

<!-- review:begin us-lic-20261201h-acetaminophen_caffeine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The absence of records here likely reflects a query-string mismatch or scope limitation of the current data source, and should be verified before drawing conclusions about market status." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_caffeine-3 -->

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN prediction pipeline returned no candidate indications for this combination, and all three critical data layers — regulatory records, mechanism of action, and safety warnings — are absent. A meaningful repurposing evaluation cannot be completed without first resolving these gaps.

**To proceed, the following is needed:**

- **Resolve DrugBank ID:** The DrugBank query returned 1 result (query ID 3) but no DrugBank ID was captured. Confirm and record the canonical ID(s) for acetaminophen (DB00316) and caffeine (DB00201) individually, then re-run the pipeline at component level.
- **Re-run TxGNN at component level:** Combination products are better handled as separate ingredient queries. Run predictions for acetaminophen and caffeine independently.
- **Retrieve MOA data:** Pull mechanism of action from DrugBank API for both components to enable mechanistic plausibility analysis.
- **Obtain package insert warnings:** Download the FDA label PDF and extract key warnings, contraindications, and drug interactions for safety pre-screening.
- **Verify market status:** Cross-check the FDA Orange Book for acetaminophen + caffeine combination products to confirm whether OTC approvals exist and should be included.
- **Clarify candidate intent:** Determine whether the research target is the combination as a unit or one of the individual components; this will determine the correct TxGNN query strategy.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "The TFDA query returned 0 results (query ID 1, 2026-03-24)"; 2026-12-01: US status → FDA application / NDC listing wording | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “&#124; Original Indication &#124; Not available (no regulatory records…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | deleted: The absence of records here likely reflects a query-string mismatch or scope lim | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

