---
layout: default
title: Nitrofurantoin Monohydrate
parent: Model Prediction Only (L5)
nav_order: 1117
evidence_level: L5
indication_count: 10
drugbank_id: DB00698
monitor_inn: "Nitrofurantoin"
predicted_indications: ["rheumatoid arthritis", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "brain small vessel disease 1 with or without ocular anomalies", "diabetic nephropathy", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "sclerosing cholangitis", "methemoglobinemia, alpha type", "gout", "methemoglobinemia"]
last_modified_at: 2026-12-20
description: "Nitrofurantoin Monohydrate: predicted new indication Rheumatoid arthritis (evidence level L5). In the US: 49 FDA applications (26 active)"
---

# Nitrofurantoin Monohydrate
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

## Nitrofurantoin Monohydrate: Rheumatoid arthritis
{: .text-alpha }

## One-Sentence Summary

Nitrofurantoin monohydrate is an antibacterial drug marketed in the United States in many generic and brand products.
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but **no clinical trials** and **no publications** directly studying this use are currently available.
The retrieved literature mostly describes nitrofurantoin-related harms (lung toxicity, liver injury) rather than benefit in this disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 26 of 49) |
| Authorization Number | 49 (active: 26) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for nitrofurantoin monohydrate: "Nitrofurantoin is an antibacterial drug. […] Nitrofurantoin is reduced by a wide range of enzymes including bacterial flavoproteins to reactive intermediates which are damaging to macromolecules such as DNA and proteins." ([DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5), label version 2026-01-22; accessed 2026-12-20.) Nitrofurantoin is an antibacterial agent, and it has no recognized anti-inflammatory or disease-modifying antirheumatic activity.

The high TxGNN score (0.9989) is most likely an artifact of network-based association and is not supported by a therapeutic mechanism. No trial or study in the compiled data tests nitrofurantoin as a treatment for rheumatoid arthritis.

The retrieved publications point in the opposite direction. They mainly describe nitrofurantoin-related pulmonary toxicity, including an interaction with methotrexate in a patient with rheumatoid arthritis, and an observational association between antibiotic use and rheumatoid arthritis flares. These signal possible harm, not benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the publications below tests nitrofurantoin as a treatment for rheumatoid arthritis. They are listed for context only.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31222078](https://pubmed.ncbi.nlm.nih.gov/31222078/) | 2019 | Cohort | Scientific Reports | Self-controlled case series in newly diagnosed rheumatoid arthritis patients examining the association between antibiotic exposure and flares |
| [3335140](https://pubmed.ncbi.nlm.nih.gov/3335140/) | 1988 | Cohort | Chest | Poor prognosis in rheumatoid arthritis patients hospitalized for interstitial lung fibrosis |
| [15195196](https://pubmed.ncbi.nlm.nih.gov/15195196/) | 2004 | Review | Saudi Medical Journal | Review of drug-induced pulmonary fibrosis, listing nitrofurantoin among causative drugs |
| [25362778](https://pubmed.ncbi.nlm.nih.gov/25362778/) | 2014 | Review | La Revue du Praticien | Review of drug-induced interstitial lung disease, naming nitrofurantoin among implicated antibiotics |
| [35145797](https://pubmed.ncbi.nlm.nih.gov/35145797/) | 2022 | Case report | Cureus | Methotrexate plus nitrofurantoin interaction causing irreversible pulmonary fibrosis in a patient with rheumatoid arthritis |
| [41635325](https://pubmed.ncbi.nlm.nih.gov/41635325/) | 2026 | Case report | Cureus | Autoimmune hepatitis versus drug-induced liver injury, with nitrofurantoin among drugs to exclude |
| [11937933](https://pubmed.ncbi.nlm.nih.gov/11937933/) | 2002 | Case report | Annales de Dermatologie et de Vénéréologie | Phenylbutazone-induced sialadenitis; nitrofurantoin mentioned as another reported cause |
| [8104358](https://pubmed.ncbi.nlm.nih.gov/8104358/) | 1993 | Case report | Revue de Pneumologie Clinique | Gold salt-induced pneumonitis with CD4 alveolitis |

## US Market Information

The drug is marketed in the United States through 49 licence records, of which 26 are currently valid (17 single-ingredient and 9 combination-labelled records) and 23 are cancelled. Products are available as capsules, oral suspensions and, in historical records, tablets and an injectable. Indication text is not recorded in the local licence data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA073652 | NITROFURANTOIN | IMPAX LABS INC | Capsule; oral | Valid |
| ANDA073671 | NITROFURANTOIN | IMPAX LABS INC | Capsule; oral | Valid |
| ANDA074967 | NITROFURANTOIN | AUROBINDO PHARMA USA | Capsule; oral | Valid |
| ANDA077025 | NITROFURANTOIN | AUROBINDO PHARMA USA | Capsule; oral | Valid |
| ANDA201355 | NITROFURANTOIN | STRIDES PHARMA | Suspension; oral | Valid |

Showing 5 of 49 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

The literature compiled for this report reports nitrofurantoin-associated pulmonary fibrosis (including with methotrexate), drug-induced liver injury and autoimmune-like hepatitis. These are signals from reviews and case reports, not label text.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no trials, no direct studies in rheumatoid arthritis, and no plausible anti-rheumatic mechanism. The available literature points to harm, particularly lung toxicity in patients who are often on methotrexate.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible anti-inflammatory or immunomodulatory rationale
- Preclinical evidence of benefit in rheumatoid arthritis models
- Package insert warnings and contraindications, including pulmonary and hepatic risks
- A review of the methotrexate interaction risk before any clinical consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

