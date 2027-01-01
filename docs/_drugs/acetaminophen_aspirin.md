---
layout: default
title: Acetaminophen Aspirin
parent: Model Prediction Only (L5)
nav_order: 93
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Acetaminophen Aspirin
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

## Acetaminophen + Aspirin: Analgesic/Antipyretic Combination — Repurposing Evaluation Pending
{: .text-alpha }

## One-Sentence Summary

Acetaminophen and Aspirin is a well-established analgesic and antipyretic combination widely used for pain and fever management worldwide. However, the TxGNN model did not generate any new indication predictions for this combination drug entry; the current FDA application and NDC listing status of the combination is shown in the Quick Overview. This report documents the current data status and outlines the remediation steps required before a formal repurposing evaluation can proceed.

<!-- review:begin us-lic-20261201s-acetaminophen_aspirin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "However, the TxGNN model did not generate any new indication predictions for this combination drug entry, and the combination product has no registration records in the current regulatory database." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_aspirin-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | No TxGNN predictions generated |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — model prediction stage not reached; data gaps blocking evaluation |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

<!-- review:begin us-lic-20261201h-acetaminophen_aspirin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / No regulatory registration found" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_aspirin-1 -->

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available in this Evidence Pack. Acetaminophen (paracetamol) is a centrally-acting analgesic and antipyretic agent, while Aspirin (acetylsalicylic acid) is a non-selective COX inhibitor with analgesic, anti-inflammatory, antipyretic, and antiplatelet properties. As individual drugs, both have decades of well-documented clinical use and are among the most widely marketed OTC analgesics globally.

The current FDA application and NDC listing status of the combination product is shown in the Quick Overview. Notably, the DrugBank query returned 1 result, indicating that component-level data exists but was not successfully mapped into this Evidence Pack — likely because the combined string `"ACETAMINOPHEN; ASPIRIN"` did not match a single DrugBank entity.

<!-- review:begin us-lic-20261201s-acetaminophen_aspirin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The combination product returned zero results from the regulatory database query, suggesting it is not registered as a fixed-dose combination under this exact naming string in the current market." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_aspirin-2 -->

Because no TxGNN repurposing predictions were generated for this entry, a formal comparison between original and predicted indications cannot be performed. The evaluation is blocked at the data preparation stage.

---

## Clinical Trial Evidence

Currently no related clinical trials registered in this Evidence Pack.

---

## Literature Evidence

Currently no related literature available in this Evidence Pack.

---

## Market Information

The current FDA application and NDC listing status of this combination product is shown in the Quick Overview. Individual components (acetaminophen and aspirin) are widely available as separate products in most markets, but their status as a fixed-dose combination under this exact entry could not be confirmed.

<!-- review:begin us-lic-20261201s-acetaminophen_aspirin-3 -->

> **Review correction (2026-12-01)**: Originally stated: "This combination product has no registration records in the current regulatory database query." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_aspirin-3 -->

---

## Safety Considerations

Please refer to the package insert for safety information.

> Note: Safety data was not retrievable for this drug entry. Known class-level concerns for this combination include GI irritation (aspirin), hepatotoxicity risk at high acetaminophen doses, and potential interactions with anticoagulants. These should be formally sourced from the prescribing information before any clinical use assessment.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
This Evidence Pack contains multiple blocking data gaps — no TxGNN predictions were generated, and both MOA and safety data are absent. A meaningful repurposing evaluation cannot proceed in its current state.

<!-- review:begin us-lic-20261201s-acetaminophen_aspirin-4 -->

> **Review correction (2026-12-01)**: Originally stated: "no TxGNN predictions were generated, no regulatory license records exist for the combination product, and both MOA" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_aspirin-4 -->

**To proceed, the following is needed:**

- **Resolve the TxGNN mapping failure**: Re-query using individual DrugBank IDs — Acetaminophen (DB00316) and Aspirin (DB00945) — separately, as the combined string likely caused the entity mapping to fail
- **Clarify the evaluation scope**: Determine whether the intended target is the fixed-dose combination or each component independently; separate reports may be more appropriate
- **Source safety data**: Obtain the package insert (prescribing information) for each component to populate warnings, contraindications, and drug interactions
- **Retrieve MOA from DrugBank**: The DrugBank query returned 1 result — extract MOA, drug categories, and toxicity data from that record
- **Verify regulatory status**: Confirm whether this combination product is marketed under a different brand name or trade name that may explain the zero-result regulatory query

<!-- review:begin us-lang-20270101-acetaminophen_aspirin-1 -->

> **Review correction (2027-01-01)**: Originally stated: "**Source safety data**: Obtain the package insert (仿單/prescribing information) for each component to populate warnings, contraindications, and drug interactions" Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-acetaminophen_aspirin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “no registration records” → pointer to Quick Overview | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “zero results, not registered” → pointer to Quick Overview | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “no registration records” → pointer to Quick Overview | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “no license records” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “&#124; Original Indication &#124; No regulatory registration found &#124;…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2027-01-01 | **Source safety data**: Obtain the package insert (仿單/prescribing information) for each component to populate warnings, contraindications, and drug interactions | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

