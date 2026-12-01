---
layout: default
title: Dipyridamole
parent: Model Prediction Only (L5)
nav_order: 613
evidence_level: L5
indication_count: 6
monitor_inn: "DIPYRIDAMOLE"
predicted_indications: ["sick sinus syndrome 2, autosomal dominant", "sarcoglycanopathy", "Wildervanck syndrome", "macrocephaly, dysmorphic facies, and psychomotor retardation", "cavernous sinus thrombosis", "lateral sinus thrombosis"]
last_modified_at: 2026-11-24
description: "Dipyridamole: predicted new indication Sick sinus syndrome 2, autosomal dominant (evidence level L5). In the US: 38 FDA applications (17 active)"
---

# Dipyridamole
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

## Dipyridamole: Sick sinus syndrome 2, autosomal dominant
{: .text-alpha }

## One-Sentence Summary

Dipyridamole is an antiplatelet and vasodilating drug that has been marketed in the United States in several formulations (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **sick sinus syndrome 2, autosomal dominant**, with a score of 0.9989.
There are currently **no clinical trials and no publications** supporting this direction, so the prediction rests on computation alone.

<!-- review:begin us-lic-20261201m-dipyridamole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Dipyridamole is an antiplatelet and vasodilating drug that is currently marketed in the United States in several formulations." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-dipyridamole-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Sick sinus syndrome 2, autosomal dominant |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 38) |
| Number of FDA Applications | 38 (active: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for dipyridamole: "Dipyridamole inhibits the uptake of adenosine into platelets, endothelial cells and erythrocytes in vitro and in vivo; the inhibition occurs in a dose-dependent manner at therapeutic concentrations (0.5 to 1.9 mcg/mL). This inhibition results in an increase in local concentrations of adenosine which acts on the platelet A 2 -receptor thereby stimulating platelet adenylate cyclase and increasing platelet cyclic-3',5'-adenosine monophosphate (cAMP) levels." ([DailyMed: dipyridamole prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=226099e2-70bb-4b9b-bb52-c20fbca2aec5), label version 2026-04-29; accessed 2026-11-19.) Dipyridamole is generally known as an antiplatelet agent that increases adenosine availability, which in turn affects vascular tone and platelet function.

Adenosine-mediated effects on sinoatrial node function could theoretically be relevant to a disorder of the heart's pacemaker. However, such effects might worsen slow heart rhythms rather than help them. No clinical or literature evidence was provided to resolve this question, so the high score should be treated as a computational signal only, not as a credible therapeutic lead.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The data compiled for this report lists at least 8 licences, and this list may be partial.

<!-- review:begin us-lic-20261105-dipyridamole-1 -->

> **Review correction (2026-11-05)**: Originally stated: "The data compiled for this report lists at least 8 licences, and this list may be partial. All 8 listed licences are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-dipyridamole-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040542 | DIPYRIDAMOLE | OXFORD PHARMS | Tablet; oral | Valid |
| ANDA040733 | DIPYRIDAMOLE | RISING | Tablet; oral | Valid |
| ANDA040782 | DIPYRIDAMOLE | IMPAX LABS | Tablet; oral | Valid |
| ANDA040874 | DIPYRIDAMOLE | ZYDUS PHARMS USA INC | Tablet; oral | Valid |
| ANDA074521 | DIPYRIDAMOLE | HIKMA | Injectable; injection | Valid |

Showing 5 of 38 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications are not available in the data compiled for this report; please refer to the package insert for safety information.

**Drug Interactions**: The interaction screen returned 100 entries. The ones listed first include:
- **Moderate**: dexfenfluramine, sibutramine, fenfluramine
- **Severity not classified**: calcitriol, cimetidine, amphotericin B, acetylsalicylic acid, pantoprazole, glimepiride, morphine, metformin, omeprazole

Relationships recorded between dipyridamole and conditions such as kidney disease, liver disease, thrombocytopenia, peptic ulcer disease, hypotensive disorder, hemophilia, and recent myocardial infarction are not label text and should be verified against the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no supporting clinical trials or publications, and no clear mechanistic link. Adenosine-related effects on the sinoatrial node could even be unfavourable in a pacemaker disorder.

**To proceed, the following is needed:**
- Package insert warnings and contraindications
- Detailed mechanism of action data
- Preclinical or clinical evidence that directly studies this condition
- An assessment of whether adenosine-mediated effects would help or harm sinus node function

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 8 listed licences are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dipyridamole prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=226099e2-70bb-4b9b-bb52-c20fbca2aec5) |
| 2026-12-01 | “Dipyridamole is an antiplatelet and vasodilating drug that is currentl…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

