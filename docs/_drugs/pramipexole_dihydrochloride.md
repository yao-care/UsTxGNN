---
layout: default
title: Pramipexole Dihydrochloride
parent: Model Prediction Only (L5)
nav_order: 1250
evidence_level: L5
indication_count: 10
drugbank_id: DB00413
monitor_inn: "Pramipexole"
predicted_indications: ["attention deficit-hyperactivity disorder", "faciodigitogenital syndrome", "attention deficit hyperactivity disorder, inattentive type", "specific developmental disorder", "chondromyxoid fibroma", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "congenital disorder of glycosylation with defective fucosylation", "retinal dystrophy with or without extraocular anomalies", "schizophrenia", "atypical glycine encephalopathy"]
last_modified_at: 2026-12-20
description: "Pramipexole Dihydrochloride: predicted new indication Attention deficit-hyperactivity disorder (evidence level L5). In the US: 33 FDA applications (18 active)"
---

# Pramipexole Dihydrochloride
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

## Pramipexole Dihydrochloride: Attention deficit-hyperactivity disorder
{: .text-alpha }

## One-Sentence Summary

Pramipexole dihydrochloride is a dopamine receptor agonist marketed in the United States as immediate-release and extended-release tablets.
The TxGNN model predicts it may be effective for **attention deficit-hyperactivity disorder**,
but **no clinical trials** and only **indirect literature** (no study testing pramipexole for this condition) currently support this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 18 of 33) |
| Authorization Number | 33 (active: 18) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for pramipexole dihydrochloride: "Pramipexole is a non-ergot dopamine agonist with high relative in vitro specificity and full intrinsic activity at the D 2 subfamily of dopamine receptors, binding with higher affinity to D 3 than to D 2 or D 4 receptor subtypes. Parkinson’s Disease The precise mechanism of action of pramipexole as a treatment for Parkinson's disease is unknown, although it is believed to be related to its ability to stimulate dopamine receptors in the striatum." ([DailyMed: pramipexole dihydrochloride prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=29b639e3-25a5-4c2f-b4ea-a119db79fe0c), label version 2026-09-09; accessed 2026-12-20.) Based on general pharmacology, pramipexole is a non-ergoline dopamine agonist with preferential affinity for D3 receptors over D2 and D4 receptors.

Dopaminergic dysfunction is considered central to ADHD, and D4 and D2/D3 receptor signaling plausibly connects to pramipexole. This is the only link supporting the prediction.

The retrieved literature is largely indirect. It includes restless legs syndrome reviews, a randomized trial in Tourette's syndrome, a single case report of a patient with ADHD and chronic pain treated with atomoxetine plus pramipexole, and receptor pharmacology work on D4/α2A heteromers. No study directly tests pramipexole for ADHD, so the mechanistic argument remains a hypothesis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the publications below tests pramipexole for ADHD. They are indirect or context-only evidence.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22407510](https://pubmed.ncbi.nlm.nih.gov/22407510/) | 2012 | RCT (Tourette's syndrome, related neurodevelopmental condition) | Movement Disorders | Multicenter placebo-controlled trial of pramipexole in Tourette's syndrome, based on the idea that dopamine agonists may normalize dopamine hypersensitivity |
| [37342213](https://pubmed.ncbi.nlm.nih.gov/37342213/) | 2023 | Case report | Frontiers in Pain Research | Remission of chronic low back pain and oral dysesthesia in a patient with comorbid ADHD treated with atomoxetine and pramipexole |
| [34182128](https://pubmed.ncbi.nlm.nih.gov/34182128/) | 2021 | Preclinical | Pharmacological Research | α2A adrenoceptor and dopamine D4 receptor variants form heteromers with distinct pharmacology, relevant to impulse-control disorders |
| [18656214](https://pubmed.ncbi.nlm.nih.gov/18656214/) | 2008 | Review | Revue Neurologique | Review of restless legs syndrome (indirect) |
| [19412489](https://pubmed.ncbi.nlm.nih.gov/19412489/) | 2006 | Review | Neuropsychiatric Disease and Treatment | Review of pramipexole for restless legs syndrome (indirect) |
| [24992083](https://pubmed.ncbi.nlm.nih.gov/24992083/) | 2014 | Clinical study | Clinical Neuropharmacology | Piribedil compared with pramipexole and ropinirole on vigilance in Parkinson's disease (different drug and condition) |

## US Market Information

The data compiled for this report show 33 US licences for single-ingredient pramipexole dihydrochloride products, of which 18 are valid and 15 are cancelled. Products are oral immediate-release tablets and extended-release tablets. The brand product Mirapex ER (NDA022514, Boehringer Ingelheim) is among the valid licences. Approved indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078920 | PRAMIPEXOLE DIHYDROCHLORIDE | ZYDUS PHARMS USA INC | Tablet; oral | Valid |
| ANDA090151 | PRAMIPEXOLE DIHYDROCHLORIDE | PHARMOBEDIENT | Tablet; oral | Valid |
| ANDA090781 | PRAMIPEXOLE DIHYDROCHLORIDE | GLENMARK PHARMS LTD | Tablet; oral | Valid |
| ANDA090865 | PRAMIPEXOLE DIHYDROCHLORIDE | TORRENT PHARMS | Tablet; oral | Valid |
| ANDA201963 | PRAMIPEXOLE DIHYDROCHLORIDE | ACTAVIS ELIZABETH | Tablet, extended release; oral | Valid |

Showing 5 of 33 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but no clinical trial or publication directly studies pramipexole for ADHD, so the evidence level is L5. The dopaminergic rationale is plausible but untested, and the available literature is indirect.

**To proceed, the following is needed:**
- Direct preclinical or clinical studies of pramipexole in ADHD
- Mechanism of action data and a comparison with established ADHD treatments
- Package insert warnings and contraindications for safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: pramipexole dihydrochloride prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=29b639e3-25a5-4c2f-b4ea-a119db79fe0c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

