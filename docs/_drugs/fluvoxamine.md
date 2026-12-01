---
layout: default
title: Fluvoxamine
parent: Model Prediction Only (L5)
nav_order: 732
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "FLUVOXAMINE"
predicted_indications: ["paranoid personality disorder", "schizotypal personality disorder", "histrionic personality disorder (disease)", "schizoid personality disorder", "anxiety disorder", "agoraphobia", "benign paroxysmal torticollis of infancy", "dependent personality disorder", "narcissistic personality disorder"]
description: "Fluvoxamine: predicted new indication Paranoid personality disorder (evidence level L5). In the US: 27 FDA applications (13 active)"
---

# Fluvoxamine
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

## Fluvoxamine: Paranoid personality disorder
{: .text-alpha }

## One-Sentence Summary

Fluvoxamine is an SSRI that has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be useful for **paranoid personality disorder**, but the data compiled for this report contain **no clinical trials** and only **2 publications**. Neither publication tests fluvoxamine in this condition, so the prediction rests on the model alone.

<!-- review:begin us-lic-20261201m-fluvoxamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Fluvoxamine is an SSRI that is already marketed in the United States." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-fluvoxamine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Paranoid personality disorder |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 27) |
| Number of FDA Applications | 27 (active: 13) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fluvoxamine: "The mechanism of action of fluvoxamine maleate in obsessive compulsive disorder is presumed to be linked to its specific serotonin reuptake inhibition in brain neurons. Fluvoxamine has been shown to be a potent inhibitor of the serotonin reuptake transporter in preclinical studies, both in vitro and in vivo." ([DailyMed: fluvoxamine maleate prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9972efbb-46cd-45b7-b71c-35032311b70c), label version 2026-10-26; accessed 2026-11-19.) Fluvoxamine is known as a potent SSRI that also acts as a sigma-1 receptor agonist. These actions are well established in anxiety-spectrum conditions, but no direct mechanistic evidence links them to paranoid personality disorder, so the connection is speculative.

The very high TxGNN score is best read as a model output rather than as evidence about fluvoxamine's biology. The same score of about 1.0000 was assigned to several other personality-disorder predictions. This suggests the score reflects shared features across personality-disorder diagnoses and not anything specific to fluvoxamine.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10929788](https://pubmed.ncbi.nlm.nih.gov/10929788/) | 2000 | Cohort | Comprehensive Psychiatry | Assessed personality disorders and traits in 148 people with body dysmorphic disorder, 26 of whom took part in a fluvoxamine treatment study. It does not test fluvoxamine for paranoid personality disorder. |
| [11686052](https://pubmed.ncbi.nlm.nih.gov/11686052/) | 2001 | Review | L'Encéphale | French-language review of psychiatric complications of alpha-interferon, including personality and mood changes. It does not address fluvoxamine for this condition. |

Neither publication directly studies the predicted disease. The evidence level is therefore L5.

## US Market Information

Fluvoxamine has been marketed in the United States as single-ingredient products (current status: see the Quick Overview and the table under US Market Information). Approved-indication text is not recorded in the local data.

<!-- review:begin us-lic-20261201m-fluvoxamine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Fluvoxamine is marketed in the United States as single-ingredient products, and at least one licence is currently valid." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-fluvoxamine-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075888 | FLUVOXAMINE MALEATE | AIPING PHARM INC | Tablet; oral | Valid |
| ANDA075902 | FLUVOXAMINE MALEATE | APOTEX | Tablet; oral | Valid |
| ANDA091476 | FLUVOXAMINE MALEATE | PH HEALTH | Capsule, extended release; oral | Valid |
| ANDA091482 | FLUVOXAMINE MALEATE | ACTAVIS ELIZABETH | Capsule, extended release; oral | Valid |
| ANDA212182 | FLUVOXAMINE MALEATE | BIONPHARMA | Capsule, extended release; oral | Valid |

Showing 5 of 27 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions:** The interaction screen returned 100 records. Major-level interactions include:
  - alosetron
  - bupropion
  - diethylpropion
  - dolasetron
  
  Many moderate-level interactions were also recorded, for example with rabeprazole, clarithromycin, aspirin, pioglitazone, morphine and several corticosteroids (hydrocortisone, dexamethasone, budesonide, betamethasone, triamcinolone).

For other safety information, including warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no registered trials and no publication that tests fluvoxamine in paranoid personality disorder. There is no mechanistic rationale beyond speculation, so the evidence is too weak to justify further investment now.

**To proceed, the following is needed:**
- Mechanism-of-action data and a plausible biological link to paranoid traits or this disorder
- Clinical or observational studies that directly evaluate fluvoxamine in paranoid personality disorder
- Package-insert warnings and contraindications to support a safety review
- A drug-interaction management plan, given the major-level interactions listed above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fluvoxamine maleate prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9972efbb-46cd-45b7-b71c-35032311b70c) |
| 2026-12-01 | “Fluvoxamine is an SSRI that is already marketed in the United States.” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Fluvoxamine is marketed in the United States as single-ingredient prod…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

