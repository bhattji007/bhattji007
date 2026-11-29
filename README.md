<a href="https://shubham.club"><img src="assets/banner.svg" alt="Shubham Bhatt: backend & platform engineer" width="100%"/></a>

<p align="center">
  <a href="https://shubham.club"><img src="https://img.shields.io/badge/shubham.club-0b1026?style=flat-square&logo=googlechrome&logoColor=f2a65a" /></a>
  <a href="https://linkedin.com/in/shubham-codes"><img src="https://img.shields.io/badge/LinkedIn-0b1026?style=flat-square&logo=linkedin&logoColor=f2a65a" /></a>
  <a href="https://twitter.com/ctrl_alt_deploy"><img src="https://img.shields.io/badge/@ctrl__alt__deploy-0b1026?style=flat-square&logo=x&logoColor=f2a65a" /></a>
  <a href="https://dev.to/bhattji007"><img src="https://img.shields.io/badge/dev.to-0b1026?style=flat-square&logo=devdotto&logoColor=f2a65a" /></a>
  <a href="mailto:shubhambhattrocks123@gmail.com"><img src="https://img.shields.io/badge/say_hi-0b1026?style=flat-square&logo=gmail&logoColor=f2a65a" /></a>
</p>

I'm a backend engineer at **TrulyMadly**. I started on the recommendation engine, then took on AI moderation, and now I also run the platform underneath it. Before this I was the founding engineer at **Dunlin.ai**.

I like the work that only gets noticed when it goes wrong: migrating live databases, rebuilding CI, retiring old services.

## 🏔️ Things I've moved without dropping

<table>
<tr>
<td width="50%" valign="top">

**🗄️ Every prod database onto Kubernetes**<br/>
Postgres, MongoDB, MySQL, ClickHouse, Qdrant and Redis moved onto KubeBlocks while the app kept serving traffic. Exited MongoDB Atlas (200M+ docs). Point-in-time recovery and backups verified every night.

</td>
<td width="50%" valign="top">

**🤖 LLMs as content moderators**<br/>
Chat moderation reading ~3k conversations a day (p50 ≈ 1.4 s), Gemini photo checks, and a selfie face-match that replaced DeepFace. Prompts are versioned and evaluated like code.

</td>
</tr>
<tr>
<td valign="top">

**💞 A dating app's recommendation engine**<br/>
Scoring model with activity decay, preference filters, an A/B-tested Explore tab. The slowest query went from **5.8 s → 30 ms**.

</td>
<td valign="top">

**🔁 GitOps, CI and the boring-good stuff**<br/>
35+ services on ArgoCD. CI runners on Kubernetes builds **~2× faster**. Security scanning plus tests as a merge gate in 25 repos. A dozen legacy services retired with no downtime.

</td>
</tr>
</table>

<details>
<summary><b>🚨 Favourite incidents</b> (the ones that taught me something)</summary>
<br/>

- **Split-brain MySQL** after a surprise cluster auto-upgrade. Rebuilt the replica from a disk snapshot in 35 minutes, then put guardrails on auto-upgrades.
- **A 26-second vector search** turned out to be an unindexed filter plus a misrouted client. One payload index brought it to 1 ms, and CPU went from 6 cores → 34m.
- **126k Temporal workflows** waking at 2 AM at the same moment, every night.
- **1.3 TB of logs** from a syncer reconnecting in a loop. Found it, rotated it, reported it upstream.

</details>

## 🛠️ After hours

| | |
|---|---|
| 🪟 **[beckon](https://github.com/bhattji007/beckon)** | Answer Claude Code from anywhere on your Mac: overlay cards for permission prompts, over any fullscreen app |
| 🧠 **[claude-session-logger](https://github.com/bhattji007/claude-session-logger)** | Every Claude Code session, summarized and searchable, with a `/recall` skill |
| 🛕 **[pahari-scroll](https://github.com/bhattji007/pahari-scroll)** | An endless procedural painting of the Jageshwar temple valley, home. [**→ live**](https://jageshwar.shubham.club) |
| 📰 **[shitty-news](https://github.com/bhattji007/shitty-news)** | Real Indian headlines inside every news-site dark pattern. A ₹0 paywall and 400 cookie vendors |
| ♟️ **[chess-vision-overlay](https://github.com/bhattji007/chess-vision-overlay)** | Shows legal moves and threats on the board while you learn |
| 🦀 **[IP-port-sniffer-rust](https://github.com/bhattji007/IP-port-sniffer-rust)** | Multithreaded port scanner, my first serious Rust |

## ⚙️ Daily drivers

<p>
  <img src="https://skillicons.dev/icons?i=py,ts,nodejs,rust,swift,fastapi,express&theme=dark" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=kubernetes,gcp,aws,docker,cloudflare,gitlab,githubactions&theme=dark" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis,rabbitmq,grafana,prometheus,sentry&theme=dark" />
</p>

<sub>also: KubeBlocks · ArgoCD · Argo Workflows & Rollouts · Helm · OpenTofu · ClickHouse · Qdrant · Temporal · BigQuery · Vertex AI / Gemini · Trivy · Semgrep · New Relic</sub>

## 💬 Ask me about

Live database migrations · databases on Kubernetes · putting LLMs in production without regret · recommendation systems · incident write-ups · 0 → 1 at a startup

<br/>
<img src="https://raw.githubusercontent.com/bhattji007/bhattji007/output/snake.svg" alt="snake eating my contributions" width="100%"/>

<p align="center"><sub>shipping quietly · building loudly · 🌲 from the deodar forests of Kumaon</sub></p>
