# HyperFlow case studies

---

## 1. From a research question to a running genomics workflow (2026)

**Context.** Work by AGH University of Krakow and Sano Centre for Computational Medicine, published at Euro-Par 2026, with SPICE funding.

**What HyperFlow does.** A user asks a research question about population genomics in plain language. LLM agents interpret it into a structured intent; validated generators build the 1000 Genomes workflow for exactly that intent; HyperFlow deploys and runs it on Kubernetes, and an Execution Sentinel follows the run. Expert-written Skills give the agents the domain's vocabulary, parameter constraints and optimisation strategies. Because the workflow graph comes from generators, the same intent always yields the same workflow, which keeps the result reproducible even though an LLM is in the loop. Deferred generation rebuilds the graph once input sizes are measured, to cut data movement.

**Features in use.** HyperFlow on Kubernetes; inputs over HTTPS, S3 and Google Cloud Storage; several LLM families compared as the semantic layer; Markdown Skills; the workflow conductor and execution sentinel components.

**Read more.**
- *From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation*, Euro-Par 2026 ([PDF](papers/2026-europar-research-question-to-scientific-workflow-agentic-ai.pdf); also https://arxiv.org/abs/2604.21910).
- https://github.com/hyperflow-wms/workflow-conductor and https://github.com/hyperflow-wms/1000genome-workflow

---

## 2. Agents composing pipelines in SPICE (2025 to 2027)

**Context.** In SPICE (see `../onedata/CASE-STUDIES.md`, case study 1) agents already compose pipelines: the Perceptive Pipeline Composer of the project's Knowledge Layer builds pipelines from user requests with an agentic architecture and reaches the data layer through the Onedata MCP server. The research-question-to-workflow work above was funded by SPICE.

**Read more.**
- The ICSOC 2026 project paper ([PDF](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)), Section 4.

---

## 3. Execution services for a groundwater-modelling platform: WATERLINE (CHIST-ERA, 2021 to 2024)

**Context.** WATERLINE is a CHIST-ERA project under the call topic Novel Computational Approaches for Environmental Sustainability. It started in March 2021 for 36 months. It estimates hydrological states with high spatial detail, such as soil moisture, groundwater levels and recharge, stream discharge and evapotranspiration, and delivers them through a web platform for water-resource management.

**What HyperFlow does.** Our group led the work package on execution services. HyperFlow-based execution serves HMSE, the project's cloud platform for coupled groundwater models.

**Read more.**
- https://www.chistera.eu/projects/waterline

---

## 4. Platform observability for in silico medicine: In Silico World (Horizon 2020, 2021 to 2025)

**Context.** In Silico World is a Horizon 2020 project on lowering the barriers to the adoption of in silico trials.

**What our group does.** Our group led the task on platform observability: making the execution of the platform's scientific applications measurable end to end. Our approach to observability of scientific applications covers application metrics, distributed tracing, and analysis in data frames and Jupyter notebooks. It is described in the preprint *Towards observability of scientific applications*, evaluated on medical pipelines on an HPC cluster.

**Read more.**
- https://insilico.world and https://cordis.europa.eu/project/id/101016503
- The preprint: [PDF](../prediction-digital-twins/papers/2024-arxiv-towards-observability-of-scientific-applications.pdf)

---

## 5. Hybrid-cloud workflows with transparent data access and cloud bursting (2019 to 2021)

**Context.** The 2019 paper was co-financed by the eXtreme DataCloud and EOSC-hub projects.

**What HyperFlow does.** HyperFlow schedules the tasks of one workflow to several Kubernetes clusters in different clouds, with Onedata as the data plane: tasks read data through POSIX mounts, and only the blocks a remote task reads are transferred. The follow-up work adds cloud bursting: a workflow starts in a private cloud and overflows to a public one when local capacity runs out, with its data reachable in both. The demonstrations used a genomics workflow (SoyKB).

**Features in use.** Multiple Kubernetes clusters as one execution target; Onedata POSIX mounts and block-level replication; OpenStack, AWS and EGI Cloud test beds; Ansible and Terraform automation.

**Read more.**
- *Transparent Data Access for Scientific Workflows Across Clouds*, Euro-Par 2019 Workshops ([PDF](papers/2019-europar-ws-transparent-data-access-scientific-workflows-across-clouds.pdf); https://doi.org/10.1007/978-3-030-48340-1_62)
- *Scientific Workflow Management on Hybrid Clouds with Cloud Bursting and Transparent Data Access*, ICCS 2021: https://doi.org/10.1007/978-3-030-77961-0_21
- https://github.com/hyperflow-wms/soykb-workflow

---

## 6. Reproducible workflows on Kubernetes-managed container clouds (2020)

**What HyperFlow does.** HyperFlow conserves everything needed to repeat a workflow experiment: the procedure, the data, the execution environment and the deployment, packaged as an Experiment Digital Object and published on Zenodo. This supports repetition, replication and "smart reuse": replaying parts of a run and re-executing only what changed. Evaluated with a genomics workflow.

**Features in use.** Kubernetes; containers; Zenodo publication of the experiment record.

**Read more.**
- *Reproducibility of Computational Experiments on Kubernetes-Managed Container Clouds with HyperFlow*, ICCS 2020: https://doi.org/10.1007/978-3-030-50371-0_16

---

## 7. Serverless and container-service execution

**What HyperFlow does.** Dedicated executors run workflow tasks as AWS Lambda functions, on AWS Fargate and on Google Cloud Run, so a workflow can use function-as-a-service and container-as-a-service platforms without a standing cluster. Our group also studies serverless execution of scientific software, for example the STAR sequence aligner (CCGrid 2025).

**Read more.**
- https://github.com/hyperflow-wms/hyperflow-awslambda-executor
- https://github.com/hyperflow-wms/hyperflow-awsfargate-executor
- https://github.com/hyperflow-wms/hyperflow-cloudrun-executor
- `BIBLIOGRAPHY.md` for the serverless papers.

---

## 8. Bridging HPC and cloud in PaaSage (FP7)

**Context.** PaaSage, a 7th Framework Programme project on model-based deployment of applications across clouds.

**What HyperFlow does.** HyperFlow was used with the PaaSage platform to bring scientific workflows from HPC to clouds, with our group's Scalarm data-farming platform running parameter studies of molecular-dynamics simulations in the cloud.

**Read more.**
- *Bridging the Gap Between HPC and Cloud Using HyperFlow and PaaSage*, LNCS 2018: https://doi.org/10.1007/978-3-319-78024-5_38
- *A Cloud-Based Data Farming Platform for Molecular Dynamics Simulations*, UCC 2014: https://doi.org/10.1109/ucc.2014.89

---

## 9. Ported workflows: what HyperFlow has run

Public ports in the hyperflow-wms organisation show the range of workloads the engine runs: 1000 Genomes and SoyKB (genomics), Montage and Montage v2 (astronomy), HECIL (ported from Makeflow), KINC and Vina, plus a converter for Pegasus workflows.

**Read more.** https://github.com/hyperflow-wms
