# Onedata: federated data management for pipelines, people and LLM agents

Onedata is an open-source data management platform developed since 2013 by the team at ACK Cyfronet AGH, the computing centre of AGH University of Krakow. It joins storage owned by many organisations into one namespace. Data stay where they are; users, pipelines and LLM agents reach them through the interface they already use, and Onedata moves, replicates and publishes them under rules the data owners set. It is at technology readiness level 9, running in production in the EGI federation (as EGI DataHub) and in the European Open Science Cloud, and it is the data layer of EOSC Node Poland and of the SPICE project.

This folder also covers the **SPICE data layer**: the Onedata federation built for the SPICE project, and the services on top of it that make the same data usable by LLM agents (an MCP server and completion confirmed by the data layer), and the locality and placement service for pipelines and agents that the work is heading towards.

Live figures about Onedata (years in production, data providers, data spaces, petabytes managed) are kept on https://onedata.org/; read them there.

## Architecture

```
                 Onezone  (the federation hub: identity, spaces, discovery, policies)
                    |
     +--------------+--------------+------------------+
     |                             |                  |
 Oneprovider                  Oneprovider        Oneprovider      one per storage site, run by the
 (site A: Ceph, S3)          (site B: NFS, POSIX)  (site C: ...)   organisation that owns the storage
     |                             |
 local storage, imported      local storage, imported
 in place, no copying         in place, no copying

 Access paths on top of any provider:
   Oneclient POSIX mount | S3 (OneS3) | REST | CDMI | Python (OnedataFS, fsspec) | web GUI
   Galaxy plugins | Airflow provider | Jupyter | MCP server for LLM agents
```

- **Onezone** is the hub of a federation. It authenticates users through OpenID Connect or SAML (for example EGI Check-in and eduGAIN), keeps the catalogue of spaces and providers, and applies access policies.
- **Oneprovider** runs next to each storage system. The organisation that owns the storage runs its own Oneprovider and keeps control over it. It serves data, transfers blocks between sites and enforces the QoS rules.
- **A space** is a virtual volume that can span several providers. A community or a project keeps its data in a space, and each organisation decides how much of its storage the space can use.
- **Oneclient** mounts a space as a POSIX file system, so unmodified software, including legacy codes with unknown access patterns, reads remote data as local files.

## What Onedata does

**One namespace over storage that stays where it is**
- Existing storage is imported in place: Onedata creates metadata entries, and no data are copied.
- Supported back-ends include POSIX file systems, NFS, Lustre, GPFS, Ceph, S3-compatible object stores, HTTP and XRootD.
- Private clouds, public clouds and HPC centres join the same federation.

**Access through the interface a user or a tool already speaks**
- A POSIX mount with Oneclient.
- An S3 interface (OneS3).
- A REST API described in OpenAPI, and CDMI.
- Python-native access through OnedataFS and an fsspec client published on PyPI.
- A web interface.
- Integrations with Galaxy (file source plugin and object store, now part of Galaxy and offered on usegalaxy.eu), Apache Airflow (a provider for pipeline tasks) and Jupyter.

**Data placement by rules, not by hand**
- QoS rules state where replicas must exist, for example "two replicas, on providers in the EU, on SSD storage"; Onedata keeps each rule satisfied as data and sites change.
- Transfers replicate, evict or migrate data between providers; block-level replication fetches only the parts of a file a remote job reads.
- Onedata knows which provider holds which blocks of a file, so a scheduler can send work to the data, or send data ahead of the work.

**Identity and access control**
- Single sign-on through OpenID Connect and SAML 2.0, integrated with EGI Check-in and eduGAIN.
- Tokens with caveats restrict a credential to chosen paths, interfaces, time windows or networks, or to read-only use.
- Access control lists, groups and multi-level policies, from a single file to a whole space.

**Metadata, FAIR data and publishing**
- Metadata as extended attributes, JSON or RDF, attached to files and queryable.
- Datasets with snapshots and archives for preservation.
- Shares that publish data openly, with DOI or PID registration through a handle service, and OAI-PMH so that catalogues (Europeana, the EOSC Node Poland catalogue) can harvest them.
- RO-Crate packaging and DataCite and OpenAIRE metadata formats in the EOSC and Galaxy pipelines.

**Automation**
- Automation workflows ("lambdas") run on Kubernetes with Oneclient sidecars. They validate uploads, extract metadata, convert formats and map metadata to target schemas.

**Deployment and operations**
- Kubernetes-native, deployed with Helm charts and GitOps (Argo CD); used on OpenStack, public clouds and HPC sites.
- OpenTelemetry metrics and traces from the Python client and from the MCP server.

## Onedata for LLM agents (the SPICE data layer)

The SPICE work extends the data layer from pipelines to a second kind of consumer, LLM agents.

- **The Onedata MCP server** (https://github.com/groundnuty/onedata-mcp, MIT licence) gives an agent curated tools rather than a one-to-one wrapper of the REST API. With these tools an agent can:
  - find spaces, providers and files;
  - read and write data and metadata;
  - query metadata;
  - see which provider holds which blocks;
  - place data with QoS requirements;
  - schedule and follow transfers;
  - check that the data an analysis needs are complete and readable at a provider.

  Operators keep control:
  - a read-only token hides every tool that changes data;
  - a selection at launch exposes only the tools a deployment needs;
  - every tool call can be traced end to end with OpenTelemetry.

  The server works with any MCP client and has been used with commercial models and with open-weight models served on Cyfronet's infrastructure.
- **Data access for agent-written code.** Code that an agent writes reads data through the same paths a pipeline uses: REST range reads, the Python clients or the POSIX mount.
- **Completion confirmed by the data layer, not by the agent.** An agent's report that a task is done is not evidence. An execution-grounded service-level agreement lets an independent check over the live state of the federation decide whether a placement or a deletion really happened by its deadline. This is the ICSOC 2026 research paper in `papers/`.
- **One locality and placement service for pipelines and agents.** This is the direction set out in the ICSOC 2026 project paper and poster, not yet a running service:
  - QoS rules are the one way for either consumer to request where data should be;
  - agents see what a transfer costs before their code reads the data;
  - data that may not leave a site stay there, and the computation moves to them instead.

## Fit with recurring themes in European research and innovation

These are the themes Onedata's features and case studies speak to. The case studies give the evidence.

- **Data sovereignty and federation:** each organisation keeps its storage and its policies; the federation joins them without central copies.
- **Compute continuum:** the same data are reachable from edge Kubernetes clusters (K3s), clouds and HPC; QoS rules and block locations support data-aware scheduling.
- **AI data processing and LLM agents:** curated MCP tools, operator-controlled exposure, outcome checks done by the data layer.
- **FAIR data and open science:** metadata, PIDs, OAI-PMH, RO-Crate, EOSC integration.
- **Data spaces and cross-border sharing:** federated identity (eduGAIN, EGI Check-in), tokens with caveats, data that stay at their site.
- **Cultural heritage and public-sector archives:** legacy collections indexed in place, 3D objects published to Europeana.
- **Reproducible pipelines:** Galaxy and Airflow integrations, provenance as RO-Crate.

## In this folder

- `CASE-STUDIES.md`: the projects and studies where Onedata was used, and what it did in each.
- `GLOSSARY.md`: terms, standards, systems, projects and organisations, each with links for further reading.
- `BIBLIOGRAPHY.md` and `papers/`: our papers on Onedata and the SPICE data layer, as full PDFs.

## Further reading

- Project site and live figures: https://onedata.org/
- Documentation: https://onedata.org/docs/
- Source code: https://github.com/onedata
- MCP server: https://github.com/groundnuty/onedata-mcp
- EGI DataHub documentation: https://docs.egi.eu/users/data/management/datahub/
- The Onedata team's publications (Zotero group): https://www.zotero.org/groups/6740536/onedata/collections/QZBVXFBB/collection
