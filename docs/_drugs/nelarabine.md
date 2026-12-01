---
layout: default
title: Nelarabine
parent: Model Prediction Only (L5)
nav_order: 960
evidence_level: L5
indication_count: 1
monitor_inn: "NELARABINE"
predicted_indications: ["relapsing-remitting multiple sclerosis"]
last_modified_at: 2026-11-24
description: "Nelarabine: predicted new indication Relapsing-remitting multiple sclerosis (evidence level L5). In the US: 11 FDA applications (11 active)"
---

# Nelarabine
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

## Nelarabine: Relapsing-remitting multiple sclerosis
{: .text-alpha }

## One-Sentence Summary

Nelarabine was originally used to treat T-cell acute lymphoblastic leukemia and T-lymphoblastic lymphoma.
The TxGNN model predicts it may be effective for **relapsing-remitting multiple sclerosis**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on model output and mechanistic analogy alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Relapsing-remitting multiple sclerosis |
| TxGNN Prediction Score | 0.9943 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 11 of 11) |
| Number of FDA Applications | 11 (active: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for nelarabine: "Nelarabine is a prodrug of the deoxyguanosine analogue 9-β- D -arabinofuranosylguanine (ara-G), a nucleoside metabolic inhibitor. Nelarabine is demethylated by ADA to ara-G, mono-phosphorylated by deoxyguanosine kinase and deoxycytidine kinase, and subsequently converted to the active 5’-triphosphate, ara-GTP." ([DailyMed: Arranon (nelarabine) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f9051de-5c4d-4c0f-8c19-e15214498cca), label version 2025-03-31; accessed 2026-11-19.) Based on known pharmacology, nelarabine is a prodrug of ara-G, a deoxyguanosine analog. It is converted to ara-GTP and incorporated into DNA, causing preferential cytotoxicity in T-lymphoblasts.

Relapsing-remitting multiple sclerosis is driven in part by pathogenic autoreactive lymphocytes. Selectively depleting lymphocytes is the same rationale behind cladribine, a purine analog approved for MS. This gives the prediction a plausible mechanistic basis.

However, this link is inferred by analogy and from the high TxGNN score (0.9943), not from direct evidence. A major concern is that nelarabine carries a boxed warning for severe neurologic toxicity (somnolence, neuropathy, demyelination, Guillain-Barré-like syndromes). This is a serious problem in a demyelinating CNS disease and may argue against use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

Approved indication text was not available in the compiled data.

<!-- review:begin us-lic-20261106-nelarabine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The 10 US authorizations are all injectable products and all currently have cancelled status. Approved indication text was not available in the compiled data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nelarabine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA212605 | NELARABINE | GLAND | Injectable; intravenous | Valid |
| ANDA214809 | NELARABINE | SHORLA | Injectable; intravenous | Valid |
| ANDA215037 | NELARABINE | ZYDUS PHARMS | Injectable; intravenous | Valid |
| ANDA215057 | NELARABINE | NEXUS | Injectable; intravenous | Valid |
| ANDA216038 | NELARABINE | MEITHEAL | Injectable; intravenous | Valid |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (purine nucleoside analog / antimetabolite) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count, liver and renal function, bilirubin, and neurologic status |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Contraindication signals (knowledge graph, not label text)**: Liver failure, epilepsy, thrombocytopenia, neutropenia, agranulocytosis, peripheral nervous system disease, peripheral neuropathy, anemia, macrocytic anemia, hyperbilirubinemia (including hereditary forms and Gilbert syndrome), impaired renal function, learning disability, intellectual disability, demyelinating disease, and inflammatory demyelinating polyradiculoneuropathy. The demyelinating disease signals are particularly relevant to multiple sclerosis.
- **Drug Interactions**: 100 interactions were found in total. Major-level interactions in the data shown include bupropion, deferiprone, iopamidol, iohexol, and samarium (153Sm) lexidronam. Moderate-level interactions include metronidazole, tinidazole, secnidazole, benznidazole, chloroquine, hydroxychloroquine, disulfiram, rosuvastatin, simvastatin, palifermin, strontium chloride Sr-89, lindane, and bowel preparations (picosulfuric acid, sodium sulfate, polyethylene glycol with electrolytes).
- **Boxed warning (from pharmacological knowledge, not the compiled data)**: Severe neurologic toxicity. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or literature (evidence level L5). Nelarabine's known neurotoxicity, including demyelination, and the knowledge-graph contraindication with demyelinating disease run directly against use in multiple sclerosis.

<!-- review:begin us-lic-20261106-nelarabine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is currently marketed in the US, with 10 of 10 licenses valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-nelarabine-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data to support the mechanistic link analysis
- Preclinical evidence (for example, an EAE model) showing benefit in autoimmune demyelination
- A neurotoxicity risk assessment specific to a demyelinating CNS disease population
- Comparison against cladribine, which has an established MS indication and a more suitable safety profile
- Route and formulation compatibility assessment (nelarabine is injectable only)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The 10 US authorizations are all injectable products and all currently have cancelled status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 10 of 10 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Arranon (nelarabine) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0f9051de-5c4d-4c0f-8c19-e15214498cca) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

