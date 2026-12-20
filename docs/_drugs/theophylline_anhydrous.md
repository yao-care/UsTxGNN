---
layout: default
title: Theophylline Anhydrous
parent: Model Prediction Only (L5)
nav_order: 1438
evidence_level: L5
indication_count: 6
drugbank_id: DB00277
monitor_inn: "Theophylline"
predicted_indications: ["thrombotic disease", "nasal cavity disease", "laryngotracheitis", "tracheal disease", "pharyngitis", "acute laryngopharyngitis"]
last_modified_at: 2026-12-20
description: "Theophylline Anhydrous: predicted new indication Thrombotic disease (evidence level L5). In the US: 127 FDA applications (23 active)"
---

# Theophylline Anhydrous
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Theophylline Anhydrous: Thrombotic disease
{: .text-alpha }

## One-Sentence Summary

Theophylline anhydrous is a methylxanthine drug that acts as a nonselective phosphodiesterase inhibitor and adenosine receptor antagonist.
The TxGNN model predicts it may be effective for **thrombotic disease**, but the data compiled for this report contain **no clinical trials** and **18 publications**, none of which tests theophylline for thrombosis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Thrombotic disease |
| TxGNN Prediction Score | 0.9962 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 23 of 127) |
| Authorization Number | 127 (active: 23) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Theophylline inhibits phosphodiesterases, which raises cyclic AMP in platelets. In principle this could reduce platelet aggregation. It also blocks adenosine receptors, which could modulate platelet reactivity.

The mechanistic link is uncertain, however. Adenosine A2A receptor antagonism could oppose the antiplatelet effect of endogenous adenosine, so the net direction of effect is unclear. According to the Mechanism of Action section of the FDA-approved prescribing information for theophylline anhydrous: "Theophylline has two distinct actions in the airways of patients with reversible obstruction: smooth muscle relaxation (i.e., bronchodilation) and suppression of the response of the airways to stimuli (i.e., non-bronchodilator prophylactic effects)." ([DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410), label version 2024-07-08; accessed 2026-12-20.) The high TxGNN score is a computational prediction only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The retrieved publications are mostly about platelet biology, blood-sample handling, or other drugs. None is a clinical study of theophylline for thrombotic disease. The items below are those closest to the topic.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6771102](https://pubmed.ncbi.nlm.nih.gov/6771102/) | 1980 | Review | CRC Critical Reviews in Biochemistry | Prostacyclin raises platelet cAMP and prevents aggregation, the pathway that PDE inhibition would also affect |
| [8981060](https://pubmed.ncbi.nlm.nih.gov/8981060/) | 1996 | Laboratory study | General Pharmacology | Milrinone and adenosine inhibit human platelet response via cAMP; not a theophylline study |
| [2780453](https://pubmed.ncbi.nlm.nih.gov/2780453/) | 1989 | Case report | Postgraduate Medical Journal | Fatal theophylline toxicity in a patient with acute pulmonary artery thrombosis; thrombosis impaired theophylline metabolism |
| [5605983](https://pubmed.ncbi.nlm.nih.gov/5605983/) | 1967 | Clinical report | Annali di Ottalmologia e Clinica Oculistica | Electroretinographic monitoring of theophylline nicotinate in retinal vascular disease |
| [4776567](https://pubmed.ncbi.nlm.nih.gov/4776567/) | 1973 | Clinical report | Minerva Cardioangiologica | Theophylline nicotinate derivative in chronic obliterating peripheral arteriopathy |
| [32824700](https://pubmed.ncbi.nlm.nih.gov/32824700/) | 2020 | Methods study | Cells | Anticoagulation and sample processing affect blood microRNA measurements |
| [29220362](https://pubmed.ncbi.nlm.nih.gov/29220362/) | 2017 | Methods study | PLoS One | Plasma preparation is essential for measuring platelet-stored molecules |
| [749930](https://pubmed.ncbi.nlm.nih.gov/749930/) | 1978 | Assay study | British Journal of Haematology | Platelet factor 4 radioimmunoassay; theophylline is used only as a sample additive |

## US Market Information

Theophylline anhydrous has 127 US licence records, of which 23 are valid single-ingredient licences and 104 are cancelled. Representative valid licences are listed below. The local records carry no approved-indication text.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040086 | THEOPHYLLINE | RHODES PHARMS | Tablet, extended release; oral | Valid |
| ANDA040560 | THEOPHYLLINE | MPP PHARMA | Tablet, extended release; oral | Valid |
| ANDA081034 | Theo-24 | ENDO USA, Inc. | Capsule, extended release; oral | Valid |
| ANDA081236 | THEOPHYLLINE | HERITAGE PHARMA AVET | Tablet, extended release; oral | Valid |
| ANDA087400 | THEOPHYLLINE | NOSTRUM PHARMS LLC | Tablet, extended release; oral | Valid |

Showing 5 of 127 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

Theophylline has a narrow therapeutic window, and toxicity above certain blood levels is well recognised. One retrieved case report describes fatal theophylline toxicity precipitated by acute pulmonary artery thrombosis, which impaired theophylline clearance.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No trial or publication directly tests theophylline for thrombotic disease, so the evidence level is L5. The high TxGNN score is a computational prediction only, and the mechanistic direction of effect is uncertain. Theophylline's narrow therapeutic index adds a safety concern.

**To proceed, the following is needed:**
- Preclinical or clinical studies of theophylline's effect on platelet aggregation or thrombosis
- Detailed mechanism-of-action data, including the net effect of PDE inhibition versus adenosine antagonism on platelets
- Package insert warnings, contraindications and drug-interaction data
- A comparison with established antithrombotic therapy

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the compiled data, and t" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

