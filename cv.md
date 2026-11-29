# Gianni Rondini

**Principal Engineer · Solution Architect · AI Platform & Developer Experience**

📧 gianni.rondini@gmail.com · 🌍 Italian Nationality · 🔗 [github.com/giannirondini](https://github.com/giannirondini)

---

## Professional Summary

Principal Engineer with **14+ years** across backend (Java, Quarkus, Spring), frontend (Angular, TypeScript), and distributed API architecture. Currently driving **GenAI integration and the developer-experience practice** in a \~300-person department at Amadeus — prompt and context engineering, advanced GitHub Copilot and Claude Code customisation, custom agents and MCP servers. Roughly doubled daily Copilot users (\~55 → \~110) over two enablement waves, and now building agentic AI, including a **LangGraph**-based talk-to-your-data agent over Databricks. Ships open source outside the day job: a native macOS Copilot client, MCP tooling, and local-AI pipelines. SAFe-certified Scrum Master who has driven API governance across multi-team organisations.

- 🧠 **AI & GenAI** — Agentic AI (LangGraph), MCP server development, local LLM deployment, Copilot & Claude Code enablement (daily Copilot users \~55 → \~110)
- 🏗️ **Architecture** — API-first design, API governance, microservices, Azure platform engineering
- 👥 **Leadership** — SAFe Scrum Master, cross-team mentorship, engineering standards
- 🛠️ **Open Source** — Native macOS Copilot client, MCP tooling, local-AI pipelines, accessible web apps

---

## Core Competencies

| Category | Skills |
|---|---|
| **AI / GenAI Engineering** | Prompt engineering · Context engineering · AI-DLC · MCP (Model Context Protocol) server development · Custom agents · Multi-agent systems · GitHub Copilot advanced customisation (repo-level workflows & instructions) · Claude Code · Ollama · LM Studio · Local LLM deployment · Ossie (semantic layer) · Developer-experience automation |
| **Languages & Runtimes** | Java · TypeScript · JavaScript · Python · SQL · Bash · Swift · Node.js · Groovy |
| **Frameworks** | LangGraph · Angular · RxJS · NgRx · Quarkus · Spring · Hibernate |
| **API & Architecture** | OpenAPI · API-first design · API Governance · Microservices · Event-driven architecture · Azure API Management · API Gateway · Stoplight |
| **Cloud & Platform** | Azure (Databricks, Functions, CDN, APIM) · OpenShift · Docker · CouchBase · Oracle DB · WebLogic · JBoss · WebSphere |
| **DevOps & Observability** | GitHub Actions · Jenkins · ArgoCD · SonarQube · Splunk · Datadog |
| **Methodology & Leadership** | Agile · Scrum (PSM I) · SAFe 5 Scrum Master · POD AI focused teams · Technical leadership · Cross-functional collaboration · Mentorship · Product engineering · Developer productivity |

---

## Professional Experience

### Principal Engineer — AI Platform & Developer Experience
**Amadeus** · Airline Solutions — Offer Engineering · *June 2026 – Present*

*Max for Airlines — Talk to Your Data · conversational analytics agent for airline data.*

- Developed internal **MCP servers** to connect enterprise tooling with AI assistants, extending agent capabilities beyond out-of-the-box functionality and enabling context-aware automation across workflows.
- Designed and built **Analytics Agent**, which answers airline business questions in plain language from Azure Databricks. It is a deterministic **LangGraph** pipeline: the LLM writes a validated query plan instead of raw SQL, the plan is checked against the schema and domain knowledge, there is one replan loop, and integration tests catch drift when the knowledge base changes.
- Added **multi-turn conversation** by keeping the last query plan and answer in the agent's state, so follow-up questions don't start from scratch. Optimised context sent to the LLM, including support for the **Apache Ossie** semantic-layer standard and better handling of long sessions that hit context-window limits.
- Integrated the agent as a **domain agent** in the team's multi-agent application, built on an internal agentic framework. The agents run on cloud infrastructure and the LLMs are hosted on Azure AI Foundry.

**Stack:** Python · LangGraph · Azure AI Foundry · Azure Databricks · SQL · Ossie (semantic layer) · Multi-agent systems

---

### Principal Engineer — AI Platform & Developer Experience
**Amadeus** · Airline Solutions — Offer Engineering · *Nov 2024 – May 2026*

*Pricing Cockpit — airline offer-price optimisation platform.*

- Drove **GenAI adoption** across a \~300-person department (hands-on support for 6 feature teams plus org-wide enablement): daily active GitHub Copilot users roughly doubled, \~55 → \~110 (peak 120), over two waves. Set prompt/context-engineering standards, rolled out repo-level **GitHub Copilot customisation** and custom agents, piloted **Claude Code**.
- Operationalised **local LLM tooling** (Ollama, LM Studio) for privacy-sensitive use cases and evaluation workflows, giving engineers AI options without data-exit concerns.
- Owned end-to-end delivery of the **Pricing Cockpit** — Angular / NgRx / RxJS front-end through Python / OpenAPI back-end on Azure Databricks — including performance tuning that reduced query latency and API response times.
- Established **engineering standards and knowledge-sharing practices** across the organisation; authored extensive Confluence documentation — architectural decisions, how-to guides, and tooling playbooks — adopted as reference material across teams.
- Active contributor to internal **API and Agile improvement groups** shaping cross-product engineering practice, and a regular voice in the internal **macOS support community** for fellow engineers.

**Stack:** Angular · NgRx · RxJS · TypeScript · Python · OpenAPI · Azure Databricks · GitHub · Jenkins · ArgoCD · GitHub Copilot · Claude Code · Ollama · LM Studio · SAFe

---

### Principal Engineer & Solution Architect — Component Owner, Guest-Facing APIs
**Amadeus** · Amadeus Hospitality · *Jan 2024 – Nov 2024*

*iHotelier (TravelClick) — hospitality guest experience platform.*

- Defined the **technical roadmap and architecture** for Guest Facing Applications; represented GFA on the **HOS API Board**, shaping cross-product API strategy.
- Led the **TravelClick → Amadeus infrastructure migration**, modernising CI/CD pipelines across multiple teams.
- Designed the **API Gateway integration** for iHotelier and ACRS APIs, enabling unified access patterns across the hospitality suite.
- Stood up production **observability** (Splunk, Datadog) and drove cross-product API performance analysis initiatives.

**Stack:** OpenAPI · API Governance · Java · Quarkus · Docker · Jenkins · Splunk · Datadog · Ollama · SAFe

---

### Senior Engineer — Cytric Expert & API Governance Lead
**Amadeus** · Cytric Solutions · *Sep 2021 – Dec 2023*

*Cytric Easy — corporate travel platform used by enterprise customers globally.*

- **API Governance (org-wide initiative):** Led the standardisation of **API-first design practices across Cytric teams** — evaluated and adopted Stoplight as the org-wide tool, trained teams on its usage, and authored governance playbooks and tooling documentation in Confluence that became reference material for new engineers joining the programme.
- **Cytric monolith API integration strategy:** *Identified the integration gap* in the Cytric monolith and *delivered a working base architecture* that teams could build on top of — transforming API integration from a per-team effort into a shared platform pattern that scaled across the product.
- Designed and built **Azure API Management CI/CD pipelines**, unblocking API deployment velocity for multiple teams working on the monolith.
- Delivered targeted performance wins: **Azure CDN** for image delivery and **Azure Functions** for data synchronisation flows.
- Integrated **CouchBase** for system sync, deployed the **Azure API Portal Manager**, and contributed to broader microservice architecture evolution.
- Mentored junior developers and supported Agile practices across the organisation.

**Stack:** OpenAPI · API Governance · Java · Quarkus · OpenShift · CouchBase · Docker · Azure (APIM, CDN, Functions) · GitHub · Ollama · SAFe

---

### Senior Software Engineer — NDC API integration for Cytric
**Amadeus** · *Jun 2019 – Aug 2021*

*Same NDC programme, continued as Amadeus staff after moving from the Alten contract.*

---

### Senior Software Engineer & Scrum Master (Contractor for Amadeus IT Solutions)
**Alten** · *Sep 2016 – May 2019*

Continuous assignment at Amadeus across four successive Cytric initiatives:

- **NDC API integration for Cytric** *(2018–2019)* — Led technical strategy and delivery of the New Distribution Capability integration: transformation, routing, and error-handling components; built **Dockerised WebLogic QA infrastructure** with Jenkins; documented Oracle DB duplication procedures for test environments. Served as **Scrum Master** driving Agile discipline across the team.
- **Cytric Expense (Angular app)** *(2017–2018)* — Developed a new Angular application that simplified expense-claim submission for corporate travellers; integrated authentication, validation, and reporting flows over OpenAPI contracts.
- **Cytric UI modernisation & core development** *(2017)* — Delivered a full UX-led UI redesign; contributed platform features, code reviews, and mentorship on the Cytric core team.
- **CPS (Cytric Profile Synch) migration** *(2016–2017)* — Built user-provisioning tooling for the AeTM → Cytric corporate-user migration, ensuring continuity of service during the cutover.

**Stack:** Java · Angular · TypeScript · JavaScript · Oracle · WebLogic · Docker · Jenkins · SonarQube · Git · OpenAPI · Scrum · SAFe

---

### Senior Software Engineer & Analyst
**Accenture** · *Oct 2012 – Aug 2016*

- **Ministry of Health & AIFA (Italian public sector):** Delivered multiple full-stack web applications using Java, Spring, Hibernate, and PL/SQL on WebSphere/JBoss; built operational reporting with Jasper/iReport.
- **ASL CN1 Savigliano — CAMS platform modernisation:** Led the migration of the hospital's Central Appointment Management System from Digital Unix to CentOS, including full-stack modernisation across C++, Java, WebSocket, Oracle, and JBoss.

**Stack:** Java · Spring · Hibernate · JavaScript · jQuery · HTML5 · Bootstrap · Oracle · PL/SQL · C++ · Bash · WebSocket · WebSphere · JBoss

---

## Selected Open Source & Side Projects

Personal projects built to explore AI tooling, developer experience, and product-shaped thinking. Full source and history at [github.com/giannirondini](https://github.com/giannirondini).

- **[⚓ anchor](https://github.com/giannirondini/anchor)** — *Swift · macOS · NodeJS · GitHub Copilot SDK*
  Native macOS chat client for GitHub Copilot, delivering a ChatGPT-style experience powered directly by the Copilot SDK.

- **[🔌 mockoon-mcp](https://github.com/giannirondini/mockoon-mcp)** — *TypeScript · Model Context Protocol · Mockoon · OpenAPI*
  MCP server for Mockoon configurations — enables AI assistants to read, modify, and manage routes, responses, environments, and data buckets programmatically. Extends agentic AI into API mocking workflows.

- **[🎙️ local-whisper](https://github.com/giannirondini/local-whisper)** — *Python · Whisper · Ollama*
  Privacy-focused, fully offline voice-to-text tool for macOS: hotkey-triggered audio capture, Whisper transcription, Ollama-based refinement. 100% local inference, no cloud dependencies.

- **[🔊 ollama-tts-reader](https://github.com/giannirondini/ollama-tts-reader)** — *Zsh · Perl · Ollama · Gemma · Alfred*
  The reverse of local-whisper: select text in any macOS app and hear it read aloud by Ollama's local Phonon TTS, or get a short summary from a local Gemma model first. Alfred workflow, right-click Service and CLI front-ends; the next chunk is synthesised while the current one plays, so speech starts almost immediately. 100% local, no pip or brew installs.

- **[🔖 SidebArc](https://github.com/giannirondini/sidebarc)** — *Swift · AppKit · macOS*
  Native macOS bookmark manager that attaches to any browser window as an Arc-style sidebar. Extended fork of [Arcmark](https://github.com/Geek-1001/arcmark) (MIT): added profiles, a shared Favorites grid, switch-to-open-tab via Apple Events, data export/import, and custom space colours; hardened the local API used by AI agents with a per-launch bearer token, and tripled the test suite.

- **[🧘 yoga-home](https://github.com/giannirondini/yoga-home)** — *JavaScript · HTML · CSS*
  Static web app for guided yoga, tai-chi, and cardio sessions, designed for users aged 60+ (Italian UI). Deliberately backend-free and subscription-free — a study in minimal, accessible delivery.

*Also: personal macOS automation toolkit (AppleScript / Bash) for developer-environment bootstrapping, Jira ticket lookup, and start-of-day / end-of-day workstation routines.*

---

## Education

- **Master of Science in Informatics Engineering** — Communications Networks major · *Politecnico di Torino, 2010–2011*
- **Bachelor of Science in Informatics Engineering** · *Politecnico di Torino, 2007–2008*

---

## Certifications

- **Certified SAFe 5 Scrum Master** *(2021)*
- **Professional Scrum Master I** — Scrum.org *(2019)*
- **Advanced Java Developer** *(2012)*

---

## Languages

| Language | Proficiency |
|---|---|
| 🇮🇹 Italian | Native |
| 🇬🇧 English | Full professional proficiency |
| 🇫🇷 French | Full professional proficiency |

---

## Publications

Rossi C., **Rondini G.**, Casetti C., Chiasserini C.-F. — *"A New Metric for Admission Control in Multi-Rate 802.11 WLANs"* — ACEWONS, 2011.
