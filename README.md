<a name="top"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F4539,50:0E5484,100:00C2FF&height=220&section=header&text=Prabhat%20Gupta&fontSize=58&fontColor=ffffff&desc=AI%20Data%20Engineer&descSize=22&descAlignY=62&animation=fadeIn" width="100%" alt="Prabhat Gupta, AI Data Engineer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=800&color=00C2FF&center=true&vCenter=true&width=850&lines=%F0%9F%A4%96+AI+Data+Engineer;%E2%9D%84%EF%B8%8F+Snowflake+%7C+dbt+%7C+Databricks+%7C+AWS;%E2%9A%A1+Batch+and+real-time+pipelines;%F0%9F%9B%A1%EF%B8%8F+Automate+every+data+engineering+task%2C+from+ETL+to+applying+DQ+rules" alt="Typing intro" />

<p>
  <a href="https://www.linkedin.com/in/prabhat-gupta-243a721b5"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://prabhat-gupta-data-engin-y8aqabo.gamma.site/"><img src="https://img.shields.io/badge/Portfolio-Visit-00C2FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:prabhat20gupta02@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=Kakarot2002&style=for-the-badge&color=0E5484&label=PROFILE+VIEWS" alt="Profile views" />
</p>

<p>
  <a href="#about">👨‍💻 About</a> •
  <a href="#stack">🧰 Stack</a> •
  <a href="#project">🚀 Featured project</a> •
  <a href="#experience">💼 Experience</a> •
  <a href="#certs">🏅 Certifications</a> •
  <a href="#stats">📊 Stats</a>
</p>

</div>

---

<a name="about"></a>

## 👨‍💻 About me

```python
class AIDataEngineer:
    name       = "Prabhat Gupta"
    location   = "Hyderabad, India 🇮🇳"
    role       = "Data Engineer @ ValueMomentum"
    experience = "3+ years"

    builds = [
        "⚙️  Scalable ELT/ETL pipelines on Snowflake, dbt and AWS",
        "🥉🥈🥇 Medallion architectures",
        "⚡  Batch and real-time streaming ingestion",
        "🤖  LLM agents that help analysts write data quality rules",
    ]

    def motto(self) -> str:
        return "Good AI starts with data you can trust."
```

---

<a name="stack"></a>

## 🧰 Tech stack

<div align="center">

<img src="assets/stack.svg" width="880" alt="Python, PySpark, MySQL, Jinja, Snowflake, Databricks, dbt, Kafka, DuckDB, Glue, Lambda, S3, EC2, Athena, Step Functions, Azure, Power BI, Gemini, Streamlit, Jenkins, GitHub, Postman" />

</div>

<details>
<summary><b>🔍 Click to see the full skill map</b></summary>
<br />

| Area | Skills |
| --- | --- |
| 🗣️ Languages | SQL (MySQL, Snowflake SQL), Python, PySpark, Jinja |
| 🟧 AWS | Glue, Lambda, S3, EC2, Step Functions, Athena |
| 🔷 Azure | ADLS, Data Factory, Synapse Analytics, Azure Monitor |
| 🧱 Databricks | Delta Lake, Unity Catalog |
| 🏛️ Modelling | Star and Snowflake schemas, SCD Type 2, data warehousing |
| 🔄 Pipelines | ETL/ELT, batch and streaming, incremental loading, Medallion |
| 🛡️ Quality | Data quality rules, dbt tests, BigEye monitoring, data lineage |

</details>

---

<a name="project"></a>

## 🚀 Featured project: Insurance Data Platform + DQ AI Agent

> 🗨️ **Describe a data quality rule in plain English. Get back a dry-run, tested dbt rule you can deploy.**

<div align="center">

<a href="https://github.com/Kakarot2002/insurance-dq"><img src="https://img.shields.io/badge/View%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<img src="https://img.shields.io/badge/Built%20on-free%20tiers-2EA44F?style=for-the-badge" alt="Built on free tiers" />

</div>

```mermaid
flowchart LR
    A["📄 Kaggle CSVs"] -->|batch| C
    B["🎲 Event generator"] -->|JSON| V["📦 Volume"]
    V -->|Auto Loader| C
    C["🥉 Bronze"] --> D["🥈 Silver"]
    D --> F["🥇 Gold"]
    F -->|metadata| G["🤖 DQ Agent"]
    G <--> H["✨ Gemini"]
    G -->|approved rule| T["✅ dbt test"]
```

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📥 Two ingestion patterns</h4>
      Batch CSV loads and streaming JSON events picked up by Auto Loader.
    </td>
    <td width="50%" valign="top">
      <h4>🏅 Medallion with dbt</h4>
      Staging, intermediate and marts on Databricks Delta tables.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🛡️ Quality built in</h4>
      dbt tests, custom macros, PII hashing and quarantine of bad events.
    </td>
    <td width="50%" valign="top">
      <h4>🙋 Human in the loop</h4>
      Nothing is added to the dbt project until someone clicks Deploy.
    </td>
  </tr>
</table>

<details>
<summary><b>💬 Try asking the agent</b></summary>
<br />

| You ask | The agent responds with |
| --- | --- |
| *Claim ID must be unique* | ✅ A rule you can deploy |
| *Claim amounts must be less than 5000* | 🔢 A rule with a failing row count |
| *Loss date cannot be before the policy start date* | 🔗 A rule comparing two columns |
| *Claim amount should be reasonable* | ❓ A clarifying question |
| *Agent address must be a real postal address* | 🐍 A note that it needs Python or an outside service |

</details>

<details>
<summary><b>🗺️ Roadmap</b></summary>
<br />

- [x] Batch and streaming ingestion
- [x] Medallion models and dbt tests
- [x] DQ agent with dry run and deployment
- [ ] Kafka in front of the streaming load
- [ ] Informatica for batch ingestion
- [ ] Scheduled runs and a data quality dashboard
- [ ] CI with GitHub Actions running `dbt build`
- [ ] Agent opens a pull request for each new rule

</details>

### 🧪 More projects

<details>
<summary><b>🛒 Real-Time E-Commerce Analytics Pipeline</b> · Kafka, PySpark, DuckDB, Streamlit</summary>
<br />

- 📨 Streams 4 event types (orders, clicks, cart, signups) from a Python producer
- 🥇 Bronze → Silver → Gold with PySpark Structured Streaming, SCD Type 2 and a star schema
- 📈 Revenue, top products, conversion funnel and customer segments on a Streamlit dashboard

👉 [View repository](https://github.com/Kakarot2002/ecommerce-realtime-pipeline)

</details>

<details>
<summary><b>😷 Face Mask Detection</b> · Machine Learning, CNN, SVM</summary>
<br />

Machine learning models that detect whether a face mask is present.

👉 [View repository](https://github.com/Kakarot2002/FaceMaskDetectionPY)

</details>

---

<a name="experience"></a>

## 💼 Experience

<details open>
<summary><b>🏢 ValueMomentum</b> · Data Engineer · Jun 2026 – Present · Hyderabad</summary>
<br />

- 🔌 Built ingestion pipelines from Guidewire and legacy systems into Snowflake, transformed with dbt for insurance pricing
- 🔭 Set up data quality and observability monitoring with BigEye
- 🧬 Built lineage and dbt quality rules for **300+ critical data elements**

</details>

<details>
<summary><b>🏢 Inferyx</b> · Data Engineer · Feb 2026 – Jun 2026 · Pune</summary>
<br />

- 🔗 ELT on AWS Glue, Iceberg, Athena and Spark across **5+ source systems**, cutting onboarding time by ~30%
- 🥈 Incremental Medallion pipelines over **100GB+** datasets
- 🌊 Batch and streaming ingestion from S3, APIs and Kafka

</details>

<details>
<summary><b>🏢 Tech Mahindra</b> · Data Engineer · Mar 2024 – Feb 2026 · Pune</summary>
<br />

- 🖥️ Azure Data Factory ELT from mainframe, **50GB+ daily**
- ⚡ Kafka + TCVISION sync handling **2.5M+ events a day** at 300ms latency
- ⏱️ Incremental Snowflake loads cut refresh time by ~35%
- 📟 **99.5%+ pipeline uptime** with Azure Monitor and Logic Apps

</details>

<details>
<summary><b>🔬 DRDO</b> · Project Intern · Jun 2022 – Dec 2022 · New Delhi</summary>
<br />

- 🧠 Evaluated ML classifiers predicting mental workload from fNIRS recordings

</details>

<details>
<summary><b>🎓 Education</b> · University of Delhi · 2019 – 2023</summary>
<br />

Bachelor of Technology in Information Technology · CGPA **8.95**

</details>

---

<a name="certs"></a>

## 🏅 Certifications

<p align="center">
<a href="https://www.credly.com/badges/06026035-a821-4165-8982-8ccc6de4cec9/public_url"><img src="assets/cert-aws.svg" width="150" alt="AWS Data Engineer Associate" /></a>
<a href="https://achieve.snowflake.com/1bfc72b4-8ff1-4490-8d68-2b3024a31a3b"><img src="assets/cert-snowpro.svg" width="150" alt="Snowflake SnowPro Core Certified" /></a>
<a href="https://credentials.databricks.com/35fe7a11-e807-456b-b874-4da7e38dd2f2"><img src="assets/cert-databricks.svg" width="150" alt="Databricks Data Engineer Associate" /></a>
<a href="https://learn.microsoft.com/api/credentials/share/en-us/PrabhatGupta-7234/F2F843BB4F906783?sharingId=23B189DEED69F132"><img src="assets/cert-azure.svg" width="150" alt="Microsoft Azure Data Engineer Associate" /></a>
<a href="https://learn.microsoft.com/api/credentials/share/en-us/PrabhatGupta-7234/E0F226A445C4B9E0?sharingId=23B189DEED69F132"><img src="assets/cert-powerbi.svg" width="150" alt="Microsoft Power BI Data Analyst Associate" /></a>
</p>

<p align="center"><sub>👆 Click a badge to verify the credential</sub></p>

---

<a name="stats"></a>

## 📊 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Kakarot2002&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

---

<div align="center">

### 🤝 Let's build data that AI can trust

<a href="#top">⬆️ Back to top</a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C2FF,50:0E5484,100:0F4539&height=120&section=footer" width="100%" alt="" />

</div>
