---
layout: default
title: Mycophenolate
parent: Model Prediction Only (L5)
nav_order: 1081
evidence_level: L5
indication_count: 10
drugbank_id: DB00688
monitor_inn: "Mycophenolate mofetil"
predicted_indications: ["HIV infectious disease", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "bone Paget disease", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "multiple sclerosis", "hemosiderosis", "Heiner syndrome", "African iron overload", "neonatal hemochromatosis"]
last_modified_at: 2026-12-20
description: "Mycophenolate: predicted new indication HIV infectious disease (evidence level L5). In the US: 13 FDA applications (10 active)"
---

# Mycophenolate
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

## Mycophenolate: HIV infectious disease
{: .text-alpha }

## One-Sentence Summary

Mycophenolate is an immunosuppressant that inhibits inosine monophosphate dehydrogenase (IMPDH) and is marketed in the United States as delayed-release tablets.
The TxGNN model predicts it may be effective for **HIV infectious disease**, but the supporting evidence is thin: **4 clinical trials** and **20 publications** were compiled, and none show a clear antiviral efficacy signal.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 10 of 13) |
| Authorization Number | 13 (active: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for mycophenolate: "Mycophenolate mofetil (MMF) is absorbed following oral administration and hydrolyzed to mycophenolic acid (MPA), the active metabolite. MPA is a selective uncompetitive inhibitor of the two isoforms (type I and type II) of inosine monophosphate dehydrogenase (IMPDH) leading to inhibition of the de novo pathway of guanosine nucleotide synthesis and blocks DNA synthesis." ([DailyMed: Myhibbin (mycophenolate mofetil) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d9af72d6-7b3e-4c08-94b9-1d8b499cb7f9), label version 2026-07-31; accessed 2026-12-20.) Based on the drug's known pharmacology, mycophenolate inhibits IMPDH, which depletes guanosine nucleotides and suppresses lymphocyte proliferation. Two hypotheses link this to HIV. First, a smaller guanine nucleotide pool may potentiate certain nucleoside analog antiretrovirals such as abacavir and didanosine. Second, limiting proliferation of HIV-infected T-cell clones could shrink the infected cell reservoir. A 2025 preclinical report on selective targeting of infected clones by antiproliferative drugs fits this second idea.

There is also a counterweight. Immunosuppression in HIV disease carries a theoretical risk, and no clinical efficacy signal has been established. Mycophenolate is used in HIV-positive transplant recipients, so some safety experience exists in this population, but that experience concerns preventing rejection, not treating HIV.

Under the evidence rules, L1–L4 require a study that directly examines the predicted disease. The studies listed below are either small, withdrawn, or not designed to test antiviral efficacy, so the evidence level is set to L5.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00021489](https://clinicaltrials.gov/study/NCT00021489) | Phase 2 | Withdrawn | 0 | Safety and antiviral activity of mycophenolate added to abacavir in treatment-experienced HIV patients; no participants enrolled, so no data |
| [NCT00038272](https://clinicaltrials.gov/study/NCT00038272) | Phase 2 | Completed | 56 | Placebo-controlled pilot of DAPD versus DAPD plus mycophenolate added to anti-HIV regimens; mycophenolate effect is indirect and no results are summarized |
| [NCT00112593](https://clinicaltrials.gov/study/NCT00112593) | N/A | Completed | 5 | Stem cell transplant for mixed chimerism in HIV patients, with mycophenolate as part of post-transplant immunosuppression; does not test antiviral efficacy |
| [NCT01288131](https://clinicaltrials.gov/study/NCT01288131) | Phase 3 | Terminated | 8 | Cyclosporine plus mycophenolate for anti-erythropoietin pure red cell aplasia; not an HIV population |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15353978](https://pubmed.ncbi.nlm.nih.gov/15353978/) | 2004 | Clinical study | AIDS | Studied the effect of adding mycophenolate to HAART on HIV-1 RNA decay and the latent cellular reservoir in treatment-naive patients |
| [17017956](https://pubmed.ncbi.nlm.nih.gov/17017956/) | 2006 | Review | Curr Top Med Chem | Immunosuppressive drugs in HIV disease, targeting host T-cell activation alongside antiretroviral therapy |
| [16515490](https://pubmed.ncbi.nlm.nih.gov/16515490/) | 2006 | Review | Curr Pharm Des | Virostatics as a strategy to address residual HIV in cellular reservoirs |
| [41118390](https://pubmed.ncbi.nlm.nih.gov/41118390/) | 2025 | Preclinical | J Clin Invest | Antiproliferative drugs selectively target clonally expanded HIV-infected CD4+ T cells |
| [20840478](https://pubmed.ncbi.nlm.nih.gov/20840478/) | 2010 | Cohort | Am J Transplant | Kidney transplantation in 27 HIV-infected patients using mycophenolate-based immunosuppression |
| [17297413](https://pubmed.ncbi.nlm.nih.gov/17297413/) | 2007 | Case-control | Transplantation | Liver transplantation in HIV-HCV coinfected patients on tacrolimus with steroids or mycophenolate |
| [18698002](https://pubmed.ncbi.nlm.nih.gov/18698002/) | 2008 | Clinical study | Blood | HIV-specific CD8+ responses after allogeneic transplant with post-transplant cyclosporine and mycophenolate |
| [37568163](https://pubmed.ncbi.nlm.nih.gov/37568163/) | 2023 | Case report | AIDS Res Ther | Drug interactions between antiretroviral therapy and immunosuppression in an HIV-positive heart transplant recipient |
| [31101197](https://pubmed.ncbi.nlm.nih.gov/31101197/) | 2019 | Case report | Transplant Proc | Deceased-donor kidney transplantation in an HIV-infected recipient |
| [30326889](https://pubmed.ncbi.nlm.nih.gov/30326889/) | 2018 | Case report | BMC Pulm Med | Lung transplantation in an HIV-seropositive patient |

## US Market Information

Mycophenolate (as mycophenolate sodium) is marketed in the United States as oral delayed-release tablets. Of 13 listed authorizations, 10 are valid and 3 are cancelled. The main valid authorizations are:

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091558 | MYCOPHENOLATE SODIUM | APOTEX INC | Tablet, delayed release; oral | Valid |
| ANDA202555 | MYCOPHENOLATE SODIUM | ACCORD HLTHCARE | Tablet, delayed release; oral | Valid |
| ANDA208315 | MYCOPHENOLATE SODIUM | ALKEM LABS LTD | Tablet, delayed release; oral | Valid |
| ANDA211173 | MYCOPHENOLATE SODIUM | CONCORD BIOTECH LTD | Tablet, delayed release; oral | Valid |
| ANDA214376 | MYCOPHENOLATE SODIUM | YICHANG HUMANWELL | Tablet, delayed release; oral | Valid |

Showing 5 of 13 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. Two points from the compiled evidence are worth noting:

- Immunosuppression in people with HIV carries a theoretical risk of worsening disease control.
- Drug interactions between antiretroviral therapy and transplant immunosuppressive regimens, which include mycophenolate, are described in case-level literature and need careful management.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high (0.9986), but no study provides an antiviral efficacy signal for mycophenolate in HIV. The only directly relevant trial was withdrawn with no participants, and the other items concern transplant immunosuppression or unrelated conditions. Immunosuppression in HIV also carries a theoretical risk.

**To proceed, the following is needed:**
- Mechanism-of-action data confirmed from a curated source such as DrugBank
- FDA package insert warnings and contraindications, which are currently missing and block safety screening
- A well-designed trial or reservoir-focused study that directly tests mycophenolate for HIV, with attention to infection risk and antiretroviral interactions
- Full results or follow-up of the earlier mycophenolate plus HAART study in treatment-naive patients (PMID 15353978)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Myhibbin (mycophenolate mofetil) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d9af72d6-7b3e-4c08-94b9-1d8b499cb7f9) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

