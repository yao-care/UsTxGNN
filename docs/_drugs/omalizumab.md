---
layout: default
title: Omalizumab
parent: Model Prediction Only (L5)
nav_order: 992
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "OMALIZUMAB"
predicted_indications: ["bronchitis", "atopic eczema", "dermatitis", "bronchial neoplasm (disease)", "acne keloid", "acrodermatitis chronica atrophicans", "hydroa vacciniforme, familial", "neonatal dermatomyositis", "secondary interstitial lung disease specific to childhood associated with a connective tissue disease"]
description: "Omalizumab: predicted new indication Bronchitis (evidence level L5). In the US: 2 FDA applications (2 active)"
---

# Omalizumab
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

## Omalizumab: Bronchitis
{: .text-alpha }

## One-Sentence Summary

Omalizumab is an anti-IgE monoclonal antibody used in allergic disease. The TxGNN model predicts it may be effective for **bronchitis**, but the data compiled for this report contain **2 registered clinical trials** and **7 publications** and none of them shows a benefit of omalizumab in bronchitis itself, so the evidence level is L5.

<!-- review:begin us-lang-20270101-omalizumab-1 -->

> **Review correction (2027-01-01)**: Originally stated: "Omalizumab is an anti-IgE monoclonal antibody used in allergic disease. The TxGNN model predicts it may be effective for **支氣管炎 (bronchitis)**, but the data compiled for this report contain **2 registered clinical trials** and **7 publications** and none of them shows a benefit of omalizumab in bronchitis itself, so the evidence level is L5." Corrected: the text contained wording in another language, introduced when the report was generated. Only the wording was changed; the facts, the model prediction, the evidence level and the decision are unchanged. Source: [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn).

<!-- review:end us-lang-20270101-omalizumab-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 2 of 2) |
| Number of FDA Applications | 2 (active: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for omalizumab: "Asthma, Chronic Rhinosinusitis with Nasal Polyps, and IgE-Mediated Food Allergy Omalizumab products inhibit the binding of IgE to the high-affinity IgE receptor (FcεRI) on the surface of mast cells, basophils, and dendritic cells, resulting in FcεRI down-regulation on these cells. In allergic asthmatics, treatment with omalizumab products inhibit IgE-mediated inflammation, as evidenced by reduced blood and tissue eosinophils and reduced inflammatory mediators, including IL-4, IL-5, and IL-13." ([DailyMed: Omlyclo (omalizumab-igec) prescribing information, CELLTRION USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dbd8709f-1636-45d9-ba94-5a3bc5f22f84), label version 2026-10-06; accessed 2026-11-19.) From the drug's known pharmacology, omalizumab binds free IgE (target: immunoglobulin heavy constant epsilon, IGHE), lowering free IgE and the activation of mast cells and basophils, and so dampening allergic airway inflammation.

Any benefit in bronchitis would most likely be indirect, for example in people with allergic asthma or asthma-COPD overlap who also have a chronic bronchitis phenotype. No study directly tests bronchitis as the indication, so the mechanistic link is a hypothesis rather than a demonstrated effect. The high model score should be read as a computational signal only.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02049294](https://clinicaltrials.gov/study/NCT02049294) | Phase 2/3 | Completed | 11 | Placebo-controlled test of whether omalizumab lets prednisone doses be reduced in patients with asthma and persistent eosinophilic bronchitis. Very small and conducted in an asthma population; it does not show benefit in bronchitis. |
| [NCT02477332](https://clinicaltrials.gov/study/NCT02477332) | Phase 2 | Completed | 382 | Dose-finding study of QGE031 (an anti-IgE agent) in chronic spontaneous urticaria. Not a bronchitis study. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35369622](https://pubmed.ncbi.nlm.nih.gov/35369622/) | 2022 | Cohort | Postepy Dermatol Alergol | Omalizumab in middle-aged or older patients with severe allergic asthma-COPD overlap; an asthma-related population, not bronchitis alone. |
| [21121874](https://pubmed.ncbi.nlm.nih.gov/21121874/) | 2011 | Safety study | Curr Med Res Opin | Pooled safety analysis of omalizumab in children with allergic asthma. |
| [16222080](https://pubmed.ncbi.nlm.nih.gov/16222080/) | 2005 | Review | Clin Rev Allergy Immunol | Approval and post-approval experience of omalizumab in moderate-to-severe persistent asthma. |
| [30196731](https://pubmed.ncbi.nlm.nih.gov/30196731/) | 2018 | Review | Expert Opin Pharmacother | Management challenges in asthma with smoking-induced airway disease, including chronic bronchitis. |
| [26466493](https://pubmed.ncbi.nlm.nih.gov/26466493/) | 2015 | Review | Masui | Preoperative management of patients with bronchial asthma or chronic bronchitis; mentions omalizumab for severe allergic asthma. |
| [17663923](https://pubmed.ncbi.nlm.nih.gov/17663923/) | 2007 | Review | Allergol Immunopathol | Overview of monoclonal antibodies in paediatrics. |
| [31478531](https://pubmed.ncbi.nlm.nih.gov/31478531/) | 2019 | Case report | J Investig Allergol Clin Immunol | Plastic bronchitis following bronchial thermoplasty. |

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| BLA103976 | XOLAIR | GENENTECH | Vial | Valid |
| BLA761399 | OMLYCLO | CELLTRION INC | Injectable; injection | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: Eight interaction records were found. One is rated Moderate (omacetaxine mepesuccinate). Six are rated Minor (zinc sulfate, zinc acetate, zinc gluconate, zinc chloride, echinacea, vitamin E). One further record is a pharmacology target entry (IgE heavy chain) and carries no severity rating.

Please refer to the package insert for warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No published study supports omalizumab in bronchitis. The one related trial (NCT02049294) was a very small study in asthma patients with eosinophilic bronchitis, and the remaining papers concern asthma, asthma-COPD overlap, or are general reviews. The high TxGNN score is therefore not backed by direct evidence (L5).

**To proceed, the following is needed:**
- A clear definition of the target bronchitis population (for example eosinophilic bronchitis or a type 2-high chronic bronchitis phenotype)
- A properly powered, controlled trial with bronchitis-specific outcomes
- Mechanism-of-action data and the full package insert warnings and contraindications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official FDA data (Drugs@FDA, the NDC Directory, or DailyMed labeling). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Omlyclo (omalizumab-igec) prescribing information, CELLTRION USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dbd8709f-1636-45d9-ba94-5a3bc5f22f84) |
| 2027-01-01 | Omalizumab is an anti-IgE monoclonal antibody used in allergic disease. The TxGNN model predicts it may be effective for **支氣管炎 (bronchitis)**, but the data compiled for this report contain **2 registered clinical trials** and **7 publications** and none of them shows a benefit of omalizumab in bronchitis itself, so the evidence level is L5. | Corrected | [本站語言設定 UsTxGNN/docs/_config.yml 的 lang（頁面正文一律用這個語言）](https://github.com/yao-care/UsTxGNN/blob/main/docs/_config.yml); [正文語言判定程式（母 repo yao-care/txgnn 的 .claude/report_lang.py，2027-01-01 起由各站 gate 執行）](https://github.com/yao-care/txgnn) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

