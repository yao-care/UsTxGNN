---
layout: default
title: Zinc Chloride
parent: Model Prediction Only (L5)
nav_order: 1306
evidence_level: L5
indication_count: 3
monitor_inn: "ZINC CHLORIDE"
predicted_indications: ["severe nonproliferative diabetic retinopathy", "Sjogren syndrome", "dry eye syndrome"]
last_modified_at: 2026-11-24
description: "Zinc Chloride: predicted new indication Severe nonproliferative diabetic retinopathy (evidence level L5). Approved use: Not available in the compiled data"
---

# Zinc Chloride
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Zinc Chloride: From an Unspecified Original Indication to Severe Nonproliferative Diabetic Retinopathy
{: .text-alpha }

## One-Sentence Summary

Zinc chloride is an essential trace-element compound that has been marketed in the US as injectable and other forms, but the data compiled for this report do not list a specific approved indication.
The TxGNN model predicts it may be effective for **severe nonproliferative diabetic retinopathy**, followed by Sjogren syndrome and dry eye syndrome.
Currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction is based on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data |
| Predicted New Indication | Severe nonproliferative diabetic retinopathy |
| TxGNN Prediction Score | 0.9934 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 4; OTC monograph / unapproved listings: 52) |
| Number of FDA Applications | 4 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for zinc chloride: "Zinc is an essential trace element. Zinc functions as a cofactor of various enzymes including DNA polymerases, RNA polymerases, alcohol dehydrogenase, and alkaline phosphatases. Zinc is a coordinator of protein structural folding, such as folding of “Zinc finger” motif that interacts with a variety of proteins, lipids, and nucleic acids." ([DailyMed: zinc sulfate prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49698d00-f44b-4b1f-ae34-6b9067911757), label version 2026-03-04; accessed 2026-11-19.) Zinc chloride is a zinc salt, and zinc is an essential cofactor for many enzymes, including the antioxidant enzyme Cu/Zn superoxide dismutase. The compiled data do not record a specific original indication.

Oxidative stress and inflammation contribute to diabetic retinopathy, so a link through zinc's antioxidant and anti-inflammatory roles is plausible but unverified. The high TxGNN score (0.9934) is a computational prediction only. The route of administration and formulation for this use are undefined, and retinal delivery has not been established.

Two other predictions were also generated, both also at L5 with a Hold recommendation:
- **Sjogren syndrome** (score 0.9918): Zinc is involved in immune regulation and epithelial integrity, but the link is speculative. A systemic autoimmune disease would need a much stronger evidence base than a supplemental or topical use.
- **Dry eye syndrome** (score 0.9918): Zinc plays a role in ocular surface epithelial health, wound healing, and antioxidant processes. However, zinc chloride is an irritant at higher concentrations, so ocular tolerability would need to be established first.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). The data compiled for this report do not include approved indication text.

<!-- review:begin us-lic-20261106-zinc_chloride-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with five valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-zinc_chloride-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA212007 | ZINC CHLORIDE | EXELA PHARMA | Injectable; injection | Valid |
| ANDA216152 | ZINC CHLORIDE | SOMERSET | Injectable; injection | Valid |
| ANDA217625 | ZINC CHLORIDE | STIRA | Injectable; injection | Valid |
| NDA018959 | ZINC CHLORIDE IN PLASTIC CONTAINER | HOSPIRA | Injectable; injection | Valid |
| NDC 37662-4087 | Zincum Muriaticum | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 56 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level cautions from the knowledge graph** (derived from drug-disease contraindication links in the TxGNN knowledge graph, not from label text): methemoglobinemia, sulfhemoglobinemia, G6PD deficiency, glycogen storage disease, cystinuria, galactosemia, pyruvate dehydrogenase E3 deficiency, methemoglobinemia due to deficiency of methemoglobin reductase, Wilson disease, iron metabolism disease, and hereditary hemochromatosis.
- **Drug Interactions**: 76 interactions were recorded. Those listed in the data are mostly minor, such as corticosteroids (hydrocortisone, prednisone, dexamethasone, budesonide and others) and immunosuppressants or biologics (abatacept, adalimumab, azathioprine, baricitinib and others). Moderate interactions were found with **tetracycline**, **minocycline**, and **levofloxacin**, which is consistent with zinc reducing the absorption of these antibiotics when taken together.
- For ocular use, zinc chloride is a known irritant at higher concentrations, so tolerability needs to be established.

Please also refer to the package insert for full safety information, since label warnings and contraindications were not available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials or literature (evidence level L5). The mechanism of action is undocumented, and the route and formulation for retinal or ocular use are undefined.

<!-- review:begin us-lic-20261106-zinc_chloride-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with five valid licenses, the mechanism of action is undocumented, and the route and formulation for retinal or ocular use are undefined." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-zinc_chloride-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data, for example from DrugBank
- A literature and trial search for zinc in diabetic retinopathy, Sjogren syndrome, and dry eye
- A defined route, formulation, and delivery approach, with ocular tolerability data
- Clarification of the original approved indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with five valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with five valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: zinc sulfate prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49698d00-f44b-4b1f-ae34-6b9067911757) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

