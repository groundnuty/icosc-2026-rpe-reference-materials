# ACK Cyfronet AGH glossary

This glossary explains the systems, services, programmes, standards and organisations around ACK Cyfronet AGH (Academic Computer Centre Cyfronet AGH), the computing centre of AGH University of Krakow that runs national HPC, cloud and storage, leads the PLGrid Consortium and coordinates Poland's Gaia AI Factory, grouped as Concepts, Standards and interfaces, Software and components, Infrastructures and services, Projects and initiatives, and Organisations. All links were checked on 16 December 2026 (links marked "(blocks automated access)" exist but refuse scripted requests), and sizes, counts, rankings and budgets are left out on purpose and replaced by a link to the page where the current value lives.

## Concepts

**AI Factory** (EuroHPC AI Factory): a European hub that combines AI-oriented supercomputing capacity, data and training or support services for industry, research and public bodies. The EuroHPC Joint Undertaking provides access to the computing time and services of the AI Factories, with separate access modes for science, collaborative EU projects and industrial innovation.
*Why it matters here:* Cyfronet coordinates Gaia, the Polish AI Factory, and runs the Polish service centre of the LUMI AI Factory; both give a consortium a route to AI compute and expert support.
*Read more:* [AI Factories (European Commission)](https://digital-strategy.ec.europa.eu/en/policies/ai-factories) · [AI Factories access modes (EuroHPC JU)](https://www.eurohpc-ju.europa.eu/ai-factories/ai-factories-access-modes_en) · [Gaia AI Factory (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/gaia-ai-factory)

**Computational grant** (PLGrid grant): the allocation through which PLGrid resources are used, applied for in the PLGrid Portal and sized by reviewers. Use for the needs of Polish science within the grant system is free of charge, other uses are possible on commercial terms, and publications that use the resources carry a PLGrid acknowledgement.
*Why it matters here:* enterprises and public administration units can also use PLGrid, Cyfronet's page on collaboration within projects names the PLGrid helpdesk as the contact for joint initiatives, and the same grant mechanism pays for hosted LLM inference through credits.
*Read more:* [How to use the resources (Cyfronet)](https://www.cyfronet.pl/en/offer/how-to-use-the-resources) · [PLGrid Portal](https://portal.plgrid.pl/) · [Collaboration within projects (Cyfronet)](https://www.cyfronet.pl/en/offer/collaboration-within-projects)

**Green500**: a list that ranks supercomputers by energy efficiency, published alongside the TOP500.
*Why it matters here:* Cyfronet reports the Green500 positions of its systems on its own pages, and Helios's place on the list is on Cyfronet's [Green500 page](https://www.cyfronet.pl/en/supercomputers/green500).
*Read more:* [Green500 list](https://www.top500.org/lists/green500/) · [Green500 (Wikipedia)](https://en.wikipedia.org/wiki/Green500)

**High-performance computing (HPC)**: the use of supercomputers and tightly coupled clusters for large simulations, data analysis and AI training that a single workstation cannot run.
*Why it matters here:* HPC is Cyfronet's core service, offered to Polish science through PLGrid and to industry through the National Competence Centre.
*Read more:* [Our supercomputers (Cyfronet)](https://www.cyfronet.pl/en/supercomputers/our-supercomputers) · [High-performance computing (Wikipedia)](https://en.wikipedia.org/wiki/High-performance_computing)

**Hybrid quantum-classical computing (HQCC)**: computing that couples quantum processors with classical supercomputers in one environment.
*Why it matters here:* the national project AQUILA, led by Cyfronet, builds an HQCC environment, and Polish users reach a quantum computer through LUMI-Q.
*Read more:* [AQUILA (Cyfronet)](https://www.cyfronet.pl/en/projects/national-projects/aquila) · [LUMI-Q (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/lumi-q) · [Quantum computing (Wikipedia)](https://en.wikipedia.org/wiki/Quantum_computing)

**LLM inference**: the step in which a trained language model processes new input and produces output, as in a chatbot. It can run on local resources or on a remote server; PLGrid's hosted service runs the model instances on a supercomputer.
*Why it matters here:* agents and workflows that need a language model can call one through a hosted service on PLGrid instead of running their own model server.
*Read more:* [PLGrid Forge guide (inference explained)](https://guide.plgrid.pl/en/integrated-platforms/plgrid_forge) · [Large language model (Wikipedia)](https://en.wikipedia.org/wiki/Large_language_model)

**Retrieval-augmented generation (RAG)**: a technique in which a language model answers using passages retrieved from a document collection, so that it can work with material it was not trained on.
*Why it matters here:* the file-search function of LokAI is described by Cyfronet as RAG, with users uploading their own documents for analysis.
*Read more:* [LokAI announcement (Cyfronet)](https://www.cyfronet.pl/en/news/2026/lokai-service-within-the-lumi-ai-factory-project) · [Retrieval-augmented generation (Wikipedia)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)

**TOP500**: a twice-yearly list that ranks supercomputers by performance on a standard benchmark.
*Why it matters here:* Cyfronet systems appear on the list, and Helios's place on the TOP500 is on Cyfronet's [TOP500 page](https://www.cyfronet.pl/en/supercomputers/top500).
*Read more:* [TOP500 lists](https://top500.org/lists/top500/) · [TOP500 (Wikipedia)](https://en.wikipedia.org/wiki/TOP500)

## Standards and interfaces

**ISO/IEC 27001**: the international standard for information security management systems.
*Why it matters here:* Cyfronet holds a certificate of compliance with PN-EN ISO/IEC 27001:2023-08, from an audit on 30 December 2024, which a partner can cite for security due diligence.
*Read more:* [ISO 27001 certificate (Cyfronet)](https://www.cyfronet.pl/en/about-us/iso) · [ISO/IEC 27001 (Wikipedia)](https://en.wikipedia.org/wiki/ISO/IEC_27001)

**OpenAI-compatible API**: the request and response format of the OpenAI API, which many tools and libraries implement so that they can talk to different model servers.
*Why it matters here:* the PLGrid LLM Lab service is compatible with the OpenAI API, so standard AI libraries and tools can be pointed at models served on Cyfronet's supercomputers.
*Read more:* [PLGrid Forge guide](https://guide.plgrid.pl/en/integrated-platforms/plgrid_forge) · [OpenAI API reference (chat)](https://platform.openai.com/docs/api-reference/chat)

**S3 API**: the object-storage interface introduced by Amazon S3, in which data live as objects in buckets.
*Why it matters here:* Cyfronet's Object Storage service has an interface compatible with the Amazon S3 API, so S3 tools work against it and Onedata can use S3 storage as a backend.
*Read more:* [Cloud computing and Object Storage (Cyfronet)](https://www.cyfronet.pl/en/offer/cloud-computing) · [Amazon S3 API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html)

**TISAX** (Trusted Information Security Assessment Exchange): an information-security assessment and exchange mechanism used in the automotive industry, administered by the ENX Association.
*Why it matters here:* Cyfronet has a positive TISAX assessment result, which is relevant to automotive partners.
*Read more:* [TISAX label (Cyfronet)](https://www.cyfronet.pl/en/about-us/tisax) · [TISAX (ENX)](https://enx.com/en-US/TISAX/)

## Software and components

**Bielik**: a family of open Polish language models created by the SpeakLeash Foundation together with ACC Cyfronet AGH. Cyfronet provides supercomputer resources, in particular Helios, for training it, and scientists at Polish institutions can use it through the PLGrid Portal.
*Why it matters here:* it is an example of a language model trained on Cyfronet infrastructure and available to researchers as a hosted service.
*Read more:* [Polish LLMs (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/llm) · [Bielik.ai](https://bielik.ai/) · [SpeakLeash on Hugging Face](https://huggingface.co/speakleash)

**NVIDIA GH200 Grace Hopper Superchip**: an NVIDIA processor that joins a CPU and a GPU in one package for large AI and HPC workloads.
*Why it matters here:* the GPU partition of Helios is equipped with GH200 superchips; see Cyfronet's [supercomputers page](https://www.cyfronet.pl/en/supercomputers/our-supercomputers) for the current configuration.
*Read more:* [NVIDIA GH200](https://www.nvidia.com/en-us/data-center/grace-hopper-superchip/) · [Helios documentation](https://docs.hpc.cyfronet.pl/supercomputers/helios/)

**Onedata**: the open-source federated data-management platform, started in 2013 and implemented by the team at ACK Cyfronet AGH; Cyfronet's laboratories page calls it the "flagship product" of the Laboratory of Cloud Technologies.
*Why it matters here:* it is the data layer behind EGI DataHub (where Cyfronet operates a default Oneprovider), EOSC Node Poland and SPICE; see the Onedata glossary for its components and projects.
*Read more:* [onedata.org](https://onedata.org/) · [Cyfronet laboratories](https://www.cyfronet.pl/en/about-us/laboratories)

**OpenStack**: an open-source platform for building private and public clouds from virtual machines, storage and networking.
*Why it matters here:* Cyfronet's cloud is an OpenStack cloud, which offers several virtual machine types and operating systems, extra POSIX disk resources and S3 object storage.
*Read more:* [Cloud computing (Cyfronet)](https://www.cyfronet.pl/en/offer/cloud-computing) · [OpenStack](https://www.openstack.org/)

**PLLuM** (Polish Large Language Model): a family of open Polish language models developed at the request of the Ministry of Digitization, as Cyfronet's page puts it. Cyfronet joined the HIVE consortium, the continuation of the PLLuM consortium, in 2025 and provides Helios resources for training.
*Why it matters here:* it is a second Polish model family, next to Bielik, that is trained on Cyfronet systems.
*Read more:* [Polish LLMs (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/llm) · [PLLuM](https://pllum.org.pl/) · [PLLuM models on Hugging Face](https://huggingface.co/CYFRAGOVPL)

**Slurm**: an open-source workload manager that schedules batch jobs on HPC clusters.
*Why it matters here:* Helios uses Slurm for job submission, so workflow engines and agents that run jobs there submit them through Slurm partitions.
*Read more:* [Helios documentation](https://docs.hpc.cyfronet.pl/supercomputers/helios/) · [Slurm documentation](https://slurm.schedmd.com/documentation.html)

## Infrastructures and services

**Ares**: a Cyfronet supercomputer built from Intel Xeon processors, with some nodes carrying NVIDIA V100 GPUs.
*Why it matters here:* it is one of the national HPC systems reached through PLGrid.
*Read more:* [Our supercomputers (Cyfronet)](https://www.cyfronet.pl/en/supercomputers/our-supercomputers) · [Ares documentation](https://docs.hpc.cyfronet.pl/supercomputers/ares/)

**Athena**: a Cyfronet supercomputer built from AMD EPYC processors and NVIDIA A100 GPUs, with a flash-based storage subsystem, used for classical HPC and for AI and machine-learning work.
*Why it matters here:* Cyfronet's AI offer lists Athena's NVIDIA A100 GPUs, next to Helios, among its HPC clusters for AI work.
*Read more:* [Our supercomputers (Cyfronet)](https://www.cyfronet.pl/en/supercomputers/our-supercomputers) · [Athena documentation](https://docs.hpc.cyfronet.pl/supercomputers/athena/)

**Cyfronet cloud and Object Storage**: an OpenStack cloud with virtual machines, attachable POSIX disk resources, and an S3-compatible object storage service that is reachable from the public network.
*Why it matters here:* Cyfronet is the responsible partner for the EUreka3D services and resource hub reports and for the milestone that declared the EUreka3D infrastructure operational (31 March 2023), and it operates a default Oneprovider of EGI DataHub.
*Read more:* [Cloud computing (Cyfronet)](https://www.cyfronet.pl/en/offer/cloud-computing) · [EUreka3D project reports](https://eureka3d.eu/deliverables-and-milestones/) · [EGI DataHub documentation](https://docs.egi.eu/users/data/management/datahub/)

**Cyfronet data storage and RODBUK**: disk storage for supercomputer users with backups and snapshots to tape libraries, a Nextcloud service, and technical implementation of RODBUK, an open research data repository.
*Why it matters here:* the EOSC Node Poland presentation lists RODBUK and Onedata among the node's resources.
*Read more:* [Data storage (Cyfronet)](https://www.cyfronet.pl/en/offer/data-storage) · [RODBUK](https://rodbuk.pl) · [Nextcloud](https://nextcloud.com/)

**EOSC Node Poland** (Cyfronet's roles): Cyfronet is one of the coordinating organisations of the Polish node and holds the Technical Operation Manager, Deputy Operations Manager and Technical Architecture Manager roles. Under the node agreement of February 2026 its tasks are federating computing and data services, supporting deployments for partners and users, and bridging national resources and the European offer.
*Why it matters here:* it is the route by which Cyfronet's compute, storage and Onedata-based data services are offered into the EOSC Federation.
*Read more:* [EOSC Node Poland (EOSC Association)](https://eosc.eu/building-the-eosc-federation/eosc-node-poland/) · [Cyfronet joins the EOSC Federation](https://www.cyfronet.pl/en/news/2026/acc-cyfronet-agh-joins-the-eosc-federation) · [eosc.pl](https://eosc.pl/)

**EOSC Portal and Marketplace**: the meeting point between providers of scientific services and researchers in EOSC, with a catalogue of services and documentation. Cyfronet's page says its team became the portal provider and developed the Marketplace service, within EU projects that began with EOSC-hub.
*Why it matters here:* it shows Cyfronet's experience of building a pan-European service catalogue, relevant to proposals on EOSC and marketplaces.
*Read more:* [EOSC at Cyfronet](https://www.cyfronet.pl/en/projects/initiatives/open-science/eosc) · [EOSC EU Node](https://open-science-cloud.ec.europa.eu/)

**Faeton**: a technology cluster at Cyfronet for trying out new technologies, in particular storage-class memory, and for running applications in a high-performance, highly secure cloud environment. Access is requested through the PLGrid helpdesk.
*Why it matters here:* it is where Cyfronet tries early-stage technologies, such as storage-class memory, with the applications of Polish scientists and enterprises.
*Read more:* [Our supercomputers (Cyfronet)](https://www.cyfronet.pl/en/supercomputers/our-supercomputers)

**Gaia AI Factory** (Gaia AIF): Poland's EuroHPC AI Factory, coordinated by ACC Cyfronet AGH with a national consortium, to provide an AI-optimised supercomputer, data access, training and a talent programme, with language models, healthcare and space as key sectors. The project runs from 1 May 2026 to 30 April 2029, was inaugurated on 12 May 2026 and is federated with PIAST AI in Poznań and LUMI AI in Finland.
*Why it matters here:* it is the planned route to AI compute and AI-Factory services for projects in Poland, with access to be provided within PLGrid once the computer is installed and running.
*Read more:* [Gaia AI Factory (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/gaia-ai-factory) · [Gaia AI Factory (EuroHPC JU)](https://www.eurohpc-ju.europa.eu/poland-gaia-ai-factory_en) · [Gaia project site](https://gaia.plgrid.pl)

**Helios**: Cyfronet's HPE Cray EX4000 supercomputer, with a CPU partition, a GPU partition of NVIDIA GH200 superchips and an interactive partition with NVIDIA H100 accelerators, a Lustre storage system and a Slingshot network. It was built within a national operational programme, so its computing power can also be used commercially by the economy, and it is used to train the Polish language models Bielik and PLLuM.
*Why it matters here:* it is the national system for AI and HPC work reached through PLGrid grants, and its positions on the lists are on Cyfronet's [Green500 page](https://www.cyfronet.pl/en/supercomputers/green500) and [TOP500 page](https://www.cyfronet.pl/en/supercomputers/top500).
*Read more:* [Our supercomputers (Cyfronet)](https://www.cyfronet.pl/en/supercomputers/our-supercomputers) · [Helios documentation](https://docs.hpc.cyfronet.pl/supercomputers/helios/)

**LokAI**: a virtual AI assistant for science, launched by Cyfronet on 23 April 2026 and integrated into the PLGrid environment as Poland's contribution to the LUMI AI Factory. Response generation, document analysis and model inference all run inside Cyfronet's infrastructure; it offers three models and a file-search (RAG) function.
*Why it matters here:* it is a hosted assistant whose processing stays inside Cyfronet's infrastructure, aimed mainly at scientists using PLGrid and open to SMEs and public administration entities within proof-of-concept projects.
*Read more:* [LokAI announcement (Cyfronet)](https://www.cyfronet.pl/en/news/2026/lokai-service-within-the-lumi-ai-factory-project)

**LUMI**: a pan-European pre-exascale supercomputer located in CSC's data centre in Kajaani, Finland, and hosted by the LUMI consortium. Cyfronet coordinates Poland's activities in the consortium, so that Polish researchers can access it through PLGrid.
*Why it matters here:* it is a European route to supercomputing for Polish partners, next to the national systems.
*Read more:* [About LUMI](https://www.lumi-supercomputer.eu/about-lumi/) · [EuroHPC JU at Cyfronet](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju)

**LUMI AI Factory and LAIF Service Center**: the LUMI AI Factory is an AI innovation centre headquartered at CSC in Kajaani, Finland, with satellite hubs in partner countries; it offers access to LUMI and its successor, coworking spaces, "Datasets-as-a-Service" and expert support. Cyfronet runs the Polish LAIF Service Center, a project that runs from 1 March 2025 to 29 February 2028, through which Polish scientists and entrepreneurs reach LUMI-AI resources via PLGrid.
*Why it matters here:* it is an AI-Factory route that is already open to public users and to start-ups and SMEs.
*Read more:* [LUMI AI Factory (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/lumi-ai) · [LAIF Service Center (Cyfronet)](https://www.cyfronet.pl/en/projects/international-projects/laif-service-center) · [LUMI AI Factory](https://lumi-ai-factory.eu/)

**LUMI-Q** (VLQ quantum computer): a quantum computer installed in Ostrava, Czechia, at the IT4Innovations National Supercomputing Center and intended for all countries of the LUMI-Q consortium. Cyfronet is one of two national partners, and Poland's contribution lets Polish scientists use it.
*Why it matters here:* it gives Polish projects access to quantum hardware, relevant to hybrid quantum-classical work such as AQUILA.
*Read more:* [LUMI-Q (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/lumi-q)

**PLGrid infrastructure** (PLGrid Portal and PLGrid Guide): the national computing infrastructure for science that consolidates the resources of Polish centres, with Cyfronet as organiser and leader. Users register and apply for grants in the PLGrid Portal, find documentation in the PLGrid Guide, and get support through a helpdesk.
*Why it matters here:* it is the single entry point to Cyfronet's HPC, cloud, storage and AI services, and future access to Gaia and LUMI-AI is planned through it.
*Read more:* [PLGrid infrastructure (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/plgrid) · [PLGrid Portal](https://portal.plgrid.pl/) · [PLGrid Guide](https://guide.plgrid.pl/)

**PLGrid LLM Lab** (also PLGrid Forge): a service at llmlab.plgrid.pl for inference, credit and API-key management and model access within a grant, using PLGrid supercomputers; Cyfronet's pages call it LLM Lab and the PLGrid guide calls it Forge. It serves language, embedding and vision-language models, charges credits per token against the grant with limits per team member and per key, and the guide states that PLGrid administrators cannot see the content of requests or responses.
*Why it matters here:* its OpenAI-compatible API lets agent frameworks and MCP clients use models served on an academic provider.
*Read more:* [PLGrid Forge guide](https://guide.plgrid.pl/en/integrated-platforms/plgrid_forge) · [LLM Lab platform](https://llmlab.plgrid.pl) · [AI services (Cyfronet)](https://www.cyfronet.pl/en/offer/our-ai-resources)

## Projects and initiatives

**AQUILA**: the national project "National Supercomputing Infrastructure for EuroHPC – AQUILA", led by Cyfronet, running from 1 November 2026 to 31 December 2029, to develop a research infrastructure based on HPC and quantum technologies, including a hybrid quantum-classical environment.
*Why it matters here:* it extends the national HPC infrastructure with quantum computing.
*Read more:* [AQUILA (Cyfronet)](https://www.cyfronet.pl/en/projects/national-projects/aquila)

**DOME** (Distributed Open Marketplace for Europe): an EU project on a marketplace for cloud and edge services, with Cyfronet as partner, running from 1 January 2023 to 31 December 2026 according to Cyfronet's page. The Onedata team lists it among Onedata deployments.
*Why it matters here:* Cyfronet is a partner in the project; see the Onedata glossary for the Onedata link.
*Read more:* [DOME (Cyfronet)](https://www.cyfronet.pl/en/projects/international-projects/dome) · [DOME marketplace](https://dome-marketplace.eu/)

**EOSC Data Commons**: a Horizon Europe project (1 April 2025 to 31 March 2028) on services for data discovery, access, sharing and reuse across the EOSC Federation, in which Cyfronet is a technology provider and expert in data management and resource search in federated, heterogeneous environments.
*Why it matters here:* it is the project where Cyfronet's data-management expertise is applied at EOSC level.
*Read more:* [EOSC Data Commons (Cyfronet)](https://www.cyfronet.pl/en/projects/international-projects/eosc-data-commons) · [Project site](https://www.eosc-data-commons.eu/)

**EuroCC Poland** (National Competence Centre in HPC): the Polish member of the EuroCC network of National Competence Centres created within EuroHPC. It is based on the partners of the PLGrid Consortium and coordinated by Cyfronet, and acts as the contact and access point for HPC for academia, industry and the public sector.
*Why it matters here:* it is the entry point for SMEs and public bodies that need help with HPC and AI adoption.
*Read more:* [EuroCC (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/eurocc) · [EuroCC Poland](https://cc.eurohpc.pl/index.php/en/)

**EuroHPC PL** (National Supercomputing Infrastructure for EuroHPC): the Polish project to build general-purpose infrastructure for large-scale computing, drawing on technologies developed within the EuroHPC Joint Undertaking. Cyfronet's map page lists it under the National Supercomputing Infrastructure for EuroHPC that Cyfronet coordinates.
*Why it matters here:* it is the project named under that national infrastructure on the Polish Research Infrastructure Map.
*Read more:* [EuroHPC PL](https://eurohpc.pl) · [Polish Research Infrastructure Map (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/polish-research-infrastructure-map)

**interTwin**: a Horizon Europe project (1 September 2022 to 31 August 2025) that designed and prototyped an interdisciplinary Digital Twin Engine for science, with Cyfronet as partner. The Onedata team lists it among Onedata deployments.
*Why it matters here:* Cyfronet is a partner in the project; see the Onedata glossary for the Onedata link.
*Read more:* [interTwin (Cyfronet)](https://www.cyfronet.pl/en/projects/international-projects/intertwin) · [interTwin](https://intertwin.eu/) · [CORDIS](https://cordis.europa.eu/project/id/101058386)

**PLGrid ICON** (National Cloud Infrastructure PLGrid for EOSC): a joint initiative of ICM University of Warsaw, ACC Cyfronet AGH and the company WASKO S.A., funded from the National Recovery Plan, to build cloud infrastructure for research under the open-science paradigm, with a focus on data science and AI. It is part of the Polish contribution to EOSC.
*Why it matters here:* the EOSC Node Poland presentation lists ICON (storage and computing) next to Onedata among the node's resources.
*Read more:* [PLGrid ICON](https://plgrid.pl/about-us/plgrid-icon) · [EOSC Node Poland presentation (PDF)](https://eosc.eu/wp-content/uploads/2025/09/03_EOSC_Sl_Tripartite_2025_session2_A.-Pazik-Aybar.pdf)

**Polish Research Infrastructure Map (PMIB)**: the Ministry of Science and Higher Education's list of strategic research infrastructures. Cyfronet, as initiator and coordinator of the PLGrid consortium, submitted the National Supercomputing Infrastructure for EuroHPC and the PLGrid National Cloud Infrastructure for EOSC, entered in August 2026, and belongs to consortia of other listed infrastructures such as EPOS, CTAO, Virgo, PRACE and the National Data Repository.
*Why it matters here:* Cyfronet says that these infrastructures remaining on the map six years after the 2020 list shows the importance of continued funding, as recognised by the Ministry.
*Read more:* [Polish Research Infrastructure Map (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/polish-research-infrastructure-map)

## Organisations

**ACK Cyfronet AGH** (Akademickie Centrum Komputerowe Cyfronet AGH; Academic Computer Centre Cyfronet AGH, ACC Cyfronet AGH): a computing centre established in 1973 and, since 1999, a separate unit of AGH University of Krakow, with the English "ACC" and the Polish-derived "ACK" both used on its pages. It runs national supercomputers, cloud and data storage, organises and leads the PLGrid Consortium and the National Competence Centre in HPC, and works with SMEs and large companies on HPC and AI.
*Why it matters here:* it is the partner that offers compute, storage, AI services and the Onedata team to a consortium.
*Read more:* [Cyfronet: what we do](https://www.cyfronet.pl/en/about-us/what-we-do) · [History of Cyfronet](https://www.cyfronet.pl/en/about-us/history) · [Cyfronet](https://www.cyfronet.pl/en/)

**AGH University of Krakow**: a Polish technical university to which Cyfronet belongs as a separate unit. The Onedata team's slides say that Onedata is developed at AGH University of Krakow and Cyfronet.
*Why it matters here:* the Gaia AI Factory consortium includes Cyfronet and AGH's Faculty of Space Technology, and AGH leads the data-management work package of SPICE.
*Read more:* [AGH University of Krakow](https://www.agh.edu.pl/en/) · [Gaia AI Factory (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/gaia-ai-factory)

**EuroHPC Joint Undertaking (EuroHPC JU)**: a legal and funding entity created in 2018 and located in Luxembourg, through which the EU and participating countries pool resources for European supercomputing, including the AI Factories.
*Why it matters here:* Cyfronet takes part in many EuroHPC projects and coordinates Polish activities in LUMI, EuroCC and Gaia.
*Read more:* [Discover EuroHPC JU](https://www.eurohpc-ju.europa.eu/about/discover-eurohpc-ju_en) · [EuroHPC JU at Cyfronet](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju)

**GÉANT**: the pan-European research and education network that connects national networks such as PIONIER.
*Why it matters here:* Cyfronet describes itself as an essential node of PIONIER, connected to GÉANT, which gives the Polish network its European connection.
*Read more:* [GÉANT](https://geant.org/) (blocks automated access) · [Cyfronet: what we do](https://www.cyfronet.pl/en/about-us/what-we-do)

**Laboratory of Cloud Technologies** (Cyfronet): the Cyfronet team that designs and operates the cloud for science and builds environments for access to distributed data, secure storage and processing in the cloud. Cyfronet's page calls Onedata its "flagship product".
*Why it matters here:* it is the group behind Onedata, and its stated work covers the cloud for science and environments for access to distributed data.
*Read more:* [Cyfronet laboratories](https://www.cyfronet.pl/en/about-us/laboratories) · [onedata.org](https://onedata.org/)

**LUMI consortium**: the group of countries that host the LUMI supercomputer; Poland is a member alongside Finland and other European countries.
*Why it matters here:* Cyfronet coordinates Poland's activities within the consortium.
*Read more:* [LUMI consortium](https://www.lumi-supercomputer.eu/lumi-consortium/) · [About LUMI](https://www.lumi-supercomputer.eu/about-lumi/)

**PIONIER** (Polish Optical Internet consortium): the nationwide network and IT infrastructure that provides services for science in Poland.
*Why it matters here:* Cyfronet describes itself as an essential node of the PIONIER academic network.
*Read more:* [PIONIER (in Polish)](https://pionier.net.pl/) · [Cyfronet: what we do](https://www.cyfronet.pl/en/about-us/what-we-do)

**PLGrid Consortium**: the national consortium of Polish computing centres behind the PLGrid infrastructure, organised and led by Cyfronet. Its partners (ICM, PSNC, WCSS, CI TASK and NCBJ) also form the base of EuroCC Poland.
*Why it matters here:* it is the body through which national computing resources are consolidated, with Cyfronet as its organiser and leader.
*Read more:* [PLGrid infrastructure (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/plgrid) · [EuroCC (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/eurocc)

**SpeakLeash Foundation**: a group of people from companies, research centres and universities who build a Polish text dataset; with ACC Cyfronet AGH it created the Bielik language models.
*Why it matters here:* it is the partner organisation for Bielik.
*Read more:* [SpeakLeash](https://speakleash.org/) · [Polish LLMs (Cyfronet)](https://www.cyfronet.pl/en/projects/initiatives/llm)
