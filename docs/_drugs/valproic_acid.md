---
layout: default
title: Valproic Acid
parent: Model Prediction Only (L5)
nav_order: 1280
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "VALPROIC ACID"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia"]
description: "Valproic Acid: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In the US: 23 FDA applications (9 active), plus 16 OTC monograph/unapproved NDC listings"
---

# Valproic Acid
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

## Valproic Acid: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Valproic acid is an established antiseizure medication, originally used for epilepsy (including absence epilepsy) and manic episodes of bipolar disorder.
The TxGNN model ranks **trigeminal nerve neoplasm** as its top predicted new indication, but there are **0 clinical trials** and only **1 publication** (a case series on a different condition), so the evidence is essentially model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 9 of 23; OTC monograph / unapproved listings: 16) |
| Number of FDA Applications | 23 (active: 9) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for valproic acid: "Valproic acid dissociates to the valproate ion in the gastrointestinal tract. The mechanisms by which valproate exerts its antiepileptic effects have not been established. It has been suggested that its activity in epilepsy is related to increased brain concentrations of gamma-aminobutyric acid (GABA)." ([DailyMed: Valproic (valproic acid) prescribing information, Aphena Pharma Solutions - Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=34a0d45a-4388-7d8b-e063-6394a90a6c3f), label version 2025-05-23; accessed 2026-11-19.) Based on general knowledge, valproic acid enhances GABAergic transmission and modulates sodium and T-type calcium channels, and it is a histone deacetylase (HDAC) inhibitor that has been hypothesized to have antineoplastic effects.

For the top prediction, trigeminal nerve neoplasm, **no direct mechanistic link is supported by the data.** The only retrieved paper is a 1997 case series on Sturge-Weber syndrome, a neurocutaneous vascular disorder rather than a tumour. The very high TxGNN score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other predictions are more plausible because they are extensions of valproic acid's seizure indication:

- **Startle epilepsy** has the strongest support. A small clinical study examined valproate's effect on the auditory startle reflex, and a case report describes complete resolution of startle disease (hyperekplexia) on valproate.
- **Visual epilepsy** and **reading seizures** are reflex seizure types related to idiopathic generalized epilepsies, where valproate is a first-line agent. Evidence is indirect.
- **Trigeminal neuralgia** is supported by older reviews listing valproate as a second-line anticonvulsant, but most retrieved papers concern carbamazepine.
- **Audiogenic seizures** are supported by animal studies only.
- **Eating seizures**, **micturition-induced seizures**, **thinking seizures** and **orgasm-induced seizures** have little or no relevant evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for the top predicted indication or for any of the other nine predicted indications.

---

## Literature Evidence

**Top prediction: trigeminal nerve neoplasm**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | Anales espanoles de pediatria | Review of 14 Sturge-Weber syndrome cases; not about trigeminal tumours, so not relevant evidence |

**Most relevant literature across the other predictions** (shown for context)

<!-- review:begin us-lic-20261106-valproic_acid-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Two further cancelled authorizations (ANDA070868, ANDA073229) are not listed. 7 authorizations are currently valid in the compiled data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-valproic_acid-1 -->

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20200383](https://pubmed.ncbi.nlm.nih.gov/20200383/) | 2010 | RCT | N Engl J Med | Ethosuximide, valproic acid and lamotrigine compared in childhood absence epilepsy (supports the original indication; indirect for the predictions) |
| [29262725](https://pubmed.ncbi.nlm.nih.gov/29262725/) | 2018 | Clinical study | Clin EEG Neurosci | Small observational study of whether valproate suppresses the auditory startle reflex (startle epilepsy) |
| [2496695](https://pubmed.ncbi.nlm.nih.gov/2496695/) | 1989 | Case report | Pediatr Neurol | Adolescent-onset startle disease (hyperekplexia) fully resolved on valproic acid |
| [30592252](https://pubmed.ncbi.nlm.nih.gov/30592252/) | 2019 | Review | Curr Neuropharmacol | Molecular mechanisms and clinical evidence of valproic acid in epilepsy |
| [1774173](https://pubmed.ncbi.nlm.nih.gov/1774173/) | 1991 | Review | Headache | Valproic acid listed among anticonvulsants reported effective in trigeminal neuralgia |
| [39786974](https://pubmed.ncbi.nlm.nih.gov/39786974/) | 2025 | Cohort/Review | Future Oncol | Levetiracetam and valproic acid in glioma: antiseizure and possible antineoplastic effects (indirect) |
| [33551767](https://pubmed.ncbi.nlm.nih.gov/33551767/) | 2020 | Preclinical | Front Behav Neurosci | Cannabidiol and valproate in the GASH/Sal audiogenic seizure hamster model |
| [38117708](https://pubmed.ncbi.nlm.nih.gov/38117708/) | 2023 | Review | Medicina | Reflex triggers in juvenile myoclonic epilepsy (indirect for reading seizures) |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA073178 | VALPROIC ACID | ANI PHARMS | Syrup; oral | Valid |
| ANDA073229 | VALPROIC ACID | CATALENT | Capsule; oral | Valid |
| ANDA073484 | VALPROIC ACID | BIONPHARMA | Capsule; oral | Valid |
| ANDA075379 | VALPROIC ACID | PHARM ASSOC | Syrup; oral | Valid |
| ANDA075782 | VALPROIC ACID | CHARTWELL RX | Syrup; oral | Valid |

Showing 5 of 39 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

**Contraindication signals from the knowledge graph** (these come from drug-disease graph relationships, not from package insert text): anxiety disorder, neurotic disorder, dysthymic disorder, carbamoyl phosphate synthetase I deficiency, inherited porphyria / porphyria / porphyrin metabolism disease, kidney disease, pyoureter, hyperargininemia, haematologic disease, pancreatitis, citrullinemia, cognitive disorder, liver disease, gallbladder disease, thrombocytopenia.

**Drug Interactions:** 100 interactions were found in total. The first 20 returned include:
- **Major:** glycerol phenylbutyrate
- **Moderate:** bupropion, morphine (including liposomal), acetylsalicylic acid, clarithromycin, difenoxin, diphenoxylate, activated charcoal, dronabinol, metoclopramide, nabilone
- **Minor:** cimetidine, esomeprazole, and several antacids (magnesium oxide, aluminium hydroxide, calcium carbonate, magaldrate, magnesium carbonate, magnesium hydroxide)

**Literature-based safety notes:** the retrieved papers discuss hepatotoxicity, hyperammonaemic encephalopathy, teratogenicity and neurodevelopmental effects with prenatal exposure, and a notable interaction with carbapenem antibiotics. Overdose toxicity is also reported.

Please refer to the package insert for the full key warnings and contraindications, which were not available in the compiled data. This is a blocking gap for safety screening.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, trigeminal nerve neoplasm, has no trials and no supporting literature. Its very high score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Label safety information is missing.

<!-- review:begin us-lic-20261106-valproic_acid-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Valproic acid is currently marketed in the US, with 7 valid authorizations in the compiled data, but label safety information is missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-valproic_acid-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (blocking for safety screening)
- Mechanism of action data to support analysis of the mechanistic link
- Direct preclinical or clinical evidence for valproate in trigeminal nerve tumours (for example HDAC-inhibitor antitumour data)
- Confirmation of current US marketing status
- Consideration of startle epilepsy or trigeminal neuralgia as more evidence-supported alternatives, ideally with a controlled study
- A safety plan addressing hepatotoxicity, pregnancy and women of childbearing potential, and the major and moderate interactions listed above

<!-- review:begin us-lic-20261106-valproic_acid-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmation of current US marketing status, since the compiled data lists 7 valid authorizations" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-valproic_acid-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Two further cancelled authorizations (ANDA070868, ANDA073229) are not listed. 7 authorizations are currently valid in the compiled data" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid authorizations in the compiled data" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "since the compiled data lists 7 valid authorizations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Valproic (valproic acid) prescribing information, Aphena Pharma Solutions - Tennessee, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=34a0d45a-4388-7d8b-e063-6394a90a6c3f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

