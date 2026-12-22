---
layout: default
title: Tacrolimus
parent: High Evidence (L1-L2)
nav_order: 1191
drugbank_id: DB00864
evidence_level: L1
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "TACROLIMUS"
predicted_indications: ["seborrheic dermatitis", "parapsoriasis"]
description: "Tacrolimus: predicted new indication Seborrheic dermatitis (evidence level L1). In the US: 26 FDA applications (23 active)"
---

# Tacrolimus
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **2** 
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

## Tacrolimus: Seborrheic dermatitis
{: .text-alpha }

## One-Sentence Summary

Tacrolimus is a calcineurin inhibitor originally used (as a topical ointment) for atopic eczema / atopic dermatitis.
The TxGNN model predicts it may be effective for **Seborrheic Dermatitis**,
with **2 clinical trials** (one completed Phase 3, one completed Phase 4) and **20 publications** currently supporting this direction, including a randomized, double-blind trial against ciclopiroxolamine.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Seborrheic dermatitis |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L1 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 26) |
| Number of FDA Applications | 26 (active: 23) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for tacrolimus: "Tacrolimus binds to an intracellular protein, FKBP-12. A complex of tacrolimus-FKBP-12, calcium, calmodulin, and calcineurin (an ubiquitous mammalian intracellular enzyme) is then formed and the phosphatase activity of calcineurin inhibited." ([DailyMed: Envarsus Xr (tacrolimus) prescribing information, Veloxis Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de2315b0-6344-43ac-9aea-3e3b68d828e7), label version 2025-02-26; accessed 2026-11-19.) Based on the known pharmacology of tacrolimus, it is a calcineurin inhibitor. It blocks NFAT-dependent T-cell activation and the release of pro-inflammatory cytokines (IL-2, IL-4, IFN-gamma, TNF-alpha).

Atopic dermatitis and seborrheic dermatitis are both chronic, relapsing inflammatory skin diseases. Seborrheic dermatitis involves an inflammatory response to *Malassezia* yeast and skin barrier dysfunction. Topical calcineurin inhibition therefore plausibly reduces this inflammation, and the mechanism overlaps with the approved atopic dermatitis use. Clinical studies of tacrolimus ointment as maintenance therapy in facial seborrheic dermatitis support this reasoning.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02004860](https://clinicaltrials.gov/study/NCT02004860) | Phase 3 | Completed | 120 | Tacrolimus ointment (Protopic) as maintenance treatment of severe seborrheic dermatitis on the adult face, aiming to reduce relapses and steroid use. Randomization and blinding details should be verified. |
| [NCT01591070](https://clinicaltrials.gov/study/NCT01591070) | Phase 4 | Completed | 104 | Proactive once- or twice-weekly 0.1% tacrolimus ointment to keep adult facial seborrheic dermatitis in remission and reduce exacerbations |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33010323](https://pubmed.ncbi.nlm.nih.gov/33010323/) | 2021 | RCT (multicenter, double-blind) | J Am Acad Dermatol | Tacrolimus 0.1% vs ciclopiroxolamine 1% for maintenance therapy in severe facial seborrheic dermatitis |
| [26512166](https://pubmed.ncbi.nlm.nih.gov/26512166/) | 2015 | Clinical study | Ann Dermatol | Maintenance therapy of facial seborrheic dermatitis with 0.1% tacrolimus ointment |
| [27804089](https://pubmed.ncbi.nlm.nih.gov/27804089/) | 2017 | Systematic review | Am J Clin Dermatol | Topical treatment of facial seborrheic dermatitis (antifungals, keratolytics, corticosteroids) |
| [31476936](https://pubmed.ncbi.nlm.nih.gov/31476936/) | 2019 | Review | J Cutan Med Surg | Off-label use of topical calcineurin inhibitors across dermatologic disorders |
| [11770914](https://pubmed.ncbi.nlm.nih.gov/11770914/) | 2001 | Review | Semin Cutan Med Surg | Topical tacrolimus and pimecrolimus used in psoriasis, seborrheic dermatitis, lichen planus and other conditions |
| [17685874](https://pubmed.ncbi.nlm.nih.gov/17685874/) | 2007 | Review | Expert Opin Investig Drugs | New roles for topical tacrolimus beyond atopic dermatitis |
| [19213227](https://pubmed.ncbi.nlm.nih.gov/19213227/) | 2009 | Review | J Drugs Dermatol | Current status and therapeutic horizons for facial seborrheic dermatitis |
| [15461548](https://pubmed.ncbi.nlm.nih.gov/15461548/) | 2004 | Review | Expert Opin Pharmacother | Tacrolimus ointment in atopic dermatitis and other inflammatory skin diseases |
| [39219446](https://pubmed.ncbi.nlm.nih.gov/39219446/) | 2024 | Systematic review / network meta-analysis | Clin Exp Allergy | Topical anti-inflammatory treatments for eczema (indirect evidence) |
| [20347654](https://pubmed.ncbi.nlm.nih.gov/20347654/) | 2010 | Review | Clin Dermatol | Tinea incognito can be caused by topical tacrolimus and may mimic seborrheic dermatitis (misdiagnosis caution) |

## US Market Information

The main ones are:

<!-- review:begin us-lic-20261106-tacrolimus-2 -->

> **Review correction (2026-11-06)**: Originally stated: "There are currently 13 valid licenses. The main ones are:" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tacrolimus-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA065461 | TACROLIMUS | SANDOZ | Capsule; oral | Valid |
| ANDA090509 | TACROLIMUS | DR REDDYS LABS LTD | Capsule; oral | Valid |
| ANDA090596 | TACROLIMUS | MYLAN | Capsule; oral | Valid |
| ANDA090687 | TACROLIMUS | STRIDES PHARMA | Capsule; oral | Valid |
| ANDA090802 | TACROLIMUS | PANACEA | Capsule; oral | Valid |

Showing 5 of 26 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Contraindications from the knowledge graph (not label text):** The knowledge graph links tacrolimus to conditions including hypertension, long QT syndrome / torsades de pointes, liver failure, kidney disease, epilepsy, hyperglycemia and diabetes, active infections (including herpes simplex and herpes zoster), lymphoma and other cancers, and progressive multifocal leukoencephalopathy. Many of these relate to systemic (oral) tacrolimus and may not apply equally to topical use.
- **Drug interactions:** 100 interactions were found. Major-level interactions include amphotericin B (including lipid complex), loperamide, mesalazine, balsalazide and omeprazole. Moderate-level examples include famotidine, rabeprazole, metformin, pioglitazone, aprepitant, and several corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide).
- **Cancer risk:** A 2023 systematic review and meta-analysis evaluated cancer risk with topical calcineurin inhibitors, so long-term safety monitoring is warranted.
- **Misdiagnosis risk:** Topical immunomodulators can mask fungal infections (tinea incognito), so diagnosis should be confirmed before use.

Please also refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
A completed Phase 3 trial and a completed Phase 4 study in facial seborrheic dermatitis, plus a published double-blind randomized trial, directly support the prediction. The mechanism is plausible and shared with the approved atopic dermatitis use. Evidence is rated L1 per the project criteria, but only one Phase 3 trial is listed, so confirmation is advisable. Label-level safety data is missing.

<!-- review:begin us-lic-20261106-tacrolimus-1 -->

> **Review correction (2026-11-06)**: Originally stated: "The US licences are all cancelled, and label-level safety data is missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tacrolimus-1 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently missing)
- Detailed mechanism-of-action data from DrugBank
- Verification of randomization, blinding and results for NCT02004860 and the published trial
- A US regulatory pathway review
- A long-term safety monitoring plan (cancer risk, infection) and age/duration limits consistent with labeling

**Other predictions (for reference):**
- **Parapsoriasis (0.9924, L4, Hold):** Evidence is limited to two case reports of pityriasis lichenoides, with no clinical trials. The high TxGNN score is a prediction, not clinical validation.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "The US licences are all cancelled, and l" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "There are currently 13 valid licenses" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Envarsus Xr (tacrolimus) prescribing information, Veloxis Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de2315b0-6344-43ac-9aea-3e3b68d828e7) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

