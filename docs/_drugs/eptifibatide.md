---
layout: default
title: Eptifibatide
parent: Model Prediction Only (L5)
nav_order: 663
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Eptifibatide: predicted new indication rheumatoid arthritis (evidence level L5). Approved use: Acute coronary syndrome"
monitor_inn: "EPTIFIBATIDE"
predicted_indications: ["rheumatoid arthritis", "sickle cell-hemoglobin E disease syndrome", "sickle cell-beta-thalassemia disease syndrome", "sickle cell-hemoglobin d disease syndrome", "hereditary persistence of fetal hemoglobin-sickle cell disease syndrome", "sickle cell-hemoglobin c disease syndrome", "hemoglobinopathy", "female breast carcinoma", "beta-thalassemia with other manifestations", "partial deletion of the short arm of chromosome 16"]
---

# Eptifibatide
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

## Eptifibatide: From Acute Coronary Syndrome to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Eptifibatide is an injectable platelet inhibitor originally used to treat acute coronary syndrome.
Among the 10 predicted new indications, the best-supported is **hemoglobinopathy (mainly sickle cell disease)**, backed by **1 clinical trial** (Phase 1/2, terminated early) and **4 publications**.
The evidence is early and does not establish efficacy.

*Note: The first-ranked TxGNN prediction is rheumatoid arthritis, but it has no trials or literature. This report focuses on hemoglobinopathy, the prediction with the most direct evidence, and briefly compares the other candidates.*

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hemoglobinopathy (sickle cell disease); the top-ranked prediction by score is rheumatoid arthritis |
| TxGNN Prediction Score | 0.9998 for hemoglobinopathy (rheumatoid arthritis: 0.9999) |
| Evidence Level | L5 (hemoglobinopathy; the single Phase 1/2 trial was terminated and is underpowered) |
| US Market Status | Marketed (active FDA-approved applications: 8 of 15) |
| Number of FDA Applications | 15 (active: 8) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for eptifibatide: "Eptifibatide reversibly inhibits platelet aggregation by preventing the binding of fibrinogen, von Willebrand factor, and other adhesive ligands to GP IIb/IIIa. When administered intravenously, eptifibatide inhibits ex vivo platelet aggregation in a dose- and concentration-dependent manner." ([DailyMed: eptifibatide prescribing information, Avenacy, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c0781dae-3ef6-4cab-b084-01d2e45f3764), label version 2026-10-02; accessed 2026-11-19.) Based on known information, eptifibatide is a glycoprotein IIb/IIIa (alpha-IIb-beta-3 integrin) antagonist. It blocks the final common pathway of platelet aggregation, which is why it works in acute coronary syndrome.

Platelet activation and GP IIb/IIIa-mediated adhesion are also thought to contribute to **vaso-occlusion and inflammation in sickle cell disease**. Blocking this pathway could, in theory, reduce the occlusion that drives painful crises. This is the logic behind the early clinical studies in sickle cell patients.

The mechanistic link is plausible, but efficacy is not established. Bleeding risk is a key concern in this population.

**Other predicted indications (all Hold):**

| Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|
| Rheumatoid arthritis | 0.9999 | L5 | Platelet involvement in synovial inflammation is plausible but indirect; no trials or literature |
| Other sickle cell genotypes (HbSE, S-beta-thal, HbSD, HPFH-sickle, HbSC) | 0.9998 | L5 (HbSC: L4) | Extrapolated from sickle cell studies; the one paper listed for HbSC is an ACS tolerability study of unclear relevance |
| Female breast carcinoma | 0.9997 | L5 | In vitro and organ-on-chip studies only; no clinical oncology data |
| Beta-thalassemia with other manifestations | 0.9997 | L5 | Conceptually plausible (hypercoagulable state); no data |
| Partial deletion of the short arm of chromosome 16 | 0.9996 | L5 | Likely a TxGNN model (deep learning) artifact (alpha-globin deletion); not a plausible target |

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00834899](https://clinicaltrials.gov/study/NCT00834899) | Phase 1/2 | Terminated | 13 | Randomized, double-blind, placebo-controlled study of eptifibatide safety and effect during acute pain episodes in sickle cell disease. Underpowered because of early termination, so it cannot show efficacy. It is still the most direct clinical evidence. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17916103](https://pubmed.ncbi.nlm.nih.gov/17916103/) | 2007 | Phase I study | Br J Haematol | Safety and pharmacodynamics of eptifibatide in 4 sickle cell anaemia patients in a steady, non-crisis state. |
| [23973010](https://pubmed.ncbi.nlm.nih.gov/23973010/) | 2013 | Pilot clinical study | Thromb Res | Evaluated safety and efficacy of eptifibatide in SCD patients during acute painful episodes. |
| [29322543](https://pubmed.ncbi.nlm.nih.gov/29322543/) | 2018 | Secondary / biomarker analysis | Am J Hematol | Effect of eptifibatide on inflammation during acute pain episodes in SCD. |
| [22156199](https://pubmed.ncbi.nlm.nih.gov/22156199/) | 2012 | In vitro model | J Clin Invest | Microfluidic model of microvascular occlusion and thrombosis in hematologic diseases such as SCD. |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090854 | EPTIFIBATIDE | TEVA PHARMS USA | Injectable; injection | Valid |
| ANDA203258 | EPTIFIBATIDE | MYLAN LABS LTD | Injectable; injection | Valid |
| ANDA204693 | EPTIFIBATIDE | SAGENT PHARMS INC | Injectable; injection | Valid |
| ANDA206127 | EPTIFIBATIDE | EUGIA PHARMA | Injectable; injection | Valid |
| ANDA208554 | EPTIFIBATIDE | BAXTER HLTHCARE CORP | Injectable; injection | Valid |

Showing 5 of 15 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindication-related conditions (knowledge graph, not label text)**: thrombocytopenia, blood coagulation disease, impaired renal function disease.
- **Drug Interactions** (100 interactions found; main ones shown):
  - **Major**: deferasirox, ibritumomab tiuxetan, tositumomab (I-131)
  - **Moderate**: acetylsalicylic acid, dexfenfluramine, fenfluramine, sibutramine
  - Many other interactions have an unclassified level (for example proton pump inhibitors, morphine, simvastatin, prednisone).
- **Bleeding risk** is a key concern in sickle cell populations, as noted in the rationale for the hemoglobinopathy prediction.

<!-- review:begin us-lic-20261106-eptifibatide-1 -->

> **Review correction (2026-11-06)**: Originally stated: "*Two further cancelled ANDAs (Sagent, ANDA204693; Slate Run, ANDA209864) are not shown.*" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-eptifibatide-1 -->

<!-- review:begin us-lic-20261106-eptifibatide-2 -->

> **Review correction (2026-11-06)**: Originally stated: "All seven authorizations are generic ANDAs with a valid status. No approved indication text is recorded for them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-eptifibatide-2 -->

Please refer to the package insert for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only direct clinical evidence is a small, terminated Phase 1/2 trial (13 patients) plus early pilot and Phase I studies in sickle cell disease. The other predictions are computational only or preclinical.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism-of-action data from DrugBank
- Full results and the reason for early termination of NCT00834899, along with the efficacy and bleeding outcomes from the pilot study (PMID 23973010)
- A bleeding-risk mitigation plan for sickle cell patients, especially those with thrombocytopenia, coagulation disorders, or renal impairment
- Review of the route of administration (injectable only) for a chronic or recurrent condition
- Clarification of the current US market and supply situation

<!-- review:begin us-lic-20261106-eptifibatide-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the current US market and supply situation, since the drug is marketed with 7 valid licenses" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-eptifibatide-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "*Two further cancelled ANDAs (Sagent, ANDA204693; Slate Run, ANDA209864) are not shown.*" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "All seven authorizations are generic ANDAs with a valid status. No approved indication text is recorded for them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 7 valid licenses" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: eptifibatide prescribing information, Avenacy, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c0781dae-3ef6-4cab-b084-01d2e45f3764) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

