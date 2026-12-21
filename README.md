# From Data Federation to Agent-Consumable Services

**Reference materials from AGH University of Krakow and ACK Cyfronet AGH**, presented at the ICSOC 2026 Research Projects Exhibition (Łódź, December 2026).

This page is the map of the repository. It shows what we contribute, where each part is described in depth, and our key papers.
- The poster: [`ICSOC-2026-poster.pdf`](ICSOC-2026-poster.pdf).
- For AI agents: start with [`AGENTS.md`](AGENTS.md).

## Our main contribution: one data layer for pipelines and LLM agents

Data layers on the compute continuum were built for pipelines. LLM agents are a new kind of consumer: they find, read and move data themselves, write their own code, and report success that may not be true. In the SPICE project we built a federated data layer on Onedata that serves both.

- **A federation across organisations.** One namespace spans storage sites run by different partners, serving pipelines on the edge–cloud continuum. See the [Onedata overview](onedata/OVERVIEW.md) and the [SPICE case study](onedata/CASE-STUDIES.md#1-spice-the-data-layer-for-continuum-data-pipelines-2025-to-2027).
- **The agent as a service consumer.** The Onedata MCP server gives agents tools made for them. With them, agents find data by metadata, see where replicas are, request transfers and check that data are ready. See the [agent-access case study](onedata/CASE-STUDIES.md#2-data-access-for-llm-agents-the-onedata-mcp-server-2026).
- **One data path.** Code that agents write reads the same files as pipelines, through the same clients.
- **Completion as a service-level agreement.** The data layer, not the agent, decides when a task is done.
- **Shared placement, the direction we are taking.** One locality and placement service will tell pipeline schedulers and agents where data are and where to move them. See [Onedata for LLM agents](onedata/OVERVIEW.md#onedata-for-llm-agents-the-spice-data-layer).

## A thread through the work: verifying what LLM agents do

Agents report success that may not be true, so our work puts the decision outside the agent: in the service, in the domain's own ontologies, or with a person.
- **Completion decided by the service.** Execution-grounded service-level agreements on a live data federation (ICSOC 2026) · [PDF](onedata/papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf)
- **Verification with ontologies.** Agents' results checked against ontologies and knowledge graphs, for reproducible science in particular domains (first study: arXiv 2026) · [PDF](agentic-ai-macf/papers/2026-arxiv-what-does-an-ontology-catch.pdf)
- **Verify, Abstain, or Amplify.** A field guide from a year of running agent fleets (AGNTCon + MCPCon Europe 2026) · [Slides](agentic-ai-macf/papers/2026-agntcon-verify-abstain-amplify-slides.pdf)

More in [Verifying what LLM agents do](agentic-ai-macf/OVERVIEW.md#verifying-what-llm-agents-do).

## Five building blocks

| Building block | What it is | Read next |
|---|---|---|
| **Onedata** | Federated data management: one namespace over storage owned by many organisations, reached through POSIX, S3, REST, Python and MCP. In production (TRL 9) in EGI and EOSC; the data layer of EOSC Node Poland and SPICE. | [Overview](onedata/OVERVIEW.md) · [Case studies](onedata/CASE-STUDIES.md) · [Glossary](onedata/GLOSSARY.md) · [Papers](onedata/BIBLIOGRAPHY.md) |
| **ACK Cyfronet AGH** | The longest-operating supercomputing centre in Poland. It offers GPU supercomputers that train Polish LLMs, the Gaia EuroHPC AI Factory, hosted LLMs, and cloud and storage, and it runs EOSC Node Poland's operations. | [Overview](cyfronet/OVERVIEW.md) · [Case studies](cyfronet/CASE-STUDIES.md) · [Glossary](cyfronet/GLOSSARY.md) |
| **Runtime prediction and digital twins** | A learned runtime predictor in the job broker of CERN's ALICE Grid. Predictors and a simulator for task placement on the continuum. Digital twins of pipeline execution. | [Overview](prediction-digital-twins/OVERVIEW.md) · [Case studies](prediction-digital-twins/CASE-STUDIES.md) · [Glossary](prediction-digital-twins/GLOSSARY.md) · [Papers](prediction-digital-twins/BIBLIOGRAPHY.md) |
| **HyperFlow workflows** | An open-source workflow engine, developed since 2012, for Kubernetes, clouds and serverless platforms. With it, LLM agents turn research questions into running workflows. | [Overview](workflows-hyperflow/OVERVIEW.md) · [Case studies](workflows-hyperflow/CASE-STUDIES.md) · [Glossary](workflows-hyperflow/GLOSSARY.md) · [Papers](workflows-hyperflow/BIBLIOGRAPHY.md) |
| **Agentic AI engineering (MACF)** | Fleets of specialised LLM agents (science, code, writing, DevOps, cloud and HPC agents) that divide complex work by specialisation. They coordinate through GitHub and work across the popular harnesses and model families. They produced our 2026 studies. | [Overview](agentic-ai-macf/OVERVIEW.md) · [Case studies](agentic-ai-macf/CASE-STUDIES.md) · [Glossary](agentic-ai-macf/GLOSSARY.md) · [Papers](agentic-ai-macf/BIBLIOGRAPHY.md) |

## Key papers (full texts in the folders)

**The data layer for pipelines and LLM agents**
- *From Data Federation to Agent-Consumable Services: The SPICE Data Layer for Continuum Data Pipelines*, ICSOC 2026 · [PDF](onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)
- *When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements*, ICSOC 2026 · [PDF](onedata/papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf)
- *LLM-agentic access to a federated scientific data layer with Onedata*, PPAM 2026 · [PDF](onedata/papers/2026-ppam-llm-agentic-access-onedata.pdf)
- *Cloud-Native Distributed Data Layer for the Computing Continuum with Integrated Location-Aware Workflows*, CCGrid 2026 Workshops · [PDF](onedata/papers/2026-ccgrid-continuumri-cloud-native-data-layer-location-aware-workflows.pdf)
- *Data Management and I/O Provisioning Across Cloud-Edge Continuum for High-performance Computational Data Pipelines*, ICCS 2026 · [PDF](onedata/papers/2026-iccs-data-management-io-provisioning-cloud-edge-continuum.pdf)

**Onedata in EOSC, cultural heritage and legacy archives**
- *Onedata as Unified Data Namespace for the Polish EOSC Node*, CS3 2026 · [PDF](onedata/papers/2026-cs3-onedata-unified-data-namespace-polish-eosc-node.pdf)
- *Integrated data, metadata, and paradata management system for 3D Digital Cultural Heritage objects*, FGCS 2026 · [PDF](onedata/papers/2026-fgcs-3d-cultural-heritage-data-metadata-paradata-management.pdf)
- *Indexing legacy data-sets for global access and processing in multi-cloud environments*, FGCS 2023 · [PDF](onedata/papers/2023-fgcs-indexing-legacy-data-sets-multi-cloud.pdf)

**Workflows and agentic science automation**
- *From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation*, Euro-Par 2026 · [PDF](workflows-hyperflow/papers/2026-europar-research-question-to-scientific-workflow-agentic-ai.pdf)
- *Towards cloud-native scientific workflow management*, arXiv 2024 · [PDF](workflows-hyperflow/papers/2024-arxiv-towards-cloud-native-scientific-workflow-management.pdf)

**Runtime prediction**
- *Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE*, KU KDM 2026 · [PDF](onedata/papers/2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf)
- *Improving prediction of computational job execution times with machine learning*, CPE 2024 · [DOI](https://doi.org/10.1002/cpe.7905)

**Agentic AI engineering**
- *What Does an Ontology Catch? Curated, LLM-Generated and Data-Derived Ontologies as Checkers of LLM Agents over Knowledge Graphs*, arXiv 2026 · [PDF](agentic-ai-macf/papers/2026-arxiv-what-does-an-ontology-catch.pdf)
- *Exploiting LLM Output Diversity for Troubleshooting Scientific Data Infrastructure*, PP-RAI 2026 · [PDF](agentic-ai-macf/papers/2026-pprai-llm-output-diversity-troubleshooting-scientific-data-infrastructure.pdf)
- *Verify, Abstain, or Amplify: A Field Guide to Confidently-Wrong Agents*, AGNTCon + MCPCon Europe 2026 (talk) · [Slides](agentic-ai-macf/papers/2026-agntcon-verify-abstain-amplify-slides.pdf)

Each folder's `BIBLIOGRAPHY.md` lists the rest, including the wider group's papers. Figures that change over time are not copied here; the files link to where they live.

## Team

Prof. Renata G. Słota, Prof. Bartosz Baliś and Dr Michał Orzechowski (AGH University of Krakow), with ACK Cyfronet AGH and its Onedata team. Competencies, application domains, European project track record and technology readiness: [`TEAM.md`](TEAM.md).

## Contact

Michał Orzechowski, AGH University of Krakow: morzech@agh.edu.pl
