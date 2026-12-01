---
layout: default
title: Desmopressin
parent: Model Prediction Only (L5)
nav_order: 586
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "DESMOPRESSIN"
predicted_indications: ["congenital prothrombin deficiency", "inherited thrombophilia", "Glanzmann thrombasthenia", "primary release disorder of platelets", "Scott syndrome", "flood factor deficiency"]
description: "Desmopressin: predicted new indication Congenital prothrombin deficiency (evidence level L5). In the US: 38 FDA applications (19 active)"
---

# Desmopressin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Desmopressin: Congenital prothrombin deficiency
{: .text-alpha }

## One-Sentence Summary

Desmopressin was originally used to treat von Willebrand disease, hemophilia A (mild forms), and nocturnal enuresis.
The TxGNN model predicts it may be effective for **congenital prothrombin deficiency**, but **0 clinical trials** and only **1 publication (a 1993 review)** are available, and the mechanism does not support the prediction.
This top-ranked prediction is most likely a network-proximity artefact, and the evidence is weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Congenital prothrombin deficiency |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 19 of 38) |
| Number of FDA Applications | 38 (active: 19) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for desmopressin: "Desmopressin acetate increases plasma levels of factor VIII activity in patients with hemophilia and von Willebrand's disease Type I. The antidiuretic effects of desmopressin acetate are mediated by stimulation of vasopressin 2 (V2) receptors, thereby increasing water re-absorption in the kidney, and hence reducing urine production. Desmopressin acetate is a replacement hormone for antidiuretic hormone in the treatment of central diabetes insipidus." ([DailyMed: Ddavp (desmopressin acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=651f6fee-a2c7-431b-8d5d-58b156c72244), label version 2022-09-28; accessed 2026-11-19.) Based on known pharmacology, desmopressin is a synthetic vasopressin analogue. It acts through V2 receptor signalling to release von Willebrand factor (VWF) and factor VIII (FVIII) from endothelial stores. This explains its use in von Willebrand disease and mild hemophilia A.

Congenital prothrombin (factor II) deficiency is a different problem. Desmopressin has no known way to raise prothrombin levels. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Prothrombin deficiency is normally managed with prothrombin complex concentrate. The prediction is therefore **not mechanistically supported**.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [7684674](https://pubmed.ncbi.nlm.nih.gov/7684674/) | 1993 | Review | Drugs | Overview of rational treatment options for common inherited bleeding disorders (haemophilia A, von Willebrand disease), with comparison of product safety, efficacy and cost. It does not show desmopressin benefit in prothrombin deficiency. |

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). The records contain no approved indication text.

<!-- review:begin us-lic-20261106-desmopressin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 11 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-desmopressin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074888 | DESMOPRESSIN ACETATE | MEITHEAL | Injectable; injection | Valid |
| ANDA076703 | DESMOPRESSIN ACETATE (NEEDS NO REFRIGERATION) | APOTEX | Spray, metered; nasal | Valid |
| ANDA077414 | DESMOPRESSIN ACETATE | APOTEX | Tablet; oral | Valid |
| ANDA091345 | DESMOPRESSIN ACETATE (NEEDS NO REFRIGERATION) | ZYDUS PHARMS | Spray, metered; nasal | Valid |
| ANDA204695 | DESMOPRESSIN ACETATE | SAGENT PHARMS INC | Injectable; injection | Valid |

Showing 5 of 38 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Dosage forms across all authorizations include oral tablets, solutions and injectables.

## Safety Considerations

- **Contraindications / disease associations (knowledge graph, not label text)**: hypertension, coronary artery disease, impaired renal function, cystic fibrosis, allergic and vasomotor rhinitis, pharyngitis, common cold, respiratory tract infection, von Willebrand disease (certain subtypes), dipsogenic diabetes insipidus, polydipsia, and water intoxication.
- **Drug Interactions** (100 interactions recorded; examples):
  - **Major**: corticosteroids including hydrocortisone, dexamethasone, prednisone, prednisolone, triamcinolone, betamethasone, budesonide and beclomethasone.
  - **Moderate**: epinephrine, loperamide, morphine, opium, chlorpropamide.
  - **Minor**: acetylsalicylic acid.
- **Class-related concerns from the literature**: hyponatremia and, rarely, arterial thrombotic events.

Please also refer to the package insert, as the label warnings could not be retrieved for this report.

## Other Predicted Indications (Context)

Six further predictions were reviewed. None has a clinical trial, and none changes the overall decision.

| Rank | Predicted Indication | Score | Evidence Level | Assessment |
|------|------|------|------|------|
| 2 | Inherited thrombophilia | 0.9944 | L5 | Likely false positive. A pro-hemostatic agent in a prothrombotic state is counter-indicated, and the literature links desmopressin to a thrombotic signal. |
| 3 | Glanzmann thrombasthenia | 0.9930 | L4 | Desmopressin cannot restore the missing αIIbβ3 receptor. It is an adjunct with limited, variable efficacy, and case reports show failures. A research question only. |
| 4 | Primary release disorder of platelets | 0.9926 | L5 | The most plausible of the group. It can shorten bleeding time, supported by small observational studies and a 2023 review, but there are no randomized trials. |
| 6 | Scott syndrome | 0.9916 | L5 | There is no known effect on scramblase function and no direct evidence. |
| 7 | "Flood factor deficiency" | 0.9915 | L5 | The disease name appears to be garbled or mis-mapped. The evidence reflects the existing von Willebrand disease indication. The ontology entry should be checked. |

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, congenital prothrombin deficiency, has no clinical trials, one old general review, and no plausible mechanism.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (blocking gap for safety screening)
- Mechanism-of-action data from DrugBank
- Ontology check of the mis-mapped "flood factor deficiency" entry
- If any indication is pursued, "primary release disorder of platelets" is the most credible candidate and would need a prospective study. The other candidates should be deprioritized.
- Review of why the model ranks mechanistically implausible or harmful indications so highly

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 11 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ddavp (desmopressin acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=651f6fee-a2c7-431b-8d5d-58b156c72244) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

