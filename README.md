<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0d1117,0d2137,0a3d62,1a5276&height=200&section=header&text=Oussama%20Nasri&fontSize=48&fontColor=cdd6f4&animation=twinkling&fontAlignY=35&desc=Forward%20Deployed%20AI%20Engineer%20%C2%B7%20System%20Design%20%C2%B7%20RAG%20%C2%B7%20Agents&descSize=17&descAlignY=56&descAlign=50" width="100%"/>

<a href="https://github.com/Oussama-nasri">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=89B4FA&center=true&vCenter=true&width=760&lines=From+the+client's+office+to+production;Designing+systems+end+to+end%3A+Rust%2C+AWS%2C+GPUs;Agents+with+real+tools%2C+built+on+MCP;Retrieval+that+works+in+Arabic%2C+French+%26+English;Open+to+AI+Engineering+roles+in+Europe" alt="Typing SVG" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-oussamanasri-1e1e2e?style=for-the-badge&logo=linkedin&logoColor=89b4fa)](https://linkedin.com/in/oussamanasri)
[![Email](https://img.shields.io/badge/Email-nasri__oussama%40icloud.com-1e1e2e?style=for-the-badge&logo=icloud&logoColor=f38ba8)](mailto:nasri_oussama@icloud.com)
[![Open to work](https://img.shields.io/badge/Open%20to%20work-NL%20%C2%B7%20FR%20%C2%B7%20DE%20%C2%B7%20Remote-1e1e2e?style=for-the-badge&logo=rocket&logoColor=a6e3a1)](#-lets-talk)

</div>

<br/>

> [!NOTE]
> **The 30-second version**
> - 🛰️ **Forward Deployed AI Engineer at MosoftyAI** (Tunis): I go on site, learn how the client works, and ship the AI system that fits.
> - 🏗️ **I design whole systems:** from a deterministic Rust engine to serverless AWS (Lambda, API Gateway WebSockets, DynamoDB, CloudFront, CDK) to GPU inference behind FastAPI.
> - 🤖 **Agent builder:** custom MCP servers, a framework-free Python agent, and agentic verification loops in production RAG.
> - 🌍 **Multilingual specialist:** retrieval and NLP that handle **Arabic (RTL)**, **French** and **English** natively.
> - 🎓 **NVIDIA DLI certified** in Transformer-based NLP and AI anomaly detection.
> - ✈️ **Looking for:** AI Engineer · Forward Deployed Engineer · RAG / LLM Infrastructure roles in the **Netherlands, France or Germany**, remote-first or with relocation.

<!--
  TIP: Numbers are what make recruiters stop scrolling. Wherever you can, add one real metric per client project, e.g.
  "cut review time from 2 days to 2 hours", "12,000 documents indexed", "used daily by 8 people".
-->

---

## 🛰️ Forward Deployed Engineering

I'm most useful in the room with the people who will use the system. I've spent a lot of my time at MosoftyAI on client sites, turning a business problem into an architecture, building on the client's own documents, and staying until it runs in production.

```mermaid
flowchart LR
    A["🤝 On-site discovery<br/>workflow, documents,<br/>what 'good' means"] --> B["🧪 Prototype on the<br/>client's real data"]
    B --> C["🔁 Iterate with<br/>the people who use it"]
    C --> D["🚀 Production deploy<br/>Docker · GPU · cloud"]
    D --> E["📈 Hand over<br/>and keep improving"]
    E -.-> C
```

### 🧭 What clients get from me

- **Translation both ways:** I turn a client's workflow into system requirements, and explain the trade-offs back in plain language.
- **Built on their data:** real documents in Arabic, French and English, with all the mess that comes with them.
- **One owner, end to end:** ingestion, retrieval, model serving, API, deployment and handover.
- **Production, not a demo:** Dockerized services, GPU serving, async pipelines, monitoring.

<!-- Add client engagements here when you have public ones: client type, problem, what you built, result. -->



---

## 🏗️ System Design Showcase

### 🃏 [La Grande](https://github.com/Oussama-nasri/LaGrande) · A full-stack game platform: Rust engine, AI opponents, serverless AWS

> A four-player card game I designed and built from scratch: a Rust rules engine compiled to WebAssembly, neural-network opponents trained on self-play, online rooms on serverless AWS, and six languages including right-to-left Arabic.

<p align="center">
  <a href="https://github.com/Oussama-nasri/LaGrande"><img src="https://raw.githubusercontent.com/Oussama-nasri/LaGrande/master/docs/media/la-grande.jpg" alt="La Grande in play" width="85%"/></a>
</p>

<div align="center">

![Rust](https://img.shields.io/badge/~9.4k%20lines-Rust-1e1e2e?style=flat-square&logo=rust&logoColor=f74c00)
![TypeScript](https://img.shields.io/badge/~12.7k%20lines-TypeScript-1e1e2e?style=flat-square&logo=typescript&logoColor=3178c6)
![Tests](https://img.shields.io/badge/tests-73%20passing-1e1e2e?style=flat-square&logoColor=a6e3a1)
![AI](https://img.shields.io/badge/AI%20move-1.4%20ms-1e1e2e?style=flat-square&logo=pytorch&logoColor=ee4c2c)
![Languages](https://img.shields.io/badge/languages-6%20incl.%20Arabic%20RTL-1e1e2e?style=flat-square)

</div>

**1. One engine, everywhere.** The rules are written once in Rust as a pure, deterministic engine (no I/O, no clock). The same code runs in the browser, on the server, in the simulator and in AI training.

```mermaid
flowchart TB
    core["<b>lagrande-core</b> · Rust<br/>32-bit card sets · legal moves · scoring<br/>player views with hidden cards removed · bots · AI encoding"]
    core -->|"WebAssembly, in a Web Worker"| web["<b>Web client</b><br/>PixiJS 8 · React · offline play"]
    core -->|native| srv["<b>Game server</b><br/>authoritative rooms"]
    core -->|native| sim["<b>Simulator</b><br/>benchmarks on every core"]
    core -->|native| gen["<b>Self-play generator</b><br/>ISMCTS tree search"]
    gen -->|"10,000 matches<br/>6.2M decisions"| py["<b>PyTorch</b><br/>policy + value network"]
    py -->|"656k weights, .lgw"| core
```

**2. Serverless production on AWS**, all defined as code with CDK and deployed from GitHub Actions.

```mermaid
flowchart LR
    U["Players' browsers"] -->|HTTPS| CF["CloudFront"]
    CF --> S3[("S3 · private<br/>game, WASM engine, model")]
    U <-->|WebSocket| AG["API Gateway<br/>WebSocket API"]
    AG -->|"$connect · messages"| L["Lambda<br/>Rust on arm64<br/>authoritative game server"]
    L -->|"conditional writes · TTL"| D[("DynamoDB<br/>single table:<br/>rooms + connections")]
    L -->|"batched replies"| AG
    L --> CW["CloudWatch alarms → SNS"]
    GH["GitHub Actions"] -.->|"OIDC role, no stored keys<br/>cdk deploy"| L
```

<details open>
<summary><b>🧠 Design decisions worth asking me about</b></summary>
<br/>

| Decision | Why |
| :--- | :--- |
| **Deterministic engine, stored as seed + moves** | A match is fully defined by its seed and action log. One mechanism gives persistence, replays, bug reports and training data. A stored room is a few kilobytes. |
| **Authoritative server that only sends player views** | The server checks every move and never sends another player's cards to a browser, so clients cannot cheat. |
| **Optimistic concurrency on DynamoDB** | Load, change, save only if the version is unchanged, otherwise retry. Two players acting at the same moment cannot overwrite each other. |
| **DynamoDB single-table design with TTL** | `ROOM#` and `CONN#` items in one table. Abandoned rooms and dead connections delete themselves. |
| **Serverless, pay-per-message** | Nothing runs while nobody plays. Sized at about $1 to $4 a month for 20 daily players and close to $0 when idle. arm64 Lambda is about 20% cheaper than x86. |
| **Pure room logic behind an async `Store` trait** | Room rules have no sockets, clock or database, so the same code runs on a local server with an in-memory store and on Lambda with DynamoDB. |
| **Model compiled into the binary** | The network is embedded with `include_bytes!` and run in plain Rust with no ML library. The same model works in Lambda, the simulator and the browser. |
| **Security by default** | GitHub deploys through a short-lived OIDC role (no AWS keys stored), the bucket is private behind CloudFront, and `$connect` checks the request origin. |

</details>

**3. AI that learned from search.** An Information-Set Monte Carlo Tree Search bot played 10,000 matches against itself. A PyTorch network learned to copy its moves. Against three rule-based bots the network wins **55%** of matches (25% is even), matching its teacher while moving **10× faster** (1.4 ms per move), fast enough to run offline in the browser.

`Rust` `WebAssembly` `TypeScript` `React` `PixiJS` `PyTorch` `AWS Lambda` `API Gateway` `DynamoDB` `CloudFront` `S3` `AWS CDK` `GitHub Actions`

---

### 🩺 [ClinicalTruth](https://github.com/Oussama-nasri/ClinicalTruth) · Multilingual medical claim verification

> Checks clinical claims against Arabic, French and English medical guidelines and returns an evidence-backed verdict with citations.

```mermaid
flowchart LR
    subgraph Ingest["Ingestion"]
        G1["Medical guidelines<br/>AR · FR · EN"] --> G2["Arabic RTL +<br/>presentation-form normalization"]
        G2 --> G3["Chunking"]
        G3 --> G4["BGE-M3 embeddings"]
    end
    G4 --> DB[("Qdrant + Elasticsearch")]
    subgraph Verify["Verification agent"]
        Q["Clinical claim"] --> R["Hybrid retrieval<br/>dense + BM25"]
        R --> N["NLI<br/>entailment / contradiction"]
        N --> S["Verdict with citations"]
        N -. "needs more evidence" .-> R
    end
    DB --> R
```

- **Hybrid retrieval:** dense search (Qdrant + BGE-M3) fused with BM25 sparse retrieval, so both semantic and exact-term matches are found.
- **Contradiction detection:** an NLI stage classifies each retrieved passage as supporting or contradicting the claim.
- **Agentic loop:** the agent queries, retrieves, verifies and synthesizes until it can cite its verdict.

`Python` `FastAPI` `Qdrant` `Elasticsearch` `BGE-M3` `HuggingFace Transformers` `Docker`

---

### 🎙️ [Voxtral Deployment](https://github.com/Oussama-nasri/voxtral-deployement) · Real-time speech-to-text on GPU

> Production-ready deployment of Mistral's **Voxtral Mini 4B Realtime** behind a WebSocket transcription API.

```mermaid
flowchart LR
    C["Client<br/>live audio"] <-->|WebSocket| GW["FastAPI gateway<br/>auth · rate limit · proxy"]
    GW <-->|WebSocket| V["vLLM<br/>Voxtral Mini 4B Realtime"]
    V --- GPU[("CUDA GPU")]
```

- **vLLM backend** serving Voxtral through an OpenAI-compatible endpoint, with Voxtral's WebSocket protocol handled end to end.
- **Low-latency streaming:** bidirectional audio over WebSockets with chunked transcription delivery.
- **GPU-ready container:** multi-stage CUDA build, VRAM limits tuned, clean Compose networking.
- **Gateway pattern:** auth, rate limiting and stream proxying in FastAPI, keeping inference separate from the public API.

`Python` `vLLM` `FastAPI` `WebSockets` `Docker` `CUDA` `Mistral Voxtral`

---

## 🤖 Agents & MCP

I build agents from the protocol up, so I know what the frameworks do for you and when to go without them.

```mermaid
flowchart LR
    U["User goal"] --> A
    subgraph A["ouss_agent · framework-free loop"]
        direction TB
        P["Reason about<br/>next step"] --> T["Dispatch tool call"]
        T --> O["Observe result"]
        O --> M["Manage context window"]
        M --> P
    end
    T <-->|MCP| S
    subgraph S["ouss_mcp · MCP server"]
        direction TB
        W["Web search"]
        R["Document retrieval"]
        D["Structured data"]
    end
    A --> F["Answer"]
```

<table>
<tr>
<td width="33%" valign="top">

### 🧰 [ouss_mcp](https://github.com/Oussama-nasri/ouss_mcp)
Custom MCP servers exposing web search, document retrieval and structured data access to any MCP-compatible agent.

`Python` `MCP SDK` `FastAPI`

</td>
<td width="33%" valign="top">

### 🧠 [ouss_agent](https://github.com/Oussama-nasri/ouss_agent)
A pure-Python agent with its own tool-dispatch loop, multi-step reasoning and context-window management. Tools are injected through Python `Protocol` classes, so the agent degrades gracefully when one is unavailable.

`Python` `Docker`

</td>
<td width="33%" valign="top">

### 📈 [investrog](https://github.com/Oussama-nasri/investrog)
An investment research agent that picks retrieval, analysis or summarization tools per query, combining live web data, financial APIs and vector-indexed earnings reports, prioritized by the user's portfolio.

`Python` `LangChain` `Qdrant`

</td>
</tr>
</table>

**Agent patterns I've shipped:** tool-calling agents · MCP servers · verification loops over retrieved evidence (ClinicalTruth) · corrective RAG · graceful degradation through dependency injection.

---

## 📂 More Projects

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ [OSS Compatibility Knowledge Graph](https://github.com/Oussama-nasri/oss-versionning-knowledge-graph)
**Detecting breaking changes automatically**

A Neo4j ontology of packages, versions, APIs and typed compatibility edges. spaCy + custom NER extract dependencies and API signatures from code and changelogs. Package names are resolved with rapidfuzz plus embeddings, and a FastAPI interface walks compatibility paths.

`Python` `Neo4j` `spaCy` `rapidfuzz` `sentence-transformers` `FastAPI`

</td>
<td width="50%" valign="top">

### 🏭 [IntelliScrape](https://github.com/Oussama-nasri/IntelliScrape)
**B2B industrial intelligence platform**

- **Multi-engine scraping:** Playwright for JS-heavy sites, Selenium for legacy ones, with automatic fallback.
- **Structured enrichment:** companies, products and contacts indexed in Elasticsearch.
- **Async job pipeline:** FastAPI + Celery + Redis with live job status.
- **LinkedIn data collection:** automated profile scraping with rate-limit management and proxy rotation.

`Python` `Playwright` `Selenium` `Elasticsearch` `Celery` `Redis`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔬 science-rag 🔒
Corrective RAG over scientific literature: retrieval that checks its own results and re-queries when the evidence is weak.

</td>
<td width="50%" valign="top">

### 📊 Obscura 🔒
Socio-economic data aggregation and financial report monitoring with an Elasticsearch analytics backend.

</td>
</tr>
</table>

---

## 🧩 System Design Toolkit

| Pattern | Where I've used it |
| :--- | :--- |
| **Serverless, event-driven backends** | La Grande: API Gateway WebSockets → Lambda → DynamoDB, all in AWS CDK |
| **Authoritative real-time servers over WebSockets** | La Grande game rooms · Voxtral streaming transcription |
| **Concurrency control** | Optimistic writes with DynamoDB conditional updates and versioning |
| **Inference gateways** | FastAPI with auth, rate limits and streaming in front of vLLM on GPU |
| **Hybrid retrieval** | Dense (Qdrant + BGE-M3) + sparse (BM25 / Elasticsearch), re-ranking, NLI verification |
| **Async job pipelines** | Celery + Redis queues with live status for long-running scraping jobs |
| **Knowledge graphs** | Neo4j ontologies built from NLP extraction |
| **Write once, run everywhere** | One Rust core compiled to native and WebAssembly; one model file for server, simulator and browser |
| **Infrastructure as code & CI/CD** | AWS CDK stacks per stage, GitHub Actions with OIDC, CloudWatch alarms and AWS Budgets |
| **Model training to deployment** | Self-play data → PyTorch → custom weight format → inference in Rust |

---

## 🛠️ Tech Stack

<div align="center">

**Languages, backend & infrastructure**

<img src="https://skillicons.dev/icons?i=python,rust,ts,pytorch,fastapi,flask,react,docker,kubernetes,aws,githubactions,redis,elasticsearch,mongodb,postgres,mysql,selenium,linux,git&perline=10" alt="Tech stack icons"/>

<br/><br/>

**AI, LLM & retrieval**

![HuggingFace](https://img.shields.io/badge/HuggingFace-1e1e2e?style=for-the-badge&logo=huggingface&logoColor=ffb454)
![Transformers](https://img.shields.io/badge/Transformers-1e1e2e?style=for-the-badge&logo=huggingface&logoColor=ffffff)
![vLLM](https://img.shields.io/badge/vLLM-1e1e2e?style=for-the-badge&logo=lightning&logoColor=89b4fa)
![LangChain](https://img.shields.io/badge/LangChain-1e1e2e?style=for-the-badge&logo=langchain&logoColor=a6e3a1)
![LangGraph](https://img.shields.io/badge/LangGraph-1e1e2e?style=for-the-badge&logo=langchain&logoColor=94e2d5)
![MCP](https://img.shields.io/badge/MCP-1e1e2e?style=for-the-badge&logo=anthropic&logoColor=f5c2e7)
![Qdrant](https://img.shields.io/badge/Qdrant-1e1e2e?style=for-the-badge&logo=qdrant&logoColor=DC244C)
![BGE--M3](https://img.shields.io/badge/BGE--M3-1e1e2e?style=for-the-badge&logo=huggingface&logoColor=f9e2af)
![Neo4j](https://img.shields.io/badge/Neo4j-1e1e2e?style=for-the-badge&logo=neo4j&logoColor=4581c3)
![spaCy](https://img.shields.io/badge/spaCy-1e1e2e?style=for-the-badge&logo=spacy&logoColor=09a3d5)

**Cloud & delivery**

![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-1e1e2e?style=for-the-badge&logo=awslambda&logoColor=FF9900)
![DynamoDB](https://img.shields.io/badge/DynamoDB-1e1e2e?style=for-the-badge&logo=amazondynamodb&logoColor=4053D6)
![API Gateway](https://img.shields.io/badge/API%20Gateway-1e1e2e?style=for-the-badge&logo=amazonapigateway&logoColor=FF4F8B)
![CloudFront](https://img.shields.io/badge/CloudFront%20%2B%20S3-1e1e2e?style=for-the-badge&logo=amazons3&logoColor=569A31)
![AWS CDK](https://img.shields.io/badge/AWS%20CDK-1e1e2e?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)
![WebAssembly](https://img.shields.io/badge/WebAssembly-1e1e2e?style=for-the-badge&logo=webassembly&logoColor=654ff0)
![Celery](https://img.shields.io/badge/Celery-1e1e2e?style=for-the-badge&logo=celery&logoColor=a6e3a1)

</div>

---

## 🏆 Certifications

<a href="https://learn.nvidia.com/certificates?id=3e49f5cad9bd48319d8ae2026cd08a6f"><img src="https://img.shields.io/badge/NVIDIA%20DLI-Building%20Transformer--Based%20NLP%20Applications-1e1e2e?style=for-the-badge&logo=nvidia&logoColor=76B900" alt="NVIDIA DLI: Transformer-Based NLP"/></a>
<a href="https://learn.nvidia.com/certificates?id=78152031ea334906a3fd02a3641ef5e0"><img src="https://img.shields.io/badge/NVIDIA%20DLI-Applications%20of%20AI%20for%20Anomaly%20Detection-1e1e2e?style=for-the-badge&logo=nvidia&logoColor=76B900" alt="NVIDIA DLI: AI for Anomaly Detection"/></a>

---

## 🧭 How I Build

| | Principle | In practice |
| :---: | :--- | :--- |
| 🤝 | **Start with the user** | I learn the client's workflow before choosing a model, and measure success the way they do. |
| 🧱 | **Design before code** | Clear boundaries (pure logic, thin I/O), deterministic cores, and infrastructure as code. |
| 🧠 | **Retrieval first** | Answers are grounded in retrieved sources and cited. Hybrid search and re-ranking before generation. |
| 🌍 | **Multilingual by design** | Arabic, French and English shape chunking, embeddings and UI from day one, RTL included. |
| 🐳 | **Ship it** | Containers, GPU passthrough, CI/CD and alarms. A system isn't done until it runs in production. |

---

## 📊 GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Oussama-nasri&show_icons=true&count_private=true&include_all_commits=true&hide_border=true&bg_color=0d1117&title_color=89b4fa&icon_color=a6e3a1&text_color=cdd6f4" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Oussama-nasri&layout=compact&hide_border=true&bg_color=0d1117&title_color=89b4fa&text_color=cdd6f4" alt="Top languages"/>

</div>

---

<div align="center">

## 🤝 Let's Talk

I'm actively looking for **AI Engineer**, **Forward Deployed Engineer**, **RAG Systems** and **LLM Infrastructure** roles in **🇳🇱 the Netherlands, 🇫🇷 France and 🇩🇪 Germany**, remote-first or with employer-sponsored relocation.

If your team puts AI in front of real clients, especially across languages, I'd like to hear about it.

[![Email me](https://img.shields.io/badge/Email%20me-nasri__oussama%40icloud.com-1e1e2e?style=for-the-badge&logo=icloud&logoColor=f38ba8)](mailto:nasri_oussama@icloud.com)
[![Connect on LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-1e1e2e?style=for-the-badge&logo=linkedin&logoColor=89b4fa)](https://linkedin.com/in/oussamanasri)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0d1117,0d2137,0a3d62,1a5276&height=110&section=footer" width="100%"/>

</div>
