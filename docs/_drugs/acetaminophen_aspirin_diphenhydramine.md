---
layout: default
title: Acetaminophen Aspirin Diphenhydramine
parent: Model Prediction Only (L5)
nav_order: 95
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Acetaminophen Aspirin Diphenhydramine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **0** 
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

## Acetaminophen + Aspirin + Diphenhydramine: Combination Drug — Insufficient Data for Repurposing Assessment
{: .text-alpha }

## One-Sentence Summary

Acetaminophen, Aspirin, and Diphenhydramine is a fixed-dose combination commonly used for pain relief with sleep assistance (e.g., nighttime analgesic formulations). The TxGNN model returned **no predicted new indications** for this combination, making a standard repurposing evaluation infeasible at this time.

<!-- review:begin us-lic-20261201s-acetaminophen_aspirin_diphenhydramine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The TxGNN model returned **no predicted new indications** for this combination, and the drug is **not registered in the US database** as a unified combination product — making a standard repurposing evaluation infeasible at this time." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_aspirin_diphenhydramine-1 -->

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available (no approved indication text in the data compiled for this report) |
| Predicted New Indication | None (no TxGNN predictions returned) |
| TxGNN Prediction Score | N/A |
| Evidence Level | Not assessable |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 3) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold |

<!-- review:begin us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Original Indication / Not available (no registered product found)" Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-1 -->

---

## Why is This Prediction Reasonable?

No repurposing prediction is available for this combination. Below is background context on the three components to aid future evaluation.

**Acetaminophen (paracetamol)** is a widely used analgesic and antipyretic. Its exact mechanism is not fully established, but it is believed to inhibit prostaglandin synthesis centrally and may interact with the endocannabinoid system.

**Aspirin (acetylsalicylic acid)** irreversibly inhibits COX-1 and COX-2, reducing prostaglandin synthesis. At low doses it serves as an antiplatelet agent; at higher doses it provides analgesic and anti-inflammatory effects.

**Diphenhydramine** is a first-generation H1 antihistamine with significant anticholinergic and sedative properties, commonly used as a sleep aid in OTC nighttime products.

As a fixed triple-dose combination, this product does not have a registered DrugBank ID, and TxGNN could not perform graph-based repurposing analysis. Each component individually has well-characterized pharmacology, but the combination as a single entity returned no signal in this pipeline run.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for this specific combination.

---

## Literature Evidence

Currently no related literature available for this specific combination under the evaluated evidence pack.

---

## US Market Information

The data compiled for this report contain no FDA application (NDA, ANDA or BLA) for this product, only NDC listings, which are not FDA approval; the current status is shown in the Quick Overview.

<!-- review:begin us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "No registered products found for the ACETAMINOPHEN + ASPIRIN + DIPHENHYDRAMINE fixed-dose combination in the queried database." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-2 -->

> **Note:** Individual components (acetaminophen, aspirin, diphenhydramine) are widely marketed separately and in various two-component combinations (e.g., acetaminophen + diphenhydramine as Tylenol PM; aspirin + diphenhydramine as Advil PM equivalents). The specific three-component fixed-dose product was not located in this pipeline run.

---

## Safety Considerations

Please refer to the package insert for safety information.

> **Note:** Detailed safety data (key warnings, contraindications, drug-drug interactions) were not returned by this pipeline run. For clinical use, the following are known concerns for this combination:
> - **Aspirin**: Contraindicated in children/adolescents with viral illness (Reye's syndrome risk); caution in patients on anticoagulants
> - **Diphenhydramine**: Anticholinergic effects; contraindicated in narrow-angle glaucoma, urinary retention, severe COPD
> - **Acetaminophen**: Hepatotoxicity risk at high doses; avoid in severe hepatic impairment; overlapping products common (risk of unintentional overdose)

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
This pipeline run returned zero predicted indications and no safety or MOA data for the three-component combination — there is no actionable repurposing signal to evaluate at this stage.

<!-- review:begin us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "This pipeline run returned zero predicted indications, zero registered products, and no safety or MOA data for the three-component combination — there is no actionable repurposing signal to evaluate at this stage." Rewritten (review 2026-12-01): the FDA data (Drugs@FDA, the NDC Directory and the Purple Book) contain no FDA application (NDA, ANDA or BLA) for this product; it appears only as NDC listings (OTC monograph or unapproved, mostly homeopathic products), and an NDC listing is not FDA approval. The sentence no longer states a fixed US authorization status; the current status is shown in the Quick Overview. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261201h-acetaminophen_aspirin_diphenhydramine-3 -->

**To proceed, the following is needed:**

- Confirm whether this combination exists as a registered NDA product under an alternative search strategy (e.g., search by brand name or search each component individually)
- Obtain a DrugBank ID for the combination or run TxGNN predictions for each individual component separately
- Retrieve MOA data for each component from DrugBank API (data gap DG002)
- Retrieve package insert warnings and contraindications (data gap DG001)
- If repurposing analysis is the goal, consider running TxGNN against acetaminophen, aspirin, and diphenhydramine as individual drug nodes and then assess combination potential

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “not registered in the US database” → removed; no-prediction reason kept | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “&#124; Original Indication &#124; Not available (no registered product…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “No registered products found for the ACETAMINOPHEN + ASPIRIN…” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “This pipeline run returned zero predicted indications, zero …” → FDA application / NDC listing wording | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

