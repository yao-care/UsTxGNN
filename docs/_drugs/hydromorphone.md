---
layout: default
title: Hydromorphone
parent: Model Prediction Only (L5)
nav_order: 777
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "HYDROMORPHONE"
predicted_indications: ["pharyngitis", "allergic urticaria", "nasal cavity disease", "acute laryngopharyngitis", "headache disorder", "trigeminal autonomic cephalalgia"]
description: "Hydromorphone: predicted new indication Pharyngitis (evidence level L5). In the US: 30 FDA applications (19 active), plus 3 OTC monograph/unapproved NDC listings"
---

# Hydromorphone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Hydromorphone: Pharyngitis
{: .text-alpha }

## One-Sentence Summary

Hydromorphone is an opioid medicine. Its actual US products are opioid analgesics.
The TxGNN model predicts it may be effective for **Pharyngitis**, but the **3 related clinical trials** are all post-tonsillectomy pain studies and **no publications** directly address pharyngitis.
The strongest signal in the data is for **headache disorder**, where evidence exists but does not favor hydromorphone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pharyngitis |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 19 of 30; OTC monograph / unapproved listings: 3) |
| Number of FDA Applications | 30 (active: 19) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for hydromorphone: "Hydromorphone is a full opioid agonist and is relatively selective for the mu-opioid receptor, although it can bind to other opioid receptors at higher doses. The principal therapeutic action of hydromorphone is analgesia." ([DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d), label version 2026-07-15; accessed 2026-11-19.) Based on known pharmacology, hydromorphone is a mu-opioid receptor agonist that produces central analgesia. In principle it could relieve the pain of an inflamed throat.

The link to the original indications is weak. Pharyngitis is closely related to the common cold and nasopharyngitis, which likely explains the high model score. However, the three trials found are post-tonsillectomy pain studies, not pharyngitis treatment trials. They show opioids are used for pain in a related throat-surgery setting, but they give no evidence that hydromorphone treats the infection or inflammation. Non-opioid analgesics are preferred for routine pharyngitis pain, and the 0.998 score is a computational prediction only.

Other predicted indications rank similarly on score but have even less support:
- **Allergic urticaria, nasal cavity disease, trigeminal autonomic cephalalgia:** no trials or literature. For urticaria, opioids can cause histamine release, so the pharmacology points toward an adverse effect.
- **Acute laryngopharyngitis:** no clinical evidence, and the risks (respiratory depression, dependence) outweigh benefit in a self-limiting condition.
- **Headache disorder:** the only other prediction with trials and literature (see below).

---

## Clinical Trial Evidence

Trials for the top prediction (pharyngitis):

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04230681](https://clinicaltrials.gov/study/NCT04230681) | Early Phase 1 | Completed | 189 | Hydromorphone vs fentanyl for pain control in children after tonsillectomy. Indirect evidence (postoperative pain, not pharyngitis). |
| [NCT05244226](https://clinicaltrials.gov/study/NCT05244226) | Phase 2 | Completed | 66 | Short-acting opioids (fentanyl/hydromorphone) vs methadone for pediatric post-tonsillectomy pain. The study drug is methadone; little relevance. |
| [NCT06576830](https://clinicaltrials.gov/study/NCT06576830) | Phase 4 | Recruiting | 440 | Intraoperative methadone vs short-acting opioids in pediatric tonsillectomy. No results yet; not relevant to pharyngitis. |

Trial for the headache disorder prediction (the most direct comparative data):

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02389829](https://clinicaltrials.gov/study/NCT02389829) | Phase 4 | Completed | 127 | Emergency department RCT of hydromorphone vs prochlorperazine + diphenhydramine for acute migraine. Directly relevant, but a head-to-head comparison against active non-opioid therapy that does not favor hydromorphone. |

---

## Literature Evidence

No literature is available for pharyngitis. The literature below relates to the headache disorder prediction:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29046364](https://pubmed.ncbi.nlm.nih.gov/29046364/) | 2017 | RCT | Neurology | IV prochlorperazine + diphenhydramine vs IV hydromorphone for migraine in the emergency department |
| [34363617](https://pubmed.ncbi.nlm.nih.gov/34363617/) | 2021 | RCT (post hoc analysis) | Headache | Effect of hydromorphone vs prochlorperazine on migraine-associated symptoms |
| [17981511](https://pubmed.ncbi.nlm.nih.gov/17981511/) | 2008 | Cohort (retrospective) | J Pain | Metoclopramide vs hydromorphone for initial emergency department migraine treatment, comparing pain score changes |
| [41321235](https://pubmed.ncbi.nlm.nih.gov/41321235/) | 2026 | Guideline | Headache | 2025 American Headache Society update on parenteral treatment of acute migraine in the emergency department |
| [27300483](https://pubmed.ncbi.nlm.nih.gov/27300483/) | 2016 | Guideline | Headache | Original American Headache Society evidence assessment of parenteral drugs for acute migraine in the emergency department |
| [29461426](https://pubmed.ncbi.nlm.nih.gov/29461426/) | 2018 | Review | Curr Opin Neurol | Review of emergency management of primary headache |
| [39924451](https://pubmed.ncbi.nlm.nih.gov/39924451/) | 2025 | Systematic review/meta-analysis | Addiction | Relative risks of adverse effects across opioid agonist treatments |
| [29516486](https://pubmed.ncbi.nlm.nih.gov/29516486/) | 2018 | Observational | Headache | Opioid-induced "likeability" and "feeling good" were not associated with return ED visits among migraine patients given IV hydromorphone |
| [24948146](https://pubmed.ncbi.nlm.nih.gov/24948146/) | 2015 | Survey analysis | Cephalalgia | Current medication use for acute migraine in US emergency departments compared with 1998 |
| [32781832](https://pubmed.ncbi.nlm.nih.gov/32781832/) | 2020 | Retrospective database analysis | Cephalalgia | Patterns and predictors of opioid use among migraine patients in emergency departments |

---

## US Market Information

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). No approved indication text is available.

<!-- review:begin us-lic-20261106-hydromorphone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 10 valid authorizations. No approved indication text is available for any of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-hydromorphone-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA074653 | HYDROMORPHONE HYDROCHLORIDE | HIKMA | Solution; oral | Valid |
| ANDA076855 | HYDROMORPHONE HYDROCHLORIDE | SPECGX LLC | Tablet; oral | Valid |
| ANDA078228 | HYDROMORPHONE HYDROCHLORIDE | RISING | Injectable; injection | Valid |
| ANDA078261 | HYDROMORPHONE HYDROCHLORIDE | RISING | Injectable; injection | Valid |
| ANDA078439 | HYDROMORPHONE HYDROCHLORIDE | LANNETT | Tablet; oral | Valid |

Showing 5 of 33 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for safety information.

- **Contraindications suggested by the knowledge graph (not label text):** liver failure and liver disease, kidney disease, respiratory failure, epilepsy, adrenal insufficiency (including Addison disease and congenital adrenal hyperplasia), hypothyroidism and myxedema, inflammatory bowel disease and ulcerative colitis, constipation, benign prostatic hyperplasia, hypotensive disorder, sudden cardiac arrest, heart conduction disease, gallbladder disease, substance-related disorder and drug dependence, and butyrylcholinesterase deficiency.
- **Drug interactions:** 100 interactions were found; the first 20 reviewed include several rated Major:
  - Alvimopan
  - Bupropion
  - Morphine
  - Naltrexone
  - Moderate interactions include anticholinergics (atropine, hyoscyamine, glycopyrronium, dicyclomine, trospium), loperamide, cimetidine, naloxone, eluxadoline, antiemetics (dolasetron, palonosetron), cannabinoids (dronabinol, nabilone), and bowel-preparation agents.
- **Literature signals:** the headache-related publications highlight dependence, medication-overuse and rebound headache, and neuropsychiatric effects with opioids.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The pharyngitis prediction rests on a high model score only. The three trials study post-tonsillectomy pain, not pharyngitis, and two of them test methadone. Opioids are not recommended for routine pharyngitis pain.
- The headache disorder prediction has direct trial data (L3), but they show hydromorphone is inferior to non-opioid alternatives, and current guidance recommends against routine opioid use for acute migraine. It is best framed as a research question about safety and place in therapy.

**To proceed, the following is needed:**
- Mechanism of action data and FDA package insert warnings and contraindications (blocking gap for safety screening)
- Trials of hydromorphone in pharyngitis itself, not postoperative pain
- A comparison against standard non-opioid analgesics, with a benefit-risk analysis covering respiratory depression, dependence and medication-overuse headache
- Confirmation of the current US regulatory status

<!-- review:begin us-lic-20261106-hydromorphone-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Confirmation of the current US regulatory status, since 10 valid licenses are listed" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-hydromorphone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 10 valid authorizations for any of them" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "since 10 valid licenses are listed" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

