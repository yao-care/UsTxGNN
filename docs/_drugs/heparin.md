---
layout: default
title: Heparin
parent: Model Prediction Only (L5)
nav_order: 769
evidence_level: L5
indication_count: 2
monitor_inn: "HEPARIN"
predicted_indications: ["thrombophilia due to protein C deficiency, autosomal recessive", "primary release disorder of platelets"]
last_modified_at: 2026-11-24
description: "Heparin: predicted new indication Thrombophilia due to protein C deficiency, autosomal recessive (evidence level L5). In the US: 89 FDA applications (33 active)"
---

# Heparin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Heparin: Thrombophilia due to protein C deficiency, autosomal recessive
{: .text-alpha }

## One-Sentence Summary

Heparin is an injectable anticoagulant, originally used for pulmonary embolism, disseminated intravascular coagulation, and purpura fulminans.
The TxGNN model predicts it may be effective for **thrombophilia due to protein C deficiency (autosomal recessive)**,
but **no clinical trials and no publications** currently support this prediction, so it rests on computational prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Thrombophilia due to protein C deficiency, autosomal recessive |
| TxGNN Prediction Score | 0.9929 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 33 of 89) |
| Number of FDA Applications | 89 (active: 33) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for heparin: "Heparin interacts with the naturally occurring plasma protein, antithrombin III, to induce a conformational change, which markedly enhances the serine protease activity of antithrombin III, thereby inhibiting the activated coagulation factors involved in the closing sequence, particularly Xa and IIa. Small amounts of heparin inhibit Factor Xa, and larger amounts inhibit thrombin (Factor IIa)." ([DailyMed: Heparin Sodium And Dextrose (heparin sodium) prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eede8a0c-5ae6-4166-84b3-12081405f08e), label version 2026-05-25; accessed 2026-11-19.) Based on general pharmacology, heparin potentiates antithrombin-mediated inhibition of thrombin and factor Xa. This could plausibly offset the hypercoagulable state caused by protein C deficiency.

The link to the original indications is biologically coherent. Heparin is already used in purpura fulminans, a severe manifestation of homozygous protein C deficiency, so the predicted indication is closely related to an existing use.

However, there are no clinical trials or publications for this specific indication. The high TxGNN score is a computational prediction only. Standard care for severe congenital protein C deficiency relies on protein C concentrate plus anticoagulation, and the available data do not allow an independent assessment of heparin's role.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA088100 | HEPARIN SODIUM | HOSPIRA | Injectable; injection | Valid |
| ANDA089522 | HEPARIN SODIUM PRESERVATIVE FREE | HOSPIRA | Injectable; injection | Valid |
| ANDA090571 | HEPARIN SODIUM | HOSPIRA INC | Injectable; injection | Valid |
| ANDA090808 | HEPARIN SODIUM | SAGENT PHARMS | Injectable; injection | Valid |
| ANDA090809 | HEPARIN SODIUM | SAGENT PHARMS | Injectable; injection | Valid |

Showing 5 of 89 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications (from knowledge-graph drug-disease edges, not label text):** liver failure, hematologic disease, thrombocytopenia, heparin-induced thrombocytopenia, blood coagulation disease, hemophilia, antithrombin III deficiency, Glanzmann thrombasthenia, qualitative platelet defect, intracranial or intracerebral hemorrhage, placental abruption, active peptic ulcer disease, ulcerative colitis, inflammatory bowel disease, biliary tract disease, obstructive jaundice, infective endocarditis, diabetic and hypertensive retinopathy, retinal disease, osteoporosis, and arteriosclerosis obliterans.
- **Drug Interactions:** 100 interactions were identified. Those listed as moderate include acetylsalicylic acid, the sulfonylureas (chlorpropamide, glimepiride, glipizide, glyburide, tolazamide, tolbutamide, acetohexamide), the meglitinides (repaglinide, nateglinide), and the weight-loss agents fenfluramine, dexfenfluramine, and sibutramine. Others (levocarnitine, mannitol, calcitriol, vitamin A, pantoprazole, mesalazine, doxycycline) have unknown severity.

Official label warnings and contraindications were not available in the compiled data. Please refer to the package insert for authoritative safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible and close to heparin's existing use in purpura fulminans. However, there are no trials or publications for this indication, the evidence level is L5, and the label safety review is also incomplete.

<!-- review:begin us-lic-20261106-heparin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Heparin is marketed in the US with 13 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-heparin-1 -->

**To proceed, the following is needed:**
- Download and review the FDA package insert for warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- A targeted literature search on heparin in congenital protein C deficiency and purpura fulminans, compared with protein C concentrate
- Confirmation of the current US market and licensing status

<!-- review:begin us-lic-20261106-heparin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the current US market and licensing status (marketed, 13 valid licenses)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-heparin-2 -->

---

**Note on the second predicted indication (primary release disorder of platelets, score 0.9906):** This is not recommended (Hold, L5). Heparin is an anticoagulant that increases bleeding risk and can cause heparin-induced thrombocytopenia. The 20 associated publications are indirect (cirrhosis coagulation, HIT, cancer-associated VTE) and none evaluates heparin as a treatment for this disorder. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Heparin Sodium And Dextrose (heparin sodium) prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eede8a0c-5ae6-4166-84b3-12081405f08e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

