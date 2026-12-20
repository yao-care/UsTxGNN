---
layout: default
title: Methenamine Mandelate
parent: Model Prediction Only (L5)
nav_order: 1034
evidence_level: L5
indication_count: 4
drugbank_id: DB06799
monitor_inn: "Methenamine"
predicted_indications: ["gonococcal urethritis", "Ureaplasma urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis"]
last_modified_at: 2026-12-20
description: "Methenamine Mandelate: predicted new indication Gonococcal urethritis (evidence level L5). In the US: no FDA-approved application; 9 OTC monograph/unapproved NDC listings"
---

# Methenamine Mandelate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Methenamine Mandelate: Gonococcal urethritis
{: .text-alpha }

## One-Sentence Summary

Methenamine mandelate is a urinary antiseptic that releases formaldehyde in acidic urine.
The TxGNN model predicts it may be effective for **gonococcal urethritis**, but **no clinical trials and no publications** currently support this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gonococcal urethritis |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 9) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of methenamine mandelate as: DNA inhibitor ([ChEMBL CHEMBL1201104 (methenamine hippurate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201104), CC BY-SA 3.0; accessed 2026-12-20.) Based on general pharmacology, methenamine mandelate breaks down in acidic urine (pH below 6) to release formaldehyde, and mandelic acid adds weak antibacterial activity. This gives a plausible but weak link to infections of the urethra.

The link does not hold up well on closer inspection. The drug acts only within the urinary tract and reaches low tissue levels. Gonococcal urethritis is a mucosal and tissue infection caused by *Neisseria gonorrhoeae* and needs systemic antibiotics. The prediction is therefore not supported by the drug's pharmacology.

Other diseases predicted by the model (Ureaplasma urethritis, uterine inflammatory disease, xanthogranulomatous pyelonephritis) share the same weaknesses and are not assessed further here.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for gonococcal urethritis. The model's other predicted diseases returned only two papers (a pathology report on actinomycotic endometritis and a pathology review of kidney disease in nephrectomy specimens). Neither studied methenamine, and neither addresses the main prediction.

## US Market Information

Methenamine mandelate is listed in the United States with 9 products, in oral tablet, oral film-coated tablet and solution forms. No individual licence records are available in the data compiled for this report.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 42799-105 | Methenamine Mandelate | Edenbridge Pharmaceuticals LLC. | Tablet | NDC listing, no FDA application (unapproved drug other) |
| NDC 42799-106 | Methenamine Mandelate | Edenbridge Pharmaceuticals LLC. | Tablet | NDC listing, no FDA application (unapproved drug other) |
| NDC 62135-200 | Methenamine Mandelate | Chartwell RX, LLC | Tablet, film coated | NDC listing, no FDA application (unapproved drug other) |
| NDC 62135-201 | Methenamine Mandelate | Chartwell RX, LLC | Tablet, film coated | NDC listing, no FDA application (unapproved drug other) |
| NDC 69367-436 | Methenamine Mandelate | Westminster Pharmaceuticals, LLC | Tablet, film coated | NDC listing, no FDA application (unapproved drug other) |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No warnings, contraindications or drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or literature (evidence level L5). The drug's urinary-only action, low tissue penetration and the need for systemic antibiotics in gonococcal infection make the prediction pharmacologically unconvincing.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Any direct clinical or preclinical evidence of activity against *Neisseria gonorrhoeae* at the urethral site

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201104 (methenamine hippurate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201104) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

