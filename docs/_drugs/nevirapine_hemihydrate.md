---
layout: default
title: Nevirapine Hemihydrate
parent: Model Prediction Only (L5)
nav_order: 1103
evidence_level: L5
indication_count: 3
drugbank_id: DB00238
monitor_inn: "Nevirapine"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-12-20
description: "Nevirapine Hemihydrate: predicted new indication Simian immunodeficiency virus infection (evidence level L5). In the US: 27 FDA applications (9 active)"
---

# Nevirapine Hemihydrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Nevirapine Hemihydrate: Simian immunodeficiency virus infection
{: .text-alpha }

## One-Sentence Summary

Nevirapine hemihydrate is a non-nucleoside reverse transcriptase inhibitor (NNRTI) that acts on the HIV-1 reverse transcriptase enzyme.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus infection**,
but there are **no registered clinical trials** and only **14 publications** (mostly laboratory and animal-model work), so the evidence is indirect.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 9 of 27) |
| Authorization Number | 27 (active: 9) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for nevirapine hemihydrate: "Nevirapine is an antiretroviral drug. […] Nevirapine is a non-nucleoside reverse transcriptase inhibitor (NNRTI) of HIV-1. Nevirapine binds directly to reverse transcriptase (RT) and blocks the RNA-dependent and DNA-dependent DNA polymerase activities by causing a disruption of the enzyme's catalytic site." ([DailyMed: nevirapine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f6c3eed-2a5d-46ed-9a7c-59715f338a15), label version 2026-10-08; accessed 2026-12-20.) Based on known pharmacology, nevirapine is an NNRTI that binds an allosteric pocket of HIV-1 reverse transcriptase and blocks viral DNA synthesis.

SIV and HIV-1 are related lentiviruses, which is the likely basis of the model's prediction. However, the pharmacology does not support it well. The reverse transcriptase of wild-type SIV (SIVmac) is intrinsically resistant to NNRTIs, so direct activity against wild-type SIV is not expected. The high score of 0.9985 should therefore be read with caution.

Most of the literature uses RT-SHIV, a chimeric virus in which the SIV reverse transcriptase is replaced by the HIV-1 version. This is a research surrogate for studying HIV-1 drug targets and resistance in monkeys. It offers only indirect, preclinical support and says little about activity against true SIV infection or about human clinical relevance.

Because no cited study directly tests nevirapine in wild-type SIV infection, the evidence level is set at L5 (model prediction with no direct supporting study).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11375059](https://pubmed.ncbi.nlm.nih.gov/11375059/) | 2001 | Animal model | AIDS Res Hum Retroviruses | Cynomolgus monkeys infected with RT-SHIV were treated with reverse transcriptase drugs to study emergence and reversal of drug resistance |
| [19195672](https://pubmed.ncbi.nlm.nih.gov/19195672/) | 2009 | Animal model | Virology | RT-SHIV carrying HIV-1 reverse transcriptase transmitted efficiently by the vaginal route in rhesus macaques |
| [7541200](https://pubmed.ncbi.nlm.nih.gov/7541200/) | 1995 | In vitro | Biochem Biophys Res Commun | A hybrid SIV carrying HIV-1 RT was sensitive to NNRTIs, unlike SIV itself, supporting its use as a therapy model |
| [15564466](https://pubmed.ncbi.nlm.nih.gov/15564466/) | 2004 | In vitro | J Virol | Characterised an SIV-HIV chimera expressing HIV-1 RT to study NNRTI resistance in pigtail macaques |
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | Antiviral susceptibility study | Antivir Ther | Compared 16 approved drugs against HIV-2, SIV and SHIV, with implications for treatment and prophylaxis |
| [16859727](https://pubmed.ncbi.nlm.nih.gov/16859727/) | 2006 | In vitro | Virology | NRTIs and NNRTIs were tested on HIV-1 and SIV virions as potential virucides |
| [11020686](https://pubmed.ncbi.nlm.nih.gov/11020686/) | 2000 | Review | Ann Emerg Med | Review of postexposure prophylaxis; animal studies show antiretrovirals can reduce SIV infection, but no direct human efficacy data |
| [27748043](https://pubmed.ncbi.nlm.nih.gov/27748043/) | 2017 | In vitro | Chem Biol Drug Des | A small molecule blocked HIV-1 reverse transcription but not SIVmac or other retroviruses |

## US Market Information

Nevirapine is marketed in the US under multiple generic ANDA and brand NDA authorizations in tablet, extended-release tablet and suspension forms. The approved indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA077521 | NEVIRAPINE | AUROBINDO | Tablet; oral | Valid |
| ANDA077702 | NEVIRAPINE | AUROBINDO | Suspension; oral | Valid |
| ANDA077956 | NEVIRAPINE | CIPLA | Tablet; oral | Discontinued in Drugs@FDA |
| ANDA078584 | NEVIRAPINE | HETERO LABS LTD III | Tablet; oral | Valid |
| ANDA090688 | NEVIRAPINE | MACLEODS PHARMS | Tablet; oral | Valid |

Showing 5 of 27 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but no clinical trial or publication directly shows nevirapine acting against wild-type SIV infection. SIV reverse transcriptase is intrinsically NNRTI-resistant, and the available papers mainly use HIV-1/SIV chimeric models, so support is indirect and preclinical.

**To proceed, the following is needed:**
- Direct in vitro and in vivo testing of nevirapine against wild-type SIV, to confirm or refute the expected intrinsic resistance
- Mechanism of action data from a curated drug database
- Safety information (warnings and contraindications) from the FDA package insert
- A clear rationale for why this indication would matter for human use, since SIV infection is a non-human primate disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nevirapine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f6c3eed-2a5d-46ed-9a7c-59715f338a15) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

