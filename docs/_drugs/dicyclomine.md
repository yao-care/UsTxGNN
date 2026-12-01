---
layout: default
title: Dicyclomine
parent: Model Prediction Only (L5)
nav_order: 603
evidence_level: L5
indication_count: 2
monitor_inn: "DICYCLOMINE"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)"]
last_modified_at: 2026-11-24
description: "Dicyclomine: predicted new indication Cauda equina syndrome (evidence level L5). In the US: 46 FDA applications (31 active)"
---

# Dicyclomine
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

## Dicyclomine: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Dicyclomine is an antispasmodic/anticholinergic drug, originally used for irritable bowel syndrome and related conditions.
The TxGNN model predicts it may be effective for **cauda equina syndrome**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9966 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 31 of 46) |
| Number of FDA Applications | 46 (active: 31) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for dicyclomine: "Dicyclomine relieves smooth muscle spasm of the gastrointestinal tract. Animal studies indicate that this action is achieved via a dual mechanism: a specific anticholinergic effect (antimuscarinic) at the acetylcholine-receptor sites with approximately 1/8 the milligram potency of atropine ( in vitro, guinea pig ileum); and a direct effect upon smooth muscle (musculotropic) as evidenced by dicyclomine’s antagonism of bradykinin- and histamine-induced spasms of the isolated guinea pig ileum." ([DailyMed: dicyclomine hydrochloride prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e20a1ccf-2f3a-4872-811e-d93fb56b8e83), label version 2026-11-13; accessed 2026-11-19.) Based on known information, dicyclomine is an antimuscarinic and smooth-muscle relaxant. Its use in irritable bowel syndrome is based on reducing gut spasm, and mechanistically it may be applicable to bladder and bowel dysfunction.

A plausible link is symptomatic control of detrusor overactivity and spasm that can accompany cauda equina syndrome. However, the drug would not treat the underlying cause, which is compression of the lumbosacral nerve roots and requires urgent surgical decompression.

There is also a safety concern. Anticholinergics can worsen urinary retention, which is common in cauda equina syndrome with an areflexic bladder. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

A second prediction, **neurogenic bladder** (an obsolete ontology term, score 0.9950), is mechanistically more conventional, since antimuscarinics such as oxybutynin are used for detrusor overactivity. It also has no trials or literature, and the term would need to be mapped to current terminology (e.g., neurogenic detrusor overactivity).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). Approved indication text was not available. The main ones are:

<!-- review:begin us-lic-20261106-dicyclomine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 13 valid licenses. Approved indication text was not available for these entries." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dicyclomine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040161 | DICYCLOMINE HYDROCHLORIDE | HIKMA | Tablet; oral | Valid |
| ANDA040169 | DICYCLOMINE HYDROCHLORIDE | PH HEALTH | Syrup; oral | Valid |
| ANDA040204 | DICYCLOMINE HYDROCHLORIDE | HIKMA | Capsule; oral | Valid |
| ANDA040230 | DICYCLOMINE HYDROCHLORIDE | LANNETT | Tablet; oral | Valid |
| ANDA040317 | DICYCLOMINE HYDROCHLORIDE | AUROBINDO PHARMA USA | Tablet; oral | Valid |

Showing 5 of 46 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-level contraindications (from the knowledge graph, not label text):** hypertension, liver failure and liver disease, hepatic encephalopathy, gastric ulcer, kidney disease, gallbladder disease, benign prostatic hyperplasia, angle-closure glaucoma, coronary artery disease, sleep apnea syndromes, porphyria, anxiety and related neurotic disorders, substance abuse/dependence, and blood disorders (thrombocytopenia, neutropenia, agranulocytosis, anemia).
- **Drug Interactions:** 100 interactions were identified. Most of those listed are Moderate, including:
  - Opioids: fentanyl, alfentanil, codeine, dihydrocodeine, tramadol
  - Other anticholinergics and antihistamines: hyoscyamine, aclidinium, chlorpheniramine, acrivastine, phenyltoloxamine, amitriptyline
  - Others: botulinum toxin type A, loperamide, galantamine, amantadine, acebutolol, ethanol

  Acetaminophen and hydrochlorothiazide are Minor.
- **Relevance to the predicted indication:** anticholinergic burden and urinary retention risk need specific evaluation.

Please refer to the package insert for label warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no clinical trials or literature (Evidence Level L5). The drug would only address symptoms, not the cause of cauda equina syndrome, and its anticholinergic effect may worsen urinary retention.

<!-- review:begin us-lic-20261106-dicyclomine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug would only address symptoms, not the cause of cauda equina syndrome, and its anticholinergic effect may worsen urinary retention. The drug is marketed in the US, with 13 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-dicyclomine-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications
- Mechanism of action data
- A literature and trial search, including for neurogenic detrusor overactivity as the better-supported alternative
- Assessment of urinary retention risk and anticholinergic burden in the target population
- Clarification of current US availability and route compatibility

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 13 valid licenses for these entries" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dicyclomine hydrochloride prescribing information, Slate Run Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e20a1ccf-2f3a-4872-811e-d93fb56b8e83) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

