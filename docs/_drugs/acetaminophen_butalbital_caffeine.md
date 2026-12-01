---
layout: default
title: Acetaminophen Butalbital Caffeine
parent: Model Prediction Only (L5)
nav_order: 98
evidence_level: L5
indication_count: 0
noindex: true
sitemap: false
last_modified_at: 2026-11-06
predicted_indications: []
---

# Acetaminophen Butalbital Caffeine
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

## Acetaminophen / Butalbital / Caffeine: Drug Repurposing Evaluation — No Prediction Available
{: .text-alpha }

## One-Sentence Summary

Acetaminophen / Butalbital / Caffeine is a fixed-dose analgesic combination (commonly known as Fioricet) used for tension-type headaches and migraine relief.
The TxGNN model returned **no predicted new indications** for this combination in the current pipeline run.
Without a repurposing candidate, a full evidence-based evaluation cannot be completed — this report documents the data gaps and recommends remediation steps before proceeding.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not available in data pack |
| Predicted New Indication | None (TxGNN returned no candidates) |
| TxGNN Prediction Score | N/A |
| Evidence Level | L5 — No prediction returned |
| US Market Status | Marketed (active FDA-approved applications: 21 of 52) |
| Number of FDA Applications | 52 (active: 21) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

No repurposing prediction was returned by the TxGNN model for this combination. As a result, no mechanistic rationale or indication bridge can be constructed at this stage.

Currently, detailed mechanism of action data is not available. Based on known information, Acetaminophen / Butalbital / Caffeine is a three-component combination: acetaminophen provides analgesia and antipyresis, butalbital (a short-acting barbiturate) provides muscle relaxation and sedation, and caffeine acts as an adjuvant analgesic by enhancing CNS penetration and promoting cerebrovascular constriction. Its efficacy in tension-type headache has been established in clinical practice, and mechanistically the combination may be applicable to other pain or headache disorders — but this requires a formal TxGNN run with a correctly mapped DrugBank ID.

The most likely reason for the empty prediction is that the `drugbank_id` field is null, which prevents the knowledge graph from anchoring the drug in the TxGNN embedding space. Resolving this mapping gap is the critical prerequisite for any repurposing analysis.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

*(No predicted indication available — trial search requires a target indication.)*

---

## Literature Evidence

Currently no related literature available.

*(No predicted indication available — literature search requires a target indication.)*

---

## US Market Information

The current FDA application and NDC listing status of this combination is shown in the Quick Overview; the earlier query used the name `"ACETAMINOPHEN; BUTALBITAL; CAFFEINE"`.

<!-- review:begin us-lic-20261201s-acetaminophen_butalbital_caffeine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "No US FDA license records were returned for this drug combination under the queried name" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-acetaminophen_butalbital_caffeine-1 -->

> **Note:** This combination is commercially available in the US under brand names such as Fioricet and Esgic. The zero-result query likely reflects a name formatting mismatch (semicolon-delimited multi-ingredient string vs. individual ingredient queries). It is recommended to requery using the individual active ingredients or the brand name.

---

## Safety Considerations

Please refer to the package insert for safety information.

> Key warnings, contraindications, and drug interaction data were not available in this Evidence Pack. Butalbital carries well-known risks of dependence and overuse headache; acetaminophen carries hepatotoxicity risk at high doses. A full safety review is required before any repurposing effort proceeds.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN model returned no predicted indications for this combination, and the DrugBank ID is missing — without a knowledge graph anchor, no repurposing candidates can be generated or evaluated. All safety and regulatory data fields are also absent.

**To proceed, the following is needed:**

1. **Resolve DrugBank mapping** — Query DrugBank API for each individual active ingredient (acetaminophen DB00316, butalbital DB01083, caffeine DB00201) and assign the correct `drugbank_id` to re-run TxGNN prediction.
2. **Fix regulatory query** — Requery the US FDA database using ingredient-level searches or the brand name "Fioricet" to retrieve NDA records and approved indications.
3. **Retrieve MOA data** — Pull mechanism of action from DrugBank for each component to enable mechanistic plausibility scoring.
4. **Retrieve safety data** — Download the prescribing information to populate key warnings and contraindications, which are currently blocking the safety screen (DG001, severity: Blocking).
5. **Re-run pipeline** — After resolving the above gaps, re-execute the full TxGNN pipeline to obtain predicted indications and generate a complete evaluation report.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “no records returned” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

