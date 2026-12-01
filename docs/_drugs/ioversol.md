---
layout: default
title: Ioversol
parent: Model Prediction Only (L5)
nav_order: 807
evidence_level: L5
indication_count: 9
monitor_inn: "IOVERSOL"
predicted_indications: ["osteoarthritis", "rheumatoid arthritis", "brachyolmia", "hemoglobinopathy", "brachyolmia-amelogenesis imperfecta syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "myosclerosis", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "alopecia"]
last_modified_at: 2026-12-01
description: "Ioversol: predicted new indication Osteoarthritis (evidence level L5). Approved use: Not stated in the available licence text (ioversol is an iodinated co…"
---

# Ioversol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Ioversol: From Diagnostic Contrast Imaging to Osteoarthritis
{: .text-alpha }

## One-Sentence Summary

Ioversol is an iodinated radiographic contrast agent, which has been marketed in the US as Optiray injection (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be effective for **osteoarthritis**, but there are **no registered clinical trials** and only **1 loosely related publication** (which studies a different iodinated oil, not ioversol), so the prediction is essentially a model output without real supporting evidence.

<!-- review:begin us-lic-20261201m-ioversol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Ioversol is an iodinated radiographic contrast agent, marketed in the US as Optiray injection." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-ioversol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the available licence text (ioversol is an iodinated contrast agent for imaging) |
| Predicted New Indication | Osteoarthritis |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Number of FDA Applications | 2 (active: 2) |
| Number of approvals | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for ioversol: "Intravascular injection of ioversol opacifies those vessels in the path of the flow of the contrast medium, permitting radiographic visualization of the internal structures until significant hemodilution occurs. Ioversol may be visualized in the renal parenchyma within 30 to 60 seconds following rapid intravenous injection." ([DailyMed: Optiray 320 (ioversol) prescribing information, Liebel-Flarsheim Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6cb6ca5f-b249-49b0-a9eb-8aa583da7c74), label version 2025-12-29; accessed 2026-11-19.) Based on known information, ioversol is a non-ionic, iodinated contrast agent used for imaging, not a drug with a known therapeutic pharmacological effect on joint disease.

The only linked publication (LipioJoint-1) tested genicular artery embolization with an ethiodized oil-based emulsion (Lipiodol) for knee osteoarthritis. That is a different product and a procedural intervention, not ioversol therapy. Any relationship is indirect. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Because no cited study directly examines ioversol in osteoarthritis, the evidence level is capped at L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38102013](https://pubmed.ncbi.nlm.nih.gov/38102013/) | 2024 | Clinical trial (single-arm) | Diagnostic and Interventional Imaging | LipioJoint-1: evaluated safety and efficacy of transient genicular artery embolization with an ethiodized oil-based emulsion in knee osteoarthritis. It does not involve ioversol. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA019710 | OPTIRAY 350 | LIEBEL-FLARSHEIM | Injectable; injection | Valid |
| NDA020923 | OPTIRAY 320 | LIEBEL-FLARSHEIM | Injectable; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were recorded in the interaction database. Those flagged as Major include metformin, amphotericin B (including lipid complex, cholesteryl sulfate and liposomal forms), mesalazine, balsalazide, olsalazine, sulfasalazine, vancomycin, kanamycin, neomycin, streptomycin and polymyxin B. Mannitol is rated Moderate. Several others (e.g. atropine, famotidine, acetylsalicylic acid, morphine, omeprazole) have an unknown severity level.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Ioversol has no known pharmacological anti-osteoarthritis mechanism, no clinical trials exist, and the sole linked publication studies a different embolic agent. The high TxGNN score appears to be a TxGNN model (deep learning) artifact, so the evidence supports only a research question at this stage.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (currently missing, which blocks safety screening)
- Mechanism of action data for ioversol
- Any direct preclinical or clinical study of ioversol in osteoarthritis
- A clear hypothesis for a therapeutic (not imaging or procedural) role

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Optiray 320 (ioversol) prescribing information, Liebel-Flarsheim Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6cb6ca5f-b249-49b0-a9eb-8aa583da7c74) |
| 2026-12-01 | “Ioversol is an iodinated radiographic contrast agent, marketed in the …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

