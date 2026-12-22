---
layout: default
title: Rivastigmine
parent: Model Prediction Only (L5)
nav_order: 1131
drugbank_id: DB00989
evidence_level: L5
indication_count: 1
monitor_inn: "RIVASTIGMINE"
predicted_indications: ["glaucoma"]
last_modified_at: 2026-11-24
description: "Rivastigmine: predicted new indication Glaucoma (evidence level L5). In the US: 19 FDA applications (14 active)"
---

# Rivastigmine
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

## Rivastigmine: Glaucoma
{: .text-alpha }

## One-Sentence Summary

Rivastigmine is a cholinesterase inhibitor originally used to treat Alzheimer's disease and related dementias.
The TxGNN model predicts it may be effective for **glaucoma**,
but currently there are **0 registered clinical trials** and only **3 publications** (one animal study, two reviews) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Glaucoma |
| TxGNN Prediction Score | 0.9927 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 19) |
| Number of FDA Applications | 19 (active: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for rivastigmine: "Although the precise mechanism of action of rivastigmine is unknown, it is thought to exert its therapeutic effect by enhancing cholinergic function. This is accomplished by increasing the concentration of acetylcholine through reversible inhibition of its hydrolysis by cholinesterase." ([DailyMed: rivastigmine tartrate prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=52781229-ee82-43f9-a113-4419a611978d), label version 2025-11-11; accessed 2026-11-19.) Based on the known pharmacology of the drug class, rivastigmine inhibits both acetylcholinesterase and butyrylcholinesterase, which raises acetylcholine levels. Its efficacy in Alzheimer's disease comes from this cholinergic enhancement in the brain.

In the eye, higher acetylcholine acting on muscarinic receptors can contract the ciliary muscle and increase outflow through the trabecular meshwork, which lowers intraocular pressure (IOP). This is how established cholinergic agents such as pilocarpine and physostigmine work. A 2000 rabbit study found that topical rivastigmine lowered IOP, and a 2024 systems-genetics review supports a general cholinergic mechanism for IOP reduction.

Note that this link rests on class pharmacology and animal data, not on human glaucoma data. The very high TxGNN score is a computational prediction and does not count as clinical evidence. Also, the original forms of rivastigmine (oral capsules and transdermal patches) are designed for systemic delivery; a topical ocular formulation would be a new development, and route compatibility has not been assessed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10673128](https://pubmed.ncbi.nlm.nih.gov/10673128/) | 2000 | Preclinical animal study (rabbit) | J Ocul Pharmacol Ther | Topical rivastigmine, a selective acetylcholinesterase inhibitor, lowered intraocular pressure in normotensive rabbits |
| [39130374](https://pubmed.ncbi.nlm.nih.gov/39130374/) | 2024 | Review / computational systems genetics | Front Mol Biosci | Cholinergic signalling through M3 muscarinic receptors in the anterior eye regulates IOP; existing agonists are limited by systemic cholinergic side effects |
| [27967267](https://pubmed.ncbi.nlm.nih.gov/27967267/) | 2017 | Review | Expert Opin Ther Pat | Patent review of acetylcholinesterase inhibitors and reactivators; mild AChE inhibition has therapeutic relevance in Alzheimer's disease, myasthenia gravis and glaucoma |

## US Market Information

The data compiled for this report contain no approved-indication text.

<!-- review:begin us-lic-20261106-rivastigmine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Nine US authorizations are valid. The data compiled for this report contain no approved-indication text for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-rivastigmine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077129 | RIVASTIGMINE TARTRATE | WATSON LABS | Capsule; oral | Valid |
| ANDA077130 | RIVASTIGMINE TARTRATE | DR REDDYS LABS INC | Capsule; oral | Valid |
| ANDA090879 | RIVASTIGMINE TARTRATE | ORBION PHARMS | Capsule; oral | Valid |
| ANDA091689 | RIVASTIGMINE TARTRATE | ALEMBIC PHARMS LTD | Capsule; oral | Valid |
| ANDA203148 | RIVASTIGMINE TARTRATE | MACLEODS PHARMS LTD | Capsule; oral | Valid |

Showing 5 of 19 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** epilepsy, basal ganglia disease, focal hand dystonia, blepharospasm, chronic obstructive pulmonary disease, asthma (including intrinsic and allergic forms), diarrheal disease, sudden cardiac arrest, heart conduction disease, sick sinus syndrome, atrioventricular block, anorexia nervosa, active peptic ulcer disease, urinary tract obstruction, and parkinsonian disorder / Parkinson disease. These reflect contraindication relationships in the knowledge graph and should be verified against the official label.
- **Drug Interactions:** 100 interactions were found in the DDI database. One is rated **Major**: **bupropion**. Many others are rated Moderate, including:
  - Anticholinergics and antispasmodics: atropine, hyoscyamine, glycopyrronium, clidinium, dicyclomine, trospium, mepenzolate
  - Acid reducers: famotidine, ranitidine, cimetidine
  - Antibiotics: clarithromycin, levofloxacin, metronidazole
  - Others: loperamide, dolasetron, palonosetron, and bowel-preparation agents (picosulfuric acid, polyethylene glycol, sodium sulfate)

Please refer to the package insert for official warnings and contraindications, which were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The glaucoma prediction is mechanistically plausible and supported by one rabbit study, but there are no human data or registered trials, and the evidence level is L4. The high TxGNN score is not clinical evidence. Label safety data are also missing.

<!-- review:begin us-lic-20261106-rivastigmine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Label safety data are also missing, although the drug is marketed in the US with nine valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-rivastigmine-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism-of-action data from DrugBank
- Assessment of an ocular formulation and route, including ocular and systemic safety, given the cholinergic adverse effects and the contraindication flags above
- Confirmatory preclinical work and, if supportive, an early-phase human IOP study
- Review of the bupropion interaction and other cholinergic or anticholinergic combinations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Nine US authorizations are valid. for any of them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with nine valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: rivastigmine tartrate prescribing information, American Health Packaging](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=52781229-ee82-43f9-a113-4419a611978d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

