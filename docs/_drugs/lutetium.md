---
layout: default
title: Lutetium
parent: Model Prediction Only (L5)
nav_order: 1000
evidence_level: L5
indication_count: 10
drugbank_id: DB13985
monitor_inn: "Lutetium Lu 177 dotatate"
predicted_indications: ["pituitary dwarfism", "squamous cell lung carcinoma", "malignant cutaneous granular cell skin tumor", "human herpesvirus 8-related tumor", "ectomesenchymoma", "middle ear neuroendocrine tumor", "familial generalized lentiginosis", "congenital multiple café-au-lait macules-increased sister chromatid exchange syndrome", "acromelanosis", "rhabdoid tumor"]
last_modified_at: 2026-12-20
description: "Lutetium: predicted new indication Pituitary dwarfism (evidence level L5). In the US: no FDA-approved application; 11 OTC monograph/unapproved NDC listings"
---

# Lutetium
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

## Lutetium: Pituitary dwarfism
{: .text-alpha }

## One-Sentence Summary

Lutetium is a radiopharmaceutical-related agent whose approved use is not recorded in the local data. The TxGNN model predicts it may be effective for **pituitary dwarfism**, but **no clinical trials and no publications** currently support this prediction, so it remains a computational signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pituitary dwarfism |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 11) |
| Authorization Number | 0 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for lutetium: "Lutetium Lu 177 dotatate binds to somatostatin receptors with highest affinity for subtype 2 somatostatin receptors (SSTR2). Upon binding to somatostatin receptor expressing cells, including malignant somatostatin receptor-positive tumors, the compound is internalized." ([DailyMed: Bexlutry (lutetium lu 177 dotatate) prescribing information, Curium US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d7642094-9ec6-4927-8582-bbe60e5e74cc), label version 2026-10-26; accessed 2026-12-20.) Lutetium most likely refers to the Lu-177 radiopharmaceutical context, in which a radioactive isotope delivers targeted beta radiation to tissue that expresses a specific receptor.

No mechanistic link to pituitary dwarfism (growth hormone deficiency) is established. Targeted beta radiation has no known role in restoring growth hormone function. The very high TxGNN score is a model output only and cannot be cross-checked against the drug's original mechanism, because that information is missing. On the current data, this prediction should be treated as unsupported.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

The drug is marketed in the United States, with 11 listed products. The dosage forms recorded are pellet and liquid. Individual licence records are not available in the data compiled for this report, so no licence table is shown.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 37662-1768 | Lutetium | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-1769 | Lutetium | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-1770 | Lutetium | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-1771 | Lutetium | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |
| NDC 37662-1772 | Lutetium | Hahnemann Laboratories, INC. | Pellet | NDC listing, no FDA application (unapproved homeopathic) |

Showing 5 of 11 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Radiopharmaceutical (targeted radiation); detailed classification not available in the compiled data |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions (haematological, liver and renal function are typically monitored for radioligand therapy) |
| Handling Protection | Radioactive material: radiation protection and handling regulations for radiopharmaceuticals apply |

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or publications, no mechanistic link to growth hormone deficiency, and no mechanism of action or label safety data for the drug. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data for the specific lutetium product
- A targeted literature search for any link between lutetium-based therapy and pituitary dwarfism
- Identification of a plausible biological target and rationale before any further staging

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bexlutry (lutetium lu 177 dotatate) prescribing information, Curium US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d7642094-9ec6-4927-8582-bbe60e5e74cc) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

