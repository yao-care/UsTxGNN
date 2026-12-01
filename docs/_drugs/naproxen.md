---
layout: default
title: Naproxen
parent: Model Prediction Only (L5)
nav_order: 954
evidence_level: L5
indication_count: 4
monitor_inn: "NAPROXEN"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome"]
last_modified_at: 2026-11-24
description: "Naproxen: predicted new indication Brachydactyly-syndactyly syndrome (evidence level L5). In the US: 106 FDA applications (57 active)"
---

# Naproxen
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

## Naproxen: Brachydactyly-syndactyly syndrome
{: .text-alpha }

## One-Sentence Summary

Naproxen is a non-steroidal anti-inflammatory drug (NSAID) originally used for inflammatory and painful musculoskeletal conditions such as rheumatoid arthritis, osteoarthritis, gout, tendinitis and bursitis, as well as migraine and headache.
The TxGNN model predicts it may be effective for **Brachydactyly-Syndactyly Syndrome**, but there are currently **0 clinical trials** and **0 publications** supporting this direction.
The prediction is a computational output only and has no supporting evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Brachydactyly-syndactyly syndrome |
| TxGNN Prediction Score | 0.9935 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 57 of 106) |
| Number of FDA Applications | 106 (active: 57) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for naproxen: "Naproxen has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of NAPRELAN, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Naprelan (naproxen sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b8a51c9a-488e-4377-a041-436f6a2f8893), label version 2026-01-08; accessed 2026-11-19.) Naproxen is generally known as a non-selective COX-1/COX-2 inhibitor that provides symptomatic anti-inflammatory and analgesic effects. Its efficacy in inflammatory joint disease and pain is well established.

Brachydactyly-syndactyly syndromes are rare congenital limb malformations of genetic and developmental origin. A COX-inhibition mechanism has no plausible disease-modifying role in such conditions, and nothing in the available data supports a mechanistic link.

The high TxGNN score (0.9935, model rank 14,678) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The other top predictions (colobomatous microphthalmia-rhizomelic dysplasia syndrome, Hunter-Thompson type acromesomelic dysplasia, and brachyolmia-amelogenesis imperfecta syndrome) are also rare congenital skeletal or developmental syndromes. Each has no trials or literature, and they follow the same pattern.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). The approved-indication text is blank in the records.

<!-- review:begin us-lic-20261106-naproxen-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 14 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-naproxen-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074140 | NAPROXEN | GRANULES | Tablet; oral | Valid |
| ANDA074190 | NAPROXEN | HIKMA | Suspension; oral | Valid |
| ANDA074201 | NAPROXEN | TEVA | Tablet; oral | Valid |
| ANDA074635 | NAPROXEN SODIUM | CONTRACT PHARMACAL | Tablet; oral | Valid |
| ANDA074661 | NAPROXEN SODIUM | PERRIGO | Tablet; oral | Valid |

Showing 5 of 106 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All products are oral formulations.

---

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

- **Contraindications flagged in the knowledge graph** (drug-disease edges, not label text): hypertension, heart failure, coronary artery disease, myocardial infarction, stroke and cerebrovascular disorders, kidney disease, liver disease and liver failure, blood coagulation disease, anemia, diabetes mellitus and diabetic ketoacidosis, osteoporosis, epilepsy, obesity, gallbladder disease, benign prostatic hyperplasia, and substance abuse/dependence.
- **Drug Interactions**: 100 interactions were recorded; the first 20 are all Moderate-level (DDInter). Examples include:
  - Acid suppressants: famotidine, ranitidine, cimetidine, rabeprazole, dexlansoprazole
  - Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide
  - Other: metformin, chlorpropamide, acetylsalicylic acid, aprepitant, mesalazine, balsalazide, potassium citrate, potassium bicarbonate

  Interactions beyond the first 20 were not detailed in the data.
- Theoretical concerns about NSAID use in growing skeletal tissue would need review for the predicted population, which involves skeletal developmental disorders.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials, no literature and no plausible mechanistic link between COX inhibition and a congenital limb malformation. In addition, the safety data are incomplete.

<!-- review:begin us-lic-20261106-naproxen-2 -->

> **Review correction (2026-11-06)**: Originally stated: "In addition, 14 US licenses are valid, and the safety data are incomplete." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-naproxen-2 -->

**To proceed, the following is needed:**
- Detailed mechanism of action data (MOA) and a biologically plausible link to the disease pathway
- Package insert warnings and contraindications, which are needed before any safety screening
- Preclinical or case-level evidence of benefit in brachydactyly-syndactyly syndrome
- A review of NSAID safety in growing skeletal tissue and in the affected population
- Clarification of the current US regulatory status

<!-- review:begin us-lic-20261106-naproxen-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the current US regulatory status, given that 14 licenses are valid" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-naproxen-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 14 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "14 US licenses are valid, and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that 14 licenses are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Naprelan (naproxen sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b8a51c9a-488e-4377-a041-436f6a2f8893) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

