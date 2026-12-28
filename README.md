<div align="center">

# Mohammed Afkar Kolkar

**Mathematics & Computing · MIT Manipal · Class of 2027**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=6E57F7&center=true&vCenter=true&width=620&lines=Data+%7C+Systems+%7C+Machine+Learning;I+build+things+that+hold+up+in+production;Open+to+internships,+let's+talk)](https://github.com/Afkar085)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammed-afkar-kolkar-a59343288/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:afkarkolkar@gmail.com)
![Profile views](https://komarev.com/ghpvc/?username=Afkar085&style=for-the-badge&color=6E57F7&label=PROFILE+VIEWS)

</div>

---

## About

Mathematics & Computing student at MIT Manipal, working on the part of the stack where
the maths meets a running system: data pipelines, backend services, and ML-driven tools.
Coursework in Machine Learning, Time Series Analysis, AI & Pattern Recognition, Advanced
Numerical Methods and Discrete Mathematics.

Last summer I was an Equity Research Intern at **BULLFORCE**, writing weekly reports on
10+ scrips that fed live trading decisions and handling 30+ client accounts under
SEBI/KYC compliance. It taught me that good analysis is worthless if it arrives late.

What I care about in the projects below: the failure cases. Vendors restate data,
connections drop mid-payment, a model returns malformed JSON, a page is too dark to read.
Handling those is most of the work, so that is what I build and test for.

**Open to internships in Data Engineering, Analytics and ML Engineering.**

---

## MediVault: AI family medical records

<div align="center">

[![MediVault walkthrough](https://github.com/Afkar085/MediVault/raw/main/docs/walkthrough.gif)](https://github.com/Afkar085/MediVault)

</div>

Photograph any prescription, printed or handwritten. A vision model reads the page, a
language model structures it, and the record is filed under the visit it belongs to:
doctor, hospital, diagnosis, and every medicine with its dose and schedule. Records group
into doctor visits automatically, each family member keeps a separate timeline, and you
can search it or ask it questions in plain words.

A page it cannot read says so and keeps your original, rather than sitting on *Processing*
forever. Semantic search uses pgvector where available and degrades to keyword ranking
where it is not, so nothing disappears on a small host.

`React 19` · `FastAPI` · `PostgreSQL / Supabase` · `Groq vision + LLM` · `pgvector` · 526 backend and 241 frontend tests

**[Repository](https://github.com/Afkar085/MediVault)** ·
**[Live demo](https://mymedivault.vercel.app/?demo)** ·
**[Narrated walkthrough](https://github.com/Afkar085/MediVault/blob/main/docs/walkthrough.mp4)**

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### Customer Support Resolution Agent

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192?style=flat-square&logo=postgresql&logoColor=white)

A complaint goes from *"what happened?"* to *"here is the verified outcome"*: authenticate,
investigate the order, retrieve the policy, propose a resolution. Then **a human approves
any refund** before a rupee moves.

The one idea: a model proposes, the application decides and executes. The LLM never
computes an amount or calls a payment API. Refunds are idempotent against a unique
database constraint, so a provider that takes the money and then drops the connection
still only pays once.

60-case eval suite judged on database state, not on how the reply reads.

[→ Repository](https://github.com/Afkar085/customer-support-resolution-agent)

</td>
<td width="50%" valign="top">

### MarketPulse

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192?style=flat-square&logo=postgresql&logoColor=white)

Production-style ELT pipeline for daily market data. Ingests OHLCV, validates every
record, merges idempotently into PostgreSQL, transforms through dbt into analytics marts,
and serves a Streamlit dashboard, with Dagster enforcing execution order.

Built around the problems that actually make data engineering hard rather than the ones
that look hard: vendors restate recent days, runs get repeated or interrupted, and a
quality check that runs but tests nothing is worse than no check at all. A 26-expectation
Great Expectations gate stops bad data before it reaches analytics.

[→ Repository](https://github.com/Afkar085/MarketPulse)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Smart Shelf: grocery expiry management

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/JavaScript-%23323330?style=flat-square&logo=javascript&logoColor=%23F7DF1E)

Normalized schema with PL/pgSQL triggers that classify every item as Fresh, Expiring Soon
or Expired as its date moves. The database does the work, not a cron job. A Python
script (psycopg2) runs the queries, functions and triggers, with a separate web dashboard
for the interface.

[→ Repository](https://github.com/Afkar085/Smart-Shelf)

</td>
<td width="50%" valign="top">

### Robot Path Planning: IDA*

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![ROS](https://img.shields.io/badge/ROS%202-%230A0FF9?style=flat-square&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=flat-square&logo=OpenCV&logoColor=white)

IDA* over a 100×100 grid: optimal paths at a fraction of A*'s memory, because it keeps a
threshold instead of an open set. Integrated into ROS 2 Nav2, set up for TurtleBot3,
visualised in RViz2. Forked from [W-OK-E/IDAstar](https://github.com/W-OK-E/IDAstar).

[→ Repository](https://github.com/Afkar085/IDAstar)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Meal Plan Recommendation System

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![scikit-learn](https://img.shields.io/badge/Scikit--Learn-%23F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi)

K-Means over 500+ food items across six nutritional dimensions, clustered into five
BMI-aligned groups. A FastAPI endpoint serves a full 30-day plan on demand. 85%
satisfaction across 20 users.

</td>
<td width="50%" valign="top">

### Photo Importer

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

Imports photos and videos into a `Year / Month` library, fully offline, no cloud, no
network calls. Reads the real capture date from EXIF and QuickTime metadata, and skips
exact duplicates by SHA-256 content match. It never overwrites and never renames.

[→ Repository](https://github.com/Afkar085/Iphone-photo-organizer)

</td>
</tr>
</table>

---

## Tech

**Languages** Python · C++ · C · Java · SQL · R

**Data & ML** NumPy · pandas · scikit-learn · Matplotlib · dbt · Dagster · Great Expectations

**Backend** FastAPI · PostgreSQL · Supabase · pgvector · LangGraph · REST APIs

**Other** React · ROS 2 · OpenCV · Docker · Git · pytest

---

<div align="center">

![Afkar's GitHub stats](https://github-readme-stats.vercel.app/api?username=Afkar085&show_icons=true&hide_border=true&title_color=6E57F7&icon_color=6E57F7&bg_color=0d1117&text_color=c9d1d9&include_all_commits=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Afkar085&layout=compact&hide_border=true&title_color=6E57F7&bg_color=0d1117&text_color=c9d1d9&langs_count=8)

</div>

---

## Certifications

**Python for Data Science**, IBM / Coursera, Jan 2025 · **Excel Skills Job Simulation**, JPMorgan Chase & Co. / Forage, Jul 2024

---

<div align="center">

*Open to internships in Data Engineering, Analytics and ML Engineering*

**[afkarkolkar@gmail.com](mailto:afkarkolkar@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/mohammed-afkar-kolkar-a59343288/)**

</div>
