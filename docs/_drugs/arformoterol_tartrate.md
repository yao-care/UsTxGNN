---
layout: default
title: Arformoterol Tartrate
parent: Model Prediction Only (L5)
nav_order: 404
evidence_level: L5
indication_count: 2
drugbank_id: DB00983
monitor_inn: "Formoterol"
predicted_indications: ["respiratory malformation", "Rienhoff syndrome"]
last_modified_at: 2026-12-20
description: "Arformoterol Tartrate: predicted new indication Respiratory malformation (evidence level L5). In the US: 20 FDA applications (17 active)"
---

# Arformoterol Tartrate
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

## Arformoterol Tartrate: Respiratory malformation
{: .text-alpha }

## One-Sentence Summary

Arformoterol tartrate is the (R,R)-enantiomer of formoterol, a long-acting beta-2 adrenergic agonist (bronchodilator).
The TxGNN model predicts it may be relevant to **respiratory malformation**, but **no clinical trials** and no publications that directly study this disease are currently available.
The prediction rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Respiratory malformation |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 17 of 20) |
| Authorization Number | 20 (active: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for arformoterol tartrate: "Formoterol fumarate is a long-acting, beta 2 -adrenergic receptor agonist (beta 2 -agonist). Inhaled formoterol fumarate acts locally in the lung as a bronchodilator. In vitro studies have shown that formoterol has more than 200-fold greater agonist activity at beta 2 -receptors than at beta 1 -receptors." ([DailyMed: Formoterol Fumarate Inhalation Solution (formoterol fumarate dihydrate) prescribing information, Ritedose Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d9bf685-8886-4865-834b-2748af124b79), label version 2025-12-10; accessed 2026-12-20.) Arformoterol is the (R,R)-enantiomer of formoterol, a long-acting beta-2 adrenergic agonist. Drugs of this class relax bronchial smooth muscle by raising intracellular cAMP, which relieves airflow obstruction in obstructive airway disease.

That mechanism provides symptomatic bronchodilation only. It does not address the structural defects of a congenital respiratory malformation. The high score (0.9992) most likely reflects the model's proximity between this drug and airway-disease terms, not a validated therapeutic link. At most, a benefit could be expected in patients with secondary reactive airway disease, not treatment of the malformation itself.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The publications retrieved are mostly about asthma, COPD or other conditions, and none studies respiratory malformation directly. They are listed for context only.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35115339](https://pubmed.ncbi.nlm.nih.gov/35115339/) | 2022 | RCT | Eur Respir J | Compared bronchodilator and systemic effects of repeated budesonide/formoterol vs salbutamol in stable adult asthma |
| [14738234](https://pubmed.ncbi.nlm.nih.gov/14738234/) | 2004 | RCT | Eur Respir J | Formoterol and platelet-activating factor-induced effects in asthma |
| [22541245](https://pubmed.ncbi.nlm.nih.gov/22541245/) | 2012 | RCT | J Allergy Clin Immunol | Long-term safety of budesonide/formoterol in African American asthma patients |
| [40840693](https://pubmed.ncbi.nlm.nih.gov/40840693/) | 2026 | Meta-analysis | J Am Pharm Assoc | Safety and efficacy of budesonide/glycopyrrolate/formoterol vs glycopyrrolate/formoterol in COPD |
| [20528601](https://pubmed.ncbi.nlm.nih.gov/20528601/) | 2010 | Review | J Asthma | Review of budesonide/formoterol inhaler in persistent asthma |
| [24842803](https://pubmed.ncbi.nlm.nih.gov/24842803/) | 2014 | Review | Prog Neuropsychopharmacol Biol Psychiatry | Neurotransmitter-based strategies for cognitive dysfunction in Down syndrome |
| [35034195](https://pubmed.ncbi.nlm.nih.gov/35034195/) | 2022 | Cohort | Eur J Appl Physiol | Respiratory mechanics and neural drive during sleep in COPD |
| [37691104](https://pubmed.ncbi.nlm.nih.gov/37691104/) | 2023 | Case report | J Med Case Rep | Small airway disease in a patient with long COVID |
| [41686546](https://pubmed.ncbi.nlm.nih.gov/41686546/) | 2026 | Case report | Medicine | Allergic bronchopulmonary mycosis after lung cancer surgery |

## US Market Information

Arformoterol tartrate is marketed in the United States as an inhalation solution. The local records list 20 licences: 17 valid single-ingredient licences and 3 cancelled. Indication text is not recorded for any of them.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA207306 | ARFORMOTEROL TARTRATE | CIPLA | Solution; inhalation | Valid |
| ANDA213068 | ARFORMOTEROL TARTRATE | LUPIN | Solution; inhalation | Valid |
| ANDA213762 | ARFORMOTEROL TARTRATE | ADAPTIS | Solution; inhalation | Valid |
| ANDA214736 | ARFORMOTEROL TARTRATE | RITEDOSE CORP | Solution; inhalation | Valid |
| ANDA214779 | ARFORMOTEROL TARTRATE | ALEMBIC | Solution; inhalation | Valid |

Showing 5 of 20 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. No clinical trials or studies directly address respiratory malformation. The drug's bronchodilator mechanism does not treat structural malformations.

**To proceed, the following is needed:**
- Studies directly examining arformoterol in respiratory malformation, or in a defined secondary airway-obstruction population
- Mechanism-of-action data and a clear rationale linking it to the predicted disease
- Package insert warnings and contraindications for safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Formoterol Fumarate Inhalation Solution (formoterol fumarate dihydrate) prescribing information, Ritedose Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d9bf685-8886-4865-834b-2748af124b79) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

