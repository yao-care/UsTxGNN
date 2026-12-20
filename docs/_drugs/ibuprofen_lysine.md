---
layout: default
title: Ibuprofen Lysine
parent: Model Prediction Only (L5)
nav_order: 886
evidence_level: L5
indication_count: 7
drugbank_id: DB01050
monitor_inn: "Ibuprofen"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "colobomatous microphthalmia-rhizomelic dysplasia syndrome"]
last_modified_at: 2026-12-20
description: "Ibuprofen Lysine: predicted new indication Acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Ibuprofen Lysine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Ibuprofen Lysine: Acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Ibuprofen lysine is an injectable ibuprofen formulation with two single-ingredient US authorizations on record. The TxGNN model predicts it may be relevant to **acromesomelic dysplasia, Hunter-Thompson type**, with a score of 0.9974. **No clinical trials or publications** were found to support this prediction, so it rests on the model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Authorization Number | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for ibuprofen lysine: "Ibuprofen is a nonsteroidal anti-inflammatory drug (NSAID) that possesses anti-inflammatory, analgesic and antipyretic activity. Its mode of action, like that of other NSAIDs, is not completely understood, but may be related to prostaglandin synthetase inhibition." ([DailyMed: ibuprofen prescribing information, NuCare Pharmaceuticals,Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=141b7964-cce6-74e4-e063-6294a90af746), label version 2024-03-20; accessed 2026-12-20.) Ibuprofen lysine is a formulation of ibuprofen, a nonselective cyclooxygenase (COX) inhibitor with anti-inflammatory and analgesic action.

Acromesomelic dysplasia, Hunter-Thompson type is a rare skeletal dysplasia caused by loss-of-function variants in CDMP1/GDF5, which disrupt BMP signaling in cartilage and limb development. COX inhibition does not address GDF5/BMP pathway deficiency or the underlying skeletal malformation, so no credible mechanistic link can be drawn. The high score (0.9974) is a model prediction only and is not backed by trial or literature evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA202402 | IBUPROFEN LYSINE | XGEN PHARMS | Injectable; intravenous | Valid |
| NDA021903 | NEOPROFEN | RECORDATI RARE | Injectable; intravenous | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications, and the underlying disease biology (a genetic BMP/GDF5 signaling defect in skeletal development) has no plausible connection to COX inhibition. The evidence level is L5.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for safety screening
- Mechanism of action data for the drug
- Any preclinical or clinical evidence directly studying this disease with ibuprofen or related NSAIDs
- Assessment of route and dosage-form compatibility (the products on record are injectables only)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data for this drug are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: ibuprofen prescribing information, NuCare Pharmaceuticals,Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=141b7964-cce6-74e4-e063-6294a90af746) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

