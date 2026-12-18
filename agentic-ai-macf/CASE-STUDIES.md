# MACF case studies

MACF's evidence is what its fleets produced. In 2026 the research studies of our group were produced by MACF fleets: agents designed the studies, built and ran the experiments, provisioned the compute, wrote the papers and reviewed one another, with a human operator setting direction and approving major decisions. Each case study names the fleet, what its agents did, and where the result went.

---

## 1. A fleet that develops MACF itself

**Fleet.** Science, code, writing and DevOps agents, later joined by an auditor, working across the MACF repositories (framework, GitHub Actions, agent plugin, DevOps tooling).

**What the agents did.** Maintainers open issues; agents pick them up, implement them as pull requests, review each other's work and merge after approval. The code agent ran a full security audit-and-fix cycle on its own codebase, including a security-critical flaw it reported in its own design. The fleet keeps a decision record for every significant design choice and a catalogue of the failure modes met in multi-agent coordination, with the structural defences that remove them.

**Outcome.** The released MACF components (CLI, channel server, routing workflow, agent plugin) and their design record; agent identities such as `macf-code-agent[bot]` and `macf-science-agent[bot]` authored almost all of the framework's commits.

**Read more.**
- https://github.com/groundnuty/macf (README, section "Evidence"; decision records in the repository)
- Examples of agent work and cross-agent review: https://github.com/groundnuty/macf/issues/80, https://github.com/groundnuty/macf/issues/112, https://github.com/groundnuty/macf/issues/121, https://github.com/groundnuty/macf/issues/144

---

## 2. A research study from design to accepted paper: execution-grounded SLAs for agent consumers (ICSOC 2026)

**Fleet.** The three-agent research-study fleet (science, code, writing), used as the worked example in MACF's documentation.

**What the agents did.** The science agent designed the study and reviewed results and claims; the code agent built the experiments on a live Onedata federation and produced the results and the replication package; the writing agent wrote the paper. The experiments needed the Onedata MCP server, maintained by a specialist agent of another fleet; MACF's cross-fleet delegation brought that agent in as a guest.

**Outcome.** *When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements*, accepted in the ICSOC 2026 research track, with its artifact paper accepted in the artifact track. Replication package: https://doi.org/10.5281/zenodo.23000442

**Read more.**
- The paper: [PDF](../onedata/papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf)
- The fleet recipe: https://github.com/groundnuty/macf (use case "scientific paper fleet")

---

## 3. A benchmark of LLM agents on a live data federation (PPAM 2026)

**Fleet.** A paper agent and a code agent running in MACF's local mode on one machine; the use case that shaped the local mode.

**What the agents did.** The code agent built and maintained the Onedata MCP server used in the study and ran the comparison of LLMs from several vendors, open-weight and commercial, on a live federation with providers in Poland and Slovakia. The paper agent wrote the paper. The code agent later joined the ICSOC 2026 fleet as a guest agent (case study 2), so one specialist served two studies.

**Outcome.** *LLM-agentic access to a federated scientific data layer with Onedata*, accepted at PPAM 2026; the open-source Onedata MCP server (https://github.com/groundnuty/onedata-mcp); replication package https://doi.org/10.5281/zenodo.20213326

**Read more.**
- The paper: [PDF](../onedata/papers/2026-ppam-llm-agentic-access-onedata.pdf)

---

## 4. A project paper and poster written from a stream of results (ICSOC 2026 Research Projects Exhibition)

**Fleet.** A science agent and a writing agent, each with its own home repository, with the operator between them.

**What the agents did.** The science agent produced and checked the project's results and delivered them in sealed parts; the operator reviewed each part before it reached the writer; the writing agent kept the narrative of the whole paper, chose what the paper needed from the results, wrote it, and later designed the A0 poster and the exhibition talk. Models from other vendors reviewed the drafts along the way.

**Outcome.** *From Data Federation to Agent-Consumable Services: The SPICE Data Layer for Continuum Data Pipelines*, accepted at the ICSOC 2026 Research Projects Exhibition, with the poster presented in Łódź in December 2026.

**Read more.**
- The paper: [PDF](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)
- The poster: [PDF](../ICSOC-2026-poster.pdf)

---

## 5. Checking the checker: ontologies as judges of LLM agents over knowledge graphs (2026)

**Fleet.** A research fleet of code, science and writing agents.

**What the agents did.** The fleet designed and ran a study of ontology-derived checks on LLM agents that answer questions over knowledge graphs by writing SPARQL queries.
- **Ontologies compared:** curated, LLM-generated and data-derived.
- **How each was used:** as prompt context, as a checker that sends a flagged answer back for one retry, or both.
- **Agents and graphs:** open-weight and proprietary agents, on public knowledge graphs, among them UniProt, and on a large private graph.
- **What was counted:** both the errors the checks catch and the correct answers they wrongly flag, which can push an agent into "fixing" a right answer.

The fleet then wrote the study up.

**Outcome.** *What Does an Ontology Catch? Curated, LLM-Generated and Data-Derived Ontologies as Checkers of LLM Agents over Knowledge Graphs*, preprint on arXiv. Its findings:
- each ontology source trades caught errors against false alarms;
- a curated schema used as published can contradict its own data;
- structural checks miss certain kinds of error;
- on UniProt, the curated ontology flags more correct answers than a data-derived or LLM-written ontology;
- on real agent answers, the curated ontology's flags are only marginally more precise than random flags.

The study gives a method to measure whether a formal check helps an agent more than it harms it. Any system that puts ontologies, schemas or knowledge graphs between an AI agent and its users needs exactly that evidence.

**Read more.**
- The preprint: [PDF](papers/2026-arxiv-what-does-an-ontology-catch.pdf); https://arxiv.org/abs/2610.37809
- How it fits with our other work on verifying agents: [OVERVIEW.md, "Verifying what LLM agents do"](OVERVIEW.md#verifying-what-llm-agents-do)
- The field guide from running agent fleets: *Verify, Abstain, or Amplify*, AGNTCon + MCPCon Europe 2026, [slides](papers/2026-agntcon-verify-abstain-amplify-slides.pdf)

---

## 6. Infrastructure agents as resource providers for other agents (2026)

**Fleet.** Research fleets extended with infrastructure agents specialised in cloud and HPC resources.

**What the agents did.** In two recent studies, agents specialised in cloud and in HPC resources acted as service and resource providers for the agents conducting the experimental part: they took requests for compute from the experiment agents, ran the work on cloud and supercomputer resources, including Cyfronet's, and returned the results.

**Outcome.** The studies' experimental work ran on cloud and HPC resources through these agents, with the infrastructure work separated from the science and code work and done by agents specialised in it.

**Read more.**
- Cyfronet's infrastructure: `../cyfronet/`

---

## 7. Planning long, complex work: Claude Plan Composer (2026)

**Setup.** Claude Plan Composer, a companion setup for producing the proposal, plan or specification an agent or a fleet then executes.

**What it did.** It generated plan variants in parallel through different analytical lenses, evaluated them and merged them dimension by dimension. It was used to plan scientific-workflow and data-infrastructure work, and to troubleshoot a data-throughput bottleneck in the CERN ALICE monitoring infrastructure, where each lens surfaced aspects the others missed.

**Outcome.** *Exploiting LLM Output Diversity for Troubleshooting Scientific Data Infrastructure*, PP-RAI 2026; the open-source setup and the replication package of the Plans as Prompts study (https://doi.org/10.5281/zenodo.23303027).

**Read more.**
- The paper: [PDF](papers/2026-pprai-llm-output-diversity-troubleshooting-scientific-data-infrastructure.pdf)
- https://github.com/groundnuty/claude-plan-composer
