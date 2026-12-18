# ACK Cyfronet AGH: computing, data and AI infrastructure

ACK Cyfronet AGH (Academic Computer Centre Cyfronet of AGH University of Krakow; ACC Cyfronet AGH in English) is the longest-operating and one of the largest supercomputing and networking centres in Poland. It houses the country's fastest supercomputers, leads the PLGrid consortium that gives Polish science access to national computing, coordinates Gaia, Poland's EuroHPC AI Factory, and runs the technical operations of EOSC Node Poland. It is also where Onedata is developed: Onedata is the flagship product of Cyfronet's laboratory for data management.

Cyfronet is part of AGH University of Krakow, so in a project consortium AGH participates as one legal entity covering both the university's research groups and the computing centre.

Rankings, system specifications, user numbers and project counts change often; they are kept current on Cyfronet's own pages:
- Home page and headline figures: https://www.cyfronet.pl/en/
- Systems and specifications: https://www.cyfronet.pl/en/supercomputers/our-supercomputers
- TOP500 history: https://www.cyfronet.pl/en/supercomputers/top500
- Green500 history: https://www.cyfronet.pl/en/supercomputers/green500

## What Cyfronet offers a project

**Supercomputers for simulation and AI**
- **Helios**, an HPE Cray EX system with CPU partitions, a GPU partition built on NVIDIA GH200 Grace Hopper superchips, and interactive H100 nodes. It trains the Polish large language models Bielik and PLLuM. It was built under a national operational programme, so its computing power can also serve industry on commercial terms.
- **Athena**, a GPU system with NVIDIA A100 accelerators.
- **Ares**, a general-purpose system.
- All of them run Slurm batch scheduling, with project allocations granted through PLGrid.

**AI Factory and AI services**
- **Gaia AI Factory** is Poland's EuroHPC AI Factory, coordinated by Cyfronet. It was selected by the EuroHPC Joint Undertaking in October 2025 and runs from May 2026 to April 2029. Its target areas are healthcare, the space sector and large language models.
  - Gaia works in a federated network with the PIAST AI Factory (Poznań) and the LUMI AI Factory (Finland).
  - Its services include an AI inference platform, secure cloud computing, dedicated user support, an expert helpdesk and talent programmes.
  - Access is planned through PLGrid. EuroHPC AI Factories have access modes for public and private users, including collaborative EU projects: https://www.eurohpc-ju.europa.eu/ai-factories/ai-factories-access-modes_en
- **The LUMI AI Factory service centre** is run by Cyfronet. It opens LUMI AI resources to Polish scientists, companies, start-ups and SMEs.
- **PLGrid LLM Lab** serves large language models, embedding models and vision-language models to researchers.
  - Its API follows the OpenAI API standard, so existing tools connect without changes.
  - Usage is billed in credits mapped to computational grants.
  - The guide states that administrators do not see the content of requests or responses.
- **LokAI** is an assistant integrated into the PLGrid environment, with search over the user's own files.

**Cloud and storage**
- An OpenStack cloud with S3-compatible object storage and POSIX disk resources.
- Tape libraries for long-term storage.
- RODBUK, a research-data repository.
- Onedata federations operated on top of these resources (see `../onedata/`).

**Access for partners**
- PLGrid resources are free of charge for Polish science within the grant system.
- Researchers collaborating with Polish scientists can use them, and enterprises and public administration can use them on commercial terms.
- How to use the resources: https://www.cyfronet.pl/en/offer/how-to-use-the-resources
- Collaboration within projects: https://www.cyfronet.pl/en/offer/collaboration-within-projects

**European infrastructure roles**
- Co-creator of the Polish node of the EOSC Federation, with staff in its technical operation and technical architecture roles.
- Provider of the EOSC Portal and developer of its Marketplace service in earlier EOSC projects.
- Member of the EGI federation, operating the default Oneprovider of EGI DataHub.
- Leader of Poland's National Competence Centre in HPC (EuroCC), a contact and access point for HPC for academia, companies and public administration.
- Partner in LUMI consortium activities and in LUMI-Q, which gives Polish users access to a quantum computer. National projects such as AQUILA prepare a hybrid quantum-classical computing environment.

## Fit with recurring themes in European research and innovation

- **AI compute capacity:** GPU supercomputers and an AI Factory, with a track record of training national language models.
- **The HPC end of the compute continuum:** the same data federation (Onedata) reaches Cyfronet's HPC, its cloud and partners' sites.
- **Open science and EOSC:** a node operator and a long-standing EOSC service provider.
- **Sovereign infrastructure:** Polish and European resources under public operation, with hosted models that keep requests private.
- **Industry access:** commercial use of Helios, the National Competence Centre and AI Factory services for SMEs and start-ups.

## In this folder

- `CASE-STUDIES.md`: projects where Cyfronet's infrastructure carried the work, and what it provided.
- `GLOSSARY.md`: systems, programmes, initiatives and organisations, with links.
- `BIBLIOGRAPHY.md`: related papers.

## Further reading

- Cyfronet: https://www.cyfronet.pl/en/
- What Cyfronet does: https://www.cyfronet.pl/en/about-us/what-we-do
- Language models at Cyfronet: https://www.cyfronet.pl/en/projects/initiatives/llm
- Gaia AI Factory: https://www.cyfronet.pl/en/projects/initiatives/eurohpc-ju/gaia-ai-factory and https://gaia.plgrid.pl
- EuroHPC page on Gaia: https://www.eurohpc-ju.europa.eu/poland-gaia-ai-factory_en
- PLGrid LLM Lab guide (the guide names the service PLGrid Forge): https://guide.plgrid.pl/en/integrated-platforms/plgrid_forge
- Ongoing international projects: https://www.cyfronet.pl/en/projects/international-projects?state=ongoing
