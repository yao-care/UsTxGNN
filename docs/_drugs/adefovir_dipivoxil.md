---
layout: default
title: Adefovir Dipivoxil
parent: Model Prediction Only (L5)
nav_order: 214
evidence_level: L5
indication_count: 9
monitor_inn: "ADEFOVIR DIPIVOXIL"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "hepatitis C virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection"]
last_modified_at: 2026-12-23
description: "Adefovir Dipivoxil: predicted new indication chronic hepatitis C virus infection (evidence level L5). In the US: 3 FDA applications (1 active)"
---

# Adefovir Dipivoxil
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

## Adefovir Dipivoxil: Nucleotide analogue antiviral (HBV DNA polymerase inhibitor) → chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Adefovir dipivoxil is an oral nucleotide analogue antiviral that inhibits viral DNA polymerase/reverse transcriptase.
The TxGNN model predicts it may be effective for **chronic hepatitis C virus infection**, but **no clinical trials** and **no studies directly addressing this disease** are currently available; the retrieved **10 publications** concern hepatitis B or general viral hepatitis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 1 of 3) |
| Number of FDA Applications | 3 (active: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for adefovir dipivoxil: "Adefovir is an antiviral drug. […] Adefovir is an acyclic nucleotide analog of adenosine monophosphate which is phosphorylated to the active metabolite adefovir diphosphate by cellular kinases. Adefovir diphosphate inhibits HBV DNA polymerase (reverse transcriptase) by competing with the natural substrate deoxyadenosine triphosphate and by causing DNA chain termination after its incorporation into viral DNA." ([DailyMed: adefovir dipivoxil prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=08e07fae-3191-b6a3-c894-d3a8cc53923f), label version 2025-07-22; accessed 2026-11-19.) Based on known pharmacology, adefovir is an acyclic nucleoside phosphonate that, once converted to its active form, inhibits the DNA polymerase/reverse transcriptase of hepatitis B virus.

Hepatitis C virus is an RNA virus that replicates through the NS5B RNA-dependent RNA polymerase, a different target. No plausible direct mechanistic link is evident. The high TxGNN score most likely reflects network proximity to viral hepatitis in general rather than a demonstrated antiviral effect against hepatitis C. The retrieved literature covers hepatitis B treatment and general viral hepatitis reviews, and does not report adefovir efficacy against hepatitis C.

## Clinical Trial Evidence

Currently no related clinical trials registered for chronic hepatitis C virus infection.

## Literature Evidence

None of the publications below directly studies adefovir in chronic hepatitis C. They are listed as background only.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18221137](https://pubmed.ncbi.nlm.nih.gov/18221137/) | 2006 | Review | Recent Pat Anti-Infect Drug Discov | Pegylated interferons for chronic hepatitis B; adefovir listed among approved hepatitis B drugs |
| [15588803](https://pubmed.ncbi.nlm.nih.gov/15588803/) | 2004 | Review | Best Pract Res Clin Gastroenterol | Treatment of chronic viral hepatitis; lamivudine and adefovir for hepatitis B |
| [16107195](https://pubmed.ncbi.nlm.nih.gov/16107195/) | 2005 | Review | Expert Rev Anti Infect Ther | Peginterferon alfa-2a for hepatitis B; monotherapy options including adefovir remain unsatisfactory |
| [16699274](https://pubmed.ncbi.nlm.nih.gov/16699274/) | 2006 | Review | Dig Dis | Established and emerging viral hepatitis therapies; adefovir is licensed for hepatitis B, while hepatitis C uses interferon plus ribavirin |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral drugs for hepatitis B and C and their effects on kidney function |
| [19149648](https://pubmed.ncbi.nlm.nih.gov/19149648/) | 2009 | Review | Med Chem | Bicyclol for chronic hepatitis B and C; not about adefovir |
| [22370225](https://pubmed.ncbi.nlm.nih.gov/22370225/) | 2012 | Guideline | Orv Hetil | Hungarian consensus guideline for hepatitis B, C and D |
| [24797262](https://pubmed.ncbi.nlm.nih.gov/24797262/) | 2014 | Cohort | Viral Immunol | Serum cytokine profiles associated with HBeAg seroconversion after antiviral treatment interruption |
| [31572002](https://pubmed.ncbi.nlm.nih.gov/31572002/) | 2019 | Cohort | Cancer Manag Res | Nucleos(t)ide analogue therapy and survival in HBV-related small hepatocellular carcinoma |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA202051 | ADEFOVIR DIPIVOXIL | SIGMAPHARM LABS LLC | Tablet; oral | Valid |
| ANDA205459 | ADEFOVIR DIPIVOXIL | APOTEX | Tablet; oral | Discontinued in Drugs@FDA |
| NDA021449 | HEPSERA | GILEAD | Tablet; oral | Discontinued in Drugs@FDA |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 25 potential interactions were identified in the interaction database, all with an unclassified severity level. Examples include pantoprazole, omeprazole, morphine, warfarin, heparin, ibuprofen, kanamycin and prednisolone.

For other safety information, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No clinical trial or publication directly studies adefovir in chronic hepatitis C, and the drug's target (a viral DNA polymerase) differs from the hepatitis C virus replication machinery. The evidence level is therefore L5.

**To proceed, the following is needed:**
- Mechanism-of-action data and any in vitro evidence of activity against hepatitis C virus
- Package insert warnings and contraindications (not available in the compiled data)
- A comparison against current direct-acting antiviral therapies for hepatitis C to establish whether there is any unmet need

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: adefovir dipivoxil prescribing information, Apotex Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=08e07fae-3191-b6a3-c894-d3a8cc53923f) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

