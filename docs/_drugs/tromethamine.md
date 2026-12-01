---
layout: default
title: Tromethamine
parent: Model Prediction Only (L5)
nav_order: 1268
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-12
monitor_inn: "TROMETHAMINE"
predicted_indications: ["allergic urticaria", "rosacea conjunctivitis", "recalcitrant atopic dermatitis", "post-bacterial disorder", "otitis externa", "postinfectious vasculitis", "infective urethral stricture", "post-infectious syndrome", "Chagas cardiomyopathy", "IgE responsiveness, atopic"]
description: "Tromethamine: predicted new indication Allergic urticaria (evidence level L5). In the US: 3 FDA applications (3 active), plus 2 OTC monograph/unapproved NDC listings"
---

# Tromethamine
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

## Tromethamine: Allergic urticaria
{: .text-alpha }

## One-Sentence Summary

Tromethamine was originally linked to allergic eye conditions (atopic, papillary and vernal conjunctivitis) by the TxGNN model (deep learning); this link may reflect similarities the model learned between related diseases, not biological evidence. In the US it has also been marketed as an injectable alkalinizing agent and as the salt form of fosfomycin (current status: see the Quick Overview and the table under US Market Information).
The TxGNN model predicts it may be effective for **Allergic Urticaria**, but there are **0 clinical trials** and only **1 publication** (a case report of an adverse reaction to a different drug), so the evidence is essentially model prediction only.

<!-- review:begin us-lic-20261201m-tromethamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "In the US it is also marketed as an injectable alkalinizing agent and as the salt form of fosfomycin." Changed the present-tense statement that the drug is marketed in the US (review 2026-12-01): FDA application status changes with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201m-tromethamine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Allergic urticaria |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 3 of 3; OTC monograph / unapproved listings: 2) |
| Number of FDA Applications | 3 (active: 3) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Tromethamine is known as a buffer and alkalinizing agent, and it is also used as a salt-forming partner in other drugs such as ketorolac tromethamine and fosfomycin tromethamine.

The high prediction score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Allergic conjunctivitis and allergic urticaria are both allergic or atopic conditions, so the model may link them. There is no direct evidence that tromethamine itself acts on the allergic pathway.

The only publication retrieved describes a biphasic anaphylactic reaction to ketorolac tromethamine. This is an adverse-event report about the NSAID, with tromethamine only as the salt form. It is not evidence of benefit, and the high score should not be read as a signal of efficacy.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16831313](https://pubmed.ncbi.nlm.nih.gov/16831313/) | 2006 | Case report | Int J Immunopathol Pharmacol | Biphasic anaphylactic reaction to ketorolac tromethamine, an adverse event caused by the NSAID, not a treatment benefit |

---

## US Market Information

No approved-indication text is available in the data compiled for this report.

<!-- review:begin us-lic-20261106-tromethamine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All nine US licenses are valid. No approved-indication text is available in the data compiled for this report." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tromethamine-1 -->

<!-- review:begin us-lic-20261106-tromethamine-2 -->

> **Review correction (2026-11-06)**: Originally stated: "Four further licenses (all fosfomycin tromethamine, also cancelled) are not shown." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tromethamine-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA211558 | TROMETHAMINE | B BRAUN MEDICAL | Solution; injection | Valid |
| ANDA213116 | TROMETHAMINE | MILLA PHARMS | Solution; injection | Valid |
| NDA013025 | THAM | HOSPIRA | Solution; injection | Valid |
| NDC 83021-686 | Anubis Barcelona Protective Line | ANUBIS COSMETICS SL | Cream | NDC listing, no FDA application (OTC monograph final) |
| NDC 83021-551 | AnubisMed | ANUBIS COSMETICS SL | Cream | NDC listing, no FDA application (OTC monograph final) |

<!-- licenses:end -->

---

## Safety Considerations

- **Disease-level contraindication signals (knowledge graph, not label text):** The graph lists many conditions, including hypertension, kidney disease and impaired renal function, anuria, liver disease, diabetes and diabetic ketoacidosis, respiratory failure, asthma, peptic and gastric ulcer, inflammatory bowel disease, rheumatoid arthritis, bleeding disorders (hemophilia, blood coagulation disease), stroke and cerebrovascular disorders, myocardial infarction, and anemia or hemoglobinopathy. These likely partly reflect the ketorolac tromethamine salt form (NSAID) and should be verified against actual labels.
- **Drug Interactions:** 30 interactions were identified, and 20 are listed in the data compiled for this report. Moderate-level interactions include doxycycline, tetracycline, minocycline, acetylsalicylic acid, choline salicylate, ephedrine, pseudoephedrine, amphetamine, dextroamphetamine, benzphetamine and methenamine. Minor-level interactions include sulfonylureas (chlorpropamide, acetohexamide, glipizide, glyburide, tolazamide, tolbutamide), memantine and methotrexate.

Package insert warnings and contraindications were not available, so please refer to the package insert for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). There are no clinical trials, and the single publication is an adverse-event report about a different drug, so it does not support efficacy. The mechanism and package insert safety data are missing.

<!-- review:begin us-lic-20261106-tromethamine-3 -->

> **Review correction (2026-11-06)**: Originally stated: "All nine US licenses are valid, and the mechanism and package insert safety data are missing." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-tromethamine-3 -->

**To proceed, the following is needed:**
- Mechanism of action data for tromethamine, and a plausible link to allergic urticaria
- FDA package insert warnings and contraindications (a blocking gap for safety screening)
- Evidence that tromethamine itself, not a partner drug, has activity in allergic or urticarial models
- Clarification of which formulation and route would be relevant to the new indication

**Other predictions worth noting:** Among the other predictions, only **otitis externa** has indirect support, at L4 (research question). It is based on in vitro and canine studies of Tris-EDTA, in which tromethamine acts as a buffer or adjuvant alongside EDTA to permeabilize Gram-negative bacteria and potentiate antibiotics. This evidence is veterinary, and human validation would be required.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All nine US licenses are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "Four further licenses (all fosfomycin tromethamine, also cancelled) are not shown" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "All nine US licenses are valid, and t" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | “In the US it is also marketed as an injectable alkalinizing agent and …” → pointer to the Quick Overview / table | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

