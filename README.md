# Awesome-Data-Orchestration-Machine-Learning

# Top Data Orchestration & Machine Learning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Workflow & Asset Orchestration, End-to-End MLOps Pipelines, Distributed ML Compute, Feature Stores & Reproducible AI Workflows*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Orchestration & Machine Learning**. These tools schedule, coordinate, and monitor complex data and ML DAGs—automating feature engineering, distributed model training, hyperparameter tuning, batch/real-time inference, model registry promotion, and data-asset lineage across hybrid cloud and Kubernetes clusters.

**Examples** include SAP Data Intelligence, Databricks Data Intelligence Platform, Snowflake AI Data Cloud, Prefect Cloud, Dagster+ (Dagster Cloud), Astronomer (Managed Airflow), Dataiku, Informatica Intelligent Data Management Cloud (IDMC), Alteryx, and Domino Data Lab (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for data & ML workflow orchestrators (`Apache Airflow`, `Dagster`, `Prefect`, `Flyte`, `Kubeflow Pipelines`, `Metaflow`, `Kestra`, `Argo Workflows`), end-to-end MLOps & experiment tracking (`MLflow`, `ClearML`, `ZenML`, `DVC`), distributed ML compute & scaling (`Ray`, `Apache Spark`, `Dask`), and visual ML pipeline builders (`KNIME`, `Apache Hop`) — ideal for data engineers, ML engineers, and MLOps platform teams building sovereign orchestration stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Data Intelligence Platform](https://databricks.com)**  
  Unified cloud data and AI platform uniting Databricks Workflows orchestration, Delta Live Tables, Mosaic AI model training/serving, Unity Catalog governance, and MLflow.

- **[SAP Data Intelligence Cloud (SAP Datasphere)](https://sap.com)**  
  Enterprise data orchestration and machine learning suite connecting distributed enterprise data landscapes with visual pipeline modeling, Jupyter workspaces, and lifecycle MLOps.

- **[Astronomer (Astro)](https://astronomer.io)**  
  Enterprise managed Apache Airflow platform providing cloud-native DAG orchestration, Astro CLI preview environments, observability, and AI pipeline templates.

- **[Dagster+ (Dagster Cloud)](https://dagster.io)**  
  Asset-centric cloud orchestration platform offering declarative data and ML asset lineage, serverless hybrid execution, ephemeral branch deployments, and built-in observability.

- **[Prefect Cloud](https://prefect.io)**  
  Modern workflow orchestration control plane enabling event-driven Python data and ML pipelines, hybrid work-pool execution, real-time state monitoring, and automated retries.

- **[Dataiku](https://dataiku.com)**  
  Collaborative enterprise AI and data orchestration platform combining visual data preparation flows, Python/R/SQL coding notebooks, AutoML, and governed MLOps deployment.

- **[Domino Data Lab](https://domino.ai)**  
  Enterprise MLOps and data science orchestration platform centralizing multi-cloud GPU compute, reproducible environments, automated model monitoring, and governance.

- **[Snowflake AI Data Cloud](https://snowflake.com)**  
  Multi-cloud data and AI platform featuring Snowflake Tasks/Dynamic Tables orchestration, Snowpark ML, Cortex AI pipelines, and native model registry workflows.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  AI-powered enterprise data integration and orchestration cloud automating multi-cloud ETL/ELT pipelines, data quality, and ML-ready feature preparation.

- **[Alteryx One](https://alteryx.com)**  
  Automated analytics and predictive modeling platform enabling analysts and data teams to build repeatable visual data preparation and machine learning workflows.

## Open-Source GitHub Projects

- **[Apache Airflow](https://github.com)**  
  The industry-standard open-source platform to programmatically author, schedule, and monitor complex data engineering and machine learning workflows as Python DAGs.

- **[Dagster](https://github.com)**  
  Next-generation asset-oriented orchestrator built for data and ML engineering, treating tables, ML models, and datasets as first-class software-defined assets with built-in lineage.

- **[Prefect](https://github.com)**  
  Pythonic workflow orchestration engine turning standard Python functions into observable, fault-tolerant data and ML pipelines with dynamic task mapping and event triggers.

- **[Kubeflow & Kubeflow Pipelines](https://github.com)**  
  Cloud-native, Kubernetes-based MLOps platform for building, deploying, and managing portable, scalable end-to-end machine learning workflows and experiment runs.

- **[Flyte (Union.ai)](https://github.com)**  
  Scalable, Kubernetes-native workflow and ML orchestration platform featuring strongly typed Python tasks, isolated container execution, caching, and full data lineage.

- **[Metaflow (Netflix)](https://github.com)**  
  Human-centric data science and ML orchestration framework simplifying local-to-cloud execution, versioning, and elastic GPU scaling for Python and R workflows.

- **[MLflow](https://github.com)**  
  Foundational open-source MLOps platform providing experiment tracking, reproducible ML project packaging, a centralized Model Registry, and GenAI evaluation/tracing.

- **[ZenML](https://github.com)**  
  Extensible, stack-agnostic open-source MLOps framework unifying pipeline orchestration, artifact stores, feature stores, and model deployers across local and cloud setups.

- **[ClearML](https://github.com)**  
  Unified open-source MLOps suite combining an experiment manager, remote GPU worker orchestration agent, data versioning, and automated ML pipeline scheduling.

- **[Kestra](https://github.com)**  
  Event-driven, declarative YAML workflow orchestrator boasting hundreds of plugins for coordinating SQL queries, dbt models, Python ML scripts, and cloud storage triggers.

- **[Ray (Ray Workflows, Ray Train & Ray Serve)](https://github.com)**  
  Unified open-source compute framework for scaling distributed Python workloads, multi-node ML training, hyperparameter tuning, and model serving across clusters.

- **[Argo Workflows](https://github.com)**  
  CNCF-graduated container-native workflow engine for Kubernetes widely used as the underlying execution backbone for massive ML training and data DAGs.

- **[DVC (Data Version Control)](https://github.com)**  
  Git-native ML experiment and pipeline tool versioning large datasets, model checkpoints, and reproducible DAG stages alongside source code.

- **[Apache Spark](https://github.com)**  
  Unified distributed analytics engine powering large-scale feature engineering, ETL pipelines, and distributed MLlib/PyTorch workloads across lakehouses.

- **[KNIME Analytics Platform](https://github.com)**  
  Visual, node-based open-source data science and ML workflow builder (strong open-source alternative to Alteryx/Dataiku) with thousands of ETL and ML nodes.

- **[Kedro](https://github.com)**  
  Open-source Python framework applying software engineering modularity, configuration management, and interactive DAG visualization (`Kedro-Viz`) to data science pipelines.

- **[Mage (`mage-ai`)](https://github.com)**  
  Modern hybrid notebook-and-pipeline open-source data orchestration tool combining interactive Python/SQL blocks with scheduled DAG runs and streaming pipelines.

- **[Feast](https://github.com)**  
  Leading open-source Feature Store bridging offline data warehouses and online low-latency key-value stores to prevent training-serving skew in ML pipelines.

### Additional Strong Open-Source Options

- **[dbt Core](https://github.com)** and **[SQLMesh](https://github.com)** for modular SQL feature engineering and warehouse transformations orchestrated inside Airflow or Dagster.
- **[Dask](https://github.com)** for flexible parallel Python analytics and distributed scikit-learn/XGBoost pipelines on laptops or Kubernetes.
- **[Apache Hop](https://github.com)** and **[Apache NiFi](https://github.com)** for visual enterprise dataflow orchestration and real-time ingestion into ML pipelines.
- **[OpenLineage](https://github.com)** for capturing end-to-end dataset and feature lineage across Airflow, Dagster, Spark, and dbt runs.
- Many community **Airflow / Dagster + Ray + MLflow** Kubernetes Helm charts for turnkey self-hosted MLOps platforms.

**Frameworks for building custom systems**: Combine **Dagster / Apache Airflow / Flyte** (workflow & asset orchestration), **Ray / Apache Spark** (distributed feature engineering & ML training), **Feast** (online/offline feature store), **MLflow / ClearML** (experiment tracking & model registry), and **OpenLineage** (end-to-end lineage) for a sovereign Data Orchestration & Machine Learning stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
