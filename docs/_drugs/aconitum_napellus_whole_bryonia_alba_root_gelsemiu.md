---
layout: default
title: Aconitum Napellus Whole Bryonia Alba Root Gelsemiu
parent: Model Prediction Only (L5)
nav_order: 137
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-12
predicted_indications: []
---

# Aconitum Napellus Whole Bryonia Alba Root Gelsemiu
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

## ACONITUM NAPELLUS / BRYONIA / GELSEMIUM / Meningococcal-Streptococcal Complex: Insufficient Data for Repurposing Assessment
{: .text-alpha }

## One-Sentence Summary

This submission contains a seven-component mixture combining homeopathic botanicals (Aconitum napellus, Bryonia alba, Gelsemium sempervirens), bacterial antigens (Neisseria meningitidis Group A polysaccharide, Streptococcus pyogenes), and pharmaceutical excipients (silicon dioxide, sodium carbonate).
The TxGNN model was **unable to generate repurposing predictions** for this compound due to the absence of a DrugBank ID and unresolvable multi-component identity.
No original approved indication, no predicted new indication, and no supporting clinical or literature evidence are available.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | None on record |
| Predicted New Indication | None (TxGNN prediction not generated) |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — Model prediction only; no actual studies identified |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 1) |
| Number of FDA Applications | 0 |
| Recommended Decision | **Hold** |

---

## Why is This Prediction Reasonable?

No TxGNN repurposing prediction was generated for this compound. The primary reasons are:

**Identity resolution failure.** The submitted INN string is a semicolon-delimited list of seven distinct substances. TxGNN requires a single DrugBank-resolvable entity to traverse the knowledge graph. A multi-component mixture of this nature — particularly one combining homeopathic plant materials, bacterial polysaccharide antigens, and inert excipients — does not correspond to any single node in the DrugBank or knowledge graph vocabulary. DrugBank query returned one result but did not yield a valid `drugbank_id`, indicating a partial or ambiguous match.

**Mechanistic incompatibility with standard pipeline.** The mixture spans mechanistically unrelated categories: (1) Aconitum, Bryonia, and Gelsemium are classical homeopathic materia medica with no accepted pharmacokinetic or pharmacodynamic profile in evidence-based databases; (2) Neisseria meningitidis Group A capsular polysaccharide antigen and Streptococcus pyogenes lysate are immunological components typically found in vaccines or nosodes; (3) silicon dioxide and sodium carbonate are standard pharmaceutical excipients. Without a unified MOA or target protein, the repurposing algorithm cannot assign disease-node probabilities.

**Regulatory status.** This combination has no approved indication in any jurisdiction captured by the TxGNN data pipeline (US FDA, Taiwan FDA), which removes the anchor point normally used to contextualize predicted new indications.

---

## US Market Information

<!-- review:begin us-lic-20261201s-aconitum_napellus_whole_bryonia_alba_root_gelsemiu-1 -->

> **Review correction (2026-12-01)**: Originally stated: "No approved licenses found." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-aconitum_napellus_whole_bryonia_alba_root_gelsemiu-1 -->

The current FDA application and NDC listing status of this compound is shown in the Quick Overview.

<!-- review:begin us-lic-20261105-aconitum_napellus_whole_bryonia_alba_root_gelsemiu-1 -->

> **Review correction (2026-12-01)**: Originally stated: "This compound is not registered with the US FDA or Taiwan TFDA." Removed: leftover template text about Taiwan's TFDA, which does not apply to this US page. Updated 2026-12-01: fixed licence counts/status removed; the current state is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261105-aconitum_napellus_whole_bryonia_alba_root_gelsemiu-1 -->

---

## Safety Considerations

Please refer to the package insert for safety information. No DDI records, key warnings, or contraindication data were returned for this compound.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN pipeline cannot evaluate a multi-component mixture lacking a unified DrugBank identity and approved indication anchor. There is currently no evidence base — clinical, observational, or mechanistic — that would support a repurposing recommendation.

**To proceed, the following is needed:**

- **Clarify product identity**: Determine whether this is a registered homeopathic preparation, a nosode vaccine, or an experimental immunostimulant, and obtain the corresponding regulatory product code or DrugBank ID for each active component.
- **Decompose and run per-component**: If repurposing analysis is desired, submit each pharmacologically active ingredient (e.g., Aconitum napellus alkaloids such as aconitine, Gelsemium alkaloids such as gelsemine) as a separate TxGNN query with individual DrugBank IDs.
- **Clarify therapeutic intent**: Establish the original clinical context (homeopathic indication, immunotherapy, adjuvant) before any mechanistic or repurposing analysis is attempted.
- **Obtain package insert**: If a product under this formulation exists in any jurisdiction, retrieve the prescribing information to document safety profile and approved use.
- **YMYL note**: All outputs from this pipeline are for research reference only and do not constitute medical advice. Any repurposing candidate requires prospective clinical validation before application.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "or Taiwan TFDA" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “no approved licenses found” → removed (pointer follows from the reissued record) | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

