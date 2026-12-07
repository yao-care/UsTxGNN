---
layout: default
title: Memantine
parent: Model Prediction Only (L5)
nav_order: 897
evidence_level: L5
indication_count: 4
monitor_inn: "MEMANTINE"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "kyphoscoliotic heart disease", "migraine with brainstem aura"]
last_modified_at: 2026-12-08
description: "Memantine: predicted new indication Pulmonary hypertension (evidence level L5). In the US: 52 FDA applications (33 active)"
---

# Memantine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Memantine: Pulmonary hypertension
{: .text-alpha }

Note: The data compiled for this report contains no approved-indication text for memantine, so the original indication is not stated in the regulatory data. The framing above reflects memantine's well-known use as an NMDA receptor antagonist. The report focuses on the best-supported prediction, **migraine disorder** (rank 2), rather than the top-scoring one (pulmonary hypertension), because migraine has far stronger evidence.

## One-Sentence Summary

Memantine is an NMDA receptor antagonist whose original indication could not be confirmed from the regulatory data compiled for this report.
The TxGNN model gave **migraine disorder** a score of 0.9952, and the topic is supported by **1 completed Phase 3 trial** and **about 20 publications**, including systematic reviews and a meta-analysis.
The evidence is real but modest in quality: the only Phase 3 trial is small (33 patients) and compares memantine with another drug rather than with placebo.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 (rests on one completed Phase 3 trial; quality is modest) |
| US Market Status | Marketed (active FDA-approved applications: 33 of 52) |
| Number of FDA Applications | 52 (active: 33) |
| Recommended Decision | Hold (research question; larger placebo-controlled trials are needed) |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for memantine: "Persistent activation of central nervous system N-methyl-D-aspartate (NMDA) receptors by the excitatory amino acid glutamate has been hypothesized to contribute to the symptomatology of Alzheimer’s disease. Memantine is postulated to exert its therapeutic effect through its action as a low to moderate affinity uncompetitive (open-channel) NMDA receptor antagonist which binds preferentially to the NMDA receptor-operated cation channels." ([DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e), label version 2026-11-11; accessed 2026-11-19.) Memantine is known as an NMDA receptor antagonist, and the literature gathered for this report is consistent with that.

Migraine is thought to involve glutamatergic hyperexcitability and cortical spreading depression. Blocking NMDA receptors is therefore a plausible way to prevent attacks. Reviews describe higher glutamate levels in migraine patients, especially during attacks. Genetic studies also implicate glutamate-signalling genes.

The link between memantine's original use and migraine is the shared target (NMDA receptors) rather than a similar disease. The evidence base is still limited. One commentary is titled "Memantine for migraine: big promise but little evidence" (PMID 34510445).

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04698525](https://clinicaltrials.gov/study/NCT04698525) | Phase 3 | Completed | 33 | Memantine vs sodium valproate for preventing episodic migraine. Small, active-comparator design, so it cannot show absolute efficacy. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33961371](https://pubmed.ncbi.nlm.nih.gov/33961371/) | 2021 | Meta-analysis of RCTs | Clin Neuropharmacol | Memantine vs placebo in migraine; the authors note efficacy remains controversial |
| [34352118](https://pubmed.ncbi.nlm.nih.gov/34352118/) | 2021 | Systematic review | Headache | Efficacy and safety of memantine for preventing episodic migraine |
| [25159002](https://pubmed.ncbi.nlm.nih.gov/25159002/) | 2014 | Systematic review | Ann Pharmacother | Data on memantine for preventing primary headache disorders |
| [40978493](https://pubmed.ncbi.nlm.nih.gov/40978493/) | 2025 | Network meta-analysis | Front Pharmacol | Comparison of oral migraine preventives in adults aged 18-65 |
| [36869904](https://pubmed.ncbi.nlm.nih.gov/36869904/) | 2023 | Review | Naunyn Schmiedebergs Arch Pharmacol | Memantine and ketamine as potential anti-migraine agents |
| [39467289](https://pubmed.ncbi.nlm.nih.gov/39467289/) | 2024 | Clinical guideline | Ann Intern Med | 2023 VA/DoD guideline on treating and preventing migraine and tension-type headache |
| [17901918](https://pubmed.ncbi.nlm.nih.gov/17901918/) | 2007 | Retrospective study | J Headache Pain | Memantine as migraine prevention in 60 patients at a headache clinic |
| [34510445](https://pubmed.ncbi.nlm.nih.gov/34510445/) | 2021 | Commentary | Headache | "Big promise but little evidence" |
| [29508147](https://pubmed.ncbi.nlm.nih.gov/29508147/) | 2018 | Review | Neurotherapeutics | Glutamate and its receptors as migraine targets |
| [34048395](https://pubmed.ncbi.nlm.nih.gov/34048395/) | 2021 | Review | Continuum | Overview of preventive migraine treatments |

A placebo-controlled RCT in migraine without aura ([PMID 26638119](https://pubmed.ncbi.nlm.nih.gov/26638119/), Headache, 2016) is also in the literature set, but it was retrieved under the brainstem-aura prediction and covers a different migraine subtype.

## US Market Information

No approved-indication text was recorded.

<!-- review:begin us-lic-20261106-memantine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All 13 US authorizations are generic applications (ANDAs) and all are listed as cancelled. No approved-indication text was recorded." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-memantine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090041 | MEMANTINE HYDROCHLORIDE | AMNEAL PHARMS | Tablet; oral | Valid |
| ANDA090043 | MEMANTINE HYDROCHLORIDE | UPSHER SMITH LABS | Tablet; oral | Valid |
| ANDA090048 | MEMANTINE HYDROCHLORIDE | DR REDDYS LABS LTD | Tablet; oral | Valid |
| ANDA090051 | MEMANTINE HYDROCHLORIDE | LUPIN | Tablet; oral | Valid |
| ANDA090058 | MEMANTINE HYDROCHLORIDE | SUN PHARM | Tablet; oral | Valid |

Showing 5 of 52 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Available forms are oral (extended-release capsule, tablet, film-coated tablet, coated tablet) and an oral solution.

## Safety Considerations

- **Knowledge-graph disease associations (not label text)**: The TxGNN knowledge graph links memantine to contraindication edges for liver disease, gallbladder disease and impaired renal function. These should be checked against the actual label.
- **Drug Interactions**: 100 interactions were found in total; the 20 reviewed here are mostly Minor or Moderate. The Moderate ones are anticholinergic or antispasmodic drugs: hyoscyamine, atropine, glycopyrronium, clidinium, dicyclomine, methscopolamine, propantheline, scopolamine, trospium and mepenzolate. Minor interactions include ranitidine, metformin, cimetidine and potassium citrate. Several others (glimepiride, doxycycline, lansoprazole, loperamide, famotidine, aspirin) have an unknown severity level.

Please refer to the package insert for warnings and contraindications. That label information was not available for this report, which blocks formal safety screening.

## Conclusion and Next Steps

**Decision: Hold (Research Question)**

**Rationale:**
Migraine has a plausible mechanism and a completed Phase 3 trial, which gives it a formal L1 grade. In practice the evidence is weak. The trial is small and uses an active comparator, and the literature itself describes the evidence as limited. The other predictions are weaker still:
- **Pulmonary hypertension** (0.9954) is L5. The linked papers concern a different compound (MN-08) or a metabolic topic, so they do not support memantine.
- **Kyphoscoliotic heart disease** (0.9943) has no trials, no literature and no plausible mechanism. It is likely a TxGNN model (deep learning) artifact.
- **Migraine with brainstem aura** (0.9941) is L4. It relies on indirect mechanistic reviews and an RCT in a different subtype.

**To proceed, the following is needed:**
- The FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- Confirmation of the approved original indication and current US market status
- Larger, adequately powered placebo-controlled trials of memantine in migraine prevention
- A close reading of the meta-analysis and systematic reviews (PMIDs 33961371, 34352118) to judge the true effect size and safety

<!-- review:begin us-lic-20261106-memantine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the approved original indication and current US market status, since the drug is marketed with 13 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-memantine-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All 13 US authorizations are generic applications (ANDAs) and all are listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

