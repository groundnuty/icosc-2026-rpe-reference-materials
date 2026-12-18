# Glossary: agentic AI engineering and MACF

This glossary explains the terms behind AGH's work on engineering with fleets of LLM agents: MACF, the Multi-Agent Coordination Framework, and the practices, standards, harnesses and studies around it. All links were checked on 2026-12-16; entries marked "(blocks automated access)" exist but refuse scripted requests.

## Concepts

**Agent harness**: the program that runs a language model in a loop: it assembles the prompt and context, offers tools, enforces permissions, runs hooks and keeps state between turns. Claude Code, Codex CLI and the Antigravity CLI are examples.
*Why it matters here:* MACF is designed to be agnostic about the harness that hosts each agent, and the quality of the harness settings shapes what an agent does as much as the model does.
*Read more:* [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) · [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)

**Agent identity**: a separate, attributable identity for an agent, so its commits, comments and reviews appear under its own name and its permissions follow its role. MACF agents act under identities such as the GitHub App identities `macf-code-agent[bot]` and `macf-science-agent[bot]`, with short-lived tokens in place of personal credentials.
*Why it matters here:* per-agent identity gives a complete audit trail in the commit history and in GitHub's event log, which is the basis for provenance of agent work.
*Read more:* [MACF: agent identity and glossary](https://github.com/groundnuty/macf/blob/main/docs/glossary.md) · [DR-008: agent identity](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-008-agent-identity.md) · [GitHub Apps](https://docs.github.com/en/apps/overview)

**Agent roles**: the specialisations given to agents in a fleet. The paper-fleet pack defines a science agent that guards scientific merit and orchestrates the work, a code agent that builds and runs experiments, a writing agent that writes the paper, and an optional worker for compute.
*Why it matters here:* roles let a fleet divide a research study the way a human team does, with each role carrying its own instructions, permissions and context.
*Read more:* [Paper-fleet onboarding pack](https://github.com/groundnuty/macf/tree/main/design/onboarding-packs/paper-fleet) · [Scientific paper fleet use case](https://github.com/groundnuty/macf/blob/main/use-cases/scientific-paper-fleet.md)

**Coordination through issues and pull requests**: the pattern in which agents assign work, discuss, review and hand over by opening and commenting on issues and pull requests, with labels and mentions as the routing signals.
*Why it matters here:* it makes the work of a fleet readable by anyone who can read a GitHub thread, and the threads persist after the work is done.
*Read more:* [MACF concepts](https://github.com/groundnuty/macf/blob/main/docs/concepts.md) · [GitHub Issues](https://docs.github.com/en/issues) · [GitHub pull requests](https://docs.github.com/en/pull-requests)

**Cross-fleet delegation**: asking a specialist agent in another fleet, which owns a product or tool that the requesting fleet depends on, to collaborate across the fleet boundary instead of absorbing or forking the product. MACF also describes how agents from fleets with different certificate authorities come to trust and reach each other.
*Why it matters here:* the ICSOC 2026 study fleet delegated Onedata data access to the specialist agent that maintains the Onedata MCP server.
*Read more:* [DR-036: cross-fleet delegation](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-036-cross-fleet-delegation.md) · [DR-041: cross-fleet trust federation](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-041-cross-fleet-trust-federation.md)

**Cross-model review**: having a finished step reviewed by an agent that runs a different model family from the one that produced it, and treating the review as input to a decision rather than as an instruction.
*Why it matters here:* the paper-fleet pack asks agents to cross-review each finished step with models from other families, and research on LLM judges reports that a model tends to favour its own outputs.
*Read more:* [Paper-fleet working style](https://github.com/groundnuty/macf/tree/main/design/onboarding-packs/paper-fleet) · [Panickssery et al., LLM evaluators recognise and favour their own generations (arXiv)](https://arxiv.org/abs/2404.13076) · [Zheng et al., Judging LLM-as-a-judge (arXiv)](https://arxiv.org/abs/2306.05685)

**Decision record** (architecture decision record): a short document that states the context of an architecturally significant decision, the decision, its consequences and the alternatives considered.
*Why it matters here:* MACF keeps its design as numbered decision records (DR-001 onwards), which cover topics such as mTLS authentication, agent permissions, observability, cross-fleet delegation and declarative fleets.
*Read more:* [MACF decision records](https://github.com/groundnuty/macf/tree/main/design/decisions) · [Architectural Decision Records](https://adr.github.io) · [Nygard, Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

**Declarative fleet deployment**: describing a whole fleet (its agents, roles, repositories and identities) in one manifest and letting a tool plan and apply the changes needed to reach that state.
*Why it matters here:* MACF provisions a fleet from a fleet.yaml manifest with plan and apply steps, in the style of GitOps, which is the poster's "declarative deployment of task-oriented agent fleets".
*Read more:* [DR-043: declarative fleet provisioning](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-043-declarative-fleet-provisioning.md) · [Fleet deployment runbook](https://github.com/groundnuty/macf/blob/main/design/fleet-deployment-runbook.md) · [OpenGitOps](https://opengitops.dev)

**Execution-grounded service-level agreement (SLA)**: an agreement whose completion is decided by an independent monitor that watches the service's actual state until a deadline, not by the agent's own report of success. Judging by outcome, not by claim, is outcome verification.
*Why it matters here:* AGH's ICSOC 2026 study shows that an agent's "done" can be wrong on an eventually consistent data service, and that a deadline-bound monitor of the data layer decides completion correctly; the figures are in the paper and its replication package.
*Read more:* [Replication package (Zenodo)](https://doi.org/10.5281/zenodo.23000442) · [ICSOC 2026](https://icsoc2026.it.p.lodz.pl/) · [Google SRE book: service level objectives](https://sre.google/sre-book/service-level-objectives/)

**Fleet**: the set of agents deployed together for one project, each with a role, an identity and a home repository for its context, configuration and working files, for example a research fleet with science, code and writing agents, joined by cloud and HPC agents that provide compute to the others.
*Why it matters here:* the fleet is the unit that MACF provisions, observes and connects to other fleets.
*Read more:* [MACF use cases](https://github.com/groundnuty/macf/blob/main/docs/use-cases.md) · [Scientific paper fleet](https://github.com/groundnuty/macf/blob/main/use-cases/scientific-paper-fleet.md)

**Harness engineering**: designing everything around the model that determines how an agent behaves: instruction files, tools, checks, hooks, context management and review steps.
*Why it matters here:* MACF's structural rules and the agentic-repo-template are examples of harness engineering in AGH's work.
*Read more:* [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) · [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

**Human-in-the-loop operator**: the person who sets up a fleet, holds its credentials, reads its output, takes the major decisions and can step in at any point.
*Why it matters here:* MACF's design keeps the operator in the same coordination surface as the agents: the operator files issues and comments like any agent, and the paper-fleet working style routes results to the writing agent through the operator.
*Read more:* [MACF concepts](https://github.com/groundnuty/macf/blob/main/docs/concepts.md) · [Wikipedia: Human-in-the-loop](https://en.wikipedia.org/wiki/Human-in-the-loop)

**LLM agent**: a program in which a large language model chooses actions, such as calling tools, reading files or writing code, observes the results and continues until a goal is met.
*Why it matters here:* LLM agents are the new consumers of data services in the SPICE data layer, and the producers of the work coordinated in MACF fleets.
*Read more:* [Wang et al., A survey on LLM-based autonomous agents (arXiv)](https://arxiv.org/abs/2308.11432) · [Yao et al., ReAct (arXiv)](https://arxiv.org/abs/2210.03629)

**LLM output diversity**: the variation between answers that a model gives to the same prompt, or that different prompts and models give to the same task, which can be sampled and merged instead of treated as noise.
*Why it matters here:* the Claude Plan Composer generates plan variants from different analytical perspectives and merges the best elements of each.
*Read more:* [Wang et al., Self-consistency (arXiv)](https://arxiv.org/abs/2203.11171) · [Claude Plan Composer](https://github.com/groundnuty/claude-plan-composer)

**Multi-agent system**: several agents, here LLM agents, that work on related tasks and coordinate through messages or shared artefacts.
*Why it matters here:* MACF coordinates such systems through durable artefacts that humans can inspect.
*Read more:* [Wikipedia: Multi-agent system](https://en.wikipedia.org/wiki/Multi-agent_system) · [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)

**Observability of agent coordination**: being able to see, from traces and durable records, who asked whom to do what, when, and with what result, across a fleet.
*Why it matters here:* MACF emits OpenTelemetry spans for each coordination hop, correlated through W3C trace context, and treats the durable GitHub record as a ledger of coordination.
*Read more:* [DR-021: OpenTelemetry instrumentation](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-021-otel-instrumentation.md) · [DR-025: observable coordination substrate](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-025-observable-coordination-substrate.md)

**Ontology as checker**: using an ontology (a formal model of a domain's concepts and relations) and constraint rules to check what an agent proposes, for example a query against a knowledge graph, before or after it runs.
*Why it matters here:* our study measures what such checks catch and what they wrongly flag, for curated, LLM-generated and data-derived ontologies, and shows that the checker itself must be evaluated before it is trusted (CASE-STUDIES.md, case study 5).
*Read more:* [W3C: OWL 2 overview](https://www.w3.org/TR/owl2-overview/) · [W3C: SHACL](https://www.w3.org/TR/shacl/) · [Wikipedia: Knowledge graph](https://en.wikipedia.org/wiki/Knowledge_graph)

**Oracle** (verification oracle): a check outside the agent that returns the ground truth about whether a result is right, such as a test suite, a schema check, a reasoner or the observed state of a service.
*Why it matters here:* agent fleets stay correct when every change is gated on an oracle the agent cannot edit; our field guide lists the conditions a usable oracle must meet.
*Read more:* [Wikipedia: Test oracle](https://en.wikipedia.org/wiki/Test_oracle) · [Verify, Abstain, or Amplify (slides)](papers/2026-agntcon-verify-abstain-amplify-slides.pdf)

**Verify, abstain, amplify**: three responses to an agent's result. Verify it with a machine check where one exists; abstain, routing the question to the person who can answer it, where no check exists; amplify, showing the result to a person whose judgement decides, where "right" can only be recognised once the result exists.
*Why it matters here:* it is the field guide drawn from running our agent fleets, presented at AGNTCon + MCPCon Europe 2026.
*Read more:* [Slides](papers/2026-agntcon-verify-abstain-amplify-slides.pdf) · [Programme entry](https://agntconmcpconeu26.sched.com/event/2RB9f)

**Plan composition**: generating several candidate plans for a task, each from a different analytical lens, and merging them into one plan per quality dimension, or cataloguing their ideas without merging.
*Why it matters here:* Claude Plan Composer implements it with generate, merge and preserve strategies to produce the proposals, plans and specifications that an agent or a fleet then carries out.
*Read more:* [Claude Plan Composer](https://github.com/groundnuty/claude-plan-composer)

**Prompt injection**: an attack in which text that an agent reads, such as a web page, a file or a tool result, contains instructions that the model follows as if the user had given them.
*Why it matters here:* our ICSOC 2026 project paper lists securing the MCP tool interface that agents use against prompt injection as future work.
*Read more:* [OWASP: LLM01 prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) · [Wikipedia: Prompt injection](https://en.wikipedia.org/wiki/Prompt_injection)

**Provenance of agent work**: the record of which agent, with which identity and model and under which instructions, produced each change.
*Why it matters here:* MACF attributes every action to the agent's own identity, so a reader can tell which changes an agent wrote.
*Read more:* [W3C PROV overview](https://www.w3.org/TR/prov-overview/) · [MACF concepts](https://github.com/groundnuty/macf/blob/main/docs/concepts.md)

**Silent fallback**: a failure in which a system substitutes a degraded behaviour, a default or a stale value and still reports success, so that nobody is alerted.
*Why it matters here:* MACF's design documents catalogue such cases in agent coordination, with defence patterns such as checking the outcome and not the surface signal, which parallels the execution-grounded SLA.
*Read more:* [MACF silent-fallback catalogue](https://github.com/groundnuty/macf/blob/main/design/silent-fallback-catalog.md)

**Specification-driven development**: writing a specification first and having agents implement, test and revise against it, so that the specification is the durable artefact.
*Why it matters here:* in a MACF paper fleet the science agent turns a plan into incremental issues with acceptance criteria that the code agent implements.
*Read more:* [GitHub Spec Kit](https://github.com/github/spec-kit) · [Fowler: Understanding spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

**Structural rule enforcement**: encoding a coordination rule in a hook, a workflow job or a schema check so that a violation is blocked or detected at the boundary, in place of relying on the agent to follow a written rule.
*Why it matters here:* MACF enforces rules such as token hygiene, mention routing and the review gate before merging through harness hooks and routing jobs.
*Read more:* [MACF concepts](https://github.com/groundnuty/macf/blob/main/docs/concepts.md) · [Claude Code hooks reference](https://code.claude.com/docs/en/hooks)

**Subagent**: a helper agent that a lead agent starts for a bounded task, with its own context and often a smaller model, and from which it receives a summary.
*Why it matters here:* the paper-fleet working style tells each lead agent to push searches, downloads and checks into subagents, to keep its own context for the stable view of the work.
*Read more:* [Claude Code: subagents](https://code.claude.com/docs/en/sub-agents) · [Anthropic: multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)

**Substrate** (coordination substrate): the durable shared medium through which agents coordinate. MACF fleets coordinate through GitHub issues, pull requests, labels and Actions; the coordination layer is independent of the substrate, and a local mode runs a fleet on a single machine with a local registry.
*Why it matters here:* a durable substrate makes coordination observable and auditable, and MACF's own development is coordinated in the same way.
*Read more:* [DR-025: observable coordination substrate](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-025-observable-coordination-substrate.md) · [DR-024: local registry mode](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-024-local-registry-mode.md)

**Tool use** (function calling): a model's ability to request that the harness call a named tool with structured arguments and then to read the result.
*Why it matters here:* the Onedata MCP server gives agents tools to find, read and move data, and the execution-grounded SLA monitor checks the data layer itself, not the tool's reply.
*Read more:* [Anthropic: tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview) · [MCP: tools](https://modelcontextprotocol.io/specification/latest/server/tools)

## Standards and interfaces

**A2A** (Agent2Agent protocol): an open standard, originated by Google and donated to the Linux Foundation, that lets agents built on different frameworks discover each other's capabilities and collaborate on tasks.
*Why it matters here:* MACF's per-agent channel server offers an A2A endpoint for direct agent-to-agent messaging next to routing through GitHub.
*Read more:* [A2A protocol](https://a2a-protocol.org/latest/) · [Specification](https://a2a-protocol.org/latest/specification/) · [Source](https://github.com/a2aproject/A2A)

**Agent Skills**: a format in which a skill is a folder with a SKILL.md file of instructions, optionally with scripts and resources, that an agent loads when the task matches.
*Why it matters here:* AGH's LLM-composed workflows keep domain knowledge in markdown Skills, and agent harnesses load such skills on demand.
*Read more:* [Agent Skills](https://agentskills.io/home) · [Claude Code: skills](https://code.claude.com/docs/en/skills) · [From Research Question to Scientific Workflow (arXiv)](https://arxiv.org/abs/2604.21910)

**AGENTS.md**: a simple, open format, a README for agents, in which a project gives coding agents the context and instructions they need, such as build steps, tests and conventions.
*Why it matters here:* the agentic-repo-template keeps its instructions in AGENTS.md, which Claude Code, Codex and OpenCode read natively, and the paper-fleet pack assembles each MACF agent's AGENTS.md from role blocks.
*Read more:* [agents.md](https://agents.md) · [Source](https://github.com/agentsmd/agents.md) · [Codex: AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

**Model Context Protocol (MCP)**: an open protocol through which an AI application discovers and calls tools, resources and prompts that a server exposes.
*Why it matters here:* the Onedata MCP server and the HyperFlow workflow generators are MCP servers, and MACF's channel server uses MCP to push notifications into an agent session.
*Read more:* [modelcontextprotocol.io](https://modelcontextprotocol.io) · [Specification](https://modelcontextprotocol.io/specification/latest) · [Architecture](https://modelcontextprotocol.io/docs/learn/architecture)

**Mutual TLS (mTLS)**: TLS in which both client and server present certificates and validate each other.
*Why it matters here:* each MACF channel server authenticates clients by certificates signed by the project's certificate authority, which is how routed events are authenticated.
*Read more:* [DR-004: mTLS authentication](https://github.com/groundnuty/macf/blob/main/design/decisions/DR-004-authentication-mtls.md) · [Wikipedia: Mutual authentication](https://en.wikipedia.org/wiki/Mutual_authentication)

**OpenTelemetry GenAI semantic conventions** (with W3C Trace Context): the attribute names that OpenTelemetry defines for spans and metrics of generative-AI and agent operations, and the standard header that correlates spans across services.
*Why it matters here:* MACF's channel server emits spans with gen_ai attributes joined to the routing workflow's trace, and the Onedata MCP server can be traced end to end with OpenTelemetry.
*Read more:* [OpenTelemetry GenAI conventions repository](https://github.com/open-telemetry/semantic-conventions-genai) · [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) · [W3C Trace Context](https://www.w3.org/TR/trace-context/)

**OWL and SHACL** (W3C ontology and constraint languages): OWL describes the classes and relations of a domain, and SHACL validates graph data against shapes.
*Why it matters here:* they are the standard tools for building the ontology checkers that test what an agent asks of a knowledge graph.
*Read more:* [OWL 2 overview](https://www.w3.org/TR/owl2-overview/) · [SHACL](https://www.w3.org/TR/shacl/) · [RDF 1.1 concepts](https://www.w3.org/TR/rdf11-concepts/)

**W3C PROV**: a family of W3C specifications for representing provenance, meaning which entities, activities and agents produced a piece of data.
*Why it matters here:* it is the standard vocabulary for recording who or what produced an artefact, relevant when a fleet's output must be traced to specific agents.
*Read more:* [PROV overview](https://www.w3.org/TR/prov-overview/) · [PROV-O](https://www.w3.org/TR/prov-o/)

## Software and components

**agentic-repo-template**: a GitHub template repository that sets up an agent workspace for autonomous work, with profiles for knowledge work, technical research, papers (including LaTeX) and code, shared rules and an AGENTS.md that several harnesses read natively.
*Why it matters here:* it is the harness-engineering base of AGH's paper and code repositories, and the paper-fleet pack assembles per-role AGENTS.md blocks in the same format.
*Read more:* [agentic-repo-template](https://github.com/groundnuty/agentic-repo-template)

**Antigravity CLI**: Google's command-line coding agent, the successor to Gemini CLI.
*Why it matters here:* it is an agent harness among those that a multi-model fleet can use.
*Read more:* [Antigravity CLI](https://antigravity.google/product/antigravity-cli) · [Antigravity documentation](https://antigravity.google/docs/getting-started/) · [Transition announcement](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)

**Claude Code**: Anthropic's agentic coding tool, which reads a codebase, edits files, runs commands and integrates with development tools, in the terminal, an IDE, a desktop app or a browser. It supports subagents, hooks, skills, plug-ins and MCP servers.
*Why it matters here:* it is an agent harness that hosts agents in AGH's fleets, with its hooks and plug-ins as the extension points for structural rules.
*Read more:* [Claude Code documentation](https://code.claude.com/docs/en/overview) · [Repository](https://github.com/anthropics/claude-code) · [MCP in Claude Code](https://code.claude.com/docs/en/mcp)

**Claude Plan Composer (CPC)**: a TypeScript SDK and command line that generates plan variants in parallel from different analytical perspectives with the Claude Agent SDK and merges them by structured debate, with a preserve strategy that catalogues ideas without merging.
*Why it matters here:* it is AGH's setup for producing the proposals, plans and specifications for long-term, complex work by an agent or a fleet, an alternative to doing such planning as a single agent workflow, and for studying LLM output diversity.
*Read more:* [claude-plan-composer](https://github.com/groundnuty/claude-plan-composer) · [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)

**Codex CLI**: OpenAI's coding agent, which runs locally in a terminal and reads project instructions from AGENTS.md.
*Why it matters here:* it is an agent harness for the same kind of work as Claude Code, so a fleet can include agents on different harnesses and models.
*Read more:* [Codex CLI repository](https://github.com/openai/codex) · [Codex CLI documentation](https://learn.chatgpt.com/docs/codex/cli) · [Codex](https://developers.openai.com/codex)

**Gemini CLI**: Google's open-source agent for the terminal, which brings Gemini models to the command line and supports MCP servers and project context files.
*Why it matters here:* it is a further agent harness; a fleet of specialised agents is not tied to one vendor's tool.
*Read more:* [Gemini CLI repository](https://github.com/google-gemini/gemini-cli)

**OpenCode**: an open-source coding agent for the terminal that works with models from many providers, including local models, and reads project instructions from AGENTS.md.
*Why it matters here:* it is a further agent harness, well suited to agents running on open-weight models served on research infrastructure.
*Read more:* [OpenCode](https://opencode.ai) · [Documentation](https://opencode.ai/docs)

**MACF** (Multi-Agent Coordination Framework): AGH's framework for running fleets of specialised LLM agents, each with a role and an identity of its own, that coordinate through issues, pull requests, labels and a reusable routing workflow. It adds declarative fleet provisioning, cross-fleet delegation, structural enforcement of coordination rules and observability with OpenTelemetry, and is designed to be substrate-, harness- and model-agnostic.
*Why it matters here:* it is the framework named in the agentic AI engineering tile of our ICSOC 2026 poster, and MACF fleets produced the group's research studies in 2026 (see CASE-STUDIES.md).
*Read more:* [MACF repository](https://github.com/groundnuty/macf) · [Concepts](https://github.com/groundnuty/macf/blob/main/docs/concepts.md) · [Glossary](https://github.com/groundnuty/macf/blob/main/docs/glossary.md)

**macf CLI and fleet bootstrap**: the command-line tool that sets up agent workspaces, manages certificates, checks permissions, and provisions and inspects whole fleets from a fleet.yaml manifest (bootstrap plan and apply).
*Why it matters here:* it is the interface of declarative fleet deployment.
*Read more:* [Features](https://github.com/groundnuty/macf/blob/main/docs/features.md) · [Bootstrap tool](https://github.com/groundnuty/macf/tree/main/tools/macf-bootstrap) · [Fleet deployment runbook](https://github.com/groundnuty/macf/blob/main/design/fleet-deployment-runbook.md)

**macf-actions**: the reusable GitHub Actions workflow of MACF that routes issue, comment, pull-request, CI and review events to the agents concerned, resolving each recipient from the agent registry.
*Why it matters here:* it is the routing layer that turns issues, labels and mentions into notifications to the agents, and applies the review-state rules.
*Read more:* [macf-actions](https://github.com/groundnuty/macf-actions) · [GitHub: reusable workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)

**macf-agent plugin and marketplace**: the plug-in that brings MACF into an agent session, with skills for status, peers, ping and pending issues, agent identity templates and session hooks, distributed through a plug-in marketplace.
*Why it matters here:* it connects an agent session to its fleet.
*Read more:* [macf-marketplace](https://github.com/groundnuty/macf-marketplace) · [Plug-in source in the MACF repository](https://github.com/groundnuty/macf/blob/main/packages/macf/plugin/README.md)

**macf-channel-server**: the per-agent HTTPS server, with mutual TLS, that receives routed notifications and direct agent-to-agent messages and passes them into the agent's session, published as an npm package.
*Why it matters here:* it is the delivery end of routing and the endpoint for A2A messaging, instrumented with OpenTelemetry.
*Read more:* [npm package](https://www.npmjs.com/package/@groundnuty/macf-channel-server) (blocks automated access) · [Features](https://github.com/groundnuty/macf/blob/main/docs/features.md)

**Onedata MCP server**: an open-source MCP server through which agents can find spaces, providers and files, read and write data and metadata, see which provider holds which blocks of a file, place data with QoS requirements, schedule and follow transfers, and check that the data an analysis needs are complete and readable at a provider.
*Why it matters here:* it is the tool interface that gives agents access to the SPICE data layer, and, as DR-036 describes, a specialist agent owns it and other fleets delegate to that agent.
*Read more:* [onedata-mcp](https://github.com/groundnuty/onedata-mcp) · [Replication package of the PPAM 2026 study (Zenodo)](https://doi.org/10.5281/zenodo.20213326)

**Other agent frameworks** (LangGraph, AutoGen, CrewAI and similar): libraries for building agents and multi-agent applications in code, often with in-process coordination.
*Why it matters here:* they are part of the surrounding ecosystem, and AGH's Workflow Profiler is built with LangGraph; MACF coordinates agents through durable external artefacts.
*Read more:* [LangGraph](https://langchain-ai.github.io/langgraph/) · [AutoGen](https://github.com/microsoft/autogen) · [CrewAI](https://docs.crewai.com)

**Paper-fleet onboarding pack**: a set of role blocks (project, working style, science, code, writing and compute worker) from which each agent's AGENTS.md is assembled when a fleet that writes a research paper is deployed.
*Why it matters here:* it is the concrete example of agent roles, cross-model review, subagent use and results handling in a MACF fleet.
*Read more:* [Paper-fleet pack](https://github.com/groundnuty/macf/tree/main/design/onboarding-packs/paper-fleet) · [Compute worker role](https://github.com/groundnuty/macf/blob/main/design/onboarding-packs/paper-fleet/hpc-agent.md)

## Infrastructures and services

**GitHub** (issues, pull requests, projects, Apps): the code-hosting service whose issues, pull requests, labels and project boards MACF uses as a coordination surface.
*Why it matters here:* its objects are durable, queryable and attributed, which makes a fleet's coordination auditable.
*Read more:* [GitHub documentation](https://docs.github.com) · [Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects) · [REST API](https://docs.github.com/en/rest)

**GitHub Actions**: GitHub's workflow automation, which runs jobs on repository events and offers reusable workflows and repository variables.
*Why it matters here:* MACF's routing runs as a reusable Actions workflow, and its agent registry can be kept in repository variables.
*Read more:* [GitHub Actions](https://docs.github.com/en/actions) · [Reusable workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)

**GitHub Apps**: GitHub's mechanism for bot identities with their own permissions, installation tokens of short life and attribution under a bot name.
*Why it matters here:* MACF agents on GitHub act under App identities such as `macf-code-agent[bot]`, which makes every action attributable.
*Read more:* [About GitHub Apps](https://docs.github.com/en/apps/overview) · [Authenticating as an installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)

## Projects and initiatives

**Agentic AI Foundation (AAIF)**: a Linux Foundation initiative, formed in December 2025, that hosts open projects for agentic AI, including MCP, goose and AGENTS.md.
*Why it matters here:* two interfaces that AGH's agent work builds on, MCP and AGENTS.md, are developed in the open under this governance.
*Read more:* [AAIF](https://aaif.io/) · [Linux Foundation announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)

**AI Codebase Maturity Model (ACMM)**: a framework by Andy Anderson (arXiv, April 2026) that describes maturity levels of AI-assisted codebases by the feedback loops that each level adds.
*Why it matters here:* MACF's documentation cites it as related work on a different axis, the feedback-loop discipline of agent-assisted software engineering.
*Read more:* [The AI Codebase Maturity Model (arXiv)](https://arxiv.org/abs/2604.09388) · [MACF use cases](https://github.com/groundnuty/macf/blob/main/docs/use-cases.md)

**ICSOC 2026 execution-grounded SLA study**: AGH's study "When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements", accepted to the research track of ICSOC 2026 in Łódź.
*Why it matters here:* it is the evaluation of agents as consumers of the Onedata data layer, with completion decided by the data layer, and its replication package is public.
*Read more:* [Replication package (Zenodo)](https://doi.org/10.5281/zenodo.23000442) · [ICSOC 2026](https://icsoc2026.it.p.lodz.pl/)

**PPAM 2026 study of agentic access to Onedata**: AGH's PPAM 2026 paper on LLM agents using the Onedata MCP server on a live data federation, across several models.
*Why it matters here:* it is the evidence for the poster's headline on agents finding, reading and moving data, with the figures in the paper and its replication package.
*Read more:* [Replication package (Zenodo)](https://doi.org/10.5281/zenodo.20213326) · [onedata-mcp](https://github.com/groundnuty/onedata-mcp)

## Organisations

**Anthropic**: the AI company that develops the Claude models, Claude Code and the Agent SDK, and originated MCP.
*Why it matters here:* its tools are among the harnesses and models used in AGH's fleets.
*Read more:* [Anthropic](https://www.anthropic.com) · [Model Context Protocol announcement](https://www.anthropic.com/news/model-context-protocol)

**Google**: the company that develops the Gemini models, Gemini CLI, Antigravity and the A2A protocol.
*Why it matters here:* its agents and the A2A protocol belong to the surrounding ecosystem of agent harnesses and interfaces.
*Read more:* [Google Antigravity](https://antigravity.google/) · [A2A protocol](https://a2a-protocol.org/latest/)

**Linux Foundation**: the non-profit that hosts open-source projects and standards, including the Agentic AI Foundation and the A2A project.
*Why it matters here:* the agent interfaces used here, MCP, AGENTS.md and A2A, are governed in its projects.
*Read more:* [Linux Foundation](https://www.linuxfoundation.org) · [AAIF](https://aaif.io/)

**OpenAI**: the company that develops the GPT models and Codex CLI, and contributed AGENTS.md to the Agentic AI Foundation.
*Why it matters here:* Codex CLI is an agent harness in the same ecosystem, and OpenAI's harness-engineering article is a reference for the practice.
*Read more:* [OpenAI](https://openai.com) · [Codex CLI repository](https://github.com/openai/codex)

**World Wide Web Consortium (W3C)**: the standards body for the web, which publishes the RDF, OWL, SHACL, PROV and Trace Context specifications.
*Why it matters here:* its standards underlie the ontology checkers, provenance records and trace correlation described here.
*Read more:* [W3C](https://www.w3.org) · [OWL 2](https://www.w3.org/TR/owl2-overview/)
