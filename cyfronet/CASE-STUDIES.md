# ACK Cyfronet AGH case studies

Each case study shows what Cyfronet's infrastructure provided in a project or study. Figures are left to the linked pages.

---

## 1. Training Polish large language models on Helios

**Context.** Bielik is a family of Polish language models created through the collaboration of the SpeakLeash Foundation and ACK Cyfronet AGH. PLLuM is another Polish large language model.

**What Cyfronet provided.** Cyfronet provides the resources of its supercomputers, Helios in particular, for training Bielik and PLLuM. Bielik is among the models served to researchers through PLGrid LLM Lab.

**Read more.**
- https://www.cyfronet.pl/en/projects/initiatives/llm

---

## 2. Hosting the SPICE data federation and the agent studies (2025 to 2026)

**Context.** SPICE builds data pipelines across edge and cloud (see `../onedata/CASE-STUDIES.md`, case study 1). In 2026 our group used the SPICE federation to study how LLM agents use a federated data layer.

**What Cyfronet provided.**
- **The federation.** Cyfronet's cloud runs the Polish provider of the SPICE Onedata federation, which works together with a provider in Slovakia.
- **The models.** PLGrid LLM Lab served open-weight models used in the agent benchmark. Its OpenAI-compatible API lets agent harnesses call these models like any other model endpoint.
- **Allocations.** Computing allocations on Cyfronet systems carried the experiments, including allocations from the Gaia AI Factory and the LUMI AI Factory service centre, as the acknowledgements of the papers state.

**Read more.**
- *LLM-agentic access to a federated scientific data layer with Onedata*, PPAM 2026: [PDF](../onedata/papers/2026-ppam-llm-agentic-access-onedata.pdf)
- *When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements*, ICSOC 2026: [PDF](../onedata/papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf)

---

## 3. EGI DataHub: the default data provider of the EGI federation

**Context.** EGI DataHub is the Onedata-based data service of the EGI federation.

**What Cyfronet provided.** Cyfronet operates the default Oneprovider for EGI DataHub. Communities that join DataHub store and replicate data there, next to the providers of other organisations. Users grouped in EGI virtual organisations can also use Cyfronet's computing resources.

**Read more.**
- https://docs.egi.eu/users/data/management/datahub/
- https://www.cyfronet.pl/en/offer/collaboration-within-projects

---

## 4. EUreka3D: hosting a European 3D cultural-heritage data hub (from 2023)

**Context.** EUreka3D and EUreka3D-XR help cultural institutions publish 3D heritage to Europeana (see `../onedata/CASE-STUDIES.md`, case study 5).

**What Cyfronet provided.** The whole platform has been hosted on Cyfronet's OpenStack cloud since the hub went live in 2023: the Onedata services, the automation workflow engine, the 3D viewer and the DataHub service.

**Read more.**
- https://eureka3d.eu/eureka3d-data-hub/
- Project milestones and deliverables: https://eureka3d.eu/deliverables-and-milestones/

---

## 5. EOSC: from the EOSC Portal to EOSC Node Poland

**Context.** Cyfronet has taken part in the European Open Science Cloud since its early projects.

**What Cyfronet provided.**
- **EOSC Portal and Marketplace.** Through EOSC-hub, EOSC Enhance, EOSC Synergy, EOSC Future, FAIRCORE4EOSC and EOSC Beyond, Cyfronet became the provider of the EOSC Portal and developed its Marketplace service, a catalogue of services and documentation shared by EOSC partners.
- **EOSC Node Poland.** Cyfronet is a co-creator of the Polish node of the EOSC Federation. Its tasks are:
  - federating computing and data services;
  - supporting deployments for partners and users;
  - building a bridge between national resources and the European offer.

  Onedata is the node's common data layer.
- **EOSC Data Commons** (2025 to 2028). Cyfronet is a technology provider for data management and resource discovery in federated, heterogeneous environments.

**Read more.**
- https://www.cyfronet.pl/en/projects/initiatives/open-science/eosc
- https://www.cyfronet.pl/en/news/2026/acc-cyfronet-agh-joins-the-eosc-federation
- https://eosc.eu/building-the-eosc-federation/eosc-node-poland/
- https://www.cyfronet.pl/en/projects/international-projects/eosc-data-commons

---

## 6. ALICE at CERN: infrastructure for monitoring data and job traces

**Context.** Our group works with the ALICE Grid team at CERN on monitoring data and job-runtime prediction (see `../prediction-digital-twins/` and `../onedata/CASE-STUDIES.md`, case study 7).

**What Cyfronet provided.** A Kubernetes cluster and storage at Cyfronet collect ALICE job traces streamed from the MonALISA monitoring system. In the architecture presented at CHEP 2024, the monitoring data are stored in Onedata on S3 storage for HPC, cloud and machine-learning use.

**Read more.**
- https://indico.cern.ch/event/1338689/contributions/6010889/

---

## 7. EuroHPC and the European AI Factories

**Context.** Cyfronet coordinates or takes part in several EuroHPC Joint Undertaking initiatives in Poland.

**What Cyfronet provides.**
- **Gaia AI Factory.** Cyfronet coordinates it. Gaia is federated with the PIAST and LUMI AI Factories to form an AI ecosystem in Central Europe.
- **The LUMI AI Factory service centre.** Its activities are open to public users and to companies, with particular attention to start-ups and SMEs.
- **EuroCC.** The National Competence Centre in HPC.
- **Quantum computing.** Access to quantum computing through LUMI-Q, and the national AQUILA project for a hybrid quantum-classical environment.

**Read more.**
- https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/gaia-ai-factory
- https://www.eurohpc-ju.europa.eu/poland-gaia-ai-factory_en
- https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/eurocc
- https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/lumi-q
