<div align="center">

# ⚡ OpenWatt

**Bridge pre-AI systems to local AI Agents — at near-zero cost.**

*让 AI 时代之前的存量项目与 Web 系统，以极低成本、零代码改造快速暴露给本地 AI Agent。*

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://github.com/openwatt-ai/openwatt/blob/main/LICENSE)
[![Core Repo](https://img.shields.io/badge/Core-openwatt--ai%2Fopenwatt-2563eb.svg)](https://github.com/openwatt-ai/openwatt)
[![Official Market](https://img.shields.io/badge/Market-openwatt--ai%2Fopenwatt--market-8b5cf6.svg)](https://github.com/openwatt-ai/openwatt-market)

</div>

![OpenWatt Architecture](https://raw.githubusercontent.com/openwatt-ai/openwatt/main/docs/assets/architecture.jpg)

---

### Why OpenWatt?

Before the AI era, teams built countless web consoles, internal admin portals, legacy tools, and SaaS workflows. Most of them have **no OpenAPI specs, no MCP servers, and complex browser-only authentication**. Rewriting backends or building custom gateways just so local Coding Agents can use them is slow, fragile, and expensive.

**OpenWatt** provides a lightweight, local-first bridge so **any existing web system can become Agent-ready in minutes — without touching a single line of legacy backend code**:

1. **Zero Backend Rewrite · Record to Expose**
   Record real operations directly in Chrome (CDP), auto-redact secrets, and turn existing web endpoints into reusable Agent Skills and declarative channel specs in minutes.
2. **Zero Built-in Channels · Credentials Never Leave Your Browser**
   No hardcoded enterprise connectors, no plaintext cookie/token exports. Every site connection is declared in a strict, human-confirmed JSON spec with dynamic per-host Chrome permissions (`optional_host_permissions`).
3. **One Bridge · 14+ Local Coding Agents**
   Publish once, sync everywhere — Claude Code, Codex, Cursor, Antigravity, Trae, Qwen Code, Windsurf, Cline, OpenCode, and more share the same local Skill Bridge without ever overwriting your personal skills.
4. **Decentralized GitHub Market · Zero Server Maintenance**
   Use any public or private GitHub repository as a Skill & Channel marketplace. Share capabilities across your team via standard Git commits and Pull Requests.

---

### 为什么需要 OpenWatt？

AI 时代之前，每个团队都沉淀了大量 Web 后台、老旧业务系统、运维控制台与内部工具——它们大多**没有 OpenAPI/MCP 接口、鉴权链路复杂、只能通过浏览器访问**。为了接入 AI Agent 去改造老系统或重写网关，成本高、周期长、风险大。

**OpenWatt** 是一套面向本地 AI Agent 的极简低成本接入方案，**无需修改老系统一行代码**，即可让存量系统快速具备被本地 Agent 调用的能力：

- **录制即接入**：在 Chrome 直接录制页面操作，自动脱敏凭据，快速提炼声明式鉴权通道与 Agent Skill。
- **零内置通道、凭据不出浏览器**：仅绑定本地回环端口，所有目标站点经人工核准域名与方法后按需动态授权，安全可控。
- **一次封装、14+ 本地 Agent 通用**：通过本地 Skill Bridge 自动分发至 Claude Code、Codex、Cursor、Antigravity、Trae、Qwen Code 等主流 Agent。
- **GitHub 仓库即市场**：零中心服务器运维，基于公开或私有 GitHub 仓库完成团队技能的下载、更新与 PR 协作。

---

### Repositories

| Repository | Description |
|---|---|
| [`openwatt-ai/openwatt`](https://github.com/openwatt-ai/openwatt) | Core CLI, local loopback relay (`:27431`), Chrome MV3 extension, CDP recorder & 14-Agent Skill Bridge |
| [`openwatt-ai/openwatt-market`](https://github.com/openwatt-ai/openwatt-market) | Official default GitHub Skill & declarative Channel marketplace |

---

### License

All repositories under `openwatt-ai` are licensed under **GNU Affero General Public License v3.0 (AGPL-3.0)**. Any modified distribution or network/SaaS deployment must disclose complete source code under AGPL-3.0. For closed-source commercial licensing inquiries, please contact the maintainers.
