---
layout: default
title: Siponimod
parent: Model Prediction Only (L5)
nav_order: 1165
evidence_level: L5
indication_count: 7
monitor_inn: "SIPONIMOD"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "kyphoscoliotic heart disease", "migraine with brainstem aura", "Prinzmetal angina", "rheumatoid arthritis", "atrophoderma vermiculata"]
last_modified_at: 2026-12-23
description: "Siponimod: predicted new indication Pulmonary hypertension (evidence level L5). Approved use: Not available in the compiled data"
---

# Siponimod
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

## Siponimod: From an Unspecified Original Indication to Pulmonary Hypertension
{: .text-alpha }

## One-Sentence Summary

Siponimod is an oral sphingosine-1-phosphate (S1P) receptor modulator. The data compiled for this report do not list an original indication.
The TxGNN model predicts it may be effective for **pulmonary hypertension**, but this is a model prediction only, with **0 clinical trials** and **0 publications** supporting this specific indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data (the approved indication text on the US license is empty) |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9968 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 4) |
| Number of FDA Applications | 4 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Siponimod is an S1P1/S1P5 receptor modulator. S1P signalling is involved in lymphocyte trafficking, pulmonary vascular remodelling and endothelial barrier function, so a link to pulmonary vascular disease is biologically conceivable.

The direction of effect is uncertain, however. S1P receptor modulation has also been associated with bradycardia and vasoconstriction, which could worsen rather than improve pulmonary vascular conditions. According to the Mechanism of Action section of the FDA-approved prescribing information for siponimod: "Siponimod is an S1P receptor modulator. Siponimod binds with high affinity to S1P receptors 1 and 5. Siponimod blocks the capacity of lymphocytes to egress from lymph nodes, reducing the number of lymphocytes in peripheral blood." ([DailyMed: Mayzent (siponimod) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=44492772-5aed-4627-bd85-e8e89f308bb3), label version 2026-06-30; accessed 2026-11-19.) No trials or literature were found for this indication. The prediction therefore rests only on the model score.

The other predicted indications are weaker or less coherent:

- **Migraine disorder and migraine with brainstem aura (ranks 2 and 4):** The literature hits are a generic neurology review series and a case report in which migraine remitted in a patient with multiple sclerosis (MS) after starting interferon β1a. None tests siponimod as a migraine treatment. The scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
- **Rheumatoid arthritis (rank 7):** This has the most plausible indirect support (L4). S1P modulation limits lymphocyte egress from lymphoid organs, and a review covers S1P signalling in immune-mediated diseases beyond MS. No RA-specific siponimod trial was found.
- **Kyphoscoliotic heart disease, Prinzmetal angina, atrophoderma vermiculata (ranks 3, 6, 8):** No plausible mechanistic link or evidence was found. For Prinzmetal angina, the cardiac liabilities of S1P modulators suggest a safety concern more than a benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered for pulmonary hypertension.

## Literature Evidence

Currently no related literature available for pulmonary hypertension.

For context, the literature found for other predicted indications (not for the lead indication) is limited to reviews and one case report:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33983615](https://pubmed.ncbi.nlm.nih.gov/33983615/) | 2021 | Review | Drugs | Reviews S1P signalling in immune-mediated diseases beyond MS (relevant to rheumatoid arthritis) |
| [29500302](https://pubmed.ncbi.nlm.nih.gov/29500302/) | 2019 | Review | Cold Spring Harb Perspect Med | Overview of oral MS therapies; only indirectly relevant |
| [35382764](https://pubmed.ncbi.nlm.nih.gov/35382764/) | 2022 | Case report | BMC Anesthesiology | Migraine remission in an MS patient after starting interferon β1a; not a test of siponimod for migraine |
| [30629375](https://pubmed.ncbi.nlm.nih.gov/30629375/) | 2019 | Review | Rev Med Suisse | Annual neurology update; notes siponimod reduces disability progression in secondary progressive MS |
| [28703543](https://pubmed.ncbi.nlm.nih.gov/28703543/) | 2017 | Review | Rev Med Suisse | Annual neurology update; no siponimod-specific evidence for migraine |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA218228 | SIPONIMOD | CIPLA | Tablet; oral | Discontinued in Drugs@FDA |
| NDA209884 | MAYZENT | NOVARTIS | Tablet; oral | Valid |
| ANDA218444 | SIPONIMOD | RICONPHARMA LLC | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA218459 | SIPONIMOD | AUROBINDO PHARMA LTD | Tablet; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

**Drug Interactions:** The compiled data list 100 interactions in total; the first 20 are shown here. Many are rated Major, including:

- Famotidine, ranitidine, cimetidine
- Corticosteroids (hydrocortisone, triamcinolone, dexamethasone, betamethasone, budesonide)
- Aprepitant
- Clarithromycin
- Dolasetron, palonosetron
- Oxandrolone
- Levofloxacin

Moderate interactions include loperamide, bisacodyl, picosulfuric acid, polyethylene glycol with electrolytes, sodium sulfate and naltrexone.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pulmonary hypertension prediction has a high model score but no trials, no literature and an uncertain direction of effect. The evidence level is L5. Warnings and contraindications have not been reviewed.

<!-- review:begin us-lic-20261106-siponimod-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US license is cancelled, and warnings and contraindications have not been reviewed." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-siponimod-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A mechanistic and safety assessment of S1P modulation in pulmonary vascular disease, including cardiac effects such as bradycardia and AV conduction
- A targeted literature and trial search for pulmonary hypertension
- Consideration of rheumatoid arthritis (L4, indirect immunological support) as a better-supported research question

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The US license is cancelled, and w" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the compiled data, and n" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mayzent (siponimod) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=44492772-5aed-4627-bd85-e8e89f308bb3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

