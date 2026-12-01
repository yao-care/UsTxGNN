---
layout: default
title: Colchicine
parent: Model Prediction Only (L5)
nav_order: 547
evidence_level: L5
indication_count: 2
monitor_inn: "COLCHICINE"
predicted_indications: ["Plasmodium falciparum malaria", "dermatofibrosarcoma protuberans"]
last_modified_at: 2026-11-24
description: "Colchicine: predicted new indication Plasmodium falciparum malaria (evidence level L5). In the US: 34 FDA applications (25 active)"
---

# Colchicine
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

## Colchicine: Microtubule-disrupting agent → Plasmodium falciparum malaria
{: .text-alpha }

## One-Sentence Summary

Colchicine is a microtubule-disrupting agent that has been marketed in the United States as oral tablets and capsules (current status: see the Quick Overview and the table under US Market Information). The TxGNN model predicts it may be effective for **Plasmodium falciparum malaria**, but the data compiled for this report contain **0 clinical trials** and only **2 preclinical publications**, neither of which tests colchicine as a malaria treatment. This is a model prediction with a mechanistic rationale only.

<!-- review:begin us-lic-20261201m-colchicine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Colchicine is a microtubule-disrupting agent that is marketed in the United States as oral tablets and capsules." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-colchicine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Plasmodium falciparum malaria |
| TxGNN Prediction Score | 0.9960 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 25 of 34) |
| Number of FDA Applications | 34 (active: 25) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for colchicine: "Colchicine’s effectiveness as a treatment for gout has been postulated to be due to its ability to block neutrophil-mediated inflammatory responses induced by monosodium urate crystals in synovial fluid. Colchicine disrupts the polymerization of β-tubulin into microtubules, thereby preventing the activation, degranulation, and migration of neutrophils to sites of inflammation." ([DailyMed: Mitigare (colchicine) prescribing information, Hikma Specialty USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb5f9d85-6b81-49f8-bcd6-17b7bfbc10f2), label version 2026-10-16; accessed 2026-11-19.) Colchicine is generally known as a microtubule-disrupting agent that binds tubulin and interferes with cell division and cell movement.

The mechanistic link to malaria is a plausible biological idea: if the parasite's tubulin can be targeted, a tubulin binder might slow parasite growth. The two retrieved papers touch on this only indirectly. One studies how curcumin disrupts *P. falciparum* microtubules, and the other studies how the parasite transporter pfmdr1 changes drug susceptibility in mammalian cells. Neither shows that colchicine treats malaria.

A major concern is selectivity. Colchicine has a narrow therapeutic index, and doses needed for antiparasitic activity could cause toxicity in the human host. The high TxGNN score is a computational signal, not proof of efficacy.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23505424](https://pubmed.ncbi.nlm.nih.gov/23505424/) | 2013 | In vitro / preclinical | PLoS One | Curcumin disrupts microtubules in *P. falciparum*; supports parasite microtubules as a possible target, but does not test colchicine as a treatment |
| [7511206](https://pubmed.ncbi.nlm.nih.gov/7511206/) | 1994 | In vitro / preclinical | Mol Cell Biol | Expressing the parasite pfmdr1 gene in mammalian cells increased susceptibility to chloroquine; relates to drug resistance mechanisms, not colchicine efficacy |

## US Market Information

Colchicine has been marketed in the United States (current status: see the Quick Overview and the table under US Market Information) as single-ingredient oral products in film-coated tablet, tablet and capsule forms, from multiple manufacturers. The records carry no approved-indication text.

<!-- review:begin us-lic-20261124b-colchicine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "from multiple manufacturers (11 records in the data compiled for this report; the list may be partial)." Corrected: the number or type of FDA applications stated here did not match the FDA data (Drugs@FDA and the NDC Directory). The current figures are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261124b-colchicine-1 -->

<!-- review:begin us-lic-20261201m-colchicine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Colchicine is marketed in the United States as single-ingredient" Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-colchicine-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA203976 | COLCHICINE | PH HEALTH | Tablet; oral | Valid |
| ANDA204461 | COLCHICINE | WATSON LABS INC | Tablet; oral | Valid |
| ANDA204711 | COLCHICINE | AMNEAL PHARMS | Tablet; oral | Valid |
| ANDA208678 | COLCHICINE | PH HEALTH | Capsule; oral | Valid |
| ANDA208993 | COLCHICINE | HETERO LABS LTD V | Tablet; oral | Valid |

Showing 5 of 34 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

Colchicine is an antimitotic agent, but it is not classified as an anticancer drug in the data compiled for this report, so a full cytotoxic-drug profile is not provided. Please refer to the package insert warnings and precautions.

## Safety Considerations

- **Contraindication-related conditions (conditions linked to colchicine as contraindicated or to be avoided):** liver failure, impaired renal function, blood disorders (thrombocytopenia, leukopenia, agranulocytosis, neutropenia including congenital forms, aplastic anemia), peptic ulcer disease, muscle disorders (myopathy, rhabdomyolysis, familial periodic paralysis), and diarrheal disease. These are not taken from label text and should be checked against the package insert.
- **Drug Interactions:** 100 interactions were found. Major-level examples include aprepitant, clarithromycin, cobicistat, deferiprone, eliglustat, rolapitant, rosuvastatin and simvastatin. Moderate-level examples include chloroquine (also a malaria drug, so directly relevant to this indication), metronidazole, cimetidine, ticagrelor and disulfiram.

Package insert warnings were not available in the data compiled for this report; please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication tests colchicine against *P. falciparum* malaria, so the evidence level is L5 and the case rests on a model score and a speculative tubulin-targeting idea. Colchicine's narrow therapeutic index and its interaction with chloroquine add further concern.

**To proceed, the following is needed:**
- In vitro testing of colchicine against *P. falciparum* (including chloroquine-resistant strains), with selectivity versus human cells
- Mechanism of action data and confirmation of parasite tubulin binding
- Review of the FDA package insert for warnings and contraindications
- A toxicity and dosing assessment showing that antiparasitic exposure is achievable at tolerable doses

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Mitigare (colchicine) prescribing information, Hikma Specialty USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cb5f9d85-6b81-49f8-bcd6-17b7bfbc10f2) |
| 2026-11-24 | Corrected: "from multiple manufacturers (11 records in the data compiled for this report; the list may be partial)." | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “Colchicine is a microtubule-disrupting agent that is marketed in the U…” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |
| 2026-12-01 | “Colchicine is marketed in the United States as single-ingredient oral …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

