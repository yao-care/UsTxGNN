---
layout: default
title: Betamethasone Dipropionate
parent: Model Prediction Only (L5)
nav_order: 455
evidence_level: L5
indication_count: 7
drugbank_id: DB00443
monitor_inn: "Betamethasone"
predicted_indications: ["alopecia mucinosa", "telogen effluvium", "Quinquaud's folliculitis decalvans", "alopecia antibody deficiency", "hereditary hypotrichosis with recurrent skin vesicles", "alopecia-intellectual disability-hypergonadotropic hypogonadism syndrome", "atrichia with papular lesions"]
last_modified_at: 2026-12-19
description: "Betamethasone Dipropionate: predicted new indication Alopecia mucinosa (evidence level L5). In the US: 78 FDA applications (40 active)"
---

# Betamethasone Dipropionate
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

## Betamethasone Dipropionate: Alopecia mucinosa
{: .text-alpha }

## One-Sentence Summary

Betamethasone dipropionate is a potent topical corticosteroid with anti-inflammatory and immunosuppressive effects.
The TxGNN model predicts it may be useful for **alopecia mucinosa (follicular mucinosis)**, with a score of 0.9997.
Evidence is very thin: **no clinical trials** and **1 publication** (a 1964 case series with a review of therapy).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alopecia mucinosa |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 40 of 78) |
| Number of FDA Applications | 78 (active: 40) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for betamethasone dipropionate: "Corticosteroids play a role in cellular signaling, immune function, inflammation, and protein regulation; however, the precise mechanism of action of SERNIVO Spray in the treatment of adults with mild to moderate plaque psoriasis is unknown." ([DailyMed: Sernivo (betamethasone dipropionate) prescribing information, Primus Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b1b3d1b0-da9b-11eb-ad76-0800200c9a66), label version 2026-12-11; accessed 2026-12-19.) Betamethasone dipropionate is a potent topical corticosteroid, and drugs of this class are known to suppress inflammation and local immune activity.

Follicular mucinosis is characterised by mucin deposition in hair follicles together with a perifollicular inflammatory infiltrate. A corticosteroid could plausibly reduce that infiltrate, which gives the prediction some biological logic.

The caveats are significant. The only retrieved publication is a 1964 case series with a therapy review, and it does not provide controlled data on this drug. The idiopathic form of the disease often remits on its own, which makes it hard to attribute any improvement to treatment. Because the single publication is old, uncontrolled, and lacks a retrievable abstract in the compiled data, it cannot be confirmed as directly evaluating betamethasone dipropionate for this disease. The evidence level is therefore set at L5, model prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14164963](https://pubmed.ncbi.nlm.nih.gov/14164963/) | 1964 | Case series / Review | Archives of Dermatology | Report of three cases of follicular mucinosis (alopecia mucinosa) with a review of therapy; no abstract available and no controlled data |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA070275 | BETAMETHASONE DIPROPIONATE | FOUGERA PHARMS INC | Lotion; topical | Valid |
| ANDA070885 | BETAMETHASONE DIPROPIONATE | ACTAVIS MID ATLANTIC | Cream; topical | Valid |
| ANDA071012 | BETAMETHASONE DIPROPIONATE | ACTAVIS MID ATLANTIC | Ointment; topical | Valid |
| ANDA071467 | BETAMETHASONE DIPROPIONATE | COSETTE PHARMS NC | Lotion; topical | Valid |
| ANDA072538 | BETAMETHASONE DIPROPIONATE | PADAGIS US | Lotion; topical | Valid |

Showing 5 of 78 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Both single-ingredient and combination licences are currently valid; the current counts are shown in the Quick Overview and in the table under US Market Information. Combination products are not described here as approvals of the single ingredient.

<!-- review:begin us-lic-20261222-betamethasone_dipropionate-1 -->

> **Review correction (2026-12-22)**: Originally stated: "At least some single-ingredient licences are currently valid (28 valid single-ingredient licences, plus 12 valid combination licences)." 更正：正文寫死的張數跟 FDA 資料不符（批次補收證據包後張數改變）。改成不寫死數字，指向概覽表與程式許可證表。. Source: [Drugs@FDA（openFDA，本站證據包）](https://open.fda.gov/apis/drug/drugsfda/).

<!-- review:end us-lic-20261222-betamethasone_dipropionate-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but the only supporting study is a 1964 uncontrolled case series with no retrievable abstract, and no trials exist. The spontaneous remission seen in idiopathic follicular mucinosis further weakens any inference of benefit.

**To proceed, the following is needed:**
- Mechanism of action data and package insert warnings and contraindications
- Review of the full text of the 1964 case series to see which treatments were used and with what outcome
- A systematic search for more recent case series or controlled studies of topical corticosteroids in follicular mucinosis
- If supportive signals emerge, a small, controlled study that accounts for spontaneous remission

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sernivo (betamethasone dipropionate) prescribing information, Primus Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b1b3d1b0-da9b-11eb-ad76-0800200c9a66) |
| 2026-12-22 | 張數改成不寫死 | Corrected | [Drugs@FDA（openFDA，本站證據包）](https://open.fda.gov/apis/drug/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

