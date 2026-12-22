---
layout: default
title: Entecavir
parent: Moderate Evidence (L3-L4)
nav_order: 656
drugbank_id: DB00442
evidence_level: L4
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "ENTECAVIR"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "hepatitis C virus infection", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "hepatitis, viral, animal", "hepatitis E virus infection", "hepatitis A virus infection"]
description: "Entecavir: predicted new indication Chronic hepatitis C virus infection (evidence level L4). In the US: 20 FDA applications (10 active)"
---

# Entecavir
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **9** 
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

## Entecavir: Chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Entecavir is an oral nucleoside analogue originally used to treat chronic hepatitis B virus (HBV) infection.
The TxGNN model predicts it may help in **chronic hepatitis C virus (HCV) infection**, but the supporting evidence is **indirect**: **2 clinical trials** and **20 publications** are linked, and none shows that entecavir treats HCV itself. The only real connection is that entecavir prevents HBV flare-ups in patients who carry both viruses.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L4 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 20) |
| Number of FDA Applications | 20 (active: 10) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the FDA-approved prescribing information for entecavir: "Entecavir is an antiviral drug against hepatitis B virus. […] Entecavir, a deoxyguanosine nucleoside analogue with activity against HBV reverse transcriptase (rt), is efficiently phosphorylated to the active triphosphate form, which has an intracellular half-life of 15 hours. By competing with the natural substrate deoxyguanosine triphosphate, entecavir triphosphate functionally inhibits all three activities of the HBV reverse transcriptase: base priming, reverse transcription of the negative strand from the pregenomic messenger RNA, and synthesis of the positive strand of HBV DNA." ([DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20), label version 2019-11-06; accessed 2026-11-19.) Based on known pharmacology, entecavir is a guanosine nucleoside analogue. Inside cells it is converted to its triphosphate form, which competes with dGTP and blocks HBV polymerase (reverse transcriptase). Its efficacy in chronic hepatitis B is well established.

HCV is a different kind of virus. It is an RNA virus that replicates through the NS5B RNA-dependent RNA polymerase, and entecavir has no known direct activity against it. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (both are viral hepatitis), not biological evidence.

The one clinically meaningful link is co-infection. When patients with both HCV and HBV receive direct-acting antivirals (DAAs) for HCV, HBV can reactivate, and entecavir can help prevent that. In this setting entecavir protects against HBV reactivation but does not treat HCV.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | DAA treatment in HCV/HBV co-infected patients, studying how often HBV reactivates. Any HCV effect comes from the DAAs, not entecavir. |
| [NCT04405011](https://clinicaltrials.gov/study/NCT04405011) | N/A | Unknown | 60 | Randomized, three-arm trial of nucleos(t)ide analogue prophylaxis (12 vs 24 weeks) against HBV reactivation during DAA therapy. Addresses HBV protection, not HCV treatment, and has no confirmed results. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34864158](https://pubmed.ncbi.nlm.nih.gov/34864158/) | 2022 | Randomized trial | Clin Gastroenterol Hepatol | Tests entecavir to prevent HBV reactivation during DAA therapy in HCV/HBV dual infection (the available abstract excerpt does not report results). |
| [36146665](https://pubmed.ncbi.nlm.nih.gov/36146665/) | 2022 | Cohort | Viruses | 66 anti-HCV-positive chronic hepatitis B patients on nucleos(t)ide therapy, studied for HCV reactivation and viral load changes. |
| [35108715](https://pubmed.ncbi.nlm.nih.gov/35108715/) | 2022 | Observational | Dig Dis | Incidence and course of HBV reactivation in patients treated with DAAs for HCV. |
| [28230928](https://pubmed.ncbi.nlm.nih.gov/28230928/) | 2017 | Observational | J Gastroenterol Hepatol | Risk of HBV reactivation during DAA therapy in HCV patients with HBV infection. |
| [24773464](https://pubmed.ncbi.nlm.nih.gov/24773464/) | 2014 | Review | Expert Opin Pharmacother | Treatment advances for HBV/HCV co-infection, a group at high risk of cirrhosis and liver cancer. |
| [35327336](https://pubmed.ncbi.nlm.nih.gov/35327336/) | 2022 | Review | Biomedicines | Therapy of chronic viral hepatitis B, C and D. Long-term nucleoside/nucleotide analogue therapy has greatly improved hepatitis B outcomes. |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral drugs for hepatitis B and C (including entecavir) and their effects on kidney function. |
| [16937041](https://pubmed.ncbi.nlm.nih.gov/16937041/) | 2006 | Review | Wien Med Wochenschr | Current treatment and future prospects in chronic hepatitis B and C. |
| [32173307](https://pubmed.ncbi.nlm.nih.gov/32173307/) | 2020 | Review | Clin Res Hepatol Gastroenterol | Management of hepatitis B and C in children. |
| [24868325](https://pubmed.ncbi.nlm.nih.gov/24868325/) | 2014 | Review | World J Hepatol | Entecavir and tenofovir in hepatitis B and C patients around liver and kidney transplantation. Doses need adjusting for kidney function. |

None of these publications shows entecavir treating HCV infection. They cover HBV protection in co-infected patients and general hepatitis reviews.

---

## US Market Information

The current number and status of FDA applications and NDC listings for this drug are shown in the Quick Overview and in the table below.

<!-- review:begin us-lic-20261201s-entecavir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The drug is marketed in the US, with 10 valid licenses." Removed fixed licence counts/status (review 2026-12-01) because they change with the weekly FDA data (Drugs@FDA, the NDC Directory and the Purple Book). The current number and status of FDA applications and NDC listings are shown in the Quick Overview and in the program-generated table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/).

<!-- review:end us-lic-20261201s-entecavir-1 -->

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

---

## Safety Considerations

- **Contraindication-related conditions (from the TxGNN knowledge graph, not label text)**: impaired renal function, fatty liver disease, non-alcoholic steatohepatitis, and lactic acidosis.
- **Drug Interactions**: 44 interactions were found, and all 20 listed in detail are of moderate severity. The main ones are:
  - Acid-suppressing drugs: famotidine, ranitidine, cimetidine.
  - Metformin.
  - Amphotericin B (conventional, lipid complex, cholesteryl sulfate and liposomal forms).
  - Aminosalicylates: mesalazine, balsalazide, olsalazine, sulfasalazine.
  - Antibiotics: vancomycin, kanamycin, neomycin, polymyxin B, levofloxacin, amoxicillin.
  - Orlistat.

For label warnings and full safety details, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Entecavir has no known direct activity against HCV. The linked trials are small and address HBV reactivation during HCV DAA therapy, not HCV treatment, so the evidence stays at L4. The high model score likely reflects network proximity through hepatitis B. Entecavir's real value here is as an HBV safeguard in co-infection, which is already a recognized supportive use rather than a new indication.

**To proceed, the following is needed:**
- Mechanism-of-action data and any in vitro evidence of anti-HCV activity (none is currently available).
- Full results of the entecavir HBV-reactivation prophylaxis randomized trial in HCV/HBV co-infection (PMID 34864158).
- Label warnings and contraindications from the FDA package insert.
- Confirmation of current product availability in the US.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20) |
| 2026-12-01 | “marketed, 10 valid” → pointer | Corrected | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

