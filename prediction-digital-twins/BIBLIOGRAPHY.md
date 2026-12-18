# Job-runtime prediction and digital twins: papers

The pipeline predictor that AGH develops for SPICE is described in the paper below, stored in the onedata folder. The SPICE predictor, the CCPerfSim simulator and the digital twin of pipeline execution are also covered in the ICSOC 2026 project paper: [PDF](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf).

### 1. Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE

- **Citation:** Michał Orzechowski, Piotr Kica, Mikołaj Zasada, Łukasz Opioła, Bartosz Kryza, Jakub Liput, Agnieszka Raczek, Jakub Karczewski, Wojciech Szmelich, Darin Nikolow, Łukasz Dutka, Bartosz Baliś, Renata G. Słota and Jacek Kitowski. *Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE*. KU KDM 2026, eighteenth ACC Cyfronet AGH HPC users conference, Zakopane, 13-15 April 2026, Proceedings (eds. M. Magryś, M. Bubak, R. Pająk, A. Zemła), Kraków: ACC Cyfronet AGH, 2026, pp. 37-38, ISBN 978-83-61433-51-4.
- **Local PDF:** [2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf](../onedata/papers/2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf) (2 pages)
- **Catalogue record (AGH BaDAP):** https://badap.agh.edu.pl/publikacja/167204
- **Version:** Author's final two-page text (word-processor export), not the typeset proceedings page.
- **Contribution:** Summarises AGH's contributions to SPICE: a Onedata-based smart data management layer with predictive data movement and LLM-based data discovery, and an ML-based pipeline predictor feeding a cognitive mapper for hybrid scheduling.

## Papers by the wider group

Papers by colleagues in the wider AGH group on predicting the run times of computational jobs and on observability of scientific applications, the telemetry on which runtime prediction and a digital twin of pipeline execution depend. The observability paper is on arXiv and included; for the other papers the entry gives the citation and DOI, and the typeset version is reached through the DOI.

### 2. Evaluation of Machine Learning Techniques for Predicting Run Times of Scientific Workflow Jobs

- **Citation:** Bartosz Baliś and Michał Grabowski. *Evaluation of Machine Learning Techniques for Predicting Run Times of Scientific Workflow Jobs*. Parallel Processing and Applied Mathematics, PPAM 2022, Springer LNCS, 2023, pp. 197-208.
- **DOI:** https://doi.org/10.1007/978-3-031-30442-2_15
- **Version:** Published version via the DOI.
- **Contribution:** Evaluates machine learning techniques for predicting the execution times of scientific workflow jobs, comparing regressors, staged with unstaged prediction pipelines, the granularity of job categorisation, and global with per-job-type models, and proposes a novel prediction model based on symbolic regression, with a discussion of interpretability and suitable performance metrics.

### 3. Improving prediction of computational job execution times with machine learning

- **Citation:** Bartosz Baliś, Tomasz Lelek, Jakub Bodera, Michał Grabowski and Costin Grigoraş. *Improving prediction of computational job execution times with machine learning*. Concurrency and Computation: Practice and Experience 36(2), 2024, article e7905 (online 12 September 2023).
- **DOI:** https://doi.org/10.1002/cpe.7905
- **Version:** Published version via the DOI.
- **Contribution:** Evaluates machine learning techniques for predicting the execution time of computational jobs with a staged prediction method on data from scientific workflow management and from the ALICE experiment at CERN, comparing global per-workflow models with specialised per-job models, the prediction granularity of the initial stage, feature sets with feature-importance analysis, and symbolic regression.

### 4. Fast Prediction of Job Execution Times in the ALICE Grid Through GPU-Based Inference with Quantization and Sparsity Techniques

- **Citation:** Tomasz Lelek, Szymon Mazurek, Maciej Wielgosz and Bartosz Baliś. *Fast Prediction of Job Execution Times in the ALICE Grid Through GPU-Based Inference with Quantization and Sparsity Techniques*. Computational Science, ICCS 2025, Springer LNCS, 2025, pp. 97-105.
- **DOI:** https://doi.org/10.1007/978-3-031-97635-3_12
- **Reader copy (ICCS conference archive):** https://www.iccs-meeting.org/archive/iccs2025/papers/159060089.pdf
- **Version:** Published version via the DOI.
- **Contribution:** A latency-optimised neural network that predicts job execution times for the ALICE experiment at CERN in place of static time-to-live allocations, with GPU inference accelerated by quantisation, sparsity, quantisation-aware training and graph compilation, and evaluated for online prediction of individual samples and of larger batches.

### 5. Towards observability of scientific applications

- **Citation:** Bartosz Baliś, Konrad Czerepak, Albert Kuzma, Jan Meizner and Lukasz Wronski. *Towards observability of scientific applications*. arXiv:2408.15439, August 2024.
- **Local PDF:** [2024-arxiv-towards-observability-of-scientific-applications.pdf](papers/2024-arxiv-towards-observability-of-scientific-applications.pdf) (7 pages)
- **DOI:** https://doi.org/10.48550/arXiv.2408.15439
- **arXiv:** https://arxiv.org/abs/2408.15439
- **Version:** arXiv v1 (27 August 2024, 7 pages).
- **Contribution:** Proposes and evaluates an end-to-end observability solution for scientific computing on HPC clusters, covering application-level metrics, instrumentation, context propagation and tracing, with analysis through DataFrames and Jupyter instead of dashboards, evaluated on medical scientific pipelines.
