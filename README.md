# Riccardo Santini

<a href="https://ricksan37.github.io/en/"><img src="banner.png" alt="dbt lineage of three public projects, from sources on the left to final tables on the right, one color per project" width="100%"></a>

**Analytics engineering** · Paris · **[See my portfolio](https://ricksan37.github.io/en/)**

I started out in teaching, as an Italian language assistant in two French high schools.
Then I spent eight years on the business side: managing retail stores, then selling 
payment solutions to Italian SMBs. Today I work on revenue data at PlayPlay
(SaaS, video), from Salesforce to dbt models on BigQuery.
Same job, minus the small talk, plus SQL.

## Projects

**[France Data Market](https://github.com/ricksan37/france_data_market)**: a dbt and
DuckDB pipeline that collects French data job listings every Monday, tests them and
publishes a [live report](https://ricksan37.github.io/france_data_market/).
Of the 816 offers live on 5 October 2026, 78.7% had left France Travail four weeks later.
The bug that taught me the most: every page of results held the same 150 offers, and
nothing failed.

**[Startup Atlas](https://github.com/ricksan37/startup_atlas)**: French start-ups and
their investors, on a [map](https://ricksan37.github.io/startup_atlas/) (in French).
The source lists 4,724 investor names. Once the spellings were merged, 4,183 were left.

**[Semantic layer](https://ricksan37.github.io/en/projets/couche-semantique.html)**: I wrote
definitions such as "data job" once, in dbt, then asked two AI models the same questions
with and without them. On job ads, the answers that match my definitions went from 8 to
29 out of 30.

**[Dashboard or agent](https://github.com/ricksan37/dashboard-or-agent)**: the same three
dashboards built in dbt Charts, Tableau Public and Nao, on 2.2 billion rail validations.
I put ten open questions to the agent and recomputed its answers: eight were confirmed,
two need a second look.

**[job_radar](https://github.com/ricksan37/job_radar)**: the data jobs from France Travail
and from job alert emails, in one list rebuilt every morning.
Of the 267 employers named on 27 December 2026, only 8 appeared in both sources.
[Try it](https://ricksan37.github.io/job_radar/demo.html) with made-up offers (in French).

**[Data watch](https://github.com/ricksan37/veille_data)**: a
[page](https://ricksan37.github.io/veille_data/) of data articles from six sources,
updated every Monday (in French). I tested AI sorting and dropped it: I choose the
sources instead.

The four dbt projects hold 294 data tests, counted on 27 December 2026. The banner is
the real lineage of three of them, one color per project.

## Stack

dbt · MetricFlow · SQL · BigQuery · Snowflake · DuckDB · Python · GitHub Actions · Salesforce · n8n · Tableau

I work with AI, mostly to write code. I review its work, measure the results and make
the decisions.

Italian and French, professional English.

[LinkedIn](https://www.linkedin.com/in/santiniriccardo/) · [Substack](https://37ricksan.substack.com)
