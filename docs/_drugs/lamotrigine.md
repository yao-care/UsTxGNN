---
layout: default
title: Lamotrigine
parent: Model Prediction Only (L5)
nav_order: 831
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "LAMOTRIGINE"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia"]
description: "Lamotrigine: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In the US: 61 FDA applications (44 active)"
---

# Lamotrigine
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

## Lamotrigine: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Lamotrigine is an anticonvulsant originally used for epilepsy, including partial epilepsy and Lennox-Gastaut syndrome.
The TxGNN model predicts it may be effective for **trigeminal nerve neoplasm**, but there are **0 clinical trials** and only **2 loosely related publications**, both about trigeminal neuralgia rather than a tumour.
The prediction is therefore best treated as a model signal without direct supporting evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 44 of 61) |
| Number of FDA Applications | 61 (active: 44) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lamotrigine: "The precise mechanism(s) by which lamotrigine exerts its anticonvulsant action are unknown. In animal models designed to detect anticonvulsant activity, lamotrigine was effective in preventing seizure spread in the maximum electroshock (MES) and pentylenetetrazol (scMet) tests, and prevented seizures in the visually and electrically evoked after-discharge (EEAD) tests for antiepileptic activity." ([DailyMed: Lamotrigine Kit (lamotrigine) prescribing information, OWP Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=474fb321-575c-4b97-9dbe-080061652ee4), label version 2026-10-12; accessed 2026-11-19.) Based on known pharmacology, lamotrigine blocks voltage-gated sodium channels and reduces glutamate release. This is the basis of its efficacy in epilepsy.

The link to a trigeminal nerve neoplasm is weak. The supporting literature concerns **trigeminal neuralgia**, a facial pain syndrome, and a case report of Gamma Knife radiosurgery for neuralgia caused by a cavernous malformation. Neither studies lamotrigine as a treatment for a neoplasm.

The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The model links the drug to trigeminal neuralgia, where sodium channel blockade may dampen ectopic firing of trigeminal nerve fibers and reduce neuropathic pain. It does not suggest anti-tumor activity.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Review of Neurotherapeutics | Overview of medical and surgical treatments for trigeminal neuralgia. It discusses vascular compression of the nerve root as the likely cause. It does not address a neoplasm. |
| [30650431](https://pubmed.ncbi.nlm.nih.gov/30650431/) | 2018 | Case report | Stereotactic and Functional Neurosurgery | First reported Gamma Knife radiosurgery for trigeminal neuralgia caused by a brainstem cavernous malformation. It does not involve lamotrigine. |

Both papers are only tangentially related to the predicted indication.

---

## US Market Information

The records contain no approved-indication text.

<!-- review:begin us-lic-20261106-lamotrigine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 13 US licenses for single-ingredient lamotrigine are cancelled. The records contain no approved-indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lamotrigine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076701 | LAMOTRIGINE | DR REDDYS LABS LTD | Tablet, for suspension; oral | Valid |
| ANDA076708 | LAMOTRIGINE | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA076928 | LAMOTRIGINE | WATSON LABS | Tablet, for suspension; oral | Valid |
| ANDA077633 | LAMOTRIGINE | ZYDUS PHARMS USA | Tablet; oral | Valid |
| ANDA078009 | LAMOTRIGINE | ZYDUS PHARMS USA INC | Tablet, for suspension; oral | Valid |

Showing 5 of 61 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All dosage forms are oral.

---

## Safety Considerations

- **Contraindications / disease associations (from the TxGNN knowledge graph, not label text):** liver disease, gallbladder disease, thrombocytopenia, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), pancytopenia, aplastic anaemia, non-infectious meningitis, anxiety disorder, neurotic disorder and dysthymic disorder.
- **Drug Interactions:** The interaction database lists 100 entries. The moderate-level interactions shown are morphine (including liposomal morphine), opium, dronabinol, nabilone, metoclopramide and orlistat. Metformin is listed as minor. Several others, such as omeprazole, pantoprazole, doxycycline and vancomycin, are listed with an unknown severity level.

Label-based warnings and contraindications were not compiled for this report. Please refer to the package insert for complete safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN model (deep learning) score is very high (0.9997), but there are no clinical trials and no literature showing lamotrigine activity against a trigeminal nerve neoplasm. The score comes from the TxGNN model and may reflect similarities the model learned between related diseases, not biological evidence. The prediction appears to be driven by the drug's association with trigeminal neuralgia, which is a different condition.

<!-- review:begin us-lic-20261106-lamotrigine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 13 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lamotrigine-2 -->

**To proceed, the following is needed:**
- Preclinical or clinical evidence that lamotrigine has anti-tumour activity or symptomatic benefit in trigeminal nerve tumours
- Detailed mechanism-of-action data
- FDA package insert warnings and contraindications for a full safety screen

**Note on other predictions for this drug:** The second-ranked prediction, **trigeminal neuralgia** (score 0.9989), has far stronger support. It has two completed small trials, NCT00913107 (Phase 2/3 versus carbamazepine, n=21) and NCT00203229 (placebo-controlled add-on study, n=20). Guidelines list lamotrigine as an alternative or add-on when carbamazepine fails or is not tolerated. This is a better candidate for follow-up. **Startle epilepsy** also has small case-series support for lamotrigine (Level L3).

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 13 US licenses for single-ingredient lamotrigine are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data for lamotrigine is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lamotrigine Kit (lamotrigine) prescribing information, OWP Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=474fb321-575c-4b97-9dbe-080061652ee4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

