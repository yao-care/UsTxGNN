---
layout: default
title: Enoxaparin
parent: Model Prediction Only (L5)
nav_order: 654
evidence_level: L5
indication_count: 1
monitor_inn: "ENOXAPARIN"
predicted_indications: ["thrombophilia due to protein C deficiency, autosomal recessive"]
last_modified_at: 2026-11-24
description: "Enoxaparin: predicted new indication Thrombophilia due to protein C deficiency, autosomal recessive (evidence level L5). In the US: 13 FDA applications (13 active)"
---

# Enoxaparin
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

## Enoxaparin: Thrombophilia due to protein C deficiency, autosomal recessive
{: .text-alpha }

## One-Sentence Summary

Enoxaparin is a low-molecular-weight heparin anticoagulant, originally associated with pulmonary embolism, disseminated intravascular coagulation (DIC) and purpura fulminans.
The TxGNN model predicts it may be useful for **autosomal recessive thrombophilia due to protein C deficiency**,
but the data compiled for this report contain **no clinical trials and no publications** for this indication, so the prediction rests on model output and mechanistic reasoning alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Thrombophilia due to protein C deficiency, autosomal recessive |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 13 of 13) |
| Number of FDA Applications | 13 (active: 13) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for enoxaparin: "Enoxaparin is a low molecular weight heparin which has antithrombotic properties." ([DailyMed: Lovenox (enoxaparin sodium) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5017a927-2a24-4f27-89f9-27c805bf7d59), label version 2026-05-28; accessed 2026-11-19.) Based on general pharmacology, enoxaparin is a low-molecular-weight heparin. It enhances antithrombin III activity and mainly inhibits factor Xa, and to a lesser degree thrombin. Its anticoagulant effect does not depend on the protein C pathway.

In autosomal recessive (severe or homozygous) protein C deficiency, the body loses a key natural brake on thrombin generation. This leads to thrombosis and purpura fulminans. Because enoxaparin acts on a different, parallel part of the coagulation cascade, anticoagulation could plausibly reduce thrombotic burden in these patients.

The original indications (pulmonary embolism, DIC, purpura fulminans) share the same underlying problem of dysregulated coagulation, which supports the link. However, the TxGNN score is a computational prediction only. Standard care for severe congenital protein C deficiency, such as protein C concentrate, anticoagulation and in some cases liver transplantation, was not evaluated in the supplied data, so enoxaparin's place relative to these options is unknown.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- review:begin us-lic-20261124b-enoxaparin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Two further ANDAs (ANDA214646, ANDA206834) are also on record." Removed: this statement described the earlier model-written license table, which has been replaced by the program-generated table under US Market Information (Drugs@FDA and the NDC Directory). Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-enoxaparin-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076684 | ENOXAPARIN SODIUM (PRESERVATIVE FREE) | AMPHASTAR PHARM | Injectable; subcutaneous | Valid |
| ANDA076726 | ENOXAPARIN SODIUM (PRESERVATIVE FREE) | ZYDUS PHARMS | Injectable; subcutaneous | Valid |
| ANDA077857 | ENOXAPARIN SODIUM (PRESERVATIVE FREE) | SANDOZ | Injectable; subcutaneous | Valid |
| ANDA078660 | ENOXAPARIN SODIUM | SANDOZ INC | Injectable; intravenous, subcutaneous | Valid |
| ANDA078990 | ENOXAPARIN SODIUM (PRESERVATIVE FREE) | GLAND | Injectable; subcutaneous | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

 Approved indication text is not available in the license records. The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information).

<!-- review:begin us-lic-20261106-enoxaparin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-enoxaparin-1 -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text):** The TxGNN knowledge graph links enoxaparin to contraindications in the following groups:
  - Bleeding and coagulation disorders: hemophilia, blood coagulation disease, antithrombin III deficiency, Glanzmann thrombasthenia, qualitative platelet defect
  - Thrombocytopenia, including heparin-induced thrombocytopenia
  - Intracranial or intracerebral hemorrhage and placental abruption
  - Liver failure, biliary tract disease and obstructive jaundice
  - Gastrointestinal conditions: active peptic ulcer disease, ulcerative colitis, inflammatory bowel disease
  - Retinal disease: diabetic or hypertensive retinopathy, retinitis, diabetic cataract
  - Infective endocarditis (including subacute bacterial endocarditis)
  - Osteoporosis (including postmenopausal) and arteriosclerosis obliterans
- **Drug Interactions:** The query returned 100 interactions; 20 are shown in the compiled data. Major-level interactions include:
  - Antiplatelet and NSAID agents: acetylsalicylic acid, abciximab, ketorolac, ibuprofen
  - Thrombolytic: alteplase
  - Others: deferasirox, acalabrutinib, trastuzumab emtansine, and the radiopharmaceuticals ibritumomab tiuxetan and tositumomab (including I-131)
  - Moderate-level interactions include dexfenfluramine, fenfluramine, sibutramine, aliskiren and sodium iodide I-131/I-123.

Package insert warnings and contraindications were not available in the compiled data. Please refer to the package insert for the full safety profile.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but it is the only support. There are no clinical trials or publications for this indication (evidence level L5), and the mechanism-of-action data and label safety data are missing.

<!-- review:begin us-lic-20261106-enoxaparin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "There are no clinical trials or publications for this indication (evidence level L5), the mechanism-of-action data and label safety data are missing, and the drug is marketed in the US with 7 valid licenses." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-enoxaparin-2 -->

**To proceed, the following is needed:**
- Systematic literature search on heparin or enoxaparin use in severe congenital protein C deficiency (case reports, registries, guidelines)
- Comparison with standard care (protein C concentrate, other anticoagulants, liver transplantation)
- Mechanism-of-action data and the FDA package insert (warnings and contraindications)
- Verification of current US product availability and regulatory status
- Safety review for this population, especially bleeding risk and the thrombocytopenia and coagulation-disorder contraindications listed above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data for enoxaparin are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lovenox (enoxaparin sodium) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5017a927-2a24-4f27-89f9-27c805bf7d59) |
| 2026-11-24 | Removed: "Two further ANDAs (ANDA214646, ANDA206834) are also on record." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

