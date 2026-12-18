# Runtime prediction and digital twins: knowing how long work will take, before it runs

The group at AGH University of Krakow builds learned models that predict how long a computing job or a pipeline task will take on a given resource, and serves those predictions to the schedulers that decide where and when work runs. Its predictor serves the job broker of the ALICE Grid at CERN. In the SPICE project, a pipeline predictor and a cluster simulator support task placement across edge and cloud clusters. The next step, set out in our ICSOC 2026 project paper, is a digital twin of pipeline execution: a calibrated, simulated copy of a Kubernetes cluster on which a scheduler can try a placement before committing real resources.

## The problem it solves

Schedulers decide with estimates. On a grid, a job declares a time limit set by hand; a job whose limit does not fit the time left on a node's slot is not admitted, even when it would have finished in time. Hand-set limits are rough, so free capacity goes unused. On the compute continuum the choice is harder still: a task can run at the edge, in a cloud or on HPC, and the right choice depends on how long it will take, what it will cost and how much energy it will use on each option, and on where its data are.

## What we build

**A learned runtime predictor in a production job broker (ALICE Grid, CERN)**
- The predictor estimates a job's runtime at brokering time, from what the broker knows about the job then, and the broker uses the estimate to fit jobs into the time left on each node.
- Separate models serve the main kinds of job (CPU-bound production jobs, I/O-bound analysis jobs), behind a prediction service the broker calls over REST.
- Meta-learning lets the model adapt to new kinds of jobs quickly, without retraining from scratch.
- Rollout was staged: predictions were first checked in shadow mode on production data, then put on the broker's critical path.

**A pipeline predictor and a simulator for the compute continuum (SPICE)**
- The Pipeline Predictor gives SPICE's task-placement component (the Cognitive Mapper) predictions, over a REST API, of how long a task will take on each cluster option, what it will cost and how much energy it will use, together with forecasts of platform workload and of the resources available on each node.
- Its models are trained on telemetry from runs on the SPICE testbed.
- CCPerfSim simulates task execution under resource contention in heterogeneous edge and cloud clusters, so that predictor models can be tested for feasibility before deployment.

**A digital twin of pipeline execution (the direction set out in the ICSOC 2026 project paper)**
- Measurements of a pipeline's tasks on the nodes of a Kubernetes cluster calibrate a runtime model for each task type and node type.
- A service runs the pipeline on a simulated copy of the calibrated cluster in real time, so that a scheduler can place the pipeline's tasks on the twin as they become ready.
- A task-by-task comparison of a real run with the twin's run shows where the twin errs.
- The twin also simulates where each task's inputs are and what reading them costs, calibrated from the access metrics the Onedata Python client reports, so a scheduler can compare, for example, an edge and a cloud cluster for a pipeline without running the pipeline on either.

## How it connects to the other building blocks

- **Onedata** (`../onedata/`) knows where data are; using that knowledge in prediction and placement is the direction set out in the ICSOC 2026 project paper, and the twin will calibrate data-access costs from Onedata's client metrics.
- **HyperFlow** (`../workflows-hyperflow/`) runs scientific workflows on Kubernetes, where knowing task runtimes in advance helps scheduling; the group's runtime-prediction work began with scientific-workflow jobs.
- **Cyfronet** (`../cyfronet/`) hosts the infrastructure that collects ALICE job traces.

## Fit with recurring themes in European research and innovation

- **Efficient use of compute capacity:** more work admitted into existing resources, by replacing hand-set limits with learned estimates.
- **Compute continuum orchestration:** placement decisions across edge and cloud clusters informed by predicted runtime, cost and energy.
- **Energy and sustainability:** energy is one of the predicted quantities used for placement.
- **Digital twins of infrastructure:** simulated, calibrated copies of clusters for testing scheduling decisions without spending real resources.
- **Machine learning in operations:** models that adapt to new workloads and are checked in shadow mode before they decide.

## In this folder

- `CASE-STUDIES.md`: the ALICE job broker, SPICE task placement, and the digital-twin direction.
- `GLOSSARY.md`: terms, systems and methods, with links.
- `BIBLIOGRAPHY.md`: related papers, with links to the PDFs.

## Further reading

- ALICE experiment: https://alice-collaboration.web.cern.ch
- JAliEn, the ALICE Grid middleware: https://gitlab.cern.ch/jalien/jalien
- SPICE project: https://spice-platform.eu/
