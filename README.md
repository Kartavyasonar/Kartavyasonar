<p align="center"><img src="assets/header.svg" width="100%" alt="Kartavya Sonar · Backend and platform engineer · Kubernetes and gRPC-Go contributor"></p>

<p align="center"><a href="https://kartavyasonar.github.io/"><img src="assets/nav0.svg" width="19%" alt="Portfolio"></a> <a href="https://linkedin.com/in/kartavya-sonar23"><img src="assets/nav1.svg" width="19%" alt="LinkedIn"></a> <a href="mailto:sonarkartavya@gmail.com"><img src="assets/nav2.svg" width="19%" alt="Email"></a> <a href="https://github.com/Kartavyasonar?tab=repositories"><img src="assets/nav3.svg" width="19%" alt="Repos"></a> <a href="https://github.com/Kartavyasonar?tab=overview"><img src="assets/nav4.svg" width="19%" alt="Activity"></a></p>

<p align="center"><img src="assets/upstream.svg" width="100%" alt="Open source · UPSTREAM CONTRIBUTIONS"></p>

<p align="center"><a href="https://github.com/kubernetes/kubernetes/pull/138993"><img src="assets/k8s.svg" width="49%" alt="Kubernetes · MERGED   /   #138993 · Rootless kube-proxy tests · 15 CI checks passed"></a> <a href="https://github.com/grpc/grpc-go/pull/9419"><img src="assets/grpc.svg" width="49%" alt="gRPC-Go · MERGED   /   #9419 · Round-robin balancer logging · 21 CI checks passed · 2 approvals"></a></p>

<details>
<summary><b>Inside the merged PRs, Prow proposal and ConfigMap issue</b></summary>

**[Kubernetes #138993](https://github.com/kubernetes/kubernetes/pull/138993) · Merged**  
I added `make test-userns` and `TestProxyRulesInUserNS` to exercise real Linux nftables rules without requiring root on the host. During review, I moved namespace creation from a Go helper to a Makefile target using `unshare`. The change passed 15 CI checks.

<img src="assets/kubernetes.svg" width="100%" alt="make test-userns uses unshare to test kube-proxy with Linux nftables in isolated namespaces.">

**[gRPC-Go #9419](https://github.com/grpc/grpc-go/pull/9419) · Merged**  
I made the round-robin balancer respect log verbosity when reporting resolver updates, errors and shutdown. The change passed 21 CI checks and received two reviewer approvals.

**[Kubernetes Test Infra #37058](https://github.com/kubernetes/test-infra/pull/37058) · Proposed**  
I proposed an optional Prow job with build tags and a dedicated TestGrid configuration for namespace-isolated tests.

[Kubernetes #139170](https://github.com/kubernetes/kubernetes/issues/139170) · Documented how `ConfigMap.BinaryData` propagates and checked the behaviour with API reviewers.

</details>

<p align="center"><img src="assets/work.svg" width="100%" alt="Selected projects · SYSTEMS  +  BENCHMARKS"></p>

<p align="center"><a href="https://github.com/Kartavyasonar/langcordon"><img src="assets/feature.svg" width="100%" alt="LangCordon · 26 unsafe releases blocked, 8 safe releases accepted"></a></p>

<p align="center"><img src="assets/langcordon.svg" width="100%" alt="LangCordon · Agent release checks and Go policy enforcement"></p>

Across a comparison of **2,080 synthetic trials**, LangCordon recorded **zero forbidden or duplicate commits**. Durable middleware matched that result with lower median latency.

<details>
<summary><b>Release checks, 4,096 policy comparisons and latency results</b></summary>

If a workflow pauses for approval and a new release expands its permissions, should that approval still count? I built a Python release checker and an independent Go runtime to detect permission changes, invalidate stale approvals and plan how suspended LangGraph workflows can resume.



- **34 release scenarios** · The checker blocked all 26 unsafe changes and accepted all 8 safe changes.
- **4,096 bounded policy comparisons** · I tested how the checker handled changes in permissions.
- **2,080 synthetic trials across the runtime comparison** · LangCordon recorded zero forbidden commits and zero duplicate commits. Durable middleware matched that safety result and ran faster, with a median of 13.39 ms versus 37.98 ms for LangCordon.

</details>

<p align="center"><a href="https://github.com/Kartavyasonar/InvokeCordon"><img src="assets/work3.svg" width="49%" alt="InvokeCordon · GO   /   JSON-RPC · MCP security gateway · 392 req/s · 2.26 ms p95"></a> <a href="https://github.com/Kartavyasonar/PulseAPI"><img src="assets/work5.svg" width="49%" alt="PulseAPI · REDIS   /   KAFKA · Distributed API gateway · 207 req/s · 200 virtual users"></a></p>

<details>
<summary><b>Architecture and results · InvokeCordon &amp; PulseAPI</b></summary>

### [InvokeCordon](https://github.com/Kartavyasonar/InvokeCordon) · MCP security gateway

What happens when a tool description contains instructions that try to hijack an agent? InvokeCordon scans MCP tool inventories for suspicious descriptions and checks JSON-RPC calls against YAML policies before forwarding them.

<img src="assets/invoke.svg" width="100%" alt="An agent calls InvokeCordon. Policies control which requests reach the MCP server. Tool scanning, secret redaction and audit logs support the gateway.">

- **Tool scanning** scores inventories from 0 to 100 and flags risks such as tool poisoning and excessive permissions.
- **Runtime policies** allow, deny or monitor `tools/call` requests. Checks cover path traversal, shell injection and cloud metadata access.
- **Audit logging** redacts nested secrets and records SHA-256 digests in place of raw payloads. Prometheus metrics are available at `/metrics`.

**Local k6 benchmark** · 392 requests/s · 790 µs mean latency · 2.26 ms p95. I instrumented the gateway with OpenTelemetry and Prometheus.

### [PulseAPI](https://github.com/Kartavyasonar/PulseAPI)

I used Redis Lua scripts to make token bucket updates atomic across gateway instances. The gateway also supports sliding windows and shared circuit breaker state with round-robin upstream failover. Kafka keeps logging off the request path while PostgreSQL handles batched writes.

<img src="assets/pulse.svg" width="100%" alt="k6 drives Node.js. Redis maintains limits, Prometheus tracks latency and event loop health, and Kafka feeds PostgreSQL.">

**Local load test** · 200 virtual users · 207 requests/s · 881 ms p99 latency · 0.0% errors · 500 Kafka records/s

</details>

<p align="center"><a href="https://github.com/Kartavyasonar/GhostMind"><img src="assets/work6.svg" width="49%" alt="GhostMind · FAISS   /   GRAPHRAG · Adaptive retrieval for AI agents · Confidence 60% → 83% · 57 sessions"></a> <a href="https://github.com/Kartavyasonar/AI-CODE-REVIEW"><img src="assets/work7.svg" width="49%" alt="AI code review · LANGGRAPH   /   AST · Parallel checks on Python functions · 4 reviewers · streamed progress"></a></p>

<details>
<summary><b>Architecture and results · GhostMind &amp; AI code review</b></summary>

### [GhostMind](https://github.com/Kartavyasonar/GhostMind)

When retrieval fails, GhostMind saves the episode and uses temporal difference learning to adjust future searches. The model weights stay fixed. I built the retrieval layer with FAISS, NetworkX and GraphRAG. An ε-greedy policy explores four retrieval strategies.

<img src="assets/ghost.svg" width="100%" alt="FastAPI passes a query to retrieval. Failed responses feed episodic memory and TD learning to update the next search.">

Across 57 preliminary sessions, response confidence rose from about **60% to 83%** and the hallucination rate fell from about **40% to 17%**.

### [Multi-agent code review](https://github.com/Kartavyasonar/AI-CODE-REVIEW)

Python’s AST splits code into functions and Radon measures complexity. LangGraph coordinates four reviewers that check for bugs, security issues, performance problems and code quality. Server-sent events stream progress during the review.

<img src="assets/review.svg" width="100%" alt="LangGraph distributes Python functions across four reviewers and collects their findings.">

**Stack** · Python · LangGraph · ChromaDB · AST · Radon · SSE

</details>

<p align="center"><a href="https://github.com/Kartavyasonar/NetPulse"><img src="assets/work9.svg" width="49%" alt="NetPulse · ASYNCIO   /   ORACLE CLOUD · Regional outage detection · Mumbai + Frankfurt"></a> <a href="https://github.com/Kartavyasonar/faas-benchmark"><img src="assets/work8.svg" width="49%" alt="Serverless benchmarks · K3S   /   JMETER · Cold starts, load and scaling · Azure Functions vs OpenFaaS"></a></p>

<details>
<summary><b>Architecture and results · NetPulse &amp; Serverless benchmarks</b></summary>

### [NetPulse](https://github.com/Kartavyasonar/NetPulse) · Distributed monitoring

I deployed probes in Mumbai and Frankfurt on Oracle Cloud. Comparing observations from both regions helps distinguish a local connectivity issue from a wider outage. Python asyncio handles concurrent ICMP probes and PostgreSQL stores the measurements.

<img src="assets/netpulse.svg" width="100%" alt="ICMP probes (Two regions) → FastAPI (Collect metrics) → Alerts (Compare regions)">

### [Serverless performance](https://github.com/Kartavyasonar/faas-benchmark)

I used JMeter to compare Azure Functions with OpenFaaS running on K3s. I measured cold starts, throughput, concurrent execution and error rates to see how predictably each platform scaled.

<img src="assets/faas.svg" width="100%" alt="JMeter sends load to Azure Functions and OpenFaaS on K3s for comparison.">

</details>

<p align="center"><img src="assets/lab.svg" width="100%" alt="Research · SYSTEMS  /  MACHINE LEARNING"></p>

### EffectContinuum · In development

A tool writes a record and then the network drops. Retrying could create a duplicate. I’m building a local prototype that injects failures at repeatable points and independently checks what changed in the external system. I’m also studying what happens when the tool version changes before recovery.

<img src="assets/effect.svg" width="100%" alt="Tool action (External write) → Lost response (Outcome unclear) → Verification (Check effect)">

<p align="center"><a href="https://github.com/Kartavyasonar/MSc_Project_Digital_Discourse"><img src="assets/msc.svg" width="49%" alt="Digital discourse · UNIVERSITY OF LEEDS · 1,098 posts across 17 communities · 10 themes · 0.55 NPMI coherence"></a> <a href="https://github.com/Kartavyasonar/nyaya-ai"><img src="assets/nyaya.svg" width="49%" alt="Nyaya AI · BM25   /   FAISS · Multilingual legal rights assistant · WhatsApp · document generation"></a></p>

<details>
<summary><b>MSc research, preprint and Nyaya AI architecture</b></summary>

### [Digital discourse research](https://github.com/Kartavyasonar/MSc_Project_Digital_Discourse) · University of Leeds

I analysed 1,098 Reddit posts from 17 communities on the university’s HPC infrastructure. BERTopic identified 10 themes in discussions of UK digital immigration services, with an NPMI coherence score of 0.55.

<img src="assets/leeds.svg" width="100%" alt="Reddit corpus (1,098 posts) → BERTopic (10 themes) → Emotion models (Compare outputs)">

I compared GoEmotions and DistilRoBERTa. In a separate SimHash experiment, the silhouette score rose by 0.03 while NPMI fell by 0.04. The clusters became more distinct, but their topics were harder to interpret.

**First-author preprint** · *Mapping Public Emotion in Digital Governance* · Zenodo, April 2026

### Nyaya AI



A multilingual legal rights assistant that combines keyword and vector retrieval with WhatsApp access and document generation.

<img src="assets/nyaya-ai.svg" width="100%" alt="WhatsApp (User question) → Hybrid search (BM25 + FAISS) → Legal guidance (Document draft)">

[View Nyaya AI on GitHub](https://github.com/Kartavyasonar/nyaya-ai)

</details>

<p align="center"><img src="assets/apps.svg" width="100%" alt="Applications · FULL STACK  /  APPLIED AI"></p>

<p align="center"><a href="https://github.com/Kartavyasonar/WanderPlan"><img src="assets/app0.svg" width="49%" alt="WanderPlan · REACT   /   LLAMA · AI travel plans for 40+ countries · Maps · calendar export · narration"></a> <a href="https://github.com/Kartavyasonar/finflow"><img src="assets/app1.svg" width="49%" alt="FinFlow · REACT   /   EXPRESS · Personal budgets and spending · JWT authentication · SQLite"></a></p>

<details>
<summary><b>Explore both application workflows</b></summary>

### WanderPlan


A travel planner with interactive maps, calendar export, voice narration and cost estimates for more than 40 countries.

<img src="assets/WanderPlan.svg" width="100%" alt="Trip request (React PWA) → Itinerary (Llama 3.3 70B) → Trip plan (Maps + calendar)">

[View WanderPlan on GitHub](https://github.com/Kartavyasonar/WanderPlan)

### FinFlow


A personal finance tracker with budget progress indicators, JWT authentication and a four-table SQLite schema.

<img src="assets/finflow.svg" width="100%" alt="React (Budget entries) → Express API (JWT auth) → SQLite (Budget records)">

[View FinFlow on GitHub](https://github.com/Kartavyasonar/finflow)

</details>

<p align="center"><a href="https://github.com/Kartavyasonar/Ecommerce_Web_App"><img src="assets/app2.svg" width="49%" alt="Ecommerce · NEXT.JS   /   MONGODB · Product catalogue and checkout · PayPal · orders · admin dashboard"></a> <a href="https://github.com/Kartavyasonar/EmotionReccognitionAIchatbot"><img src="assets/app3.svg" width="49%" alt="Emotion chatbot · OPENCV   /   TF-IDF · Webcam and speech input · Facial analysis · topic extraction"></a></p>

<details>
<summary><b>Explore both application workflows</b></summary>

### Ecommerce


A Next.js storefront with a shopping cart, PayPal checkout, order history and an admin dashboard.

<img src="assets/Ecommerce_Web_App.svg" width="100%" alt="Storefront (Next.js) → Cart (Node.js) → Checkout (PayPal)">

[View Ecommerce web app on GitHub](https://github.com/Kartavyasonar/Ecommerce_Web_App)

### Emotion chatbot


A conversational prototype combining webcam-based facial analysis, speech recognition and TF-IDF topic extraction.

<img src="assets/EmotionReccognitionAIchatbot.svg" width="100%" alt="User input (Webcam + voice) → Analysis (OpenCV + TF-IDF) → Chatbot (Response)">

[View Emotion recognition chatbot on GitHub](https://github.com/Kartavyasonar/EmotionReccognitionAIchatbot)

</details>

<p align="center"><img src="assets/bio.svg" width="100%" alt="Experience &amp; education · CHENNAI  /  LEEDS"></p>

<p align="center"><img src="assets/timeline.svg" width="100%" alt="Lecturer at Sai University · MSc Advanced Computer Science at Leeds · SachiTech backend internship, 38% lower API latency"></p>

<p align="center"><img src="assets/kit.svg" width="100%" alt="Engineering toolkit · 600+ LeetCode problems"></p>

<details>
<summary><b>All languages, tools and platforms</b></summary>

- **Languages** · Go, Python, TypeScript, SQL, Bash, C++
- **Services** · FastAPI, Node.js, gRPC, REST, JSON-RPC, WebSockets
- **Infrastructure** · Kubernetes, Docker, Linux, Helm, GitHub Actions, nginx
- **Data** · PostgreSQL, Redis, Kafka, MongoDB, SQLite
- **Observability** · Prometheus, Grafana, OpenTelemetry, k6
- **AI and retrieval** · LangGraph, FAISS, ChromaDB, Hugging Face, NetworkX, GraphRAG

I’ve solved **600+ LeetCode problems**, with a focus on graphs, trees and concurrency.

</details>

<p align="center"><a href="https://kartavyasonar.github.io/"><img src="assets/nav0.svg" width="19%" alt="Portfolio"></a> <a href="https://linkedin.com/in/kartavya-sonar23"><img src="assets/nav1.svg" width="19%" alt="LinkedIn"></a> <a href="mailto:sonarkartavya@gmail.com"><img src="assets/nav2.svg" width="19%" alt="Email"></a></p>

