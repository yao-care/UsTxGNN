---
layout: default
title: Sevoflurane
parent: Model Prediction Only (L5)
nav_order: 1158
evidence_level: L5
indication_count: 10
monitor_inn: "SEVOFLURANE"
predicted_indications: ["Prinzmetal angina", "Tourette syndrome", "fibromyalgia", "tendinitis", "myositis fibrosa", "idiopathic granulomatous myositis", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania", "migraine disorder", "inclusion body myositis"]
last_modified_at: 2026-11-24
description: "Sevoflurane: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Not specified in the data compiled for this report (used as an inhale…"
---

# Sevoflurane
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

## Sevoflurane: From General Anesthesia to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Sevoflurane is an inhaled general anesthetic. The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** currently support this prediction. It rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not specified in the data compiled for this report (used as an inhaled general anesthetic) |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9978 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 6) |
| Number of FDA Applications | 6 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sevoflurane as: Glycine receptor (alpha-1/beta) positive modulator; GABA-A receptor; anion channel positive allosteric modulator; Potassium channel subfamily K member 10 opener; Potassium channel subfamily K member 18 opener ([ChEMBL CHEMBL1200694 (sevoflurane): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200694), CC BY-SA 3.0; accessed 2026-11-19.) Based on general pharmacology, sevoflurane is a volatile anesthetic that has some vasodilatory and calcium-channel-modulating effects. These could theoretically relate to coronary vasospasm, the underlying problem in Prinzmetal angina.

This link is speculative. No supporting data were provided, and the relationship between general anesthesia and a chronic cardiac condition is not established. Sevoflurane is also an inhaled agent given under medical supervision to induce and maintain anesthesia. It is not a practical option for long-term management of a recurrent condition such as vasospastic angina.

The other top predictions (Tourette syndrome, fibromyalgia, tendinitis, trichotillomania, migraine and several myopathies) show the same pattern. They have high model scores but little or no direct clinical support.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for Prinzmetal angina.

For context, the next-ranked predictions have only incidental literature. For example, the fibromyalgia report (PMID 26419112) describes sevoflurane used as part of anesthesia in a patient who has the condition. It does not show treatment of the condition. The tendinitis papers are perioperative studies in which sevoflurane is the anesthetic or comparator, and the migraine and inclusion body myositis papers are an anesthesia experience report and a case report. None shows therapeutic benefit.

## US Market Information

<!-- review:begin us-lic-20261124b-sevoflurane-1 -->

> **Review correction (2026-11-24)**: Originally stated: "One further authorization (ANDA214382, Lannett Company, Inc.) is also valid." Removed: this statement described the earlier model-written license table, which has been replaced by the program-generated table under US Market Information (Drugs@FDA and the NDC Directory). Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-sevoflurane-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA075895 | SEVOFLURANE | BAXTER HLTHCARE | Liquid; inhalation | Valid |
| ANDA077867 | SOJOURN | PIRAMAL CRITICAL | Liquid; inhalation | Valid |
| ANDA078650 | SEVOFLURANE | HALOCARBON PRODS | Liquid; inhalation | Valid |
| ANDA203793 | SEVOFLURANE | SHANGHAI HENGRUI | Liquid; inhalation | Valid |
| ANDA214382 | SEVOFLURANE | SHANDONG | Liquid; inhalation | Valid |

Showing 5 of 6 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

<!-- review:begin us-lic-20261201s-sevoflurane-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All six authorizations are valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-sevoflurane-1 -->

## Safety Considerations

- **Disease-related contraindication signals (from a knowledge graph, not label text)**: epilepsy, kidney disease, liver disease, gallbladder disease, pyoureter, hypotensive disorder, malignant hyperthermia of anesthesia, exercise-induced malignant hyperthermia, pseudotumor cerebri, intracranial hypertension, Duchenne and Becker muscular dystrophy (muscular dystrophy in general), and proteinuria. Hypotensive disorders are of particular concern for a cardiovascular use.
- **Drug Interactions**: 100 interactions were found. Major-level interactions include **epinephrine**, **dolasetron** and **cisapride**. Many moderate interactions were also found, including famotidine, morphine, loperamide, clarithromycin, levofloxacin, ondansetron, palonosetron, exenatide and several laxatives and bowel-preparation agents.

For label warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no clinical trials and no supporting literature. Sevoflurane is an inhaled general anesthetic with no plausible route to chronic use in vasospastic angina. The kidney disease, liver disease and hypotension signals add to the concern.

<!-- review:begin us-lic-20261201s-sevoflurane-2 -->

> **Review correction (2026-12-01)**: Originally stated: "in vasospastic angina, and the drug is marketed in the US with all 6 authorizations valid." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-sevoflurane-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data
- Preclinical or mechanistic evidence on coronary vasospasm
- An assessment of whether any feasible route or formulation could suit a chronic cardiac indication
- Clarification of current US availability (current status shown in the Quick Overview and in the table under US Market Information)

<!-- review:begin us-lic-20261201s-sevoflurane-3 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of current US availability, although all 6 authorizations are valid" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-sevoflurane-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200694 (sevoflurane): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200694) |
| 2026-11-24 | Removed: "One further authorization (ANDA214382, Lannett Company, Inc.) is also valid." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “all six valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “marketed, all 6 valid” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “all 6 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

