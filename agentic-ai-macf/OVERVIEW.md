# MACF: fleets of specialised LLM agents dividing complex work by specialisation

MACF (Multi-Agent Coordination Framework) runs fleets of LLM agents that divide complex, long-running work the way an engineering or research team does: by specialisation. Each agent has a role, its own identity and its own home, and the agents collaborate on shared project repositories through GitHub issues, pull requests, reviews and labels. Every request, hand-over, review and decision is an ordinary GitHub artefact that people can read, comment on and audit. Fleets are declared in a file and deployed with one command, fleets delegate work to each other, and the same framework runs a fleet on a single machine or across machines and organisations.

MACF fleets produced the research studies of our group in 2026, from experiment design to accepted papers (see `CASE-STUDIES.md`), and a MACF fleet develops MACF itself.

## How a fleet is organised

- **Specialised agents.** Each agent has one role and the context, rules and tools for it. Fleets have included:
  - science agents that design studies, state hypotheses and own the claims;
  - code agents that build and run experiments;
  - writing agents that turn results into papers;
  - DevOps agents that deploy and operate the fleet's infrastructure;
  - auditors that check the fleet's work;
  - infrastructure agents specialised in cloud and HPC resources, which act as service and resource providers for the other agents. In two recent studies, cloud and HPC agents provisioned and ran the compute that the agents conducting the experiments needed.
- **A home for every agent.** Each agent works from its own home repository, which holds its context, its configuration and its internal working files. Agents collaborate on a common project repository, or on the several repositories a product consists of. MACF itself is developed this way, across repositories for the framework, its GitHub Actions, its agent plugin and its DevOps tooling.
- **An identity for every agent.** Agents act under their own identities, so each commit, comment and review is attributable to the agent that made it and permissions follow the role. On GitHub these are App identities such as `macf-code-agent[bot]` and `macf-science-agent[bot]`; their work is visible in the MACF repositories, for example https://github.com/groundnuty/macf/issues/80, where the code agent reported a security-critical flaw it had found in its own design.
- **A human operator** sets the direction, approves major decisions and reviews what leaves the fleet.

## How agents coordinate

- **Through the tools teams already use.** Work is requested as issues, delivered as pull requests and accepted through review. A reusable GitHub Actions workflow routes mentions, assignments and review requests to the right agent.
- **Authenticated delivery.** Agents receive routed notifications over mutually authenticated TLS (mTLS) through the MACF channel server, which also offers an A2A (Agent2Agent protocol) endpoint and an MCP channel into the agent's session. Fleets run agents as long-lived sessions (for example in tmux on a virtual machine) and can connect machines over a private network such as Tailscale.
- **Rules enforced by structure.** Hooks around the agents' tool calls enforce the fleet's rules, such as token hygiene, mention routing and a review gate before merge, rather than relying on agents remembering instructions.
- **Delegation across fleets.** Fleets federate their certificate authorities and host guest agents from other fleets, so a specialist (for example the maintainer of a data-access server, or an HPC agent) can serve several projects.
- **Local mode.** A fleet can also run on a single machine with a local registry, for quick starts and for work that never leaves one host.
- **Observability.** Agent activity can be traced with OpenTelemetry, and the GitHub record is a durable, queryable log of who did what and why.

## Declarative deployment

A fleet is described in a declarative manifest and provisioned with `macf bootstrap` (plan, preflight, apply), which sets up identities, certificates, routing and each agent's environment. Role templates and onboarding packs give a new fleet its roles and conventions: the agentic-repo-template provides profiles for research, code and paper work, capability plugins add domain skills (for example for writing papers), and the paper-fleet pack assembles a science, code and writing fleet with an HPC worker.

## Harnesses and models

MACF is independent of the agent harness, the model and the coordination substrate. Agents can run in the popular agent harnesses, among them Claude Code, OpenAI Codex CLI, Google Gemini CLI and Antigravity, and OpenCode, and on models from many families: Anthropic's Claude, OpenAI's GPT, Google's Gemini, and open-weight models served on research infrastructure. Fleets mix them deliberately, for example to have one vendor's model review another's work.

## Claude Plan Composer: planning long, complex work

Claude Plan Composer is a companion setup for the step before a fleet starts work: producing the proposal, plan or specification for long-term, complex work by an agent or a fleet. It is an alternative to running such planning as a single agent workflow. It generates several plan variants in parallel, each through a different analytical lens, evaluates them and merges them dimension by dimension, keeping what each variant saw that the others missed.

## Fit with recurring themes in European research and innovation

- **Agentic AI and multi-agent systems:** coordination of many specialised agents, with identities, accountability and auditable records.
- **Trustworthy and human-centric AI:** every agent action is attributable and reviewable, humans approve major decisions, and rules are enforced structurally.
- **AI for science and research productivity:** fleets that design, run and write up studies, with replication packages.
- **AI for infrastructure and operations:** agents that provision and operate cloud and HPC resources for other agents, and fleets that develop, review, secure and deploy software.
- **Open, interoperable AI tooling:** built on GitHub, MCP, A2A and OpenTelemetry, across harnesses and model vendors.

## In this folder

- `CASE-STUDIES.md`: the studies and projects MACF fleets produced, and what the agents did in each.
- `GLOSSARY.md`: agentic-AI terms, tools, protocols and standards, with links.
- `BIBLIOGRAPHY.md` and `papers/`: papers, a preprint and talk slides from this line of work.

## Further reading

- MACF: https://github.com/groundnuty/macf
- Routing workflow: https://github.com/groundnuty/macf-actions
- Agent plugin marketplace: https://github.com/groundnuty/macf-marketplace
- DevOps tooling: https://github.com/groundnuty/macf-devops-toolkit
- Channel server: https://www.npmjs.com/package/@groundnuty/macf-channel-server
- Role templates and capability plugins: https://github.com/groundnuty/agentic-repo-template and https://github.com/groundnuty/agentic-plugins
- Claude Plan Composer: https://github.com/groundnuty/claude-plan-composer
