---
layout: default
title: Thioridazine
parent: Model Prediction Only (L5)
nav_order: 1222
evidence_level: L5
indication_count: 10
monitor_inn: "THIORIDAZINE"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "trichotillomania", "nephrogenic syndrome of inappropriate antidiuresis", "major affective disorder", "bipolar disorder", "obsessive-compulsive disorder", "attention deficit-hyperactivity disorder", "paranoid personality disorder", "schizoid personality disorder"]
last_modified_at: 2026-11-20
description: "Thioridazine: predicted new indication Manic bipolar affective disorder (evidence level L5). In the US: 81 FDA applications (1 active)"
---

# Thioridazine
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

## Thioridazine: Manic bipolar affective disorder
{: .text-alpha }

## One-Sentence Summary

Thioridazine is a phenothiazine antipsychotic. The data compiled for this report contain no approved-indication text for it.
The TxGNN model predicts it may be effective for **manic bipolar affective disorder**, but **no clinical trials** are registered for this indication and the **20 publications** retrieved are mostly general reviews, safety reports and old case reports.
The evidence is weak, and thioridazine carries a serious cardiac (QTc) safety concern.

<!-- review:begin us-lic-20261106-thioridazine-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Thioridazine is a phenothiazine antipsychotic whose US licences are now all cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-thioridazine-2 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 81) |
| Number of FDA Applications | 81 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the FDA-approved prescribing information for thioridazine: "The basic pharmacological activity of thioridazine is similar to that of other phenothiazines, but is associated with minimal extrapyramidal stimulation. However, thioridazine has been shown to prolong the QTc interval in a dose dependent fashion." ([DailyMed: thioridazine hydrochloride prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56b3f4c2-52af-4947-b225-6808ae9f26f5), label version 2026-08-12; accessed 2026-11-19.) Thioridazine is a phenothiazine antipsychotic, and the class acts mainly by blocking D2 dopamine receptors. That mechanism is plausible for acute mania, as with other antipsychotics.

Supporting hints in the literature are thin:
- A 1980 study reported that the dopamine blocker pimozide produced clinical improvement in manic patients similar to that seen with chlorpromazine and thioridazine.
- A 1964 French report described combined thioridazine, barbiturate and electroshock treatment of psychomotor excitation and manic reactions.
- A 1993 single-patient study described a woman with schizoaffective mania maintained on thioridazine.

None of these is a thioridazine-specific controlled study in mania. The high TxGNN score is a computational association, not proof of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials are registered for manic bipolar affective disorder.

For the broader bipolar disorder prediction (rank 6), one registered study was retrieved, but it is not efficacy evidence for thioridazine:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02582736](https://clinicaltrials.gov/study/NCT02582736) | N/A | Completed | 725,489 | Retrospective cohort of atypical antipsychotics and hospitalization for hyperglycemic emergencies. It is a metabolic safety study, and thioridazine is a typical antipsychotic. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17017818](https://pubmed.ncbi.nlm.nih.gov/17017818/) | 2006 | Review | J Clin Psychiatry | Efficacy of typical and atypical antipsychotics for anxiety symptoms in primary or comorbid disorders, including bipolar disorder |
| [40926568](https://pubmed.ncbi.nlm.nih.gov/40926568/) | 2026 | Review | J Appl Toxicol | Phenothiazine derivatives and apoptosis; notes use in mania of bipolar disorder |
| [11336615](https://pubmed.ncbi.nlm.nih.gov/11336615/) | 2001 | Review | Expert Opin Pharmacother | Olanzapine in non-psychotic disorders; mentions thioridazine within the phenothiazine class |
| [19461391](https://pubmed.ncbi.nlm.nih.gov/19461391/) | 2009 | Review | J Psychiatr Pract | Use and safety of antipsychotics during pregnancy |
| [20859110](https://pubmed.ncbi.nlm.nih.gov/20859110/) | 2010 | Review | J Psychiatr Pract | History of early CNS drug development |
| [11910256](https://pubmed.ncbi.nlm.nih.gov/11910256/) | 2002 | Pharmacokinetic study | J Clin Psychopharmacol | Safety and pharmacokinetics of quetiapine given with haloperidol, risperidone or thioridazine in 36 patients |
| [38560725](https://pubmed.ncbi.nlm.nih.gov/38560725/) | 2024 | Preclinical | Biol Psychiatry Glob Open Sci | CACNA1C bipolar risk variant linked to a cardiac arrhythmia phenotype in patient-derived cardiomyocytes |
| [6155678](https://pubmed.ncbi.nlm.nih.gov/6155678/) | 1980 | Clinical study | Psychopharmacology | Pimozide improved mania, with a magnitude and time course similar to chlorpromazine and thioridazine |
| [14252012](https://pubmed.ncbi.nlm.nih.gov/14252012/) | 1964 | Clinical study | Ann Med Psychol | Combined thioridazine, barbiturate and electroshock for psychomotor excitation and manic reactions |
| [8448267](https://pubmed.ncbi.nlm.nih.gov/8448267/) | 1993 | Single-patient study | Biol Psychiatry | Seasonal and menstrual rhythm of manic episodes in a woman on thioridazine maintenance |

Several older reports in the retrieved set are safety warnings rather than efficacy evidence:
- [14267599](https://pubmed.ncbi.nlm.nih.gov/14267599/) (1965): severe toxic reaction to amitriptyline combined with thioridazine.
- [3945208](https://pubmed.ncbi.nlm.nih.gov/3945208/) (1986): encephalopathy with lithium and thioridazine.
- [106047](https://pubmed.ncbi.nlm.nih.gov/106047/) (1979): neurotoxicity with lithium and thioridazine.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA088004 | THIORIDAZINE HYDROCHLORIDE | MYLAN | Tablet; oral | Valid |
| ANDA040125 | THIORIDAZINE HYDROCHLORIDE | EPIC PHARMA LLC | Concentrate; oral | Discontinued in Drugs@FDA |
| ANDA040126 | THIORIDAZINE HYDROCHLORIDE | EPIC PHARMA LLC | Concentrate; oral | Discontinued in Drugs@FDA |
| ANDA040187 | THIORIDAZINE HYDROCHLORIDE | PHARM ASSOC | Concentrate; oral | Discontinued in Drugs@FDA |
| ANDA040213 | THIORIDAZINE HYDROCHLORIDE | PHARM ASSOC | Concentrate; oral | Discontinued in Drugs@FDA |

Showing 5 of 81 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

<!-- review:begin us-lic-20261106-thioridazine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "A sixth licence, ANDA088131 (Chartwell RX), is also cancelled. All six licences are oral single-ingredient products." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-thioridazine-3 -->

## Safety Considerations

- **Disease-level cautions (knowledge graph):** The drug is linked to contraindication or caution signals in the following conditions:
  - Cardiac and circulatory: long QT syndrome (including the familial form), orthostatic hypotension, postural orthostatic tachycardia syndrome, and multiple system atrophy.
  - Neurological: epilepsy, Alzheimer disease, neuroleptic malignant syndrome, tardive dyskinesia, and lingual-facial-buccal dyskinesia.
  - Blood and metabolic: hematologic disease and potassium deficiency disease.

  These come from a knowledge graph, not from label text, and should be verified against the package insert.
- **Cardiac risk:** A 1971 report describes recurrent major ventricular arrhythmias with thioridazine, consistent with the QTc concern noted for this drug.
- **Drug interactions:** 100 interactions were found. Major-level interactions include **bupropion, morphine and lorcaserin**. Moderate-level interactions include antidiabetic drugs (acarbose, metformin, pioglitazone, alogliptin, canagliflozin, chlorpropamide, albiglutide), anticholinergics (atropine, hyoscyamine, glycopyrronium), epinephrine, hydrocortisone, famotidine, amphotericin B, loperamide and bisacodyl.
- **Other literature signals:** Combination with lithium has been reported to cause neurotoxicity. Combination with amitriptyline has been reported to cause severe toxicity.

Please refer to the package insert for the official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible (D2 antagonism), but there are no clinical trials and no thioridazine-specific controlled evidence in mania. The serious QTc and arrhythmia risk is a major concern in this population. Better-established antimanic agents are available.

<!-- review:begin us-lic-20261105-thioridazine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "The serious QTc and arrhythmia risk is a major concern in this population, and the drug is marketed in the US with 6 valid licenses of 6." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-thioridazine-1 -->

**To proceed, the following is needed:**
- Official package insert warnings and contraindications (a blocking gap for safety screening).
- Mechanism of action data, for example from DrugBank.
- Thioridazine-specific controlled efficacy data in acute mania.
- A cardiac safety plan covering QTc monitoring, electrolytes, and avoidance of QT-prolonging and CYP2D6-interacting drugs.

## Other Predicted Indications (Brief Overview)

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Decision | Notes |
|------|------|------|------|------|------|
| 2 | Tourette syndrome | 0.9997 | L4 | Hold | Only a 1964 paediatric phenothiazine report and a 1986 report of neuroleptic-induced Tourette-like syndrome (a safety signal). |
| 3 | Trichotillomania | 0.9997 | L5 | Hold | Computational prediction only. No trials or literature. |
| 4 | Nephrogenic syndrome of inappropriate antidiuresis | 0.9984 | L5 | Hold | No mechanistic rationale (the cause is a gain-of-function variant in the vasopressin V2 receptor). No trials or literature. |
| 5 | Major affective disorder | 0.9974 | L5 | Hold | Small, dated studies, including a 1984 thioridazine plus desipramine study and a 1984 multicentre trial versus diazepam and placebo in elderly non-psychotic patients. |
| 6 | Bipolar disorder | 0.9969 | L4 | Hold | Indirect evidence only; the single linked trial is a metabolic safety cohort. |
| 7 | Obsessive-compulsive disorder | 0.9962 | L5 | Hold | Only general reviews and old appraisals. No OCD-specific data. |
| 8 | Attention deficit-hyperactivity disorder | 0.9955 | L3 | Hold | Two 1991 double-blind studies of methylphenidate versus thioridazine in intellectually subaverage children. Methylphenidate was the clearly effective agent, and thioridazine carries cardiac and sedation risks in children. |
| 9 | Paranoid personality disorder | 0.9954 | L5 | Hold | Only a 1989 open-label study in borderline personality disorder (11 patients). |
| 10 | Schizoid personality disorder | 0.9954 | L5 | Hold | Same single 1989 study as rank 9. The identical score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "and the drug is marketed in the US with 6 valid licenses of 6" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "whose US licences are now all cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "All six licences are oral single-ingredient products" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data are not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: thioridazine hydrochloride prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56b3f4c2-52af-4947-b225-6808ae9f26f5) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

