---
layout: default
title: Fluphenazine
parent: Model Prediction Only (L5)
nav_order: 725
drugbank_id: DB00623
evidence_level: L5
indication_count: 10
monitor_inn: "FLUPHENAZINE"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "syndromic myopia", "myopia X-linked", "hydranencephaly (disease)", "congenital disorder of glycosylation with defective fucosylation", "myopia 26, X-linked, female-limited", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "atypical glycine encephalopathy", "manic bipolar affective disorder"]
last_modified_at: 2026-11-24
description: "Fluphenazine: predicted new indication Retinal dystrophy with or without extraocular anomalies (evidence level L5). In the US: 53 FDA applications (29 active)"
---

# Fluphenazine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Fluphenazine: Retinal dystrophy with or without extraocular anomalies
{: .text-alpha }

## One-Sentence Summary

Fluphenazine is a phenothiazine antipsychotic, originally used to treat schizophrenia and related psychotic disorders.
The TxGNN model predicts it may be effective for **retinal dystrophy with or without extraocular anomalies**,
but **0 clinical trials** and **0 publications** currently support this direction. It is a network-based prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 29 of 53) |
| Number of FDA Applications | 53 (active: 29) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for fluphenazine: "Fluphenazine hydrochloride has activity at all levels of the central nervous system as well as on multiple organ systems. The mechanism whereby its therapeutic action is exerted is unknown." ([DailyMed: Fluphenazine Hydrochoride (fluphenazine hydrochloride) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=91b85b8d-4c10-4395-915e-272b81ef3b12), label version 2026-07-03; accessed 2026-11-19.) Fluphenazine is known as a phenothiazine dopamine D2 receptor antagonist, and its efficacy in schizophrenia and other psychotic disorders is well established.

**The prediction is not mechanistically supported.** No known pathway connects D2 antagonism to inherited retinal dystrophies, which are genetically driven degenerative conditions. The high TxGNN score (0.9999) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological or clinical evidence. Phenothiazines are also associated with retinal toxicity (pigmentary retinopathy) at high doses, which argues against this use.

The related predictions for syndromic myopia, X-linked myopia and several congenital neurological or metabolic disorders show the same pattern: no mechanism and no evidence. Of the ten predictions reviewed, only **manic bipolar affective disorder** (rank 10) is biologically plausible, because D2 antagonism underlies antipsychotic efficacy in mania.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040146 | FLUPHENAZINE HYDROCHLORIDE | PHARM ASSOC | Elixir; oral | Valid |
| ANDA071413 | FLUPHENAZINE DECANOATE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA074531 | FLUPHENAZINE DECANOATE | HIKMA | Injectable; injection | Valid |
| ANDA074725 | FLUPHENAZINE HYDROCHLORIDE | PHARM ASSOC | Concentrate; oral | Valid |
| ANDA075918 | FLUPHENAZINE DECANOATE | MYLAN LABS LTD | Injectable; injection | Valid |

Showing 5 of 53 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Dosage forms across all authorizations: oral tablets (plain and film-coated), injectable solution and oral elixir.

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for label safety information.

- **Contraindications from the knowledge graph (not label text):** The TxGNN knowledge graph links fluphenazine to contraindications in the following groups:
  - Cardiovascular and conduction: long QT syndrome (including familial), torsades de pointes, sudden cardiac arrest, heart conduction disease, myocardial infarction, coronary thrombosis, orthostatic hypotension, postural orthostatic tachycardia syndrome.
  - Blood disorders: neutropenia, agranulocytosis, leukopenia, thrombocytopenia, anemia (including macrocytic), hemoglobinopathy.
  - Neurological: epilepsy, basal ganglia disease, multiple system atrophy, focal hand dystonia, blepharospasm.
  - Other: liver disease, gallbladder disease, hyperglycemia, obesity disorder, benign prostatic hyperplasia, female breast carcinoma, substance abuse/dependence.
- **Drug Interactions:** The query returned 100 interactions in total. The 20 shown include:
  - **Major:** bupropion, morphine.
  - **Moderate:** antidiabetic agents (acarbose, metformin, pioglitazone, alogliptin, albiglutide), corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone), anticholinergics (atropine, hyoscyamine, loperamide), famotidine, epinephrine, amphotericin B and lorcaserin.
  - **Minor:** ascorbic acid.
- **Ocular safety:** Phenothiazines can cause pigmentary retinopathy, which is directly relevant to any retinal indication.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. No clinical trials or literature support it, no mechanism links D2 antagonism to retinal dystrophy, and phenothiazine retinal toxicity argues against the use.

<!-- review:begin us-lic-20261106-fluphenazine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "In the US, 13 authorizations are currently valid and the drug is marketed." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluphenazine-2 -->

**To proceed, the following is needed:**
- Mechanistic evidence, or preclinical data, showing a plausible effect in retinal dystrophy models
- Package insert warnings and contraindications, and detailed MOA data
- An assessment of retinal toxicity risk at therapeutic doses
- Consideration of redirecting effort to **manic bipolar affective disorder** (rank 10). It is the only prediction with a plausible mechanism and literature, namely long-acting injectable antipsychotic reviews. Its evidence is indirect (L4), no trials are registered.

<!-- review:begin us-lic-20261106-fluphenazine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Its evidence is indirect (L4), no trials are registered, and the cancelled US market status limits practical development." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluphenazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "and the cancelled US market status limits practical development" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "13 authorizations are currently valid and" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fluphenazine Hydrochoride (fluphenazine hydrochloride) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=91b85b8d-4c10-4395-915e-272b81ef3b12) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

