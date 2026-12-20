---
layout: default
title: Prednisolone Sodium
parent: High Evidence (L1-L2)
nav_order: 1255
evidence_level: L2
indication_count: 9
drugbank_id: DB00860
monitor_inn: "Prednisolone"
predicted_indications: ["alopecia areata", "alopecia mucinosa", "telogen effluvium", "Quinquaud's folliculitis decalvans", "hereditary hypotrichosis with recurrent skin vesicles", "alopecia antibody deficiency", "alopecia-intellectual disability-hypergonadotropic hypogonadism syndrome", "atrichia with papular lesions", "prolapse of lacrimal gland"]
last_modified_at: 2026-12-20
description: "Prednisolone Sodium: predicted new indication Alopecia areata (evidence level L2). In the US: no FDA application or NDC listing in this data"
---

# Prednisolone Sodium
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **9** 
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

## Prednisolone Sodium: Alopecia areata
{: .text-alpha }

## One-Sentence Summary

Prednisolone sodium is a glucocorticoid with broad anti-inflammatory and immunosuppressive activity.
The TxGNN model predicts it may be effective for **alopecia areata**, with **0 registered clinical trials** but **20 publications** (including systematic reviews, a network meta-analysis and a placebo-controlled pulse-therapy study) addressing this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alopecia areata |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L2 (provisional) |
| US Market Status | Not marketed (no license on record) |
| Authorization Number | 0 |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for prednisolone sodium: "Prednisolone is a synthetic adrenocortical steroid drug with predominantly glucocorticoid properties. Some of these properties reproduce the physiological actions of endogenous glucocorticosteroids, but others do not necessarily reflect any of the adrenal hormones' normal functions; they are seen only after administration of large therapeutic doses of the drug." ([DailyMed: Orapred Odt (prednisolone sodium phosphate) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e379543-c4cf-4e72-953b-db15b7f0c2a1), label version 2025-06-03; accessed 2026-12-20.) Based on known information, prednisolone is a glucocorticoid whose general effects include suppression of T-cell activation and inflammatory cytokine production.

Alopecia areata is a T-cell-mediated autoimmune disease. Cytotoxic CD8+ T cells attack hair follicles after their immune privilege collapses. An immunosuppressive glucocorticoid is therefore biologically plausible as a treatment. One included study also reports that oral pulse steroids alter serum and tissue TNF-α levels in alopecia areata, which is consistent with this mechanism.

Relapse after withdrawal is common, and long-term high-dose steroid use is limited by cumulative adverse effects. This is why pulse and sequential low-dose regimens have been studied.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37870096](https://pubmed.ncbi.nlm.nih.gov/37870096/) | 2023 | Network meta-analysis | Cochrane Database Syst Rev | Compares immunosuppressants, hair growth stimulants and contact immunotherapy for alopecia areata |
| [30191561](https://pubmed.ncbi.nlm.nih.gov/30191561/) | 2019 | Systematic review | Australas J Dermatol | Reviews randomised trials of systemic treatments; evidence for efficacy is variable |
| [15692475](https://pubmed.ncbi.nlm.nih.gov/15692475/) | 2005 | RCT (placebo-controlled, per title) | J Am Acad Dermatol | Oral pulse prednisolone in alopecia areata; earlier studies were not randomised or placebo-controlled |
| [37992355](https://pubmed.ncbi.nlm.nih.gov/37992355/) | 2023 | Review | Dermatol Pract Concept | Reviews efficacy, relapse rates, side effects and prognostic factors of corticosteroid pulse therapy |
| [36461625](https://pubmed.ncbi.nlm.nih.gov/36461625/) | 2023 | Review | Pediatr Dermatol | Reviews dosing regimens and side effects of pulse corticosteroids in children; regimens are not well established |
| [21572877](https://pubmed.ncbi.nlm.nih.gov/21572877/) | 2009 | Clinical study | Dermato-endocrinology | Medium-dose prednisolone pulse therapy; effective in early stages but side effects may lead to discontinuation |
| [28140540](https://pubmed.ncbi.nlm.nih.gov/28140540/) | 2017 | Clinical study | J Dtsch Dermatol Ges | Sequential high- then low-dose systemic corticosteroids in severe childhood alopecia areata |
| [26179196](https://pubmed.ncbi.nlm.nih.gov/26179196/) | 2015 | Long-term follow-up study | Dermatol Ther | Oral pulse plus topical corticosteroid in 65 children with severe disease, median follow-up 96 months |
| [32779249](https://pubmed.ncbi.nlm.nih.gov/32779249/) | 2020 | Retrospective study | J Eur Acad Dermatol Venereol | Azathioprine, methotrexate and cyclosporine as steroid-sparing agents in 138 patients with chronic disease |
| [30294905](https://pubmed.ncbi.nlm.nih.gov/30294905/) | 2019 | Mechanistic study | J Cosmet Dermatol | TNF-α changes as a possible mechanism of oral pulse steroids |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Several reviews, a network meta-analysis and a placebo-controlled pulse prednisolone study address this disease directly, and the mechanism is plausible. The evidence level is provisional, however. It rests on titles and abstracts, no registered trials were supplied, and the design of the 2005 study is not confirmed. Relapse after withdrawal and steroid adverse effects also limit use.

**To proceed, the following is needed:**
- Package insert warnings and contraindications (a blocking data gap)
- Mechanism of action data from DrugBank
- Confirmation of the design and phase of the 2005 placebo-controlled study
- A relapse-prevention and steroid-toxicity monitoring plan, particularly for children
- Clarification of the US regulatory and product status of this drug

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Orapred Odt (prednisolone sodium phosphate) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e379543-c4cf-4e72-953b-db15b7f0c2a1) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

