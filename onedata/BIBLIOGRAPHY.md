# Onedata, federated data management and the SPICE data layer: papers

Papers on Onedata, the federated data layer of AGH / ACK Cyfronet, and on how pipelines and LLM agents consume it. The PDFs of entries 1-11 are author versions (camera-ready or Overleaf builds), not publisher PDFs, so that every paper is readable without a paywall. The typeset published versions are reached through the DOI links.

### 1. From Data Federation to Agent-Consumable Services: The SPICE Data Layer for Continuum Data Pipelines

- **Citation:** Michał Orzechowski, Bartosz Baliś, Bartosz Kryza, Renata G. Słota, Łukasz Dutka and Jacek Kitowski. *From Data Federation to Agent-Consumable Services: The SPICE Data Layer for Continuum Data Pipelines*. ICSOC 2026, Research Projects Exhibition track, Łódź, Poland, 1-4 December 2026 (Springer LNCS).
- **Local PDF:** [2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf](papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf) (12 pages)
- **Version:** Camera-ready author version as delivered to the publisher (LNCS layout, 12 pages).
- **Contribution:** Presents the SPICE Onedata federation as a set of services that both pipelines and LLM agents consume (agents through a curated MCP server, with an independent check of service state deciding task completion) and proposes one locality and placement service for the pipeline scheduler and the agents.

### 2. When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements

- **Citation:** Michał Orzechowski, Renata G. Słota and Jacek Kitowski. *When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements*. ICSOC 2026 (research track), Service-Oriented Computing, Springer LNCS, 2026, pp. 197-214.
- **Local PDF:** [2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf](papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf) (16 pages)
- **DOI:** https://doi.org/10.1007/978-981-92-8609-6_14
- **arXiv (extended, 22 pages):** https://arxiv.org/abs/2611.04182
- **Replication package (Zenodo, CC BY 4.0):** https://doi.org/10.5281/zenodo.23000442
- **Version:** Camera-ready author version (16 pages). The typeset proceedings version runs to 18 pages; the arXiv version is a 22-page extended version.
- **Contribution:** Introduces execution-grounded completion contracts: an independent control plane observes a deadline-bound service-state predicate to accept or reject an agent's claim that a task is complete, evaluated on placement and deletion in a live multi-provider data service.

### 3. LLM-agentic access to a federated scientific data layer with Onedata

- **Citation:** Michał Orzechowski, Renata G. Słota, Mikołaj Maślak, Łukasz Dutka and Jacek Kitowski. *LLM-agentic access to a federated scientific data layer with Onedata*. PPAM 2026 (Parallel Processing and Applied Mathematics), Springer LNCS, 2026.
- **Local PDF:** [2026-ppam-llm-agentic-access-onedata.pdf](papers/2026-ppam-llm-agentic-access-onedata.pdf) (15 pages)
- **Replication package (Zenodo, CC BY 4.0; version cited in the paper):** https://doi.org/10.5281/zenodo.20213326
- **Replication package, all versions:** https://doi.org/10.5281/zenodo.20213325
- **Version:** Camera-ready author version (LNCS layout, 15 pages).
- **Contribution:** Derives a curated MCP server for Onedata from explicit requirements, and a multi-LLM testing methodology with execution-based oracles, evaluated with LLMs from several vendors on a live federation with providers in Poland and Slovakia.

### 4. Cloud-Native Distributed Data Layer for the Computing Continuum with Integrated Location-Aware Workflows

- **Citation:** Michał Orzechowski, Łukasz Opioła, Bartosz Kryza, Bartosz Baliś, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Cloud-Native Distributed Data Layer for the Computing Continuum with Integrated Location-Aware Workflows*. 2026 IEEE 26th International Symposium on Cluster, Cloud and Internet Computing Workshops (CCGridW), ContinuumRI workshop, May 2026, pp. 187-194.
- **Local PDF:** [2026-ccgrid-continuumri-cloud-native-data-layer-location-aware-workflows.pdf](papers/2026-ccgrid-continuumri-cloud-native-data-layer-location-aware-workflows.pdf) (8 pages)
- **DOI:** https://doi.org/10.1109/CCGridW69005.2026.00049
- **Version:** Author version in IEEE conference layout (8 pages).
- **Contribution:** Presents Onedata as a distributed data layer for the computing continuum with integrated workflows, location-aware scheduling through declarative QoS expressions, and a GitOps/Infrastructure-as-Code deployment, illustrated by manufacturing, medical-imaging and smart-grid scenarios.

### 5. Integrated data, metadata, and paradata management system for 3D Digital Cultural Heritage objects: Workflow automation, federated authentication, and publication

- **Citation:** Michał Orzechowski, Łukasz Opioła, Ignacio Lamata Martínez, Marinos Ioannides, Panayiotis N. Panayiotou, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Integrated data, metadata, and paradata management system for 3D Digital Cultural Heritage objects: Workflow automation, federated authentication, and publication*. Future Generation Computer Systems 174 (2026), article 107964.
- **Local PDF:** [2026-fgcs-3d-cultural-heritage-data-metadata-paradata-management.pdf](papers/2026-fgcs-3d-cultural-heritage-data-metadata-paradata-management.pdf) (16 pages)
- **DOI:** https://doi.org/10.1016/j.future.2025.107964
- **arXiv (accepted manuscript):** https://arxiv.org/abs/2610.38585
- **Version:** Author version in Elsevier preprint layout (16 pages), the same text as arXiv 2610.38585.
- **Contribution:** A Onedata-based system for 3D cultural heritage objects that combines federated authentication and authorisation, data and metadata management, and an engine for automated workflows, evaluated on digitised 3D objects from upload to publication.

### 6. Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE

- **Citation:** Michał Orzechowski, Piotr Kica, Mikołaj Zasada, Łukasz Opioła, Bartosz Kryza, Jakub Liput, Agnieszka Raczek, Jakub Karczewski, Wojciech Szmelich, Darin Nikolow, Łukasz Dutka, Bartosz Baliś, Renata G. Słota and Jacek Kitowski. *Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE*. KU KDM 2026, eighteenth ACC Cyfronet AGH HPC users conference, Zakopane, 13-15 April 2026, Proceedings (eds. M. Magryś, M. Bubak, R. Pająk, A. Zemła), Kraków: ACC Cyfronet AGH, 2026, pp. 37-38, ISBN 978-83-61433-51-4.
- **Local PDF:** [2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf](papers/2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf) (2 pages)
- **Catalogue record (AGH BaDAP):** https://badap.agh.edu.pl/publikacja/167204
- **Version:** Author's final two-page text (word-processor export), not the typeset proceedings page.
- **Contribution:** Summarises AGH's contributions to SPICE: a Onedata-based smart data management layer with predictive data movement and LLM-based data discovery, and an ML-based pipeline predictor feeding a cognitive mapper for hybrid scheduling.

### 7. Data Management and I/O Provisioning Across Cloud-Edge Continuum for High-performance Computational Data Pipelines

- **Citation:** Bartosz Kryza, Renata Słota, Łukasz Dutka, Jacek Kitowski, Juan Aznar-Poveda, Thomas Fahringer, Ines Ortega-Fernandez, Iago Abad, Stefan Dlugolinsky, Martin Bobak, Ladislav Hluchy, Igor Škrlec and Peter Kišša. *Data Management and I/O Provisioning Across Cloud-Edge Continuum for High-performance Computational Data Pipelines*. Computational Science, ICCS 2026 Workshops, Hamburg, Springer LNCS, 2026, pp. 535-550.
- **Local PDF:** [2026-iccs-data-management-io-provisioning-cloud-edge-continuum.pdf](papers/2026-iccs-data-management-io-provisioning-cloud-edge-continuum.pdf) (15 pages)
- **DOI:** https://doi.org/10.1007/978-3-032-29912-3_42
- **Conference slides (Zenodo, CC BY 4.0):** https://doi.org/10.5281/zenodo.21140145
- **Version:** Camera-ready author version (LNCS layout, 15 pages).
- **Contribution:** Architecture for data management and I/O provisioning across the cloud-edge continuum (federated data management, intelligent placement, continuum-aware orchestration), evaluated on a fibre-laser-cutting pipeline from the SPICE project.

### 8. Onedata as Unified Data Namespace for the Polish EOSC Node

- **Citation:** Michał Orzechowski, Łukasz Opioła and Łukasz Dutka. *Onedata as Unified Data Namespace for the Polish EOSC Node*. CS3 2026, Cloud Storage Synchronization and Sharing workshop (extended abstract).
- **Local PDF:** [2026-cs3-onedata-unified-data-namespace-polish-eosc-node.pdf](papers/2026-cs3-onedata-unified-data-namespace-polish-eosc-node.pdf) (2 pages)
- **Contribution page (Indico):** https://indico.cern.ch/event/1560960/contributions/6903978/
- **Version:** Author version of the two-page extended abstract.
- **Contribution:** Describes Onedata as the common data layer of EOSC Node Poland: import of external datasets by reference, integration with Galaxy EU workflows, and data publishing with DOI minting and metadata harvesting.

### 9. Cultural Heritage 3D Object Management with Integrated Automation Workflows

- **Citation:** Michał Orzechowski, Łukasz Opioła, Ignacio Lamata Martínez, Marinos Ioannides, Panayiotis N. Panayiotou, Renata G. Słota, Łukasz Dutka and Jacek Kitowski. *Cultural Heritage 3D Object Management with Integrated Automation Workflows*. PPAM 2024, Parallel Processing and Applied Mathematics, Springer LNCS, 2025, pp. 315-327.
- **Local PDF:** [2024-ppam-cultural-heritage-3d-object-management-automation-workflows.pdf](papers/2024-ppam-cultural-heritage-3d-object-management-automation-workflows.pdf) (13 pages)
- **DOI:** https://doi.org/10.1007/978-3-031-85697-6_21
- **Version:** Author version (LNCS layout, 13 pages); the conference took place in 2024 and the proceedings appeared in 2025.
- **Contribution:** Conference version of the 3D cultural-heritage work: data and metadata management, federated authentication and integrated automation workflows on Onedata, evaluated on the Lambousa Fishing Boat from data upload to publication.

### 10. Indexing legacy data-sets for global access and processing in multi-cloud environments

- **Citation:** Michał Orzechowski, Michał Wrzeszcz, Bartosz Kryza, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Indexing legacy data-sets for global access and processing in multi-cloud environments*. Future Generation Computer Systems 148 (2023), pp. 150-159.
- **Local PDF:** [2023-fgcs-indexing-legacy-data-sets-multi-cloud.pdf](papers/2023-fgcs-indexing-legacy-data-sets-multi-cloud.pdf) (11 pages)
- **DOI:** https://doi.org/10.1016/j.future.2023.05.024
- **Version:** Author version in Elsevier preprint layout (11 pages).
- **Contribution:** An indexing subsystem that gathers the metadata of legacy data-sets so that a legacy storage system and Onedata can manage the same collections side by side, evaluated by exposing a legacy cultural-data collection to public and commercial clouds.

### 11. Global Access to Legacy Data-Sets in Multi-cloud Applications with Onedata

- **Citation:** Michał Orzechowski, Michał Wrzeszcz, Bartosz Kryza, Jakub Kudzia, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Global Access to Legacy Data-Sets in Multi-cloud Applications with Onedata*. PPAM 2022, Parallel Processing and Applied Mathematics, Springer LNCS, 2023, pp. 305-317.
- **Local PDF:** [2022-ppam-global-access-legacy-data-sets-multi-cloud-onedata.pdf](papers/2022-ppam-global-access-legacy-data-sets-multi-cloud-onedata.pdf) (12 pages)
- **DOI:** https://doi.org/10.1007/978-3-031-30442-2_23
- **Version:** Author camera-ready version (12 pages), as submitted before typesetting.
- **Contribution:** Introduces the indexing subsystem of Onedata that lets a legacy storage system and Onedata manage the same data-sets, evaluated by processing a collection held at a supercomputing centre on a commercial cloud; the FGCS 2023 article above extends it.

## Papers by the wider group

Papers and talks on Onedata by colleagues in the wider AGH and ACK Cyfronet group. All four are open access under CC BY 4.0, and the files below are the open copies.

### 12. Group Membership Management Framework for Decentralized Collaborative Systems

- **Citation:** Łukasz Opioła, Kamil Jarosz, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Group Membership Management Framework for Decentralized Collaborative Systems*. Computer Science 23(4), AGH University of Science and Technology Press, 2022, pp. 521-544.
- **Local PDF:** [2022-csci-group-membership-management-decentralized-collaborative-systems.pdf](papers/2022-csci-group-membership-management-decentralized-collaborative-systems.pdf) (24 pages)
- **DOI:** https://doi.org/10.7494/csci.2022.23.4.4642
- **Version:** Publisher's open-access version of record (CC BY 4.0, 24 pages).
- **Contribution:** Proposes a group membership management framework, inspired by Onedata, that controls access to data assets across autonomous data centres by combining a decentralised knowledge base with an incremental indexing scheme in a peer-to-peer architecture, so that each peer keeps control over whom it cooperates with and exchanges only the information that collaboration requires.

### 13. FaaS Data Processing with Onedata

- **Citation:** Bartosz Kryza, Michał Orzechowski and Łukasz Dutka. *FaaS Data Processing with Onedata*. CS3 2023, Cloud Services for Synchronisation and Sharing, Barcelona, 6-8 March 2023, Book of Abstracts, pp. 39-40.
- **Local PDF:** [2023-cs3-faas-data-processing-with-onedata.pdf](papers/2023-cs3-faas-data-processing-with-onedata.pdf) (2 pages)
- **DOI (whole Book of Abstracts, Zenodo, CC BY 4.0):** https://doi.org/10.5281/zenodo.7628459
- **Version:** Conference abstract; the two pages are printed pages 39-40 of the Book of Abstracts, unmodified, and the first also carries a neighbouring abstract by another author.
- **Contribution:** Describes the workflow execution engine added to Onedata, built on OpenFaaS and Kubernetes, which runs data-processing functions such as metadata extraction and format conversion next to the data with transparent access to distributed storage, and lets users add and share their own functions.

### 14. DataHub: an innovative platform for ingestion, management and publishing of distributed scientific data

- **Citation:** Łukasz Opioła (ACC Cyfronet AGH) and EGI Foundation. *DataHub: an innovative platform for ingestion, management and publishing of distributed scientific data*. EGI webinar, 11 September 2024; slides on Zenodo, 12 September 2024.
- **Local file:** [2024-egi-datahub-webinar-slides.pptx](papers/2024-egi-datahub-webinar-slides.pptx) (PowerPoint, 39 slides)
- **DOI (Zenodo, CC BY 4.0):** https://doi.org/10.5281/zenodo.13753726
- **Webinar recording (YouTube):** https://youtu.be/pmIG_N0627o
- **Version:** Slides as published on Zenodo, unmodified.
- **Contribution:** Presents the latest developments of EGI DataHub, the distributed data access and management platform powered by Onedata, and how it supports the ingestion, management and publishing of scientific data held at providers across Europe.

### 15. Galaxy and OneData integration — managing galaxy data using OneData (BYOD & BYOS)

- **Citation:** Łukasz Opioła. *Galaxy and OneData integration — managing galaxy data using OneData (BYOD & BYOS)*. Slides presented at EGD 2025, 2 October 2025; F1000Research 2025, 14:1099 (slides, not peer reviewed), published 13 October 2025.
- **Local PDF:** [2025-f1000research-galaxy-onedata-integration-slides.pdf](papers/2025-f1000research-galaxy-onedata-integration-slides.pdf) (13 pages)
- **DOI:** https://doi.org/10.7490/f1000research.1120354.1
- **F1000Research page:** https://f1000research.com/slides/14-1099
- **Version:** Open-access slides as published (CC BY 4.0, 13 pages).
- **Contribution:** Shows how Onedata plugs into the Galaxy workflow platform both as a source of user data (bring your own data) and as storage for Galaxy datasets (bring your own storage), and how this lets jobs on the Pulsar compute network be scheduled with knowledge of where the data are located and replicated.

The Onedata team's publications: the Onedata Zotero group, https://www.zotero.org/groups/6740536/onedata/collections/QZBVXFBB/collection
