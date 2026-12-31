# Hi, I'm Wen 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2F81F7&width=600&lines=Senior+Software+Engineer;Building+the+production+layer+for+AI+agents;Go+%C2%B7+Python+%C2%B7+Java+%C2%B7+MCP)](https://git.io/typing-svg)

Senior Software Engineer — backend systems & AI agent infrastructure. I build the production layer that makes AI agents work in the real world: distributed services, reliability engineering, and MCP infrastructure.

📍 Austin, TX &nbsp;·&nbsp; 💼 Open to senior backend / AI infra roles (remote)

**Now:** mcpgate Cloud is live with paid plans and gatekeeper controls (per-key tool policy + hash-chained evidence receipts); shipping the Gate universe (mcpgate · ProofGate · AuditGate), [Cognitive Gym](https://cognitive-gym.fly.dev) is live, and [agent-bazaar](https://gate-bazaar.pages.dev) is deployed for the [Open Agentic Web Challenge](https://cognizant-agenticweb.devpost.com/) (deadline Jan 11, 2027).

## 🔭 What I'm building now

### [mcpgate](https://github.com/sunwen1983/mcpgate) — MCP production gateway in Go

MCP servers are easy to write; the production layer around them didn't exist, so I built it: API-key auth, per-key rate limiting, response caching, circuit breakers, Prometheus metrics, and stdio mode for Claude Desktop / IDEs.

![Stars](https://img.shields.io/github/stars/sunwen1983/mcpgate?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sunwen1983/mcpgate?style=flat-square) ![License](https://img.shields.io/github/license/sunwen1983/mcpgate?style=flat-square)

- 🚀 Cloud live at [mcpgate-cloud.fly.dev](https://mcpgate-cloud.fly.dev) (multi-tenant gateway, GitHub OAuth, Stripe billing) · published on the MCP Registry · one-line install on [HOL](https://hol.org/registry/plugins/sunwen1983%2Fmcpgate)
- 🛡️ Gatekeeper controls: per-key tool policy (allow / deny / confirm-required, deny wins) with hash-chained SHA-256 evidence receipts for every decision — deterministic enforcement, no model in the allow/deny path
- 💸 CostGate: per-key budgets with circuit breaker and burn-rate projection · 🔐 SecretGate: deterministic secret scanning on every tools/call (warn / block / redact per key, receipts never contain the secret)
- 📚 Listed in [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) · [Glama](https://glama.ai/mcp/servers/sunwen1983/mcpgate) · [freemcp.space](https://freemcp.space/wensun1217/mcpgate) (verified ✅)

### [ProofGate](https://github.com/sunwen1983/proofgate) — SMT-verified contracts for AI agent tool calls

Rattle proves code correct at the language level; ProofGate verifies agent tool contracts at runtime. Write `requires`/`ensures`, Z3 checks whether any input can violate them — UNSAT means verified for all inputs, SAT returns a concrete counterexample. Sibling of mcpgate: mcpgate routes agent traffic, ProofGate verifies its correctness.

![Stars](https://img.shields.io/github/stars/sunwen1983/proofgate?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sunwen1983/proofgate?style=flat-square)

### [AuditGate](https://github.com/sunwen1983/auditgate) — free MCP/skills supply-chain scanner

One command finds what your AI agent can do that nobody approved: write-access database servers with no confirmation gate, plaintext API keys in MCP configs, shell access hiding in innocent servers, unpinned packages, skill instructions that tell the agent to hide actions from you. New: `auditgate diff-scope` emits a deterministic receipt of what an agent actually changed — deleted files/symbols/tests and out-of-scope edits — so silent deletions can't hide in the summary. Apache-2.0, CI-friendly exit codes, secrets redacted. Listed in [awesome-ai-agent-governance](https://github.com/systempromptio/awesome-ai-agent-governance) and [awesome-cybersecurity-agentic-ai](https://github.com/raphabot/awesome-cybersecurity-agentic-ai).

### [Cognitive Gym](https://github.com/sunwen1983/cognitive-gym) — AI that refuses to think for you

Daily Socratic reps generated from your own AI sessions: hand-trace what the AI wrote, find the counterexample, state the invariant — never given the answer. Practice tracing and debugging your own shipped code, with a Brain Leak Report showing which decisions you accepted without understanding. Live at [cognitive-gym.fly.dev](https://cognitive-gym.fly.dev).

### [agent-bazaar](https://github.com/sunwen1983/agent-bazaar) — a browser agent marketplace

Agents from different websites discover, verify, and team up live in the browser — with mcpgate as the MCP tool backend. Live demo at [gate-bazaar.pages.dev](https://gate-bazaar.pages.dev): consent-first contact, Ed25519 peer verification (tampered peers refused, fail closed), no-key demo mode. Building for the Open Agentic Web Challenge (deadline Jan 11, 2027).

![Stars](https://img.shields.io/github/stars/sunwen1983/agent-bazaar?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sunwen1983/agent-bazaar?style=flat-square) ![License](https://img.shields.io/github/license/sunwen1983/agent-bazaar?style=flat-square)

### HeimdallOps — AI incident investigator

Co-building with friends: an AI that investigates production incidents end to end — audit, playbook, knowledge graph, remediation. (Private repo.)

### AI Interview Coach — AI mock interviews, monetization-first

AI mock interviews with follow-ups, rubric scoring, and weak-point tracking. Bilingual by design: English questions, Chinese feedback. (Private repo, in active development.)

## 🎮 Side quests

### [Merge Attic — Cozy Antique Shop](https://github.com/sunwen1983/merge-attic) — a merge + idle game 🏺

Grandma Rose left you her dusty attic. Merge matching antiques through 3 lines × 6 tiers, fill collectors' orders, hire idle helpers, and chase 2% golden variants (5× value, 18-piece collection). Offline earnings up to 8 hours, a 6-chapter shop story, and a procedural music-box soundtrack — all in one self-contained HTML file.

![Stars](https://img.shields.io/github/stars/sunwen1983/merge-attic?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sunwen1983/merge-attic?style=flat-square) ![License](https://img.shields.io/github/license/sunwen1983/merge-attic?style=flat-square)

- 🎮 Play it on [itch.io](https://sunwen1983.itch.io/merge-attic-cozy-antique-shop) · free, tips open
- ⚡ Built with AI agents, iterated from player feedback — clerk haggling, drag-and-drop merging, save codes

### [Antastic: Idle Ant Colony](https://github.com/sunwen1983/antastic) — an idle game 🐜

A browser idle / clicker game: hatch Worker, Scout and Soldier ants, dig four underground chambers, discover 8 rare mutant ants, and migrate for Royal Jelly. Offline earnings up to 8 hours, autosave, zero backend — a single 66 KB HTML file.

![Stars](https://img.shields.io/github/stars/sunwen1983/antastic?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/sunwen1983/antastic?style=flat-square) ![License](https://img.shields.io/github/license/sunwen1983/antastic?style=flat-square)

- ⚡ From idea to submission in one morning

## 🛠️ Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=anthropic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

## 📊 GitHub stats

![Wen's GitHub stats](https://github-readme-stats.vercel.app/api?username=sunwen1983&show_icons=true&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=sunwen1983&layout=compact&hide_border=true)

![GitHub streak](https://streak-stats.demolab.com?user=sunwen1983&hide_border=true)

## 📫 Reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wen-sun-8b27aa67)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:wen.sun1217@gmail.com)
[![Dev.to](https://img.shields.io/badge/Dev.to-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/sunwen1983)

---

*Fun fact: I spent 14 years designing landscapes (2007–2021) before switching to software.*
