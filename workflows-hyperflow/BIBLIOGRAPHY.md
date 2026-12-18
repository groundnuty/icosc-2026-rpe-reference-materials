# Scientific workflows and HyperFlow: papers

Papers on the HyperFlow workflow engine, cloud-native workflow management and agentic workflow generation. Where no open author version exists, the entry gives the bibliographic record only.

### 1. From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation

- **Citation:** Bartosz Baliś, Michał Orzechowski, Piotr Kica, Michał Dygas and Michał Kuszewski. *From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation*. Euro-Par 2026 (Springer LNCS); arXiv:2604.21910, April 2026.
- **Local PDF:** [2026-europar-research-question-to-scientific-workflow-agentic-ai.pdf](papers/2026-europar-research-question-to-scientific-workflow-agentic-ai.pdf) (14 pages)
- **arXiv:** https://arxiv.org/abs/2604.21910
- **Version:** arXiv v1 (23 April 2026, LLNCS layout, 14 pages).
- **Contribution:** A three-layer agentic architecture (LLM intent extraction, deterministic workflow generators, expert-authored Skills) that turns a natural-language research question into a HyperFlow workflow running on Kubernetes, evaluated on the 1000 Genomes workflow.

### 2. Towards cloud-native scientific workflow management

- **Citation:** Michał Orzechowski, Bartosz Baliś and Krzysztof Janecki. *Towards cloud-native scientific workflow management*. arXiv:2408.15445, August 2024.
- **Local PDF:** [2024-arxiv-towards-cloud-native-scientific-workflow-management.pdf](papers/2024-arxiv-towards-cloud-native-scientific-workflow-management.pdf) (13 pages)
- **DOI:** https://doi.org/10.48550/arXiv.2408.15445
- **arXiv:** https://arxiv.org/abs/2408.15445
- **Version:** arXiv v1 (27 August 2024).
- **Contribution:** Compares execution models for scientific workflows on Kubernetes (job-based, job-based with task clustering, and a proposed auto-scalable worker-pool model), implemented in HyperFlow and evaluated on a large Montage workflow.

### 3. Reproducibility of Computational Experiments on Kubernetes-Managed Container Clouds with HyperFlow

- **Citation:** Michał Orzechowski, Bartosz Baliś, Renata G. Słota and Jacek Kitowski. *Reproducibility of Computational Experiments on Kubernetes-Managed Container Clouds with HyperFlow*. Computational Science, ICCS 2020, Springer LNCS, 2020, pp. 220-233.
- **Local PDF:** none
- **DOI:** https://doi.org/10.1007/978-3-030-50371-0_16
- **Free reader copy at PubMed Central (publisher version; re-use terms not verified, so it is not redistributed here):** https://pmc.ncbi.nlm.nih.gov/articles/PMC7302264/
- **Version:** Published version via the DOI.
- **Contribution:** Conserves everything needed to repeat a computational experiment run by HyperFlow on Kubernetes (procedure, data, execution environment, deployment) as an Experiment Digital Object published on Zenodo, supporting repetition, replication and partial re-execution; evaluated with a genomics workflow.

### 4. Scientific Workflow Management on Hybrid Clouds with Cloud Bursting and Transparent Data Access

- **Citation:** Bartosz Baliś, Michał Orzechowski, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Scientific Workflow Management on Hybrid Clouds with Cloud Bursting and Transparent Data Access*. Computational Science, ICCS 2021, Springer LNCS, 2021, pp. 243-255.
- **Local PDF:** none
- **DOI:** https://doi.org/10.1007/978-3-030-77961-0_21
- **Version:** Published version via the DOI.
- **Contribution:** HyperFlow workflow management on hybrid clouds combining cloud bursting with transparent data access through Onedata.

### 5. Transparent Data Access for Scientific Workflows Across Clouds

- **Citation:** Michał Orzechowski, Bartosz Baliś, Łukasz Dutka, Renata G. Słota and Jacek Kitowski. *Transparent Data Access for Scientific Workflows Across Clouds*. Euro-Par 2019: Parallel Processing Workshops, Springer LNCS, 2020, pp. 751-755.
- **Local PDF:** [2019-europar-ws-transparent-data-access-scientific-workflows-across-clouds.pdf](papers/2019-europar-ws-transparent-data-access-scientific-workflows-across-clouds.pdf) (5 pages)
- **DOI:** https://doi.org/10.1007/978-3-030-48340-1_62
- **Version:** Author camera-ready version (5 pages).
- **Contribution:** Combines global data access with block-level optimisation of data transfer, so that a remote job moves only the blocks it reads; implemented with HyperFlow and Onedata.

## Papers by the wider group

Papers by colleagues in the wider AGH group on the HyperFlow engine, on serverless and cloud execution of scientific workflows, and on a cloud pipeline for RNA-sequencing data built around the STAR aligner. Open copies (arXiv) are included; for the other papers the entry gives the citation and DOI, and the typeset version is reached through the DOI.

### 6. HyperFlow: A model of computation, programming approach and enactment engine for complex distributed workflows

- **Citation:** Bartosz Baliś. *HyperFlow: A model of computation, programming approach and enactment engine for complex distributed workflows*. Future Generation Computer Systems 55, 2016, pp. 147-162.
- **DOI:** https://doi.org/10.1016/j.future.2015.08.015
- **Version:** Published version via the DOI.
- **Contribution:** The core HyperFlow paper: a process-network model of computation, a programming approach that pairs a declarative description of the workflow structure with activity code in a mainstream scripting language, and an enactment engine capable of fully decentralised, distributed execution, together with the provenance model and workflow examples reimplemented from other systems.

### 7. Increasing Scientific Workflow Programming Productivity with HyperFlow

- **Citation:** Bartosz Baliś. *Increasing Scientific Workflow Programming Productivity with HyperFlow*. 9th Workshop on Workflows in Support of Large-Scale Science (WORKS), SC14, IEEE, 2014, pp. 59-69.
- **DOI:** https://doi.org/10.1109/WORKS.2014.10
- **Version:** Published version via the DOI.
- **Contribution:** An early workshop paper on HyperFlow: it combines a declarative workflow description with low-level scripting on node.js, rests on a process-network model of computation, and compares the approach with related solutions on example workflows from several domains, including flood threat assessment.

### 8. A Lightweight Approach for Deployment of Scientific Workflows in Cloud Infrastructures

- **Citation:** Bartosz Baliś, Kamil Figiela, Maciej Malawski, Maciej Pawlik and Marian Bubak. *A Lightweight Approach for Deployment of Scientific Workflows in Cloud Infrastructures*. Parallel Processing and Applied Mathematics, PPAM 2015, Springer LNCS, 2016, pp. 281-290.
- **DOI:** https://doi.org/10.1007/978-3-319-32149-3_27
- **Version:** Published version via the DOI.
- **Contribution:** A deployment model for scientific workflows in which an instance of the workflow runtime is created on demand in the cloud as part of the workflow application, implemented in HyperFlow and illustrated by its integration with the PLGrid infrastructure and the PaaSage cloud platform.

### 9. Cloud Infrastructure Automation for Scientific Workflows

- **Citation:** Bartosz Baliś, Michał Orzechowski, Krystian Pawlik, Maciej Pawlik and Maciej Malawski. *Cloud Infrastructure Automation for Scientific Workflows*. Parallel Processing and Applied Mathematics, PPAM 2019, Springer LNCS, 2020, pp. 287-297.
- **DOI:** https://doi.org/10.1007/978-3-030-43229-4_25
- **Version:** Published version via the DOI.
- **Contribution:** Automates the provisioning of cloud infrastructure for scientific workflows with widely used tools such as Terraform, keeping infrastructure description separate from workflow description, and integrates the solution with HyperFlow in auto-scaling experiments on a containerised cluster and on a hybrid of that cluster and a function-as-a-service platform.

### 10. Auto-scaling of Scientific Workflows in Kubernetes

- **Citation:** Bartosz Baliś, Andrzej Broński and Mateusz Szarek. *Auto-scaling of Scientific Workflows in Kubernetes*. Computational Science, ICCS 2022, Springer LNCS, 2022, pp. 33-40.
- **DOI:** https://doi.org/10.1007/978-3-031-08754-7_5
- **Reader copy (ICCS conference archive):** https://www.iccs-meeting.org/archive/iccs2022/papers/133510029.pdf
- **Version:** Published version via the DOI.
- **Contribution:** Proposes auto-scaling of Kubernetes clusters tailored to scientific workflows, where a predictive policy uses the known workflow structure to forecast near-future resource demand, and shows with HyperFlow and the Montage workflow that it improves elasticity, execution time and cost compared with a reactive policy.

### 11. Serverless Containers – Rising Viable Approach to Scientific Workflows

- **Citation:** Krzysztof Burkat, Maciej Pawlik, Bartosz Baliś, Maciej Malawski, Karan Vahi, Mats Rynge, Rafael Ferreira da Silva and Ewa Deelman. *Serverless Containers – Rising Viable Approach to Scientific Workflows*. 2021 IEEE 17th International Conference on eScience (eScience), IEEE, 2021, pp. 40-49.
- **Local PDF:** [2021-escience-serverless-containers-scientific-workflows.pdf](papers/2021-escience-serverless-containers-scientific-workflows.pdf) (13 pages)
- **DOI:** https://doi.org/10.1109/ESCIENCE51609.2021.00014
- **arXiv:** https://arxiv.org/abs/2010.11320
- **Version:** arXiv v1 (21 October 2020, 13 pages); the typeset version is reached through the DOI.
- **Contribution:** Evaluates serverless container platforms (AWS Fargate and Google Cloud Run) for scientific workflows by extending HyperFlow to run on them, with cost-performance, delay, elasticity and scalability measurements on real workflows, and concludes that serverless containers are a viable execution platform.

### 12. Serverless Computing for Scientific Applications

- **Citation:** Maciej Malawski and Bartosz Baliś. *Serverless Computing for Scientific Applications*. IEEE Internet Computing 26(4), 2022, pp. 53-58.
- **Local PDF:** [2022-ieee-internet-computing-serverless-computing-scientific-applications.pdf](papers/2022-ieee-internet-computing-serverless-computing-scientific-applications.pdf) (9 pages)
- **DOI:** https://doi.org/10.1109/MIC.2022.3168810
- **arXiv:** https://arxiv.org/abs/2309.01681
- **Version:** arXiv v1 (4 September 2023, CC BY 4.0, 9 pages); the typeset version is reached through the DOI.
- **Contribution:** A perspective on the landscape of serverless computing for scientific applications that weighs its advantages and problems, proposes a science-oriented architecture for a serverless computing framework based on existing designs, and outlines current trends and future directions.

### 13. Optimizing STAR Aligner for High Throughput Computing in the Cloud

- **Citation:** Piotr Kica, Sabina Lichołai, Michał Orzechowski and Maciej Malawski. *Optimizing STAR Aligner for High Throughput Computing in the Cloud*. 2024 IEEE International Conference on Cluster Computing Workshops (CLUSTER Workshops), IEEE, 2024, pp. 162-163 (poster).
- **Local PDF:** [2024-cluster-optimizing-star-aligner-high-throughput-computing-cloud.pdf](papers/2024-cluster-optimizing-star-aligner-high-throughput-computing-cloud.pdf) (2 pages)
- **DOI:** https://doi.org/10.1109/CLUSTERWORKSHOPS61563.2024.00039
- **arXiv:** https://arxiv.org/abs/2409.05886
- **Version:** arXiv v1 (26 August 2024, CC BY 4.0, 2 pages); the typeset version is reached through the DOI.
- **Contribution:** Proposes a scalable cloud-native architecture on AWS for the Transcriptomics Atlas pipeline, built around the resource-intensive STAR aligner and aimed at very large volumes of RNA-sequencing data, with optimisations such as early stopping, right-sized resources and a newer genome release that save computation.

### 14. Serverless Approach to Running Resource-Intensive STAR Aligner

- **Citation:** Piotr Kica, Michał Orzechowski and Maciej Malawski. *Serverless Approach to Running Resource-Intensive STAR Aligner*. CCGrid 2025 (poster); arXiv:2504.05078, April 2025.
- **Local PDF:** [2025-ccgrid-serverless-approach-resource-intensive-star-aligner.pdf](papers/2025-ccgrid-serverless-approach-resource-intensive-star-aligner.pdf) (3 pages)
- **DOI:** https://doi.org/10.48550/arXiv.2504.05078
- **arXiv:** https://arxiv.org/abs/2504.05078
- **Version:** arXiv v1 (7 April 2025, CC BY 4.0, 3 pages).
- **Contribution:** Analyses which serverless services can run the memory-hungry STAR aligner, deploys a STAR-based pipeline on the AWS ECS service with several optimisations, and compares it with a virtual-machine solution, finding serverless a valid alternative for small-scale batch processing while virtual machines remain preferable at large scale.

### 15. Accelerating Cloud-Based Transcriptomics: Performance Analysis and Optimization of the STAR Aligner Workflow

- **Citation:** Piotr Kica, Sabina Lichołai, Michał Orzechowski and Maciej Malawski. *Accelerating Cloud-Based Transcriptomics: Performance Analysis and Optimization of the STAR Aligner Workflow*. Computational Science, ICCS 2025, Springer LNCS, 2025, pp. 257-265.
- **Local PDF:** [2025-iccs-accelerating-cloud-based-transcriptomics-star-aligner-workflow.pdf](papers/2025-iccs-accelerating-cloud-based-transcriptomics-star-aligner-workflow.pdf) (15 pages)
- **DOI:** https://doi.org/10.1007/978-3-031-97635-3_31
- **arXiv:** https://arxiv.org/abs/2506.12611
- **Version:** arXiv v1 (14 June 2025, CC BY 4.0, 15 pages); the typeset version is reached through the DOI.
- **Contribution:** Adapts the Transcriptomics Atlas pipeline for cost-efficient, high-throughput processing in the cloud with a scalable architecture for the STAR aligner, measures the effect of individual optimisations in medium-scale experiments, and validates the design in a large-scale run, including the choice of instance type and the use of spot instances.

### 16. Towards LLM-assisted Execution Planning and Optimizing of Bioinformatics Batch Processing

- **Citation:** Piotr Kica, Michał Orzechowski and Maciej Malawski. *Towards LLM-assisted Execution Planning and Optimizing of Bioinformatics Batch Processing*. Proceedings of the 18th IEEE/ACM International Conference on Utility and Cloud Computing (UCC 2025), ACM, December 2025, pp. 1-2.
- **DOI:** https://doi.org/10.1145/3773274.3774664
- **Version:** Published version via the DOI.
- **Contribution:** Investigates how large language models can support the design and optimisation of bioinformatics applications through a human-in-the-loop workflow, assessed by comparing LLM-generated solutions with the architectures and optimisations used in the Transcriptomics Atlas pipeline.

## See also (in other folders)

- [Cloud-native Onedata data layer with location-aware workflows (CCGrid 2026)](../onedata/papers/2026-ccgrid-continuumri-cloud-native-data-layer-location-aware-workflows.pdf)
