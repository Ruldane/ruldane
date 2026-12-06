<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:3B2F8F,100:6C63FF&height=230&section=header&text=Laurent%20Nizzoli&fontSize=58&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=AI%20Product%20Engineer%20%C2%B7%20Agents%20%C2%B7%20MCP%20%C2%B7%20Full-Stack&descSize=20&descAlignY=58&descColor=E6E1FF" width="100%" alt="Laurent Nizzoli, AI Product Engineer" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2800&pause=900&color=8B85FF&center=true&vCenter=true&width=720&height=48&lines=I+build+agents+that+debug+production.;MCP+servers+with+scopes%2C+audit+and+guardrails.;Skills%2C+not+just+prompts.;Rules+first.+LLM+for+the+hard+cases.+Humans+decide.;From+HR+to+AI+engineering%2C+the+long+way+round." alt="I build agents that debug production. MCP servers with scopes, audit and guardrails. Skills, not just prompts." /></a>

<p>
<a href="https://laurent-nizzoli.com/"><img src="https://img.shields.io/badge/Website-laurent--nizzoli.com-6C63FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
<a href="https://www.linkedin.com/in/laurent-nizzoli-7b1296180"><img src="https://img.shields.io/badge/LinkedIn-Laurent_Nizzoli-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/Based_in-Strasbourg,_France-1F2937?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Strasbourg, France" />
</p>

</div>

---

## 🧭 Right now

**Full-Stack Software Engineer & AI Product Engineer at [Thermo Fisher Scientific](https://www.thermofisher.com)** (since Sep 2025).
I design and ship AI systems that run in production: an LLM back-office service used every day by a 40+ person product
data team, the MCP servers that let agents work on real systems safely, and the agents that diagnose what breaks.

<div align="center">

| 👥 **40+** | 🎯 **91%** | 🧰 **7** | 🧠 **6** | 🌍 **16** |
|:---:|:---:|:---:|:---:|:---:|
| people use my AI back-office service daily | of identification cases resolved automatically (production sample) | tool families behind one MCP entry point | versioned agent skills for debugging, deploys and QA | EU countries served by platforms I built |

</div>

---

## 🔍 The agent that finds out *why production is broken*

A bug or a failing request comes in. An agent, guided by versioned skills, follows it across every system it touched and
comes back with evidence, not guesses. In a production test it found a failing ERP submission and proved it with the
database records, the application logs and the Kafka response.

```mermaid
flowchart LR
    bug([🐞 Failing request]) --> agent{{🤖 Agent<br/>+ versioned skills}}
    agent --> hub[🧭 MCP hub<br/>discovery · validation · permissions<br/>timeouts · fault isolation · tracing]
    hub --> gh[GitHub]
    hub --> jira[Jira · Confluence]
    hub --> k8s[Kubernetes<br/>read-only RBAC]
    hub --> pg[(PostgreSQL)]
    hub --> kafka[[Kafka<br/>offsets · lag]]
    hub --> loki[Grafana Loki]
    gh & jira & k8s & pg & kafka & loki --> report[📋 Evidence-backed report]
    report --> human([👤 A person approves the fix])
```

<table>
<tr>
<td width="50%" valign="top">

### 🛠️ What I built at work

- **AI back office** — architecture and Python backend. Deterministic rules settle verified matches, an LLM weighs the
  ambiguous ones against reference data, weak evidence goes to a human. **In production since Nov 2026.**
- **MCP servers** — API gateway (OIDC, per-operation authorization, SSRF protection, rate limits, audit, confirmation for
  sensitive calls), SQL (parameterized queries, rollback, row caps, masking), Kafka, Kubernetes, Grafana Loki,
  Jira–Confluence in TypeScript.
- **One MCP entry point** for seven tool families, with six versioned skills: request debugging, deployment checks, QA
  campaigns, Kafka evidence, multithreading analysis, technical docs.
- **Bug-to-fix workflow** — a bug opens a Jira ticket and a fix plan in Confluence; once a person approves it, the fix is
  coded. 25 push + 25 creation QA scenarios run end to end.

</td>
<td width="50%" valign="top">

### 🛡️ How I keep AI honest

- **Six independent AI reviewers** (quality, simplification, security, performance, deployment, tests) on every eligible
  PR; a P0/P1 finding blocks promotion to the next environment. Humans own merge and release.
- **Evaluation before adoption** — an AI approach is tested on real use cases against an expert's work and adopted only
  when ~90% of its answers match. Models are compared on the same cases.
- **Acceptance reports on autopilot** — an agent drives the app through Playwright MCP, takes screenshots and publishes a
  report in Confluence so the business approves each feature before QA or production.
- **CI/CD** with GitHub Actions to dev, QA and production on Kubernetes.

</td>
</tr>
</table>

---

## 🚀 Things I build on my own time

<table>
<tr>
<td width="50%" valign="top">

### 🎓 [Tremplin](https://github.com/Ruldane/learning_platform_and_review_ai)
A local learning and career platform **run by AI agents**. LangGraph graphs write programs and lessons: a Scout keeps
3–6 sources, a Writer drafts from them only, a Verifier runs deterministic checks then a model checks the claims. A
four-agent **Learning Council** debates with two human checkpoints. Its MCP server has access levels from read-only to
user-approved writes.

`LangGraph` `FastAPI` `React 19` `Qdrant` `MCP` `Playwright`

</td>
<td width="50%" valign="top">

### 🧩 [Diagram AI](https://github.com/Ruldane/diagram-ai)
A live diagramming canvas for people **and** agents. The app is its own MCP server: Claude Code or Codex draws, reads
your selection, answers your comments and checks its own rendering. Exports to SVG, PNG, vector PDF, editable
PowerPoint, draw.io and Mermaid from one rendering pipeline.

`TypeScript` `MCP` `Real-time sync` `Rendering pipeline`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏭 [NFactory](https://github.com/Ruldane/NFactory)
A **local-first AI software factory**: describe a need → plan → code → tests → deliverable. Agents build real Python
APIs, React + FastAPI web apps and scripts, on the AI engines you configure.

`Python` `Agents` `Code generation`

</td>
<td width="50%" valign="top">

### 📄 [Resume Studio](https://github.com/Ruldane/resume-studio)
An evidence-led CV and application studio: every change the AI proposes to a tailored CV must cite a confirmed fact, a hard two-page limit is
measured on the real layout, and an MCP server lets an agent drive the whole pipeline while the person keeps the final
say.

`Next.js 16` `PostgreSQL` `Drizzle` `MCP` `Three.js`

</td>
</tr>
</table>

### 🔗 Tremplin × Resume Studio — learn it, prove it, apply with it

<p align="center">
  <img src="assets/tremplin-resume-studio.svg" width="100%" alt="Tremplin on the left, Resume Studio on the right. An arc carries what you learn to Resume Studio as proposed evidence; a second arc carries what a job asks for back to Tremplin as a learning plan. Both go through MCP with a scoped token.">
</p>

Two apps, one loop. **Tremplin** is where I learn: agents plan the path, write and check the lessons, quiz me and keep
my skills map. **Resume Studio** is where I apply: every line of a tailored CV must cite a fact I confirmed. They talk
through **MCP**: Resume Studio is a client of my own Tremplin, with a scoped token and Tremplin's access levels.

```mermaid
sequenceDiagram
    autonumber
    actor Me as 👤 Me
    participant RS as 📄 Resume Studio
    participant TP as 🎓 Tremplin (MCP)

    rect rgba(43, 179, 160, 0.12)
    Note over RS,TP: 1 · SYNC: what I learn becomes evidence I can confirm
    RS->>TP: skill_transfer_list_proofs
    TP-->>RS: my learning record (quizzes, study sessions, programs)
    RS->>RS: PROPOSED claims, skipping what came from my CV<br/>a program in progress reads "currently following"
    RS-->>Me: new facts to review
    Me->>RS: confirm or reject each one
    end

    rect rgba(139, 133, 255, 0.12)
    Note over RS,TP: 2 · PLAN THE GAP: what a job asks for becomes a learning plan
    RS->>TP: postings_write_posting (the job, stored as data)
    RS->>TP: postings_relaunch_gap
    RS->>TP: gap_get_gap (my skills vs its requirements)
    RS->>TP: gap_plan_missing_skills (up to 10 missing skills)
    TP-->>Me: a proposal for my program
    Me->>TP: approve it in Tremplin
    end
```

> [!NOTE]
> Nothing crosses on its own authority. A synced fact stays **proposed** until I confirm it in Resume Studio, a program change
> waits for my approval in Tremplin, and nothing is ever sent to an employer. Apply → find a gap → learn it → it comes
> back as evidence → a stronger CV that is still true.

### 🌒 Living worlds — simulations, not animations

Small invented worlds that keep running whether you watch or not.

| | World | What lives inside |
|:---:|---|---|
| 🧵 | **[The Unfinished Tapestry](https://tapestry-tau.vercel.app)** · [code](https://github.com/Ruldane/tapestry) | A wool-on-linen hanging of a village begun in 1382: about a hundred named people and their animals, still being stitched. |
| 🐜 | **[The Hollow Hill](https://hollow-hill-five.vercel.app)** · [code](https://github.com/Ruldane/hollow-hill) | A glass formicarium where several thousand individual ants dig, forage, fight, mourn and grow. |
| ☎️ | **[Halcyon Exchange](https://halcyon-beta-three.vercel.app)** · [code](https://github.com/Ruldane/halcyon) | 1929, night shift at the switchboard of a harbour city: 277 people, 142 telephone lines, all in a Web Worker. |
| 🎋 | **[The Still Garden](https://still-garden-pi.vercel.app)** · [code](https://github.com/Ruldane/still-garden) | A six-panel ink-and-gold screen of a walled garden, lit by the light of the room, that has not stopped growing. |
| 🌳 | **[The Chronicle of Alderwood](https://aldwerwood.vercel.app)** · [code](https://github.com/Ruldane/aldwerwood) | A naturalist's journal kept by four generations on one wood, 1887 to tonight. Scroll is time. |

<details>
<summary><b>⚡ More AI apps, all live</b></summary>
<br/>

| App | Live | Code |
|---|---|---|
| 🔥 **AI Resume Roaster & Optimizer** — roasts weak resumes, then rewrites them | [demo](https://ai-resume-review-pdf.vercel.app) | [repo](https://github.com/Ruldane/ai-resume-review-pdf) |
| 🎮 **GameGuide AI** — gaming assistant with a RAG pipeline and dynamic theming | [demo](https://ai-video-game-solution.vercel.app) | [repo](https://github.com/Ruldane/ai-video-game-solution) |
| 🧑‍💻 **AI Code Review Agent** — reviews a pull request like a senior engineer | [demo](https://ai-review-agent.vercel.app) | [repo](https://github.com/Ruldane/ai-review-agent) |
| 🧱 **AI System Prompt Builder** — snap prompt blocks together by drag and drop | [demo](https://system-prompt-build-ai.vercel.app) | [repo](https://github.com/Ruldane/system-prompt-build-ai) |
| 📊 **AI Data Analyzer** — explore a dataset in plain language | [demo](https://data-analyzer-ai.vercel.app) | [repo](https://github.com/Ruldane/data-analyzer-ai) |
| 🖥️ **CloudOS** — a macOS-inspired desktop that runs in the browser | [demo](https://mac-os-clone-eight.vercel.app) | [repo](https://github.com/Ruldane/mac-os-clone) |
| ♻️ **AI Content Repurposer** — one piece of content, many formats | — | [repo](https://github.com/Ruldane/ai-content-repurposer) |

</details>

---

## 🧰 Stack

<div align="center">

**Languages & back end**<br/>
<img src="https://skillicons.dev/icons?i=python,ts,js,nodejs,fastapi,flask,django,spring,php&perline=9" alt="Python, TypeScript, JavaScript, Node.js, FastAPI, Flask, Django, Spring, PHP" />

**Front end**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vue,tailwind,threejs,materialui&perline=9" alt="React, Next.js, Vue, Tailwind, Three.js, Material UI" />

**Data, infra & observability**<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,mongodb,kafka,docker,kubernetes,grafana,aws,githubactions,nginx,linux&perline=12" alt="PostgreSQL, MySQL, Redis, MongoDB, Kafka, Docker, Kubernetes, Grafana, AWS, GitHub Actions, Nginx, Linux" />

**AI & agents**<br/>
<img src="https://img.shields.io/badge/MCP_servers-6C63FF?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code" />
<img src="https://img.shields.io/badge/OpenAI_Codex-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI Codex" />
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logoColor=white" alt="Qdrant" />
<img src="https://img.shields.io/badge/Playwright_MCP-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright MCP" />
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />

</div>

---

## 🛤️ The long way round

I spent my first ten years in HR and administration: medical visits for 900+ employees at SNCF, payroll, contracts.
Then I retrained, in work-study, all the way to a master's degree as a software architect, and I have been building
software ever since.

| When | Where | What |
|---|---|---|
| **2025 → now** | Thermo Fisher Scientific | Full-Stack Software Engineer & AI Product Engineer: AI systems, MCP servers, agents in production |
| 2022 → 2025 | Thermo Fisher Scientific | Web Developer: a loyalty platform grown to 3,000+ active users, an intranet for 16 EU countries, a flyer engine for 15 countries and 22 PDF formats |
| 2019 → 2022 | Actif Solution (RH eScale) | Web Developer Analyst, apprenticeship: React front end, Symfony APIs, SQL dashboards |
| 2019 | SKWALSOFT | Trainee developer: Android app exchanging medical data between hospital departments |
| 2022 | ETNA | 🎓 Master, Software Architect and Application Developer |
| 2020 | Ifide Sup'Formation | 🎓 Bachelor, Developer IT / Cybersecurity |
| 2008 → 2018 | SNCF, FACE Var and others | HR and administration, the first career |

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ruldane/ruldane/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ruldane/ruldane/output/github-snake.svg" />
  <img alt="A snake eating my contribution graph" src="https://raw.githubusercontent.com/Ruldane/ruldane/output/github-snake-dark.svg" />
</picture>

**Building agents, MCP servers or developer tools? [Let's talk.](https://www.linkedin.com/in/laurent-nizzoli-7b1296180)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,45:3B2F8F,100:0D1117&height=120&section=footer" width="100%" alt="" />

</div>
