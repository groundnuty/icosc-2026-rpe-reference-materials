# Team, competencies and European projects

## Who we are

Prof. Renata G. Słota, Prof. Bartosz Baliś and Dr Michał Orzechowski, Faculty of Computer Science, AGH University of Krakow, working with ACK Cyfronet AGH and its Onedata team.

We design and study systems for large-scale scientific computing and data management on HPC, grid, cloud and Kubernetes infrastructures.
- **Workflows.** Our open-source HyperFlow workflow system runs on Kubernetes, cloud and serverless platforms, and we are adding AI agents that compose and supervise workflows.
- **Data services for pipelines and agents.** Our federated data services, built on Onedata, serve pipelines and LLM agents. Independent checks of service state decide when an agent's task is complete.
- **Runtime prediction with CERN.** With CERN we developed a machine-learning job runtime predictor, in production in the ALICE Grid since August 2026.
- **Projects.** We lead AGH's part of the Horizon Europe MSCA project AIStars4EU (2027 to 2030), and we have led work packages and tasks in SPICE, WATERLINE and In Silico World.
- **Infrastructure.** We work with ACK Cyfronet AGH, home to Poland's fastest supercomputers.

## What we offer

- **Scientific workflow management with HyperFlow** (open source): running and scaling workflows on Kubernetes clusters, clouds and serverless (FaaS) platforms. See [`workflows-hyperflow/`](workflows-hyperflow/OVERVIEW.md).
- **Federated data management with Onedata** (TRL 9): independently operated storage sites exposed as one data service, with transparent data access for workflows and data pipelines across clouds and HPC centres. See [`onedata/`](onedata/OVERVIEW.md).
- **AI agents for scientific computing.** LLM agents turn research questions into workflows, supervise their execution, and find, read and place data through Model Context Protocol (MCP) services. Quality gates guard every step from question to result, so that only correct results reach the researcher.
- **Assurance for AI agents.** In our service-level agreements, an independent verifier checks the actual service state before a task counts as done, and routes recovery to the agent or the service. We also verify agents' results against ontologies and knowledge graphs, for reproducible science in particular domains such as microbiology. See [Verifying what LLM agents do](agentic-ai-macf/OVERVIEW.md#verifying-what-llm-agents-do).
- **Agentic AI engineering.** Fleets of specialised LLM agents that divide complex work by specialisation. See [`agentic-ai-macf/`](agentic-ai-macf/OVERVIEW.md).
- **AI in medicine.**
  - We extract structured data from clinical text with open-weight LLMs run on premises, so patient data stay in the hospital.
  - Models are chosen for accuracy, time and energy per document.
  - The approach is tested on Polish paediatric discharge summaries.
- **Job runtime prediction with machine learning,** including models that adapt to changing workloads (meta-learning). In production in the CERN ALICE Grid (TRL 7 to 9). See [`prediction-digital-twins/`](prediction-digital-twins/OVERVIEW.md).
- **Digital twins of distributed computing systems,** calibrated with measurements of real nodes, for testing scheduling and resource-management policies before deployment.
- **Performance evaluation, benchmarking and observability** of cloud-native and HPC applications.
- **Validation and pilot deployments** on ACK Cyfronet AGH HPC and AI Factory resources. See [`cyfronet/`](cyfronet/OVERVIEW.md).

## Core research competencies

1. Scientific workflow management systems
2. Workflow execution on Kubernetes and serverless platforms
3. Federated data management (Onedata)
4. LLM agents for scientific workflows
5. Verification of AI agents (service-level agreements, ontologies, knowledge graphs)
6. Job runtime prediction
7. Performance modelling of distributed systems
8. Digital twins of distributed computing systems
9. Predictive scheduling in the cloud-edge-HPC continuum
10. Grid computing for high-energy physics (CERN ALICE)

## Application domains

1. High-energy physics computing (CERN, WLCG)
2. Medicine and life sciences: AI in medicine, in silico medicine, bioinformatics and genomics
3. Environmental and hydrological modelling
4. Operation of HPC centres and AI Factories (scheduling, capacity planning)
5. Data pipelines in the cloud-edge continuum

## European and international projects

| Project | Programme, years | Our role |
|---|---|---|
| SPICE (Smart Data Pipelines for the Cognitive Compute Continuum) | EU NextGenerationEU, Recovery and Resilience Plan for Slovakia; 2025 to 2027 | AGH leads the work package on smart data management; task leader for performance prediction of data pipelines. [Case study](onedata/CASE-STUDIES.md#1-spice-the-data-layer-for-continuum-data-pipelines-2025-to-2027) |
| AIStars4EU | Horizon Europe, MSCA Staff Exchanges; 2027 to 2030 | AGH principal investigator |
| CLOUDSTARS | Horizon Europe, MSCA Staff Exchanges; 2023 to 2026 | Partner ([cloudstars.eu](https://www.cloudstars.eu)) |
| Job runtime prediction for the ALICE experiment at CERN | Polish Ministry of Science, support for Polish research teams in international research infrastructure projects; since 2022 | Team leader; predictor in production in the ALICE Grid job broker (JAliEn) since August 2026. [Case study](prediction-digital-twins/CASE-STUDIES.md) |
| WATERLINE | CHIST-ERA; 2021 to 2024 | Work-package leader for execution services (HyperFlow). [Case study](workflows-hyperflow/CASE-STUDIES.md) |
| In Silico World | Horizon 2020; 2021 to 2025 | Task leader for platform observability. [Case study](workflows-hyperflow/CASE-STUDIES.md) |
| EUMaster4HPC | Horizon 2020 | Partner |
| PaaSage, UrbanFlood, ViroLab, CoreGRID, K-WfGrid, CrossGrid | EU Framework Programmes FP5 to FP7 | Partner |

Onedata and ACK Cyfronet AGH bring their own record of European projects, among them INDIGO-DataCloud, EGI-Engage, EOSC-hub, EGI-ACE, EOSC Data Commons, EUreka3D and EuroScienceGateway. See [`onedata/CASE-STUDIES.md`](onedata/CASE-STUDIES.md) (case study 10 for the full list) and [`cyfronet/CASE-STUDIES.md`](cyfronet/CASE-STUDIES.md).

**Roles we take in collaborative projects:**
- proposal writing;
- scientific leadership;
- work-package and task leadership;
- technical development;
- testing and validation.

## Technology readiness

- **Onedata federated data management:** TRL 9.
- **ALICE job runtime predictor:** TRL 7 to 9, in production at CERN.

## Contact

Michał Orzechowski, AGH University of Krakow: morzech@agh.edu.pl
