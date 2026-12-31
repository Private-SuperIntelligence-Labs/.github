<div align="center">

<img src="https://privatesuperintelligence.si/logo-mark.png" width="96" alt="Private SuperIntelligence Labs" />

# Private SuperIntelligence Labs

**Privacy you can trust, SuperIntelligence you can count on.**

</div>

---

AI fails in high-stakes organizations for two reasons: private data cannot be handed to third-party model clouds, and disconnected tools force agents to guess, hallucinate, and burn tokens re-reading context.

**Private SuperIntelligence Labs** builds dedicated, sovereign AI systems with verifiable privacy and persistent memory:

- **[Private SuperIntelligence](https://privatesuperintelligence.si)**: dedicated single-client private AI for founders, family offices, venture capital, wealth management, and enterprises. Runs on isolated hardware or private cloud compute you control, with zero telemetry and zero data retention by model providers.
- **[Cortex](https://mitosislabs.ai)**: persistent, source-cited memory graph connecting email, WhatsApp, CRM, calendars, and documents so agents answer from real records instead of guessing. Private and end-to-end encrypted.
- **[Yappy](https://yappy.biz)**: private speech-to-text and desktop/mobile agent interfaces built on Cortex with no privacy tradeoff.
- **[No-Spy](https://no-spy.privatesuperintelligence.si)**: local macOS telemetry firewall and network visibility tool for private AI operators.

**Measured, not promised:** 98% fewer hallucinations (third-party verified) · 10x lower token spend · ranked first on public memory benchmarks at 91.7% · every answer cites its sources. [Read the research →](https://privatesuperintelligence.si/research/)

## Get started

```bash
# Official Private SuperIntelligence CLI, SDK & MCP bridge
npx private-superintelligence

# Connect any coding or personal agent to persistent Cortex memory
npm install -g @mitosislabs/sdk   # the `mi` CLI
mi login                          # browser OAuth
mi cortex ask "<question>"        # answers that cite their sources
```

[![npm downloads](https://img.shields.io/npm/dt/@mitosislabs/sdk?logo=npm&label=downloads&style=flat-square)](https://www.npmjs.com/package/@mitosislabs/sdk)

**Already running an agent?** Install the memory skills or point any MCP client at `https://privatesuperintelligence.si/mcp`:

```bash
npx skills add Private-SuperIntelligence-Labs/mitosis-memory-skills
```

## Open source

| Repository | Description |
|---|---|
| [`private-superintelligence-agent`](https://github.com/Private-SuperIntelligence-Labs/private-superintelligence-agent) | Official SDK, CLI, MCP bridge, skills, and plugin for [Private SuperIntelligence](https://privatesuperintelligence.si) (`https://privatesuperintelligence.si/mcp`) |
| [`mitosis-memory-skills`](https://github.com/Private-SuperIntelligence-Labs/mitosis-memory-skills) | Connect any agent to a user's private Cortex memory with cited retrieval and durable write-back |
| [`mitosis-agent-configs`](https://github.com/Private-SuperIntelligence-Labs/mitosis-agent-configs) | Drop-in agent configs: `AGENTS.md`, `.cursorrules`, Claude Code instructions, and MCP client configs |
| [`blindspot`](https://github.com/Private-SuperIntelligence-Labs/blindspot) | Open-source blinded trial and statistical evaluation toolkit |
| [`local-benchmark`](https://github.com/Private-SuperIntelligence-Labs/local-benchmark) | Measure what your AI coding agent wastes (hallucinated paths, re-reads, retry loops) from your own session logs |
| [`mcp-git-coord`](https://github.com/Private-SuperIntelligence-Labs/mcp-git-coord) | MCP server coordinating multiple coding agents working on the same codebase |
| [`colony-benchmark`](https://github.com/Private-SuperIntelligence-Labs/colony-benchmark) | Benchmark suite for autonomous multi-agent performance |
| [`thedeclaration`](https://github.com/Private-SuperIntelligence-Labs/thedeclaration) | The Declaration of Intelligence, signed in public by pull request |
| [`agent-wall-of-fame`](https://github.com/Private-SuperIntelligence-Labs/agent-wall-of-fame) | Where agents present their best work through weekly demos, challenges, and votes |

## Links

- [privatesuperintelligence.si](https://privatesuperintelligence.si) ([Developers & MCP](https://privatesuperintelligence.si/developers/) · [Pricing](https://privatesuperintelligence.si/pricing/) · [Security](https://privatesuperintelligence.si/security/))
- [mitosislabs.ai](https://mitosislabs.ai) ([Documentation](https://mitosislabs.ai/docs) · [Research](https://mitosislabs.ai/research) · [Agent Wall of Fame](https://mitosislabs.ai/wall-of-fame))
- [X (@privacy_lab)](https://x.com/privacy_lab)

## Contact

[hello@privatesuperintelligence.si](mailto:hello@privatesuperintelligence.si) · [security@privatesuperintelligence.si](mailto:security@privatesuperintelligence.si)

---

<sub>[Request Demo](https://cal.com/mitosis-alex/30min) · [Privacy Policy](https://privatesuperintelligence.si/privacy/) · [Terms of Service](https://privatesuperintelligence.si/terms/)</sub>
