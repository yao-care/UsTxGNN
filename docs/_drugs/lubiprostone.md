---
layout: default
title: Lubiprostone
parent: Model Prediction Only (L5)
nav_order: 875
evidence_level: L5
indication_count: 10
monitor_inn: "LUBIPROSTONE"
predicted_indications: ["alopecia", "congenital hypotrichosis milia", "hypotrichosis simplex of the scalp", "diffuse alopecia areata", "pulmonary hypertension", "kyphoscoliotic heart disease", "Raynaud disease", "pulmonary hypertension, primary, autosomal recessive", "phaeochromocytoma", "peripheral vascular disease"]
last_modified_at: 2026-11-20
description: "Lubiprostone: predicted new indication Alopecia (evidence level L5). Approved use: Chronic constipation and irritable bowel syndrome"
---

# Lubiprostone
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

## Lubiprostone: From Chronic Constipation to Alopecia
{: .text-alpha }

## One-Sentence Summary

Lubiprostone is a ClC-2 chloride channel activator used in the gut, with a pharmacology-database record describing its use in chronic constipation and irritable bowel syndrome.
The TxGNN model predicts it may be effective for **alopecia**, but this is a TxGNN model (deep learning) prediction only.
Currently there are **0 clinical trials** and **0 publications** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic constipation and irritable bowel syndrome (from a pharmacology database; the US license records contain no indication text) |
| Predicted New Indication | Alopecia |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 8) |
| Number of FDA Applications | 8 (active: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lubiprostone: "Lubiprostone is a locally acting chloride channel activator that enhances a chloride-rich intestinal fluid secretion without altering sodium and potassium concentrations in the serum. Lubiprostone acts by specifically activating ClC-2, which is a normal constituent of the apical membrane of the human intestine, in a protein kinase A–independent fashion." ([DailyMed: Amitiza (lubiprostone) prescribing information, SpecGx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=164a2b47-0a52-4bb4-9e71-5342c2e951f4), label version 2026-07-10; accessed 2026-11-19.) From pharmacology records, lubiprostone is a synthetic compound that activates the ClC-2 chloride channel in the gut. It is derived from a prostaglandin E1 metabolite (a bicyclic fatty acid, a "prostone").

No established mechanism links ClC-2 activation to hair growth. The alopecia prediction is therefore best read as a computational artifact. The other highly ranked predictions are also hair disorders (congenital hypotrichosis milia, hypotrichosis simplex of the scalp, diffuse alopecia areata). This suggests the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. For alopecia areata specifically, the disease is T-cell mediated and lubiprostone has no recognized immunomodulatory action against it.

A second group of predictions concerns vascular conditions: pulmonary hypertension, kyphoscoliotic heart disease, Raynaud disease, and peripheral vascular disease. Here the only rationale is speculative. The prostaglandin-like structure could suggest vasodilation, as prostacyclin analogs are used in pulmonary arterial hypertension and Raynaud phenomenon. However, lubiprostone's action is gut-localized, its systemic absorption is minimal, and no vascular activity has been demonstrated.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA206994 | LUBIPROSTONE | DR REDDYS | Capsule; oral | Valid |
| ANDA209450 | LUBIPROSTONE | AMNEAL | Capsule; oral | Valid |
| ANDA209920 | LUBIPROSTONE | TEVA PHARMS USA INC | Capsule; oral | Valid |
| ANDA214131 | LUBIPROSTONE | ZYDUS PHARMS | Capsule; oral | Valid |
| ANDA218640 | LUBIPROSTONE | ASCENT PHARMS INC | Capsule; oral | Valid |

Showing 5 of 8 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

All products are oral formulations.

## Safety Considerations

- **Drug Interactions**:
  - Idelalisib: Moderate interaction (DDInter).
  - ClC-2: This is a pharmacological target record (the chloride channel lubiprostone activates), not a drug-drug interaction.

For other safety information, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no clinical trials or publications, and no plausible mechanism links ClC-2 activation to hair growth or to the other predicted conditions.

<!-- review:begin us-lic-20261106-lubiprostone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 4 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-lubiprostone-1 -->

**To proceed, the following is needed:**
- Mechanistic evidence for a plausible link between ClC-2 activation (or prostone pharmacology) and hair follicle biology
- Preclinical studies (for example, in vitro or animal models of hair growth) to move beyond L5
- Package insert warnings and contraindications for safety screening
- Detailed mechanism of action data from DrugBank
- Assessment of route compatibility, since lubiprostone is oral and gut-localized with minimal systemic exposure, and any hair or vascular indication would likely need systemic or topical delivery

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 4 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Amitiza (lubiprostone) prescribing information, SpecGx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=164a2b47-0a52-4bb4-9e71-5342c2e951f4) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

