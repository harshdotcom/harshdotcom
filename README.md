<h1><img src="assets/hero.svg" width="100%" alt="Harsh Jha, Lead AI Engineer at Formee Holdings. The model is one box. I build the rest. Diagram: a request passes through guardrails and a LiteLLM gateway, goes to an on-prem Qwen2.5-3B model or to frontier models, and streams back to the user."></h1>

I lead a team of seven at Formee Holdings in Bengaluru. We build what sits between a user and a language model: the gateway, the guardrails, the retrieval, the agents and the evals. Before that I wrote Go and Python backends, so I treat a model like any other dependency that can be slow, wrong or down.

**[Portfolio](https://harshdotcom.github.io/AI-Systems/harsh-jha.html)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/harshjha-iiti/)** &nbsp;·&nbsp; **[Email](mailto:harshj92002@gmail.com)** &nbsp;·&nbsp; **[X](https://x.com/jhaharsh03)** &nbsp;·&nbsp; **[Hashnode](https://hashnode.com/@harshdotcom)** &nbsp;·&nbsp; **[LeetCode](https://leetcode.com/u/harshdotcom/)**

## In production

**Formee Holdings, Lead AI Engineer.** Aug 2026 to now

- **35% off the LLM API bill, at 99.9% availability.** One LiteLLM gateway in front of every model, with semantic caching, routing, fallbacks and rate limits.
- **45% of high-volume traffic moved off frontier APIs.** Qwen2.5-3B on our own vLLM server handles classification, extraction and routing, with P95 under 250 ms.
- **95%+ of jailbreak payloads blocked, for under 40 ms.** A security layer built on the OWASP Top 10 for LLMs that contains prompt injection and redacts PII. I am also on the red team, which runs 200+ adversarial test suites against it.
- **150K+ records a day, over a 6M+ dataset.** Kafka enrichment and buying-signal extraction behind a lead generation CRM for Australian enterprise users. I also architected their content generation platform.
- **First token in under 600 ms.** An in-house chat application with multi-agent orchestration, MCP tools and RBAC. Delivery in progress.

**SimplyPhi, Software Development Engineer 2, Backend and AI.** Feb 2024 to Jul 2026

Go and Python microservices handling **250K+** requests a day at **99.9%** uptime. LangGraph and RAG workflows that cut manual document processing time by **60%**. Index, query-plan and Redis work that took **40%** off P95 database latency.

## Things I made so you can learn this too

Eight courses and a library. All free, all in the browser, no sign-up. Click any picture to start.

<table>
<tr>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/around-the-model/"><img src="assets/shots/around.webp" width="100%" alt="Around the Model home page"></a><br><b>Around the Model</b> · <a href="https://github.com/harshdotcom/around-the-model">code</a><br>Agents, harnesses, sandboxes, deployment and sovereign AI. 162 lessons.</td>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/open-the-weights/"><img src="assets/shots/weights.webp" width="100%" alt="Open the Weights home page"></a><br><b>Open the Weights</b> · <a href="https://github.com/harshdotcom/open-the-weights">code</a><br>How LLMs work inside. Comes with Minnow, a 217,664-weight model that runs in the page. 131 lessons.</td>
</tr>
<tr>
<td valign="top"><a href="https://harshdotcom.github.io/go-to-the-root/index.html"><img src="assets/shots/root.webp" width="100%" alt="Go to the Root home page"></a><br><b>Go to the Root</b> · <a href="https://github.com/harshdotcom/go-to-the-root">code</a><br>Go and backend engineering, drawn as one tree with ten branches.</td>
<td valign="top"><a href="https://harshdotcom.github.io/learn-rust/"><img src="assets/shots/rust.webp" width="100%" alt="Rust from First Principles home page"></a><br><b>Rust from First Principles</b> · <a href="https://github.com/harshdotcom/learn-rust">code</a><br>See what memory is doing, break it on purpose, read the real error. 62 lessons.</td>
</tr>
<tr>
<td valign="top"><a href="https://harshdotcom.github.io/defenders-notebook/"><img src="assets/shots/defender.webp" width="100%" alt="The Defender's Notebook home page"></a><br><b>The Defender's Notebook</b> · <a href="https://github.com/harshdotcom/defenders-notebook">code</a><br>Cyber security, cryptography and AI security, taught from the defending side. 105 lessons.</td>
<td valign="top"><a href="https://harshdotcom.github.io/stick-with-python/"><img src="assets/shots/python.webp" width="100%" alt="Stick with Python home page"></a><br><b>Stick with Python</b> · <a href="https://github.com/harshdotcom/stick-with-python">code</a><br>First line to FastAPI, acted out by five stick figures. 140 lessons.</td>
</tr>
<tr>
<td valign="top"><a href="https://harshdotcom.github.io/master-your-soft-skills/"><img src="assets/shots/soft.webp" width="100%" alt="Master Your Soft Skills home page"></a><br><b>Master Your Soft Skills</b> · <a href="https://github.com/harshdotcom/master-your-soft-skills">code</a><br>The part engineers skip. Every famous claim checked against its source. 100 lessons.</td>
<td valign="top"><a href="https://harshdotcom.github.io/think-in-boxes/"><img src="assets/shots/boxes.webp" width="100%" alt="Think in Boxes home page"></a><br><b>Think in Boxes</b> · <a href="https://github.com/harshdotcom/think-in-boxes">code</a><br>System design, high level, low level and AI, told by a lunch-box company that grows from one kitchen to ten cities. 186 lessons.</td>
</tr>
<tr>
<td valign="top"><a href="https://harshdotcom.github.io/AI-Systems/"><img src="assets/shots/library.webp" width="100%" alt="The Central Library home page"></a></td>
<td valign="middle"><b>The Central Library</b> · <a href="https://github.com/harshdotcom/AI-Systems">code</a><br>Twenty books and 3,500 chapters for people who build systems.</td>
</tr>
</table>

## Things I made to use

<table>
<tr>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/munshi/"><img src="assets/shots/munshi.webp" width="100%" alt="Munshi home page"></a><br><b>Munshi</b> · Rust · <a href="https://github.com/harshdotcom/munshi">code</a><br>A stock agent for Zerodha Kite that asks before it acts. Practice mode only: it has no code that can place a real order.</td>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/SunoSaathi/"><img src="assets/shots/suno.webp" width="100%" alt="SunoSaathi home page"></a><br><b>SunoSaathi</b> · React, Node · <a href="https://github.com/harshdotcom/SunoSaathi">code</a><br>Helps counter staff talk with Deaf and hard-of-hearing customers. Checks that no dose, date or amount changes on the way.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/naukriAuto.Ai/"><img src="assets/shots/naukri.webp" width="100%" alt="NaukriAuto.AI home page"></a><br><b>NaukriAuto.AI</b> · Python · <a href="https://github.com/harshdotcom/naukriAuto.Ai">code</a><br>Applies to jobs on four boards and answers recruiter questions from your resume, on your own computer.</td>
<td width="50%" valign="top"><a href="https://harshdotcom.github.io/pyq-forge/"><img src="assets/shots/pyq.webp" width="100%" alt="pyq-forge home page"></a><br><b>pyq-forge</b> · Python, OpenCV · <a href="https://github.com/harshdotcom/pyq-forge">code</a><br>Turns old exam PDFs into clean question banks, with the diagrams cut out and the solutions linked.</td>
</tr>
</table>

**On the bench**

- [**PQC Crosscheck**](https://github.com/harshdotcom/pqc-crosscheck) (Java, Go): a migration to post-quantum cryptography can pass its own tests and still be wrong. This checks it against an independent implementation. Early stage.
- **VitaTrack.ai** (Go, Bedrock, Textract, Angular): medical reports in, a health timeline out, in under 3 seconds per document. [Mobile app](https://github.com/harshdotcom/vitatrack-mobile)
- [**LetAITalk**](https://github.com/harshdotcom/LetAITalk) (Go, WebSockets): an assistant designed to answer your phone, filter the spam and tell you what the caller wanted. Architecture is public.
- [**Local RAG Engine**](https://github.com/harshdotcom/local-rag-engine) (FastAPI, ChromaDB, Ollama): ask questions of your documents, with sources, and no API key.
- [**Pi & Pixel**](https://harshdotcom.github.io/PiAndPixel/) (Python, Manim): write an animated explainer as code, export it in every format. In development. [Code](https://github.com/harshdotcom/PiAndPixel)
- [**Applyfox**](https://harshdotcom.github.io/Applyfox/) (Python): finds company job boards and checks each one against the official careers API. [Code](https://github.com/harshdotcom/Applyfox)
- [**AI Periodic Table**](https://harshdotcom.github.io/ai-periodic-table/) (Angular): the building blocks of AI systems, and recipes that combine them. [Code](https://github.com/harshdotcom/ai-periodic-table)

## Merged into Zerodha's kite-cli

A stop-loss market order has no limit price, so the CLI showed `0.00` until it filled. In a trading tool, that reads as a real number. The fix was one line of Rust, plus a test so it stays fixed:

```diff
- } else if s(row, "order_type") == "MARKET" {
+ } else if matches!(s(row, "order_type"), "MARKET" | "SL-M") {
      "MKT".into()
```

That is [#150](https://github.com/zerodha/kite-cli/pull/150). [#148](https://github.com/zerodha/kite-cli/pull/148) and [#164](https://github.com/zerodha/kite-cli/pull/164) stopped currency prices from being rounded to two decimals, first in the CLI and then in the full-screen terminal app.

## What I reach for

| When I need to | I use |
| :-- | :-- |
| Orchestrate agents | LangGraph, LangChain, MCP, tool calling, structured outputs |
| Ground answers | RAG, hybrid and vector search, embeddings, context engineering |
| Serve models | vLLM, LiteLLM, AWS Bedrock, semantic caching |
| Know if it works | RAGAS, Langfuse, OpenTelemetry, Prometheus, Grafana |
| Keep it safe | Red teaming, OWASP Top 10 for LLMs, PII redaction, JWT, RBAC |
| Write the service | Go (Gin, Fiber), Python (FastAPI), TypeScript (Node.js), Rust, gRPC, Kafka |
| Store the data | PostgreSQL, Redis, MongoDB, MySQL, SQL Server |
| Ship it | Docker, Kubernetes, GitHub Actions, AWS, Azure, OCI |

## Also

B.Tech. in Civil Engineering, IIT Indore, 2020 to 2024. LeetCode contest rating 1663, [top 6% globally](https://leetcode.com/u/harshdotcom/).

Certified in [Generative AI for Security](https://coursera.org/verify/Q66KDUVKBIXI) (Edureka), [Agent Skills](https://verify.skilljar.com/c/gbzedjz5dcde) (Anthropic), [LangChain](https://academy.langchain.com/certificates/svjvl9l9fa) (LangChain Academy) and [OCI 2025](https://www.linkedin.com/in/harshjha-iiti/overlay/certifications/1170933565/multiple-media-viewer/?profileId=ACoAADN4Q84BhQseKYmEwHkPK7yzh0e_9nVq1kY) (Oracle).

If you are putting an LLM in front of real users, [write to me](mailto:harshj92002@gmail.com).
