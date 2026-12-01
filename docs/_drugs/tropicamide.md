---
layout: default
title: Tropicamide
parent: Model Prediction Only (L5)
nav_order: 1269
evidence_level: L5
indication_count: 3
monitor_inn: "TROPICAMIDE"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome"]
last_modified_at: 2026-11-24
description: "Tropicamide: predicted new indication Cauda equina syndrome (evidence level L5). In the US: 17 FDA applications (7 active)"
---

# Tropicamide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Tropicamide: Cauda equina syndrome
{: .text-alpha }

## One-Sentence Summary

Tropicamide is a short-acting topical antimuscarinic eye drop, originally used for cycloplegia and pupil dilation during eye examinations.
The TxGNN model predicts it may be effective for **Cauda Equina Syndrome**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 17) |
| Number of FDA Applications | 17 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for tropicamide: "This anticholinergic preparation blocks the responses of the sphincter muscle of the iris and the ciliary muscle to cholinergic stimulation, dilating the pupil (mydriasis). The stronger preparation (1%) also paralyzes accommodation." ([DailyMed: Mydriacyl (tropicamide) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4f4a2e-eb00-4c65-b3fa-baf5738d468d), label version 2023-02-15; accessed 2026-11-19.) Based on known information, tropicamide is a topical antimuscarinic (anticholinergic) agent. Pharmacology data show it binds muscarinic receptors M2, M3, M4 and M5, and it is used as a short-acting mydriatic for examining the lens, vitreous humor and retina.

The possible link to cauda equina syndrome is indirect. Antimuscarinic drugs can suppress detrusor overactivity, so a drug of this class could in theory help with bladder dysfunction secondary to cauda equina syndrome. However, cauda equina syndrome is mainly a surgical emergency treated by decompression. Any drug role would be limited to symptomatic bladder management, not treatment of the underlying nerve root compression.

There are also practical limits. Tropicamide is formulated only as an ophthalmic solution with minimal systemic exposure, so reaching meaningful levels in the bladder at topical doses is unlikely. The very high model score (0.9953) is a computational prediction only.

Two other predictions from the same model show the same pattern, both with no trials or literature and both rated Hold:
- **Obsolete neurogenic bladder** (score 0.9913): the class rationale is coherent (antimuscarinics such as oxybutynin are established), but tropicamide has low systemic absorption and a short duration of action, and the disease term is obsolete in the ontology.
- **Irritable bowel syndrome** (score 0.9912): antispasmodic antimuscarinics such as dicyclomine are used, but tropicamide has no oral formulation, negligible gut exposure, and better-characterized alternatives exist.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040064 | TROPICAMIDE | BAUSCH AND LOMB | Solution/drops; ophthalmic | Valid |
| ANDA040067 | TROPICAMIDE | BAUSCH AND LOMB | Solution/drops; ophthalmic | Valid |
| ANDA040314 | TROPICACYL | EPIC PHARMA LLC | Solution/drops; ophthalmic | Valid |
| ANDA040315 | TROPICACYL | RISING | Solution/drops; ophthalmic | Valid |
| ANDA084305 | MYDRIACYL | SANDOZ | Solution/drops; ophthalmic | Valid |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Approved indication text is not available for these authorizations.

## Safety Considerations

- **Disease associations flagged in the knowledge graph (contraindication edges, not label text):** hypertension and hypertensive disorder, open-angle glaucoma, angle-closure (closed-angle) glaucoma, ocular hypertension, diabetes mellitus, diabetic ketoacidosis, sudden cardiac arrest, heart conduction disease, hyperthyroidism, Graves disease, thyrotoxicosis, myocardial ischemia, and coronary artery disease.
- **Drug Interactions:** 14 records were found. Ten are drug-drug interactions with no severity level assigned: atropine, potassium chloride, vancomycin, simvastatin, prednisolone, famotidine, warfarin, lidocaine, fluconazole, and brimonidine. Atropine is the most pharmacologically plausible (additive antimuscarinic effects). The remaining four records are muscarinic receptor targets (M2, M3, M4, M5), which are binding targets rather than interactions.

Package insert warnings and contraindications were not available, so please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no clinical trials or publications. Tropicamide is a topical ophthalmic drug with minimal systemic exposure, so reaching bladder, gut or nerve targets is implausible. In addition, the disease would be treated surgically, with any drug role limited to symptoms.

<!-- review:begin us-lic-20261106-tropicamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In addition, the drug is marketed in the US (5 of 5 licenses valid), and the disease would be treated surgically, with any drug role limited to symptoms." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tropicamide-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data (MOA)
- Evidence that a systemically active formulation could reach relevant tissues safely
- Preclinical or clinical data for any of the predicted indications
- A review of whether existing antimuscarinics already cover the bladder-symptom use, which would make tropicamide redundant

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "(5 of 5 licenses valid)" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mydriacyl (tropicamide) prescribing information, Alcon Laboratories, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d4f4a2e-eb00-4c65-b3fa-baf5738d468d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

