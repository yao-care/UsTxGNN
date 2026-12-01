---
layout: default
title: Liothyronine
parent: Model Prediction Only (L5)
nav_order: 863
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "LIOTHYRONINE"
predicted_indications: ["renal hypodysplasia/aplasia", "bilateral renal agenesis", "Carney complex", "peripheral dysostosis", "Potter sequence", "acrodysostosis with or without hormone resistance", "myxoma", "angiomyxoma", "hypotrichosis simplex of the scalp"]
description: "Liothyronine: predicted new indication Renal hypodysplasia/aplasia (evidence level L5). In the US: 12 FDA applications (8 active), plus 53 OTC monograph/unapproved NDC listings"
---

# Liothyronine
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

## Liothyronine: Renal hypodysplasia/aplasia
{: .text-alpha }

## One-Sentence Summary

Liothyronine is a synthetic form of the thyroid hormone T3, originally used to treat hypothyroidism and other thyroid conditions such as goiter and thyroid cancer.
The TxGNN model (deep learning) predicts it may be effective for **renal hypodysplasia/aplasia**, but the prediction rests only on the model score, with **0 clinical trials** and **0 publications** supporting it.
No plausible mechanism links thyroid hormone replacement to this congenital kidney malformation.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Renal hypodysplasia/aplasia |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 8 of 12; OTC monograph / unapproved listings: 53) |
| Number of FDA Applications | 12 (active: 8) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for liothyronine: "Thyroid hormones exert their physiologic actions through control of DNA transcription and protein synthesis. Triiodothyronine (T3) and L-thyroxine (T4) diffuse into the cell nucleus and bind to thyroid receptor proteins attached to DNA." ([DailyMed: Cytomel (liothyronine sodium) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51452b31-ff68-4e0c-b982-c15502ebf1d3), label version 2026-05-18; accessed 2026-11-19.) Based on known information, liothyronine is the active form of thyroid hormone (T3). Its efficacy in hypothyroidism is well established, since it replaces the missing hormone. Its mechanistic applicability to renal hypodysplasia/aplasia is not supported.

Renal hypodysplasia/aplasia is a developmental malformation in which the kidneys form incompletely or not at all. Hormone replacement cannot restore missing or malformed organs. The very high TxGNN score (0.9995) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions show the same pattern. Bilateral renal agenesis, Potter sequence, myxoma, and angiomyxoma likely reflect similarities the model learned between related diseases or names. Acrodysostosis has an indirect link through hormone resistance and associated hypothyroidism, and it is the only prediction with a modest body of literature (graded L4, "Research Question"). That literature is mostly generic thyroid hormone research, and none of it appears to study acrodysostosis directly.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076923 | LIOTHYRONINE SODIUM | XGEN PHARMS | Injectable; injection | Valid |
| ANDA090097 | LIOTHYRONINE SODIUM | DR REDDYS LABS SA | Tablet; oral | Valid |
| ANDA091382 | LIOTHYRONINE SODIUM | SUN PHARM | Tablet; oral | Valid |
| ANDA200295 | LIOTHYRONINE SODIUM | SIGMAPHARM LABS LLC | Tablet; oral | Valid |
| ANDA211510 | LIOTHYRONINE SODIUM | TEVA PHARMS USA | Tablet; oral | Valid |

Showing 5 of 65 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Approved indication text is not available for these authorizations.

---

## Safety Considerations

- **Disease contraindications (from the knowledge graph, not label text):**
  - Hypertension and hypertensive disorders
  - Pituitary hormone deficiency conditions, including hypopituitarism, growth hormone deficiency, hypogonadotropic hypogonadism, Kallmann syndrome, and Sheehan syndrome
  - Osteoporosis and postmenopausal osteoporosis
  - Diabetes mellitus and diabetic ketoacidosis
  - Coronary artery disease and myocardial infarction
  - Thymus gland disease
- **Drug Interactions:** 100 interactions were found, and all 20 listed are Moderate severity.
  - Antidiabetic agents: acarbose, alogliptin, albiglutide, dulaglutide, linagliptin, metformin, pioglitazone, chlorpropamide, and the SGLT2 inhibitors canagliflozin, dapagliflozin, and empagliflozin
  - Acid suppressants: omeprazole, rabeprazole, and dexlansoprazole
  - Sympathomimetics: epinephrine, isometheptene, and diethylpropion
  - Minerals and antacids: calcium phosphate, calcium acetate, and magnesium oxide

Label warnings and contraindications were not available. Please refer to the package insert for complete safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no clinical trials and no literature, and no credible biological mechanism for thyroid hormone replacement to correct a congenital kidney malformation.

<!-- review:begin us-lic-20261106-liothyronine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is currently marketed in the US, with 5 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-liothyronine-1 -->

**To proceed, the following is needed:**
- A plausible mechanistic rationale, which requires the drug's mechanism of action data
- Preclinical or clinical evidence specific to renal hypodysplasia/aplasia
- Package insert warnings and contraindications to complete the safety review
- If a repurposing direction is pursued, a better-supported alternative such as acrodysostosis with hormone resistance, which would need direct studies

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 5 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cytomel (liothyronine sodium) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51452b31-ff68-4e0c-b982-c15502ebf1d3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

