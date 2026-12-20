---
layout: default
title: Norepinephrine Bitartrate
parent: Model Prediction Only (L5)
nav_order: 1123
evidence_level: L5
indication_count: 3
drugbank_id: DB00668
monitor_inn: "Epinephrine"
predicted_indications: ["obstructive lung disease", "Rienhoff syndrome", "respiratory malformation"]
last_modified_at: 2026-12-20
description: "Norepinephrine Bitartrate: predicted new indication Obstructive lung disease (evidence level L5). In the US: 27 FDA applications (22 active), plus 14 OTC monograph/unapproved NDC listings"
---

# Norepinephrine Bitartrate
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

## Norepinephrine Bitartrate: Obstructive lung disease
{: .text-alpha }

## One-Sentence Summary

Norepinephrine bitartrate is a catecholamine given by injection and marketed in the United States.
The TxGNN model predicts it may be useful for **obstructive lung disease** (score 0.9971).
The data compiled for this report include **13 registered clinical trials** and **20 publications**, but **none tests norepinephrine itself**. They study related catecholamines, mainly epinephrine, in asthma and bronchiolitis, so the evidence is indirect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Obstructive lung disease |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 22 of 27; OTC monograph / unapproved listings: 14) |
| Authorization Number | 27 (active: 22) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the FDA-approved prescribing information for norepinephrine bitartrate: "Epinephrine acts on both alpha and beta-adrenergic receptors. Through its action on alpha-adrenergic receptors, epinephrine lessens the vasodilation and increased vascular permeability that occurs during anaphylaxis, which can lead to loss of intravascular fluid volume and hypotension." ([DailyMed: Auvi-Q (epinephrine) prescribing information, kaleo, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6180fb40-7fca-4602-b3da-ce62b8cd2470), label version 2026-11-18; accessed 2026-12-20.) From its known pharmacology, norepinephrine is a catecholamine with strong alpha-1 and beta-1 adrenergic activity and only weak beta-2 activity.

Bronchodilation in obstructive airway disease (asthma, COPD) is mediated mainly by beta-2 agonism, which norepinephrine barely provides. Alpha-1 vasoconstriction might reduce airway mucosal swelling. This is the proposed reason for the use of racemic epinephrine in bronchiolitis and croup.

The link to norepinephrine is therefore **indirect**. The retrieved trials test epinephrine, not norepinephrine. Norepinephrine's predominantly alpha/beta-1 profile (hypertension, tachycardia, arrhythmia) also makes inhaled or systemic use in obstructive disease unattractive compared with selective beta-2 agonists. The high TxGNN score is a model-based signal and does not replace direct evidence.

---

## Clinical Trial Evidence

None of the trials below tests norepinephrine. All use epinephrine (adrenaline) or other agents.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01460511](https://clinicaltrials.gov/study/NCT01460511) | Phase 3 | Completed | 70 | Epinephrine inhalation aerosol (E004) vs placebo, 4-week randomized double-blind study in children aged 4–11 with asthma |
| [NCT01476904](https://clinicaltrials.gov/study/NCT01476904) | Phase 3 | Completed | 208 | 3-month safety extension of inhaled epinephrine (E004) vs placebo in adolescents and adults with asthma |
| [NCT01737905](https://clinicaltrials.gov/study/NCT01737905) | Phase 3 | Completed | 28 | Single-dose crossover study of E004 vs placebo in children with asthma (small sample) |
| [NCT01705964](https://clinicaltrials.gov/study/NCT01705964) | Phase 4 | Completed | 49 | Intramuscular epinephrine added to inhaled beta-2 agonists in children with severe asthma exacerbation |
| [NCT03567473](https://clinicaltrials.gov/study/NCT03567473) | Phase 3 | Completed | 864 | Inhaled epinephrine plus oral dexamethasone vs placebo for hospitalization in infants with bronchiolitis |
| [NCT01834820](https://clinicaltrials.gov/study/NCT01834820) | Phase 4 | Completed | 120 | Pilot comparison of epinephrine, dexamethasone and hypertonic saline in bronchiolitis |
| [NCT03614273](https://clinicaltrials.gov/study/NCT03614273) | NA | Completed | 60 | Nebulized 3% hypertonic saline vs nebulized adrenaline in bronchiolitis |
| [NCT00622817](https://clinicaltrials.gov/study/NCT00622817) | NA | Completed | 65 | Inhaled epinephrine vs xylometazoline nasal drops in bronchiolitis, double-blind |
| [NCT00435994](https://clinicaltrials.gov/study/NCT00435994) | NA | Completed | 59 | Assessment of airway obstruction in infants with lower respiratory infections after two aerosol medications; norepinephrine not tested |
| [NCT00817466](https://clinicaltrials.gov/study/NCT00817466) | Phase 4 | Unknown | 500 | Optimal inhalation treatment for infants aged 0–12 months with acute bronchiolitis |

---

## Literature Evidence

No publication evaluates norepinephrine for obstructive lung disease. Findings below are taken from the available titles and abstracts.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33893229](https://pubmed.ncbi.nlm.nih.gov/33893229/) | 2021 | Network meta-analysis | Pediatrics | Compares treatments for bronchiolitis in acute care; notes uncertainty about which are most effective |
| [21678340](https://pubmed.ncbi.nlm.nih.gov/21678340/) | 2011 | Cochrane review | Cochrane Database Syst Rev | Epinephrine for bronchiolitis; bronchodilators are widely used despite uncertain effectiveness |
| [14974006](https://pubmed.ncbi.nlm.nih.gov/14974006/) | 2004 | Cochrane review | Cochrane Database Syst Rev | Earlier Cochrane review of epinephrine for bronchiolitis |
| [16855963](https://pubmed.ncbi.nlm.nih.gov/16855963/) | 2006 | Cochrane review | Cochrane Database Syst Rev | Bronchodilators for bronchiolitis, a common practice in North America but not in the UK |
| [35953216](https://pubmed.ncbi.nlm.nih.gov/35953216/) | 2022 | Review | Emerg Med Clin North Am | Emergency department evaluation and management of asthma and COPD exacerbations (obstructive lung disease) |
| [30488718](https://pubmed.ncbi.nlm.nih.gov/30488718/) | 2019 | Review | Expert Rev Respir Med | Role of racemic epinephrine, corticosteroids, hypertonic saline and high-flow oxygen in infant bronchiolitis |
| [21157348](https://pubmed.ncbi.nlm.nih.gov/21157348/) | 2011 | Review | Curr Opin Pediatr | No bronchiolitis treatment has been conclusively shown to change disease course or major outcomes |
| [11940264](https://pubmed.ncbi.nlm.nih.gov/11940264/) | 2002 | Clinical review | Crit Care | Overview of severe and acute severe asthma |
| [9363117](https://pubmed.ncbi.nlm.nih.gov/9363117/) | 1996 | Review | Curr Opin Pulm Med | Emergency asthma care centers on inhaled beta-agonists, corticosteroids and oxygen; incomplete responders may benefit from subcutaneous epinephrine or terbutaline |

---

## US Market Information

The drug is marketed in the United States. The products are injectable and ready-to-use solution forms, including premixed norepinephrine in dextrose or sodium chloride. None of the local licence records carries approved-indication text.

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| ANDA040455 | NOREPINEPHRINE BITARTRATE | MEITHEAL | Injectable; injection | Valid |
| ANDA040462 | NOREPINEPHRINE BITARTRATE | HIKMA | Injectable; injection | Valid |
| ANDA040859 | NOREPINEPHRINE BITARTRATE | BAXTER HLTHCARE CORP | Injectable; injection | Valid |
| ANDA203662 | NOREPINEPHRINE BITARTRATE | HIKMA | Injectable; injection | Valid |
| ANDA211242 | NOREPINEPHRINE BITARTRATE | MYLAN LABS LTD | Injectable; injection | Valid |

Showing 5 of 41 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

---

## Safety Considerations

Please refer to the package insert for safety information.

From its pharmacology, norepinephrine's alpha/beta-1 profile carries risks of hypertension, tachycardia and arrhythmia. This is a point of concern for any use in obstructive airway disease.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No trial or publication tests norepinephrine in obstructive lung disease. The available studies cover epinephrine in asthma and bronchiolitis, which supports only a class-level, indirect link. Norepinephrine's weak beta-2 activity and cardiovascular effects make it a poor fit compared with selective beta-2 agonists.

**To proceed, the following is needed:**
- Mechanism-of-action data for norepinephrine and a clear rationale for airway effects
- Preclinical or early clinical data on norepinephrine itself in obstructive airway disease
- Package-insert warnings and contraindications for a safety screen
- An assessment of route and formulation (inhaled or systemic) and the cardiovascular risk it brings

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "Detailed mechanism-of-action data for this drug are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Auvi-Q (epinephrine) prescribing information, kaleo, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6180fb40-7fca-4602-b3da-ce62b8cd2470) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

