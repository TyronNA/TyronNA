<picture><source media="(prefers-color-scheme: dark)" srcset="images/card-banner-dark.png"><img src="images/card-banner-light.png" alt="Hi, I'm Tyron. Full-stack engineer from Vietnam who ships things end-to-end and builds them with AI agents. Go, Rust, Next.js, TypeScript, PostgreSQL, Claude Agent SDK, ESP32. One solo-built game live on Google Play, five AI pipelines, three public dev tools, a 24/7 home lab."></picture>

<p align="center">
  <a href="https://www.linkedin.com/in/tyron-nhat-anh-a484a4154/"><img src="https://img.shields.io/badge/LinkedIn-tyron--nhat--anh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:nguyennhatanh96@gmail.com"><img src="https://img.shields.io/badge/Email-nguyennhatanh96@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://bibaplay.com"><img src="https://img.shields.io/badge/Bàn%20Ráp-bibaplay.com-F59E0B?style=for-the-badge&logo=espressif&logoColor=white" alt="Bàn Ráp"></a>
</p>

## 🚀 Things I've shipped

<table>
<tr>
<td width="50%"><a href="https://github.com/TyronNA/devhub-app"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-tile-devhub-dark.png"><img src="images/card-tile-devhub-light.png" alt="Dev Hub: native macOS app in Rust. One window for every Claude Code and Codex chat across all repos, and the same chat on the phone." width="100%"></picture></a></td>
<td width="50%"><a href="https://github.com/TyronNA/vn-ime"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-tile-vnime-dark.png"><img src="images/card-tile-vnime-light.png" alt="VnIme: Telex Vietnamese input method for macOS in Rust and Swift, MIT licensed, no dependencies." width="100%"></picture></a></td>
</tr>
<tr>
<td width="50%"><a href="https://play.google.com/store/apps/details?id=com.mgho.app"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-tile-tales-dark.png"><img src="images/card-tile-tales-light.png" alt="Tales of Ascension: solo-built wuxia auto-battler card RPG, live on Google Play. Next.js, Capacitor, Go, PostgreSQL, Cocos Creator." width="100%"></picture></a></td>
<td width="50%"><a href="https://bibaplay.com"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-tile-banrap-dark.png"><img src="images/card-tile-banrap-light.png" alt="Bàn Ráp: free self-study electronics course in Vietnamese, from Ohm's law to ESP32 to robots, with a circuit simulator." width="100%"></picture></a></td>
</tr>
</table>

<sub>Bàn Ráp is open source too: [code](https://github.com/TyronNA/bibaplay), including the ESP32 robot firmware and its Gemini Live voice server. Dev Hub started as a [VS Code extension](https://github.com/TyronNA/devhub-for-claude-code).</sub>

## 🌱 Currently learning

- **Robotics** — working up from electronics basics to ESP32 to small robots: sensors, motors, lithium power, an on-device voice assistant. I write up what I learn as [Bàn Ráp](https://bibaplay.com).
- **AI agents** — multi-agent orchestration, tool permissions and human-in-the-loop gates, keeping long-running agents cheap and safe to leave alone.

## 🤖 AI pipelines

<picture><source media="(prefers-color-scheme: dark)" srcset="images/card-rule-dark.png"><img src="images/card-rule-light.png" alt="How I build AI pipelines: input (Slack thread, Jira ticket, email, topic) goes to deterministic code (orchestration, retries, budgets, loop limits), which calls the model for judgement calls (plans, reviews, drafts); anything irreversible (merge, send, submit) waits at a human gate."></picture>

Anything irreversible — a merge, a sent email, a submitted order — waits for a human.

| Pipeline | In → out |
| --- | --- |
| 🧑‍💻 **Multi-agent dev team in Slack** | a request in a Slack thread → PO / BA / Dev / Review sub-agents on the Claude Agent SDK → a PR in an isolated git worktree. GitHub and Jira are in-process tools; merging or approving a PR pops ✅ / ❌ buttons back into the thread. One long-lived session per thread, resumed across restarts. |
| 📋 **Ticket → plan → code** | a daemon watches the Jira board, works out which services a ticket touches and writes a versioned implementation plan. Approval must name the exact plan version a human read; only then does it implement, with per-task budget caps and bounded fix loops. |
| 📧 **Email intake agent** | customer order emails in a shared mailbox → structured orders in a Postgres review queue → a human approves before anything is submitted. |
| 💬 **Ops assistant** | internal chatbot (FastAPI + Gemini) that answers questions about live orders and drivers through read-only API tools, plus a code-knowledge index — docs, call graph and semantic search — over the backend services. Tool-loop limits and duplicate-call suppression built in. |
| 🎬 **History video pipeline** | a topic → researched script → voice → shots → finished MP4, for two YouTube history channels. Editorial rule changes are blind-judged against a narrative benchmark before they ship. |

## 🛠️ Agents & tooling

- **[Dev Hub](https://github.com/TyronNA/devhub-app)** — a native macOS app (Rust + embedded Chromium) that runs Claude Code and Codex sessions across many repos from one window, with the same page on my phone. 257 MB against ~1 GB for the VS Code setup it replaced.
- **[VnIme](https://github.com/TyronNA/vn-ime)** — my own Vietnamese input method: a dependency-free Rust engine behind InputMethodKit, ~1,000 lines.
- **Read-only review bot** — @mention in Slack → Claude reviews a local repo. Write tools are hard-blocked, down to `&&`-chained shell commands.
- **Home lab** — an always-on Intel N100 box running the bots, a GitHub Actions runner and Postgres in Docker, reachable over Tailscale.

## 🧰 Stack

| | |
|---|---|
| **Backend** | <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> |
| **Frontend** | <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"> <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift"> |
| **Games** | <img src="https://img.shields.io/badge/Cocos%20Creator-55C2E1?style=flat-square&logo=cocos&logoColor=white" alt="Cocos Creator"> <img src="https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor"> |
| **AI** | <img src="https://img.shields.io/badge/Claude%20Agent%20SDK-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Agent SDK"> <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"> <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg"> |
| **Ops** | <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale"> <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32"> |
