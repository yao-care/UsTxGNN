---
layout: default
title: Lonafarnib
parent: Model Prediction Only (L5)
nav_order: 868
evidence_level: L5
indication_count: 1
monitor_inn: "LONAFARNIB"
predicted_indications: ["leprosy"]
last_modified_at: 2026-11-20
description: "Lonafarnib: predicted new indication Leprosy (evidence level L5). Approved use: Not stated in the data compiled for this report"
---

# Lonafarnib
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

## Lonafarnib: From Progeria (Original Approval) to Leprosy
{: .text-alpha }

## One-Sentence Summary

Lonafarnib is an oral farnesyltransferase inhibitor (US brand name Zokinvy, NDA213969).
The TxGNN model predicts it may be effective for **leprosy**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on model output alone.

<!-- review:begin us-lic-20261201s-lonafarnib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Lonafarnib is an oral farnesyltransferase inhibitor, marketed in the US as Zokinvy (NDA213969)." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-lonafarnib-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the license record has no indication text) |
| Predicted New Indication | Leprosy |
| TxGNN Prediction Score | 0.9914 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Lonafarnib is a farnesyltransferase inhibitor (FTI). It blocks farnesylation, a protein modification that anchors certain proteins to cell membranes. According to the Mechanism of Action section of the FDA-approved prescribing information for lonafarnib: "Lonafarnib inhibits farnesyltransferase to prevent farnesylation and subsequent accumulation of progerin and progerin-like proteins in the inner nuclear membrane." ([DailyMed: Zokinvy (lonafarnib) prescribing information, Sentynl Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97391d0c-943e-4c5a-8423-68e163aa7f50), label version 2025-07-02; accessed 2026-11-19.) This description is general pharmacological knowledge, not drawn from the supplied data.

The data compiled for this report does not establish a direct mechanistic link between lonafarnib and *Mycobacterium leprae* infection. One speculative hypothesis is that host prenylated small GTPases (Ras/Rho family), which are involved in macrophage function, phagocytosis and inflammatory signaling, could be modulated. No evidence in the record supports this. The high TxGNN score (0.9914) is a model-based prediction only and should not be read as clinical evidence. The model's rank for this prediction is 18,762, which further suggests treating it with caution.

The original indication is not recorded in the data, so the relationship between the original and predicted indications cannot be assessed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA213969 | ZOKINVY | SENTYNL THERAPS INC | Capsule; oral | Valid |

<!-- licenses:end -->

## Cytotoxicity

Lonafarnib has been studied in oncology, but it is not classified here as a conventional cytotoxic drug, and the compiled record contains no antineoplastic classification or toxicity data. Please refer to the package insert warnings and precautions.

## Safety Considerations

- **Drug Interactions**: The interaction query returned 100 interacting drugs. The 20 entries shown include many Major-level interactions:
  - Major: loperamide, aprepitant, triamcinolone, dexamethasone, budesonide, cimetidine, clarithromycin, eliglustat, naloxegol.
  - Moderate: hydrocortisone, omeprazole, betamethasone, chlorpropamide, saxagliptin, empagliflozin, oxandrolone, naldemedine, and the ophthalmic forms of hydrocortisone, dexamethasone and prednisolone.
  - Many of the Major interactions involve corticosteroids or drugs metabolized through common pathways, so concomitant medications need careful review.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The leprosy prediction has no supporting clinical trials or literature (evidence level L5), and no mechanistic link to *M. leprae* is established. The package insert safety data is missing, which blocks safety screening.

<!-- review:begin us-lic-20261106-lonafarnib-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US license is also cancelled, and the package insert safety data is missing, which blocks safety screening." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lonafarnib-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (download from the FDA website)
- Mechanism of action data (for example, from DrugBank)
- Preclinical or mechanistic studies testing whether farnesyltransferase inhibition affects *M. leprae* infection or host macrophage response
- A literature and trial search specific to leprosy
- Route compatibility assessment against the oral capsule form
- A review of the high number of major drug interactions for the likely leprosy treatment setting

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "he US license is also cancelled, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zokinvy (lonafarnib) prescribing information, Sentynl Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97391d0c-943e-4c5a-8423-68e163aa7f50) |
| 2026-12-01 | “marketed in the US as Zokinvy” → US brand name Zokinvy | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

