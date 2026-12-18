# Agentic AI engineering: papers

Papers, a preprint, talk slides and a replication package from our agentic AI engineering work: verifying what LLM agents report, checking agents with ontologies, and exploiting the diversity of LLM output. The studies that MACF fleets produced are listed in `CASE-STUDIES.md`.

### 1. Exploiting LLM Output Diversity for Troubleshooting Scientific Data Infrastructure

- **Citation:** Michał Orzechowski, Renata G. Słota and Jacek Kitowski. *Exploiting LLM Output Diversity for Troubleshooting Scientific Data Infrastructure*. PP-RAI 2026, 7th Polish Conference on Artificial Intelligence, AGH University of Krakow, 20-22 April 2026 (extended abstract and poster), AGH University Press.
- **Local PDF:** [2026-pprai-llm-output-diversity-troubleshooting-scientific-data-infrastructure.pdf](papers/2026-pprai-llm-output-diversity-troubleshooting-scientific-data-infrastructure.pdf) (6 pages)
- **Version:** Accepted author version of the extended abstract (4 content pages plus 2 pages of references).
- **Contribution:** Generates several plan variants through domain-specific lenses and merges them by multi-agent debate, applied to a data-throughput bottleneck in the CERN ALICE monitoring infrastructure, where each lens surfaced aspects the others missed.

### 2. What Does an Ontology Catch? Curated, LLM-Generated and Data-Derived Ontologies as Checkers of LLM Agents over Knowledge Graphs

- **Citation:** Michał Orzechowski, Rund Tawfiq and Tomasz Kościółek. *What Does an Ontology Catch? Curated, LLM-Generated and Data-Derived Ontologies as Checkers of LLM Agents over Knowledge Graphs*. arXiv:2610.37809, October 2026.
- **Local PDF:** [2026-arxiv-what-does-an-ontology-catch.pdf](papers/2026-arxiv-what-does-an-ontology-catch.pdf) (13 pages)
- **arXiv:** https://arxiv.org/abs/2610.37809
- **Version:** arXiv v1 (27 October 2026).
- **Contribution:** Studies the ontology-derived checker itself: how curated, LLM-generated and data-derived ontologies trade caught errors against false alarms when they judge the answers of LLM agents over knowledge graphs, including UniProt.

### 3. Verify, Abstain, or Amplify: A Field Guide to Confidently-Wrong Agents

- **Citation:** Michał Orzechowski. *Verify, Abstain, or Amplify: A Field Guide to Confidently-Wrong Agents*. AGNTCon + MCPCon Europe 2026, Amsterdam, 17 September 2026 (conference talk, slides).
- **Local PDF:** [2026-agntcon-verify-abstain-amplify-slides.pdf](papers/2026-agntcon-verify-abstain-amplify-slides.pdf) (27 slides)
- **Programme entry:** https://agntconmcpconeu26.sched.com/event/2RB9f
- **Version:** Final slide deck of 17 September 2026 (27 slides).
- **Contribution:** A talk on agents that are confidently wrong, arguing for three responses: verify where a deterministic check exists, abstain where it does not, and amplify novelty where only human judgement can decide.

### 4. Replication package for "Plans as Prompts: Harness Engineering for AI-Generated SE Specifications"

- **Citation:** Michał Orzechowski, Piotr Kica, Filip Schymik, Jan K. Argasiński, Renata G. Słota, Maciej Malawski and Jacek Kitowski. *Replication package for "Plans as Prompts: Harness Engineering for AI-Generated SE Specifications"*. Zenodo, version 2.0, 11 October 2026 (replication package, CC BY 4.0).
- **DOI:** https://doi.org/10.5281/zenodo.23303027
- **Concept DOI (all versions):** https://doi.org/10.5281/zenodo.19251217
- **Contribution:** Archive of the data, plans, judge outputs, expert responses and pipeline source behind the Plans as Prompts study of AI-generated software specifications.

## See also (in other folders)

- [LLM-agentic access to a federated scientific data layer with Onedata (PPAM 2026)](../onedata/papers/2026-ppam-llm-agentic-access-onedata.pdf)
- [When the Consumer Is an Agent: Execution-Grounded Service-Level Agreements (ICSOC 2026)](../onedata/papers/2026-icsoc-when-the-consumer-is-an-agent-execution-grounded-slas.pdf)
- [From Data Federation to Agent-Consumable Services (ICSOC 2026, Research Projects Exhibition)](../onedata/papers/2026-icsoc-rpe-spice-data-layer-agent-consumable-services.pdf)
