---
layout: default
title: Palonosetron
parent: Model Prediction Only (L5)
nav_order: 1011
evidence_level: L5
indication_count: 4
monitor_inn: "PALONOSETRON"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "ulerythema ophryogenesis"]
last_modified_at: 2026-11-24
description: "Palonosetron: predicted new indication Migraine disorder (evidence level L5). Approved use: Not available in the data compiled for this report (palonosetron is g…"
---

# Palonosetron
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Palonosetron: From Chemotherapy-Related Nausea and Vomiting to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Palonosetron is a 5-HT3 receptor antagonist, a drug class used to prevent nausea and vomiting. The TxGNN model predicts it may be effective for **migraine disorder**, but this is a model prediction only, with **0 clinical trials** and **1 publication** (a case report describing palonosetron *causing* migraine-type headache), so the evidence points the opposite way from a benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (palonosetron is generally known as an antiemetic) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 25) |
| Number of FDA Applications | 25 (active: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for palonosetron: "Palonosetron is a 5-HT 3 receptor antagonist with a strong binding affinity for this receptor and little or no affinity for other receptors. Cancer chemotherapy may be associated with a high incidence of nausea and vomiting, particularly when certain agents, such as cisplatin, are used." ([DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7), label version 2025-04-29; accessed 2026-11-19.) Based on known information, palonosetron is a 5-HT3 receptor antagonist, and it is used as an antiemetic. Mechanistically, 5-HT3 antagonism has a plausible but unproven link to migraine, through serotonergic signalling and nausea/vomiting pathways, since nausea is a prominent migraine symptom.

The high TxGNN score (0.9974) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The only retrieved publication reports palonosetron-**induced** migraine-type headache, an adverse-event signal that runs counter to a therapeutic benefit. No clinical trials were found.

The other predictions are weaker still:
- **Migraine with brainstem aura** (0.9967): the TxGNN model (deep learning) score likely reflects similarities the model learned with the general migraine disorder, not biological evidence, with no specific evidence.
- **Atrophoderma vermiculata** (0.9913) and **ulerythema ophryogenesis** (0.9907): no identifiable mechanistic rationale; these scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21132477](https://pubmed.ncbi.nlm.nih.gov/21132477/) | 2011 | Case report | Canadian Journal of Anaesthesia | Reports migraine-type headache induced by palonosetron, an adverse-event signal rather than evidence of benefit |

A 2026 review of antiemetic-associated QT prolongation (PMID 42748473, *European Heart Journal – Cardiovascular Pharmacotherapy*) was retrieved for a related migraine-susceptibility prediction. It is a safety review, not evidence of efficacy in migraine, and is therefore not listed above.

## US Market Information

<!-- review:begin us-lic-20261124b-palonosetron-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only injectable forms are listed." Removed: the dosage-form statement did not match the dosage forms of all FDA applications on record (Drugs@FDA and the NDC Directory); see the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-palonosetron-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA090713 | PALONOSETRON HYDROCHLORIDE | TEVA PHARMS USA | Injectable; intravenous | Valid |
| ANDA201533 | PALONOSETRON HYDROCHLORIDE | DR REDDYS | Injectable; intravenous | Valid |
| ANDA202521 | PALONOSETRON HYDROCHLORIDE | SANDOZ | Injectable; intravenous | Valid |
| ANDA202951 | PALONOSETRON HYDROCHLORIDE | AVET LIFESCIENCES | Injectable; intravenous | Valid |
| ANDA204289 | PALONOSETRON HYDROCHLORIDE | SAGENT PHARMS INC | Injectable; intravenous | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

The drug has been marketed in the US (current status: see the Quick Overview and the table under US Market Information). 

<!-- review:begin us-lic-20261106-palonosetron-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 14 valid licenses in the data." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-palonosetron-1 -->

## Cytotoxicity

Palonosetron is an antiemetic (supportive care) and not an antineoplastic agent, so no cytotoxicity profile is applicable.

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in total. Examples classified as **Major** include:
  - Opioids and analgesics: fentanyl, alfentanil, tramadol, dextromethorphan
  - Triptans: almotriptan, sumatriptan
  - QT-relevant or antiarrhythmic and psychotropic agents: amiodarone, amisulpride, amitriptyline, anagrelide
- **Moderate** examples include abiraterone, codeine, dihydrocodeine, famotidine, formoterol, adenosine, salbutamol, alfuzosin, propofol, and loperamide.
- **Notable concerns for a migraine setting**: the interactions with triptans (the standard acute migraine therapy) are Major and would need evaluation. A 2026 review also highlights QT prolongation as a class-level liability for antiemetics.
- **Key warnings and contraindications**: package insert warnings and contraindications were not available. Please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a TxGNN model (deep learning) score alone, which may reflect similarities the model learned between related diseases, not biological evidence. The only publication suggests palonosetron may *provoke* migraine-type headache, and there are no clinical trials. Major interactions with triptans add practical barriers.

**To proceed, the following is needed:**
- Mechanism of action data and a reasoned link between 5-HT3 antagonism and migraine
- A systematic literature search on 5-HT3 antagonists in migraine, including the headache adverse-event signal
- Package insert warnings and contraindications for the safety screening
- Clarification of the regulatory and market status
- Preclinical or early exploratory clinical data before any further consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "with 14 valid licenses in the data" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7) |
| 2026-11-24 | Removed: "Only injectable forms are listed." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

