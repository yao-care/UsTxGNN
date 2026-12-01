---
layout: default
title: Enfortumab Vedotin
parent: Model Prediction Only (L5)
nav_order: 653
evidence_level: L5
indication_count: 9
monitor_inn: "ENFORTUMAB VEDOTIN"
predicted_indications: ["leprosy", "multiple endocrine neoplasia", "cytomegalovirus infection", "candidiasis", "cerebral infarction", "HIV infectious disease", "homozygous familial hypercholesterolemia", "malignant catarrh", "infectious bovine rhinotracheitis"]
last_modified_at: 2026-11-24
description: "Enfortumab Vedotin: predicted new indication Leprosy (evidence level L5). In the US: 1 FDA application (1 active)"
---

# Enfortumab Vedotin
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

## Enfortumab Vedotin: Leprosy
{: .text-alpha }

## One-Sentence Summary

Enfortumab vedotin is a Nectin-4-directed antibody-drug conjugate (with an MMAE payload; US brand name PADCEV) used for urothelial carcinoma.
The TxGNN model predicts it may be effective for **leprosy**, but there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction is purely computational.

<!-- review:begin us-lic-20261201s-enfortumab_vedotin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "(with an MMAE payload) marketed as PADCEV for urothelial carcinoma." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-enfortumab_vedotin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Leprosy |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for enfortumab vedotin: "Enfortumab vedotin-ejfv is an ADC. The antibody is a human IgG1 kappa directed against Nectin-4, an adhesion protein located on the surface of cells. The small molecule, MMAE, is a microtubule-disrupting agent, attached to the antibody via a protease-cleavable linker." ([DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed), label version 2026-08-04; accessed 2026-11-19.) Based on known information, enfortumab vedotin is an antibody-drug conjugate that targets Nectin-4 and delivers monomethyl auristatin E (MMAE), a microtubule-disrupting cytotoxic agent. Its efficacy has been established in urothelial carcinoma.

No plausible mechanistic link to leprosy was identified. Leprosy is a *Mycobacterium leprae* infection, and a cytotoxic payload aimed at Nectin-4-expressing tumour cells has no known antibacterial activity. The high TxGNN score is best read as a model output, not as biological support. Immunosuppression and cytotoxicity would also be a safety concern in this setting.

Other top-ranked predictions show the same pattern, with no supporting data or plausible mechanism:
- Multiple endocrine neoplasia (0.9943): Nectin-4 expression in these tumours is not established.
- Cytomegalovirus infection (0.9936): the only linked paper is a case report of an adverse event (esophagitis), not a therapeutic benefit.
- Candidiasis (0.9930): the only linked paper is a pharmacovigilance study of ADC risk signals, not a therapeutic effect.
- Cerebral infarction, HIV infection, homozygous familial hypercholesterolemia, malignant catarrh and infectious bovine rhinotracheitis: all prediction-only. The last two are veterinary diseases and likely ontology-mapping artifacts.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for leprosy.

For reference, the two papers linked to other predicted indications report safety signals, not benefit:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42647281](https://pubmed.ncbi.nlm.nih.gov/42647281/) | 2026 | Case report | Reports (MDPI) | Severe diffuse ulcerative esophagitis after enfortumab vedotin plus pembrolizumab in metastatic urothelial carcinoma (linked to cytomegalovirus infection) |
| [41341429](https://pubmed.ncbi.nlm.nih.gov/41341429/) | 2025 | Pharmacovigilance cohort | Clinical Epidemiology | Real-world FAERS analysis of ADC risk signals in bladder cancer (linked to candidiasis) |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA761137 | PADCEV | ASTELLAS | Injectable; injection | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Antibody-drug conjugate with a cytotoxic payload (MMAE, microtubule inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions (neutropenia is a concern per the payload class) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | CBC with differential, blood glucose (hyperglycemia is a known toxicity), liver and renal function |
| Handling Protection | Follow cytotoxic drug handling regulations |

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the DDI screen. The entries listed are mainly Moderate, and one is Major:
  - **Major**: Clarithromycin
  - **Moderate**: Many antidiabetic agents, including metformin, pioglitazone, acarbose, albiglutide, alogliptin, saxagliptin, linagliptin, dulaglutide, exenatide, canagliflozin, dapagliflozin, empagliflozin, ertugliflozin, and the sulfonylureas (chlorpropamide, acetohexamide, glimepiride, glipizide, glyburide), plus aprepitant.
- Package insert warnings and contraindications were not available in the compiled data. Please refer to the package insert for these.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The leprosy prediction rests only on a model score, with no clinical trials, no literature and no plausible mechanism. The cytotoxic payload also raises safety concerns for an infectious disease. The package insert safety data is missing.

<!-- review:begin us-lic-20261106-enfortumab_vedotin-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US license record is cancelled, and the package insert safety data is missing." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-enfortumab_vedotin-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Any preclinical or clinical evidence linking Nectin-4 or MMAE to *M. leprae* infection
- Confirmation of the current US regulatory status and approved indication text for PADCEV

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "he US license record is cancelled, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed) |
| 2026-12-01 | “marketed as PADCEV” → US brand name PADCEV | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

