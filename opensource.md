---
title: Open Source
permalink: /opensource/
---

## Featured Projects

### AgentCrucible (Ongoing)

**Attack AI agents. Observe what happens. Test your defenses.**

A security workbench with vulnerable AI agent and MCP targets, automated attacks, and runtime monitoring for reproducible experiments and detection testing.

**Stack:** Python, Docker, MCP, sandboxed execution, runtime monitoring
**Links:** [GitHub](https://github.com/Wapiti08/AgentCrucible)

---

### SandScope

**See what MCP tools actually do when they run.**

SandScope uses a WASM sandbox and hybrid analysis to uncover risky file access, network activity, command execution, and secret exposure in AI agent tools.

**Stack:** Rust, WASM, Python, MCP, runtime tracing
**Links:** [GitHub](https://github.com/Wapiti08/SandScope) · [Paper](https://arxiv.org/pdf/2601.01241)

---

### SynthChain

**Simulate supply chain attacks to test what your defenses can see.**

SynthChain models APT-style compromises across software packages, CI/CD, and Docker/ML pipelines to study runtime visibility and benchmark detection.

**Stack:** Python, Go, NPM, Docker, CI/CD, provenance graphs
**Links:** [zenodo](https://zenodo.org/records/22133892) · [Paper / Preprint](https://arxiv.org/pdf/2603.16694)

---

### Trace2PoC (Ongoing)

**Turn suspected vulnerabilities into replayable proofs of concept.**

Trace2PoC is being built to test MCP servers and AI agent tools in isolation. An LLM proposes attacks; runtime evidence verifies their impact and guides PoC minimization.

**Status:** Design and early implementation; no public repository yet
**Stack:** Agentic workflows, MCP, sandboxed execution, runtime tracing
