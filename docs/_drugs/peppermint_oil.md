---
layout: default
title: Peppermint Oil
parent: Model Prediction Only (L5)
nav_order: 1031
evidence_level: L5
indication_count: 10
monitor_inn: "PEPPERMINT OIL"
predicted_indications: ["leprosy", "pneumocystosis", "coronary artery disease", "myocardial ischemia", "echinococcus granulosus infectious disease", "polyp of vocal cord", "uterine polyp", "polyp of middle ear", "cardiovascular disease", "polyp of frontal sinus"]
last_modified_at: 2026-11-24
description: "Peppermint Oil: predicted new indication Leprosy (evidence level L5). In the US: no FDA-approved application; 9 OTC monograph/unapproved NDC listings"
---

# Peppermint Oil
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

## Peppermint Oil: Leprosy
{: .text-alpha }

## One-Sentence Summary

The TxGNN model ranks **leprosy** first, but the only prediction with any supporting evidence is **Cardiovascular Disease**, which is the one evaluated here.
That prediction has **1 completed small trial** and **2 directly relevant publications**, both on hypertension rather than cardiovascular disease outcomes.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Leprosy |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| US Market Status | Marketed (no FDA-approved application; OTC monograph / unapproved listings: 9) |
| Number of FDA Applications | 0 |
| Recommended Decision | Hold (research question only) |

**Note on the top-ranked predictions:** The nine other predictions (leprosy 0.9980, pneumocystosis 0.9958, coronary artery disease 0.9935, myocardial ischemia 0.9926, echinococcus granulosus infection 0.9925, and polyps of the vocal cord, uterus, middle ear and frontal sinus at 99.1%) have no clinical trials or publications. They are Level L5 (model prediction only) and are on Hold. Cardiovascular disease is reported here because it is the only prediction with supporting data.

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, peppermint oil is a plant-derived essential oil rich in menthol and flavonoids. No approved indication is recorded, so the relationship to an original indication cannot be assessed.

Mechanistically, a link to blood pressure is plausible but unvalidated. Menthol may relax smooth muscle, possibly through calcium channel modulation. One physiological study in healthy volunteers (PMID 30070742) found that gastric cooling with menthol increased cardiac parasympathetic activity and lowered heart rate. These findings suggest a possible effect on blood pressure, but they do not show an effect on cardiovascular disease outcomes.

The evidence is also indirect. The available trial tested surrogate cardiometabolic markers in people with mild-to-moderate hypertension, not coronary events, stroke, or mortality. The high TxGNN score is a model prediction and should not be read as clinical proof.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT05561543](https://clinicaltrials.gov/study/NCT05561543) | Not applicable | Completed | 40 | Effects of peppermint oil on cardiometabolic outcomes in mild-to-moderate hypertension. It is small and uses surrogate markers, not cardiovascular disease events. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42024666](https://pubmed.ncbi.nlm.nih.gov/42024666/) | 2026 | Placebo-controlled RCT | PLoS One | Twice-daily peppermint oil supplementation on cardiometabolic outcomes in pre- and stage 1 hypertension |
| [40333716](https://pubmed.ncbi.nlm.nih.gov/40333716/) | 2025 | RCT protocol | PLoS One | Protocol for the same placebo-controlled trial in pre- and stage 1 hypertension |
| [30070742](https://pubmed.ncbi.nlm.nih.gov/30070742/) | 2018 | Human physiological study | Exp Physiol | Gastric cooling and menthol increased cardiac parasympathetic activity in healthy adults |

The data compiled for this report also contained four publications that do not bear on peppermint oil efficacy. Two were formulation studies of other drugs (PMIDs 39139335 and 28889028), one was a breath-analysis methods paper (PMID 27277875), and one was a news digest (PMID 25037671). They are not listed above.

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDC 43405-098 | Eagle Brand Medicated Roll On Refresh | Borden Company (Private) Limited | Oil | NDC listing, no FDA application (OTC monograph drug) |
| NDC 72988-0013 | CO COOL | Lydia Co., Ltd. | Liquid | NDC listing, no FDA application (unapproved drug other) |
| NDC 55264-012 | SINSINPAP COOL | Sinsin Pharmaceutical Co., Ltd. | Patch | NDC listing, no FDA application (OTC monograph drug) |
| NDC 55264-020 | AREX SINSIN PAS | Sinsin Pharmaceutical Co., Ltd. | Patch | NDC listing, no FDA application (OTC monograph drug) |
| NDC 55264-021 | Arex Sinsin Pas | Sinsin Pharmaceutical Co., Ltd. | Patch | NDC listing, no FDA application (OTC monograph drug) |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

Please refer to the package insert for safety information. No warnings, contraindications, or drug interaction records were found in the data compiled for this report.

---

## Conclusion and Next Steps

**Decision: Hold (research question only)**

**Rationale:**
The prediction rests on one small, completed, non-phased trial and one related publication, both using surrogate hypertension endpoints. Evidence is at Level L4 and is not enough to support a move forward.

**To proceed, the following is needed:**
- Published results from NCT05561543 and the 2026 placebo-controlled trial (PMID 42024666), including effect sizes on blood pressure
- Larger, adequately powered trials in hypertension, followed by studies on cardiovascular disease outcomes
- Mechanism of action data for peppermint oil, especially vascular and calcium channel effects
- Safety information from the FDA package insert (warnings, contraindications) and drug interaction data
- Clarification of the regulatory status and intended product type, since the US entries in the FDA data are topical or rectal products (oils, liquids, patches, creams, ointment, suppositories), not oral formulations like those tested in the trials

<!-- review:begin us-lic-20261201s-peppermint_oil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of the regulatory status and intended product type, since the cancelled authorizations are for topical liquids and patches, not oral formulations like those tested in the trials" Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-peppermint_oil-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | “cancelled authorizations for topical liquids and patches” → US entries are topical/rectal products | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

