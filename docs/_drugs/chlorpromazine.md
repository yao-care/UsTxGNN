---
layout: default
title: Chlorpromazine
parent: Model Prediction Only (L5)
nav_order: 523
evidence_level: L5
indication_count: 9
monitor_inn: "CHLORPROMAZINE"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "congenital disorder of glycosylation with defective fucosylation", "myopia X-linked", "syndromic myopia", "hydranencephaly (disease)", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "myopia 26, X-linked, female-limited", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "atypical glycine encephalopathy"]
last_modified_at: 2026-11-24
description: "Chlorpromazine: predicted new indication retinal dystrophy with or without extraocular anomalies (evidence level L5). In the US: 84 FDA applications (28 active), plus 2 OTC monograph/unapproved NDC listings"
---

# Chlorpromazine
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

## Chlorpromazine: Dopamine D2 receptor–antagonist antipsychotic → retinal dystrophy with or without extraocular anomalies
{: .text-alpha }

## One-Sentence Summary

Chlorpromazine is a phenothiazine antipsychotic that has been marketed in the United States as tablets and injections (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **retinal dystrophy with or without extraocular anomalies**, but the data compiled for this report contain **no clinical trials** and only **1 publication**, a 1967 report of phototoxic adverse reactions, which argues against a therapeutic benefit.

<!-- review:begin us-lic-20261201m-chlorpromazine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Chlorpromazine is a phenothiazine antipsychotic marketed in the United States as tablets and injections." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-chlorpromazine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 28 of 84; OTC monograph / unapproved listings: 2) |
| Number of FDA Applications | 84 (active: 28) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for chlorpromazine: "The precise mechanism whereby the therapeutic effects of chlorpromazine are produced is not known. The principal pharmacological actions are psychotropic. It also exerts sedative and antiemetic activity. Chlorpromazine has actions at all levels of the central nervous system –primarily at subcortical levels – as well as on multiple organ systems." ([DailyMed: chlorpromazine prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bd02d051-2a34-4cd3-a137-b965c0381267), label version 2026-11-10; accessed 2026-11-19.) Chlorpromazine is generally known as a dopamine D2 receptor antagonist, but this report cannot draw a mechanistic link to retinal disease from the available data.

The only publication found (PMID 5336672, 1967) describes phototoxic reactions induced by high doses of chlorpromazine and thioridazine. That is an adverse-effect signal, involving photosensitivity and pigmentary changes, and it points away from use in retinal disease. The high TxGNN score (0.9995) is most likely an artefact of shared nodes in the model's network (for example retinal or pigment-related features) and not evidence of benefit.

No study directly examines chlorpromazine as a treatment for this disease, so the evidence level is L5, a model prediction only.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [5336672](https://pubmed.ncbi.nlm.nih.gov/5336672/) | 1967 | Review / case reports (toxicity) | JAMA | Phototoxic reactions induced by high doses of chlorpromazine and thioridazine; an adverse-effect report, not evidence of therapeutic benefit |

---

## US Market Information

The data compiled for this report list US generic (ANDA) records for single-ingredient chlorpromazine. The list may be partial. Dosage forms include:

<!-- review:begin us-lic-20261124b-chlorpromazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The data compiled for this report list 11 US generic (ANDA) records for single-ingredient chlorpromazine." Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-chlorpromazine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA080365 | CHLORPROMAZINE HYDROCHLORIDE | DR REDDYS | Injectable; injection | Valid |
| ANDA080983 | SONAZINE | SCIEGEN PHARMS | Concentrate; oral | Valid |
| ANDA083329 | CHLORPROMAZINE HYDROCHLORIDE | HIKMA | Injectable; injection | Valid |
| ANDA083386 | CHLORPROMAZINE HYDROCHLORIDE | UPSHER SMITH LABS | Tablet; oral | Valid |
| ANDA084112 | CHLORPROMAZINE HYDROCHLORIDE | UPSHER SMITH LABS | Tablet; oral | Valid |

Showing 5 of 86 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

- Oral: tablets, sugar-coated tablets, film-coated tablets, coated tablets
- Injectable: injection

---

## Cytotoxicity

Chlorpromazine is not an antineoplastic drug, so this section does not apply.

---

## Safety Considerations

- **Drug Interactions**: 100 interactions were recorded. Examples include:
  - **Major**: bupropion, morphine
  - **Moderate**: acarbose, famotidine, epinephrine, hydrocortisone, albiglutide, alogliptin, metformin, pioglitazone, amphotericin B, hyoscyamine, loperamide, atropine, lorcaserin, bisacodyl, glycopyrronium, canagliflozin, chlorpropamide
- **Phototoxicity**: the one retrieved publication reports photosensitivity-type reactions at high doses, which is directly relevant to eye and skin safety.

Please refer to the package insert for the full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is computational only. There are no clinical trials, and the sole publication describes toxicity, not benefit. No plausible mechanism has been identified, so the evidence does not support moving forward.

**To proceed, the following is needed:**
- Mechanism-of-action data and a plausible biological rationale linking chlorpromazine to this retinal dystrophy
- Preclinical evidence (for example retinal cell or animal model studies) showing benefit
- A review of ocular phototoxicity and pigmentary risks, using the package insert warnings and contraindications
- A route and dosage-form assessment for any ocular use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: chlorpromazine prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bd02d051-2a34-4cd3-a137-b965c0381267) |
| 2026-11-24 | Corrected: "The data compiled for this report list 11 US generic (ANDA) records for single-ingredient chlorpromazine." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “Chlorpromazine is a phenothiazine antipsychotic marketed in the United…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

