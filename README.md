<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Data Orchestration and Machine Learning Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/MLOps-Data%20Orchestration-blue?style=flat-square" alt="MLOps & Data Orchestration" />
  <img src="https://img.shields.io/badge/Updated-December%202026-brightgreen?style=flat-square" alt="Updated December 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Orchestration & Machine Learning

> **Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects for Workflow Orchestration, MLOps Pipelines, Distributed ML Compute, Feature Stores, and Reproducible AI Workflows.**

**Last updated: December 2026**

This repository is a comprehensive, community-curated directory of **data orchestration platforms** and **machine learning operations (MLOps) tools**. These platforms schedule, coordinate, and monitor complex data and ML DAGs—automating feature engineering, distributed model training, hyperparameter tuning, batch/real-time inference, model registry promotion, and data-asset lineage across hybrid cloud and Kubernetes clusters.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Orchestration & MLOps market** is estimated at **$4.3 billion to $10.3 billion in 2026** (growing at a **35%–45% CAGR**), fueled by enterprise generative AI adoption and productionizing ML pipelines. The sector exhibits a **dual market structure**: it is **concentrated at the top enterprise layer**—where hyperscalers and unified data clouds (like SAP, Databricks, and Snowflake) capture the majority of platform spend—yet **moderately fragmented across the broader ecosystem**, as engineering teams continue to combine specialized, best-of-breed open-source tools for workflow orchestration, feature stores, experiment tracking, and LLMOps.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[SAP Data Intelligence Cloud (SAP Datasphere)](https://sap.com)** | Enterprise data orchestration and machine learning suite connecting distributed enterprise data landscapes with visual pipeline modeling, Jupyter workspaces, and lifecycle MLOps. | Starts at 1,532 Capacity Units (CUs)/month minimum tenant baseline (32 GB RAM, 128 GB disk, ~200 integration hrs/month) via SAP BTP | SAP BTP Free Tier: free-forever production-like evaluation with strict capacity and feature limits | ~$210B–$227B market cap (~$43B–$45B+ annual revenue) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Unified cloud data and AI platform uniting Databricks Workflows orchestration, Delta Live Tables, Mosaic AI model training/serving, Unity Catalog governance, and MLflow. | Pay-as-you-go DBU pricing; add-ons like Databricks Genie start at ~$0.07/DBU (varies by cloud & tier) | Free Edition (forever): serverless-only compute, max 2X-Small SQL warehouse, max 5 concurrent jobs, daily fair-usage cap; Commercial Trial: 14–28 days with up to $400 credits | ~$190B valuation ($7B+ revenue run-rate) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Multi-cloud data and AI platform featuring Snowflake Tasks/Dynamic Tables orchestration, Snowpark ML, Cortex AI pipelines, and native model registry workflows. | Standard Edition starts at $2.00/credit (AWS US East); storage ~$23/TB/month | 30-day free trial with $400 in free usage credits (expires at 30 days or $400 exhaustion, whichever comes first) | ~$100B–$104B market cap (~$4.6B–$5B+ TTM revenue) |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | AI-powered enterprise data integration and orchestration cloud automating multi-cloud ETL/ELT pipelines, data quality, and ML-ready feature preparation. | Consumption-based IPU pools; cloud marketplace 120 IPU/month bundle starts ~$130,000+/year | Free Data Loader / Cloud Data Integration Free: free-forever tier capped at native cloud targets and lower row/volume thresholds | ~$7.5B–$7.6B valuation (~$1.64B annual revenue) |
| **[Alteryx One](https://alteryx.com)** | Automated analytics and predictive modeling platform enabling analysts and data teams to build repeatable visual data preparation and machine learning workflows. | Starter Tier: $250/user/month billed annually ($3,000/user/year, 1–10 users) | 30-day free trial (up to 10 invited users, includes Designer, Auto Insights, and Agent Studio) | ~$4.4B acquisition valuation (~$1B ARR) |
| **[Dataiku](https://dataiku.com)** | Collaborative enterprise AI and data orchestration platform combining visual data preparation flows, Python/R/SQL coding notebooks, AutoML, and governed MLOps deployment. | Commercial plans estimated starting ~$4,000/month (quote-based) | Free Edition (self-hosted, forever): up to 3 users, limited connectivity; Cloud Trial: 14 days, 2 seats, 4 CPUs, 32 GiB compute, 1 API service | ~$3.7B valuation ($350M+ ARR) |
| **[Astronomer (Astro)](https://astronomer.io)** | Enterprise managed Apache Airflow platform providing cloud-native DAG orchestration, Astro CLI preview environments, observability, and AI pipeline templates. | Developer Tier: deployments start at $0.35/hr; worker compute starts at $0.13/hr | 14-day free trial (~$20 starting credits, 1 workspace, 1 deployment, smallest worker nodes) | ~$1.1B–$1.5B valuation |
| **[Domino Data Lab](https://domino.ai)** | Enterprise MLOps and data science orchestration platform centralizing multi-cloud GPU compute, reproducible environments, automated model monitoring, and governance. | Annual enterprise contracts typically starting at $100,000+/year (platform fee + 5-seat packs) | Guided Proof of Concept (PoC) only via sales/engineering (no self-serve free trial) | ~$417M–$583M est. valuation (~$40M–$83M est. ARR) |
| **[Dagster+ (Dagster Cloud)](https://dagster.io)** | Asset-centric cloud orchestration platform offering declarative data and ML asset lineage, serverless hybrid execution, ephemeral branch deployments, and built-in observability. | Solo Plan: $10/month base + $0.040/credit + $0.010/min serverless; Starter: $100/month | 30-day free trial on cloud tiers (plus free-forever self-hosted Dagster OSS) | ~$132M–$133M valuation (~$7M–$14M est. ARR) |
| **[Prefect Cloud](https://prefect.io)** | Modern workflow orchestration control plane enabling event-driven Python data and ML pipelines, hybrid work-pool execution, real-time state monitoring, and automated retries. | Starter Tier: $100/month; Team Tier: $100/user/month | Hobby Tier (free forever): up to 2 users, 5 deployments, 500 serverless minutes/month, 7-day run retention, 625 API req/min | ~$128M valuation (~$13M–$14.1M est. ARR) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  The industry-standard open-source platform to programmatically author, schedule, and monitor complex data engineering and machine learning workflows as Python DAGs.

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified analytics engine for large-scale distributed data processing, ETL, SQL analytics, and distributed machine learning (MLlib) across clusters.

- **[Ray](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Unified framework for scaling AI and Python applications, providing distributed compute, Ray Train, Ray Tune, and Ray Serve for end-to-end ML workloads.

- **[Kestra](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Event-driven, declarative YAML-based workflow orchestrator supporting scheduled, real-time, and microservice-based data and ML pipelines.

- **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Foundational open-source MLOps platform providing experiment tracking, reproducible ML project packaging, a centralized Model Registry, and GenAI evaluation/tracing.

- **[Prefect](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Pythonic workflow orchestration engine turning standard Python functions into observable, fault-tolerant data and ML pipelines with dynamic task mapping and event triggers.

- **[Argo Workflows](https://github.com/argoproj/argo-workflows)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-workflows?style=social&color=white)](https://github.com/argoproj/argo-workflows/stargazers)  
  Container-native workflow engine for orchestrating parallel jobs and ML pipelines on Kubernetes.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Next-generation asset-oriented orchestrator built for data and ML engineering, treating tables, ML models, and datasets as first-class software-defined assets with built-in lineage.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Git-like version control system for ML datasets, models, and reproducible pipeline DAGs.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Modular SQL transformation and feature engineering framework commonly orchestrated inside Airflow or Dagster.

- **[Dask](https://github.com/dask/dask)** [![GitHub_Stars](https://img.shields.io/github/stars/dask/dask?style=social&color=white)](https://github.com/dask/dask/stargazers)  
  Flexible parallel Python analytics library for distributed NumPy, pandas, and scikit-learn/XGBoost pipelines on laptops or Kubernetes.

- **[Kedro](https://github.com/kedro-org/kedro)** [![GitHub_Stars](https://img.shields.io/github/stars/kedro-org/kedro?style=social&color=white)](https://github.com/kedro-org/kedro/stargazers)  
  Open-source Python framework for creating reproducible, maintainable, and modular data science and ML pipelines.

- **[Metaflow (Netflix)](https://github.com/Netflix/metaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers)  
  Human-centric data science and ML orchestration framework simplifying local-to-cloud execution, versioning, and elastic GPU scaling for Python and R workflows.

- **[Mage (`mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Modern hybrid notebook-and-pipeline open-source data orchestration tool combining interactive Python/SQL blocks with scheduled DAG runs and streaming pipelines.

- **[Flyte](https://github.com/flyteorg/flyte)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers)  
  Scalable, Kubernetes-native workflow and ML orchestration platform featuring strongly typed Python tasks, isolated container execution, caching, and full data lineage.

- **[Feast](https://github.com/feast-dev/feast)** [![GitHub_Stars](https://img.shields.io/github/stars/feast-dev/feast?style=social&color=white)](https://github.com/feast-dev/feast/stargazers)  
  Leading open-source Feature Store bridging offline data warehouses and online low-latency key-value stores to prevent training-serving skew in ML pipelines.

- **[ClearML](https://github.com/clearml/clearml)** [![GitHub_Stars](https://img.shields.io/github/stars/clearml/clearml?style=social&color=white)](https://github.com/clearml/clearml/stargazers)  
  End-to-end open-source MLOps suite covering experiment management, data versioning, pipeline orchestration, and remote GPU agent scheduling.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Visual, scalable dataflow orchestration system for automating real-time data ingestion and routing into ML pipelines.

- **[ZenML](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible, stack-agnostic open-source MLOps framework unifying pipeline orchestration, artifact stores, feature stores, and model deployers across local and cloud setups.

- **[Kubeflow & Kubeflow Pipelines](https://github.com/kubeflow/pipelines)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/pipelines?style=social&color=white)](https://github.com/kubeflow/pipelines/stargazers)  
  Cloud-native, Kubernetes-based MLOps platform for building, deploying, and managing portable, scalable end-to-end machine learning workflows and experiment runs.

- **[SQLMesh](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation data transformation and SQL orchestration framework with virtual data environments and column-level lineage.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard for capturing end-to-end dataset and feature lineage across Airflow, Dagster, Spark, and dbt runs.

- **[Apache Hop](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Visual data orchestration and metadata-driven pipeline platform for enterprise data engineering and ML preparation.

> 💡 **Building a Custom Sovereign Stack?** Combine **Dagster / Apache Airflow / Flyte** (workflow & asset orchestration), **Ray / Apache Spark** (distributed feature engineering & ML training), **Feast** (online/offline feature store), **MLflow / ClearML** (experiment tracking & model registry), and **OpenLineage** (end-to-end lineage).

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Orchestration-Machine-Learning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Orchestration-Machine-Learning&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Orchestration & Machine Learning**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your data engineering and MLOps peers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
