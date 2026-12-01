---
layout: default
title: Fluconazole
parent: Model Prediction Only (L5)
nav_order: 713
evidence_level: L5
indication_count: 1
monitor_inn: "FLUCONAZOLE"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-11-24
description: "Fluconazole: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Oral candidiasis, candidiasis, vulvovaginal candidiasis…"
---

# Fluconazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Fluconazole: From Candidiasis to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Fluconazole is an azole antifungal originally used for candidiasis (oral, esophageal, vulvovaginal, disseminated) and cryptococcal meningitis.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Oral candidiasis, candidiasis, vulvovaginal candidiasis, esophageal candidiasis, cryptococcal meningitis, candidemia, disseminated candidiasis |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9924 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 21 of 46) |
| Number of FDA Applications | 46 (active: 21) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fluconazole: "Fluconazole is a highly selective inhibitor of fungal cytochrome P450 dependent enzyme lanosterol 14-α-demethylase. This enzyme functions to convert lanosterol to ergosterol. The subsequent loss of normal sterols correlates with the accumulation of 14-α-methyl sterols in fungi and may be responsible for the fungistatic activity of fluconazole." ([DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204), label version 2026-04-02; accessed 2026-11-19.) Based on general pharmacological knowledge, fluconazole is an azole antifungal that inhibits fungal lanosterol 14-alpha-demethylase (CYP51), blocking ergosterol synthesis. Its efficacy in candidiasis and cryptococcal infection is well established.

A plausible link to the new indication would be a fungal cause or fungal co-infection of the ocular surface. However, punctate epithelial keratoconjunctivitis is most often caused by viral (e.g., adenoviral), bacterial, toxic or dry-eye-related mechanisms. An antifungal rationale is therefore not established, and any link is speculative.

The high model score (0.9924) comes from the TxGNN model (deep learning) and is not clinical evidence. It may reflect similarities the model learned between related diseases, not biological evidence. One way to test the prediction would be to check whether it is driven by a related disease, such as fungal keratitis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). Approved indication text was not available.

<!-- review:begin us-lic-20261106-fluconazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 10 valid authorizations. Only 5 of the 10 are shown below. Approved indication text was not available for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluconazole-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076087 | FLUCONAZOLE IN SODIUM CHLORIDE 0.9% | HIKMA | Injectable; injection | Valid |
| ANDA076145 | FLUCONAZOLE IN SODIUM CHLORIDE 0.9% | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA076303 | FLUCONAZOLE IN SODIUM CHLORIDE 0.9% IN PLASTIC CONTAINER | HOSPIRA | Injectable; injection | Valid |
| ANDA076658 | FLUCONAZOLE | DR REDDYS LABS INC | Tablet; oral | Valid |
| ANDA076665 | FLUCONAZOLE | CHARTWELL | Tablet; oral | Valid |

Showing 5 of 46 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Dosage forms across all authorizations: injectable (injection, injection solution), oral (tablet), and powder for suspension. Route compatibility with an ocular indication has not been assessed.

## Safety Considerations

**Contraindication-related diseases (from knowledge graph, not label text):** long QT syndrome, familial long QT syndrome, kidney disease, pyoureter, liver disease, gallbladder disease.

**Drug Interactions:** 100 interactions were found in total. The first 20 returned include:
- **Major:** chlorpropamide
- **Moderate:** famotidine, rabeprazole, omeprazole, dexlansoprazole, hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide (including nasal), loperamide, aprepitant, bisacodyl, picosulfuric acid, polyethylene glycol 3350 with electrolytes, saxagliptin
- **Minor:** amphotericin B (including lipid complex), clarithromycin

Package insert warnings and contraindications were not available. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score from the TxGNN model (deep learning). There are no clinical trials or publications, the mechanistic link to a mainly viral, bacterial, and toxic or dry-eye-related condition is weak.

<!-- review:begin us-lic-20261106-fluconazole-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no clinical trials or publications, the mechanistic link to a mainly viral, bacterial, toxic or dry-eye-related condition is weak, and the drug is marketed with 10 valid authorizations in this country." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluconazole-2 -->

**To proceed, the following is needed:**
- Review the related-disease similarities the TxGNN model (deep learning) may have learned behind the prediction (e.g., a fungal keratitis link)
- Literature and trial searches for fluconazole in ocular surface disease
- Mechanism of action data and a clearer rationale for this indication
- Assessment of route compatibility (systemic vs. ocular delivery)
- Package insert warnings and contraindications, including QT prolongation and hepatic/renal risk
- Clarification of the current US regulatory status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 10 valid authorizations. Only 5 of the 10 are shown below for any of them" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid authorizations in this country" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

