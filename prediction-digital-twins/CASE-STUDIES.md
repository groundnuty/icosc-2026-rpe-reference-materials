# Runtime prediction and digital twins: case studies

---

## 1. The ALICE Grid job broker at CERN (in production since August 2026)

**Context.** ALICE is one of the large experiments at the CERN Large Hadron Collider. Its Grid, run with the JAliEn middleware, sends jobs to computing sites around the world; a central job broker matches waiting jobs to free slots on worker nodes. AGH University of Krakow has worked with the ALICE Grid team on job-runtime prediction since 2022, with published results on ALICE Grid jobs since 2023, funded by the Polish Ministry of Science programme supporting Polish research teams in international research infrastructure projects; Bartosz Baliś leads the team. The group also works with ALICE on monitoring data (see `../onedata/CASE-STUDIES.md`, case study 7). The predictor runs in production in the JAliEn job broker (TRL 7 to 9).

**What our technology does.** Each job carries a hand-set time limit, and the broker admits a job to a slot only if that limit fits the time left on the slot. Our learned predictor estimates the job's actual runtime at brokering time, and the broker uses the prediction to fit jobs into the time left on each node. Models are trained on job traces streamed from ALICE monitoring into infrastructure at Cyfronet, with separate models for production and analysis jobs; meta-learning lets them adapt to new kinds of jobs without retraining from scratch. The predictor runs as a REST service the broker calls, with fast GPU-based inference. AGH integrated it into the JAliEn job broker in stages: shadow mode on production data first, then predictions on the broker's critical path, with feedback from production used to improve the models.

**Features in use.** REST prediction service; GPU inference with quantisation and sparsity; job traces from the MonALISA monitoring system; Kubernetes and PostgreSQL at Cyfronet; separate models per job type; meta-learning for adaptation; staged rollout from shadow mode to production.

**Read more.**
- ALICE: https://alice-collaboration.web.cern.ch
- JAliEn: https://gitlab.cern.ch/jalien/jalien
- The monitoring-data pipeline at CHEP 2024: https://indico.cern.ch/event/1338689/contributions/6010889/
- *Improving prediction of computational job execution times with machine learning*, Concurrency and Computation: Practice and Experience, 2024 (Baliś, Lelek, Bodera, Grabowski, Grigoraş): https://doi.org/10.1002/cpe.7905
- *Fast Prediction of Job Execution Times in the ALICE Grid Through GPU-Based Inference with Quantization and Sparsity Techniques*, ICCS 2025 (Lelek, Mazurek, Wielgosz, Baliś): https://doi.org/10.1007/978-3-031-97635-3_12
- *Evaluation of Machine Learning Techniques for Predicting Run Times of Scientific Workflow Jobs*, PPAM 2022 (Baliś, Grabowski): https://doi.org/10.1007/978-3-031-30442-2_15

---

## 2. Task placement across edge and cloud clusters in SPICE (2025 to 2027)

**Context.** SPICE (Smart Data Pipelines for the Cognitive Compute Continuum) places pipeline tasks on edge and cloud clusters (see `../onedata/CASE-STUDIES.md`, case study 1). Its Cognitive Mapper chooses where each task runs.

**What our technology does.** The Pipeline Predictor tells the Mapper, over a REST API, how long a task will take on each cluster option, what it will cost and how much energy it will use, and forecasts the platform's workload and the resources available on each node. Its models are trained on telemetry from the SPICE testbed. CCPerfSim, a simulator of task execution under resource contention in heterogeneous edge and cloud clusters, tests whether the models are feasible before they are used. A Data Movement Predictor, a separate model, forecasts pipeline runs so that data can be placed ahead of the tasks that need them.

**Features in use.** REST APIs; Karmada multi-cluster placement; Airflow pipelines; models trained on testbed telemetry; simulation under resource contention.

**Read more.**
- The ICSOC 2026 project paper *From Data Federation to Agent-Consumable Services* ([PDF](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)), Sections 3 and 6.
- *Smart Data Management and ML-based Workflow Prediction for Cognitive Compute Continuum in SPICE*, KU KDM 2026 ([PDF](../onedata/papers/2026-kukdm-smart-data-management-ml-workflow-prediction-spice.pdf)).
- SPICE: https://spice-platform.eu/

---

## 3. A digital twin of pipeline execution (the direction we are taking)

**Context.** Set out in the ICSOC 2026 project paper as the next step beyond SPICE.

**What it will do.** CCPerfSim grows into a digital twin of a pipeline's execution. Measurements of the pipeline's tasks on the nodes of a Kubernetes cluster calibrate a runtime model for each task type and node type. A service runs the pipeline on a simulated copy of the calibrated cluster in real time, so that a scheduler can place the pipeline's tasks on it as they become ready. A task-by-task comparison of a real run with the twin's run shows where the twin errs. The twin also simulates where each task's inputs are and what reading them costs, calibrated from the access metrics of the Onedata Python client. In SPICE's laser-cutting pilot, it would let a scheduler compare an edge and a cloud cluster for a pipeline without running the pipeline on either.

**Building blocks it reuses.** CCPerfSim, and the access metrics of the Onedata Python client for data-access costs (`../onedata/`).

**Read more.**
- The ICSOC 2026 project paper ([PDF](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)), Section 7, "A digital twin of pipeline execution".
