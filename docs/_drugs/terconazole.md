---
layout: default
title: Terconazole
parent: Model Prediction Only (L5)
nav_order: 1213
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "TERCONAZOLE"
predicted_indications: ["trichomonal vulvovaginitis", "vulvitis", "postmenopausal atrophic vaginitis", "herpetic vulvovaginitis", "ulceration of vulva", "vulvar neoplasm", "vaginal discharge", "bacterial vaginosis"]
description: "Terconazole: predicted new indication Trichomonal vulvovaginitis (evidence level L5). In the US: 10 FDA applications (6 active)"
---

# Terconazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Terconazole: Trichomonal vulvovaginitis
{: .text-alpha }

## One-Sentence Summary

Terconazole is a topical triazole antifungal, which has been marketed in the United States as a vaginal cream and suppository (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be useful for **trichomonal vulvovaginitis**, but the data compiled for this report contain **no clinical trials** and **no publications that report trichomonal outcomes**. Evidence is therefore model prediction only.

<!-- review:begin us-lic-20261201m-terconazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Terconazole is a topical triazole antifungal, marketed in the United States as a vaginal cream and suppository." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-terconazole-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trichomonal vulvovaginitis |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 10) |
| Number of FDA Applications | 10 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for terconazole: "Terconazole is an antifungal agent. […] Terconazole inhibits the enzyme cytochrome P450 14α-demethylase which leads to inhibition of ergosterol synthesis, an essential component of the fungal cell membrane Activity in vitro Terconazole exhibits fungicidal activity in vitro against Candida albicans." ([DailyMed: Terconazole Vaginal Cream 0.8% (terconazole) prescribing information, E. Fougera & Co. a division of Fougera Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f59448bd-f730-46d2-a785-c2d6205579ff), label version 2026-01-28; accessed 2026-11-19.) Terconazole belongs to the triazole antifungals, which inhibit fungal lanosterol 14-alpha-demethylase (CYP51) and block ergosterol synthesis.

This mechanism does not transfer plausibly to trichomonal infection. *Trichomonas vaginalis* is a protozoan, and it lacks ergosterol-dependent membrane biology comparable to that of fungi. The high TxGNN score most likely reflects shared genital-infection neighbours in the model's training data rather than a true pharmacological link.

The compiled literature does not close this gap. The only relevant paper is a general antifungal review that does not report any trichomonas outcomes. The prediction is best treated as a model artefact until there is direct evidence.

## Clinical Trial Evidence

Currently no related clinical trials are registered for this predicted indication.

<!-- review:begin us-lic-20261105-terconazole-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All six authorizations in the local data are currently valid. This table lists the first five; the sixth is ANDA077149 (suppository)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-terconazole-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6617296](https://pubmed.ncbi.nlm.nih.gov/6617296/) | 1983 | Review | Chemotherapy | Describes terconazole as a broad-spectrum triazole antifungal with strong in vitro activity against yeasts and mycelium-forming fungi. It reports in vivo activity in topical models of dermatophytosis and candidosis. It does not address trichomonal infection. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075953 | TERCONAZOLE | SUN PHARMA CANADA | Cream; vaginal | Valid |
| ANDA076043 | TERCONAZOLE | SUN PHARMA CANADA | Cream; vaginal | Valid |
| ANDA076712 | TERCONAZOLE | FOUGERA PHARMS | Cream; vaginal | Valid |
| ANDA077149 | TERCONAZOLE | PADAGIS ISRAEL | Suppository; vaginal | Valid |
| ANDA077553 | TERCONAZOLE | SUN PHARMA CANADA | Suppository; vaginal | Valid |

Showing 5 of 10 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There are no trials or targeted literature for trichomonal vulvovaginitis. The antifungal mechanism of terconazole gives no plausible basis for activity against a protozoan, so the high model score is not supported by pharmacology or clinical data.

**To proceed, the following is needed:**
- A mechanistic hypothesis explaining how a CYP51-targeting azole could act on *Trichomonas vaginalis*
- In vitro susceptibility data against *T. vaginalis*
- Any clinical or observational data reporting trichomonal outcomes with terconazole
- Detailed mechanism-of-action data and package-insert safety information (warnings and contraindications)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All six authorizations in the local data are currently valid. This table lists the first five; the sixth is ANDA077149 (suppository)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Terconazole Vaginal Cream 0.8% (terconazole) prescribing information, E. Fougera & Co. a division of Fougera Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f59448bd-f730-46d2-a785-c2d6205579ff) |
| 2026-12-01 | “Terconazole is a topical triazole antifungal, marketed in the United S…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

