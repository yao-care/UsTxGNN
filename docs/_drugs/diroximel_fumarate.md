---
layout: default
title: Diroximel Fumarate
parent: Model Prediction Only (L5)
nav_order: 614
evidence_level: L5
indication_count: 10
monitor_inn: "DIROXIMEL FUMARATE"
predicted_indications: ["diabetic cataract", "diabetic retinopathy", "severe nonproliferative diabetic retinopathy", "tetanic cataract", "immature cataract", "craniostenosis cataract", "nuclear senile cataract", "cortical cataract", "diabetes mellitus type 2 associated cataract", "mature cataract"]
last_modified_at: 2026-12-23
description: "Diroximel Fumarate: predicted new indication Diabetic cataract (evidence level L5). Approved use: Not listed in the available regulatory data"
---

# Diroximel Fumarate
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

## Diroximel Fumarate: From an Unspecified Original Indication to Diabetic Cataract
{: .text-alpha }

## One-Sentence Summary

Diroximel fumarate is an oral capsule that has been marketed in the US as Vumerity, but the data compiled for this report do not list an approved indication (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **diabetic cataract** (along with diabetic retinopathy and several other cataract subtypes),
but **0 clinical trials** and **0 publications** currently support this direction, so the prediction rests on the model score alone.

<!-- review:begin us-lic-20261201m-diroximel_fumarate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Diroximel fumarate is an oral capsule marketed in the US as Vumerity, but the data compiled for this report do not list an approved indication." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-diroximel_fumarate-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not listed in the available regulatory data |
| Predicted New Indication | Diabetic cataract |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 2) |
| Number of FDA Applications | 2 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for diroximel fumarate: "The mechanism by which diroximel fumarate exerts its therapeutic effect in multiple sclerosis is unknown. MMF, the active metabolite of diroximel fumarate, has been shown to activate the nuclear factor (erythroid-derived 2)-like 2 (Nrf2) pathway in vitro and in vivo in animals and humans." ([DailyMed: Vumerity (diroximel fumarate) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d74414f-6b83-4ea2-9a95-3cecabbce774), label version 2025-05-29; accessed 2026-11-19.) Diroximel fumarate is a prodrug of monomethyl fumarate (MMF), which is known to activate the Nrf2 pathway and has antioxidative and anti-inflammatory effects.

Oxidative stress and polyol-pathway damage are plausible contributors to diabetic lens opacity. This gives a hypothetical link between Nrf2 activation and diabetic cataract. The same reasoning could apply to diabetic retinopathy, where oxidative stress and inflammation contribute to retinal microvascular damage. However, this link has not been tested for diroximel fumarate.

Several cautions apply:
- The score is nearly identical (about 1.0000) across many cataract subtypes, which suggests a non-specific model signal rather than a disease-specific mechanism.
- Oral systemic dosing for a lens condition raises questions about lens exposure and risk-benefit.
- For diabetic retinopathy, established therapies (anti-VEGF, laser, corticosteroids) set a high bar.
- Other predicted entries (tetanic, craniostenosis-associated, mature cataract) have even weaker mechanistic rationale. Surgery remains the definitive treatment for cataract.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA218596 | DIROXIMEL FUMARATE | ZYDUS | Capsule, delayed release; oral | Discontinued in Drugs@FDA |
| NDA211855 | VUMERITY | BIOGEN | Capsule, delayed release; oral | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: The interaction query returned 100 entries; the first 20 reviewed are all rated Moderate. Main groups include:
  - Corticosteroids: hydrocortisone, prednisone, prednisolone, dexamethasone, betamethasone, budesonide, triamcinolone (including ophthalmic)
  - Cytotoxic or immunosuppressive agents and radiopharmaceuticals: mercaptopurine, trimetrexate, dexrazoxane, levamisole, ibritumomab tiuxetan, tositumomab, iobenguane (I-131)
  - Others: naltrexone, ethanol, roflumilast, dupilumab

  Corticosteroid co-use is relevant in eye disease settings.

Please refer to the package insert for warnings and contraindications, which are not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support for diabetic cataract (and the other predicted eye conditions) is a model score. There are no trials or publications, the mechanism data are incomplete. The evidence level is L5.

<!-- review:begin us-lic-20261106-diroximel_fumarate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "There are no trials or publications, the mechanism data are incomplete, and the US license is cancelled." Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-diroximel_fumarate-1 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- Preclinical evidence (e.g., lens or retinal models of diabetic oxidative damage) showing MMF effect
- Assessment of whether oral dosing can reach the lens or retina at tolerable exposure, or whether another delivery route is needed
- A literature and trial search specific to Nrf2 activators or fumarates in diabetic eye disease
- A review of the interaction profile, especially with corticosteroids

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "and the US license is cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the source data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vumerity (diroximel fumarate) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d74414f-6b83-4ea2-9a95-3cecabbce774) |
| 2026-12-01 | “Diroximel fumarate is an oral capsule marketed in the US as Vumerity, …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

