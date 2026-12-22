---
layout: default
title: Prucalopride
parent: Model Prediction Only (L5)
nav_order: 1097
drugbank_id: DB06480
evidence_level: L5
indication_count: 10
monitor_inn: "PRUCALOPRIDE"
predicted_indications: ["hypoalphalipoproteinemia", "homozygous familial hypercholesterolemia", "duodenal ulcer (disease)", "oral candidiasis", "obsolete familial combined hyperlipidemia", "amyloidosis (disease)", "strongyloidiasis", "HIV infectious disease", "primary amyloidosis", "acquired amyloid peripheral neuropathy"]
last_modified_at: 2026-11-24
description: "Prucalopride: predicted new indication Hypoalphalipoproteinemia (evidence level L5). Approved use: Constipation disorder"
---

# Prucalopride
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

## Prucalopride: From Constipation Disorder to Hypoalphalipoproteinemia
{: .text-alpha }

## One-Sentence Summary

Prucalopride is a selective 5-HT4 receptor agonist that was originally used to treat chronic constipation.
The TxGNN model predicts it may be effective for **Hypoalphalipoproteinemia** (low HDL cholesterol), but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Constipation disorder |
| Predicted New Indication | Hypoalphalipoproteinemia |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 18 of 20) |
| Number of FDA Applications | 20 (active: 18) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for prucalopride: "Prucalopride, a selective serotonin type 4 (5-HT 4 ) receptor agonist, is a gastrointestinal (GI) prokinetic agent that stimulates colonic peristalsis (high-amplitude propagating contractions [HAPCs]), which increases bowel motility. Prucalopride was devoid of effects mediated via 5-HT 2A, 5-HT 2B, 5-HT 3, motilin or CCK-A receptors in vitro at concentrations exceeding 5-HT 4 receptor affinity by 150-fold or greater." ([DailyMed: Motegrity (prucalopride) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bca1e4c6-4b2b-4876-8ab3-654629c4ff1b), label version 2025-07-17; accessed 2026-11-19.) Based on known pharmacology, prucalopride is a selective 5-HT4 receptor agonist that enhances gut motility, and its efficacy in constipation is established.

For the top prediction, hypoalphalipoproteinemia, no mechanistic link can be identified. 5-HT4 agonism acts on gut motility and has no known role in HDL metabolism or ApoA-I regulation. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions are similarly weak. Homozygous familial hypercholesterolemia, obsolete familial combined hyperlipidemia, oral candidiasis, strongyloidiasis, HIV infection and acquired amyloid peripheral neuropathy have no plausible mechanism and no supporting evidence. Duodenal ulcer is speculative, because prucalopride is neither acid-suppressive nor mucosal-protective.

The only predictions with some indirect rationale are **amyloidosis** and **primary amyloidosis**. Amyloid infiltration of the gut can cause dysmotility and chronic intestinal pseudo-obstruction, where a prokinetic could relieve symptoms. This would be symptomatic benefit only, not disease modification. Amyloid-related autonomic dysfunction may also limit response.

## Clinical Trial Evidence

Currently no related clinical trials registered for hypoalphalipoproteinemia, nor for any of the other nine top-ranked predicted indications.

## Literature Evidence

Currently no related literature available for hypoalphalipoproteinemia.

For the amyloidosis-related predictions, the following papers were retrieved. Neither tests prucalopride, so they provide context only:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40376135](https://pubmed.ncbi.nlm.nih.gov/40376135/) | 2025 | Case report | Cureus | A 61-year-old man with amyloidosis presenting as chronic intestinal pseudo-obstruction after repeated hospitalizations and laparotomies without a diagnosis |
| [34231480](https://pubmed.ncbi.nlm.nih.gov/34231480/) | 2021 | Cohort/Review | Turk J Gastroenterol | Specific GI motility disorders (gastroparesis, pseudo-obstruction, colonic inertia) are often misdiagnosed as functional GI disorders in the early stage |

## US Market Information

The drug has been marketed (current status: see the Quick Overview and the table under US Market Information). The data compiled for this report contain no approved indication text.

<!-- review:begin us-lic-20261106-prucalopride-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed, with 13 valid licenses. The data compiled for this report contain no approved indication text." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-prucalopride-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA217662 | PRUCALOPRIDE SUCCINATE | HIKMA | Tablet; oral | Valid |
| ANDA218056 | PRUCALOPRIDE SUCCINATE | ZYDUS LIFESCIENCES | Tablet; oral | Valid |
| ANDA218177 | PRUCALOPRIDE SUCCINATE | MSN | Tablet; oral | Valid |
| ANDA218295 | PRUCALOPRIDE SUCCINATE | ALKEM LABS LTD | Tablet; oral | Valid |
| ANDA218492 | PRUCALOPRIDE SUCCINATE | NOVITIUM PHARMA | Tablet; oral | Valid |

Showing 5 of 20 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (not label text): ulcerative colitis, inflammatory bowel disease and intestinal perforation.
- **Drug Interactions**: 98 interactions are recorded. Examples include:
  - Moderate: aclidinium, atropine, benzatropine, biperiden, clidinium, glycopyrronium and hyoscyamine (anticholinergics, which oppose the prokinetic effect); levonorgestrel, norethisterone and ethinylestradiol (hormonal agents).
  - Minor: nifedipine, afatinib, alpelisib, amiodarone, cobicistat, captopril, diltiazem, spironolactone, carvedilol and conivaptan.
- The large interaction count would need attention in polypharmacy settings such as HIV treatment.

<!-- review:begin us-lic-20261106-prucalopride-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Eight further ANDAs from Zydus, Apotex, Ajanta, Hikma, Sandoz, Cipla, ANI and SpecGx are also recorded as cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-prucalopride-1 -->

Package insert warnings and contraindications were not available, so please refer to the package insert for the complete safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, hypoalphalipoproteinemia, has no identifiable mechanistic link, no clinical trials and no literature (L5, model prediction only). The amyloidosis-related predictions have only indirect, symptomatic rationale and could be treated as research questions rather than development candidates.

<!-- review:begin us-lic-20261106-prucalopride-3 -->

> **Review correction (2026-12-01)**: Originally stated: "The top prediction, hypoalphalipoproteinemia, has no identifiable mechanistic link, no clinical trials and no literature (L5, model prediction only). The drug is marketed, with 13 valid US licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-prucalopride-3 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Evidence of a biological link between 5-HT4 agonism and HDL metabolism, or a re-ranking toward more plausible indications
- For the amyloidosis-related GI dysmotility, a focused literature search and a feasibility assessment of symptomatic prokinetic use
- Clarification of the US market status

<!-- review:begin us-lic-20261112-prucalopride-1 -->

> **Review correction (2026-11-12)**: Originally stated: ", since 13 licenses are shown as valid" Removed: the number or status of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261112-prucalopride-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Eight further ANDAs from Zydus, Apotex, Ajanta, Hikma, Sandoz, Cipla, ANI and SpecGx are also recorded as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 13 valid US licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-12 | Removed: "since 13 licenses are shown as valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Motegrity (prucalopride) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bca1e4c6-4b2b-4876-8ab3-654629c4ff1b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

