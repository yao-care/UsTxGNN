---
layout: default
title: Terazosin
parent: Model Prediction Only (L5)
nav_order: 1211
evidence_level: L5
indication_count: 10
monitor_inn: "TERAZOSIN"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "alopecia", "migraine disorder", "migraine with brainstem aura", "Raynaud disease", "Ambras type hypertrichosis universalis congenita", "manic bipolar affective disorder", "kyphoscoliotic heart disease"]
last_modified_at: 2026-11-24
description: "Terazosin: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In the US: 16 FDA applications (5 active)"
---

# Terazosin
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

## Terazosin: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Terazosin is an alpha-1 adrenergic blocker originally used to treat hypertension and benign prostatic hyperplasia.
The TxGNN model ranks **hypotrichosis simplex of the scalp** as its top prediction, but **no clinical trials and no publications** currently support it. The prediction rests on model score alone.
Among the other predicted indications, **Raynaud disease** and **migraine** have the most (still limited and dated) supporting literature, and are better follow-up candidates.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 16) |
| Number of FDA Applications | 16 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for terazosin: "Benign Prostatic Hyperplasia The symptoms associated with benign prostatic hyperplasia (BPH) are related to bladder outlet obstruction, which is comprised of two underlying components: static and dynamic. The static component is related to an increase in prostate size caused, in part by a proliferation of smooth muscle cells in the prostatic stroma. […] Blockade of the alpha-1 receptor decreases urethral resistance and may relieve the obstruction of BPH symptoms and improve urine flow Hypertension The mechanism of action of terazosin is selective blockade of the alpha-1 subtype of adrenergic receptors." ([DailyMed: Tezruly (terazosin) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69582e0c-6569-490c-8c14-999f3750336f), label version 2025-04-18; accessed 2026-11-19.) Based on known information, terazosin is an alpha-1 adrenergic blocker. Its effect in hypertension and benign prostatic hyperplasia comes from relaxing vascular and prostatic smooth muscle.

For hypotrichosis simplex of the scalp, the mechanistic rationale is weak. Hypotrichosis simplex is a genetic disorder of hair growth. A link to hair follicle biology, for example through the antihypertensive minoxidil, is only an analogy and not evidence. A vasodilatory effect on scalp microcirculation is speculative, and alpha-1 blockade is unlikely to correct an underlying genetic defect. The high score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The same applies to the other hair-related predictions (congenital hypotrichosis milia, diffuse alopecia areata, Ambras-type hypertrichosis). Alopecia areata is autoimmune, and Ambras syndrome is an excess-hair condition, the opposite phenotype.

Two other predictions are mechanistically more coherent:
- **Raynaud disease (score 0.9983):** Alpha-1 blockade causes peripheral vasodilation, which plausibly reduces vasospastic attacks.
- **Migraine disorder (score 0.9992):** Alpha-1 blockade may modulate vascular tone and sympathetic activity relevant to migraine.

## Clinical Trial Evidence

Currently no related clinical trials registered for the top predicted indication (hypotrichosis simplex of the scalp), nor for any of the other nine predicted indications.

## Literature Evidence

Currently no related literature available for the top predicted indication (hypotrichosis simplex of the scalp).

The literature below relates to other predicted indications from the same candidate list:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9273472](https://pubmed.ncbi.nlm.nih.gov/9273472/) | 1997 | Clinical study (design not verifiable) | Minerva Cardioangiologica | Raynaud disease: terazosin was reported to reduce the number, intensity and duration of vasospastic attacks in idiopathic and secondary Raynaud's phenomenon, with improved thermographic and ultrasonographic findings |
| [7911406](https://pubmed.ncbi.nlm.nih.gov/7911406/) | 1994 | Small open clinical study | La Clinica Terapeutica | Migraine: open trial in 46 patients with hemicrania without aura (10 on terazosin, 29 on buflomedil, 7 on both) testing prophylaxis of headache; also the only paper cited for migraine with brainstem aura, where the subtype does not match |
| [9074296](https://pubmed.ncbi.nlm.nih.gov/9074296/) | 1997 | Review / case series | Headache | Migraine: 10 patients given terazosin or doxazosin; most had fewer or milder migraines, but 5 stopped because of side effects |
| [34779371](https://pubmed.ncbi.nlm.nih.gov/34779371/) | 2022 | Review | Current Cardiology Reviews | Alopecia: general review of extracardiac effects of cardiovascular drugs (such as minoxidil). It is indirect and does not show terazosin efficacy |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074823 | TERAZOSIN HYDROCHLORIDE | PHARMAZONE | Capsule; oral | Valid |
| ANDA075317 | TERAZOSIN HYDROCHLORIDE | JUBILANT CADISTA | Capsule; oral | Valid |
| ANDA075614 | TERAZOSIN HYDROCHLORIDE | HERITAGE PHARMA AVET | Capsule; oral | Valid |
| ANDA075667 | TERAZOSIN HYDROCHLORIDE | BIONPHARMA | Capsule; oral | Valid |
| ANDA219482 | TERAZOSIN HYDROCHLORIDE | AJANTA PHARMA LTD | Capsule; oral | Valid |

Showing 5 of 16 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

- **Contraindication-related conditions (from the knowledge graph, not label text):** multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, priapism, and intraoperative floppy iris syndrome.
- **Drug Interactions:** 100 interactions were identified. The listed ones are mostly Moderate, including corticosteroids (hydrocortisone, triamcinolone, dexamethasone, betamethasone, budesonide, prednisone, prednisolone), SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin), opioids (morphine, liposomal morphine, opium), bupropion, and the cannabinoids dronabinol and nabilone. Several others (calcitriol, pantoprazole, glimepiride) have an unknown severity level.
- **Practical note:** Terazosin's known hypotensive and orthostatic effects would need to be weighed carefully in migraine or Raynaud populations.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, hypotrichosis simplex of the scalp, has a very high model score but no trials or literature, and a weak mechanistic basis for a genetic hair disorder. Every hair-related prediction is at L4 or L5 evidence.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- If pursuing this candidate list, prioritize **Raynaud disease** and **migraine**: these have older, small studies and need controlled trials, with comparison to established agents such as calcium channel blockers for Raynaud disease
- For the hair-related predictions, preclinical evidence on follicle biology before any clinical consideration
- Clarification of the regulatory path (current status shown in the Quick Overview and in the table under US Market Information)

<!-- review:begin us-lic-20261201s-terazosin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory path, since 5 US licenses are valid" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-terazosin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tezruly (terazosin) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69582e0c-6569-490c-8c14-999f3750336f) |
| 2026-12-01 | “5 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

