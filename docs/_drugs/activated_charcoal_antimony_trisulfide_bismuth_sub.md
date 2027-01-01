---
layout: default
title: Activated Charcoal Antimony Trisulfide Bismuth Sub
parent: Model Prediction Only (L5)
nav_order: 188
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Activated Charcoal Antimony Trisulfide Bismuth Sub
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

## Multi-Component Preparation (15 Ingredients): Insufficient Data for Repurposing Evaluation
{: .text-alpha }

## One-Sentence Summary

This submission contains a 15-ingredient multi-component preparation (including Activated Charcoal, Dopamine, Human Epidermal Growth Factor, Silver Nitrate, and various botanical/animal-derived substances) with no established regulatory indication and no DrugBank identifier.

The TxGNN model returned **no repurposing predictions** for this compound, and no clinical trials or literature evidence are available.

This evaluation cannot proceed beyond the data-gathering stage without first resolving the identity and regulatory status of this preparation.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | None — TxGNN returned no predictions |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 (model prediction only — and even this is absent) |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

<!-- review:begin us-lic-20261201h-activated_charcoal_antimony_trisulfide_bismuth_sub-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / Unknown — no regulatory records found" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-activated_charcoal_antimony_trisulfide_bismuth_sub-1 -->

---

## Why No Prediction Is Available

The 15-ingredient formula contains a highly heterogeneous mix of pharmacological categories:

- **Gastrointestinal agents**: Activated Charcoal, Bismuth Subnitrate, Ipecac, Sus Scrofa Stomach
- **Cardiovascular**: Dopamine
- **Growth factors / Wound healing**: Human Epidermal Growth Factor
- **Antimicrobials**: Silver Nitrate, Oregano, Semecarpus Anacardium Juice
- **Botanicals / Traditional medicine**: Dioscorea Villosa Root, Momordica Balsamina Immature Fruit, Picea Mariana Resin, Robinia Pseudoacacia Bark
- **Heavy metals / Minerals**: Antimony Trisulfide, Bismuth Subnitrate, Silver Nitrate
- **Animal-derived**: Sus Scrofa Stomach, Sus Scrofa Sympathetic Nerve

This combination resembles a homeopathic or traditional compound preparation rather than a single chemical entity. TxGNN is trained on single-agent DrugBank entries; without a DrugBank ID, the model cannot map this preparation to a node in the knowledge graph, which explains the absence of any prediction output.

Without a recognized mechanism of action or disease target, any repurposing analysis would be speculative.

---

## Safety Considerations

Please refer to the package insert for safety information.

> Note: Several ingredients in this preparation carry known individual safety concerns that warrant attention even in the absence of formal DDI data:
> - **Ipecac**: use has been largely discontinued due to risk of cardiomyopathy and aspiration
> - **Antimony Trisulfide**: antimony compounds are nephrotoxic and hepatotoxic at systemic exposure
> - **Silver Nitrate**: caustic; systemic absorption risk (argyria)
> - **Semecarpus Anacardium**: contains urushiol-related allergens; contact sensitizer

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
This preparation could not be evaluated because TxGNN produced no predictions, there is no FDA application (only NDC listings, which are not FDA approval), and the multi-ingredient heterogeneous composition cannot be matched to a DrugBank knowledge graph entry. There is no evidence base (clinical trials or literature) linking this specific combination to any new indication.

<!-- review:begin us-lic-20261201h-activated_charcoal_antimony_trisulfide_bismuth_sub-2 -->

> **Review correction (2026-12-01)**: Originally stated: "This preparation could not be evaluated because TxGNN produced no predictions, no regulatory authorization exists in any jurisdiction, and the multi-ingredient heterogeneous composition cannot be matched to a DrugBank knowledge graph entry." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-activated_charcoal_antimony_trisulfide_bismuth_sub-2 -->

**To proceed, the following is needed:**

1. **Drug identity resolution** — Determine whether this preparation has a recognized brand name, a pharmacopoeial monograph, or a homeopathic registration number; submit a single INN or a structured multi-ingredient NDA filing number
2. **Regulatory status clarification** — If this is a homeopathic or traditional medicine, document under which regulatory category (e.g., a traditional-medicine or over-the-counter category, or a homeopathic exemption) it would be reviewed
3. **DrugBank mapping** — Identify the primary active component(s) for individual DrugBank lookup, enabling TxGNN to generate predictions on the lead molecule(s)
4. **MOA documentation** — Provide a proposed mechanism of action for the preparation's intended therapeutic effect; this is required before any repurposing rationale can be constructed
5. **Safety review** — Obtain or reconstruct a package insert for each active ingredient; several components (Ipecac, Antimony Trisulfide, Silver Nitrate) have well-documented toxicity profiles that must be formally assessed before any repurposing study is initiated
6. **Re-submit as single-agent candidates** — If repurposing evaluation is the goal, consider splitting the preparation and submitting each pharmacologically active ingredient (e.g., Dopamine, Human Epidermal Growth Factor) as separate Evidence Pack entries

<!-- review:begin us-lang-20270101-activated_charcoal_antimony_trisulfide_bismuth_sub-1 -->

> **Review correction (2027-01-01)**: Originally stated: "**Regulatory status clarification** — If this is a homeopathic or traditional medicine, document under which regulatory category (e.g., TFDA 中藥、成藥, or homeopathic exemption) it would be reviewed" Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-activated_charcoal_antimony_trisulfide_bismuth_sub-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “&#124; Original Indication &#124; Unknown — no regulatory records foun…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “This preparation could not be evaluated because TxGNN produc…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2027-01-01 | **Regulatory status clarification** — If this is a homeopathic or traditional medicine, document under which regulatory category (e.g., TFDA 中藥、成藥, or homeopathic exemption) it would be reviewed | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

