---
layout: default
title: Formoterol Fumarate
parent: Model Prediction Only (L5)
nav_order: 755
evidence_level: L5
indication_count: 2
drugbank_id: DB00983
monitor_inn: "Formoterol"
predicted_indications: ["respiratory malformation", "Rienhoff syndrome"]
last_modified_at: 2026-12-19
description: "Formoterol Fumarate: predicted new indication Respiratory malformation (evidence level L5). In the US: 25 FDA applications (20 active)"
---

# Formoterol Fumarate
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

## Formoterol Fumarate: Respiratory malformation
{: .text-alpha }

## One-Sentence Summary

Formoterol fumarate is a long-acting inhaled bronchodilator.
The TxGNN model predicts it may be effective for **respiratory malformation**, but **no clinical trials** and only **9 retrieved publications** relate to it, and none of them directly studies this disease. Evidence for this prediction is therefore very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Respiratory malformation |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 20 of 25) |
| Number of FDA Applications | 25 (active: 20) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for formoterol fumarate: "Formoterol fumarate is a long-acting, beta 2 -adrenergic receptor agonist (beta 2 -agonist). Inhaled formoterol fumarate acts locally in the lung as a bronchodilator. In vitro studies have shown that formoterol has more than 200-fold greater agonist activity at beta 2 -receptors than at beta 1 -receptors." ([DailyMed: Formoterol Fumarate Inhalation Solution (formoterol fumarate dihydrate) prescribing information, Ritedose Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d9bf685-8886-4865-834b-2748af124b79), label version 2025-12-10; accessed 2026-12-19.) Formoterol is known as a long-acting beta-2 adrenergic agonist. It relaxes bronchial smooth muscle by activating beta-2 receptors and raising intracellular cAMP. This mechanism relieves reversible airflow obstruction such as that seen in asthma and COPD.

Respiratory malformations are structural, congenital conditions, and a bronchodilator cannot correct them. The very high score most likely reflects the drug's closeness to other respiratory disease nodes in the model's network, not a demonstrated disease-modifying effect. At most, any benefit would be symptomatic, for example bronchodilation in patients with a malformation who also have secondary airway hyperreactivity. The evidence retrieved does not support even that.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the publications below studies respiratory malformation directly. They cover asthma, COPD and other conditions, or are general reviews.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35115339](https://pubmed.ncbi.nlm.nih.gov/35115339/) | 2022 | RCT | Eur Respir J | Repeated-dose budesonide/formoterol compared with salbutamol in stable adult asthma (bronchodilator, systemic and cardiovascular effects) |
| [22541245](https://pubmed.ncbi.nlm.nih.gov/22541245/) | 2012 | RCT | J Allergy Clin Immunol | Long-term safety and asthma control of budesonide/formoterol inhaler in African American patients with asthma |
| [14738234](https://pubmed.ncbi.nlm.nih.gov/14738234/) | 2004 | RCT | Eur Respir J | Formoterol protects against platelet-activating factor-induced effects in asthma |
| [40840693](https://pubmed.ncbi.nlm.nih.gov/40840693/) | 2026 | Meta-analysis | J Am Pharm Assoc | Safety and efficacy of budesonide/glycopyrrolate/formoterol vs glycopyrrolate/formoterol in COPD |
| [20528601](https://pubmed.ncbi.nlm.nih.gov/20528601/) | 2010 | Review | J Asthma | Review of budesonide/formoterol pressurized inhaler in persistent asthma |
| [24842803](https://pubmed.ncbi.nlm.nih.gov/24842803/) | 2014 | Review | Prog Neuropsychopharmacol Biol Psychiatry | Neurotransmitter-based strategies for cognitive dysfunction in Down syndrome (not specific to formoterol or to respiratory malformation) |
| [35034195](https://pubmed.ncbi.nlm.nih.gov/35034195/) | 2022 | Cohort | Eur J Appl Physiol | Compensatory responses to mechanical abnormalities in COPD during sleep |
| [37691104](https://pubmed.ncbi.nlm.nih.gov/37691104/) | 2023 | Case report | J Med Case Rep | Small airway disease in a patient with long COVID |
| [41686546](https://pubmed.ncbi.nlm.nih.gov/41686546/) | 2026 | Case report | Medicine | Allergic bronchopulmonary mycosis in a postoperative lung cancer patient |

## US Market Information

The drug is marketed in the US. Single-ingredient products include generic formoterol fumarate inhalation solutions and Perforomist. Several combination products containing formoterol are also marketed, and some older single-ingredient Foradil powder products are cancelled. Approved-indication text is not recorded in the local data.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA091141 | FORMOTEROL FUMARATE | TEVA PHARMS USA INC | Solution; inhalation | Valid |
| ANDA215053 | FORMOTEROL FUMARATE | LUPIN | Solution; inhalation | Valid |
| ANDA215078 | FORMOTEROL FUMARATE | ALEMBIC | Solution; inhalation | Valid |
| ANDA215621 | FORMOTEROL FUMARATE | WILSHIRE PHARMS INC | Solution; inhalation | Valid |
| ANDA215632 | FORMOTEROL FUMARATE | NEPHRON | Solution; inhalation | Valid |

Showing 5 of 25 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug-interaction records were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no registered trials and no publication that studies respiratory malformation, and formoterol's bronchodilator mechanism cannot correct structural malformations.

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are not yet available
- Detailed mechanism-of-action data
- Any preclinical or clinical study that directly addresses respiratory malformation, or a defined symptomatic use case such as secondary airway hyperreactivity
- Confirmation of route compatibility for the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Formoterol Fumarate Inhalation Solution (formoterol fumarate dihydrate) prescribing information, Ritedose Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d9bf685-8886-4865-834b-2748af124b79) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

