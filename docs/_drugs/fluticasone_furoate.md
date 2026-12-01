---
layout: default
title: Fluticasone Furoate
parent: Model Prediction Only (L5)
nav_order: 730
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-20
monitor_inn: "FLUTICASONE FUROATE"
predicted_indications: ["atopic eczema", "bronchitis", "2-hydroxyethyl methacrylate sensitization", "dermatitis, atopic", "contact dermatitis", "occupational dermatitis", "phototoxic dermatitis"]
description: "Fluticasone Furoate: predicted new indication Atopic eczema (evidence level L5). In the US: 4 FDA applications (4 active)"
---

# Fluticasone Furoate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Fluticasone Furoate: Atopic eczema
{: .text-alpha }

## One-Sentence Summary

Fluticasone furoate is a potent corticosteroid, originally used for asthma and allergic rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema**, but there are currently **0 registered clinical trials** and only **2 publications**, neither of which evaluates the drug for this condition.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 4 of 4) |
| Number of FDA Applications | 4 (active: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fluticasone furoate: "Fluticasone furoate is a synthetic trifluorinated corticosteroid with anti-inflammatory activity. Fluticasone furoate has been shown in vitro to exhibit a binding affinity for the human glucocorticoid receptor that is approximately 29.9 times that of dexamethasone and 1.7 times that of fluticasone propionate." ([DailyMed: Fluticasone Furoate Ellipta (fluticasone furoate) prescribing information, Prasco Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d3e797fc-2636-49a0-b89e-5246b18ee440), label version 2025-03-06; accessed 2026-11-19.) Based on known pharmacology, fluticasone furoate is a glucocorticoid receptor agonist with anti-inflammatory and immunosuppressive activity. It is already established for allergic airway disease (asthma and allergic rhinitis).

Atopic eczema is a Th2-driven allergic skin inflammation, which shares an allergic-inflammatory basis with the drug's original indications. Topical corticosteroids are an established class treatment for atopic eczema, so the prediction is biologically plausible.

However, the plausibility comes from the drug class, not from direct evidence for this molecule. The very high TxGNN score is a model prediction and not clinical evidence. The retrieved literature does not test fluticasone furoate in atopic eczema.

Other predicted indications were also reviewed. Bronchitis has indirect evidence (L3) from COPD and chronic cough studies, and is a more evidence-supported research question than atopic eczema. The remaining predictions (contact dermatitis, occupational dermatitis, phototoxic dermatitis, 2-hydroxyethyl methacrylate sensitization, asthma-related traits) rest on model prediction only. "Dermatitis, atopic" is a duplicate of atopic eczema, and "asthma-related traits, susceptibility to" is a genetic trait concept closely tied to the existing asthma indication, so it is not a true repurposing candidate.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin us-lic-20261106-fluticasone_furoate-1 -->

> **Review correction (2026-11-06)**: Originally stated: "Five of five authorizations are currently valid in the US market, as a single-ingredient or combination product, in the data compiled for this report." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluticasone_furoate-1 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19571596](https://pubmed.ncbi.nlm.nih.gov/19571596/) | 2009 | Review | Neuroimmunomodulation | Intranasal corticosteroids and adrenal suppression. It discusses how to assess HPA-axis effects in allergic rhinitis patients, who often also have asthma or atopic dermatitis. This is a safety paper and does not evaluate efficacy in eczema. |
| [40066386](https://pubmed.ncbi.nlm.nih.gov/40066386/) | 2025 | Case report | Indian J Otolaryngol Head Neck Surg | Case study of allergen immunotherapy in a patient with autoimmune disease. It mentions atopic dermatitis only in passing and does not involve fluticasone furoate. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA022051 | FLONASE SENSIMIST ALLERGY RELIEF | HALEON US HOLDINGS | Spray, metered; nasal | Valid |
| NDA205625 | ARNUITY ELLIPTA | GLAXOSMITHKLINE | Powder; inhalation | Valid |
| NDA204275 | BREO ELLIPTA | GLAXO GRP LTD | Powder; inhalation | Valid |
| NDA209482 | TRELEGY ELLIPTA | GLAXOSMITHKLINE | Powder; inhalation | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Knowledge-graph contraindications** (from drug-disease contraindication links, not package insert text): measles, herpes simplex virus keratitis, varicella zoster infection, fungal infectious disease, dermatophytosis, pulmonary tuberculosis, parasitic infection, infectious disease, adrenocortical insufficiency, Addison disease, adrenal gland hyperfunction, Cushing syndrome, ocular hypertension, glaucoma, lower respiratory tract disease, paranasal sinus disease, nasal cavity disease, upper respiratory tract disease.
- **Systemic corticosteroid effects**: the retrieved review highlights HPA-axis (adrenal) suppression as a concern with intranasal corticosteroids. This is relevant if the drug were used on large skin areas or over long periods.
- **Drug interactions**: no interaction records were found.

Please refer to the package insert for official warnings and contraindications, since label text was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The atopic eczema prediction is mechanistically plausible through the corticosteroid class, but there are no clinical trials and no literature evaluating fluticasone furoate for this condition. The package insert safety data are missing, so the evidence stays at L4.

<!-- review:begin us-lic-20261106-fluticasone_furoate-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US with 5 valid authorizations of 5, but the package insert safety data are missing, so the evidence stays at L4." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluticasone_furoate-2 -->

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data from DrugBank
- Evidence of fluticasone furoate use in atopic eczema, such as trials or comparative studies against established topical corticosteroids
- Assessment of a suitable topical formulation and route, since current products are inhaled or intranasal
- Verification of the regulatory and commercial path
- Consideration of bronchitis (L3) as a more evidence-supported alternative research question

<!-- review:begin us-lic-20261106-fluticasone_furoate-3 -->

> **Review correction (2026-11-06)**: Originally stated: "Verification of the regulatory and commercial path, given that the drug is marketed with 5 valid US authorizations of 5" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fluticasone_furoate-3 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Five of five authorizations are currently valid in the US market, as a single-ingredient or combination product, in the data compiled for th" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 5 valid authorizations of 5" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "given that the drug is marketed with 5 valid US authorizations of 5" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fluticasone Furoate Ellipta (fluticasone furoate) prescribing information, Prasco Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d3e797fc-2636-49a0-b89e-5246b18ee440) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

