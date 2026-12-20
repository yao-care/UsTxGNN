---
layout: default
title: Arsenic
parent: Model Prediction Only (L5)
nav_order: 425
evidence_level: L5
indication_count: 10
drugbank_id: DB01169
monitor_inn: "Arsenic trioxide"
predicted_indications: ["unclassified myelodysplastic syndrome", "refractory cytopenia of childhood", "severe congenital hypochromic anemia with ringed sideroblasts", "aregenerative anemia", "partial deletion of the long arm of chromosome 5", "myelodysplastic syndrome", "Ewing sarcoma", "dermatofibrosarcoma protuberans", "liposarcoma", "ovarian myxoid liposarcoma"]
last_modified_at: 2026-12-20
description: "Arsenic: predicted new indication Unclassified myelodysplastic syndrome (evidence level L5). In the US: no FDA-approved application; 18 OTC monograph/unapproved NDC listings"
---

# Arsenic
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

## Arsenic: Unclassified myelodysplastic syndrome
{: .text-alpha }

## One-Sentence Summary

Arsenic is an arsenic-based drug, and its approved indication is not recorded in the local data. The TxGNN model predicts it may be useful for **unclassified myelodysplastic syndrome**. However, **no clinical trials and no publications** in the compiled data address this specific subtype, so the prediction currently rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Unclassified myelodysplastic syndrome |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 18) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for arsenic: "The mechanism of action of TRISENOX is not completely understood. Arsenic trioxide causes morphological changes and DNA fragmentation characteristic of apoptosis in NB4 human promyelocytic leukemia cells in vitro. Arsenic trioxide also causes damage or degradation of the fusion protein promyelocytic leukemia (PML)-retinoic acid receptor (RAR)-alpha." ([DailyMed: Trisenox (arsenic trioxide) prescribing information, Cephalon, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=101fc347-d0ad-4aee-8b06-9feb187fd741), label version 2022-06-30; accessed 2026-12-20.) Arsenic trioxide is known to promote apoptosis and differentiation in myeloid cells. Myelodysplastic syndromes are disorders of blood-forming cells, so the mechanism may extend to them. This reasoning is inferred from the broader myelodysplastic syndrome category. It has not been tested for this unclassified subtype.

Some arsenic trioxide trials in broader myelodysplastic syndrome exist in the compiled data. They are not counted here as direct evidence for this subtype, which is why the evidence level is capped at L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Antineoplastic agent (detailed classification not available in the compiled data) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Follow institutional cytotoxic drug handling regulations |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 0220-0540 | Arsenicum metallicum | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 0220-0590 | Arsenicum metallicum | Boiron | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 53645-1350 | Arsenicum Metallicum | True Botanica, LLC | Globule | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 63545-221 | Arsenicum Metallicum | Hahnemann Laboratories, Inc. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 63545-222 | Arsenicum Metallicum | Hahnemann Laboratories, Inc. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 18 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but no trial or publication studies this specific subtype. Mechanism and safety data are also missing, so there is not enough support to advance.

**To proceed, the following is needed:**
- Trials or publications that directly study arsenic in unclassified myelodysplastic syndrome, or a justified case for extrapolating from broader myelodysplastic syndrome evidence
- Mechanism of action data
- Package insert warnings, contraindications and drug interaction information
- A confirmed approved-indication record and route and formulation compatibility assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for this drug is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Trisenox (arsenic trioxide) prescribing information, Cephalon, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=101fc347-d0ad-4aee-8b06-9feb187fd741) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

