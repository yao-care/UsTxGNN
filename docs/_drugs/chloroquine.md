---
layout: default
title: Chloroquine
parent: Model Prediction Only (L5)
nav_order: 521
evidence_level: L5
indication_count: 4
monitor_inn: "CHLOROQUINE"
predicted_indications: ["rheumatoid factor-positive polyarticular juvenile idiopathic arthritis", "rheumatoid nodulosis", "juvenile chronic polyarthritis", "juvenile idiopathic arthritis"]
last_modified_at: 2026-11-24
description: "Chloroquine: predicted new indication rheumatoid factor-positive polyarticular juvenile idiopathic arthritis (evidence level L5). In the US: 15 FDA applications (5 active), plus 10 OTC monograph/unapproved NDC listings"
---

# Chloroquine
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

## Chloroquine: antimalarial and immunomodulatory 4-aminoquinoline → rheumatoid factor-positive polyarticular juvenile idiopathic arthritis
{: .text-alpha }

## One-Sentence Summary

Chloroquine is an antimalarial and immunomodulatory drug that has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **rheumatoid factor-positive polyarticular juvenile idiopathic arthritis**, with a score of 0.9941.
There are **no registered clinical trials** and only **1 publication** for this disease, and that publication does not study chloroquine, so the evidence is model prediction only.

<!-- review:begin us-lic-20261201m-chloroquine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Chloroquine is an antimalarial and immunomodulatory drug that is already marketed in the United States." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-chloroquine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | rheumatoid factor-positive polyarticular juvenile idiopathic arthritis |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 5 of 15; OTC monograph / unapproved listings: 10) |
| Number of FDA Applications | 15 (active: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for chloroquine: "Chloroquine, a 4-aminoquinoline, is an anti-protozoal agent. The precise mechanism by which chloroquine exhibits activity is not known. Chloroquine, may exert its effect against Plasmodium species by concentrating in the acid vesicles of the parasite and by inhibiting polymerization of heme." ([DailyMed: chloroquine phosphate prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=06c69e2b-211b-4746-9f3a-f86d36520570), label version 2026-10-21; accessed 2026-11-19.) Chloroquine is known as a 4-aminoquinoline whose immunomodulatory effects are generally described as raising lysosomal pH, interfering with antigen processing and presentation, and dampening Toll-like receptor signaling. These effects are the plausible basis for its use in autoimmune arthritis.

Rheumatoid factor-positive polyarticular juvenile idiopathic arthritis is the paediatric form of joint disease that most resembles adult rheumatoid arthritis. The high model score likely reflects that closeness to adult autoimmune arthritis. Mechanistically, the same immune pathways could be relevant in children.

This remains a hypothesis. The only publication retrieved for this specific disease is a cohort study of leflunomide in juvenile idiopathic arthritis, which does not evaluate chloroquine. No chloroquine-specific clinical evidence for this disease was found.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin us-lic-20261106-chloroquine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The local data hold 6 licence records in total, and the list above shows 5 of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-chloroquine-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24334641](https://pubmed.ncbi.nlm.nih.gov/24334641/) | 2014 | Cohort | The Journal of Rheumatology | Long-term, real-life prospective experience with leflunomide in juvenile idiopathic arthritis; chloroquine was not the studied drug |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040516 | CHLOROQUINE PHOSPHATE | IMPAX LABS | Tablet; oral | Valid |
| ANDA080880 | CHLOROQUINE PHOSPHATE | IMPAX LABS | Tablet; oral | Valid |
| ANDA090612 | CHLOROQUINE PHOSPHATE | NATCO PHARMA LTD | Tablet; oral | Valid |
| ANDA091621 | CHLOROQUINE PHOSPHATE | NATCO PHARMA LTD | Tablet; oral | Valid |
| ANDA214756 | CHLOROQUINE PHOSPHATE | COHANCE LIFESCIENCES | Tablet; oral | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were found in the interaction data; examples of those flagged as Major include agalsidase beta, bupropion, cisapride, clarithromycin, dolasetron and granisetron. Several others, such as famotidine, cimetidine, antacids (aluminium hydroxide, calcium carbonate), metronidazole and sulfonylurea or insulin products, are rated Moderate.
- **Population-specific concern**: A published case report describes third-degree atrioventricular block in a patient who had received long-term chloroquine for juvenile arthritis, which is a cardiac safety signal relevant to this population.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on the model score. No clinical trial or chloroquine-specific publication addresses this disease, so the evidence level is L5. Paediatric cardiac and retinal safety concerns add further caution.

**To proceed, the following is needed:**
- Chloroquine-specific clinical or controlled study data in juvenile idiopathic arthritis
- Mechanism-of-action data and package insert warnings and contraindications
- A paediatric safety assessment, including cardiac and retinal toxicity
- A comparison with hydroxychloroquine as the likely more practical option

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The local data hold 6 licence records in total, and the list above shows 5 of them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: chloroquine phosphate prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=06c69e2b-211b-4746-9f3a-f86d36520570) |
| 2026-12-01 | “Chloroquine is an antimalarial and immunomodulatory drug that is alrea…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

