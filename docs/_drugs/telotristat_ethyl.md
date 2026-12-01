---
layout: default
title: Telotristat Ethyl
parent: Model Prediction Only (L5)
nav_order: 1207
evidence_level: L5
indication_count: 2
monitor_inn: "TELOTRISTAT ETHYL"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)"]
last_modified_at: 2026-11-20
description: "Telotristat Ethyl: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Diarrheal disease"
---

# Telotristat Ethyl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Telotristat Ethyl: From Diarrheal Disease to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Telotristat ethyl was originally used to treat diarrheal disease (US brand name Xermelo).
The TxGNN model predicts it may be effective for **Cauda Equina Syndrome**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the computational model alone.

<!-- review:begin us-lic-20261201s-telotristat_ethyl-1 -->

> **Review correction (2026-12-01)**: Originally stated: "(in the US it was marketed as Xermelo)" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-telotristat_ethyl-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Diarrheal disease |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9938 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 1) |
| Number of FDA Applications | 1 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for telotristat ethyl: "Telotristat, the active metabolite of telotristat ethyl, is an inhibitor of tryptophan hydroxylase, which mediates the rate limiting step in serotonin biosynthesis. The in vitro inhibitory potency of telotristat towards tryptophan hydroxylase is 29 times higher than that of telotristat ethyl." ([DailyMed: Xermelo (telotristat ethyl) prescribing information, TerSera Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4ac9d62-887c-4c8f-b04d-a5f31cec7c86), label version 2026-08-06; accessed 2026-11-19.) Based on general pharmacological knowledge, telotristat ethyl is a tryptophan hydroxylase inhibitor that reduces peripheral serotonin synthesis, which is how it helps control diarrhoea.

No established biological link was identified between lowering peripheral serotonin and cauda equina syndrome. Cauda equina syndrome is a compressive injury of the lumbosacral nerve roots. The drug is not expected to cross the blood-brain barrier appreciably and would not be expected to relieve nerve root compression.

The high score (0.9938) is a computational prediction from the TxGNN model (deep learning) only. It may reflect similarities the model learned between related diseases, such as shared bowel and bladder dysfunction features, not biological evidence or a true therapeutic mechanism. The prediction should be treated as a hypothesis, not as evidence of efficacy.

A second prediction, "obsolete neurogenic bladder (disease)" (score 0.9915), is also at the model-prediction-only stage. Serotonin signalling does play a role in bladder and bowel function, so a speculative link is conceivable, but no supporting data exist. The term is also obsolete in the ontology and should be mapped to a current term (e.g., neurogenic lower urinary tract dysfunction) before any further assessment.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA208794 | XERMELO | TERSERA | Tablet; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the interaction database; the 19 below are the ones listed in the data compiled for this report, all rated Moderate:
  - Corticosteroids: hydrocortisone, triamcinolone, dexamethasone, betamethasone, prednisone
  - Antiemetics and related agents: aprepitant, rolapitant, ondansetron, granisetron
  - Other: bupropion, clarithromycin, saxagliptin, linagliptin, eliglustat, naldemedine, naloxegol, nitisinone, repaglinide, simvastatin, cisapride

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or literature (evidence level L5), and no plausible mechanism links peripheral serotonin reduction to nerve root compression. The model score alone is not enough to justify moving forward.

<!-- review:begin us-lic-20261031-telotristat_ethyl-1 -->

> **Review correction (2026-10-31)**: Originally stated: "The prediction has no supporting clinical trials or literature (evidence level L5), and no plausible mechanism links peripheral serotonin reduction to nerve root compression. The only US authorization is cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-10-31). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261031-telotristat_ethyl-1 -->

**To proceed, the following is needed:**
- Mechanism of action data, and a mechanistic rationale connecting the drug to cauda equina syndrome
- Package insert warnings and contraindications (currently missing, which blocks safety screening)
- Any preclinical or clinical evidence in the predicted indication
- For the neurogenic bladder prediction, remapping to a current disease term and a fresh evidence search
- Clarification of route compatibility for the new indication

<!-- review:begin us-lic-20261106-telotristat_ethyl-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Clarification of the cancelled US market status and route compatibility for the new indication" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-telotristat_ethyl-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-10-31 | Removed: "The only US authorization is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "the cancelled US market status and" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xermelo (telotristat ethyl) prescribing information, TerSera Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4ac9d62-887c-4c8f-b04d-a5f31cec7c86) |
| 2026-12-01 | “was marketed as Xermelo” → US brand name Xermelo | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

