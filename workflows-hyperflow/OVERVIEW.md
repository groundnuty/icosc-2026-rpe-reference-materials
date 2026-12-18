# HyperFlow: scientific workflows on Kubernetes, clouds and serverless platforms, composed by LLM agents

HyperFlow is an open-source workflow management system for scientific workflows, developed at AGH University of Krakow since 2012. It runs workflows on Kubernetes, on public clouds and on serverless platforms, and it bursts from private to public clouds when local capacity runs out. Its newest layer turns a research question, asked in plain language, into a reproducible workflow that HyperFlow runs, using LLM agents for the parts that need language understanding and validated generators for everything else.

## Architecture

- **Workflow model.** A workflow is a graph of processes and the signals (data) that flow between them, described in JSON, with process functions in JavaScript. The engine runs on Node.js with Redis for state and messaging, from the command line (`hflow run`) or as a server.
- **Execution on Kubernetes.** The engine creates a Kubernetes Job for each task, or for each group of small tasks, and collects exit codes through Redis. An admission controller throttles Job creation, and transient API errors are retried with backoff, so large workflows run reliably on shared clusters. Helm charts and a dedicated deployment project install the engine, workers and monitoring on a cluster; an autoscaler plugin and a worker-pool operator manage the pool of workers.
- **Executors for other platforms.** Separate executors run workflow tasks on AWS Lambda, AWS Fargate and Google Cloud Run, and an AMQP executor distributes tasks through a message queue; Terraform projects deploy HyperFlow on cloud services.
- **Data.** Tasks read and write files through shared storage; with Onedata (`../onedata/`) they reach data across clouds through POSIX mounts, with only the blocks a task reads transferred.
- **Ecosystem tools.** A converter from Pegasus DAX workflows to HyperFlow, execution-trace and file-access visualisation, log parsers, and ported workflows from genomics (1000 Genomes, SoyKB), astronomy (Montage) and other domains.

## The agentic layer: from research question to running workflow

Published at Euro-Par 2026, this layer splits the job between LLM agents and deterministic code:
- **Semantic layer:** an LLM interprets the user's research question into a structured intent.
- **Deterministic layer:** validated workflow generators turn the intent into a reproducible workflow graph; identical intents always yield identical workflows, so LLM non-determinism stays confined to understanding the question.
- **Knowledge layer:** expert-written "Skills" in Markdown hold vocabulary mappings, parameter constraints and optimisation strategies for a domain.
- **Agents in the pipeline:** a Conductor, a Workflow Composer, a Deployment Service and an Execution Sentinel that follows the run.
- **Deferred workflow generation:** the workflow graph is regenerated from measured input sizes once they are known, to reduce data movement.
- Supporting components are public in the hyperflow-wms organisation: the workflow conductor, the execution sentinel, a workflow profiler agent and an MCP server that generates Montage workflows.

## Fit with recurring themes in European research and innovation

- **AI workflows on the compute continuum:** the same engine runs on Kubernetes, clouds and serverless platforms, and bursts between private and public clouds.
- **LLM agents for science automation:** research questions turned into reproducible workflows, with the LLM's role bounded and the execution deterministic.
- **Reproducibility and FAIR workflows:** workflows packaged with their data, environment and deployment for repetition, replication and partial re-execution.
- **Efficient use of resources:** task grouping, autoscaling and data-aware generation reduce overheads and data movement.
- **Interoperability:** Pegasus workflows convert to HyperFlow; tasks are ordinary containers.

## In this folder

- `CASE-STUDIES.md`: where HyperFlow was used and what it did.
- `GLOSSARY.md`: terms, systems and standards, with links.
- `BIBLIOGRAPHY.md` and `papers/`: our papers on HyperFlow and agentic workflow composition.

## Further reading

- HyperFlow engine: https://github.com/hyperflow-wms/hyperflow
- All HyperFlow components and ported workflows: https://github.com/hyperflow-wms
- Kubernetes deployment: https://github.com/hyperflow-wms/hyperflow-k8s-deployment
- *From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation*, Euro-Par 2026: [PDF](papers/2026-europar-research-question-to-scientific-workflow-agentic-ai.pdf)
- *Towards cloud-native scientific workflow management*: [PDF](papers/2024-arxiv-towards-cloud-native-scientific-workflow-management.pdf) (arXiv 2408.15445)
