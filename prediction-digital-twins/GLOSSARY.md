# Glossary: job-runtime prediction and digital twins

This glossary explains the terms behind AGH's work on predicting job runtimes for the ALICE Grid job broker at CERN, the runtime-prediction and placement components of the SPICE platform (the Pipeline Predictor and the CCPerfSim simulator), and the planned digital twin of a pipeline's execution on a Kubernetes cluster. All links were checked on 2026-12-16; entries marked "(blocks automated access)" exist but refuse scripted requests.

## Concepts

**Admission control** (job admission): a rule that decides whether a job or task may enter a resource now, must wait, or is refused. In batch and Grid systems it usually compares a declared requirement, such as a time limit, with what the target resource can still offer.
*Why it matters here:* the ALICE Grid job broker admits a job to a node slot only if the job's hand-set time to live fits the slot's remaining window, and our ICSOC 2026 poster describes a learned runtime predictor that fits jobs into the time left on each node instead.
*Read more:* [Wikipedia: Admission control](https://en.wikipedia.org/wiki/Admission_control) · [JAliEn documentation](https://jalien.docs.cern.ch/)

**Backfill scheduling**: a batch-scheduler technique that starts a short job ahead of the queue when it fits into a gap without delaying the jobs already waiting. It relies on runtime estimates, so poor estimates waste the gaps or break the guarantee.
*Why it matters here:* backfilling is a long-standing use of job runtime estimates in supercomputer schedulers, and our ICSOC 2026 project paper lists coupling the data layer with supercomputer batch schedulers such as Slurm as future work.
*Read more:* [Slurm scheduling configuration](https://slurm.schedmd.com/sched_config.html) · [Wikipedia: Job scheduler](https://en.wikipedia.org/wiki/Job_scheduler)

**Calibration** (of a simulator or twin): fitting a model's parameters to measurements so that its outputs match what was observed on the real system.
*Why it matters here:* in the plan for a digital twin of pipeline execution, measured runs of a pipeline's tasks on the nodes of a Kubernetes cluster calibrate a runtime model for each task type and node type, and a task-by-task comparison with the real run shows where the twin errs.
*Read more:* [Wikipedia: Calibration](https://en.wikipedia.org/wiki/Calibration) · [WRENCH, a simulation workbench for workflows and clusters](https://wrench-project.org/)

**Censoring** (in runtime data): a job killed at its time limit, or still running when the log was cut, gives only a lower bound on its runtime. A predictor trained on such records as if they were complete runtimes is biased towards short values, and survival-analysis methods exist to treat the bound as a bound.
*Why it matters here:* time limits such as the TTL in the ALICE job broker produce exactly this situation in job logs, so runtime models trained on such logs have to account for jobs stopped at their limit.
*Read more:* [Wikipedia: Censoring (statistics)](https://en.wikipedia.org/wiki/Censoring_(statistics)) · [Wikipedia: Survival analysis](https://en.wikipedia.org/wiki/Survival_analysis)

**Cluster simulation** (simulation of clusters): running a software model of nodes, queues, networks and contention to test schedulers, placements or predictors without occupying real hardware.
*Why it matters here:* CCPerfSim, the SPICE simulator of task execution under resource contention in heterogeneous edge-cloud clusters, is used to test whether the runtime-prediction models are feasible.
*Read more:* [SimGrid](https://simgrid.org/) · [WRENCH](https://wrench-project.org/) · [KWOK, simulated Kubernetes nodes](https://kwok.sigs.k8s.io/)

**Compute continuum** (edge-cloud continuum): the landscape of sensors, edge devices, on-premises clusters, supercomputers and public clouds treated as one pool of places where a workload can run.
*Why it matters here:* SPICE stands for Smart data Pipelines for the Cognitive Compute Continuum, and its prediction and placement components choose among edge and cloud clusters that belong to different organisations.
*Read more:* [SPICE: about us](https://spice-platform.eu/about-us/) · [Wikipedia: Edge computing](https://en.wikipedia.org/wiki/Edge_computing)

**Concept drift**: change over time in the relationship between a model's inputs and the quantity it predicts, which makes a model fitted earlier less accurate. The usual responses are monitoring, retraining or adaptation.
*Why it matters here:* new kinds of jobs appearing in a production Grid are a drift case, and our ICSOC 2026 poster describes the ALICE predictor as adapting to new kinds of jobs without retraining.
*Read more:* [Gama et al., A survey on concept drift adaptation, ACM Computing Surveys 2014](https://doi.org/10.1145/2523813) (blocks automated access) · [Wikipedia: Concept drift](https://en.wikipedia.org/wiki/Concept_drift)

**Data locality**: placing computation where its data already is, or moving the data before the computation needs it, because moving data costs time and sometimes breaks privacy rules.
*Why it matters here:* the planned SPICE service for locality and placement lets the pipeline scheduler weigh moving data against moving computation, and lets agents see what a transfer costs, through the same service.
*Read more:* [Onedata overview](https://onedata.org/docs/stable/intro/overview) · [SPICE work packages (WP6 covers placement and transfer of data)](https://spice-platform.eu/work-packages/)

**Digital twin**: a software model of a physical or computing system that is calibrated against measurements and kept in step with the real system, so that decisions can be tried on the model first. Definitions differ between communities.
*Why it matters here:* a digital twin of a pipeline's execution on a Kubernetes cluster is the direction set out in our ICSOC 2026 project paper, which develops CCPerfSim into one so that a scheduler can place tasks on a simulated copy of the calibrated cluster.
*Read more:* [Wikipedia: Digital twin](https://en.wikipedia.org/wiki/Digital_twin) · [Digital Twin Consortium](https://www.digitaltwinconsortium.org/) (blocks automated access)

**Discrete-event simulation**: simulating a system as a sequence of events (a task arrives, starts, finishes) that change its state at discrete moments, with a clock that jumps from event to event rather than ticking.
*Why it matters here:* it is the common basis of cluster and workflow simulators such as SimGrid and WRENCH; the public sources describe CCPerfSim as a simulator of task execution under contention but do not state its engine.
*Read more:* [Wikipedia: Discrete-event simulation](https://en.wikipedia.org/wiki/Discrete-event_simulation) · [SimPy](https://simpy.readthedocs.io/en/latest/)

**Few-shot adaptation**: adjusting a trained model to a new task or data source from a handful of examples, without full retraining.
*Why it matters here:* a runtime predictor facing a new type of Grid job has little history for it, and our ICSOC 2026 poster describes the ALICE predictor as adapting to new kinds of jobs without retraining.
*Read more:* [Wikipedia: Few-shot learning](https://en.wikipedia.org/wiki/Few-shot_learning) · [Finn et al., MAML (arXiv)](https://arxiv.org/abs/1703.03400)

**Makespan**: the time from the start of the first task to the end of the last task of a workflow or batch, the most common objective of workflow scheduling.
*Why it matters here:* placement and scheduling decisions in SPICE and in HyperFlow are judged by how they change the completion time of a pipeline or workflow on a given cluster.
*Read more:* [Wikipedia: Heterogeneous earliest finish time (a makespan-oriented list scheduler)](https://en.wikipedia.org/wiki/Heterogeneous_earliest_finish_time) · [HyperFlow task agglomeration](https://github.com/hyperflow-wms/hyperflow/wiki/Task-agglomeration)

**Meta-learning** ("learning to learn"): training a model across many related tasks so that it can be adapted to a new task quickly, for example from few examples or a few gradient steps.
*Why it matters here:* it is the technique family for adapting runtime predictors to new job types quickly; the details of the ALICE predictor are left to its own publication.
*Read more:* [Wikipedia: Meta-learning](https://en.wikipedia.org/wiki/Meta-learning_(computer_science)) · [Finn et al., MAML (arXiv)](https://arxiv.org/abs/1703.03400) · [Nichol et al., first-order meta-learning (arXiv)](https://arxiv.org/abs/1803.02999)

**Model retraining**: refitting a prediction model on fresh data, on a schedule or when monitoring shows its accuracy has fallen. It is the baseline that adaptation without retraining is compared against.
*Why it matters here:* retraining a predictor for a Grid broker takes data collection, training and redeployment, which is the cost our ICSOC 2026 poster says the ALICE predictor avoids when new kinds of jobs appear.
*Read more:* [Wikipedia: MLOps](https://en.wikipedia.org/wiki/MLOps)

**Pilot job**: a job that acquires a resource and then pulls the real work units into it directly, instead of submitting each unit through the local batch queue. The term comes from Condor glide-ins.
*Why it matters here:* the ALICE Grid is built on a web service and a distributed agent model, and its JobAgents, which are started on site resources and request work from the central services, play the pilot role that the broker's admission decision serves.
*Read more:* [Wikipedia: Pilot job](https://en.wikipedia.org/wiki/Pilot_job) · [JAliEn computing element guide (JobAgents)](https://jalien.docs.cern.ch/site/ce_guide/)

**Runtime prediction** (job runtime or walltime prediction): estimating how long a job or task will run before it is scheduled, from features such as the job's type, inputs and the target machine.
*Why it matters here:* it is the subject of the ALICE job-broker work and of the SPICE Pipeline Predictor, which gives the Cognitive Mapper predicted duration, cost and energy for each placement option.
*Read more:* [JAliEn](https://alien.web.cern.ch/) · [SPICE](https://spice-platform.eu/)

**Task placement**: choosing the node or cluster on which each task of a pipeline runs, using predicted runtime, cost, energy and the location of the task's data.
*Why it matters here:* the SPICE Cognitive Mapper decides where each task runs and applies its decisions as Karmada placement policies, and our proposal is that the same placement service also tells agents where data is.
*Read more:* [Kubernetes: assigning Pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Karmada propagation policy](https://karmada.io/docs/userguide/scheduling/propagation-policy)

**Walltime and time to live (TTL)**: the wall-clock limit declared for a job or a site agent; the job is killed or refused when it would exceed it.
*Why it matters here:* in the ALICE job broker a hand-set TTL stands in for the unknown runtime, and the broker admits a job to a slot only if the TTL fits the slot's remaining window, which is the rule a predictor replaces with an estimate.
*Read more:* [Slurm: the --time option](https://slurm.schedmd.com/sbatch.html) · [JAliEn documentation](https://jalien.docs.cern.ch/)

**Workflow scheduling**: deciding when and on which resource each task of a workflow runs so that an objective such as makespan or cost is met while the task dependencies are respected.
*Why it matters here:* the SPICE runtime and HyperFlow both separate the workflow description from the scheduler, and predicted runtimes are the main input that a workflow scheduler lacks.
*Read more:* [HyperFlow simple scheduler (a template for plug-in schedulers)](https://github.com/hyperflow-wms/hyperflow-simple-scheduler) · [Wikipedia: Heterogeneous earliest finish time](https://en.wikipedia.org/wiki/Heterogeneous_earliest_finish_time)

## Standards and interfaces

**JDL** (Job Description Language): the text format in which a user describes a job for the ALICE Grid, including how it is split into sub-jobs.
*Why it matters here:* a job's JDL is what the broker sees when it decides where the job may run, and the JAliEn user documentation lists JDL splitting options.
*Read more:* [JAliEn tutorials](https://jalien.docs.cern.ch/user/tutorials/)

**Kubernetes scheduling framework**: the plug-in architecture of the Kubernetes scheduler, in which custom code can filter and score nodes at defined extension points.
*Why it matters here:* a learned runtime predictor or locality service can reach the scheduler through this extension mechanism, which is also what scheduler simulators exercise.
*Read more:* [Kubernetes: scheduling framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/) · [kube-scheduler-simulator](https://github.com/kubernetes-sigs/kube-scheduler-simulator)

## Software and components

**Apache Airflow**: an open-source platform for authoring, scheduling and monitoring workflows defined as Python code.
*Why it matters here:* the SPICE runtime translates pipelines written in its own pipeline language into Airflow workflows, which the Enactment Engine runs across clusters.
*Read more:* [Apache Airflow documentation](https://airflow.apache.org/docs/apache-airflow/stable/index.html)

**CCPerfSim**: a simulator of task execution under resource contention in heterogeneous edge-cloud clusters, developed in SPICE.
*Why it matters here:* it is used to test whether the Pipeline Predictor's models are feasible, and our ICSOC 2026 project paper develops it into a digital twin of pipeline execution.
*Read more:* [SPICE](https://spice-platform.eu/)

**Cognitive Mapper**: the SPICE component that decides where each task of a pipeline runs, learning from observed runs which cluster and node suit it, and applying its decisions as Karmada placement policies.
*Why it matters here:* it is the consumer of the Pipeline Predictor's forecasts and, once a Data Locality API exists, of data-location information from the data layer.
*Read more:* [SPICE](https://spice-platform.eu/) · [Karmada](https://karmada.io/docs/)

**Data Movement Predictor**: a SPICE prototype that learns from clients' access metrics when, and at which provider, each pipeline task will next run, and replicates the task's input ahead of the run where the latency saved is worth the storage cost.
*Why it matters here:* it is the data-side counterpart of runtime prediction, and its forecasts are meant to feed a Data Movement Scheduler that requests transfers through the Oneprovider transfer API.
*Read more:* [SPICE work packages](https://spice-platform.eu/work-packages/) · [Onedata documentation](https://onedata.org/docs/stable/intro/overview)

**Enactment Engine** (and AWPL): the SPICE runtime component that executes pipelines across clusters through Karmada. Pipelines are written in AWPL, a language of tasks, branches, loops and maps with resource hints, and are translated into Airflow workflows, with a converter to Apache Flink jobs for streaming.
*Why it matters here:* it is where predicted runtimes and placement decisions are carried out, and it makes pipelines observable at infrastructure, pod and application levels.
*Read more:* [SPICE](https://spice-platform.eu/) · [Apache Flink](https://flink.apache.org/)

**JAliEn** (Java ALICE Environment): the open-source Grid framework, built on a web service and a distributed agent model, that is the production environment for simulation, reconstruction and analysis of ALICE data. Its parts include the job broker, the computing-element service on each site and the JobAgents that run on site resources.
*Why it matters here:* the learned runtime predictor serves the JAliEn job broker, so JAliEn is the production system on which the prediction work is applied.
*Read more:* [JAliEn home page](https://alien.web.cern.ch/) · [Source repository at CERN](https://gitlab.cern.ch/jalien/jalien) · [Documentation](https://jalien.docs.cern.ch/)

**JAliEn job broker**: the central JAliEn service that matches queued jobs to the slots that site JobAgents offer.
*Why it matters here:* it is the point at which a job's runtime must be known, and the point where AGH's predictor replaces the hand-set time to live as the basis of admission, according to our ICSOC 2026 poster.
*Read more:* [JAliEn documentation](https://jalien.docs.cern.ch/) · [Source repository](https://gitlab.cern.ch/jalien/jalien)

**Karmada** (Kubernetes Armada): an open-source system for running applications across several Kubernetes clusters and clouds, with scheduling policies that say which clusters receive which resources.
*Why it matters here:* the SPICE Cognitive Mapper expresses its placement decisions as Karmada placement policies.
*Read more:* [Karmada documentation](https://karmada.io/docs/) · [Propagation policy](https://karmada.io/docs/userguide/scheduling/propagation-policy)

**kube-scheduler**: the default Kubernetes component that assigns each new Pod to a node by filtering out unsuitable nodes and scoring the rest.
*Why it matters here:* it is the baseline placement mechanism on a single cluster, and a digital twin of a Kubernetes cluster would model its behaviour together with the runtimes of the tasks it places.
*Read more:* [Kubernetes: kube-scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) · [Kubernetes: scheduling and eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/)

**KWOK** (Kubernetes WithOut Kubelet): a toolkit that sets up a cluster of thousands of simulated nodes in seconds, so that schedulers and controllers can be tested at scale on a laptop.
*Why it matters here:* it is an example of the existing ecosystem for simulating Kubernetes clusters, next to the Kubernetes scheduler simulator, on which cluster-twin work can build or with which it can interoperate.
*Read more:* [KWOK](https://kwok.sigs.k8s.io/) · [kube-scheduler-simulator](https://github.com/kubernetes-sigs/kube-scheduler-simulator)

**Pipeline Predictor**: the SPICE component that gives the Cognitive Mapper predictions, over a REST API, of a task's duration, cost and energy on each cluster option, together with forecasts of platform workload and of the resources available on each node.
*Why it matters here:* it is AGH's contribution to task placement in SPICE, and its training telemetry comes from runs on the SPICE testbed.
*Read more:* [SPICE](https://spice-platform.eu/) · [SPICE work packages](https://spice-platform.eu/work-packages/)

**Resource Ensemble Manager (REM)**: the SPICE component that admits compute requests with resource, placement and service-level requirements and a cost cap.
*Why it matters here:* it is the party with which the Cognitive Mapper agrees service levels, and the place where predicted costs and energy meet admission decisions.
*Read more:* [SPICE work packages (WP7 covers resource provisioning)](https://spice-platform.eu/work-packages/)

**SimGrid**: a framework for building simulators of distributed applications on distributed platforms, used to prototype and compare system designs and algorithms.
*Why it matters here:* it is the established base for cluster and workflow simulators, and WRENCH is built on it.
*Read more:* [SimGrid](https://simgrid.org/)

**Slurm**: an open-source workload manager for HPC clusters that queues, schedules and accounts for batch jobs, with backfill scheduling based on declared time limits.
*Why it matters here:* supercomputer jobs carry the same kind of declared time limit as ALICE jobs, and our ICSOC 2026 project paper names Slurm as a batch scheduler with which the data layer is to be coupled.
*Read more:* [Slurm documentation](https://slurm.schedmd.com/) · [Scheduling configuration](https://slurm.schedmd.com/sched_config.html)

**WRENCH**: an open-source workbench, built on SimGrid, for simulating supercomputers, clouds and scientific workflows, so that a scheduler or workflow system can be tried on a laptop.
*Why it matters here:* it is an established simulator for workflow-level what-if studies, and part of the ecosystem with which CCPerfSim can interoperate.
*Read more:* [WRENCH](https://wrench-project.org/) · [WfCommons](https://wfcommons.org/)

## Infrastructures and services

**ALICE Grid**: the distributed computing system, run with JAliEn, on which ALICE jobs execute at sites around the world; it is part of the Worldwide LHC Computing Grid.
*Why it matters here:* it is the production environment in which AGH's predictor operates, and its status is visible on the MonALISA monitoring pages.
*Read more:* [JAliEn home page](https://alien.web.cern.ch/) · [ALICE Grid monitoring](http://pcalimonitor.cern.ch/)

**CernVM-FS (CVMFS)**: a read-only, cached software distribution file system used across the LHC Grid to deliver experiment software to sites.
*Why it matters here:* JAliEn JobAgents and the computing-element service run from CVMFS, so changes to the broker and its agents reach sites without per-site installation.
*Read more:* [CernVM File System](https://cernvm.cern.ch/fs/) · [JAliEn computing element guide](https://jalien.docs.cern.ch/site/ce_guide/)

**MonALISA** (Monitoring Agents using a Large Integrated Services Architecture): a distributed monitoring framework, developed by Caltech and its partners, that provides monitoring, control and optimisation services for complex systems; ALICE uses it for Grid monitoring.
*Why it matters here:* monitoring streams are a natural source of job features and outcomes for a runtime predictor, and AGH presented a design for streaming MonALISA data into Onedata at CHEP 2024.
*Read more:* [MonALISA](https://monalisa.cern.ch/) · [ALICE Grid monitoring](http://pcalimonitor.cern.ch/) · [CHEP 2024 contribution](https://indico.cern.ch/event/1338689/contributions/6010889/)

**Worldwide LHC Computing Grid (WLCG)**: the global collaboration that provides computing and storage for the Large Hadron Collider experiments, including ALICE, ATLAS, CMS and LHCb.
*Why it matters here:* the ALICE Grid runs inside WLCG, which defines the site and storage landscape that the job broker must work within; its scale figures are on the CERN page.
*Read more:* [CERN: WLCG](https://home.cern/science/computing/grid) · [WLCG portal](https://wlcg.web.cern.ch)

## Projects and initiatives

**ALICE experiment** (A Large Ion Collider Experiment): the LHC experiment, run by the ALICE Collaboration, that studies heavy-ion collisions.
*Why it matters here:* its Grid jobs are the workload for which AGH's runtime predictor was built, in collaboration with CERN.
*Read more:* [ALICE Collaboration](https://alice-collaboration.web.cern.ch) · [CERN: ALICE](https://home.cern/science/experiments/alice)

**SPICE** (Smart data Pipelines for the Cognitive Compute Continuum): a Slovak-led applied research project, funded from the Slovak Recovery and Resilience Plan, that builds a platform for smart data pipelines across edge and cloud, with partners from Slovakia, Poland, Spain and Austria. AGH leads the work package on the smart decentralised data management layer.
*Why it matters here:* the Pipeline Predictor, CCPerfSim and the placement service are AGH's runtime-side contributions to SPICE.
*Read more:* [SPICE home page](https://spice-platform.eu/) · [Work packages](https://spice-platform.eu/work-packages/) · [Partners](https://spice-platform.eu/partners/)

## Organisations

**ACK Cyfronet AGH** (Academic Computer Centre Cyfronet AGH): the supercomputing, cloud and storage centre of AGH University, which hosts the testbeds and resources for AGH's computing work.
*Why it matters here:* AGH's SPICE publications acknowledge Cyfronet for computing resources, and the Cyfronet package of this repository describes its services.
*Read more:* [Cyfronet](https://www.cyfronet.pl/en/)

**AGH University of Krakow**: a Polish technical university whose researchers build the runtime-prediction, workflow and data-management work described here.
*Why it matters here:* AGH is the SPICE partner that leads the data management work package and contributes to the runtime work package.
*Read more:* [AGH](https://www.agh.edu.pl/en) · [SPICE partners](https://spice-platform.eu/partners/)

**ALICE Collaboration**: the international collaboration of institutes that builds and operates the ALICE experiment.
*Why it matters here:* it runs the Grid operations in which the runtime predictor is used, and JAliEn started within the ALICE Off-line Project.
*Read more:* [ALICE Collaboration](https://alice-collaboration.web.cern.ch)

**CERN** (European Organization for Nuclear Research): the Geneva laboratory that hosts the LHC and the ALICE experiment and coordinates the WLCG.
*Why it matters here:* AGH collaborates with CERN colleagues on integrating the predictor into the JAliEn job broker.
*Read more:* [CERN](https://home.cern) · [CERN: computing grid](https://home.cern/science/computing/grid)

**InterWay**: the Slovak company that coordinates the SPICE consortium.
*Why it matters here:* it is the SPICE project applicant and the point of contact for the consortium.
*Read more:* [InterWay](https://www.interway.sk/en/) · [SPICE partners](https://spice-platform.eu/partners/)
