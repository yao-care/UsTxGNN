---
layout: default
title: Entecavir Anhydrous
parent: Model Prediction Only (L5)
nav_order: 729
evidence_level: L5
indication_count: 9
drugbank_id: DB00442
monitor_inn: "Entecavir"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "hepatitis C virus infection", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "hepatitis, viral, animal", "hepatitis E virus infection", "hepatitis A virus infection"]
last_modified_at: 2026-12-20
description: "Entecavir Anhydrous: predicted new indication Chronic hepatitis C virus infection (evidence level L5). In the US: 20 FDA applications (10 active)"
---

# Entecavir Anhydrous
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

## Entecavir Anhydrous: Chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Entecavir is a guanosine nucleoside analogue that inhibits hepatitis B virus (HBV) polymerase.
The TxGNN model predicts it for **chronic hepatitis C virus infection** (score 0.9998), but the data compiled for this report contain **2 related clinical trials** and **20 publications**, and none of them shows that entecavir treats hepatitis C itself.
The linked studies concern HCV/HBV co-infection, where entecavir is used against HBV, not HCV.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 20) |
| Authorization Number | 20 (active: 10) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for entecavir anhydrous: "Entecavir is an antiviral drug against hepatitis B virus. […] Entecavir, a deoxyguanosine nucleoside analogue with activity against HBV reverse transcriptase (rt), is efficiently phosphorylated to the active triphosphate form, which has an intracellular half-life of 15 hours. By competing with the natural substrate deoxyguanosine triphosphate, entecavir triphosphate functionally inhibits all three activities of the HBV reverse transcriptase: base priming, reverse transcription of the negative strand from the pregenomic messenger RNA, and synthesis of the positive strand of HBV DNA." ([DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20), label version 2019-11-06; accessed 2026-12-20.) From general knowledge, entecavir inhibits HBV polymerase (priming, reverse transcription and DNA synthesis).

Hepatitis C virus is an RNA virus that replicates through the NS5B RNA-dependent RNA polymerase. There is no recognized mechanistic basis for direct anti-HCV activity by entecavir. The high TxGNN score most likely reflects the shared viral hepatitis neighbourhood in the model rather than a real HCV effect.

The retrieved trials involve patients infected with both HCV and HBV. In that setting a nucleoside analogue is given to prevent HBV reactivation during HCV direct-acting antiviral therapy. This is an HBV-directed use and not treatment of HCV. Because no cited study directly examines entecavir as a treatment for hepatitis C, the evidence level is L5.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | Direct-acting antivirals in HCV/HBV co-infection; monitors HBV reactivation during anti-HCV treatment. Does not test entecavir against HCV. |
| [NCT04405011](https://clinicaltrials.gov/study/NCT04405011) | NA | Unknown | 60 | Randomized study of prophylactic nucleos(t)ide analogue (12 vs 24 weeks) to prevent HBV reactivation in HCV/HBV co-infected patients receiving DAA therapy. The endpoint is HBV, not HCV. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34864158](https://pubmed.ncbi.nlm.nih.gov/34864158/) | 2022 | Randomized trial | Clin Gastroenterol Hepatol | Entecavir prevents HBV reactivation during DAA therapy in HCV/HBV dual infection (HBV endpoint). |
| [36146665](https://pubmed.ncbi.nlm.nih.gov/36146665/) | 2022 | Cohort | Viruses | HCV reactivation and viral load in anti-HCV-positive chronic hepatitis B patients on nucleos(t)ide analogue therapy. |
| [29194858](https://pubmed.ncbi.nlm.nih.gov/29194858/) | 2018 | Observational | J Viral Hepat | Low incidence of HBV reactivation in patients with chronic hepatitis C receiving DAAs. |
| [28230928](https://pubmed.ncbi.nlm.nih.gov/28230928/) | 2017 | Observational | J Gastroenterol Hepatol | Risk of HBV reactivation during DAA therapy for chronic hepatitis C. |
| [35108715](https://pubmed.ncbi.nlm.nih.gov/35108715/) | 2022 | Observational | Dig Dis | Incidence and course of HBV reactivation in patients treated with DAAs for HCV. |
| [29081251](https://pubmed.ncbi.nlm.nih.gov/29081251/) | 2017 | Review | Expert Opin Pharmacother | Treatment options for HBV/HCV coinfection. |
| [24773464](https://pubmed.ncbi.nlm.nih.gov/24773464/) | 2014 | Review | Expert Opin Pharmacother | Advances in treating HBV/HCV coinfection. |
| [16937041](https://pubmed.ncbi.nlm.nih.gov/16937041/) | 2006 | Review | Wien Med Wochenschr | Current treatment and prospects for chronic hepatitis B and C. |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral drugs for hepatitis B and C and their effects on kidney function. |
| [32173307](https://pubmed.ncbi.nlm.nih.gov/32173307/) | 2020 | Review | Clin Res Hepatol Gastroenterol | Management of viral hepatitis B and C in children. |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA205740 | ENTECAVIR | HETERO LABS LTD V | Tablet; oral | Valid |
| ANDA206217 | ENTECAVIR | AUROBINDO PHARMA | Tablet; oral | Valid |
| ANDA206652 | ENTECAVIR | AMNEAL PHARMS | Tablet; oral | Valid |
| ANDA206745 | ENTECAVIR | ZYDUS PHARMS | Tablet; oral | Valid |
| ANDA206872 | ENTECAVIR | CIPLA | Tablet; oral | Valid |

Showing 5 of 20 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Ten of the 20 listed single-ingredient licences are currently valid; the other ten are cancelled.

---

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the compiled data.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Entecavir acts on HBV polymerase and has no recognized activity against HCV. The related trials and publications address HBV reactivation prevention in co-infected patients, not HCV treatment. The high TxGNN score is not supported by direct evidence.

**To proceed, the following is needed:**
- Mechanism-of-action data and in vitro evidence of anti-HCV activity
- Package insert warnings and contraindications
- Direct clinical or preclinical studies of entecavir in HCV infection (current HCV direct-acting antivirals already cure most patients, so the clinical need is low)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

