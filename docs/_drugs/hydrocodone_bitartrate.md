---
layout: default
title: Hydrocodone Bitartrate
parent: Model Prediction Only (L5)
nav_order: 873
evidence_level: L5
indication_count: 1
drugbank_id: DB00956
monitor_inn: "Hydrocodone"
predicted_indications: ["nasal cavity disease"]
last_modified_at: 2026-12-20
description: "Hydrocodone Bitartrate: predicted new indication Nasal cavity disease (evidence level L5). In the US: 200 FDA applications (39 active)"
---

# Hydrocodone Bitartrate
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

## Hydrocodone Bitartrate: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Hydrocodone bitartrate is an opioid analgesic and antitussive that is marketed in the United States as a single ingredient and in many combination products.
The TxGNN model predicts it for **nasal cavity disease**, but the only supporting item is **1 publication**, a case report describing nasal tissue damage from abuse of the drug, and there are **no registered clinical trials**.
This prediction should be read as a harm signal, not as evidence of a therapeutic benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 39 of 200) |
| Authorization Number | 200 (active: 39) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for hydrocodone bitartrate and acetaminophen (a combination product containing hydrocodone bitartrate): "Hydrocodone is a semi-synthetic opioid agonist with relative selectivity for the mu-opioid (μ) receptor, although it can interact with other opioid receptors at higher doses. Hydrocodone acts as a full agonist, binding to and activating opioid receptors at sites in the peri-aquaductal and peri-ventricular gray matter, the ventro-medial medulla and the spinal cord to produce analgesia." ([DailyMed: hydrocodone bitartrate and acetaminophen prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=995a6cc7-8b72-4d35-b3b4-8c5752438fb7), label version 2026-07-28; accessed 2026-12-20.) Hydrocodone is generally known as a mu-opioid receptor agonist with analgesic and cough-suppressing activity. No plausible mechanism links this activity to treating diseases of the nasal cavity.

The high score (0.9988) is not backed by a therapeutic rationale. The only publication found describes necrosis of the nasal cavity and pharynx in people who crushed and snorted hydrocodone-acetaminophen tablets. That is an adverse effect of misuse, not a treatment effect. The model score most likely reflects an association between the drug and nasal pathology rather than a treatment relationship. The prediction is therefore not considered mechanistically reasonable.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22965281](https://pubmed.ncbi.nlm.nih.gov/22965281/) | 2012 | Case report | The Laryngoscope | Intranasal abuse of hydrocodone-acetaminophen caused necrosis of the nasal cavity and pharynx; a harm report, not evidence of benefit |

## US Market Information

The following are examples of valid US authorizations. Indication text is not recorded in the local data. Of the 200 licences on record, 39 are currently valid (3 single-ingredient, 36 combination), so the list below is a selection.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA206986 | HYDROCODONE BITARTRATE | ALVOGEN | Capsule, extended release; oral | Valid |
| ANDA208269 | HYDROCODONE BITARTRATE | ALVOGEN | Tablet, extended release; oral | Valid |
| NDA206627 | Hysingla ER | Knoa Pharma LLC | Tablet, extended release; oral | Valid |
| ANDA040400 | HYDROCODONE BITARTRATE AND ACETAMINOPHEN | SPECGX LLC | Tablet; oral | Valid |
| ANDA040405 | ANEXSIA 7.5/325 | SPECGX LLC | Tablet; oral | Valid |

Showing 5 of 200 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

The only safety signal in the compiled data is the case report above, which links intranasal misuse of hydrocodone-acetaminophen with necrosis of the nasal cavity and pharynx.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. The single publication shows harm rather than benefit, no trial studies hydrocodone for nasal cavity disease, and no therapeutic mechanism is apparent. Evidence is therefore limited to model prediction (L5).

**To proceed, the following is needed:**
- Package insert warnings and contraindications (currently missing)
- Mechanism of action data to assess any plausible link to nasal disease
- Any study that directly examines hydrocodone as a treatment for nasal cavity disease; without it, the prediction should not advance

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: hydrocodone bitartrate and acetaminophen prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=995a6cc7-8b72-4d35-b3b4-8c5752438fb7) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

