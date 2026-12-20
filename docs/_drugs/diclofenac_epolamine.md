---
layout: default
title: Diclofenac Epolamine
parent: Model Prediction Only (L5)
nav_order: 659
evidence_level: L5
indication_count: 10
drugbank_id: DB00586
monitor_inn: "Diclofenac"
predicted_indications: ["hypotrichosis simplex of the scalp", "acromesomelic dysplasia, Hunter-Thompson type", "pseudoachondroplasia", "brachyolmia", "brachyolmia-amelogenesis imperfecta syndrome", "congenital hypotrichosis milia", "myosclerosis", "diffuse alopecia areata", "juvenile idiopathic arthritis", "WHIM syndrome"]
last_modified_at: 2026-12-20
description: "Diclofenac Epolamine: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Diclofenac Epolamine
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

## Diclofenac Epolamine: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Diclofenac epolamine is a non-steroidal anti-inflammatory drug (NSAID) that inhibits cyclooxygenase. The approved indication is not recorded in the local data.
The TxGNN model predicts it may be relevant to **hypotrichosis simplex of the scalp**, but **no clinical trials and no publications** were found for this prediction, so it rests on the model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Authorization Number | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for diclofenac epolamine: "Diclofenac has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of diclofenac, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Diclofenac Sodium Delayed Release (diclofenac sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10991fe6-fafd-49af-9684-83b447c19c67), label version 2026-06-29; accessed 2026-12-20.) Diclofenac is generally known as a COX-1/COX-2 inhibitor that reduces prostaglandin-mediated inflammation and pain.

Hypotrichosis simplex of the scalp is a genetic hair-growth disorder with no recognized COX-driven mechanism. Prostaglandins do play some role in hair-cycle biology, but no study in the data connects COX inhibition to this condition. The high score is therefore a computational signal only, not a mechanistically supported hypothesis.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA021234 | FLECTOR | IBSA | System; topical | Valid |
| NDA206976 | LICART | IBSA INST BIO | System; topical | Valid |

<!-- licenses:end -->

Both authorizations are currently valid and are single-ingredient products. Approved indication text is not recorded in the local data for either one.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications and no plausible mechanistic link to a COX inhibitor, so the evidence level is L5. The drug is marketed in the US, but that does not support this new use.

**To proceed, the following is needed:**
- Mechanistic evidence, such as preclinical hair-follicle or prostaglandin-pathway studies, showing why COX inhibition might matter in this disorder
- Any clinical or case-level data on diclofenac use in this condition
- Full package insert safety data (warnings and contraindications) and mechanism-of-action data
- An assessment of whether the topical system dosage forms are suitable for the scalp

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Diclofenac Sodium Delayed Release (diclofenac sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10991fe6-fafd-49af-9684-83b447c19c67) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

