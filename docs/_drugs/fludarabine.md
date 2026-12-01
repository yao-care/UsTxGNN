---
layout: default
title: Fludarabine
parent: High Evidence (L1-L2)
nav_order: 715
evidence_level: L2
indication_count: 10
monitor_inn: "FLUDARABINE"
predicted_indications: ["plasma cell myeloma", "hyperthyroidism", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "indolent plasma cell myeloma", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta", "brain small vessel disease 1 with or without ocular anomalies", "myelodysplastic syndrome", "unclassified myelodysplastic syndrome", "partial deletion of the long arm of chromosome 5", "diabetic nephropathy"]
last_modified_at: 2026-11-24
description: "Fludarabine: predicted new indication Plasma cell myeloma (evidence level L2). Approved use: Not available in the data compiled for this report"
---

# Fludarabine
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **10** 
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

## Fludarabine: From Hematologic Malignancy Treatment to Plasma Cell Myeloma
{: .text-alpha }

## One-Sentence Summary

Fludarabine is a purine nucleoside analog chemotherapy drug. The data compiled for this report do not list an approved indication for it, but it is known as a treatment for lymphoid cancers.
The TxGNN model predicts it may be useful for **plasma cell myeloma**, with **31 registered clinical trials** and **19 publications** in the compiled data.
In nearly all of these studies, fludarabine is a conditioning or lymphodepletion component of a transplant or CAR-T regimen, not a stand-alone anti-myeloma treatment.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the US license records contain no indication text) |
| Predicted New Indication | Plasma cell myeloma |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L2 |
| US Market Status | Marketed (active FDA-approved applications: 7 of 14) |
| Number of FDA Applications | 14 (active: 7) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for fludarabine: "Fludarabine phosphate is rapidly converted to active 2-fluoro-ara-ATP, which appears to inhibit DNA synthesis through inhibition of DNA polymerase alpha, ribonucleotide reductase and DNA primase." ([DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951), label version 2026-09-20; accessed 2026-11-19.) From the compiled analysis, fludarabine is a purine nucleoside analog that inhibits DNA synthesis and is cytotoxic to lymphoid cells. Preclinical work has also reported anti-myeloma activity in vitro and in vivo (PMID 17976186).

In myeloma, fludarabine is used mainly as a **lymphodepleting and conditioning agent**:
- with cyclophosphamide before BCMA-directed CAR-T therapy;
- with busulfan, melphalan, or treosulfan before allogeneic stem cell transplant.

Myeloma and chronic lymphocytic leukemia are closely related B-cell cancers (PMID 1415309), which fits the idea that a lymphoid-active drug could be relevant. However, the Phase 3 CAR-T trials list fludarabine only as part of the lymphodepletion backbone. They therefore do not isolate its own efficacy against myeloma.

## Clinical Trial Evidence

The data list 31 trials for this indication. The table shows the 10 most relevant, selected from those with a relevance grade of B or higher plus the largest additional trials.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01658319](https://clinicaltrials.gov/study/NCT01658319) | Phase 1 | Completed | 20 | Fludarabine plus methoxyamine (TRC102) in relapsed/refractory hematologic malignancies; fludarabine is a direct therapeutic component |
| [NCT00309842](https://clinicaltrials.gov/study/NCT00309842) | Phase 2 | Completed | 213 | Cord blood transplant after cyclophosphamide/fludarabine/TBI conditioning; mixed hematologic diseases |
| [NCT03303950](https://clinicaltrials.gov/study/NCT03303950) | Phase 2 | Terminated | 6 | Busulfan/fludarabine conditioning, donor transplant, and cyclophosphamide in myeloma or myelofibrosis; very limited data |
| [NCT01008462](https://clinicaltrials.gov/study/NCT01008462) | Phase 2 | Completed | 16 | Autologous transplant followed by nonmyeloablative haploidentical transplant with fludarabine conditioning in lymphoma, myeloma, or CLL |
| [NCT00056966](https://clinicaltrials.gov/study/NCT00056966) | Phase 1/2 | Completed | 24 | CD45 antibody and alemtuzumab conditioning regimen that includes fludarabine |
| [NCT06045806](https://clinicaltrials.gov/study/NCT06045806) | Phase 3 | Active, not recruiting | 79 | Ide-cel plus lenalidomide maintenance vs lenalidomide alone (KarMMa-9); fludarabine only for lymphodepletion |
| [NCT06413498](https://clinicaltrials.gov/study/NCT06413498) | Phase 3 | Active, not recruiting | 452 | Anitocabtagene autoleucel vs standard of care in relapsed/refractory myeloma; fludarabine is part of lymphodepletion |
| [NCT07764978](https://clinicaltrials.gov/study/NCT07764978) | Phase 3 | Recruiting | 750 | AZD0120 BCMA/CD19 CAR-T consolidation (DURGA-5); fludarabine is supportive only |
| [NCT00909948](https://clinicaltrials.gov/study/NCT00909948) | Phase 1 | Terminated | 7 | Intentional graft rejection after nonmyeloablative transplant; terminated early |
| [NCT05577000](https://clinicaltrials.gov/study/NCT05577000) | Phase 1b | Active, not recruiting | 5 | Anti-BCMA CAR-T in relapsed/refractory myeloma; fludarabine for lymphodepletion only |

## Literature Evidence

The 19 publications are mostly cohort studies and CAR-T reports, with no RCT focused on fludarabine in myeloma. Representative items:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38483213](https://pubmed.ncbi.nlm.nih.gov/38483213/) | 2024 | Phase 1 trial | Am J Clin Oncol | Bortezomib, fludarabine, and melphalan with or without total marrow irradiation as allogeneic transplant conditioning in high-risk myeloma |
| [17310135](https://pubmed.ncbi.nlm.nih.gov/17310135/) | 2007 | Cohort | Bone Marrow Transplant | Fludarabine/treosulfan reduced-toxicity conditioning before allogeneic transplant in 34 myeloma patients |
| [37701906](https://pubmed.ncbi.nlm.nih.gov/37701906/) | 2023 | Phase 2 | Leuk Res Rep | Split-dose busulfan, fludarabine, and post-transplant cyclophosphamide in 2 myeloma and 4 myelofibrosis patients; 1-year overall survival 50% |
| [40972962](https://pubmed.ncbi.nlm.nih.gov/40972962/) | 2025 | Real-world study | Transplant Cell Ther | Fludarabine exposure during lymphodepletion associated with toxicities after ide-cel |
| [39365257](https://pubmed.ncbi.nlm.nih.gov/39365257/) | 2025 | Retrospective cohort | Blood | Standard-of-care cilta-cel in relapsed/refractory myeloma (236 treated patients) |
| [38659046](https://pubmed.ncbi.nlm.nih.gov/38659046/) | 2024 | Cohort | J Hematol Oncol | 5-year follow-up of LEGEND-2 with LCAR-B38M CAR-T |
| [35333600](https://pubmed.ncbi.nlm.nih.gov/35333600/) | 2022 | Cohort | J Clin Oncol | Long-term follow-up of combined BCMA and CD19 CAR-T |
| [7781758](https://pubmed.ncbi.nlm.nih.gov/7781758/) | 1995 | Report | Eur J Haematol | Fludarabine and plasma cell leukemia (no abstract available) |
| [1415309](https://pubmed.ncbi.nlm.nih.gov/1415309/) | 1992 | Review | Am J Med | Parallels and contrasts between myeloma and CLL |
| [38576761](https://pubmed.ncbi.nlm.nih.gov/38576761/) | 2024 | Review | World J Transplant | Autologous transplant conditioning regimens and CAR-T across diseases |

## US Market Information

No indication text is recorded for them.

<!-- review:begin us-lic-20261106-fludarabine-1 -->

> **Review correction (2026-11-06)**: Originally stated: "All four US records are generic (ANDA) injectables, and all have been cancelled. No indication text is recorded for them." Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fludarabine-1 -->

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA076349 | FLUDARABINE PHOSPHATE | HIKMA | Injectable; injection | Valid |
| ANDA076661 | FLUDARABINE PHOSPHATE | SAGENT PHARMS INC | Injectable; injection | Valid |
| ANDA078393 | FLUDARABINE PHOSPHATE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA078544 | FLUDARABINE PHOSPHATE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA078610 | FLUDARABINE PHOSPHATE | ACTAVIS TOTOWA | Injectable; injection | Valid |

Showing 5 of 14 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (purine nucleoside analog) |
| Myelosuppression Risk | High; significant myelosuppression and other toxicities are described in the literature (PMID 23787174) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count with differential, liver and renal function; neurotoxicity at high doses (PMID 7525188) |
| Handling Protection | Follow cytotoxic drug handling regulations |

Related literature also reports therapy-related myelodysplastic syndrome and acute myeloid leukemia after fludarabine combination chemotherapy (PMID 20962860).

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 records. Those shown include moderate-level interactions with metronidazole, rosuvastatin, simvastatin, and tinidazole, and a minor interaction with levofloxacin. Many others are of unknown severity, for example doxycycline, amphotericin B, morphine, metformin, and omeprazole.

Package insert warnings and contraindications were not available in the compiled data. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Fludarabine is firmly embedded in conditioning and lymphodepletion regimens for myeloma, supported by multiple Phase 2 and 3 trials and preclinical anti-myeloma activity. These studies do not show that fludarabine itself treats myeloma, and no completed Phase 3 RCT isolates its effect. Evidence is therefore best read as supportive-role use, not stand-alone efficacy.

**To proceed, the following is needed:**
- FDA package insert warnings and contraindications (currently missing and blocking safety screening)
- Mechanism-of-action data from DrugBank
- Studies that separate fludarabine's own contribution from the rest of the conditioning or CAR-T regimen
- A hematologic and neurotoxicity monitoring plan, with attention to fludarabine exposure and CAR-T toxicity
- Clarification of current US availability

<!-- review:begin us-lic-20261106-fludarabine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Clarification of current US availability: 4 of 4 licenses are valid, and the drug is marketed" Removed: the number or status of FDA applications stated here did not match the FDA data after applications were matched by ingredient (Drugs@FDA and the NDC Directory as of 2026-11-06). The current number of FDA applications and NDC listings for this drug is shown in the Quick Overview and in the table under US Market Information. Revised 2026-12-01: the present-tense statement that the drug is marketed in the US was replaced by a pointer to the Quick Overview and the table under US Market Information, or removed where it was only a premise. Source: [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/).

<!-- review:end us-lic-20261106-fludarabine-2 -->

**Other predicted indications (for reference):**
- **Indolent plasma cell myeloma** and **myelodysplastic syndrome** also carry L2 evidence and Proceed with Guardrails, with fludarabine again as a transplant conditioning component. Their evidence includes a randomized Phase 3 comparison of treosulfan vs busulfan, each with fludarabine, in older AML/MDS patients (PMID 31606445).
- **Unclassified myelodysplastic syndrome** is L3 and a research question only.
- The remaining predictions (hyperthyroidism, three rare genetic disorders, del(5q), and diabetic nephropathy) have no clinical support and are on Hold; they look like prediction artifacts.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-06 | Removed: "All four US records are generic (ANDA) injectables, and all have been cancelled" | Corrected (revised 2026-11-24; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-12-01 | Removed: "4 of 4 licenses are valid, and" | Corrected (revised 2026-12-01; earlier version kept in the record) | [openFDA Drugs@FDA](https://open.fda.gov/data/drugsfda/); [openFDA NDC Directory](https://open.fda.gov/data/ndc/) |
| 2026-11-19 | "Detailed mechanism-of-action data from DrugBank are not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

