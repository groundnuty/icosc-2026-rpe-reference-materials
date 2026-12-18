# Onedata glossary

This glossary explains the terms, standards, software, infrastructures and projects around Onedata, the federated data-management platform developed at ACK Cyfronet AGH and AGH University of Krakow, including the SPICE data layer and the Onedata MCP server that gives LLM agents access to a federation, grouped as Concepts, Standards and interfaces, Software and components, Infrastructures and services, Projects and initiatives, and Organisations. All links were checked on 16 December 2026 (links marked "(blocks automated access)" exist but refuse scripted requests), and sizes, counts, rankings and tool counts are left out on purpose and replaced by a link to the page where the current value lives.

## Concepts

**Agent-consumable service**: a data or compute service whose interface is built for an LLM agent as the client. The agent gets tools it can discover and call, answers it can verify, and a completion check that does not rest on the agent's own report.
*Why it matters here:* the Onedata MCP server exposes federation operations (find, read, place and replicate data) as MCP tools, and the execution-grounded SLA work studies how a service confirms that an agent's placement or deletion task is really done.
*Read more:* [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp) · [arXiv abstract of the SLA paper](https://arxiv.org/abs/2611.04182)

**Compute continuum** (also computing continuum, cloud-edge continuum): the view of edge devices, fog nodes and cloud data centres as one range of resources over which workloads and data are placed, instead of separate tiers.
*Why it matters here:* SPICE builds a platform for smart data pipelines across the compute continuum, and its work package 6 supplies the data-management layer for it.
*Read more:* [SPICE: about the project](https://spice-platform.eu/about-us/) · [Navigating the Edge-Cloud Continuum (survey on arXiv)](https://arxiv.org/abs/2506.02003)

**Data federation** (also data fabric): several independent organisations keep their own storage and are joined by a shared identity and namespace layer, so users see one body of data without it being moved to a single site. In Onedata, a zone run by an Onezone service federates the Oneproviders of the member sites.
*Why it matters here:* EGI DataHub is one such zone federating provider sites of the EGI community, SPICE work package 6 designs a decentralised data layer for an open network of autonomous data providers based on Onedata, and the Onedata site describes the platform as a "Sovereign Data Fabric".
*Read more:* [Onedata basic concepts](https://onedata.org/docs/stable/intro/basic-concepts) · [EGI DataHub documentation](https://docs.egi.eu/users/data/management/datahub/) · [onedata.org](https://onedata.org/)

**Data locality**: the choice between moving computation to the data and moving data to the computation, which needs knowing where each piece of data physically sits. Onedata reports, per file, which provider and storage hold which blocks.
*Why it matters here:* SPICE work package 6 aims to optimise the placement and transfer of data, and the Onedata MCP server lets an agent read a file's distribution across providers.
*Read more:* [Onedata data distribution](https://onedata.org/docs/stable/user-guide/data-distribution-and-metrics) · [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**Data readiness**: whether the data an analysis declares are complete and readable at a given provider, and if not, why (still being written, held at another site, in transfer, or only at an unreachable provider). In the Onedata MCP server, one read-only tool checks readiness and one tool brings the data to a provider and keeps them there.
*Why it matters here:* the README defines the answer an agent gets back, either ready or not ready with a reason per group of files, and counts a file as ready only when the provider holds all of it.
*Read more:* [Readiness tools in the README](https://github.com/groundnuty/onedata-mcp) · [Readiness design note](https://github.com/groundnuty/onedata-mcp/blob/HEAD/design/07-readiness-tools.md)

**Data sovereignty**: the principle that an organisation keeps control over where its data are stored and who can use them. In Onedata, each organisation runs its own Oneprovider on its own storage and files stay under its administrative control; the Onezone coordinates identity, memberships and data location but does not hold file contents.
*Why it matters here:* Onedata's documentation presents this as a design property of federations, and SPICE work package 6 calls its data layer trust-driven and decentralised.
*Read more:* [Onedata: data sovereignty](https://onedata.org/docs/stable/intro/data-sovereignty) · [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/) · [Data sovereignty (Wikipedia)](https://en.wikipedia.org/wiki/Data_sovereignty)

**Data space (European common data spaces)**: a sector-specific arrangement of shared data infrastructure and governance rules that lets organisations pool, access and share data under common terms. Not to be confused with a Onedata *space*, which is a data volume.
*Why it matters here:* EOSC is recognised as the Common European Data Space for Research and Innovation, and SPICE task 6.6 plans to integrate the platform with European common data spaces following IDSA and Gaia-X standards.
*Read more:* [Common European data spaces (European Commission)](https://digital-strategy.ec.europa.eu/en/policies/data-spaces) · [Data Spaces Support Centre](https://dssc.eu/) · [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/)

**Data transfer** (replication, migration, eviction): the Onedata operations that change where the blocks of a file live. Replication copies missing blocks to a provider, eviction removes a provider's replica, and migration is replication followed by eviction; remote reads also trigger on-the-fly transfers, and auto-cleaning evicts the least popular replicas when space runs short.
*Why it matters here:* these are the operations behind the replication and transfer tools of the Onedata MCP server, and behind the pre-placement of data for pipelines.
*Read more:* [Onedata data transfers](https://onedata.org/docs/stable/user-guide/data-transfers) · [Onedata glossary](https://onedata.org/docs/stable/glossary) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**Data transparency layer**: the team's phrase in its CS3 workshop abstracts for Onedata's role in hybrid-cloud projects: computations see their data as one filesystem, whatever storage or cloud holds it.
*Why it matters here:* the phrase appears in the Onedata team's abstracts listing the projects where Onedata is used, so it is a good search key for that body of work.
*Read more:* [CS3 2019 abstract](https://indico.cern.ch/event/726040/contributions/3252063/) · [CS3 2024 abstract](https://indico.cern.ch/event/1332413/contributions/5749453/) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**Execution-grounded service-level agreement**: a way to treat task completion as a service-level outcome. An independent control plane watches a deadline-bound predicate over the service's state, admits or refuses the completion claim, and directs recovery, instead of relying on the agent's own report.
*Why it matters here:* the study behind the term evaluates data placement and deletion tasks of LLM agents on a live multi-provider data service, the kind of task the Onedata MCP server offers as tools.
*Read more:* [arXiv: When the Consumer Is an Agent](https://arxiv.org/abs/2611.04182) · [Replication package (Zenodo)](https://doi.org/10.5281/zenodo.23000442)

**FAIR principles** (Findable, Accessible, Interoperable, Reusable): guidelines for making research data easy to find and reuse, by people and by software.
*Why it matters here:* EOSC Node Poland states that it aligns with FAIR and CARE principles, and the Onedata team's CS3 2026 abstract names FAIR compliance as a goal of the EOSC Data Commons work on Onedata.
*Read more:* [GO FAIR: FAIR principles](https://www.gofair.foundation/fair-principles) · [EOSC Node Poland](https://eosc.eu/building-the-eosc-federation/eosc-node-poland/) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**File metadata**: Onedata separates filesystem metadata, kept by the system, from user-defined metadata: extended attributes (key-value pairs compatible with POSIX), JSON documents and RDF documents. All three kinds can exist on the same file.
*Why it matters here:* the Onedata MCP server can read and write all three kinds and can find files whose JSON metadata matches a predicate without a harvester; SPICE task 6.3 uses LLMs for data discovery.
*Read more:* [Onedata metadata](https://onedata.org/docs/stable/user-guide/metadata) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp) · [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/)

**GitOps**: operating infrastructure by keeping its desired state in a git repository and letting an automated agent reconcile the running system with it.
*Why it matters here:* SPICE work package 7 provisions edge-cloud resources with GitOps, using open-source tools such as Cluster API, Crossplane and Karmada, and Onedata publishes Helm charts for deploying zones and providers on Kubernetes.
*Read more:* [OpenGitOps](https://opengitops.dev/) · [SPICE work package 7](https://spice-platform.eu/work-packages/wp7/) · [Onedata Helm charts](https://github.com/onedata/charts)

**Ingestion by reference** (storage import and file registration): Onedata registers files that already sit on a storage backend in a space without copying them; only a metadata entry is created. Import can cover a whole storage or selected files, and can follow changes made directly on the storage.
*Why it matters here:* EOSC Node Poland uses it to bring datasets from public repositories and other nodes into Onedata spaces by reference, so data from sources such as the European Environment Agency catalogue are served from their origin servers; the team's slides also present it for legacy collections that third-party software keeps changing.
*Read more:* [Onedata storage import](https://onedata.org/docs/stable/admin-guide/oneprovider/configuration/storage-import) · [Onedata file registration](https://onedata.org/docs/stable/user-guide/file-registration) · [EOSC Node Poland presentation (PDF)](https://eosc.eu/wp-content/uploads/2025/09/03_EOSC_Sl_Tripartite_2025_session2_A.-Pazik-Aybar.pdf)

**Open data** (shares and Public Data): in Onedata, a *share* is a semi-public link that lets anyone read a file or directory, and *Public Data* is a share that has also received a persistent identifier and descriptive metadata. If the licence in the metadata is open, the collection counts as open data.
*Why it matters here:* this is the publication path used for results and for cultural-heritage objects that are harvested by external catalogues.
*Read more:* [Onedata shares](https://onedata.org/docs/stable/user-guide/shares) · [Onedata Public Data](https://onedata.org/docs/stable/user-guide/public-data) · [Open data (Wikipedia)](https://en.wikipedia.org/wiki/Open_data)

**Persistent identifier (PID)**: a long-lasting, globally unique reference to an object that stays valid when the object's location or metadata changes. A DOI is one kind.
*Why it matters here:* Onedata can assign a PID to a share through a handle service, and the EUreka3D Data Hub lets providers assign PIDs to public 3D objects.
*Read more:* [Onedata Public Data](https://onedata.org/docs/stable/user-guide/public-data) · [EUreka3D Data Hub](https://eureka3d.eu/eureka3d-data-hub/) · [Persistent identifier (Wikipedia)](https://en.wikipedia.org/wiki/Persistent_identifier)

**Pre-staging** (smart data movement): placing data at a site before a pipeline step needs it, so the step does not wait for input. Onedata offers the mechanisms (replication, QoS rules), and a prediction component decides when and where.
*Why it matters here:* SPICE task 6.4 optimises data movement with prediction so that the system anticipates data needs and relocates data in advance, and a public example outside SPICE is Kairos, a predictive placement service for Airflow workflows whose data live in Onedata.
*Read more:* [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/) · [Onedata QoS](https://onedata.org/docs/stable/user-guide/rule-based-replication-qos) · [Kairos repository](https://github.com/UIBK-DPS-DC/Kairos)

**Quality of Service (QoS) rules**: declarative requirements on where file replicas must live. A requirement pairs a replica count with an expression over storage parameters, such as `geo=PL & type=disk`; Onedata then creates and protects the replicas and reports each requirement as fulfilled, pending or impossible.
*Why it matters here:* QoS is the mechanism for keeping data next to the compute that needs it, and the Onedata MCP server lets an agent add, read and remove QoS requirements.
*Read more:* [Onedata QoS](https://onedata.org/docs/stable/user-guide/rule-based-replication-qos) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**Space** (Onedata space): the logical data volume in which users organise files. A space looks like one file system, can be supported by one or more providers, and is open only to members (users or groups) with fine-grained privileges.
*Why it matters here:* the space is the unit that pipelines mount and that agents list and act on, and it is how EOSC Node Poland and EGI DataHub organise shared data.
*Read more:* [Onedata basic concepts](https://onedata.org/docs/stable/intro/basic-concepts) · [Onedata spaces](https://onedata.org/docs/stable/user-guide/spaces)

**Storage backend**: a storage system registered with a Oneprovider and used to support spaces. The Onedata site names S3, Lustre, GPFS, Ceph, NFS and POSIX as examples, and the team's slides also list HTTP and XRootD.
*Why it matters here:* mounting existing storage into one namespace is how Onedata joins heterogeneous partner sites, with no data migration needed.
*Read more:* [Onedata storage backends](https://onedata.org/docs/stable/admin-guide/oneprovider/configuration/storage-backends) · [onedata.org](https://onedata.org/)

**Token and caveat** (Onedata): a token is a secret string that proves authorisation or identity, and caveats written into it limit where it is valid, for example by time, by target service or to read-only data access. Tokens are created and verified by the Onezone and are based on macaroons.
*Why it matters here:* a Oneprovider token with the read-only data caveat hides every write tool of the Onedata MCP server, which is how an operator narrows what an agent can do.
*Read more:* [Onedata tokens](https://onedata.org/docs/stable/user-guide/tokens) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**Virtual organisation (VO)**: a group of people from several institutions who share resources and access rules for a joint goal.
*Why it matters here:* EGI DataHub can restrict a space to the members of a VO, and Onedata groups can represent VOs.
*Read more:* [Onedata collaborative data sharing](https://onedata.org/docs/stable/intro/collaborative-data-sharing) · [EGI DataHub documentation](https://docs.egi.eu/users/data/management/datahub/) · [Virtual organization (Wikipedia)](https://en.wikipedia.org/wiki/Virtual_organization_%28grid_computing%29)

## Standards and interfaces

**CDMI** (Cloud Data Management Interface): a SNIA standard for discovering storage capabilities, managing cloud storage and accessing the data in it. Onedata maps CDMI containers to directories and data objects to files.
*Why it matters here:* CDMI is one of the interfaces through which a Onedata space can be reached; Onedata's own documentation suggests its REST interface for simpler calls.
*Read more:* [Onedata CDMI interface](https://onedata.org/docs/stable/user-guide/interfaces/cdmi) · [SNIA CDMI](https://www.snia.org/cdmi)

**DOI, Handle System and DataCite**: a DOI (Digital Object Identifier) is a persistent identifier standardised by ISO; DOIs are built on the Handle System, and DataCite is a registration agency that issues DOIs for research data.
*Why it matters here:* Onedata registers identifiers for shares through handle services, and the Onedata team's CS3 2026 abstract reports support for metadata formats such as DataCite and OpenAIRE and automatically minted PIDs and DOIs that are harvested into the EOSC-PL catalogue.
*Read more:* [Onedata Public Data](https://onedata.org/docs/stable/user-guide/public-data) · [What is a DOI?](https://www.doi.org/the-identifier/what-is-a-doi/) · [DataCite](https://datacite.org/)

**Dublin Core and Europeana Data Model (EDM)**: two metadata vocabularies. Dublin Core is a small general-purpose element set; EDM is the model Europeana uses for cultural-heritage objects.
*Why it matters here:* Onedata Public Data collections are annotated with Dublin Core or EDM, and the EUreka3D Data Hub takes metadata already in EDM.
*Read more:* [Onedata Public Data](https://onedata.org/docs/stable/user-guide/public-data) · [Dublin Core (DCMI)](https://www.dublincore.org/) · [Europeana EDM documentation](https://pro.europeana.eu/page/edm-documentation) (blocks automated access)

**fsspec**: a specification for Python filesystem interfaces, so that libraries such as pandas and Dask read local files, object stores and remote filesystems through one API.
*Why it matters here:* OnedataRESTFSSpec implements it for Onedata, which gives Python pipeline code the same API for Onedata spaces as for other storage.
*Read more:* [fsspec documentation](https://filesystem-spec.readthedocs.io/en/latest/) · [Onedata fsspec client](https://onedata.org/docs/stable/user-guide/interfaces/onedata-rest-fsspec)

**FUSE** (Filesystem in Userspace): a Linux mechanism that lets a normal program provide a filesystem that appears as a mounted directory.
*Why it matters here:* Oneclient is built on FUSE, which is how a space can be mounted on a laptop, a cluster node or a container and read by software that knows only files.
*Read more:* [libfuse](https://github.com/libfuse/libfuse) · [Onedata Oneclient](https://onedata.org/docs/stable/user-guide/interfaces/oneclient)

**Macaroons**: bearer tokens that carry contextual restrictions (caveats) which anyone holding the token can tighten but not loosen, described in a Google research paper on decentralised authorisation.
*Why it matters here:* Onedata's tokens are based on macaroons, which is why a token can be narrowed before it is handed to another party or to an agent.
*Read more:* [Macaroons paper (Google Research)](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/) · [Onedata tokens](https://onedata.org/docs/stable/user-guide/tokens)

**Model Context Protocol (MCP)**: an open standard for connecting AI applications to external data sources, tools and workflows through a common interface.
*Why it matters here:* the Onedata MCP server speaks MCP, so MCP-capable agent clients can use a Onedata federation without custom integration code.
*Read more:* [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) · [MCP specification](https://modelcontextprotocol.io/specification/latest) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**OAI-PMH** (Open Archives Initiative Protocol for Metadata Harvesting): a protocol by which a repository exposes its metadata so that aggregators and catalogues can harvest it.
*Why it matters here:* Onedata advertises Public Data collections through OAI-PMH so that indexing services can include them.
*Read more:* [OAI-PMH specification](https://www.openarchives.org/OAI/openarchivesprotocol.html) · [Onedata Public Data](https://onedata.org/docs/stable/user-guide/public-data)

**OpenID Connect and SAML 2.0**: two standards for single sign-on, in which an identity provider authenticates a user for another application.
*Why it matters here:* Onezone relies on OpenID Connect and SAML identity providers, so users log in with their home institution; EGI Check-in is one such provider for EGI DataHub.
*Read more:* [Onedata login methods](https://onedata.org/docs/stable/admin-guide/onezone/configuration/oidc-saml) · [How OpenID Connect works](https://openid.net/developers/how-connect-works/) · [SAML 2.0 (OASIS)](https://www.oasis-open.org/standard/saml/)

**OpenTelemetry**: a vendor-neutral framework and set of APIs for producing traces, metrics and logs from software.
*Why it matters here:* the Onedata MCP server can emit one span per tool call and continue a trace started by the client, and the OnedataRESTFSSpec client has optional OpenTelemetry metrics export, so agent and pipeline access can be observed end to end.
*Read more:* [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp) · [Onedata fsspec client](https://onedata.org/docs/stable/user-guide/interfaces/onedata-rest-fsspec)

**POSIX**: the family of standards that defines the file-system interface (open, read, write, permissions, directories) most Unix software expects.
*Why it matters here:* the Onedata virtual file system is POSIX-compatible, so legacy software with unknown access patterns can run on federated data through a Oneclient mount.
*Read more:* [Onedata interfaces overview](https://onedata.org/docs/stable/user-guide/interfaces/overview) · [POSIX (Wikipedia)](https://en.wikipedia.org/wiki/POSIX)

**REST API and OpenAPI**: Onedata's services expose HTTPS REST interfaces whose specifications are written in OpenAPI (formerly Swagger), so clients can be generated from them.
*Why it matters here:* the Onedata MCP server is built on the Onezone and Oneprovider REST APIs, and wraps them as curated tools instead of exposing them one to one.
*Read more:* [Onedata REST API reference](https://onedata.org/api) · [OpenAPI specification](https://spec.openapis.org/oas/latest.html) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**RO-Crate** (Research Object Crate): a lightweight way to package research data together with machine-readable metadata, including provenance.
*Why it matters here:* in the EOSC Node Poland demonstration, results are gathered back into Onedata as an RO-Crate with provenance and published through the node's catalogue.
*Read more:* [RO-Crate](https://www.researchobject.org/ro-crate/) · [Galaxy news: EOSC Node Poland demonstration](https://galaxyproject.org/news/2025-11-16-eosc-symposium-poland-node/)

**S3 API**: the object-storage interface introduced by Amazon S3 and implemented by many storage systems, in which data live in buckets as objects.
*Why it matters here:* S3 storage can back a Onedata space, the Onedata interfaces overview describes an S3 interface where spaces appear as buckets, and the team's slides show a museum-data use case whose processing software required S3.
*Read more:* [Onedata interfaces overview](https://onedata.org/docs/stable/user-guide/interfaces/overview) · [Amazon S3 API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html) · [CS3 2024 slides (PDF)](https://indico.cern.ch/event/1332413/contributions/5749453/attachments/2818951/4922113/onedata-michal-orzechowski-cs3_2024.pdf)

## Software and components

**Apache Airflow**: a workflow orchestrator in which pipelines are written as Python directed acyclic graphs (DAGs) of tasks.
*Why it matters here:* Kairos, a public repository from the UIBK-DPS-DC organisation on GitHub, predicts which Onedata providers the tasks of Airflow DAGs will access and replicates data to them in advance.
*Read more:* [Apache Airflow](https://airflow.apache.org/) · [Kairos repository](https://github.com/UIBK-DPS-DC/Kairos)

**Galaxy**: an open-source web platform for reproducible data analysis with workflows. It reads data from, and can store datasets in, Onedata.
*Why it matters here:* according to the Galaxy Training Network tutorial, the Galaxy integrations with Onedata (a file source plugin and an object store) came out of EuroScienceGateway, and EOSC Node Poland uses them in its analysis workflow.
*Read more:* [Galaxy Training Network tutorial: Onedata](https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/onedata-getting-started/tutorial.html) · [Galaxy project](https://galaxyproject.org/)

**Harvester** (Onedata data discovery): an internal Onedata service that collects the user-defined metadata of files in chosen spaces into indices that can be browsed and queried.
*Why it matters here:* it is Onedata's built-in way to make metadata searchable across spaces; the Onedata MCP server also offers metadata queries that need no harvester, plus preview tools for harvesters.
*Read more:* [Onedata data discovery](https://onedata.org/docs/stable/user-guide/data-discovery) · [Onedata MCP server README](https://github.com/groundnuty/onedata-mcp)

**Kubernetes and Helm**: Kubernetes orchestrates containers across a cluster; Helm packages Kubernetes applications as charts.
*Why it matters here:* Onedata publishes Helm charts and Kubernetes deployment scripts, and the Onedata site lists Helm, Docker Compose and wizards for bare VMs as deployment routes.
*Read more:* [onedata.org](https://onedata.org/) · [Onedata Helm charts](https://github.com/onedata/charts) · [Kubernetes](https://kubernetes.io/)

**Oneclient**: the command-line client that mounts Onedata spaces as a POSIX file system on a laptop, a virtual machine, a worker node or a container, using FUSE and an access token.
*Why it matters here:* it is the way unmodified software, including code written by agents, reads federated data as ordinary files.
*Read more:* [Onedata Oneclient](https://onedata.org/docs/stable/user-guide/interfaces/oneclient) · [Oneclient source](https://github.com/onedata/oneclient)

**Onedata**: an open-source data-management platform that gives unified access to globally distributed storage, started in 2013 and implemented by the team at ACK Cyfronet AGH in Kraków. Storage of many kinds is mounted into one global namespace, which is reachable by POSIX mount, S3, REST, CDMI and Python libraries, and users, groups, replication, metadata, sharing and publication are managed in one place.
*Why it matters here:* it is the data platform behind EGI DataHub, EOSC Node Poland, the EUreka3D Data Hub and the SPICE data layer.
*Read more:* [onedata.org](https://onedata.org/) · [Onedata overview](https://onedata.org/docs/stable/intro/overview) · [Source code](https://github.com/onedata)

**Onedata automation** (workflows and lambdas): the Onedata engine for running data-processing workflows next to the data. A lambda is a reusable operation with a declared interface; a workflow chains lambdas in lanes over shared stores, and both are kept in inventories shared by members.
*Why it matters here:* the Onedata team lists EUreka3D among its projects, and the project's paper describes an integrated engine for designing and executing automated workflows over data and metadata.
*Read more:* [Onedata automation](https://onedata.org/docs/stable/user-guide/automation) · [Automation examples](https://github.com/onedata/automation-examples) · [EUreka3D paper (arXiv)](https://arxiv.org/abs/2610.38585)

**OnedataFS**: a PyFilesystem2 plugin that lets Python programs use Onedata data through a filesystem API. A sibling plugin, OnedataRESTFS, does the same over the REST API.
*Why it matters here:* the Onedata documentation lists it, with Jupyter integration, as a Python route for notebook and workflow code.
*Read more:* [Onedata OnedataFS](https://onedata.org/docs/stable/user-guide/interfaces/onedata-fs) · [fs-onedatafs source](https://github.com/onedata/fs-onedatafs)

**Onedata MCP server** (`onedata-mcp`): an open-source (MIT) MCP server that gives AI agents access to a Onedata federation, so that an agent can find spaces, providers and files, read and write data and metadata, see which provider holds which blocks of a file, place data with QoS requirements, follow transfers and check data readiness. It offers curated tools instead of a one-to-one REST wrapper, and operators can narrow the tool set.
*Why it matters here:* it is the agent-facing interface to a Onedata federation, next to the file-oriented interfaces that pipelines use, SPICE builds its data layer on Onedata and applies LLMs to data discovery in its task 6.3, and a read-only token hides every write tool while each call can emit an OpenTelemetry span.
*Read more:* [GitHub: groundnuty/onedata-mcp](https://github.com/groundnuty/onedata-mcp) · [PPAM 2026 replication package (Zenodo)](https://doi.org/10.5281/zenodo.20213326) · [Tool classification design note](https://github.com/groundnuty/onedata-mcp/blob/HEAD/design/10-tool-maturity.md)

**OnedataRESTFSSpec**: an fsspec filesystem implementation for Onedata on top of its REST API, installable from PyPI, with token authentication and optional OpenTelemetry metrics.
*Why it matters here:* it is the Python route for pipeline code that uses fsspec-based libraries to read federated data, and its metrics make data access observable.
*Read more:* [Onedata fsspec client](https://onedata.org/docs/stable/user-guide/interfaces/onedata-rest-fsspec) · [onedatarestfsspec on PyPI](https://pypi.org/project/onedatarestfsspec) (blocks automated access) · [Source code](https://github.com/onedata/onedatarestfsspec)

**Oneprovider**: the Onedata service installed at a storage site that manages data on the local storage backends, registers itself with a Onezone and cooperates peer to peer with other Oneproviders to synchronise information about the spaces they support. Its administration is done in Onepanel.
*Why it matters here:* each partner site of a federation, such as the SPICE partners or EGI DataHub sites, runs one, and a default Oneprovider of EGI DataHub is operated by Cyfronet.
*Read more:* [Onedata providers](https://onedata.org/docs/stable/user-guide/providers) · [EGI DataHub documentation](https://docs.egi.eu/users/data/management/datahub/)

**OneS3**: the Onedata S3 adapter, a scalable S3 implementation that exposes the storage managed by a Oneprovider and serves data access directly, while Oneprovider instances handle only metadata.
*Why it matters here:* the team's slides use it in a museum-data use case where the processing software needed an S3 interface.
*Read more:* [CS3 2024 slides (PDF)](https://indico.cern.ch/event/1332413/contributions/5749453/attachments/2818951/4922113/onedata-michal-orzechowski-cs3_2024.pdf) · [Onedata interfaces overview](https://onedata.org/docs/stable/user-guide/interfaces/overview)

**Onezone**: the Onedata service that is the centre of authority and entry point of a zone: it handles login through identity providers, tokens, users, groups and spaces, and registers Oneproviders. It does not hold file contents and can be run by the community's own organisation.
*Why it matters here:* the Onezone is what turns independent provider sites into a federation, as in EGI DataHub and the EOSC Node Poland data portal.
*Read more:* [Onedata basic concepts](https://onedata.org/docs/stable/intro/basic-concepts) · [Onedata glossary](https://onedata.org/docs/stable/glossary) · [Source code](https://github.com/onedata/onezone)

**Pulsar** (Galaxy Pulsar and the Pulsar network): software that lets a Galaxy server send jobs to remote compute resources, and the Galaxy network of such endpoints.
*Why it matters here:* in the EOSC Node Poland demonstration the analysis runs on Galaxy EU with a Pulsar endpoint at PLGrid, while inputs and results sit in Onedata spaces.
*Read more:* [Galaxy news: EOSC Node Poland demonstration](https://galaxyproject.org/news/2025-11-16-eosc-symposium-poland-node/) · [Pulsar network](https://pulsar-network.readthedocs.io/)

## Infrastructures and services

**eduGAIN**: an interfederation service that lets users of research and education institutions in many countries log in to services with their home credentials.
*Why it matters here:* EGI Check-in is federated in eduGAIN as a service provider, so users of EGI services such as EGI DataHub can sign in with institutional accounts.
*Read more:* [eduGAIN](https://edugain.org/) (blocks automated access) · [EGI Check-in documentation](https://docs.egi.eu/users/aai/check-in/)

**EGI Check-in**: the EGI authentication and authorisation service. It connects federated identity providers (including eduGAIN, institutional and social accounts) with EGI services and is based on the AARC Blueprint Architecture.
*Why it matters here:* EGI DataHub integrates with Check-in, so users enter with community credentials, including from other EGI services.
*Read more:* [EGI Check-in documentation](https://docs.egi.eu/users/aai/check-in/) · [EGI service page](https://www.egi.eu/service/check-in)

**EGI DataHub**: the data service of the EGI federation, a central Onezone instance with provider sites run by different organisations, where communities create spaces, replicate data between providers and set access policies from open to restricted by VO. EGI's documentation states that it is based on Onedata and that Cyfronet operates a default Oneprovider.
*Why it matters here:* it is a long-running Onedata federation and a model for multi-organisation deployments such as EOSC Node Poland and the SPICE federation.
*Read more:* [EGI DataHub documentation](https://docs.egi.eu/users/data/management/datahub/) · [EGI service page](https://www.egi.eu/service/datahub) · [DataHub portal](https://datahub.egi.eu)

**EGI Federation**: a federation of computing and storage resource providers that supports research and development, coordinated by the EGI Foundation and governed by its participants through the EGI Council.
*Why it matters here:* it hosts EGI DataHub and EGI Check-in, and the EGI Open Data Platform of the EGI-Engage project was built on Onedata.
*Read more:* [EGI Federation](https://www.egi.eu/egi-federation) · [EGI Foundation](https://www.egi.eu/egi-foundation)

**EOSC** (European Open Science Cloud): the European initiative to give researchers a federated environment of data, tools and services under open-science principles. The EOSC Association is the legal entity set up to govern it.
*Why it matters here:* Onedata has been used in a sequence of EOSC-related projects, and EOSC Node Poland and EOSC Data Commons are current ones.
*Read more:* [About EOSC](https://eosc.eu/eosc-about) · [European Open Science Cloud (Wikipedia)](https://en.wikipedia.org/wiki/European_Open_Science_Cloud)

**EOSC Federation and EOSC Nodes**: the EOSC Federation is the network of EOSC Nodes, the entry points through which users reach data and services of national, thematic and e-infrastructure providers. The EU Commission recognises EOSC as the Common European Data Space for Research and Innovation.
*Why it matters here:* a node is the unit through which Onedata-based services such as the Polish node reach the European level; the Association's announcement of 8 October 2026 lists the nodes that entered production, including the Polish one.
*Read more:* [EOSC Federation](https://eosc.eu/building-the-eosc-federation/) · [EOSC EU Node resource hub](https://open-science-cloud.ec.europa.eu/resources/nodes) · [Announcement of 8 October 2026](https://eosc.eu/news/eosc-federation-moves-into-production-beginning-a-new-phase-for-european-science)

**EOSC Node Poland** (EOSC-PL): the Polish national node of the EOSC Federation, whose coordinating organisations include the National Science Centre Poland, ACK Cyfronet AGH, Gdańsk University of Technology, the University of Warsaw and IO PAN. Its data portal, data.eosc.pl, is a Onedata service, and its catalogue is at eosc.pl.
*Why it matters here:* the Onedata team's CS3 2026 abstract describes Onedata as the common data layer of the node, which imports datasets from repositories such as the European Environment Agency catalogue by reference, serves them to analysis environments such as Galaxy EU, and publishes results with minted PIDs that are harvested into the node's catalogue, and the node's own workflow description follows the same steps.
*Read more:* [EOSC Node Poland (EOSC Association)](https://eosc.eu/building-the-eosc-federation/eosc-node-poland/) · [Node presentation with workflow example (PDF)](https://eosc.eu/wp-content/uploads/2025/09/03_EOSC_Sl_Tripartite_2025_session2_A.-Pazik-Aybar.pdf) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**Europeana**: the European platform that gives access to digital cultural heritage from galleries, libraries, archives and museums across Europe, with an open API.
*Why it matters here:* the EUreka3D Data Hub prepares 3D objects and EDM metadata for publication in Europeana, coordinated by the aggregator Photoconsortium.
*Read more:* [About Europeana](https://www.europeana.eu/en/about-us) · [EUreka3D Data Hub](https://eureka3d.eu/eureka3d-data-hub/)

**usegalaxy.eu** (Galaxy Europe): the public European Galaxy server. The Onedata tutorial of the Galaxy Training Network lists it among the Galaxy servers for the exercise.
*Why it matters here:* it is where EOSC Node Poland runs its analysis step, with data held in Onedata.
*Read more:* [usegalaxy.eu](https://usegalaxy.eu/) · [Galaxy Training Network tutorial: Onedata](https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/onedata-getting-started/tutorial.html)

**Zenodo**: an open repository for research outputs, launched in 2013 by CERN within the OpenAIRE project, whose records carry DOIs.
*Why it matters here:* the replication packages of the agent studies on the Onedata MCP server are archived there with DOIs.
*Read more:* [About Zenodo](https://zenodo.org/about) · [PPAM 2026 package](https://doi.org/10.5281/zenodo.20213326) · [ICSOC 2026 package](https://doi.org/10.5281/zenodo.23000442)

## Projects and initiatives

**DOME** (Distributed Open Marketplace for Europe): an EU project to build a marketplace for cloud and edge services in Europe, running from 1 January 2023 to 31 December 2026 according to Cyfronet's project page, with Cyfronet as a partner.
*Why it matters here:* listed among Onedata deployments by the Onedata team in its CS3 2024 and CS3 2026 abstracts.
*Read more:* [Cyfronet: DOME](https://www.cyfronet.pl/en/projects/international-projects/dome) · [DOME marketplace](https://dome-marketplace.eu/) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**EGI-Engage and INDIGO-DataCloud**: two Horizon 2020 projects (CORDIS 654142 and 653549) from the middle of the 2010s. In its CS3 2017 abstract the Onedata team says Onedata was used in INDIGO-DataCloud as a federated data-access solution, and in EGI-Engage as the basis of the EGI Open Data Platform for metadata editing, DOI registration and OAI-PMH discovery.
*Why it matters here:* they are the earliest European projects the team cites for Onedata federations and open-data publication.
*Read more:* [CS3 2017 abstract](https://indico.cern.ch/event/565381/contributions/2401954/) · [CORDIS: EGI-Engage](https://cordis.europa.eu/project/id/654142) · [CORDIS: INDIGO-DataCloud](https://cordis.europa.eu/project/id/653549)

**EOSC Data Commons**: a Horizon Europe project (1 April 2025 to 31 March 2028) for services for data discovery, access, sharing and reuse across the EOSC Federation. Cyfronet takes part as a technology provider for data management and resource search in federated, heterogeneous environments.
*Why it matters here:* the Onedata team's CS3 2026 abstract says the project is improving Onedata's capacity to serve as data and metadata integration middleware between repositories, execution engines and virtual research environments.
*Read more:* [Cyfronet: EOSC Data Commons](https://www.cyfronet.pl/en/projects/international-projects/eosc-data-commons) · [Project site](https://www.eosc-data-commons.eu/) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**EOSC-hub, EOSC Pilot, EOSC-Synergy and ARCHIVER**: European projects around the early EOSC build-out and data archiving. The Onedata team's CS3 abstracts list Onedata among the services used in them, as a data transparency layer for computations on hybrid clouds, and in EOSC-hub as the basis of the EGI Open Data Platform.
*Why it matters here:* they are the project history behind Onedata's role in later EOSC work.
*Read more:* [CS3 2019 abstract](https://indico.cern.ch/event/726040/contributions/3252063/) · [CS3 2021 abstract](https://indico.cern.ch/event/970232/contributions/4177993/) · [CORDIS: EOSC-hub](https://cordis.europa.eu/project/id/777536)

**EUreka3D and EUreka3D-XR**: Digital Europe projects on 3D digitisation of cultural heritage and its publication in the common European data space for cultural heritage; EUreka3D-XR continues the work towards extended-reality uses. Its Data Hub is developed by the EGI Foundation with Cyfronet and lets providers upload 3D models, enter EDM metadata, assign PIDs and publish in Europeana.
*Why it matters here:* the Onedata team's CS3 2024 abstract names EUreka3D among the projects where Onedata is used, and the project's paper describes federated authentication, data and metadata management and an automated-workflow engine.
*Read more:* [EUreka3D Data Hub](https://eureka3d.eu/eureka3d-data-hub/) · [EUreka3D-XR](https://eureka3d.eu/eureka3d-xr/) · [arXiv: integrated 3D heritage management](https://arxiv.org/abs/2610.38585)

**EuroScienceGateway**: a Horizon Europe project (September 2022 to August 2025) that matured the Pulsar network and worked on publishing computational workflows as FAIR digital objects.
*Why it matters here:* Galaxy's Onedata integration was built in this project, and Galaxy now offers Onedata as a remote data source and as a storage location for datasets.
*Read more:* [Galaxy Hub: EuroScienceGateway](https://galaxyproject.org/projects/esg/) · [Galaxy Training Network tutorial: Onedata](https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/onedata-getting-started/tutorial.html) · [CORDIS](https://cordis.europa.eu/project/id/101057388)

**eXtreme DataCloud (XDC)**: a Horizon 2020 project to develop scalable technologies for federating storage resources and managing data in highly distributed computing environments.
*Why it matters here:* listed by the Onedata team among the projects where Onedata served as a data transparency layer for hybrid-cloud computation.
*Read more:* [CS3 2019 abstract](https://indico.cern.ch/event/726040/contributions/3252063/) · [CORDIS: XDC](https://cordis.europa.eu/project/id/777367)

**Helix Nebula Science Cloud (HNSciCloud)**: a Horizon 2020 project that used pre-commercial procurement to bring commercial cloud providers and publicly funded research organisations together around cloud services for the research sector.
*Why it matters here:* the Onedata team lists it, with eXtreme DataCloud and PLGrid, among the places where Onedata served as a data transparency layer for hybrid-cloud computation.
*Read more:* [CS3 2019 abstract](https://indico.cern.ch/event/726040/contributions/3252063/) · [CORDIS: HNSciCloud](https://cordis.europa.eu/project/id/687614)

**interTwin**: a Horizon Europe project (1 September 2022 to 31 August 2025) that designed and prototyped an interdisciplinary Digital Twin Engine for science, with Cyfronet as a partner.
*Why it matters here:* listed among Onedata deployments by the Onedata team in its CS3 2024 abstract; the project's public pages do not describe the Onedata work.
*Read more:* [interTwin](https://intertwin.eu/) · [CORDIS](https://cordis.europa.eu/project/id/101058386) · [CS3 2024 abstract](https://indico.cern.ch/event/1332413/contributions/5749453/)

**KRONIK@** (Krajowe Repozytorium Obiektów Nauki i Kultury, National Repository of Science and Culture Objects): a Polish national platform, carried out in 2018 to 2022 under the Ministry of Digital Affairs, that integrates services presenting Polish cultural and scientific works and offers a repository, an analytical platform and hosting to institutions.
*Why it matters here:* listed among Onedata use cases by the Onedata team: its CS3 2024 slides show a museum-datasets processing case with the kronika.gov.pl portal, and a related paper describes exposing a large legacy cultural collection through indexing without copying.
*Read more:* [KRONIK@ (gov.pl, in Polish)](https://www.gov.pl/cyfryzacja/kronik-krajowe-repozytorium-obiektow-nauki-i-kultury) · [CS3 2024 slides (PDF)](https://indico.cern.ch/event/1332413/contributions/5749453/attachments/2818951/4922113/onedata-michal-orzechowski-cs3_2024.pdf) · [Indexing legacy data-sets (FGCS 2023)](https://doi.org/10.1016/j.future.2023.05.024) (blocks automated access)

**SPICE** (Smart Data Pipelines for the Cognitive Compute Continuum): a project that began in April 2025 and lasts 30 months, funded through the Slovak Recovery and Resilience Plan, to build a platform for secure, composable smart data pipelines across the compute continuum. InterWay a.s. coordinates; partners come from Slovakia, Poland, Spain and Austria, and AGH leads work package 6.
*Why it matters here:* the Onedata team's CS3 2026 abstract lists SPICE among Onedata deployments, where Onedata provides a data transparency layer for large, distributed datasets; the project's pilots span manufacturing, energy and medicine.
*Read more:* [spice-platform.eu](https://spice-platform.eu/) · [Work packages](https://spice-platform.eu/work-packages/) · [AINA 2026 project paper](https://doi.org/10.1007/978-3-032-23335-6_23) (blocks automated access) · [CS3 2026 abstract](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf)

**SPICE data layer** (Smart Data Management, SPICE work package 6): the part of SPICE led by AGH University of Krakow that provides a smart decentralised data-management layer based on Onedata. Its tasks cover a decentralised virtualised data layer, federated data governance with an anonymisation service, LLMs for data discovery, AI-driven data movement, EOSC integration through Onedata as gateway, and integration with European common data spaces.
*Why it matters here:* it is the SPICE component built on Onedata, and the place where the project links to EOSC and to European data spaces; the Onedata MCP server offers LLM agents an interface to the same kind of federation.
*Read more:* [SPICE work package 6](https://spice-platform.eu/work-packages/wp6/) · [ICCS 2026: data management and I/O provisioning](https://doi.org/10.1007/978-3-032-29912-3_42) (blocks automated access) · [CCGrid Workshops 2026: location-aware data layer](https://doi.org/10.1109/CCGridW69005.2026.00049) (blocks automated access)

## Organisations

**ACK Cyfronet AGH** (Academic Computer Centre Cyfronet AGH, ACC Cyfronet): the computing centre of AGH University of Krakow, established in 1973 and a separate unit of the university since 1999. Its Laboratory of Cloud Technologies develops Onedata, and the centre also runs national HPC systems, the PLGrid infrastructure and a default Oneprovider of EGI DataHub.
*Why it matters here:* Onedata's documentation names this team as its implementer, and Cyfronet's page on its laboratories calls Onedata the laboratory's "flagship product".
*Read more:* [Cyfronet laboratories](https://www.cyfronet.pl/en/about-us/laboratories) · [History of Cyfronet](https://www.cyfronet.pl/en/about-us/history) · [Cyfronet](https://www.cyfronet.pl/en/)

**AGH University of Krakow**: a Polish technical university, to which Cyfronet belongs, and a partner in SPICE.
*Why it matters here:* the Onedata team's slides say Onedata is developed at AGH University of Krakow and Cyfronet, and the SPICE pages name AGH as leader of the data-management work package.
*Read more:* [AGH University of Krakow](https://www.agh.edu.pl/en/) · [SPICE partners](https://spice-platform.eu/partners/)

**CEITEC**: a research institute established at Masaryk University, with several core facilities and research groups that produce heterogeneous scientific data.
*Why it matters here:* a CS3 2026 site report says CEITEC adopted Onedata as the foundation of a distributed data-sharing infrastructure, with controlled sharing and data kept close to Kubernetes, Jupyter and Galaxy compute; it is a deployment by an institute outside the Onedata team.
*Read more:* [CS3 2026 book of abstracts (site report)](https://indico.cern.ch/event/1560960/book-of-abstracts.pdf) · [CS3 2026 event](https://indico.cern.ch/event/1560960/)

**EGI Foundation**: the coordinating body of the EGI Federation, established in 2010 and headquartered in Amsterdam. It offers a federation and management platform for service providers and, with Cyfronet, develops the EUreka3D Data Hub.
*Why it matters here:* it is the organisation behind EGI DataHub and EGI Check-in, and a partner of Cyfronet in EUreka3D.
*Read more:* [EGI Foundation](https://www.egi.eu/egi-foundation) · [EUreka3D Data Hub](https://eureka3d.eu/eureka3d-data-hub/)

**EOSC Association**: the legal entity set up in 2020 to govern the European Open Science Cloud, whose members include research-performing organisations, service providers and industry.
*Why it matters here:* it publishes the EOSC Node pages, including the Polish node, and announces the status of the federation.
*Read more:* [The EOSC Association](https://eosc.eu/eosc-association) · [EOSC Node Poland](https://eosc.eu/building-the-eosc-federation/eosc-node-poland/)

**InterWay a.s.**: a Slovak IT company with a cloud-services department, applicant and coordinator of SPICE.
*Why it matters here:* it is the coordinating partner of the project whose data layer is described under SPICE.
*Read more:* [InterWay](https://www.interway.sk/en/) · [SPICE partners](https://spice-platform.eu/partners/)

**Photoconsortium**: an international association for the promotion of photographic heritage and an accredited Europeana aggregator.
*Why it matters here:* it coordinates the publication of EUreka3D datasets in Europeana.
*Read more:* [Photoconsortium](https://www.photoconsortium.net/) · [EUreka3D Data Hub](https://eureka3d.eu/eureka3d-data-hub/)
