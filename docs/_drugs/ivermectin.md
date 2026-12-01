---
layout: default
title: Ivermectin
parent: Model Prediction Only (L5)
nav_order: 821
evidence_level: L5
indication_count: 9
monitor_inn: "IVERMECTIN"
predicted_indications: ["vulvovaginal candidiasis", "esophageal candidiasis", "anogenital human papillomavirus infection", "vulvovaginitis", "neonatal candidiasis", "candida glabrata", "congenital candidiasis", "postmenopausal atrophic vaginitis", "candidiasis, invasive"]
last_modified_at: 2026-11-24
description: "Ivermectin: predicted new indication Vulvovaginal candidiasis (evidence level L5). Approved use: Strongyloidiasis, onchocerciasis"
---

# Ivermectin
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

## Ivermectin: From Strongyloidiasis and Onchocerciasis to Vulvovaginal Candidiasis
{: .text-alpha }

## One-Sentence Summary

Ivermectin is an antiparasitic drug originally used to treat strongyloidiasis and onchocerciasis.
The TxGNN model predicts it may be effective for **Vulvovaginal Candidiasis**,
but currently there are **0 clinical trials** and **0 publications** supporting this prediction. It is a model-only prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Strongyloidiasis, onchocerciasis |
| Predicted New Indication | Vulvovaginal candidiasis |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 15; OTC monograph / unapproved listings: 6) |
| Number of FDA Applications | 15 (active: 13) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for ivermectin: "In vitro studies using human liver microsomes and recombinant CYP450 enzymes have shown that ivermectin is primarily metabolized by CYP3A4." ([DailyMed: Stromectol (ivermectin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=681888c9-af79-4b7d-ae80-c3f4f6f1effd), label version 2024-09-20; accessed 2026-11-19.) From general pharmacology, ivermectin acts on glutamate-gated chloride channels in invertebrates, which paralyses and kills parasites. This is the basis of its use against strongyloidiasis and onchocerciasis.

This mechanism does not readily extend to the predicted indication. Fungi such as *Candida* lack these targets, so there is no established antifungal mechanism. The very high TxGNN score (0.9995) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other predictions for this drug are also dominated by candidiasis and vaginal conditions (esophageal, neonatal, congenital and invasive candidiasis, *Candida glabrata*, vulvovaginitis). They share the same weakness: no clinical trials, and no literature that actually supports an antifungal effect.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for vulvovaginal candidiasis.

For the second-ranked prediction (esophageal candidiasis) and the seventh-ranked prediction (congenital candidiasis), the linked papers do not show antifungal activity:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35835488](https://pubmed.ncbi.nlm.nih.gov/35835488/) | 2022 | Case report | BMJ Case Reports | Disseminated strongyloidiasis after prolonged corticosteroid treatment. This is an existing ivermectin indication, not candidiasis. |
| [10098288](https://pubmed.ncbi.nlm.nih.gov/10098288/) | 1999 | Case report | Australasian Journal of Dermatology | Oral ivermectin cleared crusted scabies in two immunocompromised children, one of whom had chronic mucocutaneous candidiasis. The benefit was for scabies, not candidiasis. |

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). The data compiled for this report contain no approved indication text.

<!-- review:begin us-lic-20261106-ivermectin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 10 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ivermectin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA204154 | IVERMECTIN | EDENBRIDGE PHARMS | Tablet; oral | Valid |
| ANDA210019 | IVERMECTIN | TEVA PHARMS USA | Cream; topical | Valid |
| ANDA210225 | IVERMECTIN | PADAGIS ISRAEL | Cream; topical | Valid |
| ANDA210720 | IVERMECTIN | TARO | Lotion; topical | Valid |
| ANDA215210 | IVERMECTIN | ZYDUS LIFESCIENCES | Cream; topical | Valid |

Showing 5 of 21 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindication signals**: loiasis and filariasis are linked to ivermectin as contraindicated conditions. These come from a knowledge graph, not from label text.
- **Drug Interactions**: 100 interactions were identified. Those rated Moderate include:
  - Aprepitant
  - Clarithromycin
  - Ethanol
  - Cobicistat
  - Deferasirox
  - Warfarin
  - Dicoumarol
  - Fostamatinib
  - Radioactive iodide (I-123, I-131)
  - Abametapir (topical)

  Several others, such as omeprazole, lansoprazole, prednisone, dexamethasone and heparin, have an unclassified severity.
- **Population concern**: ivermectin is not routinely used in young infants or children under 15 kg, which matters for the neonatal and congenital candidiasis predictions.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or supporting literature, and no plausible antifungal mechanism. Effective antifungals (azoles, echinocandins, amphotericin B) are already standard of care.

<!-- review:begin us-lic-20261106-ivermectin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 10 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-ivermectin-2 -->

**To proceed, the following is needed:**
- Mechanism of action data, and in vitro evidence of activity against *Candida* species
- Preclinical or early clinical studies in vulvovaginal candidiasis
- Package insert warnings and contraindications, which are required for safety screening
- Confirmation of the current US regulatory status, and of which route (oral or topical) a new indication would need

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 10 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Stromectol (ivermectin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=681888c9-af79-4b7d-ae80-c3f4f6f1effd) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

