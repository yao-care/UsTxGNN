---
layout: default
title: Quetiapine
parent: Model Prediction Only (L5)
nav_order: 1100
drugbank_id: DB01224
evidence_level: L5
indication_count: 10
monitor_inn: "QUETIAPINE"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "congenital disorder of glycosylation with defective fucosylation", "hydranencephaly (disease)", "distal 17p13.3 microdeletion syndrome", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "myopia X-linked", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "trichotillomania", "syndromic myopia", "myopia 26, X-linked, female-limited"]
last_modified_at: 2026-11-24
description: "Quetiapine: predicted new indication Retinal dystrophy with or without extraocular anomalies (evidence level L5). In the US: 41 FDA applications (28 active)"
---

# Quetiapine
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

## Quetiapine: Retinal dystrophy with or without extraocular anomalies
{: .text-alpha }

## One-Sentence Summary

Quetiapine is an atypical antipsychotic, originally used to treat schizophrenia and bipolar disorder (including manic episodes).
The TxGNN model's top-ranked prediction is retinal dystrophy, but that prediction has no supporting evidence. The best-supported candidate in the data compiled for this report is **Trichotillomania**, with **0 clinical trials** and **6 publications**, all case reports or reviews.
This report therefore covers the top-ranked prediction in the overview table, and discusses trichotillomania as the only candidate with any literature support.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication (TxGNN rank 1) | Retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score (rank 1) | 0.9957 |
| Best-Supported Candidate | Retinal dystrophy with or without extraocular anomalies |
| Evidence Level | L5 for the rank 1 prediction (L4 for trichotillomania) |
| US Market Status | Marketed (active FDA-approved applications: 28 of 41) |
| Number of FDA Applications | 41 (active: 28) |
| Recommended Decision | Hold (rank 1); trichotillomania is a research question only |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for quetiapine: "The mechanism of action of quetiapine in the listed indications is unclear. However, the efficacy of quetiapine in these indications could be mediated through a combination of dopamine type 2 (D 2 ) and serotonin type 2A (5HT 2A ) antagonism." ([DailyMed: Quetiapine Extended Release (quetiapine) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6953175c-78ec-442c-b91d-97dfb57db933), label version 2026-10-08; accessed 2026-11-19.) Based on general pharmacology, quetiapine is an atypical antipsychotic that acts mainly through serotonin (5-HT2A) and dopamine (D2) receptor antagonism. This is general knowledge, not drawn from the supplied data.

**Rank 1 (retinal dystrophy):** No clinical trials or literature were found, and no plausible mechanism links quetiapine to retinal degeneration. The high score (0.9957) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The same holds for the other top-ranked predictions, such as congenital disorder of glycosylation, hydranencephaly, 17p13.3 microdeletion syndrome, polymicrogyria, X-linked myopia, syndromic myopia, and Charcot-Marie-Tooth type 1G. These are genetic or structural conditions that an antipsychotic is not expected to modify.

**Trichotillomania (rank 8):** This is an obsessive-compulsive-spectrum disorder, and atypical antipsychotics are sometimes used as augmentation in OCD-spectrum conditions, so the idea is plausible. The direction of effect is not clear-cut, though. One report in the literature describes quetiapine exacerbating obsessive-compulsive symptoms in a patient who also had trichotillomania.

## Clinical Trial Evidence

Currently no related clinical trials registered, for either the rank 1 prediction or trichotillomania.

## Literature Evidence

No literature is available for the rank 1 prediction. For trichotillomania, the following publications were found. All are Tier 3 evidence (case reports or reviews), and none is a controlled study.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12405081](https://pubmed.ncbi.nlm.nih.gov/12405081/) | 2002 | Review / Case report | Psychiatry | Overview of trichotillomania, with a case report of a favorable response to quetiapine in a 33-year-old woman |
| [19142421](https://pubmed.ncbi.nlm.nih.gov/19142421/) | 2008 | Case report / Case series | Rev Bras Psiquiatr | Quetiapine for the treatment of trichotillomania (no abstract available) |
| [11212595](https://pubmed.ncbi.nlm.nih.gov/11212595/) | 2001 | Case report / Review | J Psychiatry Neurosci | Quetiapine exacerbated obsessive-compulsive symptoms in a patient with OCD, trichotillomania and bipolar features; reviews antipsychotic-induced OCS |
| [20833945](https://pubmed.ncbi.nlm.nih.gov/20833945/) | 2010 | Case report / Review | Psychosomatics | Treatment of recurrent Rapunzel syndrome and trichotillomania |
| [27840761](https://pubmed.ncbi.nlm.nih.gov/27840761/) | 2016 | Case report | Case Rep Psychiatry | Trichotillomania as a manifestation of dementia |
| [38797877](https://pubmed.ncbi.nlm.nih.gov/38797877/) | 2025 | Review | Int J Dermatol | Review of pharmacological treatment for trichotillomania and gaps in treatment education |

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). The data compiled for this report does not include approved-indication text.

<!-- review:begin us-lic-20261106-quetiapine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with nine valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-quetiapine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077380 | QUETIAPINE FUMARATE | RISING | Tablet; oral | Valid |
| ANDA077745 | QUETIAPINE FUMARATE | TEVA PHARMS | Tablet; oral | Valid |
| ANDA090120 | QUETIAPINE FUMARATE | HIKMA | Tablet; oral | Valid |
| ANDA090681 | QUETIAPINE FUMARATE | ACCORD HLTHCARE | Tablet, extended release; oral | Valid |
| ANDA090749 | QUETIAPINE FUMARATE | HIKMA | Tablet; oral | Valid |

Showing 5 of 41 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications are not available in the data compiled for this report. Please refer to the package insert for safety information.

**Contraindication-related conditions (knowledge graph, not label text):** The knowledge graph links quetiapine to caution in the following groups of conditions:
- Cardiovascular: hypertension, orthostatic hypotension, long QT syndrome, torsades de pointes, myocardial infarction
- Neurological: epilepsy, basal ganglia disease, dystonia, blepharospasm
- Metabolic: diabetes mellitus, diabetic ketoacidosis, hyperglycemia, hyperlipidemia, hypertriglyceridemia, obesity, hypothyroidism, potassium deficiency
- Haematological: neutropenia, agranulocytosis
- Other: liver disease, gallbladder disease, female breast carcinoma

**Drug interactions:** 100 interactions were recorded. The main ones shown in the data are:
- **Major:** bupropion, morphine
- **Moderate:** antidiabetic agents (metformin, pioglitazone, acarbose, alogliptin, albiglutide, canagliflozin, chlorpropamide), anticholinergic agents (atropine, hyoscyamine, glycopyrronium, clidinium), epinephrine, famotidine, loperamide, aprepitant, dexamethasone, lorcaserin, bisacodyl

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The rank 1 prediction (retinal dystrophy) and the other top-ranked predictions have no trials, no literature, and no plausible mechanism. They are model outputs only (Evidence Level L5).
- Trichotillomania has a plausible mechanism and a few case reports, but no controlled trials. The evidence is mixed because quetiapine has also been reported to worsen obsessive-compulsive symptoms. It is best treated as a research question, not a candidate for advancement.

**To proceed, the following is needed:**
- Quetiapine mechanism of action data (for example, from DrugBank)
- FDA package insert warnings and contraindications
- For trichotillomania: a systematic literature review and, if warranted, a controlled trial
- Confirmation of current US market status and approved indications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with nine valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data for quetiapine is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Quetiapine Extended Release (quetiapine) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6953175c-78ec-442c-b91d-97dfb57db933) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

