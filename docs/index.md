---
layout: default
title: Drug Repurposing Predictions — United States
nav_order: 1
description: "UsTxGNN - US FDA Drug Repurposing Predictions using the TxGNN graph neural network"
last_modified_at: 2026-11-06
permalink: /
---

# UsTxGNN Drug Repurposing Reports
{: .fs-9 }

AI-powered drug repurposing predictions for US FDA approved drugs using the TxGNN graph neural network.
{: .fs-6 .fw-300 }

[View Predictions](/drugs/){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[FHIR API](/fhir/metadata){: .btn .fs-5 .mb-4 .mb-md-0 }

---

{: .warning }
> **Research Use Only**: The predictions on this site are for research purposes only and do not constitute medical advice. All drug repurposing candidates require clinical validation before any therapeutic application.

<!-- local-home:start（母目錄 .claude/gen_local_home_20261029.py 產生，勿手改）-->
## United States: what this site covers

This site publishes reports for **{{ site.data.drug_stats.total_drugs }}** medicines listed in the registration data of [FDA](https://www.fda.gov/) (United States).

### United States medicine data

| Item | Detail |
|------|--------|
| Drug list | FDA National Drug Code (NDC) Directory: <https://www.accessdata.fda.gov/cder/ndctext.zip> |
| Marketing status | Drugs@FDA full file via openFDA: <https://download.open.fda.gov/drug/drugsfda/drug-drugsfda-0001-of-0001.json.zip> |
| Publisher | U.S. Food and Drug Administration (FDA) |
| Update | The Drugs@FDA file is downloaded again every Monday by an automated workflow; NDA / ANDA / BLA applications whose products are all discontinued are marked as discontinued in drug reports |

Details: [Data Sources]({{ '/sources/' | relative_url }}).

Reports by evidence level:

| Evidence level | Reports | Share |
|---|---|---|
| L1 | {{ site.data.drug_stats.level_counts.L1 }} | {{ site.data.drug_stats.level_counts.L1 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L2 | {{ site.data.drug_stats.level_counts.L2 }} | {{ site.data.drug_stats.level_counts.L2 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L3 | {{ site.data.drug_stats.level_counts.L3 }} | {{ site.data.drug_stats.level_counts.L3 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L4 | {{ site.data.drug_stats.level_counts.L4 }} | {{ site.data.drug_stats.level_counts.L4 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L5 | {{ site.data.drug_stats.level_counts.L5 }} | {{ site.data.drug_stats.level_counts.L5 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
{% assign na = site.data.drug_stats.total_drugs | minus: site.data.drug_stats.level_counts.L1 | minus: site.data.drug_stats.level_counts.L2 | minus: site.data.drug_stats.level_counts.L3 | minus: site.data.drug_stats.level_counts.L4 | minus: site.data.drug_stats.level_counts.L5 %}{% if na > 0 %}| N/A | {{ na }} | {{ na | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |{% endif %}

410 predicted drug–disease pairs on this site appear on no other of the 30 TxGNN sites.

### Highest evidence levels on this site

| Medicine | Evidence level |
|---|---|
| [Bendamustine](/drugs/bendamustine/) | L1 |
| [Bromfenac](/drugs/bromfenac/) | L1 |
| [Bupropion](/drugs/bupropion/) | L1 |
| [Busulfan](/drugs/busulfan/) | L1 |
| [Nepafenac](/drugs/nepafenac/) | L1 |
| [Platinum](/drugs/platinum/) | L1 |
| [Polidocanol](/drugs/polidocanol/) | L1 |
| [Peginterferon Alfa-2A](/drugs/peginterferon-alfa-2a/) | L1 |
| [Ribavirin](/drugs/ribavirin/) | L1 |
| [Clofarabine](/drugs/clofarabine/) | L1 |

### Medicines covered only by this site among the 30 TxGNN sites

| Medicine | Evidence level |
|---|---|
| [Platinum](/drugs/platinum/) | L1 |
| [Black Cohosh](/drugs/black-cohosh/) | L5 |
| [Bremelanotide](/drugs/bremelanotide/) | L5 |
| [Dexmethylphenidate](/drugs/dexmethylphenidate/) | L5 |
| [Dyclonine](/drugs/dyclonine/) | L5 |
| [Elapegademase](/drugs/elapegademase/) | L5 |
| [Floxuridine](/drugs/floxuridine/) | L5 |
| [Flurandrenolide](/drugs/flurandrenolide/) | L5 |
| [Garlic](/drugs/garlic/) | L5 |
| [Halcinonide](/drugs/halcinonide/) | L5 |
| [Mercuric Iodide](/drugs/mercuric-iodide/) | L5 |
| [Molindone](/drugs/molindone/) | L5 |
| [Secretin Human](/drugs/secretin-human/) | L5 |
| [Technetium Tc-99M Sestamibi](/drugs/technetium-tc-99m-sestamibi/) | L5 |
| [Thiothixene](/drugs/thiothixene/) | L5 |

<!-- local-home:end -->

<!-- home-lists:start（母目錄 .claude/gen_home_lists_20261214.py 產生，勿手改；清單內容由 docs/_data/local_facts.json 經 Liquid 帶入，資料檔重算後自動更新）-->
### Medicines with the most FDA applications in these data

| Medicine | Active FDA applications (NDA, ANDA, BLA) | Evidence level |
|---|---|---|
{% for d in site.data.local_facts.top_licensed %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.lv }} of {{ d.lt }} | {{ d.l }} |
{% endfor %}
{% if site.data.local_facts.no_current.size > 0 %}
### Medicines with no active FDA application

These medicines appear in these data, but none of their FDA applications (NDA, ANDA or BLA) is active. OTC monograph and other NDC listings without an application are not counted here.

| Medicine | FDA applications in these data | Evidence level |
|---|---|---|
{% for d in site.data.local_facts.no_current %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.lt }} | {{ d.l }} |
{% endfor %}{% if site.data.local_facts.no_current_more > 0 %}
…and {{ site.data.local_facts.no_current_more }} more.
{% endif %}{% endif %}
{% if site.data.local_facts.recent_licence_reviews.size > 0 %}
### Latest corrections in the review logs

Facts on a report page that were checked against the FDA data (Drugs@FDA, NDC Directory) and corrected; each page lists its corrections in its Review Log.

| Medicine | Corrected on |
|---|---|
{% for d in site.data.local_facts.recent_licence_reviews limit: 8 %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.d }} |
{% endfor %}{% endif %}
<!-- home-lists:end -->

## More about this site

How the predictions are made is on [Methodology]({{ '/methodology/' | relative_url }}); the data behind them on [Data Sources]({{ '/sources/' | relative_url }}); the FHIR R4 API and open data files on [Downloads]({{ '/downloads/' | relative_url }}); the developer and contact details on [About]({{ '/about/' | relative_url }}).

## Disclaimer

{: .important }
> This website provides computational predictions for research purposes only. The information presented here:
> - Does NOT constitute medical advice
> - Should NOT be used for clinical decision-making without proper validation
> - Requires independent clinical trial verification before any therapeutic application
>
> Always consult qualified healthcare professionals for medical decisions.

---

*Last updated: {{ page.last_modified_at | date: "%Y-%m-%d" }}*
