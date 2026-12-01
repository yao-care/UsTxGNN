---
layout: default
title: Nabilone
parent: Moderate Evidence (L3-L4)
nav_order: 948
evidence_level: L4
indication_count: 9
monitor_inn: "NABILONE"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "headache disorder", "trigeminal autonomic cephalalgia", "atrophoderma vermiculata", "nephrogenic syndrome of inappropriate antidiuresis", "ulerythema ophryogenesis", "manic bipolar affective disorder", "Tourette syndrome"]
last_modified_at: 2026-11-24
description: "Nabilone: predicted new indication Migraine disorder (evidence level L4). Approved use: Not stated in the data compiled for this report"
---

# Nabilone
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **9** 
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

## Nabilone: From an Antiemetic Indication to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Nabilone is a synthetic cannabinoid capsule. The TxGNN model predicts it may be effective for **migraine disorder**, but there are currently **0 registered clinical trials** and only **1 indirect systematic review** supporting this direction. The strongest nabilone-specific signal is a small preliminary trial in the related condition of medication overuse headache.

<!-- review:begin us-lic-20261105-nabilone-1 -->

> **Review correction (2026-11-05)**: Originally stated: "Nabilone is a synthetic cannabinoid capsule (marketed in the US as Cesamet) that is known as an antiemetic." Removed: its description of the US products did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-05). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-nabilone-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the license record has no indication text) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L4 |
| US Market Status | Not marketed (licenses canceled: 1 of 1) |
| Number of FDA Applications | 1 (active: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of nabilone as: Cannabinoid CB1 receptor agonist ([ChEMBL CHEMBL2218896 (nabilone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2218896), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, nabilone is a synthetic agonist of the CB1 and CB2 cannabinoid receptors. The endocannabinoid system modulates trigeminovascular pain signaling, CGRP release and central pain sensitization, all of which are involved in migraine. This offers a plausible mechanistic link.

The original indication is not recorded in the license data. Publications describe nabilone as approved for chemotherapy-induced vomiting that is refractory to other antiemetics. That indication is not closely related to migraine, so the case for repurposing rests on the shared cannabinoid-receptor pharmacology rather than on similarity between diseases.

The only migraine-specific literature is a 2026 systematic review of cannabinoid-based interventions. It covers the cannabinoid class and is not specific to nabilone. The model also ranks related headache conditions highly: headache disorder, migraine with brainstem aura, and trigeminal autonomic cephalalgia. These likely reflect the same general migraine association.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Migraine disorder (the primary prediction) and the closely related headache disorder:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42773786](https://pubmed.ncbi.nlm.nih.gov/42773786/) | 2026 | Systematic review of RCTs | Cannabis and Cannabinoid Research | Evaluates isolated and synthetic cannabinoids, vaporized cannabis and standardized extracts for low back pain, migraine and medication-overuse headache. Class-level evidence, not nabilone-specific. |
| [23070400](https://pubmed.ncbi.nlm.nih.gov/23070400/) | 2012 | Preliminary double-blind, active-controlled RCT | The Journal of Headache and Pain | 30 patients with intractable medication overuse headache. Nabilone was assessed for pain, headache frequency, analgesic intake and quality of life. It reported improvement, but the study is small and preliminary. |
| [28281107](https://pubmed.ncbi.nlm.nih.gov/28281107/) | 2017 | Review | Current Pain and Headache Reports | General primer on cannabis for pain and headache, based on the endocannabinoid system. |
| [11152013](https://pubmed.ncbi.nlm.nih.gov/11152013/) | 2000 | Review | Drugs | Overview of cannabinoids in clinical practice. General and indirect. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA018677 | CESAMET | BAUSCH | Capsule; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged by the knowledge graph (not label text):** The TxGNN knowledge graph lists contraindication links with the following conditions:
  - Cardiovascular: hypertension, hypotensive disorder, coronary artery disease, sudden cardiac arrest, heart conduction disease
  - Hepatic: liver failure
  - Psychiatric: anxiety disorder, neurotic disorder, dysthymic disorder, psychotic disorder, schizophreniform disorder, schizoaffective disorder, schizophrenia, mental disorder
  - Substance use: substance-related disorder, substance abuse/dependence

  Cannabinoid agonists may also worsen mania or psychosis risk.
- **Drug Interactions:** 100 interactions were found, and all 20 listed in the data are rated Moderate. They include:
  - Opioids and CNS depressants: fentanyl, alfentanil, codeine, dihydrocodeine, tramadol, alprazolam, amobarbital, ethanol
  - Sedating antihistamines and antidepressants: chlorpheniramine, cetirizine, phenyltoloxamine, amitriptyline
  - Cardiovascular agents: nifedipine, amlodipine, acebutolol, alfuzosin, hydrochlorothiazide, amiloride
  - Other: aldesleukin, dichloralphenazone

  Additive sedation and blood pressure effects are the main concerns. This is a general reading and not a label statement.

For label warnings and formal contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is biologically plausible, but support is limited to an indirect class-level systematic review, with no registered trials and no nabilone-specific migraine data. The knowledge-graph contraindications (cardiovascular, psychiatric and substance-use conditions) are significant for a chronic condition like migraine. The most direct nabilone signal is a small preliminary trial in medication overuse headache, which supports further research but not a go decision.

<!-- review:begin us-lic-20261201s-nabilone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The US license is cancelled, and the knowledge-graph contraindications" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-nabilone-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Nabilone-specific migraine studies or registered clinical trials
- A review of the 2026 systematic review to confirm what it reports for nabilone specifically
- Confirmation of the original indication and a clarification of the regulatory status and available formulation
- A risk assessment for patients with cardiovascular, psychiatric or substance-use history, and a plan for managing CNS-depressant interactions

<!-- review:begin us-lic-20261201s-nabilone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "a clarification of the regulatory status (cancelled license) and available formulation" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-nabilone-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-05 | Removed: "(marketed in the US as Cesamet) that is known as an antiemetic" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2218896 (nabilone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2218896) |
| 2026-12-01 | “US license cancelled” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “(cancelled license)” → removed | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

