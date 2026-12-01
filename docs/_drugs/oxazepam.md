---
layout: default
title: Oxazepam
parent: Moderate Evidence (L3-L4)
nav_order: 1001
evidence_level: L3
indication_count: 1
monitor_inn: "OXAZEPAM"
predicted_indications: ["insomnia (disease)"]
last_modified_at: 2026-11-24
description: "Oxazepam: predicted new indication Insomnia (evidence level L3). Approved use: Alcohol withdrawal delirium"
---

# Oxazepam
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **1** 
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

## Oxazepam: From Alcohol Withdrawal Delirium and Anxiety to Insomnia
{: .text-alpha }

## One-Sentence Summary

Oxazepam is a short-acting benzodiazepine originally used for anxiety and alcohol withdrawal delirium.
The TxGNN model predicts it may be effective for **insomnia**,
but there are currently **0 registered clinical trials** and only **2 directly relevant publications** (small clinical studies) supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Alcohol withdrawal delirium; anxiety (US label indication text is not available) |
| Predicted New Indication | Insomnia |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L3 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 23) |
| Number of FDA Applications | 23 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of oxazepam as: GABA-A receptor; anion channel positive allosteric modulator ([ChEMBL CHEMBL568 (oxazepam): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL568), CC BY-SA 3.0; accessed 2026-11-19.) Based on established class pharmacology, oxazepam is a short-acting benzodiazepine that enhances GABA-A receptor-mediated inhibitory neurotransmission, producing anxiolytic and sedative-hypnotic effects.

Anxiety and insomnia frequently occur together, and other benzodiazepines are already used as hypnotics. Enhanced inhibitory signalling is plausibly linked to easier sleep onset and better sleep maintenance. The high TxGNN score is consistent with this class-level reasoning, but it is a computational prediction and not clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Most of the retrieved literature is only loosely related to oxazepam in insomnia. The publications that bear directly on the question are listed first.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6691478](https://pubmed.ncbi.nlm.nih.gov/6691478/) | 1984 | Clinical trial | Am J Psychiatry | In 14 patients with chronic insomnia, oxazepam and flurazepam both improved some polysomnographic sleep measures. Flurazepam caused substantial daytime sleepiness, whereas oxazepam did not. Some rebound effects were noted with oxazepam. |
| [29749262](https://pubmed.ncbi.nlm.nih.gov/29749262/) | 2018 | Randomized clinical trial | Ann Pharmacother | Melatonin compared with oxazepam for anxiety and sleep quality in patients with STEMI after primary PCI. |
| [17317444](https://pubmed.ncbi.nlm.nih.gov/17317444/) | 2007 | Study of hypnotics (labelled as review) | Arch Gerontol Geriatr | Effectiveness and safety of hypnotic drugs for insomnia in 60 people over 70 with comorbid conditions. |
| [29844949](https://pubmed.ncbi.nlm.nih.gov/29844949/) | 2018 | Observational | PeerJ | Potentially inappropriate long-term use of benzodiazepines and z-drugs in older adults. |
| [6139491](https://pubmed.ncbi.nlm.nih.gov/6139491/) | 1983 | Clinical study | JAMA | Withdrawal syndrome after switching from a long-acting to a short-acting benzodiazepine, including oxazepam. |
| [23330992](https://pubmed.ncbi.nlm.nih.gov/23330992/) | 2013 | Review | Expert Opin Drug Metab Toxicol | Pharmacokinetics of anxiolytic drugs. |
| [36340306](https://pubmed.ncbi.nlm.nih.gov/36340306/) | 2022 | Review | J Clin Exp Hepatol | Management of alcohol withdrawal syndrome in patients with alcoholic liver disease. |

The remaining retrieved publications (a paroxetine review in panic disorder, an agomelatine case report, and a review of dementia behavioural symptoms) are not specific to oxazepam or insomnia and are not summarized here.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA071026 | OXAZEPAM | TP ANDA HOLDINGS | Capsule; oral | Valid |
| ANDA071756 | OXAZEPAM | EPIC PHARMA LLC | Capsule; oral | Valid |
| ANDA072253 | OXAZEPAM | ACTAVIS ELIZABETH | Capsule; oral | Valid |
| ANDA218261 | OXAZEPAM | LEADING | Capsule; oral | Valid |
| ANDA070640 | ZAXOPAM | QUANTUM PHARMICS | Capsule; oral | Discontinued in Drugs@FDA |

Showing 5 of 23 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

- **Contraindication-related conditions (from the knowledge graph, not label text)**: anxiety disorder, neurotic disorder, dysthymic disorder, porphyria (including inherited forms), kidney disease, liver disease, gallbladder disease, psychotic and schizophrenia-spectrum disorders, mental disorder, hypotensive disorder, sleep apnea syndromes, congenital central hypoventilation syndrome, respiratory failure, lung disease, substance-related disorder and substance abuse/dependence, personality disorder, and intermittent explosive disorder. These should be verified against the official label.
- **Drug Interactions**: 100 interactions were identified in total. The main ones listed here are:
  - **Major**: morphine, including liposomal morphine (additive central nervous system and respiratory depression is a known concern with opioids).
  - **Moderate**: bupropion, dronabinol, nabilone, metoclopramide, opium, sibutramine, teduglutide.
  - **Minor**: antacids and minerals such as magnesium oxide, magnesium carbonate, magnesium hydroxide, calcium carbonate, aluminum hydroxide and magaldrate.
- Several benzodiazepine-specific concerns also appear in the literature: daytime sleepiness and rebound effects, withdrawal symptoms after switching agents (PMID 6139491), and inappropriate long-term use in older adults (PMID 29844949).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is mechanistically plausible, but direct evidence is limited to one small 1984 comparative study (14 patients) and one trial in a cardiac population where sleep was a secondary outcome. No clinical trials are registered. Safety label data are missing, so the evidence level is L3 and the candidate is best treated as a research question.

<!-- review:begin us-lic-20261105-oxazepam-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Oxazepam is marketed in the US, with all 3 authorizations valid, and safety label data are missing, so the evidence level is L3 and the candidate is best treated as a research question." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-oxazepam-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- A systematic review of benzodiazepines, including oxazepam, for insomnia, and comparison against approved hypnotics
- Confirmation of the current US market status
- A risk assessment for dependence, respiratory depression, and use in older adults

<!-- review:begin us-lic-20261106-oxazepam-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Confirmation of the current US market status (marketed, with 3 of 3 licenses valid)" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-oxazepam-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with all 3 authorizations valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 3 of 3 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data for oxazepam is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL568 (oxazepam): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL568) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

