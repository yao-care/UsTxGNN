---
layout: default
title: 2 3 7 8-Tetrachlorodibenzo-P-Dioxin Aluminum Arcti
parent: Model Prediction Only (L5)
nav_order: 21
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# 2 3 7 8-Tetrachlorodibenzo-P-Dioxin Aluminum Arcti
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

## 31-Component Mixture: Insufficient Data for Drug Repurposing Evaluation
{: .text-alpha }

## One-Sentence Summary

This submission is a 31-component mixture comprising pesticides, heavy metals, herbal extracts, and animal-derived substances, with no registered original indication in any jurisdiction. The TxGNN pipeline returned **no predicted indications**, and the drug has no FDA application (only NDC listings, which are not FDA approval) in the US, making a formal repurposing evaluation impossible at this stage. This report documents the evidence gaps and recommends a Hold decision pending data remediation.

<!-- review:begin us-lic-20261201h-2_3_7_8-tetrachlorodibenzo-p-dioxin_aluminum_arcti-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The TxGNN pipeline returned **no predicted indications**, and the drug has **no US or Taiwan market authorization**, making a formal repurposing evaluation impossible at this stage." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-2_3_7_8-tetrachlorodibenzo-p-dioxin_aluminum_arcti-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | None on record |
| Predicted New Indication | None (TxGNN returned no candidates) |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — Model prediction only (no actual predictions generated) |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

---

## Why is This Prediction Reasonable?

No repurposing prediction is available for this submission. The TxGNN knowledge graph pipeline requires a valid DrugBank ID to anchor a compound in the drug–disease bipartite network; this entry has no DrugBank ID (`null`), which likely caused the pipeline to return zero candidates.

Beyond the technical gap, the composition itself raises interpretability concerns. The 31 listed components span radically different chemical and biological classes:

- **Known environmental toxins / banned pesticides**: 2,3,7,8-Tetrachlorodibenzo-p-dioxin (TCDD), Camphechlor, Heptachlor, Hexachlorobenzene, Fenson, Malathion, Methoxychlor
- **Heavy metals and elemental substances**: Aluminum, Gold, Silver, Arsenic Trioxide
- **Herbal / botanical ingredients**: Arctium lappa root oil, Berberis vulgaris root bark, Calendula officinalis, Chelidonium majus, Equisetum arvense, Gelsemium sempervirens root, Juniperus communis, Lycopodium clavatum, Milk thistle, Podophyllum, Ricinus communis seed, Trifolium pratense flower, Turpentine oil
- **Animal-derived ingredients**: Beef kidney, Beef liver, Bos taurus brain, Bos taurus gallbladder, Bos taurus lymph vessel, Cholesterol

The mixture profile is consistent with **homeopathic or isopathic preparations**, where substances are typically used in highly diluted form. Without confirmation of the formulation type (conventional pharmaceutical vs. homeopathic), dosage form, and actual concentrations, no mechanism-of-action analysis can be conducted.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The data compiled for this report contain no FDA application (NDA, ANDA or BLA) for this product, only NDC listings, which are not FDA approval; the current status is shown in the Quick Overview.

<!-- review:begin us-lic-20261201h-2_3_7_8-tetrachlorodibenzo-p-dioxin_aluminum_arcti-2 -->

> **Review correction (2026-12-01)**: Originally stated: "This product has no US NDA or equivalent authorization on record." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-2_3_7_8-tetrachlorodibenzo-p-dioxin_aluminum_arcti-2 -->

---

## Safety Considerations

Please refer to the package insert for safety information.

> **Note to reviewer**: Several components in this mixture carry significant regulatory concern at pharmacological doses:
> - **TCDD** (dioxin) is classified as a Group 1 human carcinogen (IARC).
> - **Arsenic Trioxide** is an approved oncology agent (Trisenox®) but has a narrow therapeutic index with known cardiotoxicity (QTc prolongation) and hepatotoxicity.
> - **Camphechlor, Heptachlor, Hexachlorobenzene, Malathion, Methoxychlor** are organochlorine or organophosphate pesticides with established neurotoxicity and endocrine-disrupting profiles.
> - **Podophyllum** and **Ricinus communis seed** contain potent cytotoxins (podophyllotoxin and ricin, respectively).
>
> If this is a homeopathic preparation, individual components may be present at non-pharmacological dilutions (e.g., 6C, 30C), in which case the above toxicological concerns apply at a regulatory classification level rather than a clinical safety level. Clarification of formulation type and concentration is required.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN pipeline produced no repurposing candidates, likely because no DrugBank ID could be resolved for this multi-component mixture. The composition, market status, safety profile, and intended indication are all uncharacterized, making evidence-based repurposing evaluation impossible at this stage.

**To proceed, the following is needed:**

- **Formulation classification**: Confirm whether this is a homeopathic preparation or a conventional pharmaceutical product, and document actual concentrations of each component.
- **DrugBank ID resolution**: Identify which single active ingredient (if any) serves as the primary pharmacological entity, or restructure the query as separate single-ingredient submissions.
- **Original indication documentation**: Identify the therapeutic claim this product was or would be submitted under.
- **Regulatory status clarification**: Confirm whether this product is marketed under any national homeopathic, natural health product, or dietary supplement framework.
- **Safety data remediation (DG001)**: Obtain the package insert or regulatory dossier to extract warnings and contraindications.
- **MOA data remediation (DG002)**: If a lead active ingredient is identified, retrieve mechanism-of-action data from DrugBank or primary literature.
- **Re-run TxGNN**: After resolving the DrugBank ID, resubmit individual active ingredients to the prediction pipeline.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “The TxGNN pipeline returned **no predicted indications**, an…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “This product has no US NDA or equivalent authorization on re…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

