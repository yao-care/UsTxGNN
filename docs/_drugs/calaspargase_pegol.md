---
layout: default
title: Calaspargase Pegol
parent: Model Prediction Only (L5)
nav_order: 485
evidence_level: L5
indication_count: 4
monitor_inn: "CALASPARGASE PEGOL"
predicted_indications: ["insomnia (disease)", "factor 5 excess with spontaneous thrombosis", "heparin cofactor 2 deficiency", "antithrombin deficiency type 2"]
last_modified_at: 2026-11-24
description: "Calaspargase Pegol: predicted new indication Insomnia (disease) (evidence level L5). Approved use: Not listed in the available regulatory data"
---

# Calaspargase Pegol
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

## Calaspargase Pegol: insomnia
{: .text-alpha }

## One-Sentence Summary

Calaspargase pegol is a pegylated asparaginase product (US brand name Asparlas), and the data compiled for this report do not list an approved indication for it.
The TxGNN model predicts it may be effective for **insomnia**, but **no clinical trials** and **no publications** support this prediction, and the biological rationale is weak.

<!-- review:begin us-lic-20261201s-calaspargase_pegol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Calaspargase pegol is a pegylated asparaginase product (marketed in the US as Asparlas), and the data compiled for this report do not list an approved indication for it." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-calaspargase_pegol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the available regulatory data |
| Predicted New Indication | Insomnia (disease) |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for calaspargase pegol: "L-asparaginase is an enzyme that catalyzes the conversion of the amino acid L-asparagine into aspartic acid and ammonia. The pharmacological effect of ASPARLAS is thought to be based on the killing of leukemic cells due to depletion of plasma asparagine." ([DailyMed: Asparlas (calaspargase pegol) prescribing information, Servier Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6585bd0d-bd78-4341-9e87-0f7664821f05), label version 2024-10-08; accessed 2026-11-19.) Based on general pharmacology, calaspargase pegol is a pegylated asparaginase that depletes circulating asparagine and is used in acute lymphoblastic leukemia. The original indication text is missing from the regulatory record, so this description comes from drug-class knowledge rather than the label data.

The prediction for insomnia does not have a credible mechanistic link. The drug has no known action on sleep-wake regulation or on central nervous system targets. Insomnia appears in the literature mainly as an adverse effect of asparaginase-containing regimens, largely because of corticosteroid co-medication. The very high TxGNN score (0.9980) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It has no supporting biological rationale and is likely an artifact.

Three other predictions were also reviewed, and all share the same problem. Each has an L5 evidence level, no trials, and no literature:

| Predicted Disease | TxGNN Score | Assessment |
|------|------|------|
| Factor 5 excess with spontaneous thrombosis | 0.9925 | Wrong direction: asparaginase lowers coagulation and anticoagulant protein synthesis and is associated with thrombosis, so it would be expected to worsen thrombotic risk |
| Heparin cofactor 2 deficiency | 0.9924 | Asparaginase reduces serpin-family anticoagulants, so the effect would mimic or worsen the deficiency |
| Antithrombin deficiency type 2 | 0.9921 | Asparaginase causes acquired antithrombin deficiency, so it would aggravate the condition rather than treat it |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA761102 | ASPARLAS | SERVIER PHARMA LLC | Injectable; intravenous | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Enzyme-based antineoplastic (asparagine-depleting agent), not a conventional DNA-damaging cytotoxic |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions. Based on the known class effects described above, coagulation parameters (antithrombin, fibrinogen) and liver function are relevant |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Package insert warnings and contraindications are not available in the data compiled for this report, so please refer to the package insert for safety information.

- **Class-related coagulation effects**: Asparaginase therapy is associated with reduced synthesis of antithrombin, fibrinogen, and protein C/S, which raises thrombosis risk. This is especially relevant for the predicted coagulation-related indications, where it argues against repurposing.
- **Drug Interactions**: A query found 100 interacting drugs. The 20 reviewed are all rated Moderate. They include antidiabetic agents (acarbose, alogliptin, albiglutide, metformin, pioglitazone, canagliflozin, dapagliflozin, acetohexamide, chlorpropamide), corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), and others such as doxycycline, clarithromycin, clotrimazole, bupropion, acetylsalicylic acid, and chenodeoxycholic acid.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All four predictions rest on model scores alone (L5), with no trials or literature. The insomnia prediction has no plausible mechanism, and the three coagulation-related predictions point in the opposite direction from a therapeutic effect, because the drug is known to worsen these conditions.

<!-- review:begin us-lic-20261031-calaspargase_pegol-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The insomnia prediction has no plausible mechanism, and the three coagulation-related predictions point in the opposite direction from a therapeutic effect, because the drug is known to worsen these conditions. The only US license is cancelled, and the label safety data are missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-calaspargase_pegol-1 -->

**To proceed, the following is needed:**
- Obtain the FDA package insert (warnings, contraindications, and the approved indication)
- Obtain mechanism of action data from DrugBank
- Provide a biological rationale for any proposed new indication before further evaluation

<!-- review:begin us-lic-20261031-calaspargase_pegol-2 -->

> **Review correction (2026-10-31)**: Originally stated: "Provide a biological rationale for any proposed new indication before further evaluation / Confirm the current regulatory and supply status, since the only license is cancelled" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-calaspargase_pegol-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US license is cancelled, and the label safety data are missing" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-10-31 | Removed: "Confirm the current regulatory and supply status, since the only license is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Asparlas (calaspargase pegol) prescribing information, Servier Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6585bd0d-bd78-4341-9e87-0f7664821f05) |
| 2026-12-01 | “marketed in the US as Asparlas” → US brand name Asparlas | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

