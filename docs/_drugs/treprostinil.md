---
layout: default
title: Treprostinil
parent: Model Prediction Only (L5)
nav_order: 1256
evidence_level: L5
indication_count: 5
last_modified_at: 2026-12-01
description: "Treprostinil: predicted new indication pulmonary arteriovenous malformation (disease) (evidence level L5). Approved use: Pulmonary arterial hypertension"
monitor_inn: "TREPROSTINIL"
predicted_indications: ["pulmonary arteriovenous malformation (disease)", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "malformation syndrome with odontal and/or periodontal component", "Ambras type hypertrichosis universalis congenita"]
---

# Treprostinil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Treprostinil: From Pulmonary Arterial Hypertension to pulmonary arteriovenous malformation (disease)
{: .text-alpha }

## One-Sentence Summary

Treprostinil is a prostacyclin analogue originally used to treat pulmonary arterial hypertension (PAH).
The TxGNN model's top-ranked prediction is **pulmonary arteriovenous malformation**, but it has **0 clinical trials** and **0 publications** behind it. The strongest evidence in the data compiled for this report is for the PAH subgroup **PAH associated with connective tissue disease** (1 placebo-controlled RCT in general PAH, plus a meta-analysis and reviews), which is largely an extension within the approved PAH indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pulmonary arterial hypertension |
| Predicted New Indication | Pulmonary arteriovenous malformation (top-ranked prediction) |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 (top prediction); best among the top 10 predictions is L3 (PAH associated with connective tissue disease) |
| US Market Status | Marketed (active FDA-approved applications: 10 of 12) |
| Number of FDA Applications | 12 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for treprostinil: "Treprostinil is a prostacyclin analogue. The major pharmacologic actions of treprostinil are direct vasodilation of pulmonary and systemic arterial vascular beds and inhibition of platelet aggregation." ([DailyMed: Tyvaso (treprostinil) prescribing information, United Therapeutics Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbc31ab1-a80f-4b50-a3b1-39910b0fb609), label version 2026-04-14; accessed 2026-11-19.) Based on known pharmacology, treprostinil is a prostacyclin (PGI2) analogue. It acts on IP receptors to cause vasodilation, inhibit platelet aggregation, and reduce vascular cell proliferation. Its efficacy in PAH is established.

Most of the top-10 predictions are PAH subgroups (congenital heart disease, chronic hemolytic anemia, schistosomiasis, connective tissue disease, HIV infection). These share the same WHO Group 1 pathophysiology, so the mechanism plausibly carries over. These are better viewed as extensions within the approved indication than as true repurposing.

The top-ranked prediction, pulmonary arteriovenous malformation, is different. Vasodilating a malformation could worsen shunting and hypoxemia, so the mechanistic rationale is weak and potentially harmful. The hair-disorder and developmental-syndrome predictions (ranks 7-10: hypotrichosis simplex of the scalp, congenital hypotrichosis milia, malformation syndrome with odontal/periodontal component, Ambras-type hypertrichosis) have no identified mechanistic link. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for the top-ranked prediction or any of the other top-10 predictions.

## Literature Evidence

The top-ranked prediction (pulmonary arteriovenous malformation) has no related literature. The table below covers the best-supported prediction, PAH associated with connective tissue disease (rank 5).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11897647](https://pubmed.ncbi.nlm.nih.gov/11897647/) | 2002 | RCT | Am J Respir Crit Care Med | 12-week double-blind, placebo-controlled trial of continuous subcutaneous treprostinil in PAH (not CTD-specific) |
| [38378970](https://pubmed.ncbi.nlm.nih.gov/38378970/) | 2024 | Systematic review | Intern Emerg Med | Meta-analysis of RCT subgroup data on PAH treatment in connective tissue disease |
| [15302727](https://pubmed.ncbi.nlm.nih.gov/15302727/) | 2004 | Clinical study | Chest | Efficacy and safety of continuous subcutaneous treprostinil in PAH with connective tissue disease |
| [41594679](https://pubmed.ncbi.nlm.nih.gov/41594679/) | 2026 | Review | Biomolecules | Current therapeutic strategies and future prospects in CTD-PAH |
| [37765060](https://pubmed.ncbi.nlm.nih.gov/37765060/) | 2023 | Review | Pharmaceuticals | Recent advances in treating PAH associated with connective tissue disease |
| [22291467](https://pubmed.ncbi.nlm.nih.gov/22291467/) | 2012 | Review | Drug Des Devel Ther | Therapeutic review of inhaled treprostinil |
| [34462153](https://pubmed.ncbi.nlm.nih.gov/34462153/) | 2021 | Retrospective study | Rev Med Interne | Characteristics and outcomes of CTD-PAH patients treated with prostanoids |

For PAH associated with congenital heart disease (rank 2), supporting data are limited to observational work, for example subcutaneous treprostinil in adult CHD-PAH ([29436381](https://pubmed.ncbi.nlm.nih.gov/29436381/), 2018, Heart, cohort) and long-term continuous prostacyclin therapy ([23890862](https://pubmed.ncbi.nlm.nih.gov/23890862/), 2013, Int J Cardiol, cohort of 8 adults). For PAH associated with HIV infection (rank 6), only general prostanoid reviews are available, with no HIV-specific data.

## US Market Information

Approved indication text was not available in the data.

<!-- review:begin us-lic-20261105-treprostinil-1 -->

> **Review correction (2026-11-05)**: Originally stated: "The drug is marketed in the US, and all nine US authorizations are valid. Approved indication text was not available in the data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-treprostinil-1 -->

<!-- review:begin us-lic-20261106-treprostinil-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Four generic injection ANDAs (Dr. Reddy's, Alembic, Sandoz, Teva) are also listed as cancelled." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-treprostinil-3 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203649 | TREPROSTINIL | SANDOZ | Injectable; intravenous, subcutaneous | Valid |
| ANDA206648 | TREPROSTINIL | TEVA PHARMS USA | Injectable; intravenous, subcutaneous | Valid |
| ANDA208906 | TREPROSTINIL DIOLAMINE | ACTAVIS LABS FL | Tablet, extended release; oral | Valid |
| ANDA210214 | TREPROSTINIL | DR REDDYS | Injectable; intravenous, subcutaneous | Valid |
| ANDA211574 | TREPROSTINIL | ALEMBIC GLOBAL | Injectable; intravenous, subcutaneous | Valid |

Showing 5 of 12 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** kidney disease, pyoureter, liver disease, gallbladder disease, hypotensive disorder, blood coagulation disease, lung disease, obsolete rare pulmonary disease.
- **Drug Interactions:** 100 interactions were recorded. Those rated Moderate include epinephrine, acetylsalicylic acid, SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin), mannitol, glycerin, papaverine, ephedrine, fenfluramine, dexfenfluramine, and sibutramine. Several others (e.g., pantoprazole, omeprazole, lansoprazole, prednisone, simvastatin, potassium chloride) have an unknown severity level.
- Given its antiplatelet effect and the blood coagulation disease flag, bleeding risk with concomitant antithrombotics warrants attention. Vasodilation of a pulmonary vascular malformation may also worsen shunting.

Please refer to the package insert for label warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, pulmonary arteriovenous malformation, has only a model score, no trials or literature, and a mechanistic concern (possible worsening of shunting). The better-supported predictions are PAH subgroups, which are largely covered by the existing PAH indication.

<!-- review:begin us-lic-20261105-treprostinil-2 -->

> **Review correction (2026-11-05)**: Originally stated: "The better-supported predictions are PAH subgroups, which are largely covered by the existing PAH indication. The drug is marketed in the US, and nine US authorizations are valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-treprostinil-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism-of-action data
- For PAH subgroups (CTD-PAH, CHD-PAH): dedicated trials or registry analyses, and confirmation of current US marketing status
- For pulmonary arteriovenous malformation: preclinical or hemodynamic safety data on shunting and oxygenation before any clinical consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "The drug is marketed in the US, and all nine US authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-05 | Removed: "The drug is marketed in the US, and nine US authorizations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Four generic injection ANDAs (Dr. Reddy's, Alembic, Sandoz, Teva) are also listed as cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tyvaso (treprostinil) prescribing information, United Therapeutics Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cbc31ab1-a80f-4b50-a3b1-39910b0fb609) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

