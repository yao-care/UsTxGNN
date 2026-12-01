---
layout: default
title: Interferon Gamma-1B
parent: Model Prediction Only (L5)
nav_order: 803
evidence_level: L5
indication_count: 10
monitor_inn: "INTERFERON GAMMA-1B"
predicted_indications: ["heart disease", "Jeune syndrome situs inversus", "orofacial clefting syndrome", "Pierre Robin syndrome associated with a chromosomal anomaly", "disorder of fucoglycosan synthesis", "genetic syndromic Pierre Robin syndrome", "partial deletion of the long arm of chromosome 7", "Laubry-Pezzi syndrome", "partial deletion of the long arm of chromosome 22", "interventricular septum aneurysm"]
last_modified_at: 2026-11-20
description: "Interferon Gamma-1B: predicted new indication Heart disease (evidence level L5). Approved use: Not available in the compiled data"
---

# Interferon Gamma-1B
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

## Interferon Gamma-1b: From an Unspecified Original Indication to Heart Disease
{: .text-alpha }

## One-Sentence Summary

Interferon gamma-1b is a recombinant immune-signalling protein (US brand name Actimmune). The data compiled for this report do not list an original approved indication for it.
The TxGNN model predicts it may be effective for **heart disease**, but there are **0 registered clinical trials** and only **3 loosely related publications**, none of which tests the drug in heart disease. This prediction rests almost entirely on the model score.

<!-- review:begin us-lic-20261201s-interferon_gamma-1b-1 -->

> **Review correction (2026-12-01)**: Originally stated: "(marketed in the US as Actimmune)" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-interferon_gamma-1b-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data (the approved indication text on both license records is empty) |
| Predicted New Indication | Heart disease |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1; OTC monograph / unapproved listings: 10) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for interferon gamma-1b: "Interferons bind to specific cell surface receptors and initiate a sequence of intracellular events that lead to the transcription of interferon-stimulated genes. The three major groups of interferons (alpha, beta, gamma) have partially overlapping biological activities that include immunoregulation such as increased resistance to microbial pathogens and inhibition of cell proliferation." ([DailyMed: Actimmune (interferon gamma-1b) prescribing information, Horizon Therapeutics USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5d0b1256-1981-4519-94f4-a4a2f98bd8a3), label version 2026-03-30; accessed 2026-11-19.) Based on general knowledge, interferon gamma-1b is an immunomodulatory cytokine that activates macrophages and supports defence against intracellular pathogens, including mycobacteria. This is background knowledge, not data supplied with this report.

The link to heart disease is weak. None of the three retrieved publications tests the drug in a cardiac condition:

- A systematic review of interventions in Friedreich ataxia, a disease that can involve cardiomyopathy.
- A six-minute-walk test validation study in idiopathic pulmonary fibrosis, which is not drug-related.
- A case report of *Mycobacterium chimaera* prosthetic endocarditis.

The only plausible bridge is infective endocarditis, where macrophage activation could matter, but this is speculative. The very high TxGNN score (0.99993) is a model output, not clinical evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37180421](https://pubmed.ncbi.nlm.nih.gov/37180421/) | 2022 | Systematic review | Therapeutic Advances in Rare Disease | Summarises efficacy and safety of interventions in Friedreich ataxia; only indirectly linked to cardiac disease |
| [31020218](https://pubmed.ncbi.nlm.nih.gov/31020218/) | 2018 | Case report | European Heart Journal. Case Reports | Successful treatment of *M. chimaera* prosthetic endocarditis (first Spanish case); not an interferon gamma study |
| [21131468](https://pubmed.ncbi.nlm.nih.gov/21131468/) | 2011 | Validation study | American Journal of Respiratory and Critical Care Medicine | Validates the six-minute-walk test in idiopathic pulmonary fibrosis; not drug-related |

None of these publications evaluates interferon gamma-1b in heart disease.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA103836 | ACTIMMUNE | HORIZON THERAPEUTICS IRELAND DAC | Vial; single-use | Valid |
| NDC 17089-378 | GUNA-INF GAMMA | Guna spa | Solution/ drops | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 17089-405 | GAMMA -12 | Guna spa | Solution/ drops | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 17089-076 | CITOMIX | Guna spa | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 17089-237 | GUNA-REACT | Guna spa | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Drug Interactions**: 57 interactions were recorded. Main examples:
  - **Major**: bupropion, deferiprone, iohexol, iopamidol, samarium (153Sm) lexidronam.
  - **Moderate**: warfarin, dicoumarol, theophylline, aminophylline, oxtriphylline, roflumilast, naltrexone, chloramphenicol, avatrombopag, palifermin, strontium chloride Sr-89, lindane, and bowel-preparation products (picosulfuric acid, sodium sulfate, polyethylene glycol with electrolytes).

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials and no literature that tests interferon gamma-1b in heart disease. The high TxGNN score is not supported by mechanistic or clinical evidence. In addition, label safety information is missing.

<!-- review:begin us-lic-20261106-interferon_gamma-1b-1 -->

> **Review correction (2026-11-06)**: Originally stated: "In addition, the US licenses are cancelled and label safety information is missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-interferon_gamma-1b-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening).
- Mechanism-of-action data for interferon gamma-1b.
- The original approved indication, to assess its relationship to the predicted one.
- Targeted literature and trial searches for interferon gamma in specific cardiac conditions (for example infective endocarditis or cardiomyopathy).
- Clarification of which heart disease subtype is intended, since "heart disease" is very broad.

---

*Note: Other predicted indications (for example Jeune syndrome with situs inversus, orofacial clefting syndrome, and several chromosomal deletion syndromes) had no clinical or literature support and were also rated Hold. The literature retrieved for "disorder of fucoglycosan synthesis" reflects interferon gamma-1b in general (mainly idiopathic pulmonary fibrosis and Friedreich ataxia), not that disorder.*

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "the US licenses are cancelled and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actimmune (interferon gamma-1b) prescribing information, Horizon Therapeutics USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5d0b1256-1981-4519-94f4-a4a2f98bd8a3) |
| 2026-12-01 | “marketed in the US as Actimmune” → US brand name Actimmune | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

