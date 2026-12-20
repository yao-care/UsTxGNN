---
layout: default
title: Epinephrine Bitartrate
parent: Model Prediction Only (L5)
nav_order: 734
evidence_level: L5
indication_count: 3
drugbank_id: DB00668
monitor_inn: "Epinephrine"
predicted_indications: ["obstructive lung disease", "Rienhoff syndrome", "respiratory malformation"]
last_modified_at: 2026-12-20
description: "Epinephrine Bitartrate: predicted new indication Obstructive lung disease (evidence level L5). In the US: 24 FDA applications (15 active)"
---

# Epinephrine Bitartrate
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

## Epinephrine Bitartrate: Obstructive lung disease
{: .text-alpha }

## One-Sentence Summary

Epinephrine bitartrate is a non-selective adrenergic agonist, and the local licence records do not include approved-indication text.
The TxGNN model predicts it may be effective for **obstructive lung disease**, with **13 clinical trials** and **20 publications** compiled for this direction.
Several completed Phase 3 trials of an inhaled epinephrine formulation in asthma, an obstructive airway disease, directly support the prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Obstructive lung disease |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| US Market Status | Marketed (active FDA-approved applications: 15 of 24) |
| Authorization Number | 24 (active: 15) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

The reasoning below therefore rests on established pharmacology, not on a provided record. According to the Mechanism of Action section of the FDA-approved prescribing information for epinephrine bitartrate: "Epinephrine acts on both alpha and beta-adrenergic receptors. Through its action on alpha-adrenergic receptors, epinephrine lessens the vasodilation and increased vascular permeability that occurs during anaphylaxis, which can lead to loss of intravascular fluid volume and hypotension." ([DailyMed: Auvi-Q (epinephrine) prescribing information, kaleo, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6180fb40-7fca-4602-b3da-ce62b8cd2470), label version 2026-11-18; accessed 2026-12-20.)

Epinephrine stimulates both beta and alpha adrenergic receptors. Beta-2 stimulation relaxes bronchial smooth muscle, and alpha-1 stimulation causes vasoconstriction that can reduce airway mucosal edema. Together these effects plausibly relieve reversible airway obstruction in conditions such as asthma and bronchiolitis.

The clinical program fits this rationale. An inhaled epinephrine formulation (E004) has been tested in placebo-controlled Phase 3 studies in children and adults with asthma. Epinephrine has also been studied in infant bronchiolitis, and the Cochrane reviews listed below examine it for that condition. This is therefore closer to confirming a known pharmacological use than to a novel repurposing leap.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01460511](https://clinicaltrials.gov/study/NCT01460511) | Phase 3 | Completed | 70 | Randomized, double-blind, placebo-controlled 4-week study of epinephrine inhalation aerosol (E004) in children aged 4–11 with asthma |
| [NCT01476904](https://clinicaltrials.gov/study/NCT01476904) | Phase 3 | Completed | 208 | Double-blind, placebo-controlled 3-month safety extension of E004 in adolescents and adults with asthma, giving a 6-month safety profile |
| [NCT01737905](https://clinicaltrials.gov/study/NCT01737905) | Phase 3 | Completed | 28 | Randomized, double-blind, placebo-controlled crossover single-dose study of E004 in children aged 4–11 with asthma |
| [NCT03567473](https://clinicaltrials.gov/study/NCT03567473) | Phase 3 | Completed | 864 | Inhaled epinephrine plus oral dexamethasone versus placebo in infants with bronchiolitis, with hospitalization within 7 days as the question |
| [NCT01705964](https://clinicaltrials.gov/study/NCT01705964) | Phase 4 | Completed | 49 | Intramuscular epinephrine as an add-on to inhaled beta-agonists in severe pediatric asthma exacerbation |
| [NCT03614273](https://clinicaltrials.gov/study/NCT03614273) | NA | Completed | 60 | Nebulized 3% hypertonic saline versus nebulized adrenaline in bronchiolitis |
| [NCT01834820](https://clinicaltrials.gov/study/NCT01834820) | Phase 4 | Completed | 120 | Pilot randomized trial of epinephrine, dexamethasone and hypertonic saline in bronchiolitis (combination design) |
| [NCT00817466](https://clinicaltrials.gov/study/NCT00817466) | Phase 4 | Unknown | 500 | Optimal inhalation treatment for infants aged 0–12 months with acute bronchiolitis |
| [NCT00622817](https://clinicaltrials.gov/study/NCT00622817) | NA | Completed | 65 | Double-blind comparison of epinephrine inhalation with xylometazoline nasal drops in bronchiolitis |
| [NCT00435994](https://clinicaltrials.gov/study/NCT00435994) | NA | Completed | 59 | Effect of two aerosol medications on airway function in infants with lower respiratory infections |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33893229](https://pubmed.ncbi.nlm.nih.gov/33893229/) | 2021 | Network meta-analysis | Pediatrics | Compares bronchiolitis interventions in acute care, motivated by uncertainty over which treatments work best |
| [21678340](https://pubmed.ncbi.nlm.nih.gov/21678340/) | 2011 | Cochrane review | Cochrane Database Syst Rev | Epinephrine for bronchiolitis, where bronchodilators are widely used despite uncertain effectiveness |
| [14974006](https://pubmed.ncbi.nlm.nih.gov/14974006/) | 2004 | Cochrane review | Cochrane Database Syst Rev | Earlier review of epinephrine for bronchiolitis, noting modest short-term benefit of bronchodilators in mild to moderate disease |
| [16855963](https://pubmed.ncbi.nlm.nih.gov/16855963/) | 2006 | Cochrane review | Cochrane Database Syst Rev | Bronchodilators for bronchiolitis, an acute lower respiratory tract infection of infants |
| [35953216](https://pubmed.ncbi.nlm.nih.gov/35953216/) | 2022 | Review | Emerg Med Clin North Am | Emergency department evaluation and management of asthma and COPD exacerbations |
| [30488718](https://pubmed.ncbi.nlm.nih.gov/30488718/) | 2019 | Review | Expert Rev Respir Med | Therapeutic strategies for pediatric bronchiolitis, including racemic epinephrine, corticosteroids, hypertonic saline and high-flow oxygen |
| [21157348](https://pubmed.ncbi.nlm.nih.gov/21157348/) | 2011 | Review | Curr Opin Pediatr | Update on bronchiolitis management; no treatment has been conclusively shown to alter disease course |
| [11940264](https://pubmed.ncbi.nlm.nih.gov/11940264/) | 2002 | Review | Crit Care | Clinical review of severe and acute severe asthma |
| [9363117](https://pubmed.ncbi.nlm.nih.gov/9363117/) | 1996 | Review | Curr Opin Pulm Med | Emergency asthma treatment; patients with incomplete response to inhaled beta-agonists may benefit from subcutaneous epinephrine or terbutaline |
| [30856157](https://pubmed.ncbi.nlm.nih.gov/30856157/) | 2019 | Review | Med Lett Drugs Ther | Overview of the return of over-the-counter Primatene Mist (inhaled epinephrine) |

---

## US Market Information

<!-- licenses:begin -->

| Application / NDC | Product | Holder | Dosage form | Status |
|------|------|------|------|------|
| NDA218475 | EPINEPHRINE BITARTRATE IN 0.9% SODIUM CHLORIDE | BAXTER HLTHCARE CORP | Solution; intravenous | Valid |
| ANDA070966 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA070967 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA070968 | SENSORCAINE | FRESENIUS KABI USA | Injectable; injection | Valid |
| ANDA077250 | VIVACAINE | SEPTODONT | Injectable; injection | Valid |

Showing 5 of 24 entries (FDA applications first, active before discontinued; NDC listings without an FDA application last).

<!-- licenses:end -->

Only single-ingredient authorizations are listed above. The other records are combination products and do not describe how epinephrine alone is approved. The local records contain no approved-indication text for any authorization.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Several completed Phase 3 randomized trials of inhaled epinephrine in asthma, plus a large Phase 3 bronchiolitis trial, directly address obstructive airway disease. The mechanism is plausible. However, the local data lack safety and mechanism records, so progress should be conditional.

**To proceed, the following is needed:**
- Package insert warnings and contraindications, which are required before any safety screening
- A documented mechanism-of-action record
- The efficacy results of the Phase 3 asthma and bronchiolitis trials, since the compiled data give only study designs
- A route and formulation decision, as the available US single-ingredient licence is a solution, while the evidence is largely for inhaled use
- A safety monitoring plan for pediatric and cardiovascular-risk populations

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-20 | "The data compiled for this report contain no detailed mechanism-of-action record for this drug. The reasoning below therefore rests on established pharmacology, not on a provided record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Auvi-Q (epinephrine) prescribing information, kaleo, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6180fb40-7fca-4602-b3da-ce62b8cd2470) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

