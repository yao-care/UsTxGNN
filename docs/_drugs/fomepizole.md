---
layout: default
title: Fomepizole
parent: Model Prediction Only (L5)
nav_order: 734
evidence_level: L5
indication_count: 1
monitor_inn: "FOMEPIZOLE"
predicted_indications: ["sclerosing cholangitis"]
last_modified_at: 2026-11-20
description: "Fomepizole: predicted new indication Sclerosing cholangitis (evidence level L5). Approved use: No approved indication text is available in the US license records (g…"
---

# Fomepizole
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

## Fomepizole: From Ethylene Glycol/Methanol Poisoning to Sclerosing Cholangitis
{: .text-alpha }

## One-Sentence Summary

Fomepizole is an injectable alcohol dehydrogenase inhibitor, known as an antidote for ethylene glycol and methanol poisoning.
The TxGNN model predicts it may be effective for **sclerosing cholangitis**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | No approved indication text is available in the US license records (general pharmacology: antidote for ethylene glycol and methanol poisoning) |
| Predicted New Indication | Sclerosing cholangitis |
| TxGNN Prediction Score | 0.9928 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 6) |
| Number of FDA Applications | 6 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fomepizole: "Fomepizole is a competitive inhibitor of alcohol dehydrogenase. Alcohol dehydrogenase catalyzes the oxidation of ethanol to acetaldehyde. Alcohol dehydrogenase also catalyzes the initial steps in the metabolism of ethylene glycol and methanol to their toxic metabolites." ([DailyMed: fomepizole prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1dea37fd-ec17-416e-b28e-980a87d49e1a), label version 2023-10-26; accessed 2026-11-19.) Based on general pharmacology, fomepizole is a competitive inhibitor of alcohol dehydrogenase and is used as an antidote in ethylene glycol and methanol poisoning.

Sclerosing cholangitis is a chronic, cholestatic, immune-mediated biliary disease. No plausible mechanistic link between alcohol dehydrogenase inhibition and this disease can be established from the available data. One speculative route is alcohol dehydrogenase-mediated metabolism or oxidative stress in the biliary epithelium, but nothing in the data supports it, so it should not be treated as a finding.

The score is very high and has no corroboration. It may reflect TxGNN model (deep learning) artifacts and should be verified before any further work.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA078368 | FOMEPIZOLE | AM REGENT | Injectable; injection | Valid |
| ANDA078537 | FOMEPIZOLE | NAVINTA LLC | Injectable; injection | Valid |
| ANDA078639 | FOMEPIZOLE | MYLAN INSTITUTIONAL | Injectable; injection | Valid |
| ANDA216791 | FOMEPIZOLE | GLAND | Injectable; injection | Valid |
| ANDA079033 | FOMEPIZOLE | MYLAN INSTITUTIONAL | Injectable; injection | Discontinued in Drugs@FDA |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text)**: kidney disease, pyoureter, liver disease, gallbladder disease. These come from drug-disease contraindication edges in the TxGNN knowledge graph and need verification against the package insert. Liver and gallbladder disease are especially relevant to a biliary indication.
- **Drug Interactions**: **Ethanol**, Major severity. This is expected, since fomepizole inhibits alcohol dehydrogenase, the enzyme that metabolizes ethanol.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support is a computational prediction score. There are no clinical trials or publications, no mechanism data, and no plausible mechanistic link to sclerosing cholangitis.

<!-- review:begin us-lic-20261106-fomepizole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 4 of 4 licenses valid." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fomepizole-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data (for example from DrugBank) and a mechanistic rationale linking alcohol dehydrogenase inhibition to biliary disease
- Verification that the prediction is not a TxGNN model (deep learning) artifact, plus a literature and trial search with broader terms
- Preclinical evidence in a cholangitis model, if the prediction survives verification
- Clarification of the original indication text and the reason for the cancelled licenses
- Route compatibility assessment (the product is injectable only)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 4 of 4 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fomepizole prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1dea37fd-ec17-416e-b28e-980a87d49e1a) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

