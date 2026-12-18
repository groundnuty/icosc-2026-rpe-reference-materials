# Onedata case studies

Each case study gives the context, what Onedata does there, the features and interfaces in use, and where to read more. The most recent come first. Figures (data volumes, object counts, performance) are left to the papers and pages linked; they change, and the linked sources keep them current.

---

## 1. SPICE: the data layer for continuum data pipelines (2025 to 2027)

**Context.** SPICE (Smart Data Pipelines for the Cognitive Compute Continuum) runs from April 2025 to September 2027. It is funded by the European Union NextGenerationEU through the Recovery and Resilience Plan for Slovakia. The coordinator is InterWay a.s. Partners include:
- AGH University of Krakow;
- the Institute of Informatics of the Slovak Academy of Sciences;
- the University of Innsbruck;
- Gradiant;
- MicroStep;
- VUJE;
- the Slovak University of Technology in Bratislava;
- the Slovak Medical University;
- the Slovak Centre for Digital Innovations.

AGH leads the data-management work package. The project builds data pipelines that run across edge devices and clouds. Its pilots cover:
- predictive maintenance of laser-cutting machines;
- power-line risk assessment from LiDAR;
- smart grids;
- federated learning on pituitary MRI;
- histopathology slides.

**What Onedata does.** A federation of Oneproviders, run by project partners at their own sites, is the shared data layer of the project. The pilots' data are stored in it, and the platform reaches the data in several ways:
- **Pipelines:** through an Apache Airflow provider, an fsspec client published on PyPI, and the Oneclient mount.
- **Anonymisation:** a tool works on the data where they are held.
- **Publishing:** a FAIR interface publishes datasets as RO-Crates.
- **Placement:** QoS rules keep replicas where a pipeline runs, and a data-movement predictor prototype places data ahead of the tasks that need them.
- **LLM agents:** the same federation serves agents through the Onedata MCP server (see case study 2).

**Features in use.**
- Airflow;
- Kubernetes, K3s at the edge, and Karmada for multi-cluster deployment;
- Helm and Argo CD (GitOps);
- QoS rules and data-locality information;
- OpenTelemetry metrics from the Python client;
- RO-Crate.

**Read more.**
- Project site: https://spice-platform.eu/
- The ICSOC 2026 project paper *From Data Federation to Agent-Consumable Services: The SPICE Data Layer for Continuum Data Pipelines* ([PDF](papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)): the whole data layer, its two kinds of consumer, and the locality and placement service planned for both.
- *Cloud-Native Distributed Data Layer for the Computing Continuum with Integrated Location-Aware Workflows*, CCGrid 2026 workshops ([PDF](papers/2026-ccgrid-continuumri-cloud-native-data-layer-location-aware-workflows.pdf); https://doi.org/10.1109/CCGridW69005.2026.00049): QoS expressions, pre-staging and data-aware scheduling.
- *Data Management and I/O Provisioning Across Cloud-Edge Continuum for High-performance Computational Data Pipelines*, ICCS 2026 ([PDF](papers/2026-iccs-data-management-io-provisioning-cloud-edge-continuum.pdf); https://doi.org/10.1007/978-3-032-29912-3_42): data management and I/O for SPICE pipelines.
- *Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE*, KU KDM 2026 ([PDF](papers/2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf)).

---

## 2. Data access for LLM agents: the Onedata MCP server (2026)

**Context.** Built and evaluated in 2026 within SPICE, on a live federation with providers in Poland and Slovakia.

**What Onedata does.** The Onedata MCP server lets an LLM agent work with a data federation as a first-class consumer.
- **Curated tools.** The tools are designed for the tasks agents actually do: discover data, read and write data and metadata, query metadata, see block locations, place data with QoS requirements, and run and follow transfers. The PPAM 2026 study derives the tool set from requirements of agent tasks instead of wrapping every REST endpoint as a tool, and evaluates it with execution-based checks on a live federation.
- **Data readiness.** Agents can check, and if needed ensure, that the data an analysis needs are complete and readable at a chosen provider before the analysis starts.
- **Operator control.** Operators decide what an agent can do:
  - a read-only token hides every write tool;
  - an explicit list selects the tools a deployment exposes;
  - each tool call can emit an OpenTelemetry span that continues the client's trace.
- **Completion checked by the data layer.** The ICSOC 2026 research paper adds execution-grounded service-level agreements: an independent verifier, reading the live federation state, decides whether an agent's placement or deletion task was completed by its deadline. The agent's own report does not decide it.

**Features in use.**
- Model Context Protocol (stdio, streamable HTTP), working with desktop and SDK-based MCP clients.
- Onedata REST APIs of Onezone and Oneprovider.
- Tokens with caveats.
- QoS requirements, transfers and block locations.
- OpenTelemetry.
- LLMs from several vendors, including open-weight models served on Cyfronet's PLGrid infrastructure.
- It can run in one MCP host next to the Galaxy MCP server, so an agent can work with data in Onedata and workflows in Galaxy.

**Read more.**
- Code and documentation: https://github.com/groundnuty/onedata-mcp (MIT licence; tool list and per-tool maturity labels in the README).
- How agent fleets built the server and ran these studies: `../agentic-ai-macf/CASE-STUDIES.md`, case studies 2 and 3.
- *LLM-agentic access to a federated scientific data layer with Onedata*, PPAM 2026 ([PDF](papers/2026-ppam-llm-agentic-access-onedata.pdf)); replication package: https://doi.org/10.5281/zenodo.20213326
- *When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements*, ICSOC 2026 ([PDF](papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf); https://doi.org/10.1007/978-981-92-8609-6_14); replication package: https://doi.org/10.5281/zenodo.23000442

---

## 3. EOSC Node Poland and EOSC Data Commons (2025 onwards)

**Context.** EOSC Node Poland is the Polish node of the EOSC Federation. The National Science Centre (NCN) signed the EOSC Federation agreement on its behalf. ACK Cyfronet AGH co-coordinates the node and runs its technical operations. EOSC Data Commons is a Horizon Europe project (April 2025 to March 2028) in which Cyfronet is a technology provider for data management.

**What Onedata does.**
- **In EOSC Node Poland,** Onedata is the common data layer. It brings datasets from different repositories into one namespace without copying them, serves them to analysis environments, and publishes results with persistent identifiers. The node's catalogue then harvests them over OAI-PMH.
- **In EOSC Data Commons,** the work develops Onedata as data and metadata integration middleware. It bridges repositories, execution engines and virtual research environments.

**Features in use.**
- Import by reference;
- the Galaxy integration (see case study 6);
- PIDs and OAI-PMH;
- DataCite and OpenAIRE metadata formats;
- S3 endpoints;
- federated identity.

**Read more.**
- EOSC Node Poland on the EOSC Association site: https://eosc.eu/building-the-eosc-federation/eosc-node-poland/
- Portal: https://eosc.pl
- Cyfronet joins the EOSC Federation (news, February 2026): https://www.cyfronet.pl/en/news/2026/acc-cyfronet-agh-joins-the-eosc-federation
- EOSC Data Commons at Cyfronet: https://www.cyfronet.pl/en/projects/international-projects/eosc-data-commons
- *Onedata as Unified Data Namespace for the Polish EOSC Node*, CS3 2026 ([PDF](papers/2026-cs3-onedata-unified-data-namespace-polish-eosc-node.pdf)).

---

## 4. EGI DataHub: a production federation service of the EGI infrastructure

**Context.** EGI DataHub is the data service of the EGI federation, built on Onedata. Cyfronet operates the default Oneprovider for EGI. It is a core production service in the EGI portfolio.

**What Onedata does.** One Onezone federates provider sites run by different organisations. Research communities create spaces there and replicate data between providers. Their members log in with their community credentials. Data can be open to all, open after registration, or limited to a virtual organisation. Virtual machines and Jupyter notebooks in the EGI cloud read DataHub data directly.

**Features in use.**
- Onezone and Oneprovider federation across organisations;
- EGI Check-in (OpenID Connect, SAML);
- policy-based access;
- replication on demand or by rule;
- POSIX mount, REST and the web interface;
- Jupyter access.

**Read more.**
- Documentation: https://docs.egi.eu/users/data/management/datahub/
- Portal: https://datahub.egi.eu
- Service page: https://www.egi.eu/service/datahub/

---

## 5. EUreka3D and EUreka3D-XR: 3D cultural heritage published to Europeana (2023 to 2026)

**Context.** EUreka3D (Digital Europe Programme, 2023 to 2024) and its follow-up EUreka3D-XR (2025 to 2026) help cultural institutions manage and publish 3D digital heritage. Partners include:
- EGI Foundation;
- ACK Cyfronet AGH;
- Photoconsortium, a Europeana aggregator;
- the UNESCO Chair on Digital Cultural Heritage at the Cyprus University of Technology.

**What Onedata does.** Onedata is the EUreka3D Data Hub, hosted on Cyfronet's OpenStack cloud and run as part of the EGI DataHub infrastructure.
- **Upload.** Content providers log in with their institutional identity and upload 3D models with their metadata and paradata.
- **Processing.** Onedata automation workflows validate the files, extract metadata, produce web-sized versions and map the metadata to the Europeana Data Model.
- **Publication.** Objects receive persistent identifiers and are exposed over OAI-PMH, so Europeana harvests them. A 3D viewer embeds the models in Europeana pages.

**Features in use.**
- Federated authentication and authorisation (EGI Check-in with eduGAIN);
- a metadata form that follows the Europeana Data Model;
- automation workflows on Kubernetes;
- PIDs;
- OAI-PMH;
- Deployment on Cyfronet's OpenStack cloud.

**Read more.**
- Data Hub page: https://eureka3d.eu/eureka3d-data-hub/
- Project deliverables: https://eureka3d.eu/deliverables-and-milestones/
- *Integrated data, metadata, and paradata management system for 3D Digital Cultural Heritage objects: Workflow automation, federated authentication, and publication*, Future Generation Computer Systems 2026 ([PDF](papers/2026-fgcs-3d-cultural-heritage-data-metadata-paradata-management.pdf); https://doi.org/10.1016/j.future.2025.107964; also arXiv 2610.38585).
- *Cultural Heritage 3D Object Management with Integrated Automation Workflows*, PPAM 2024 ([PDF](papers/2024-ppam-cultural-heritage-3d-object-management-automation-workflows.pdf)).

---

## 6. EuroScienceGateway and Galaxy: Onedata inside a workflow platform (2023 onwards)

**Context.** EuroScienceGateway is a Horizon Europe project that builds a European infrastructure for Galaxy workflows. The Onedata team built Galaxy's Onedata integration in this project. The integration is now part of Galaxy and offered on usegalaxy.eu.

**What Onedata does.**
- **Two Galaxy integrations:**
  - A file source plugin imports and exports data between Galaxy and Onedata. Dataset resolution is deferred, so data are not transferred twice.
  - An object store makes Onedata the storage for Galaxy's own datasets.

  Users can bring their own storage or their own data through templates.
- **Reuse in EOSC Node Poland.** The same integration serves EOSC-PL users. Data from sources such as the European Environment Agency and the Polish eCUDO platform are imported by reference into one Onedata space and analysed with Galaxy EU workflows. The results are published with automatically minted PIDs or DOIs, harvested over OAI-PMH into the EOSC-PL catalogue, with provenance records as RO-Crate.

**Features in use.**
- Galaxy (file source and object store);
- Pulsar;
- REST and OnedataFS;
- OAI-PMH;
- RO-Crate;
- DataCite and OpenAIRE metadata formats.

**Read more.**
- Galaxy Training Network tutorial written by the Onedata team: https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/onedata-getting-started/tutorial.html
- EuroScienceGateway: https://galaxyproject.org/projects/esg/

---

## 7. ALICE at CERN: monitoring data in Onedata (2024 onwards)

**Context.** Work with the ALICE Grid team at CERN, presented at CHEP 2024. ALICE is one of the large experiments at the CERN Large Hadron Collider. Its Grid runs jobs at computing sites around the world.

**What Onedata does.** A pipeline live-streams ALICE monitoring data from MonALISA and stores it in Onedata on S3 storage. Onedata is the data plane:
- HPC and cloud jobs read the data through POSIX;
- MLOps systems read them through S3 or REST;
- Onedata transfers and caches data where a task runs, and archives them for the long term.

The same collaboration produced the runtime predictor used by the ALICE Grid job broker (see `../prediction-digital-twins/`).

**Features in use.**
- S3 storage back-end;
- POSIX, S3 and REST access;
- transparent transfer and caching;
- hierarchical organisation with metadata annotation.

**Read more.**
- CHEP 2024 contribution *Distributed management and processing of ALICE monitoring data with Onedata*: https://indico.cern.ch/event/1338689/contributions/6010889/

---

## 8. KRONIK@: a national repository of cultural collections (public since 2022)

**Context.** KRONIK@ (Krajowe Repozytorium Obiektów Nauki i Kultury, the National Repository of Science and Culture Objects) is a Polish national portal for museum and archive collections, run for the Ministry of Digital Affairs. Its implementation used Onedata as the data-management layer.

**What Onedata does.**
- **Indexing in place.** Legacy collections of national cultural institutions were indexed into Onedata where they lay, on existing NFS storage, without copying.
- **Access and availability.** The collections are exposed through an S3 interface for processing software, and kept highly available across two data centres. Each centre has its own Oneprovider and Ceph storage, and replication runs while users keep working.
- **Processing.** Processing such as image compression and metadata extraction runs on Kubernetes.

**Features in use.**
- Import of legacy NFS storage in place;
- the S3 interface (OneS3);
- Ceph;
- two-site replication;
- Kubernetes processing;
- metadata indexing.

**Read more.**
- *Indexing legacy data-sets for global access and processing in multi-cloud environments*, Future Generation Computer Systems 2023 ([PDF](papers/2023-fgcs-indexing-legacy-data-sets-multi-cloud.pdf); https://doi.org/10.1016/j.future.2023.05.024). The paper describes the architecture and the evaluation; it does not name the portal. Its predecessor, *Global Access to Legacy Data-Sets in Multi-Cloud Applications with Onedata* (PPAM 2022), is also in [PDF](papers/2022-ppam-global-access-legacy-data-sets-multi-cloud-onedata.pdf).
- The team's CS3 2024 presentation shows this use case ("processing of large museal datasets"): https://indico.cern.ch/event/1332413/contributions/5749453/attachments/2818951/4922113/onedata-michal-orzechowski-cs3_2024.pdf
- Ministry page: https://www.gov.pl/cyfryzacja/kronik-krajowe-repozytorium-obiektow-nauki-i-kultury

---

## 9. Hybrid-cloud scientific workflows with HyperFlow (2019 to 2021)

**Context.** The first use case in the team's presentations. The 2019 paper was co-financed by the eXtreme DataCloud and EOSC-hub projects.

**What Onedata does.** HyperFlow workflows ran across two Kubernetes clouds with Onedata as the data plane. Workflow tasks read data through Oneclient POSIX mounts. Onedata replicated data between clouds on demand and at block level, so only the parts of a file that a remote job read were transferred. The demonstration used a genomics workflow (SoyKB). The follow-up work added cloud bursting: a workflow starts in a private cloud and overflows into a public one, and its data stay reachable in both.

**Features in use.**
- POSIX mounts for software with unknown access patterns;
- block-level on-demand replication;
- Kubernetes;
- OpenStack, AWS and EGI Cloud test beds;
- Ansible and Terraform automation.

**Read more.**
- *Transparent Data Access for Scientific Workflows Across Clouds*, Euro-Par 2019 Workshops ([PDF](../workflows-hyperflow/papers/2019-europar-ws-transparent-data-access-scientific-workflows-across-clouds.pdf); https://doi.org/10.1007/978-3-030-48340-1_62)
- *Scientific Workflow Management on Hybrid Clouds with Cloud Bursting and Transparent Data Access*, ICCS 2021: https://doi.org/10.1007/978-3-030-77961-0_21
- `../workflows-hyperflow/`

---

## 10. European projects from 2015 to 2023

Onedata has been the data layer of a series of European projects. The team's yearly CS3 workshop abstracts record the role it played in each.

| Abstract year | Projects named | Role of Onedata, in the team's words |
|---|---|---|
| 2017 | INDIGO-DataCloud (H2020, 2015 to 2017), EGI-Engage (H2020) | "federated data access solution, aggregating computing centres and infrastructures"; the basis of the EGI Open Data Platform, with metadata editing, DOI registration and OAI-PMH discovery |
| 2019 | Helix Nebula Science Cloud, eXtreme DataCloud, PLGrid, EOSC Pilot, EOSC-hub | "data transparency layer for computation deployed on hybrid-clouds"; in EOSC-hub also the basis of the EGI Open Data Platform |
| 2020 and 2021 | EOSC-hub, eXtreme DataCloud, PRACE-5IP, EOSC-Synergy, ARCHIVER | data layer for hybrid clouds; Jupyter integration (OnedataFS); scalable metadata processing with OpenFaaS |
| 2022 and 2023 | EGI-ACE, PRACE-6IP, FindR | data processing automation in containerised hybrid clouds; workflows for data preservation; function-as-a-service data processing |

The team's public abstracts also name Onedata as the data layer in **DOME** and **interTwin** (CHEP 2024: https://indico.cern.ch/event/1338689/contributions/6010889/).

**Read more.**
- The CS3 abstracts, one per year, on Indico, for example 2019: https://indico.cern.ch/event/726040/contributions/3252063/ and 2021: https://indico.cern.ch/event/970232/contributions/4177993/
- Project records on CORDIS, for example INDIGO-DataCloud: https://cordis.europa.eu/project/id/653549
- The Onedata team's publications (Zotero group): https://www.zotero.org/groups/6740536/onedata/collections/QZBVXFBB/collection
