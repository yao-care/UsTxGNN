---
layout: default
title: Bupropion
parent: High Evidence (L1-L2)
nav_order: 479
drugbank_id: DB01156
evidence_level: L1
indication_count: 10
monitor_inn: "BUPROPION"
predicted_indications: ["attention deficit-hyperactivity disorder", "attention deficit hyperactivity disorder, inattentive type", "faciodigitogenital syndrome", "specific developmental disorder", "chondromyxoid fibroma", "proximal 16p11.2 microdeletion syndrome", "hypervitaminosis", "benign paroxysmal torticollis of infancy", "trigeminal nerve neoplasm", "obsolete hypertelorism (disease)"]
last_modified_at: 2026-11-24
description: "Bupropion: predicted new indication Attention deficit-hyperactivity disorder (evidence level L1). Approved use: Major depressive disorder, anxiety disorder…"
---

# Bupropion
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **10** 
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

## Bupropion: From Depression to Attention Deficit-Hyperactivity Disorder
{: .text-alpha }

## One-Sentence Summary

Bupropion is an antidepressant that is also used for smoking cessation, with original indications that include major depressive disorder, anxiety disorder, and nicotine dependence.
The TxGNN model predicts it may be effective for **Attention Deficit-Hyperactivity Disorder (ADHD)**,
with **6 registered clinical trials** (4 completed, 1 withdrawn, 1 early phase) and **20 publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Major depressive disorder, anxiety disorder, nicotine dependence and related conditions (the listed US licences carry no indication text) |
| Predicted New Indication | Attention deficit-hyperactivity disorder |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L1 |
| US Market Status | Marketed (active FDA-approved applications: 45 of 73) |
| Number of FDA Applications | 73 (active: 45) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for bupropion: "The exact mechanism by which bupropion hydrochloride extended-release tablets (SR) enhances the ability of patients to abstain from smoking is not known but is presumed to be related to noradrenergic and/or dopaminergic mechanisms. Bupropion is a relatively weak inhibitor of the neuronal reuptake of norepinephrine and dopamine, and does not inhibit the reuptake of serotonin." ([DailyMed: Bupropion Hydrochloride Sr (bupropion hydrochloride) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dfb45438-1116-48f2-9bfe-776ebbf1e119), label version 2026-11-11; accessed 2026-11-19.) Based on general pharmacology, bupropion inhibits the reuptake of norepinephrine and dopamine and has no serotonergic activity. This is a general-knowledge link, not one taken from the supplied record.

ADHD is linked to dysfunction of the same noradrenergic and dopaminergic pathways. Established ADHD treatments such as stimulants and atomoxetine act on these pathways. Bupropion's efficacy in depression, together with this catecholaminergic action, gives a plausible reason for improved attention and reduced hyperactivity and impulsivity. The very high TxGNN score is consistent with this overlap.

Other predicted indications are much weaker. The inattentive subtype of ADHD has only indirect evidence (no registered trials of its own). The remaining eight predictions (for example faciodigitogenital syndrome, chondromyxoid fibroma, hypervitaminosis) have no clinical evidence and no plausible mechanistic link. They are model output only and are not pursued here.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00048360](https://clinicaltrials.gov/study/NCT00048360) | Phase 3 | Completed | 162 | 8-week multicentre, randomised, double-blind, placebo-controlled, flexible-dose study of extended-release bupropion (300-450 mg/day) in adults with ADHD; no results summary in the record |
| [NCT00061087](https://clinicaltrials.gov/study/NCT00061087) | Phase 2/3 | Completed | 115 | Treatment of adult ADHD in methadone-maintained patients; randomisation and blinding details not given |
| [NCT00936299](https://clinicaltrials.gov/study/NCT00936299) | Phase 4 | Completed | 105 | Bupropion for ADHD in adolescents with substance use disorder |
| [NCT01270555](https://clinicaltrials.gov/study/NCT01270555) | NA | Completed | 32 | Open study of bupropion SR for ADHD in adults with recent or current substance use disorders |
| [NCT00000268](https://clinicaltrials.gov/study/NCT00000268) | NA | Completed | 32 | Cocaine abuse with attention deficit disorder; limited ADHD-specific evidence |
| [NCT04553263](https://clinicaltrials.gov/study/NCT04553263) | Early Phase 1 | Withdrawn | 0 | Relapse prevention in stimulant use disorder; withdrawn with no participants, so no usable data |

## Literature Evidence

The ten most relevant of the 20 retrieved publications are listed below. Systematic reviews and meta-analyses are ranked first, then bupropion-specific reviews, then the remaining reviews. No randomised trial reports were among the retrieved papers.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28965364](https://pubmed.ncbi.nlm.nih.gov/28965364/) | 2017 | Cochrane review | Cochrane Database Syst Rev | Bupropion for ADHD in adults, as an alternative for people who do not respond to or tolerate stimulants |
| [30097390](https://pubmed.ncbi.nlm.nih.gov/30097390/) | 2018 | Systematic review / network meta-analysis | Lancet Psychiatry | Comparative efficacy and tolerability of ADHD medications across children, adolescents, and adults |
| [33085721](https://pubmed.ncbi.nlm.nih.gov/33085721/) | 2020 | Systematic review / network meta-analysis | PLoS One | Relative effects of pharmacologic treatments for adult ADHD |
| [40203844](https://pubmed.ncbi.nlm.nih.gov/40203844/) | 2025 | Systematic review / network meta-analysis (safety) | Lancet Psychiatry | Comparative cardiovascular safety of ADHD medications (haemodynamics and ECG parameters) |
| [37405312](https://pubmed.ncbi.nlm.nih.gov/37405312/) | 2023 | Review | Health Psychol Res | Bupropion's pharmacology, interactions, and use in depression, ADHD, and smoking cessation |
| [38915262](https://pubmed.ncbi.nlm.nih.gov/38915262/) | 2024 | Review | Expert Rev Neurother | Non-stimulant options for adults with ADHD when stimulants fail or are poorly tolerated |
| [39172673](https://pubmed.ncbi.nlm.nih.gov/39172673/) | 2024 | Review | Am Fam Physician | Overview of ADHD in adults |
| [26601963](https://pubmed.ncbi.nlm.nih.gov/26601963/) | 2016 | Review | Curr Pharm Des | Effects and side effects of ADHD drugs, with bupropion listed among the medications used |
| [17136226](https://pubmed.ncbi.nlm.nih.gov/17136226/) | 2006 | Review | Drugs Today (Barc) | Bupropion profile; main action is dopamine and noradrenaline reuptake inhibition |
| [19023824](https://pubmed.ncbi.nlm.nih.gov/19023824/) | 2008 | Post hoc analysis (inattentive subtype) | Nicotine Tob Res | Smoking cessation by ADHD symptom type in 583 adult smokers treated with bupropion and nicotine patch |

## US Market Information

The records contain no approved-indication text.

<!-- review:begin us-lic-20261106-bupropion-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 13 US licences found are generic applications (ANDAs), and all are cancelled. The records contain no approved-indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-bupropion-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075491 | BUPROPION HYDROCHLORIDE | AUROBINDO PHARMA USA | Tablet; oral | Valid |
| ANDA075584 | BUPROPION HYDROCHLORIDE | PHARMAZONE | Tablet; oral | Valid |
| ANDA075913 | BUPROPION HYDROCHLORIDE | IMPAX LABS | Tablet, extended release; oral | Valid |
| ANDA075914 | BUPROPION HYDROCHLORIDE | IMPAX LABS | Tablet, extended release; oral | Valid |
| ANDA075932 | BUPROPION HYDROCHLORIDE | EPIC PHARMA LLC | Tablet, extended release; oral | Valid |

Showing 5 of 73 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All forms are oral (tablets, including film-coated and extended-release).

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for these.

- **Conditions linked to contraindication in the knowledge graph** (from a drug-disease database, not label text):
  - Neurological and psychiatric: epilepsy; psychotic disorders (schizophreniform, schizoaffective); manic bipolar disorder; anorexia nervosa; bulimia nervosa; anxiety disorder; CNS neoplasm
  - Cardiovascular: hypertension; myocardial infarction
  - Organ disease: liver failure; liver disease; cirrhosis; kidney disease; gallbladder disease
  - Substance use: substance abuse/dependence; opiate dependence
- **Drug interactions:** 100 interactions were found, of which 20 are shown here. Major-level interactions include fentanyl, alfentanil, codeine, dihydrocodeine, tramadol, lidocaine, methylphenidate, hydrocortisone, aldesleukin, and amantadine. Moderate-level interactions include ethanol, alprazolam, nifedipine, hydrochlorothiazide, cetirizine, chlorpheniramine, acebutolol, alfuzosin, alpelisib, and topical abametapir.
- **Additional considerations for this indication:** Bupropion lowers the seizure threshold, and the knowledge graph flags epilepsy, eating disorders, and substance dependence. These conditions often co-occur with ADHD, so patient selection matters. A recent network meta-analysis also examined the cardiovascular safety of ADHD drugs, which is relevant given the hypertension and myocardial infarction flags.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
One completed Phase 3 randomised, placebo-controlled trial (NCT00048360) and one completed Phase 2/3 trial (NCT00061087) support bupropion in adult ADHD. A Cochrane review and several network meta-analyses also address this use. The mechanism is plausible, but the data compiled for this report contain no mechanism-of-action record and no label safety data.

<!-- review:begin us-lic-20261106-bupropion-2 -->

> **Review correction (2026-11-06)**: Originally stated: "The mechanism is plausible, but the data compiled for this report contain no mechanism-of-action record and no label safety data. The US licences are all cancelled, so the drug's regulatory position needs clarification." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-bupropion-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap), especially seizure risk, the boxed warning, and the neuropsychiatric profile
- Detailed mechanism of action data from DrugBank
- Trial results for NCT00048360 and NCT00061087, including the comparator, randomisation and blinding, and efficacy and safety outcomes
- Confirmation of the current US regulatory status
- A patient selection and monitoring plan covering seizure risk, hypertension, cardiovascular disease, eating disorders, and substance use comorbidity
- A review of the major drug interactions, particularly with opioids and methylphenidate, before any combination use

<!-- review:begin us-lic-20261106-bupropion-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the current US regulatory status, since 13 ANDAs are valid and the drug is marketed" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-bupropion-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 13 US licences found are generic applications (ANDAs), and all are cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "The US licences are all cancelled, so the drug's regulatory position needs clarification" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "13 ANDAs are valid and" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bupropion Hydrochloride Sr (bupropion hydrochloride) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dfb45438-1116-48f2-9bfe-776ebbf1e119) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

