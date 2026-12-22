---
layout: default
title: Haloperidol
parent: Model Prediction Only (L5)
nav_order: 767
drugbank_id: DB00502
evidence_level: L5
indication_count: 9
monitor_inn: "HALOPERIDOL"
predicted_indications: ["congenital disorder of glycosylation with defective fucosylation", "retinal dystrophy with or without extraocular anomalies", "hydranencephaly (disease)", "myopia X-linked", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "myopia 26, X-linked, female-limited", "syndromic myopia", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "atypical glycine encephalopathy"]
last_modified_at: 2026-11-24
description: "Haloperidol: predicted new indication Congenital disorder of glycosylation with defective fucosylation (evidence level L5). In the US: 125 FDA applications (34 active)"
---

# Haloperidol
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

## Haloperidol: Congenital disorder of glycosylation with defective fucosylation
{: .text-alpha }

## One-Sentence Summary

Haloperidol is an antipsychotic originally used for psychotic disorders, schizophrenia, schizoaffective disorder and Tourette syndrome.
The TxGNN model (deep learning) predicts it may be effective for **congenital disorder of glycosylation with defective fucosylation**, but **0 clinical trials** and **0 publications** currently support this prediction. It is a TxGNN model signal only and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Congenital disorder of glycosylation with defective fucosylation |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 34 of 125) |
| Number of FDA Applications | 125 (active: 34) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for haloperidol: "The mechanism of action of haloperidol decanoate for the treatment of schizophrenia in adults is unclear. However, its effect in schizophrenia could be mediated through its activity as an antagonist at central dopamine type 2 receptors." ([DailyMed: haloperidol decanoate prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3d011250-a517-4c27-8ce3-d59d441ea61c), label version 2026-11-03; accessed 2026-11-19.) Haloperidol is a typical (first-generation) antipsychotic that acts mainly as a dopamine D2 receptor antagonist. Its efficacy in psychotic disorders and schizophrenia is well established.

No mechanistic link was identified between D2 antagonism and fucosylation pathways. This condition is a rare inherited disorder of protein glycosylation, which is biologically distant from the dopaminergic psychiatric conditions haloperidol treats. The very high score (0.9991, rank 2958 among scored predictions) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as evidence of efficacy.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

The data compiled for this report contain no approved-indication text for these products. The five shown below are the first five of the 10.

<!-- review:begin us-lic-20261105-haloperidol-1 -->

> **Review correction (2026-11-05)**: Originally stated: "All 10 US authorizations are generic applications (ANDAs) and are valid. The data compiled for this report contain no approved-indication text for these products." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-haloperidol-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA070278 | HALOPERIDOL | MYLAN | Tablet; oral | Valid |
| ANDA071130 | HALOPERIDOL | AIPING PHARM INC | Tablet; oral | Valid |
| ANDA071173 | HALOPERIDOL | SCIEGEN PHARMS | Tablet; oral | Valid |
| ANDA071206 | HALOPERIDOL | SANDOZ | Tablet; oral | Valid |
| ANDA071207 | HALOPERIDOL | SANDOZ | Tablet; oral | Valid |

Showing 5 of 125 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The products cover oral tablets and injectable (decanoate) forms.

---

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report, so please refer to the current package insert.

- **Knowledge-graph contraindication signals** (these come from graph relationships, not label text): long QT syndrome and torsades de pointes, epilepsy, basal ganglia disease, dystonia and blepharospasm, liver and gallbladder disease, hypothyroidism, potassium deficiency, hypotensive disorder, neuroleptic malignant syndrome, breast carcinoma, and neutropenia, leukopenia and agranulocytosis (including congenital neutropenia forms).
- **Drug Interactions**: 100 interactions were recorded. Major-level examples include bupropion, morphine, clarithromycin and dolasetron. Many moderate-level interactions were also found, including famotidine, epinephrine, hydrocortisone, amphotericin B, atropine and loperamide.
- **Context-specific concern**: Haloperidol can lower the seizure threshold, so extra caution is needed in conditions with neurological involvement.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no trials, no literature, and no plausible mechanistic link. The drug has notable safety burdens (QT prolongation, seizure threshold, extrapyramidal effects, many interactions).

<!-- review:begin us-lic-20261106-haloperidol-2 -->

> **Review correction (2026-11-06)**: Originally stated: "The US licenses are all cancelled, and the drug has notable safety burdens (QT prolongation, seizure threshold, extrapyramidal effects, many interactions)." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-haloperidol-2 -->

**To proceed, the following is needed:**
- A biological rationale connecting haloperidol to fucosylation or glycosylation pathways, along with its mechanism of action data
- Preclinical evidence (for example, cell or animal models of the disorder)
- Package insert warnings and contraindications for a safety review
- Confirmation of drug availability

It has Phase 3 trial evidence (including a placebo- and haloperidol-controlled trial of olanzapine, NCT00129220) and supportive systematic reviews and a Cochrane review. This is largely an established, guideline-supported use rather than a novel repurposing, and it would be rated L1 with a recommendation of Proceed with Guardrails. The guardrails are extrapyramidal symptoms, QT prolongation, tardive dyskinesia risk, and the large number of drug interactions.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "All 10 US authorizations are generic applications (ANDAs) and are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "he US licenses are all cancelled, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: haloperidol decanoate prescribing information, BluePoint Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3d011250-a517-4c27-8ce3-d59d441ea61c) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

