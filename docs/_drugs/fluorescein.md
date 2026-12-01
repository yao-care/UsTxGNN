---
layout: default
title: Fluorescein
parent: Model Prediction Only (L5)
nav_order: 720
evidence_level: L5
indication_count: 10
monitor_inn: "FLUORESCEIN"
predicted_indications: ["Prinzmetal angina", "antithrombin deficiency type 2", "rheumatoid arthritis", "factor 5 excess with spontaneous thrombosis", "hemoglobinopathy", "heparin cofactor 2 deficiency", "thrombophilia", "hyperthyroidism", "partial deletion of the short arm of chromosome 16", "beta-thalassemia with other manifestations"]
last_modified_at: 2026-11-24
description: "Fluorescein: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Diagnostic use"
---

# Fluorescein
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

## Fluorescein: From Diagnostic Angiography to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Fluorescein is a diagnostic fluorescent dye used in ophthalmic angiography and ocular surface staining, not a treatment for disease.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials** and **no supporting publications** exist for this prediction.
The prediction comes only from the TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence, and the evidence does not support a therapeutic role.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Diagnostic use (ophthalmic angiography and ocular surface staining); no approved indication text is available in the compiled data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 8; OTC monograph / unapproved listings: 4) |
| Number of FDA Applications | 8 (active: 7) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fluorescein: "Fluorescein sodium responds to electromagnetic radiation and light between the wavelengths of 465 to 490 nm and fluoresces, i.e., emits light at wavelengths of 520 to 530 nm. Thus, the hydrocarbon is excited by blue light and emits light that appears yellowish green." ([DailyMed: Ak-Fluor (fluorescein) prescribing information, Long Grove Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=73511e79-c050-4dc0-aa2f-a79ed320b5b0), label version 2026-02-26; accessed 2026-11-19.) Fluorescein is a fluorescent dye used diagnostically, chiefly to visualize retinal and choroidal vasculature (angiography) and to reveal corneal and conjunctival surface damage (staining). It is not known to act on a therapeutic target.

For Prinzmetal angina, no mechanistic link could be identified. Prinzmetal angina is caused by coronary vasospasm, and fluorescein has no known vasodilatory or anti-vasospastic activity. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top-ranked predictions show the same pattern. These include antithrombin deficiency type 2, factor 5 excess with spontaneous thrombosis, heparin cofactor 2 deficiency, and partial deletion of the short arm of chromosome 16. None has any trial or publication linking it to fluorescein. For rheumatoid arthritis, hemoglobinopathy, thrombophilia, and hyperthyroidism, the retrieved literature describes ocular complications of these diseases in which fluorescein is a diagnostic tool, so it does not support a therapeutic indication.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for Prinzmetal angina.

Literature was retrieved for other lower-ranked predictions, but it concerns fluorescein as a diagnostic tool (for example, in sickle cell retinopathy or dry eye in rheumatoid arthritis), not as a treatment.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA215709 | FLUORESCEIN SODIUM | NEXUS | Injectable; intravenous | Valid |
| ANDA218651 | FLUORESCEIN SODIUM | ZYDUS LIFESCIENCES | Injectable; intravenous | Valid |
| ANDA220046 | FLUORESCEIN SODIUM | BPI LABS | Injectable; intravenous | Valid |
| NDA021980 | FLUORESCITE | ALCON LABS INC | Injectable; intravenous | Valid |
| NDA022186 | AK-FLUOR 10% | LONG GROVE PHARMS | Injectable; intravenous | Valid |

Showing 5 of 12 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

A sixth authorization, for fluorescein sodium ophthalmic strips (Vistamerica USA), is also cancelled.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials, no supporting literature, and no plausible mechanism linking a diagnostic dye to coronary vasospasm. Package insert safety data are missing.

<!-- review:begin us-lic-20261106-fluorescein-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 6 of 6 licenses valid, and package insert safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluorescein-1 -->

**To proceed, the following is needed:**
- Mechanism of action data (for example, from DrugBank)
- Package insert warnings and contraindications from FDA
- Any preclinical or clinical evidence of a therapeutic effect in Prinzmetal angina, which is currently absent
- Confirmation of whether a therapeutic (rather than diagnostic) role is pharmacologically credible before further investment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 6 of 6 licenses valid" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ak-Fluor (fluorescein) prescribing information, Long Grove Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=73511e79-c050-4dc0-aa2f-a79ed320b5b0) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

