---
layout: default
title: Bupivacaine
parent: Model Prediction Only (L5)
nav_order: 477
evidence_level: L5
indication_count: 4
monitor_inn: "BUPIVACAINE"
predicted_indications: ["acrodermatitis chronica atrophicans", "neonatal dermatomyositis", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease", "amyopathic dermatomyositis"]
last_modified_at: 2026-12-01
description: "Bupivacaine: predicted new indication acrodermatitis chronica atrophicans (evidence level L5). In the US: 52 FDA applications (34 active), plus 2 OTC monograph/unapproved NDC listings"
---

# Bupivacaine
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

## Bupivacaine: Amide local anesthetic (sodium channel blocker) → acrodermatitis chronica atrophicans
{: .text-alpha }

## One-Sentence Summary

Bupivacaine is an amide local anesthetic that has been marketed in the United States as injectable solutions (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be relevant to **acrodermatitis chronica atrophicans**, but there are **no clinical trials and no publications** in the data compiled for this report that study this disease, so the prediction rests on the model score alone.

<!-- review:begin us-lic-20261201m-bupivacaine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Bupivacaine is an amide local anesthetic that is marketed in the United States as injectable solutions." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-bupivacaine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | acrodermatitis chronica atrophicans |
| TxGNN Prediction Score | 0.9923 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 34 of 52; OTC monograph / unapproved listings: 2) |
| Number of FDA Applications | 52 (active: 34) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for bupivacaine: "Local anesthetics block the generation and the conduction of nerve impulses presumably by increasing the threshold for electrical excitation in the nerve, by slowing the propagation of the nerve impulse, and by reducing the rate of rise of the action potential. In general, the progression of anesthesia is related to the diameter, myelination, and conduction velocity of affected nerve fibers." ([DailyMed: Exparel (bupivacaine) prescribing information, Pacira Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bb5a9e59-0f51-11df-8a39-0800200c9a66), label version 2026-11-09; accessed 2026-11-19.) Bupivacaine is generally known as an amide local anesthetic that blocks voltage-gated sodium channels, which produces local numbness and pain relief.

Acrodermatitis chronica atrophicans is a late skin manifestation of Borrelia infection and is treated with antibiotics. A local anesthetic has no plausible antimicrobial or disease-modifying role, so no mechanistic link is supported by the available data. The high score of 0.9923 is a model output only and likely reflects the drug's dermatitis-related annotation rather than a biological rationale. At most, a local anesthetic could offer symptomatic relief of local pain.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The licence records compiled for this report list single-ingredient injectable products from several manufacturers. They carry no approved-indication text, so no indication summary can be given. Examples include Marcaine (NDA016964, Hospira), Sensorcaine (NDA018304, Henry Schein) and several generic ANDA products.

<!-- review:begin us-lic-20261124b-bupivacaine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The licence records compiled for this report list 13 single-ingredient injectable products (all in the form of injection solution, from several manufacturers), and the list may be partial." Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-bupivacaine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA070552 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA070553 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA070554 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA070583 | BUPIVACAINE HYDROCHLORIDE | HOSPIRA | Injectable; injection | Valid |
| ANDA070584 | BUPIVACAINE HYDROCHLORIDE | HOSPIRA | Injectable; injection | Valid |

Showing 5 of 54 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-related cautions in recorded drug-disease relations (not label text):** relations are recorded with conditions such as hypertension, liver failure and liver disease, kidney disease, epilepsy, COPD, respiratory failure, hypothyroidism, diabetes mellitus, diabetic ketoacidosis, coronary artery disease, myocardial infarction, atrial fibrillation, heart conduction disease, sudden cardiac arrest, hemoglobinopathy, inflammatory bowel disease, angle-closure glaucoma, benign prostatic hyperplasia and substance abuse/dependence. These should be checked against the package insert.
- **Drug Interactions:** 56 interactions were found. Moderate-level ones include aprepitant and liposomal morphine. Others are of unknown severity, including pantoprazole, omeprazole, lansoprazole, vancomycin, atropine, triamcinolone, prednisone, simvastatin, hydrocortisone, potassium chloride, prednisolone, ranitidine, ondansetron, metronidazole, famotidine, naloxone, metoclopramide and dexamethasone.

Package insert warnings and contraindications are not available in the data compiled for this report; please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications and no plausible mechanism, since bupivacaine is a local anesthetic and the disease is an infection-related skin condition treated with antibiotics. Evidence is at level L5 (model prediction only).

**To proceed, the following is needed:**
- Any study directly examining bupivacaine in acrodermatitis chronica atrophicans
- Mechanism of action data and a biologically plausible rationale
- Package insert warnings and contraindications for a safety screen
- Route and formulation compatibility assessment for the intended use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Exparel (bupivacaine) prescribing information, Pacira Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bb5a9e59-0f51-11df-8a39-0800200c9a66) |
| 2026-11-24 | Corrected: "The licence records compiled for this report list 13 single-ingredient injectable products (all in the form of injection" | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “Bupivacaine is an amide local anesthetic that is marketed in the Unite…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

