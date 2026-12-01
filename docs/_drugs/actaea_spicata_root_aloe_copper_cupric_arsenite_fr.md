---
layout: default
title: Actaea Spicata Root Aloe Copper Cupric Arsenite Fr
parent: Model Prediction Only (L5)
nav_order: 148
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-12
predicted_indications: []
---

# Actaea Spicata Root Aloe Copper Cupric Arsenite Fr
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

## ACTAEA SPICATA ROOT / ALOE / COPPER / ZINC (Multi-Component Formula): Insufficient Data for Repurposing Evaluation
{: .text-alpha }

## One-Sentence Summary

This candidate is a multi-component combination product containing 10 ingredients—including botanical extracts, mineral compounds, and biological materials—consistent with a homeopathic or complex herbal formulation.
The TxGNN model **returned no predicted indications** for this candidate, and no original indications or safety records were identified in available databases; there is no FDA application (only NDC listings, which are not FDA approval).
As a result, **no evidence-based repurposing evaluation can be completed at this time**.

<!-- review:begin us-lic-20261201h-actaea_spicata_root_aloe_copper_cupric_arsenite_fr-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The TxGNN model **returned no predicted indications** for this candidate, and no regulatory approvals, original indications, or safety records were identified in available databases." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-actaea_spicata_root_aloe_copper_cupric_arsenite_fr-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not identified |
| Predicted New Indication | None (TxGNN returned no predictions) |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — Model prediction only; in this case, no prediction was generated |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

---

## Why No Prediction Was Generated

The queried drug string comprises 10 distinct ingredients:

- **Botanical extracts**: Actaea spicata root, Aloe, Fraxinus americana bark, Solanum dulcamara top, Urtica urens
- **Mineral/inorganic compounds**: Copper, Cupric arsenite, Zinc
- **Biological material**: Skim milk
- **Animal-derived**: Lytta vesicatoria (cantharidin-containing Spanish fly)

This combination is characteristic of a **homeopathic compound formulation**. TxGNN operates on single active pharmaceutical ingredients (APIs) mapped to DrugBank IDs via the knowledge graph. Because:

1. No DrugBank ID could be assigned to this multi-ingredient string
2. No individual ingredient was resolved as the primary active compound
3. No original indication was available to anchor the repurposing search

…the model could not generate any disease predictions. This is a **pipeline input issue**, not a signal that the formula lacks biological activity.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
This candidate cannot be evaluated for repurposing because the TxGNN pipeline requires a single mappable API with a DrugBank identifier. The submitted drug string describes a multi-component (likely homeopathic) formulation that is not supported by the current pipeline architecture.

**To proceed, the following is needed:**

- **Decompose the formulation**: Identify the single API or primary active ingredient intended for repurposing evaluation; submit each ingredient as a separate candidate if appropriate
- **Confirm product category**: Verify whether this product is registered as a homeopathic medicine, dietary supplement, or conventional drug in any jurisdiction—this determines which regulatory pathway and evidence standard applies
- **Resolve DrugBank mapping**: At minimum, Aloe vera, Zinc, or Copper may have individual DrugBank entries that could be queried separately
- **Clarify clinical intent**: Determine which ingredient (if any) is the therapeutic target for the new indication being explored
- **Obtain safety documentation**: Cupric arsenite is an arsenic-containing compound; regulatory safety data must be obtained before any clinical evaluation proceeds
- **Re-submit as individual APIs**: Once decomposed, each mappable ingredient should be run through the TxGNN pipeline independently

<!-- review:begin us-lic-20261105-actaea_spicata_root_aloe_copper_cupric_arsenite_fr-1 -->

> **Review correction (2026-11-05)**: Originally stated: "**Obtain safety documentation**: Cupric arsenite is an arsenic-containing compound; TFDA package insert or equivalent regulatory safety data must be obtained before any clinical evaluation proceeds" Removed: leftover template text about Taiwan's TFDA, which does not apply to this US page. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-actaea_spicata_root_aloe_copper_cupric_arsenite_fr-1 -->

> ⚠️ **Note**: Cupric arsenite (copper(II) arsenite) contains inorganic arsenic. Any downstream clinical repurposing study involving this ingredient will require enhanced toxicological review and regulatory pre-consultation regardless of TxGNN prediction outcomes.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "TFDA package insert or equivalent" | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “The TxGNN model **returned no predicted indications** for th…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

