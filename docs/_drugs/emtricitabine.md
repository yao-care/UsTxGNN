---
layout: default
title: Emtricitabine
parent: Moderate Evidence (L3-L4)
nav_order: 651
evidence_level: L4
indication_count: 3
monitor_inn: "EMTRICITABINE"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-11-25
description: "Emtricitabine: predicted new indication Simian immunodeficiency virus infection (evidence level L4). Approved use: HIV infectious disease, AIDS"
---

# Emtricitabine
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **3** 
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

## Emtricitabine: From HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Emtricitabine is a nucleoside reverse transcriptase inhibitor originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**,
but there are **0 registered clinical trials** and **20 publications** (almost all preclinical animal studies), so this is essentially an animal-model use rather than a new human indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease, AIDS |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L4 |
| US Market Status | Marketed (active FDA-approved applications: 34 of 42) |
| Number of FDA Applications | 42 (active: 34) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for emtricitabine: "Emtricitabine is an antiretroviral drug. […] FTC, a synthetic nucleoside analog of cytidine, is phosphorylated by cellular enzymes to form emtricitabine 5'-triphosphate (FTC-TP), which inhibits the activity of the HIV-1 reverse transcriptase (RT) by competing with the natural substrate deoxycytidine 5'-triphosphate and by being incorporated into nascent viral DNA resulting in chain termination. FTC-TP is a weak inhibitor of mammalian DNA polymerases α, β, ε, and mitochondrial DNA polymerase γ." ([DailyMed: Emtriva (emtricitabine) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6599395-3944-44f9-97f2-e0424c6b6a1f), label version 2026-11-06; accessed 2026-11-19.) Based on known information, emtricitabine is a nucleoside reverse transcriptase inhibitor (NRTI) with established use in HIV, and mechanistically it may be applicable to SIV.

SIV is a close relative of HIV, and both are lentiviruses with a homologous reverse transcriptase. This is why the model gives such a high score. Macaque studies of emtricitabine combined with tenofovir (TDF or TAF) show protection against SIV/SHIV challenge. A study of the M184V mutation in SIV reverse transcriptase also points to the same drug target.

However, SIV does not infect humans. These findings mainly support the original HIV indication and the pre-exposure prophylaxis (PrEP) rationale, not a new human therapeutic use.

Two other predictions were also reviewed:
- **Feline acquired immunodeficiency syndrome (rank 2):** FIV is also a lentivirus, so NRTI activity is plausible. Only one veterinary study exists, so it is not relevant to human repurposing (evidence L4, Hold).
- **Neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter (rank 3):** No clear mechanistic link and no trials or literature. This is a computational prediction only (evidence L5, Hold).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Most of the 20 publications are macaque studies. The table lists the most relevant ones.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27465645](https://pubmed.ncbi.nlm.nih.gov/27465645/) | 2016 | Preclinical animal study | J Infect Dis | Oral emtricitabine + tenofovir alafenamide protected macaques from repeated rectal SHIV exposure |
| [26743846](https://pubmed.ncbi.nlm.nih.gov/26743846/) | 2016 | Preclinical animal study | J Infect Dis | Emtricitabine/TDF prevented vaginal SHIV infection in macaques coinfected with Chlamydia and Trichomonas |
| [31362305](https://pubmed.ncbi.nlm.nih.gov/31362305/) | 2019 | Preclinical animal study | J Infect Dis | Oral TAF/emtricitabine combination or TAF alone tested against vaginal SHIV infection in macaques |
| [24914761](https://pubmed.ncbi.nlm.nih.gov/24914761/) | 2014 | Preclinical animal study | AIDS Res Hum Retroviruses | HIV virus-like-particle vaccine plus partially protective oral PrEP prevented SHIV infection in macaques |
| [23633402](https://pubmed.ncbi.nlm.nih.gov/23633402/) | 2013 | Preclinical animal study | J Infect Dis | Oral emtricitabine/TDF tested against a tenofovir-resistant (K65R) SHIV in macaques |
| [21632769](https://pubmed.ncbi.nlm.nih.gov/21632769/) | 2011 | Preclinical animal study | J Virol | Intermittent Truvada protected against rectal transmission of an emtricitabine-resistant (M184V) SHIV |
| [12021341](https://pubmed.ncbi.nlm.nih.gov/12021341/) | 2002 | Preclinical virology | J Virol | SIV with the M184V mutation emerged within 5 weeks in macaques treated with lamivudine or emtricitabine, with reduced viral fitness |
| [22964889](https://pubmed.ncbi.nlm.nih.gov/22964889/) | 2012 | Review | Curr Opin HIV AIDS | Lessons from animal models of antiretroviral prophylaxis |
| [20874040](https://pubmed.ncbi.nlm.nih.gov/20874040/) | 2010 | Review | Pharmacotherapy | Overview of systemic PrEP for HIV prevention |
| [22918448](https://pubmed.ncbi.nlm.nih.gov/22918448/) | 2012 | Review/commentary | Curr Opin HIV AIDS | Considerations for antiretroviral chemoprophylaxis in men who have sex with men |

## US Market Information

No approved indication text is available.

<!-- review:begin us-lic-20261106-emtricitabine-2 -->

> **Review correction (2026-11-06)**: Originally stated: "14 US authorizations are valid (marketed), and no approved indication text is available. The table lists 5 of them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-emtricitabine-2 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA079188 | EMTRICITABINE | AUROBINDO PHARMA LTD | Capsule; oral | Valid |
| ANDA091168 | EMTRICITABINE | CIPLA | Capsule; oral | Valid |
| NDA021500 | EMTRIVA | GILEAD | Capsule; oral | Valid |
| NDA021896 | EMTRIVA | GILEAD | Solution; oral | Valid |
| ANDA090513 | EMTRICITABINE AND TENOFOVIR DISOPROXIL FUMARATE | AUROBINDO PHARMA | Tablet; oral | Valid |

Showing 5 of 42 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

- **Disease-related cautions (from the knowledge graph, not label text):** Associations include liver failure, liver disease, kidney disease, lactic acidosis, Fanconi renotubular syndrome, fatty liver disease, non-alcoholic steatohepatitis, chronic hepatitis B and C virus infection, hypophosphatemia, osteomalacia, and long QT syndrome/torsades de pointes. These should be verified against the package insert.
- **Drug Interactions (20 recorded):**
  - **Major:** Leflunomide, Teriflunomide
  - **Moderate:** Orlistat, Naltrexone, Cobicistat, Methotrexate, Cladribine, Clofarabine, Epirubicin, Idelalisib, Interferon beta-1a/1b, Peginterferon beta-1a, Asparaginase, Pegaspargase, Brentuximab vedotin, Cabozantinib, Tioguanine, Trabectedin
  - **Minor:** Eribulin

For label warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score (0.9992) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The supporting evidence is entirely preclinical (macaque models) and supports the existing HIV indication and PrEP use rather than a new human therapy. SIV does not infect humans and there are no registered trials.

<!-- review:begin us-lic-20261106-emtricitabine-3 -->

> **Review correction (2026-12-01)**: Originally stated: "SIV does not infect humans, there are no registered trials, and the drug is marketed in the US with 14 valid authorizations." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-emtricitabine-3 -->

**To proceed, the following is needed:**
- Confirmation that a human-relevant new indication exists (SIV and FIV are animal diseases)
- Mechanism of action data
- FDA package insert warnings and contraindications

<!-- review:begin us-lic-20261106-emtricitabine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "FDA package insert warnings and contraindications / Clarification of the cancelled US market status" Removed: it said the FDA applications were cancelled, discontinued, or not active, which did not match the FDA data (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-emtricitabine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "Clarification of the cancelled US market status" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-06 | Removed: "14 US authorizations are valid (marketed), and n The table lists 5 of them" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "with 14 valid authorizations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Emtriva (emtricitabine) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6599395-3944-44f9-97f2-e0424c6b6a1f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

