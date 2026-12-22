---
layout: default
title: Eribulin Mesylate
parent: Model Prediction Only (L5)
nav_order: 685
evidence_level: L5
indication_count: 9
drugbank_id: DB08871
monitor_inn: "Eribulin"
predicted_indications: ["autosomal recessive familial Mediterranean fever", "dermatofibrosarcoma protuberans", "pleural mesothelioma", "malignant peritoneal mesothelioma", "pleural adenomatoid tumor", "pleural biphasic mesothelioma", "fibroblastic neoplasm", "pleural epithelioid mesothelioma", "heart fibrosarcoma"]
last_modified_at: 2026-12-19
description: "Eribulin Mesylate: predicted new indication Autosomal recessive familial Mediterranean fever (evidence level L5). In the US: 12 FDA applications (12 active)"
---

# Eribulin Mesylate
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

## Eribulin Mesylate: Autosomal recessive familial Mediterranean fever
{: .text-alpha }

## One-Sentence Summary

Eribulin mesylate is a cytotoxic microtubule-dynamics inhibitor marketed in the United States as an anticancer drug.
The TxGNN model predicts it may be effective for **autosomal recessive familial Mediterranean fever**, but **no clinical trials and no publications** in the data compiled for this report support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Autosomal recessive familial Mediterranean fever |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 12) |
| Number of FDA Applications | 12 (active: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for eribulin mesylate: "Eribulin inhibits the growth phase of microtubules without affecting the shortening phase and sequesters tubulin into nonproductive aggregates. Eribulin exerts its effects via a tubulin-based antimitotic mechanism leading to G 2 /M cell-cycle block, disruption of mitotic spindles, and, ultimately, apoptotic cell death after prolonged mitotic blockage." ([DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822), label version 2025-11-07; accessed 2026-12-19.) Based on known information, eribulin is a microtubule-dynamics inhibitor with cytotoxic activity.

The only plausible link is indirect. Colchicine, the standard therapy for familial Mediterranean fever (FMF), also acts on microtubules, which may explain the model's high score. This link is weak. Eribulin is a cytotoxic chemotherapy with a significant toxicity profile, including neutropenia and peripheral neuropathy. That profile makes it poorly suited to a chronic autoinflammatory disease that needs long-term, well-tolerated treatment. The high score therefore looks like a model artifact rather than a credible mechanistic signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Twelve US licences are on record, all valid and all for single-ingredient products.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA214310 | ERIBULIN MESYLATE | SANDOZ | Solution; intravenous | Valid |
| ANDA214850 | ERIBULIN MESYLATE | LONG GROVE PHARMS | Solution; intravenous | Valid |
| ANDA217085 | ERIBULIN MESYLATE | NATCO | Solution; intravenous | Valid |
| ANDA217250 | ERIBULIN MESYLATE | BAXTER HLTHCARE CORP | Solution; intravenous | Valid |
| ANDA217473 | ERIBULIN MESYLATE | DR REDDYS | Solution; intravenous | Valid |

Showing 5 of 12 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (microtubule-dynamics inhibitor) |
| Myelosuppression Risk | High (neutropenia is a recognised toxicity) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | CBC with differential, liver and renal function, electrolytes, signs of peripheral neuropathy |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting trials or publications. The only mechanistic argument, shared microtubule targeting with colchicine, is weak. Eribulin's cytotoxicity and toxicity profile argue against its use in a chronic autoinflammatory condition.

**To proceed, the following is needed:**
- Any clinical or preclinical evidence that eribulin acts on FMF-relevant pathways (such as inflammasome activity)
- Detailed mechanism-of-action data
- Package insert warnings and contraindications, to support a safety review
- A risk-benefit rationale for using a cytotoxic agent in a chronic non-malignant disease, compared with existing therapies such as colchicine

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

