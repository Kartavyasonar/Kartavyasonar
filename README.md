<img src="assets/header.svg" width="100%" alt="Kartavya Sonar | Backend and platform engineer">

[Portfolio](https://kartavyasonar.github.io/) · [LinkedIn](https://linkedin.com/in/kartavya-sonar23) · [Email](mailto:sonarkartavya@gmail.com) · [Repositories](https://github.com/Kartavyasonar?tab=repositories) · [Contribution history](https://github.com/Kartavyasonar?tab=overview)

I build Go and Python infrastructure for AI agents. My current work focuses on two questions. **What changes when an agent gets new permissions? What happens if a tool succeeds but its response never arrives?**

I teach software engineering and agentic AI at Sai University and hold an MSc in Advanced Computer Science from the University of Leeds.

**Merged upstream** · [Kubernetes #138993](https://github.com/kubernetes/kubernetes/pull/138993) · [gRPC-Go #9419](https://github.com/grpc/grpc-go/pull/9419)

## [LangCordon](https://github.com/Kartavyasonar/langcordon) · Agent release checks

If a workflow pauses for approval and a new release expands its permissions, should that approval still count? I built a Python release checker and an independent Go runtime to detect permission changes, invalidate stale approvals and plan how suspended LangGraph workflows can resume.

<img src="assets/langcordon.svg" width="100%" alt="Agent update (Policy changes) → Python CLI (Check approvals) → Go runtime (Enforce policy)">

- **34 release scenarios** · The checker blocked all 26 unsafe changes and accepted all 8 safe changes.
- **4,096 bounded policy comparisons** · I tested how the checker handled changes in permissions.
- **2,080 synthetic trials across the runtime comparison** · LangCordon recorded zero forbidden commits and zero duplicate commits. Durable middleware matched that safety result and ran faster, with a median of 13.39 ms versus 37.98 ms for LangCordon.

## EffectContinuum · Research in progress

A tool writes a record and then the network drops. Retrying could create a duplicate. I’m building a local prototype that injects failures at repeatable points and independently checks what changed in the external system. I’m also studying what happens when the tool version changes before recovery.

<img src="assets/effect.svg" width="100%" alt="Tool action (External write) → Lost response (Outcome unclear) → Verification (Check effect)">

## [InvokeCordon](https://github.com/Kartavyasonar/InvokeCordon) · MCP security gateway

What happens when a tool description contains instructions that try to hijack an agent? InvokeCordon scans MCP tool inventories for suspicious descriptions and checks JSON-RPC calls against YAML policies before forwarding them.

<img src="assets/invoke.svg" width="100%" alt="An agent calls InvokeCordon. Policies control which requests reach the MCP server. Tool scanning, secret redaction and audit logs support the gateway.">

- **Tool scanning** scores inventories from 0 to 100 and flags risks such as tool poisoning and excessive permissions.
- **Runtime policies** allow, deny or monitor `tools/call` requests. Checks cover path traversal, shell injection and cloud metadata access.
- **Audit logging** redacts nested secrets and records SHA-256 digests in place of raw payloads. Prometheus metrics are available at `/metrics`.

**Local k6 benchmark** · 392 requests/s · 790 µs mean latency · 2.26 ms p95. I instrumented the gateway with OpenTelemetry and Prometheus.

## Kubernetes and gRPC-Go

**[Kubernetes #138993](https://github.com/kubernetes/kubernetes/pull/138993) · Merged**  
I added `make test-userns` and `TestProxyRulesInUserNS` to exercise real Linux nftables rules without requiring root on the host. During review, I moved namespace creation from a Go helper to a Makefile target using `unshare`. The change passed 15 CI checks.

<img src="assets/kubernetes.svg" width="100%" alt="make test-userns uses unshare to test kube-proxy with Linux nftables in isolated namespaces.">

**[gRPC-Go #9419](https://github.com/grpc/grpc-go/pull/9419) · Merged**  
I made the round-robin balancer respect log verbosity when reporting resolver updates, errors and shutdown. The change passed 21 CI checks and received two reviewer approvals.

**[Kubernetes Test Infra #37058](https://github.com/kubernetes/test-infra/pull/37058) · Proposed**  
I proposed an optional Prow job with build tags and a dedicated TestGrid configuration for namespace-isolated tests.

[Kubernetes #139170](https://github.com/kubernetes/kubernetes/issues/139170) · Documented how `ConfigMap.BinaryData` propagates and checked the behaviour with API reviewers.

## [PulseAPI](https://github.com/Kartavyasonar/PulseAPI)

I used Redis Lua scripts to make token bucket updates atomic across gateway instances. The gateway also supports sliding windows and shared circuit breaker state with round-robin upstream failover. Kafka keeps logging off the request path while PostgreSQL handles batched writes.

<img src="assets/pulse.svg" width="100%" alt="k6 drives Node.js. Redis maintains limits, Prometheus tracks latency and event loop health, and Kafka feeds PostgreSQL.">

**Local load test** · 200 virtual users · 207 requests/s · 881 ms p99 latency · 0.0% errors · 500 Kafka records/s

## [GhostMind](https://github.com/Kartavyasonar/GhostMind)

When retrieval fails, GhostMind saves the episode and uses temporal difference learning to adjust future searches. The model weights stay fixed. I built the retrieval layer with FAISS, NetworkX and GraphRAG. An ε-greedy policy explores four retrieval strategies.

<img src="assets/ghost.svg" width="100%" alt="FastAPI passes a query to retrieval. Failed responses feed episodic memory and TD learning to update the next search.">

Across 57 preliminary sessions, response confidence rose from about **60% to 83%** and the hallucination rate fell from about **40% to 17%**.

## [Multi-agent code review](https://github.com/Kartavyasonar/AI-CODE-REVIEW)

Python’s AST splits code into functions and Radon measures complexity. LangGraph coordinates four reviewers that check for bugs, security issues, performance problems and code quality. Server-sent events stream progress during the review.

<img src="assets/review.svg" width="100%" alt="LangGraph distributes Python functions across four reviewers and collects their findings.">

**Stack** · Python · LangGraph · ChromaDB · AST · Radon · SSE

## [Serverless performance](https://github.com/Kartavyasonar/faas-benchmark)

I used JMeter to compare Azure Functions with OpenFaaS running on K3s. I measured cold starts, throughput, concurrent execution and error rates to see how predictably each platform scaled.

<img src="assets/faas.svg" width="100%" alt="JMeter sends load to Azure Functions and OpenFaaS on K3s for comparison.">

## [NetPulse](https://github.com/Kartavyasonar/NetPulse) · Distributed monitoring

I deployed probes in Mumbai and Frankfurt on Oracle Cloud. Comparing observations from both regions helps distinguish a local connectivity issue from a wider outage. Python asyncio handles concurrent ICMP probes and PostgreSQL stores the measurements.

<img src="assets/netpulse.svg" width="100%" alt="ICMP probes (Two regions) → FastAPI (Collect metrics) → Alerts (Compare regions)">

## [Digital discourse research](https://github.com/Kartavyasonar/MSc_Project_Digital_Discourse) · University of Leeds

I analysed 1,098 Reddit posts from 17 communities on the university’s HPC infrastructure. BERTopic identified 10 themes in discussions of UK digital immigration services, with an NPMI coherence score of 0.55.

<img src="assets/leeds.svg" width="100%" alt="Reddit corpus (1,098 posts) → BERTopic (10 themes) → Emotion models (Compare outputs)">

I compared GoEmotions and DistilRoBERTa. In a separate SimHash experiment, the silhouette score rose by 0.03 while NPMI fell by 0.04. The clusters became more distinct, but their topics were harder to interpret.

**First-author preprint** · *Mapping Public Emotion in Digital Governance* · Zenodo, April 2026

## More projects

<details>
<summary><b>Nyaya AI</b></summary>

A multilingual legal rights assistant that combines keyword and vector retrieval with WhatsApp access and document generation.

<img src="assets/nyaya-ai.svg" width="100%" alt="WhatsApp (User question) → Hybrid search (BM25 + FAISS) → Legal guidance (Document draft)">

[View Nyaya AI on GitHub](https://github.com/Kartavyasonar/nyaya-ai)

</details>

<details>
<summary><b>WanderPlan</b></summary>

A travel planner with interactive maps, calendar export, voice narration and cost estimates for more than 40 countries.

<img src="assets/WanderPlan.svg" width="100%" alt="Trip request (React PWA) → Itinerary (Llama 3.3 70B) → Trip plan (Maps + calendar)">

[View WanderPlan on GitHub](https://github.com/Kartavyasonar/WanderPlan)

</details>

<details>
<summary><b>FinFlow</b></summary>

A personal finance tracker with budget progress indicators, JWT authentication and a four-table SQLite schema.

<img src="assets/finflow.svg" width="100%" alt="React (Budget entries) → Express API (JWT auth) → SQLite (Budget records)">

[View FinFlow on GitHub](https://github.com/Kartavyasonar/finflow)

</details>

<details>
<summary><b>Ecommerce web app</b></summary>

A Next.js storefront with a shopping cart, PayPal checkout, order history and an admin dashboard.

<img src="assets/Ecommerce_Web_App.svg" width="100%" alt="Storefront (Next.js) → Cart (Node.js) → Checkout (PayPal)">

[View Ecommerce web app on GitHub](https://github.com/Kartavyasonar/Ecommerce_Web_App)

</details>

<details>
<summary><b>Emotion recognition chatbot</b></summary>

A conversational prototype combining webcam-based facial analysis, speech recognition and TF-IDF topic extraction.

<img src="assets/EmotionReccognitionAIchatbot.svg" width="100%" alt="User input (Webcam + voice) → Analysis (OpenCV + TF-IDF) → Chatbot (Response)">

[View Emotion recognition chatbot on GitHub](https://github.com/Kartavyasonar/EmotionReccognitionAIchatbot)

</details>

## Tools I use

- **Languages** · Go, Python, TypeScript, SQL, Bash, C++
- **Services** · FastAPI, Node.js, gRPC, REST, JSON-RPC, WebSockets
- **Infrastructure** · Kubernetes, Docker, Linux, Helm, GitHub Actions, nginx
- **Data** · PostgreSQL, Redis, Kafka, MongoDB, SQLite
- **Observability** · Prometheus, Grafana, OpenTelemetry, k6
- **AI and retrieval** · LangGraph, FAISS, ChromaDB, Hugging Face, NetworkX, GraphRAG

I’ve solved **600+ LeetCode problems**, with a focus on graphs, trees and concurrency.

---

[GitHub](https://github.com/Kartavyasonar) · [Portfolio](https://kartavyasonar.github.io/) · [LinkedIn](https://linkedin.com/in/kartavya-sonar23) · [sonarkartavya@gmail.com](mailto:sonarkartavya@gmail.com)
