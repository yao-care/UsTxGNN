---
layout: default
title: Mupirocin Calcium
parent: Model Prediction Only (L5)
nav_order: 1080
evidence_level: L5
indication_count: 2
drugbank_id: DB00410
monitor_inn: "Mupirocin"
predicted_indications: ["pleural empyema (disease)", "punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-12-20
description: "Mupirocin Calcium: predicted new indication Pleural empyema (disease) (evidence level L5). In the US: 9 FDA applications (6 active)"
---

# Mupirocin Calcium
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Mupirocin Calcium: Pleural empyema (disease)
{: .text-alpha }

## One-Sentence Summary

Mupirocin calcium is a topical antibacterial marketed in the United States as cream and ointment products. The TxGNN model predicts it may be effective for **pleural empyema**, but the data compiled for this report contain **no clinical trials and no publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural empyema (disease) |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 6 of 9) |
| Authorization Number | 9 (active: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for mupirocin calcium: "Mupirocin is an RNA synthetase inhibitor antibacterial. […] Mupirocin inhibits bacterial protein synthesis by reversibly and specifically binding to bacterial isoleucyl-transfer RNA (tRNA) synthetase. Mupirocin is bactericidal at concentrations achieved by topical administration." ([DailyMed: mupirocin prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1692855a-c6c1-4c30-aaa8-a761d635d931), label version 2026-10-29; accessed 2026-12-20.) Mupirocin is generally known as a topical antibacterial that acts against Gram-positive bacteria, particularly staphylococci and streptococci. This general background is not drawn from the compiled data and should be verified.

Pleural empyema is a bacterial infection of the pleural space, so an antibacterial agent is conceptually relevant. However, the available mupirocin products are all topical (cream) or ointment forms for application to the skin. They are not designed for systemic or intrapleural delivery, so it is unclear how the drug could reach the site of infection at a useful concentration. The TxGNN score is high (0.9949), but a score alone does not establish efficacy, and no study in the compiled data tests this use.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA201587 | MUPIROCIN | GLENMARK PHARMS | Cream; topical | Valid |
| ANDA207116 | MUPIROCIN | SUN PHARMA CANADA | Cream; topical | Valid |
| ANDA213053 | MUPIROCIN | ALEMBIC | Cream; topical | Valid |
| ANDA213076 | MUPIROCIN | ENCUBE | Cream; topical | Valid |
| ANDA214811 | MUPIROCIN | AMNEAL | Cream; topical | Valid |

Showing 5 of 9 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Nine licences are listed in total: 6 valid and 3 cancelled. The products are topical creams plus one ointment (a cancelled brand product).

## Safety Considerations

Please refer to the package insert for safety information. No interaction records were found in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score but no supporting trials or publications, and the marketed forms are topical products that do not obviously suit treatment of a pleural infection. Evidence is at the model-prediction level only.

**To proceed, the following is needed:**
- Mechanism of action data and a clear rationale for how a topical agent could act in pleural empyema
- A route and formulation assessment (the current products are not suited to intrapleural or systemic use)
- Package insert warnings and contraindications
- Any preclinical or clinical studies directly addressing pleural empyema

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: mupirocin prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1692855a-c6c1-4c30-aaa8-a761d635d931) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

