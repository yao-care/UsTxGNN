---
layout: default
title: Carboplatin
parent: Model Prediction Only (L5)
nav_order: 497
evidence_level: L5
indication_count: 9
monitor_inn: "CARBOPLATIN"
predicted_indications: ["rectum mucinous adenocarcinoma", "colon mucinous adenocarcinoma", "adult germ cell tumor", "cervical mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma", "endometrial mucinous adenocarcinoma", "villoglandular endometrial endometrioid adenocarcinoma", "endometrial mixed adenocarcinoma", "extrahepatic bile duct mucinous adenocarcinoma"]
last_modified_at: 2026-11-24
description: "Carboplatin: predicted new indication rectum mucinous adenocarcinoma (evidence level L5). In the US: 37 FDA applications (14 active)"
---

# Carboplatin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Carboplatin: platinum-based cytotoxic chemotherapy → rectum mucinous adenocarcinoma
{: .text-alpha }

## One-Sentence Summary

Carboplatin is a platinum-based cytotoxic chemotherapy drug that has been marketed in the United States as an injectable (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be useful for **rectum mucinous adenocarcinoma** (TxGNN score 0.9928). **No clinical trials and no publications** were found for this disease, so the prediction rests on the model score alone.

<!-- review:begin us-lic-20261201m-carboplatin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Carboplatin is a platinum-based cytotoxic chemotherapy drug that is already marketed in the United States as an injectable." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-carboplatin-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | rectum mucinous adenocarcinoma |
| TxGNN Prediction Score | 0.9928 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 14 of 37) |
| Number of FDA Applications | 37 (active: 14) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for carboplatin: "Carboplatin is a platinum-based drug that binds to DNA and forms DNA cross-links. These crosslinks inhibit DNA replication and transcription and trigger cytotoxic processes that lead to cell death." ([DailyMed: Kyxata (carboplatin) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f91c48da-68d1-4aa7-89b8-d84a3e8b629b), label version 2026-11-09; accessed 2026-11-19.) Carboplatin belongs to the platinum class of chemotherapy drugs. Platinum agents generally act by damaging tumour-cell DNA, which blocks cell division and leads to cell death.

The prediction is probably driven by the similarity between mucinous adenocarcinoma of the rectum and the mucinous tumour types in which carboplatin is already used. This is an inference from the model score, not a demonstrated link. No study of carboplatin in this disease was found. Colorectal cancers are also generally considered less sensitive to platinum than the gynaecological tumours for which carboplatin is better established. The mechanistic case therefore remains hypothetical.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## US Market Information

Carboplatin has been marketed in the United States as injectable products (injection solution and injection) (current status: see the Quick Overview and the table under US Market Information). The local records do not include approved-indication text, and the licence list may be partial.

<!-- review:begin us-lic-20261201m-carboplatin-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Carboplatin is marketed in the United States as injectable products (injection solution and injection)." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-carboplatin-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076517 | CARBOPLATIN | HOSPIRA | Injectable; intravenous | Valid |
| ANDA077059 | CARBOPLATIN | HOSPIRA | Injectable; intravenous | Valid |
| ANDA077244 | CARBOPLATIN | HIKMA | Injectable; intravenous | Valid |
| ANDA077266 | CARBOPLATIN | FRESENIUS KABI USA | Injectable; intravenous | Valid |
| ANDA077269 | CARBOPLATIN | PHARMACHEMIE BV | Injectable; intravenous | Valid |

Showing 5 of 37 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (platinum class) |
| Myelosuppression Risk | High (thrombocytopenia, neutropenia and anaemia are typical dose-limiting effects) |
| Emetogenicity Classification | Moderate to high, depending on dose |
| Monitoring Items | CBC with differential and platelets, renal and liver function, electrolytes, hearing and peripheral neuropathy symptoms |
| Handling Protection | Must follow cytotoxic drug handling regulations |

---

## Safety Considerations

Package-insert warnings and contraindications are not available in the data compiled for this report. Please refer to the package insert for them.

**Drug Interactions** (100 interacting drugs recorded; main examples):
- **Moderate:** proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole), aminoglycosides (kanamycin, neomycin, streptomycin), vancomycin, metronidazole, tinidazole, rosuvastatin, simvastatin
- **Minor:** levofloxacin
- **Unknown severity:** calcitriol, glimepiride, mesalazine, doxycycline, clotrimazole

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support for this prediction is the model score (0.9928). There are no clinical trials or publications for rectum mucinous adenocarcinoma, so the evidence level is L5.

**To proceed, the following is needed:**
- Preclinical or clinical data showing carboplatin activity in this specific histology
- Comparison against current standard-of-care treatment for this disease
- Mechanism-of-action data and the package-insert safety information
- A safety monitoring plan, particularly for myelosuppression

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Kyxata (carboplatin) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f91c48da-68d1-4aa7-89b8-d84a3e8b629b) |
| 2026-12-01 | “Carboplatin is a platinum-based cytotoxic chemotherapy drug that is al…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Carboplatin is marketed in the United States as injectable products (i…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

