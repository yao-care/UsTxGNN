---
layout: default
title: Perphenazine
parent: Model Prediction Only (L5)
nav_order: 1033
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Perphenazine: predicted new indication Retinal dystrophy with or without extraocular anomalies (evidence level L5). Approved use: Schizophrenia"
monitor_inn: "PERPHENAZINE"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "syndromic myopia", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "hydranencephaly (disease)", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "myopia 26, X-linked, female-limited", "congenital disorder of glycosylation with defective fucosylation", "myopia X-linked", "atypical glycine encephalopathy"]
---

# Perphenazine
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

## Perphenazine: From Schizophrenia to Retinal Dystrophy with or without Extraocular Anomalies
{: .text-alpha }

## One-Sentence Summary

Perphenazine is a phenothiazine antipsychotic, originally used for schizophrenia and mixed anxiety and depressive disorder.
The TxGNN model predicts it may be effective for **retinal dystrophy with or without extraocular anomalies**, but there are **0 clinical trials** and only **1 publication** for this prediction. That publication reports a retinal toxicity signal for a related drug, not a benefit.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Schizophrenia; mixed anxiety and depressive disorder |
| Predicted New Indication | Retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 64) |
| Number of FDA Applications | 64 (active: 17) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for perphenazine: "Perphenazine has actions at all levels of the central nervous system, particularly the hypothalamus. However, the site and mechanism of action of therapeutic effect are not known." ([DailyMed: perphenazine prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e87e78e-d39c-44fc-95a0-70cdb2a91941), label version 2026-11-11; accessed 2026-11-19.) Based on known pharmacology, perphenazine is a phenothiazine antipsychotic that mainly blocks dopamine D2 receptors, with additional serotonin 5-HT2A, adrenergic and histamine activity. Its efficacy in schizophrenia and in mixed anxiety and depression (in combination with amitriptyline) is established.

For this prediction, however, **no plausible therapeutic link was found**. The only retrieved publication describes pigmentary retinopathy as an *adverse effect* of thioridazine, a different phenothiazine. Phenothiazines are known to be associated with retinal toxicity. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Perphenazine is not expected to treat inherited retinal dystrophy, and the prediction should be read as a likely model artifact.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14129300](https://pubmed.ncbi.nlm.nih.gov/14129300/) | 1964 | Case report (adverse drug effect, different drug) | The American Journal of Psychiatry | Pigmentary retinopathy associated with thioridazine, reported at a maximum daily dose of 1400 mg. This is a safety signal, not evidence of benefit, and it concerns a different drug. |

---

## US Market Information

No approved indication text was available for these licenses.

<!-- review:begin us-lic-20261105-perphenazine-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 7 US authorizations are generic (ANDA) tablet products and all are valid. No approved indication text was available for these licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-perphenazine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040226 | PERPHENAZINE | PH HEALTH | Tablet; oral | Valid |
| ANDA089683 | PERPHENAZINE | SANDOZ | Tablet; oral | Valid |
| ANDA089684 | PERPHENAZINE | SANDOZ | Tablet; oral | Valid |
| ANDA089685 | PERPHENAZINE | SANDOZ | Tablet; oral | Valid |
| ANDA089686 | PERPHENAZINE | SANDOZ | Tablet; oral | Valid |

Showing 5 of 64 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Disease-level contraindication signals (from the knowledge graph, not label text)**: These include cardiac and rhythm conditions (long QT syndrome, familial long QT syndrome, torsades de pointes, sudden cardiac arrest, myocardial infarction), blood disorders (neutropenia, agranulocytosis, thrombocytopenia, anemia), neurological conditions (epilepsy, basal ganglia disease, focal hand dystonia, blepharospasm), orthostatic hypotension and related autonomic disorders, liver and gallbladder disease, hyperglycemia, open-angle glaucoma, benign prostatic hyperplasia, manic bipolar affective disorder, substance abuse/dependence, and obesity disorders.
- **Drug Interactions**: 100 interactions were recorded. Major-level interactions include **bupropion**, **morphine** and **potassium citrate**. Moderate-level interactions include antidiabetic agents (metformin, pioglitazone, alogliptin, canagliflozin, acarbose, chlorpropamide, albiglutide), anticholinergics (atropine, hyoscyamine, glycopyrronium), epinephrine, clarithromycin, famotidine and loperamide.
- **Relevance to this prediction**: The only literature on the predicted indication points to a retinal toxicity risk with phenothiazines. This would need careful evaluation before any ocular use.

Please refer to the package insert for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). No trials exist, and the single publication describes retinal harm from a related drug rather than benefit. No credible mechanism links perphenazine's receptor pharmacology to inherited retinal dystrophy.

<!-- review:begin us-lic-20261106-perphenazine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-perphenazine-2 -->

**To proceed, the following is needed:**
- A plausible mechanistic rationale and preclinical data supporting benefit in retinal dystrophy
- Evaluation of the retinal toxicity risk of phenothiazines, including perphenazine specifically
- Detailed mechanism of action (MOA) data
- Package insert warnings and contraindications for formal safety screening
- Confirmation of current US marketing availability

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 7 US authorizations are generic (ANDA) tablet products and all are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: perphenazine prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e87e78e-d39c-44fc-95a0-70cdb2a91941) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

