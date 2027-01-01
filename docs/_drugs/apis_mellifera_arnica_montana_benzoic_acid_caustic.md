---
layout: default
title: Apis Mellifera Arnica Montana Benzoic Acid Caustic
parent: Model Prediction Only (L5)
nav_order: 391
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Apis Mellifera Arnica Montana Benzoic Acid Caustic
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

## APIS MELLIFERA / ARNICA MONTANA combination: insufficient data to complete a repurposing assessment
{: .text-alpha }

<!-- review:begin us-lang-20270101-apis_mellifera_arnica_montana_benzoic_acid_caustic-1 -->

> **Review correction (2027-01-01)**: Originally stated: "## APIS MELLIFERA / ARNICA MONTANA 複方組合：資料不足，無法完成老藥新用評估" Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-apis_mellifera_arnica_montana_benzoic_acid_caustic-1 -->

## One-Sentence Summary

This entry is a six-component combination product — APIS MELLIFERA, ARNICA MONTANA, BENZOIC ACID, CAUSTICUM, COLCHICUM AUTUMNALE BULB, and SODIUM CARBONATE — with characteristics typical of a homeopathic formulation.
The TxGNN model was **unable to generate any repurposing predictions** for this drug: it carries no DrugBank ID, has no documented original indications, and has no FDA application (only NDC listings, which are not FDA approval).
Without foundational drug identity data, no evidence-based repurposing evaluation can be completed at this stage.

<!-- review:begin us-lic-20261201h-apis_mellifera_arnica_montana_benzoic_acid_caustic-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The TxGNN model was **unable to generate any repurposing predictions** for this drug: it carries no DrugBank ID, has no documented original indications, and holds zero US market authorizations." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-apis_mellifera_arnica_montana_benzoic_acid_caustic-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available |
| Predicted New Indication | None — TxGNN could not process this entry |
| TxGNN Prediction Score | N/A |
| Evidence Level | Not assessable |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 2) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

---

## Why No Prediction Was Generated

This combination product contains six declared components, suggesting a **homeopathic or phytotherapeutic formulation**:

| Component | Known Pharmacological Role |
|-----------|---------------------------|
| APIS MELLIFERA | Bee venom; used homeopathically for edema, stinging pain |
| ARNICA MONTANA | Mountain arnica; anti-inflammatory, traditionally used for bruises and musculoskeletal pain |
| BENZOIC ACID | Antiseptic; also associated with uric acid metabolism in traditional use |
| CAUSTICUM | Homeopathic preparation of potassium hydrate; classically used for joint and muscular stiffness |
| COLCHICUM AUTUMNALE BULB | Autumn crocus; botanical source of colchicine, an established anti-gout alkaloid |
| SODIUM CARBONATE | Alkaline agent; used in various compound preparations |

The combination profile is broadly consistent with a product targeting **rheumatic or gouty conditions**, given the presence of colchicum and arnica. However, this is an inference — no official indication is documented in this Evidence Pack.

The TxGNN knowledge graph operates at the **single-molecule level** mapped via DrugBank IDs. Because this entry has no DrugBank ID and is presented as an undivided multi-component string, the model cannot anchor it to any node in the biomedical graph. As a result, no mechanistic link analysis or disease-association scoring was performed.

---

## Safety Considerations

Please refer to the package insert for safety information.

> **Note:** COLCHICUM AUTUMNALE (colchicine) carries a narrow therapeutic index and is associated with gastrointestinal toxicity, myelosuppression, and severe drug interactions (particularly with CYP3A4/P-glycoprotein inhibitors) at pharmacological doses. If this combination is used at sub-homeopathic dilutions, systemic exposure may be negligible — but this must be confirmed from the product dossier.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The minimum requirements for a TxGNN repurposing evaluation — a resolvable DrugBank ID, a documented original indication, and at least one active market authorization — are all absent. No prediction, evidence search, or safety cross-check could be meaningfully executed.

**To proceed, the following is needed:**

- **Clarify product identity**: Confirm whether this is a registered homeopathic product and retrieve its official approved indication(s) and dilution levels from the originating regulatory dossier
- **Decompose into individual components**: Assign DrugBank IDs to each active ingredient — especially COLCHICUM AUTUMNALE BULB (colchicine, DrugBank DB01394) — and re-run TxGNN predictions per component
- **Obtain MOA data**: Query DrugBank API for mechanism-of-action profiles for each constituent
- **Retrieve safety information**: Download and parse the package insert PDF to extract warnings, contraindications, and handling requirements
- **Resolve market status**: Determine whether any single-component or combination version of this formulation holds authorization in any jurisdiction, which would provide an anchoring indication for repurposing analysis

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “The TxGNN model was **unable to generate any repurposing pre…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2027-01-01 | ## APIS MELLIFERA / ARNICA MONTANA 複方組合：資料不足，無法完成老藥新用評估 | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

