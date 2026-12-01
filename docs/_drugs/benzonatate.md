---
layout: default
title: Benzonatate
parent: Model Prediction Only (L5)
nav_order: 449
evidence_level: L5
indication_count: 2
monitor_inn: "BENZONATATE"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)"]
last_modified_at: 2026-11-24
description: "Benzonatate: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not listed in the US license data (benzonatate is generally known as…"
---

# Benzonatate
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

## Benzonatate: From Cough Suppression to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Benzonatate is an oral antitussive (cough suppressant) with a local anesthetic-like action, but the data compiled for this report do not include an approved indication text.
The TxGNN model predicts it may be effective for **Cauda Equina Syndrome**, with a very high score, but **0 clinical trials** and **0 publications** currently support this direction.
This is a model-only prediction (evidence level L5).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the US license data (benzonatate is generally known as a cough suppressant) |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9966 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 12 of 17) |
| Number of FDA Applications | 17 (active: 12) |
| Recommended Decision | Hold |

A second prediction was also generated: **obsolete neurogenic bladder (disease)**, with a score of 0.9939 and the same evidence level (L5) and decision (Hold). It is discussed below.

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for benzonatate: "Benzonatate acts peripherally by anesthetizing the stretch receptors located in the respiratory passages, lungs, and pleura by dampening their activity and thereby reducing the cough reflex at its source. It begins to act within 15 to 20 minutes and its effect lasts for 3 to 8 hours." ([DailyMed: Benzonatate 100 Mg (benzonatate) prescribing information, TIME CAP LABORATORIES, INC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5adfd324-b6d6-f624-e063-6294a90ab26e), label version 2026-09-07; accessed 2026-11-19.) Based on general pharmacological knowledge, benzonatate is a peripherally acting antitussive that numbs stretch receptors in the respiratory tract through local anesthetic-like sodium channel blockade. It is structurally related to tetracaine and procaine.

A plausible but unverified link to cauda equina syndrome is sodium channel modulation of neuropathic pain or of bladder and sensory dysfunction. However, cauda equina syndrome is primarily a surgical emergency caused by mechanical compression of the nerve roots, and treatment centers on decompression. A symptomatic local-anesthetic-type drug is unlikely to address the underlying pathology. The very high TxGNN score is a computational prediction only and has not been validated clinically.

For the second prediction, neurogenic bladder, the theoretical rationale is that suppressing sensory afferent signaling might reduce bladder afferent hyperexcitability, similar to intravesical local anesthetics. This is speculative. The disease term is flagged as obsolete in the ontology and should be mapped to a current term (e.g., neurogenic lower urinary tract dysfunction) before any further evaluation. Established therapies (antimuscarinics, beta-3 agonists, intermittent catheterization, onabotulinumtoxinA) set a high bar for any new candidate.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040597 | BENZONATATE | ZYDUS PHARMS USA | Capsule; oral | Valid |
| ANDA040627 | BENZONATATE | THEPHARMANETWORK LLC | Capsule; oral | Valid |
| ANDA040682 | BENZONATATE | HERITAGE PHARMS LABS | Capsule; oral | Valid |
| ANDA040749 | BENZONATATE | THEPHARMANETWORK LLC | Capsule; oral | Valid |
| ANDA081297 | BENZONATATE | BIONPHARMA | Capsule; oral | Valid |

Showing 5 of 17 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The table shows the first five.

<!-- review:begin us-lic-20261106-benzonatate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Eight licenses in total are on record, all cancelled and all for single-ingredient oral products. The table shows the first five." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-benzonatate-1 -->

## Safety Considerations

- **Drug Interactions**: One interaction was identified, with **tizanidine** (Moderate severity).
- **General caution**: Systemic benzonatate is associated with CNS effects and overdose toxicity, especially in children.

Please refer to the package insert for full warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predictions rest on a model score alone, with no clinical trials, no literature, and no mechanism data. The proposed targets (a mechanical compression syndrome and an obsolete disease term) have weak mechanistic fit.

<!-- review:begin us-lic-20261106-benzonatate-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is currently marketed in the US with 8 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-benzonatate-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently blocking for safety screening)
- Mechanism of action data from DrugBank
- Mapping of "obsolete neurogenic bladder" to a current disease term
- Preclinical or mechanistic evidence supporting sodium channel modulation in the proposed conditions
- Route compatibility assessment (oral capsule versus the needs of the target conditions)
- Assessment of the currently marketed products

<!-- review:begin us-lic-20261106-benzonatate-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Assessment of the currently marketed products, given that 8 valid licenses exist" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-benzonatate-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Eight licenses in total are on record, all cancelled and all for single-ingredient oral products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 8 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that 8 valid licenses exist" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data for benzonatate is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Benzonatate 100 Mg (benzonatate) prescribing information, TIME CAP LABORATORIES, INC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5adfd324-b6d6-f624-e063-6294a90ab26e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

