---
layout: default
title: Megestrol
parent: Model Prediction Only (L5)
nav_order: 926
evidence_level: L5
indication_count: 7
drugbank_id: DB00351
monitor_inn: "Megestrol acetate"
predicted_indications: ["hereditary breast ovarian cancer syndrome", "borderline epithelial tumor of ovary", "uterine carcinosarcoma", "placenta cancer", "ovarian clear cell adenocarcinoma", "ovarian cancer", "malignant dysgerminomatous germ cell tumor of ovary"]
last_modified_at: 2026-12-19
description: "Megestrol: predicted new indication Hereditary breast ovarian cancer syndrome (evidence level L5). In the US: 18 FDA applications (7 active)"
---

# Megestrol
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

## Megestrol: Hereditary breast ovarian cancer syndrome
{: .text-alpha }

## One-Sentence Summary

Megestrol is a progestin marketed in the US as acetate tablets and oral suspensions.
The TxGNN model predicts it may be relevant to **hereditary breast ovarian cancer syndrome**, with a very high score of 0.9989.
However, **no clinical trials and no publications** directly support this prediction, so it is a computational signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hereditary breast ovarian cancer syndrome |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 18) |
| Number of FDA Applications | 18 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for megestrol: "Several investigators have reported on the appetite enhancing property of megestrol acetate and its possible use in cachexia. The precise mechanism by which megestrol acetate produces effects in anorexia and cachexia is unknown at the present time." ([DailyMed: megestrol acetate prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2dc921d5-e423-4379-a345-151e87d13651), label version 2026-04-14; accessed 2026-12-19.) Megestrol is a progestin, so it is expected to act through progesterone receptors. Progestins can modulate hormone-sensitive breast and ovarian tissue, which offers a plausible but unproven link to a syndrome defined by high risk of breast and ovarian cancer.

No data compiled for this report shows that this hormonal effect applies to BRCA-associated disease, or that it could support prevention or treatment at the syndrome level. The high TxGNN score therefore remains a hypothesis. It has not been tested clinically, and the evidence level is L5 (model prediction only).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Megestrol is marketed in the US as single-ingredient products in tablet and suspension forms. Tablets are oral; the suspension forms are listed under other routes. Of the licence records compiled for this report, 7 are currently valid and 11 are cancelled. Licence-level indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA072422 | MEGESTROL ACETATE | STRIDES PHARMA INTL | Tablet; oral | Valid |
| ANDA072423 | MEGESTROL ACETATE | STRIDES PHARMA INTL | Tablet; oral | Valid |
| ANDA074621 | MEGESTROL ACETATE | BARR | Tablet; oral | Valid |
| ANDA075671 | MEGESTROL ACETATE | STRIDES PHARMA INTL | Suspension; oral | Valid |
| ANDA076721 | MEGESTROL ACETATE | PHARMOBEDIENT | Suspension; oral | Valid |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting trials or publications for this disease. The mechanistic link is plausible but untested, so the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data and a documented rationale for progestin activity in BRCA-associated disease
- Preclinical or clinical studies that directly address hereditary breast ovarian cancer syndrome
- Package insert warnings and contraindications, so that safety screening can begin
- Assessment of whether any prevention or treatment setting is clinically meaningful for this population

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: megestrol acetate prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2dc921d5-e423-4379-a345-151e87d13651) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

