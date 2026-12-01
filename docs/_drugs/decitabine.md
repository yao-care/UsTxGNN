---
layout: default
title: Decitabine
parent: Model Prediction Only (L5)
nav_order: 576
evidence_level: L5
indication_count: 1
monitor_inn: "DECITABINE"
predicted_indications: ["refractory cytopenia of childhood"]
last_modified_at: 2026-11-24
description: "Decitabine: predicted new indication Refractory cytopenia of childhood (evidence level L5). Approved use: Myeloid leukemia (including AML and its subtypes)"
---

# Decitabine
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

## Decitabine: From Acute Myeloid Leukemia to Refractory Cytopenia of Childhood
{: .text-alpha }

## One-Sentence Summary

Decitabine is a DNA-hypomethylating agent originally used for myeloid leukemias, including acute myeloid leukemia (AML) and related myelodysplastic conditions.
The TxGNN model predicts it may be effective for **Refractory Cytopenia of Childhood (RCC)**, a pediatric myelodysplastic syndrome subtype.
Support is currently limited: **0 registered clinical trials** and **2 publications** (one retrospective cohort and one case report).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Myeloid leukemia (including AML and its subtypes) |
| Predicted New Indication | Refractory cytopenia of childhood |
| TxGNN Prediction Score | 0.9903 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 23) |
| Number of FDA Applications | 23 (active: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for decitabine: "Decitabine is believed to exert its antineoplastic effects after phosphorylation and direct incorporation into DNA and inhibition of DNA methyltransferase, causing hypomethylation of DNA and cellular differentiation or apoptosis. Decitabine inhibits DNA methylation in vitro, which is achieved at concentrations that do not cause major suppression of DNA synthesis." ([DailyMed: decitabine prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5975fa81-1e29-4d56-e063-6394a90a9cd5), label version 2026-11-03; accessed 2026-11-19.) Based on the drug's known class pharmacology, decitabine is a hypomethylating agent (DNA methyltransferase inhibitor) already used in myeloid malignancies, including AML and myelodysplastic syndromes (MDS).

RCC is the most common pediatric MDS subtype. The shared biology of aberrant DNA methylation and clonal myeloid dysregulation provides a plausible mechanistic rationale. This link rests on class-level knowledge rather than on the supplied data. The high TxGNN score (0.9903) is a computational prediction and does not substitute for clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35624441](https://pubmed.ncbi.nlm.nih.gov/35624441/) | 2022 | Cohort (likely retrospective; design not confirmed) | BMC Pediatrics | Single-center, 10-year experience of decitabine combined with a minimally myelosuppressive regimen as a bridge to allogeneic HSCT in pediatric MDS |
| [42125547](https://pubmed.ncbi.nlm.nih.gov/42125547/) | 2026 | Case report | Experimental and Therapeutic Medicine | Decitabine monotherapy in an 8-year-old with MDS/RCC who was ineligible for HSCT or immunosuppressive therapy |

## US Market Information

Approved indication text is not available.

<!-- review:begin us-lic-20261106-decitabine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 13 authorizations in the data are generic ANDAs for lyophilized powder for injection solution, and all are listed as cancelled. Approved indication text is not available." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-decitabine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA202969 | DECITABINE | SANDOZ | Injectable; intravenous | Valid |
| ANDA203131 | DECITABINE | DR REDDYS | Injectable; intravenous | Valid |
| ANDA203475 | DECITABINE | ACCORD HLTHCARE | Injectable; intravenous | Valid |
| ANDA204607 | DECITABINE | PHARMASCIENCE INC | Injectable; intravenous | Valid |
| ANDA205539 | DECITABINE | GLAND | Injectable; intravenous | Valid |

Showing 5 of 23 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Hypomethylating agent (nucleoside analogue); cytotoxic antineoplastic |
| Myelosuppression Risk | High expected. The knowledge graph links decitabine to neutropenia, thrombocytopenia and agranulocytosis as cautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | CBC with differential and platelet counts, liver and renal function |
| Handling Protection | Follow cytotoxic drug handling regulations |

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): kidney disease, pyoureter, liver disease, gallbladder disease, thrombocytopenia, diabetes mellitus, diabetic ketoacidosis, neutropenia, agranulocytosis. These are especially relevant in a population with cytopenias.
- **Drug Interactions**: 100 interactions were identified; the main ones from the first 20 reviewed are:
  - **Major**: deferiprone, samarium (153Sm) lexidronam, adalimumab, baricitinib
  - **Moderate**: palifermin, strontium chloride Sr-89, mercaptopurine, roflumilast, chloramphenicol, zidovudine, aldesleukin, alemtuzumab, ganciclovir, gemcitabine, azathioprine, anakinra, and certain vaccines (tetanus toxoid, anthrax)
  - Many of these involve additive myelosuppression or immunosuppression.

Please refer to the package insert for official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible, but evidence is limited to one likely-retrospective cohort and one case report (L4), with no registered trials. The supplied data lack label safety information. In a pediatric population already affected by cytopenias, the drug's myelosuppressive potential also warrants caution.

<!-- review:begin us-lic-20261106-decitabine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 13 valid licenses, but the supplied data lack label safety information." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-decitabine-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data (MOA)
- Confirmation of the current US regulatory and marketing status
- Prospective or controlled pediatric data, such as registered trials in RCC/pediatric MDS
- A pediatric-specific myelosuppression monitoring and dosing plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 13 authorizations in the data are generic ANDAs for lyophilized powder for injection solution, and all are listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: decitabine prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5975fa81-1e29-4d56-e063-6394a90a9cd5) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

