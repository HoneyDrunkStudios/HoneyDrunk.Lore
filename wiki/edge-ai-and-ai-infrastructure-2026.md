# Edge AI and AI Infrastructure 2026

## Decision-useful summary
Google's May 2026 infrastructure sources point in two complementary directions: push inference closer to users/devices with LiteRT/NPU support, and keep large-scale training/inference pipelines fed with faster cloud storage/TPU post-training tooling. A separate AI-industry signal from The Rundown suggests frontier-model compute scarcity is also reshaping partnerships: model labs may rent capacity from rivals' AI clusters when limits bite. For HoneyDrunk, the decision signal is architectural: on-device AI needs cross-silicon abstraction and benchmarking, while cloud model work needs I/O, checkpoint, post-training, and capacity bottlenecks treated as first-class system design. [sources: raw/2026-05-07-rss-google-developers-blog-building-real-world-on-device-ai-with-litert-an.md; raw/2026-05-08-rss-google-developers-blog-speeding-up-ai-bringing-google-colossus-to-pyto.md; raw/2026-05-08-rss-google-developers-blog-maxtext-expands-post-training-capabilities-intr.md; raw/2026-05-11-web-the-rundown-ai-anthropic-spacex-ai-become-unlikely-compute-partners.md]

## Claims
- LiteRT is described as a cross-platform production-ready framework for on-device AI with CPU, GPU, and NPU acceleration across mobile, desktop, and IoT, using a unified API to avoid vendor-specific NPU SDK integration. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-07-rss-google-developers-blog-building-real-world-on-device-ai-with-litert-an.md]
- Google reports production LiteRT/NPU use cases in Google Meet segmentation, Epic Games Live Link Face Android real-time MetaHuman animation, Argmax Pro SDK on-device speech recognition, and Google AI Edge Gallery benchmarking for select Gemma models. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-07-rss-google-developers-blog-building-real-world-on-device-ai-with-litert-an.md]
- Argmax's LiteRT/NPU speech-recognition case reports over 2x speedup moving from GPU to NPU across Google Tensor, MediaTek, and Qualcomm SoCs, plus battery/session benefits for live transcription; treat this as vendor/partner-reported. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-07-rss-google-developers-blog-building-real-world-on-device-ai-with-litert-an.md]
- Google AI Edge Portal offers benchmarking across 100+ popular mobile phones to help choose AOT vs JIT and accelerator configurations; latest NPU features were in private preview in the source. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-07-rss-google-developers-blog-building-real-world-on-device-ai-with-litert-an.md]
- Google Rapid Bucket integrates Rapid Storage/Colossus with PyTorch through gcsfs/fsspec, using bidirectional gRPC, direct paths, and zonal co-location for higher-throughput AI data loading and checkpointing. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-speeding-up-ai-bringing-google-colossus-to-pyto.md]
- The Rapid Bucket source reports 15+ TiB/s aggregate throughput, <1ms random read/append write latency, 20M+ QPS, 23% total training-time improvement on a benchmark, 4.8x read throughput, and 2.8x write throughput; validate independently before relying on these numbers. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-speeding-up-ai-bringing-google-colossus-to-pyto.md]
- MaxText now supports supervised fine-tuning and reinforcement learning on single-host TPUs such as v5p-8 and v6e-8, using JAX and Tunix with workflows intended to scale to multi-host setups later. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-maxtext-expands-post-training-capabilities-intr.md]
- MaxText single-host RL support includes GRPO and GSPO; GRPO reduces hardware footprint by removing a separate value model, while GSPO rewards sequence-level behavior and is positioned for reasoning benchmarks such as GSM8K. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-maxtext-expands-post-training-capabilities-intr.md]
- The Rundown reports Anthropic renting SpaceX/xAI Colossus 1 compute, underscoring that compute supply can become a strategic bottleneck and cross-company dependency even among AI rivals. confidence: 1 newsletter source, last-confirmed 2026-05-11. [source: raw/2026-05-11-web-the-rundown-ai-anthropic-spacex-ai-become-unlikely-compute-partners.md]

## Typed entities
- framework: LiteRT
- framework/library: LiteRT-LM
- hardware: Neural Processing Unit (NPU)
- app/product: Google Meet
- app/product: Epic Games Live Link Face
- concept/entity: MetaHuman
- product: Argmax Pro SDK
- app/tool: Google AI Edge Gallery
- service: Google AI Edge Portal
- model family: Gemma
- storage/product: Google Rapid Bucket
- storage architecture: Google Colossus
- library/interface: fsspec
- library: gcsfs
- framework: PyTorch
- project/framework: MaxText
- library: JAX
- library: Tunix
- algorithm: GRPO
- algorithm: GSPO
- hardware: TPU v5p-8
- hardware: TPU v6e-8
- company/platform: xAI
- partner/company: SpaceX
- infrastructure/cluster: Colossus 1
- concept: frontier compute scarcity

## Explicit relationships
- LiteRT uses CPU/GPU/NPU backends to run on-device AI across mobile, desktop, and IoT.
- LiteRT abstracts vendor-specific NPU SDKs to improve portability.
- Google AI Edge Portal benchmarks help decide deployment configuration for LiteRT workloads.
- Rapid Bucket uses Colossus, gRPC bidirectional streaming, direct paths, and zonal co-location to reduce PyTorch storage bottlenecks.
- gcsfs/fsspec lets PyTorch ecosystem tools use Rapid Bucket without large code rewrites.
- MaxText uses JAX and Tunix for SFT/RL post-training on TPUs.
- Frontier model providers depend-on scarce external compute capacity when internal/hyperscaler supply is constrained.

## HoneyDrunk implications
- For mobile/interactive prototypes, on-device AI feasibility should be tested against thermals, battery, FPS, and target-device NPU support, not just model accuracy.
- If HoneyDrunk pursues local speech, vision, or facial-animation features, LiteRT/Gemma/AI Edge tooling is a relevant scouting path.
- For any serious training/fine-tuning workload, profile data-loading and checkpoint I/O early; storage architecture can dominate GPU/TPU utilization.
- MaxText single-host TPU post-training is relevant only if HoneyDrunk needs custom model refinement; otherwise keep it as infrastructure literacy, not an immediate project.
- Treat model-provider availability/limits as supply-chain risk; keep routing/provider abstractions where practical.

## Confidence and quality notes
- Quality posture: decision-usable for scouting; all quantitative performance claims are vendor/partner-authored and need workload-specific validation.
- Weak claims: production examples are persuasive but not transferable without target device and workload testing.
- Privacy filter: no private data or credentials copied.

## 2026-05-20 compile additions

### Claims
- Azure Blob Storage plus Run:AI Model Streamer can stream SafeTensors model weights through CPU memory into GPU memory for vLLM and SGLang, skipping the conventional object-storage-to-local-disk staging step. confidence: 1 vendor benchmark source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-azure-blog-eliminate-llm-cold-starts-load-models-up-to-6x-faster-with-.md]
- Azure's benchmark reports vLLM load-time improvements from about 4.3x for a 14.99 GiB Llama 3.1 8B model to about 6.1x for a 232.8 GiB Qwen model on an 8x H100 ND96isr_H100_v5 VM using same-region Premium Blob Storage; validate on HoneyDrunk workloads before relying on the numbers. confidence: 1 vendor benchmark source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-azure-blog-eliminate-llm-cold-starts-load-models-up-to-6x-faster-with-.md]
- Streaming large model weights can move cold starts from multi-minute windows into a single autoscaler polling cycle, reducing queue buildup, timeout/retry cascades, and over-provisioning during scale-out/rollouts. confidence: 1 vendor source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-azure-blog-eliminate-llm-cold-starts-load-models-up-to-6x-faster-with-.md]

### Typed entities
- service: Azure Blob Storage
- product/library: Run:AI Model Streamer
- inference engine: vLLM
- inference engine: SGLang
- model-weight format: SafeTensors
- URI scheme: `az://`
- hardware: Standard_ND96isr_H100_v5
- hardware: NVIDIA H100 80 GB
- model: Meta-Llama-3.1-8B-Instruct
- model: GPT-OSS-120B
- model: Qwen3.5-122B-A10B
- concept: LLM cold start
- concept: autoscaler polling cycle

### Explicit relationships
- Run:AI Model Streamer uses Azure Blob Storage and `az://` URIs to stream model weights directly into GPU memory for vLLM/SGLang.
- LLM serving cold starts depend-on model-weight I/O path, not only GPU availability.
- Local-disk staging contradicts fast autoscaling for very large model replicas when the load window exceeds autoscaler cadence.

### HoneyDrunk implications
- If HoneyDrunk hosts large open-weight models on Azure, test model streaming early; cold-start I/O can dominate GPU utilization and perceived reliability.
- Require workload-specific validation: model size, region/storage tier, NIC saturation, concurrency settings, managed identity auth, and autoscaler cadence all affect the decision.

## 2026-05-23 compile additions

### Claims
- CNBC/TechCrunch reporting says OpenAI launched or announced a Guaranteed Capacity offering for customers to reserve compute; the raw CNBC capture was mostly CSS/scaffolding, so no detailed terms were promoted. confidence: 1 noisy secondary capture, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-tldr-ai-openai-announces-new-guaranteed-capacity-offering-for-customer.md]
- TechCrunch reports OpenAI may be preparing a September IPO and may file confidential paperwork soon, with Goldman Sachs and Morgan Stanley involved; OpenAI did not comment in the captured article. confidence: 1 secondary source, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-tldr-ai-openai-reportedly-moves-toward-ipo-2-minute-read.md]
- OpenAI says an internal general-purpose reasoning model autonomously found a proof disproving a longstanding belief about the planar unit-distance problem, checked by external mathematicians; this is a frontier-research milestone claim, not a deployable product capability. confidence: 1 primary vendor/research source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-tldr-ai-ai-solves-a-longstanding-geometry-conjecture-14-minute-read.md]

### Typed entities
- company: OpenAI
- offering: OpenAI Guaranteed Capacity
- event: OpenAI potential IPO
- bank: Goldman Sachs
- bank: Morgan Stanley
- problem: planar unit-distance problem
- person: Paul Erdős
- concept: AI-discovered mathematics proof
- concept: frontier compute reservation

### Explicit relationships
- OpenAI Guaranteed Capacity depends-on scarce frontier compute becoming a reserved enterprise resource.
- OpenAI IPO readiness depends-on corporate-structure/legal/finance constraints per secondary reporting.
- AI-discovered math proof strengthens evidence that frontier reasoning models can contribute to formal research when proofs are externally checkable.

### HoneyDrunk implications
- Watch guaranteed-capacity offerings as an enterprise pricing/availability pattern, not a near-term need unless HoneyDrunk has predictable high-volume model demand.
- Treat AI-math breakthroughs as model capability signal but keep application decisions grounded in local benchmark tasks.

## 2026-05-24 compile additions

### Claims
- Bloomberg reports that Anthropic agreed to pay SpaceX nearly $45B over three years for compute supporting Claude, with SpaceX disclosing an expected $1.25B/month through May 2029 and a 90-day termination option for either party; this strengthens the frontier-compute-scarcity claim with a primary business-reporting source. confidence: 1 source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-ai-anthropic-to-pay-spacex-nearly-45-billion-for-computing-deal-2.md]
- The raw Bloomberg URL contained an access-token query string; wiki citations intentionally cite only the immutable raw filename and not the tokenized URL. confidence: 1 source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-ai-anthropic-to-pay-spacex-nearly-45-billion-for-computing-deal-2.md]

### Typed entities
- company: Anthropic
- company: SpaceX
- product/model family: Claude
- concept: frontier compute supply chain
- contract term: 90-day termination option
- privacy artifact: tokenized article URL

### Explicit relationships
- Anthropic depends-on external SpaceX compute capacity to support Claude scale under the reported agreement.
- Frontier-model availability depends-on long-horizon compute contracts, not just model/runtime engineering.
- Privacy filtering supersedes raw URL copying when source links contain access-token query strings.

### HoneyDrunk implications
- Keep model-provider abstraction and rate-limit/fallback planning: frontier compute can become a contractual supply-chain dependency.
- Do not copy tokenized article URLs from raw into wiki, issue trackers, or public notes; cite raw files or clean canonical URLs instead.

### Inference routing note
- DigitalOcean describes its Inference Router architecture as a model-serving routing layer; the captured raw was too scaffold-heavy for detailed architecture extraction, but the title-level/TLDR summary is enough to track inference routing as an infrastructure pattern needing cleaner sourcing before design reuse. confidence: 1 noisy capture, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-devops-how-we-built-digitalocean-inference-router-12-minute-read.md]

Typed entities added: company: DigitalOcean; concept: inference router; concept: model-serving routing layer.

Relationships added: inference-routing decisions depend-on clean article/body extraction before architecture details can be reused.

## 2026-05-26 compile additions

### Claims
- Contrary Research reports Anthropic revenue/profitability projections and improved compute-cost ratio; if accurate, this reinforces frontier compute economics as a board-level/platform constraint rather than a back-office infra detail. confidence: 1 business-newsletter source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-ai-anthropic-s-march-to-profitability-3-minute-read.md]
- Contrary's roundup also reports Blackstone committing $5B equity to a Google TPU compute-as-a-service joint venture targeting 500 MW capacity in 2027; this is a secondary market signal that AI compute is moving into specialized infrastructure finance. confidence: 1 business-newsletter source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-ai-anthropic-s-march-to-profitability-3-minute-read.md]

### Typed entities
- company: Blackstone
- company: Google
- infrastructure: TPU compute-as-a-service joint venture
- capacity target: 500 MW
- concept: AI infrastructure finance
- concept: model-lab compute unit economics

### Explicit relationships
- Frontier-model profitability depends-on compute cost per revenue dollar and access to scarce capacity.
- AI compute capacity increasingly depends-on capital-intensive infrastructure partnerships outside ordinary cloud procurement.

### HoneyDrunk implications
- Keep cost telemetry, provider fallback, and workload portability in agent/model infrastructure; frontier compute availability and economics can shift quickly.

### Quality notes
- Business/market claims from Contrary were not treated as canonical financial facts; use them as watchlist signals until primary filings or stronger reporting exist.

## 2026-06-01 compile additions

### Claims
- Callstack's Apex source describes a React Native-specialized coding model based on Gemma 4 and trained with SFT plus GRPO on curated React Native ecosystem data; it is positioned as a focused specialist, not a replacement for frontier coding models. confidence: 1 vendor/source-author source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-introducing-apex-a-fast-specialized-model-for-react-native.md; page: [[mobile-ai-and-react-native-2026]]]
- Apex reinforces a domain-specialist model pattern: a smaller or specialized model can improve cost/performance for narrow framework work when general coding benchmarks fail to capture framework conventions, native-module constraints, and cross-platform details. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-introducing-apex-a-fast-specialized-model-for-react-native.md; page: [[mobile-ai-and-react-native-2026]]]
- DigitalOcean's OpenCode integration makes inference routing usable from a coding harness through OpenAI-compatible API calls that target `router:<name>`, avoiding manual per-model configuration churn in `opencode.json`. confidence: 1 vendor source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-opencode-now-supports-digitalocean-inference-router-for-intelligent-mo.md]

### Typed entities
- model: Apex
- base model: Gemma 4
- framework: React Native
- training method: SFT
- training method: GRPO
- product: DigitalOcean Inference Router
- tool: OpenCode
- config file: `opencode.json`

### Explicit relationships
- Domain-specialized models complement frontier generalist models when framework-specific conventions dominate answer quality.
- Inference routing uses latency, cost, and quality tradeoffs to choose models per request.
- OpenCode depends-on provider/model configuration; router integration reduces static config churn.

### HoneyDrunk implications
- For any React Native/mobile agent work, benchmark specialized models on HoneyDrunk tasks before assuming frontier models are always the best cost/quality choice.
- Treat inference routers as operational infrastructure: log routing decisions, model costs, fallback behavior, and quality regressions.

## 2026-06-02 compile additions

### Claims
- Slack AI moved from SageMaker-hosted model endpoints to Amazon Bedrock provisioned throughput, then hybrid Bedrock on-demand routing, and finally a multi-cloud architecture including GCP Vertex AI by early 2026. confidence: 1 Slack Engineering source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-slack-engineering-slack-ai-the-path-to-multi-cloud.md]
- Slack's Bedrock migration used legal/security/FedRAMP signoff, load tests mapping SageMaker capacity to Model Units, A/B/evaluation parity checks, feature-flag rollout, and instant rollback; Slack reports zero customer-facing incidents during the migration. confidence: 1 Slack Engineering source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-slack-engineering-slack-ai-the-path-to-multi-cloud.md]
- Slack's hybrid strategy kept high-volume latency-sensitive workloads on provisioned throughput, moved bursty/asynchronous workloads to on-demand, and added spillover plus model hierarchy fallback when primary endpoints degraded. confidence: 1 Slack Engineering source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-slack-engineering-slack-ai-the-path-to-multi-cloud.md]
- Slack's multi-cloud routing layer normalizes provider APIs/error codes, uses quality/latency/health telemetry for model selection, supports A/B experiments, and trips circuit breakers on signals such as elevated time-to-first-token, 5xx spikes, throttling, p90 latency, or negative feedback trends. confidence: 1 Slack Engineering source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-slack-engineering-slack-ai-the-path-to-multi-cloud.md]
- Slack reports multi-cloud model-to-feature optimization produced approximately 10% quality improvement for complex reasoning tasks and 67% latency reduction for high-velocity low-token workloads; treat as Slack-specific production telemetry. confidence: 1 Slack Engineering source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-slack-engineering-slack-ai-the-path-to-multi-cloud.md]

### Typed entities
- company/product: Slack AI
- cloud service: AWS SageMaker
- cloud service: Amazon Bedrock
- cloud service: GCP Vertex AI
- capacity unit: Bedrock Model Unit / MU
- capacity type: Provisioned Throughput
- capacity type: On Demand
- pattern: spillover routing
- pattern: model hierarchy fallback
- pattern: intelligent routing layer
- control: circuit breaker
- metric: time to first token / TTFT

### Explicit relationships
- Enterprise AI reliability depends-on provider abstraction, model fallback, load testing, and cross-functional compliance approval.
- Provisioned throughput complements on-demand capacity: PT handles predictable latency-sensitive traffic, while OD handles burst and model agility.
- Multi-cloud routing uses normalized provider signals to decouple product features from one provider's outage, capacity, or model catalog.
- Circuit breakers treat slow LLM endpoints as failures even when the endpoint is technically up.

### HoneyDrunk implications
- For OpenClaw/model routing, design provider abstraction, health metrics, fallback models, and cost attribution before multi-provider complexity grows.
- Treat TTFT, p90 latency, throttling, 5xxs, cost per feature, and quality feedback as routing inputs, not only uptime.
- Do not copy Slack's multi-cloud architecture prematurely; use it as a maturity map for when one provider becomes a reliability or model-quality bottleneck.

## 2026-06-03 compile additions

### Claims
- DigitalOcean Serverless Inference is a managed, API-first inference platform with 30+ foundation models across text, code, vision, image, video, speech, and embeddings, using a single key/base URL and pay-per-token pricing. confidence: 1 vendor source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-digitalocean-digitalocean-serverless-inference-a-deep-dive.md]
- DigitalOcean describes a production path of Cloudflare edge proxying, load balancer policy enforcement, Traefik on DOKS, Intelligent Inference API, Model Executor Service provider translation, Ray/vLLM backends for open models, provider APIs for OpenAI/Anthropic, and Kafka usage telemetry. confidence: 1 vendor source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-digitalocean-digitalocean-serverless-inference-a-deep-dive.md]
- The DigitalOcean Inference Router selects models by task using cost-efficiency, speed, manual ranking, or provider-defined optimal policies, and reports selected model/route metadata; this strengthens inference routing as an operational architecture pattern. confidence: 1 vendor source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-digitalocean-digitalocean-serverless-inference-a-deep-dive.md]
- Holo3.1 releases computer-use agent models from 0.8B to 35B-A3B, with FP8, NVFP4, and Q4 GGUF quantized checkpoints aimed at local, private, and cross-environment GUI automation across desktop, browser, and mobile. confidence: 1 Hugging Face/H Company source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-hugging-face-blog-holo3-1-fast-local-computer-use-agents.md]
- Holo3.1 reports AndroidWorld gains, cross-harness improvements, and local speedups from quantization/harness optimization; treat all benchmark and throughput numbers as vendor-reported until reproduced on HoneyDrunk tasks/hardware. confidence: 1 vendor/model-release source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-hugging-face-blog-holo3-1-fast-local-computer-use-agents.md]
- Google AI Edge Gallery added persistent chat history using LiteRT-LM fast prefill, custom system prompt editing, local notifications, and MCP support, showing mobile on-device agents moving from demos toward persistent/local routines. confidence: 1 Google source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-google-developers-blog-a-smarter-google-ai-edge-gallery-mcp-integratio.md]

### Typed entities
- product: DigitalOcean Serverless Inference
- component: Intelligent Inference API
- component: Model Executor Service
- framework/runtime: Ray
- inference engine: vLLM
- telemetry backbone: Kafka
- feature: prompt caching
- feature: model reasoning traces
- feature: Inference Router
- model family: Holo3.1
- base family: Qwen
- quantization: FP8
- quantization: NVFP4
- format: Q4 GGUF
- benchmark: AndroidWorld
- benchmark: OSWorld
- app: Google AI Edge Gallery
- library/runtime: LiteRT-LM

### Explicit relationships
- Serverless inference separates model consumption from GPU lifecycle management, but stateless requests depend-on callers providing full context or using supported prompt-caching features.
- Provider translation layers normalize API contracts and error/stream formats across self-hosted and commercial models.
- Inference routers depend-on live latency/cost/quality telemetry to avoid hardcoded model/provider choices.
- Local computer-use agents depend-on model size, quantization, harness optimization, and target GUI environment; benchmark transfer between web, desktop, and mobile is not guaranteed.
- On-device agents use fast prefill and persistent history to restore context locally, but local persistence also creates device-side privacy and retention responsibilities.

### HoneyDrunk implications
- Treat DigitalOcean Serverless Inference as a candidate provider abstraction layer only after testing routing decisions, provider failure behavior, VPC-bound keys, prompt cache economics, and MCP/web-search policy.
- Benchmark Holo3.1 or similar local computer-use models on actual HoneyDrunk UI automation tasks before assuming OSWorld/AndroidWorld gains transfer.
- For mobile/on-device agents, evaluate not only model speed but session retention, notification permissions, system prompt editability, local data storage, and MCP server trust.

### Quality notes
- All quantitative performance and pricing claims in the June 3 provider/model sources are vendor-authored snapshots; use them for scouting and local eval design, not as procurement-grade evidence.

## 2026-06-04 compile additions

### Claims
- DigitalOcean's prefix-aware routing source describes redundant prefill as a major inference cost: shared prompts, tool definitions, RAG documents, and conversation context are repeatedly prefetched unless KV cache reuse and routing are coordinated. confidence: 1 vendor infrastructure source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-digitalocean-the-inference-tax-how-prefix-aware-routing-eliminates-the.md]
- vLLM prefix caching stores KV blocks in a GPU memory pool and uses block hashes to find the longest cached prefix for later requests; only uncached suffix tokens need prefill on cache hits. confidence: 1 vendor infrastructure source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-digitalocean-the-inference-tax-how-prefix-aware-routing-eliminates-the.md]
- DigitalOcean's Inference Gateway consumes KV cache events from vLLM instances, builds per-pod prefix state, and routes requests using cache affinity plus KV utilization instead of round-robin alone. confidence: 1 vendor infrastructure source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-digitalocean-the-inference-tax-how-prefix-aware-routing-eliminates-the.md]
- DigitalOcean reports cache-hit improvement from roughly 25% under round-robin to 75%+ on shared-prefix workloads, with possible up to 4x effective compute-cost reduction for suitable multi-turn/RAG/agent traffic; treat as vendor-reported and workload-specific. confidence: 1 vendor infrastructure source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-digitalocean-the-inference-tax-how-prefix-aware-routing-eliminates-the.md]

### Typed entities
- technique: prefix-aware routing
- technique: prefix caching
- concept: redundant prefill
- artifact: KV cache
- inference engine: vLLM
- component: DigitalOcean Inference Gateway
- component: Endpoint Picker / EPP
- component: Envoy external processing / ext_proc
- hardware: AMD Instinct MI325X
- hardware: NVIDIA H200
- hardware: NVIDIA Blackwell / B200

### Explicit relationships
- Prefix-aware routing uses KV cache locality to choose the worker most likely to reuse shared prompt state.
- KV cache event streams complement load metrics because cache locality and utilization both affect routing quality.
- Prompt caching depends-on tenant isolation, cache salt/adapters, eviction policy, hardware memory, and engine compatibility.
- Agent traffic amplifies prefill waste because tool schemas, system prompts, and documents repeat across turns.

### HoneyDrunk implications
- If HoneyDrunk runs high-volume agent/RAG inference, log prefix length, cache hit rate, TTFT, selected worker/model, tenant isolation controls, and cached-token pricing before making provider decisions.
- Benchmark prefix-aware routing only on workloads with meaningful shared prefixes; it may not help short independent prompts.
- Treat vendor 4x cost-reduction claims as an eval hypothesis, not a procurement conclusion.

## 2026-06-05 compile additions

### Claims
- Foundry IQ Serverless Developer tier is a managed retrieval infrastructure preview with scale-to-zero economics and per-minute Compute Unit metering; Microsoft says billing will not start before late 2026 and details will be provided at least 30 days ahead. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Foundry IQ retrieval updates claim up to 20% answer-quality benchmark improvements and up to 54% recall improvement over single-shot RAG through batched iterative retrieval, semantic ranking, and server-side token caching; treat as vendor-reported retrieval benchmark evidence. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Microsoft Fabric Data Warehouse announced GPU acceleration in early access preview, with Microsoft reporting up to 7x faster performance versus three comparable external vendors for reporting/application workloads at 64-user concurrency in internal May 2026 benchmarking. confidence: 1 Microsoft Fabric source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]
- Azure HorizonDB's public preview signals a PostgreSQL-compatible AI-application data plane that combines transactional PostgreSQL compatibility with vector search, AI model management, and Foundry/Fabric connectivity. confidence: 1 Microsoft source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]

### Typed entities
- product: Foundry IQ Serverless
- metric: Compute Unit / CU
- technique: agentic retrieval
- technique: semantic ranking
- technique: server-side token caching
- service: Fabric Data Warehouse
- hardware/technique: GPU acceleration
- database: Azure HorizonDB
- concept: AI application data plane

### Explicit relationships
- Serverless retrieval infrastructure complements agent/RAG workloads when usage is bursty and idle capacity cost matters.
- Agentic retrieval uses multiple query/retrieval steps and semantic ranking to improve answer coverage over single-shot RAG.
- GPU-accelerated analytics complements agentic business applications by reducing latency for many simultaneous data questions.
- HorizonDB complements vector/RAG stores when applications need PostgreSQL-compatible transactions plus AI search.

### HoneyDrunk implications
- Treat Foundry IQ Serverless as a retrieval-cost experiment, not a default; benchmark Lore-like and app-like queries against flat-file/local retrieval before adopting.
- If HoneyDrunk uses Fabric or HorizonDB, capture query latency, concurrency, cost, vector quality, data egress, and backup/failover behavior under representative agent workloads.

### Quality notes
- All June 5 infrastructure performance claims here are vendor-reported. Use them to design local evals, not as procurement-grade conclusions.

## 2026-06-07 compile additions

### Claims
- Foundry Managed Compute is a Microsoft Foundry preview for serving open-source and custom models on Foundry-managed dedicated GPU capacity, with templates that pin runtime, accelerator family/count, context length, quantization, and model-specific tuning. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-announcing-foundry-managed-compute-run-open-models-in-microsoft-foundr.md]
- Foundry Managed Compute supports a unified Foundry endpoint/SDK surface, Azure Monitor metrics for request/latency/token usage, private networking, Entra/RBAC, Azure Policy, billing tags, and curated runtime/container patching for supported runtimes. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-announcing-foundry-managed-compute-run-open-models-in-microsoft-foundr.md]
- Managed Compute uses hourly accelerator-family billing for model instances, starting with A100 and H100 Global Managed Compute preview, with Data Zone scope, MI300X, BYO weights, LoRA adapters, and IP-protected marketplace models on the roadmap. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-announcing-foundry-managed-compute-run-open-models-in-microsoft-foundr.md]

### Typed entities
- service: Foundry Managed Compute
- deployment template: Foundry managed compute deployment template
- accelerator family: A100 80GB
- accelerator family: H100 80GB
- accelerator family: MI300X 192GB
- inference runtime: vLLM
- model catalog: Hugging Face Collection in Foundry Model Catalog
- scope: Global Managed Compute
- scope: Data Zone Managed Compute

### Explicit relationships
- Foundry Managed Compute complements pay-per-token and provisioned throughput by adding managed open/custom model hosting under the same Foundry resource.
- Deployment templates supersede manual GPU VM/runtime sizing for supported catalog models.
- Cache-aware routing and session affinity complement open-model serving when agent/RAG traffic has repeated prefixes or multi-turn context.
- Managed runtime patching reduces DIY container/CVE burden but depends-on supported runtimes and provider-controlled update behavior.

### HoneyDrunk implications
- Benchmark Managed Compute only if HoneyDrunk has open-weight/custom-model serving needs; otherwise it remains infrastructure literacy.
- Compare against direct GPU VMs, local inference, and other managed providers using the same model, context length, expected concurrency, private-networking, identity, and observability requirements.

### Quality notes
- Microsoft source is a preview announcement with vendor-reported economics and roadmap. Treat as scouting evidence until pricing, quotas, and region availability are verified.

## 2026-06-09 compile additions

### Claims
- Microsoft Foundry's model-operations guidance frames model selection as a continuous operating discipline across capability, safety, latency, and cost rather than a one-time leaderboard choice. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-a-developer-s-guide-to-managing-models-cost-and-quality-in-microsoft-f.md]
- Foundry Model Router is described as routing each request to an appropriate model based on workload characteristics, cost targets, and latency requirements; this reinforces model routing as production infrastructure. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-a-developer-s-guide-to-managing-models-cost-and-quality-in-microsoft-f.md]
- Fireworks AI on Microsoft Foundry is now generally available, providing open-model inference through a single Azure endpoint with enterprise SLAs, provisioned throughput Data Zone support, SOC 2 readiness, access controls, and audit logging under Foundry. confidence: 2 Microsoft Foundry sources, last-confirmed 2026-06-09. [sources: raw/2026-06-09-web-a-developer-s-guide-to-managing-models-cost-and-quality-in-microsoft-f.md; raw/2026-06-09-web-what-s-new-in-microsoft-foundry-build-edition-microsoft-foundry-blog.md]
- Microsoft Foundry Build recap expands model/compute choices with MAI-Thinking-1, MAI-Image-2.5, MAI-Transcribe-2, MAI-Voice-2, Managed Compute, fine-tuning, and Frontier Tuning; all are platform signals requiring local cost/quality validation. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-what-s-new-in-microsoft-foundry-build-edition-microsoft-foundry-blog.md]
- Datadog argues that warehouse-native experimentation and OpenFeature protect portability while still allowing unified feature-flag/product-observability decisions, making data-model ownership part of AI/release infrastructure. confidence: 1 Datadog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md]

### Typed entities
- platform: Microsoft Foundry Models
- feature: Model Router
- provider: Fireworks AI on Foundry
- model: MAI-Thinking-1
- model: MAI-Image-2.5
- model: MAI-Transcribe-2
- model: MAI-Voice-2
- service: Foundry Managed Compute
- tuning method: Frontier Tuning
- standard: OpenFeature SDK
- concept: warehouse-native experimentation

### Explicit relationships
- Model routing depends-on workload-specific quality, safety, latency, cost, and throughput criteria.
- Fireworks AI on Foundry complements managed open-model inference by bringing external/open models under Azure endpoint, audit, and SLA controls.
- Fine-tuning, compression, distillation, caching, batching, quota management, and provisioned throughput complement routing as cost/performance levers.
- OpenFeature and warehouse-native experimentation reduce release-platform lock-in while preserving correlated decision data.

### HoneyDrunk implications
- Treat every model/provider switch as a dependency upgrade: baseline evals, latency/cost comparison, staged rollout, monitoring, and rollback.
- For OpenClaw routing, profile by task type before optimizing globally; extraction/routing, coding, RAG, long-context review, and image/voice work have different cost-quality tradeoffs.
- If adopting feature-flag or experimentation tooling, require OpenFeature/provider portability and warehouse/source-data ownership where practical.

### Quality notes
- Foundry and Datadog claims are vendor-authored. Use them to design local routing/retrieval/release evals, not as default platform choices.

## 2026-06-10 compile additions: North Mini Code, HF Jobs, and Foundry routing

### Source-backed claims
- North Mini Code is a 30B sparse MoE coding model with 3B active parameters, Apache 2.0 weights on Hugging Face, and availability through OpenCode, Cohere API, and BF16/FP8 model files. Source: `raw/2026-06-10-web-hugging-face-introducing-north-mini-code-coheres-first-model-for-developers.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Hugging Face Jobs can run CI workloads on selectable CPU and GPU hardware while GitHub Actions remains the orchestrator through an ephemeral self-hosted runner bridge. Source: `raw/2026-06-10-web-hugging-face-migrating-your-github-ci-to-hugging-face-jobs.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft Foundry gateway guidance treats model access as infrastructure needing routing, failover, throttling, auth, telemetry, and policy controls; direct model clients must otherwise implement these controls individually. Source: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft's Foundry baseline distinguishes provisioned deployments, which target predictable latency and reserved capacity, from consumption deployments, which are best-effort and subject to noisy-neighbor behavior. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: North Mini Code
- project: Hugging Face Jobs
- project: Microsoft Foundry
- concept: sparse MoE
- concept: ephemeral self-hosted runner
- concept: provisioned model deployment
- decision: HoneyDrunk model/CI infrastructure routing

### Explicit relationships
- North Mini Code uses sparse MoE architecture to reduce active-parameter compute per token.
- Hugging Face Jobs depends-on external orchestration and tokens when used as GitHub Actions runner infrastructure.
- Foundry provisioned capacity mitigates latency variance at higher commitment cost.
- Foundry gateway routing mitigates direct-client duplication of resilience and policy controls.

### HoneyDrunk implications
- Compare North Mini Code against local and hosted coding models on actual repo tasks before adopting it as an open-model default.
- Evaluate HF Jobs only for suites where GPU access or runner speed materially changes developer throughput.
- Treat Foundry gateway/provisioned deployments as an enterprise-grade option, not a default for lightweight Lore/OpenClaw workflows.

### Quality notes
- Infrastructure claims are vendor-authored and cost-sensitive. Recheck current pricing, quota, and regional availability before architectural decisions.

## 2026-06-12 compile additions: Azure Container Apps Sandboxes and DiffusionGemma infrastructure

### Source-backed claims
- Azure Container Apps Sandboxes are in public preview as `Microsoft.App/SandboxGroups`, offering per-sandbox hardware-isolated microVMs, sub-second startup, OCI disk images, snapshot-based suspend/resume, lifecycle policies, egress controls, volumes, secrets, managed identity, and portal/CLI/SDK management. Source: `raw/2026-06-12-web-microsoft-techcommunity-introducing-azure-container-apps-sandboxes-secure-infr.md`. confidence: 1 Microsoft source, last-confirmed 2026-06-12.
  - superseded-by: [September GA scope](#2026-09-26-container-apps-sandboxes-ga-retains-explicit-policy-and-lifecycle-choices) at 2026-09-26T10:05:48-04:00. Reason: the newer official September 23 announcement supersedes the June public-preview status for the core service. Historical feature descriptions and preview-qualified integrations are not blanket-promoted. [captured source](../raw/2026-09-24-rss-azure-sandbox-egress-state-and-telemetry.md)
- Microsoft says ACA Sandboxes are the infrastructure used by Cloud sandboxes in GitHub Copilot, Foundry Hosted Agents, and ACA Express, and are the successor direction for Azure Container Apps Dynamic Sessions for new isolated ephemeral compute work. Source: `raw/2026-06-12-web-microsoft-techcommunity-introducing-azure-container-apps-sandboxes-secure-infr.md`. confidence: 1 Microsoft source, last-confirmed 2026-06-12.
- ACA Sandboxes support deny-by-default network egress policy with host and CIDR rules, managed volumes backed by Blob or Azure Disk, scoped group secrets, system/user-assigned managed identity, and managed MCP connectors/triggers through Connector Namespace. Source: `raw/2026-06-12-web-microsoft-techcommunity-introducing-azure-container-apps-sandboxes-secure-infr.md`. confidence: 1 Microsoft source, last-confirmed 2026-06-12.
- DiffusionGemma shifts local text generation pressure from memory bandwidth toward compute by denoising a 256-token canvas in parallel, with Google reporting high token throughput on RTX 5090 and H100-class GPUs; treat this as vendor performance evidence. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-12.

### Typed entities
- platform: Azure Container Apps Sandboxes
- Azure resource: `Microsoft.App/SandboxGroups`
- isolation type: hardware-isolated microVM
- feature: snapshot suspend/resume
- feature: network egress policy
- storage: Managed Azure Blob volume
- storage: Managed Data Disk volume
- identity: managed identity
- platform: Connector Namespace
- model: DiffusionGemma
- hardware: NVIDIA RTX 5090
- hardware: NVIDIA H100

### Explicit relationships
- ACA Sandboxes supersede Dynamic Sessions as Microsoft's new-work target for isolated ephemeral compute, while Dynamic Sessions remain supported.
- Snapshot suspend/resume enables stateful scale-to-zero agent compute, but snapshot storage and lifecycle policies become operational controls.
- Egress policy and managed identity make sandbox networking/credential boundaries platform concerns rather than prompt instructions.
- DiffusionGemma uses compute-heavy parallel denoising to reduce autoregressive memory-bandwidth bottlenecks for suitable GPU workloads.

### HoneyDrunk implications
- Evaluate ACA Sandboxes as a candidate for cloud-side OpenClaw/Honeyclaw code execution only after testing Windows/dev ergonomics, egress logs, identity boundaries, cost, lifecycle cleanup, and local fallback.
- Treat managed MCP connectors attached to sandboxes as high-capability tools requiring profile governance and audit.
- If local open-model serving becomes relevant, benchmark DiffusionGemma against autoregressive coding/chat models on HoneyDrunk tasks instead of relying on generic token-throughput claims.

### Quality notes
- Microsoft and Google sources are vendor-authored preview/developer materials. Feature existence is useful; costs, limits, quotas, and performance require current tenant/hardware validation.

## 2026-06-14 compile additions: inference-aware routing, static embeddings, and agent compute surfaces

### Source-backed claims
- Datadog describes the Kubernetes Gateway API Inference Extension as a routing layer that chooses LLM-serving backends using model-serving state such as KV cache locality, LoRA adapter availability, queue length, health, and flow-control priority rather than generic round-robin HTTP routing. Source: `raw/2026-06-14-rss-datadog-monitor-llm-routing-with-the-kubernetes-inference-extension-da.md`. confidence: 1 vendor observability source, last-confirmed 2026-06-14.
- Inference Extension flow control can centrally queue, dispatch, or shed requests based on capacity, priority, and fairness; this enables priority tiers and scale-to-zero patterns for noninteractive workloads while keeping real-time workloads sensitive to cold-start latency. Source: `raw/2026-06-14-rss-datadog-monitor-llm-routing-with-the-kubernetes-inference-extension-da.md`. confidence: 1 source, last-confirmed 2026-06-14.
- Datadog recommends correlating gateway, EPP, vLLM, GPU, and Kubernetes signals to distinguish routing misconfiguration from real capacity limits; useful metrics include TTFT, KV cache hit/utilization, per-pod queue depth, swapped requests, shedding events, pod restarts, OOMKills, GPU memory, and GPU utilization. Source: `raw/2026-06-14-rss-datadog-monitor-llm-routing-with-the-kubernetes-inference-extension-da.md`. confidence: 1 source, last-confirmed 2026-06-14.
- Stable Static Embedding (SSE) models are described as small static embedding models using token lookup, mean pooling, Separable Dynamic Tanh, and Matryoshka truncation to trade retrieval quality for CPU speed and vector storage footprint. Source: `raw/2026-06-14-web-hugging-face-blog-sse-in-practice-fast-static-embeddings-you-can-train.md`. confidence: 1 community technical source, last-confirmed 2026-06-14.
- Fast-Embedding-MCP-SSE wraps SSE v2 behind an OpenAI-compatible embeddings API, stateless and in-memory semantic search endpoints, and MCP tools for local agent retrieval without a separate vector database. Source: `raw/2026-06-14-web-hugging-face-blog-sse-in-practice-fast-static-embeddings-you-can-train.md`. confidence: 1 source, last-confirmed 2026-06-14.
- Google Colab CLI makes Colab GPU runtimes accessible through terminal commands for provisioning, package install, remote execution, artifact download, notebook logs, and cleanup, making it an agent-consumable compute surface. Source: `raw/2026-06-14-web-google-developers-blog-introducing-the-google-colab-cli-google-develop.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-14.

### Typed entities
- project/spec: Kubernetes Gateway API Inference Extension
- resource: InferencePool
- resource: InferenceObjective
- component: Endpoint Picker / EPP
- component: Body-Based Router / BBR
- filter: Envoy ext_proc
- serving engine: vLLM
- serving engine: NVIDIA Triton Inference Server
- metric: Time to First Token / TTFT
- model family/toolkit: Stable Static Embedding / SSE
- technique: Separable Dynamic Tanh / Separable DyT
- technique: Matryoshka truncation / MRL
- API: OpenAI-compatible embeddings API
- project: Fast-Embedding-MCP-SSE
- CLI: Google Colab CLI

### Explicit relationships
- Inference-aware routing uses serving-state telemetry to select model backends that can respond with lower latency or less redundant computation.
- LoRA adapter-aware routing depends-on adapter residency in GPU memory; static routing causes cold-start penalties when adapters churn.
- Prefix-aware routing depends-on consistent session/context identifiers and fresh KV cache telemetry.
- Flow control complements backend-local queues by centralizing priority, fairness, shedding, and scale-to-zero behavior.
- Static embeddings complement transformer encoders when CPU throughput, local privacy, and small vector footprints matter more than maximum semantic quality.
- MCP retrieval tools can expose local embedding/search capability to agents, but they inherit MCP tool-governance requirements.
- Colab CLI complements local agent workflows by offloading heavy compute without requiring the agent to provision cloud infrastructure directly.

### HoneyDrunk implications
- If HoneyDrunk serves open-weight LLMs, log routing distribution, TTFT, KV cache hit rate, queue depth, adapter churn, GPU memory, and shedding outcomes before tuning routers.
- For background inference, test central queue and scale-to-zero separately from interactive serving; cold model loads can be acceptable for batch jobs and unacceptable for chat.
- Evaluate SSE-style local embeddings for Lore indexes or agent scratch retrieval only against HoneyDrunk queries, with vector dimension, recall, latency, and memory footprint recorded.
- Treat Colab CLI as a convenient experiment runner, not durable production compute; require artifact capture, job cleanup, and budget guardrails.

### Quality notes
- Datadog and Google are vendor-authored. SSE is a community article with benchmark claims that should be reproduced locally before retrieval decisions.

## 2026-06-15 compile additions: local multimodal agents, persistent execution, and agent-native data runtimes

### Source-backed claims
- Google released Gemma 4 12B as a dense multimodal model with a unified encoder-free decoder-only architecture intended to reduce latency and fragmented memory footprints compared with separate vision/audio encoders. Source: `raw/2026-06-15-web-google-developers-blog-gemma-4-12b-the-developer-guide.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-15.
- Google positions Gemma 4 12B for local/offline multimodal agent workflows including ASR, diarization, video understanding, coding, and agentic reasoning, with examples using llama.cpp and OpenCode. Source: `raw/2026-06-15-web-google-developers-blog-gemma-4-12b-the-developer-guide.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-15.
- Google says LiteRT-LM can serve Gemma 4 12B through a local OpenAI-compatible API server using `litert-lm serve`, with stateless prefix caching intended to reduce repeated prefill latency. Source: `raw/2026-06-15-web-google-developers-blog-gemma-4-12b-the-developer-guide.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-15.
- OpenAI's planned Ona acquisition reinforces persistent cloud execution as agent infrastructure: agents need secure environments with tools, systems, context, scoped credentials, and logs over hours or days. Source: `raw/2026-06-15-web-openai-openai-to-acquire-ona.md`; page: [[openai-frontier-models-and-codex-2026]]. confidence: 1 official OpenAI source, last-confirmed 2026-06-15.
- MotherDuck Flights runs agent-created Python ingest jobs against MotherDuck/DuckDB infrastructure and exposes MCP, SQL, and UI control paths. Source: `raw/2026-06-15-web-motherduck-introducing-flights-agent-native-ingest-in-motherduck.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 vendor product source, last-confirmed 2026-06-15.

### Typed entities
- model: Gemma 4 12B
- framework/runtime: LiteRT-LM
- command: `litert-lm serve`
- project: llama.cpp
- tool: OpenCode
- product: Google AI Edge Gallery
- company: Ona
- product: MotherDuck Flights
- concept: encoder-free multimodal architecture
- concept: OpenAI-compatible local API server

### Explicit relationships
- Gemma 4 12B uses a unified decoder-only architecture to reduce dependency on separate modality encoders.
- LiteRT-LM local serving complements agent harnesses by presenting local multimodal models behind an OpenAI-compatible API.
- Persistent agent execution depends-on durable compute environments, credential scoping, and logs, whether hosted by OpenAI/Ona-style infrastructure or self-hosted.
- Agent-native ingest runtimes complement data platforms when agents need to create scheduled code workflows without handling raw secrets.

### HoneyDrunk implications
- Add Gemma 4 12B/LiteRT-LM to the local-model scouting queue for multimodal Lore/artifact inspection only after testing Windows install, hardware fit, latency, memory, and quality on HoneyDrunk tasks.
- Treat local OpenAI-compatible servers as useful harness adapters, but keep model identity, retention, and cost/latency telemetry explicit.
- For scheduled data ingest, compare MotherDuck Flights-style managed Python jobs against simpler repo scripts based on secret handling, logs, versioning, schedule control, and rollback.

### Quality notes
- Google, OpenAI, and MotherDuck sources are vendor-authored. Use as infrastructure scouting evidence; reproduce performance and operational claims locally before adoption.

## 2026-06-16 compile additions: inference economics, inference engineering, tokenizer optimization, and data debugging

### Source-backed claims
- Inference cost analysis from Injuly frames per-user serving cost as a function of GPU memory bandwidth, compute throughput, active parameters, KV-cache size, context length, batching, and user duty cycle; long advertised context windows are not the same as typical active KV-cache usage. Source: `raw/2026-06-16-web-injuly-inference-cost-at-scale-with-napkin-math.md`. confidence: 1 technical blog source, last-confirmed 2026-06-16.
- The same source argues that without KV cache, generation repeats expensive work over prior tokens, while KV caching shifts decode toward memory-bandwidth limits and makes batching/duty-cycle assumptions central to realistic cost estimates. Source: `raw/2026-06-16-web-injuly-inference-cost-at-scale-with-napkin-math.md`. confidence: 1 technical blog source, last-confirmed 2026-06-16.
- ByteByteGo describes production LLM inference as two phases with different bottlenecks: prefill is compute-bound and measured by time to first token, while decode is memory-bandwidth-bound and measured by tokens per second. Source: `raw/2026-06-16-web-bytebytego-a-guide-to-ai-inference-engineering.md`. confidence: 1 technical explainer source, last-confirmed 2026-06-16.
- ByteByteGo groups inference-engineering techniques by that split: batching, prefix caching, quantization, speculative decoding, tensor/expert parallelism, and prefill/decode disaggregation. Source: `raw/2026-06-16-web-bytebytego-a-guide-to-ai-inference-engineering.md`. confidence: 1 technical explainer source, last-confirmed 2026-06-16.
- A.Q. Nichol reports a cutting-plane approach to tokenizer optimization that found provably optimal tokenizers for small/pretokenized settings, but notes limited practical impact because common tokenizers can already be near optimal and held-out generalization may matter more than training-set optimality. Source: `raw/2026-06-16-web-aqnichol-finding-optimal-tokenizers.md`. confidence: 1 research-practice source, last-confirmed 2026-06-16.
- Goodfire introduces predictive data debugging: passing preference data through an interpreted model can predict which behaviors DPO will amplify or suppress before training, trace them to responsible data clusters, and guide filtering or targeted interventions. Source: `raw/2026-06-16-web-goodfire-predictive-data-debugging-reveal-and-shape-what-your-model-learns-before-you-train.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 research/vendor source, last-confirmed 2026-06-16.

### Typed entities
- concept: prefill
- concept: decode
- metric: time to first token / TTFT
- metric: tokens per second / TPS
- technique: KV cache
- technique: prefix caching
- technique: quantization
- technique: speculative decoding
- technique: tensor parallelism
- technique: expert parallelism
- technique: prefill/decode disaggregation
- method: cutting-plane optimization
- method: integer linear programming / ILP
- concept: predictive data debugging
- method: direct preference optimization / DPO
- page: [[agent-evaluation-and-benchmarks]]

### Explicit relationships
- Inference unit economics depends-on workload duty cycle, batch size, median context length, and KV-cache memory pressure, not only advertised GPU FLOPS.
- Prefill and decode have different bottlenecks, so optimization techniques can improve one phase without improving the other.
- Prefix caching depends-on stable shared prompt prefixes; variable content placed before shared content can defeat the cache.
- Tokenizer optimality on training data can contradict held-out robustness or operational simplicity.
- Predictive data debugging complements post-training evals by surfacing likely behavioral changes before the training run.

### HoneyDrunk implications
- For any self-hosted model spike, record TTFT, TPS, active batch size, median context, KV-cache usage, prompt-cache hit rate, duty cycle, and cost per successful task.
- Treat long-context marketing claims as capacity, not expected cost. Use observed HoneyDrunk task traces to size serving.
- Keep tokenizer work as research signal unless HoneyDrunk has a measured tokenization bottleneck.
- If HoneyDrunk trains or tunes models, evaluate data-debugging methods before productionizing preference data changes.

### Quality notes
- Sources are technical blog/research/vendor sources. Use them for modeling and spike design; confirm hardware specs, serving-engine behavior, and task traffic locally.

## 2026-06-20 compile additions: open-weight model and AI data-center infrastructure signals

### Source-backed claims
- Simon Willison reports Z.ai released GLM-5.2 open weights under an MIT license on 2026-06-16; the captured source describes it as a 753B-parameter text-only MoE model with about 40B active parameters and a 1M-token context window. Source: `raw/2026-06-20-web-simon-willison-glm-5-2-is-probably-the-most-powerful-text-only-open-we.md`. confidence: 1 practitioner/model-watch source, last-confirmed 2026-06-20.
- The same source cites Artificial Analysis ranking GLM-5.2 as the leading open-weight model on its Intelligence Index snapshot, while also noting higher output-token use per task than several peer open-weight models; it also reports a high Code Arena WebDev rank despite text-only input. Source: `raw/2026-06-20-web-simon-willison-glm-5-2-is-probably-the-most-powerful-text-only-open-we.md`. confidence: 1 source with third-party benchmark references, last-confirmed 2026-06-20.
- System Design Newsletter's AI data-center explainer frames AI scaling as constrained by power, cooling, space, memory/storage hierarchy, and networking rather than model code alone; GPU compute stalls when data movement, synchronization, or thermal/power limits dominate. Source: `raw/2026-06-20-web-system-design-newsletter-the-secret-architecture-behind-ai-data-center.md`. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-20.
- The same infrastructure source highlights HBM/GPU memory, CPU RAM, NVMe, parallel filesystems, object storage, NVLink, InfiniBand/RoCE, RDMA, GPUDirect, and zero-copy pipelines as the architecture layers that keep large GPU clusters fed. Source: `raw/2026-06-20-web-system-design-newsletter-the-secret-architecture-behind-ai-data-center.md`. confidence: 1 source, last-confirmed 2026-06-20.
- DigitalOcean's Server-Side Tools public preview makes web access, knowledge bases, MCP servers, and coding-agent-like tools available inside DigitalOcean Inference Engine requests, reinforcing that inference infrastructure is expanding upward into tool hosting and agent runtime support. Source: `raw/2026-06-20-web-digitalocean-server-side-tools-are-now-available-for-digitalocean-infe.md`; page: [[ai-agent-harnesses]]. confidence: 1 DigitalOcean source, last-confirmed 2026-06-20.

### Typed entities
- model: GLM-5.2
- company/lab: Z.ai
- architecture: Mixture of Experts / MoE
- benchmark/provider: Artificial Analysis
- benchmark: Code Arena WebDev
- platform: OpenRouter
- hardware: GPU
- memory: HBM
- storage: NVMe
- filesystem: Lustre / GPFS
- network: NVLink
- network: InfiniBand / RoCE
- technique: RDMA
- technique: GPUDirect
- platform: DigitalOcean Inference Engine

### Explicit relationships
- Open-weight model usefulness depends-on context length, active-parameter cost, output-token behavior, hosting availability, license, and benchmark/task fit.
- AI infrastructure performance depends-on feeding GPUs through memory, storage, and networking layers; FLOPS alone do not predict throughput.
- Hosted inference platforms increasingly combine model serving with retrieval/tool execution, blurring the boundary between inference and agent harness.

### HoneyDrunk implications
- Treat GLM-5.2 as a candidate for model scouting only after checking hardware/hosting cost, output-token inflation, license fit, and HoneyDrunk task quality.
- For self-hosted or rented GPU work, record power/cooling constraints, memory bandwidth, storage tier, network topology, and synchronization overhead; model selection alone is insufficient.
- When comparing inference providers, include tool-hosting trust boundaries and per-tool billing, not just token price.

### Quality notes
- Simon Willison is a strong model-watching source but not a local benchmark. System Design Newsletter is explanatory and partly teaser/paywalled. DigitalOcean is vendor-authored.

## 2026-06-21 compile additions: GLM-5.2 official long-horizon source and XR agent infrastructure

### Source-backed claims
- Z.AI's Hugging Face article describes GLM-5.2 as a 753B-parameter MoE model with roughly 40B active parameters, a 1M-token context window, coding/agentic benchmark positioning, effort controls, and architecture changes such as IndexShare and MTP/KV sharing. Source: `raw/2026-06-21-web-z-ai-hugging-face-glm-5-2-built-for-long-horizon-tasks.md`. confidence: 1 vendor/model-release source, last-confirmed 2026-06-21.
- The same source frames GLM-5.2 training and evaluation around long-horizon coding, tool use, agentic RL, rollout infrastructure, anti-hacking controls, and large-context serving optimizations. Source: `raw/2026-06-21-web-z-ai-hugging-face-glm-5-2-built-for-long-horizon-tasks.md`. confidence: 1 source, last-confirmed 2026-06-21.
- NVIDIA XR AI positions AR glasses and XR devices as agent clients that combine real-time vision, voice interaction, GPU-accelerated AI services, enterprise data access, and tool integration. Source: `raw/2026-06-21-web-nvidia-building-ai-agents-for-ar-glasses-and-xr-devices-with-nvidia-xr.md`. confidence: 1 vendor developer source, last-confirmed 2026-06-21.

### Typed entities
- model: GLM-5.2
- organization: Z.AI
- architecture: Mixture of Experts / MoE
- technique: IndexShare
- technique: MTP / multi-token prediction
- technique: KV sharing
- concept: agentic RL
- control: anti-hacking module
- platform: NVIDIA XR AI
- device class: AR glasses / XR

### Explicit relationships
- GLM-5.2 reinforces that open-weight model competitiveness depends-on architecture, serving infrastructure, context length, effort controls, and anti-reward-hacking evaluation, not only parameter count.
- Long-context serving depends-on KV-cache capacity, cache transfer, scheduling, and CPU/GPU pipeline efficiency.
- XR agent infrastructure depends-on low-latency multimodal inference and tool/data access under device privacy constraints.

### HoneyDrunk implications
- Keep GLM-5.2 on the model scouting queue, but benchmark output-token use, latency, cost, context behavior, and task quality on HoneyDrunk work before routing changes.
- For any agentic-RL or benchmark work, inspect anti-hacking controls; reward gaming can corrupt both training and eval evidence.
- XR/AR agents are future-client scouting only until HoneyDrunk has a concrete device/workflow use case.

### Quality notes
- Z.AI and NVIDIA are vendor sources. Treat benchmark claims as candidate-selection evidence, not local proof.

## 2026-06-28 compile additions: HF Jobs vLLM serving

### Source-backed claims
- Hugging Face describes `hf jobs run` with `--expose` as a way to launch an OpenAI-compatible vLLM server on HF Jobs infrastructure using a container image, selected GPU flavor, and pay-per-second/minute job billing. Source: `raw/2026-06-28-rss-hugging-face-blog-run-a-vllm-server-on-hf-jobs-in-one-command.md`. confidence: 1 Hugging Face source, last-confirmed 2026-06-28.
- The HF Jobs source says exposed job ports require an HF token with read access to the job namespace; the exposed URL is not a public unauthenticated endpoint. Source: `raw/2026-06-28-rss-hugging-face-blog-run-a-vllm-server-on-hf-jobs-in-one-command.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The source distinguishes HF Jobs from Inference Endpoints: Jobs provide container-level flexibility for experiments, evals, batch generation, and model trials, while Inference Endpoints are the managed production-oriented path with finer access controls and scale-to-zero. Source: `raw/2026-06-28-rss-hugging-face-blog-run-a-vllm-server-on-hf-jobs-in-one-command.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The same source shows larger vLLM models may require GPU flavors, tensor parallelism, context-length caps, concurrent-sequence caps, and tool-calling flags to stay inside memory and agent-harness needs. Source: `raw/2026-06-28-rss-hugging-face-blog-run-a-vllm-server-on-hf-jobs-in-one-command.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- platform: Hugging Face Jobs
- command: `hf jobs run`
- command: `hf jobs cancel`
- server: vLLM OpenAI-compatible server
- container image: `vllm/vllm-openai`
- auth token: Hugging Face token
- product: Hugging Face Inference Endpoints
- model: Qwen/Qwen3-4B
- model: Qwen/Qwen3.5-122B-A10B
- concept: tensor parallelism

### Explicit relationships
- HF Jobs exposes model-serving as a short-lived container job rather than a durable managed endpoint.
- OpenAI-compatible vLLM servers complement local agent harnesses by letting clients reuse OpenAI API adapters against rented GPUs.
- Token-gated job URLs reduce accidental public exposure but do not supersede gateway, audit, or fine-grained authorization for shared services.
- Inference Endpoints supersede Jobs when scale-to-zero, managed production operations, or public/protected endpoint modes matter more than raw container flexibility.

### HoneyDrunk implications
- Use HF Jobs for temporary model evals or batch runs where exact image/flags/hardware matter and cleanup is explicit.
- Record job ID, model, hardware flavor, timeout, exposed URL, token scope, cost per hour, and cleanup command in run summaries.
- For coding-agent backends, verify tool-call parser behavior, latency, output quality, spend limits, and prompt/data retention before routing real HoneyDrunk work.

### Quality notes
- Hugging Face source is official product guidance. Hardware prices, model flags, and availability are time-sensitive and should be checked at run time.

## 2026-06-29 and 2026-07-03 compile additions: custom inference silicon and container compute

### Source-backed claims
- OpenAI's Jalapeno announcement frames custom inference silicon as part of a full-stack compute platform spanning chip architecture, kernels, memory systems, networking, scheduling, deployment systems, and product experience. Source: `raw/2026-06-29-rss-tldr-ai-jalape-o-openai-s-new-chip-7-minute-read.md`; page: [[openai-frontier-models-and-codex-2026]]. confidence: 1 OpenAI source, last-confirmed 2026-06-29.
- Nathan Lambert's GLM-5.2 analysis argues that GLM-5.2 crossed a practical open-weight coding-agent threshold in harnesses like Claude Code, creating open-model pricing pressure and policy questions around increasingly capable open weights. Source: `raw/2026-06-29-rss-tldr-ai-glm-5-2-is-the-step-change-for-open-agents-11-minute-read.md`. confidence: 1 practitioner/model-watching source, last-confirmed 2026-06-29.
- Vercel's Dockerfile-on-Vercel source says `Dockerfile.vercel` services can build, store, deploy, and autoscale HTTP containers on Fluid compute with preview deployments, logs/traces/metrics, optimized boot images, stateless process assumptions, and pay-for-active-CPU billing. Source: `raw/2026-07-03-web-vercel-run-any-dockerfile-on-vercel.md`. confidence: 1 Vercel product source, last-confirmed 2026-07-03.
- Vercel says containers must listen on `$PORT`, defaulting to 80, and should keep persistent state in backing services; durable storage attached to containers is future work in the captured source. Source: `raw/2026-07-03-web-vercel-run-any-dockerfile-on-vercel.md`. confidence: 1 source, last-confirmed 2026-07-03.

### Typed entities
- chip/platform: Jalapeno
- model: GLM-5.2
- concept: open-weight coding agent
- platform: Vercel Fluid compute
- file: `Dockerfile.vercel`
- concept: optimized boot image
- variable: `$PORT`
- concept: active CPU pricing

### Explicit relationships
- Custom AI silicon complements frontier-model serving by reducing inference cost, latency, and reliability bottlenecks.
- Open-weight model adoption depends-on harness fit, hosting cost, security posture, and regulatory/policy comfort, not benchmark deltas alone.
- Container-on-serverless platforms complement framework detection when a service needs system libraries or exact runtime packaging.
- Stateless container scaling depends-on externalized durable state and startup behavior.

### HoneyDrunk implications
- For agent/service prototypes, Vercel containers are a candidate only when stateless HTTP behavior, cost, and platform constraints fit the workload.
- Keep GLM-5.2 in benchmark queues for long-horizon coding, Lore, and security tasks, but compare it against current closed models with the same harness and scoring.
- Keep AI hardware announcements separate from procurement decisions until performance, pricing, availability, and provider lock-in are concrete.

### Quality notes
- Vendor product sources. Verify current platform limits, pricing, cold-start behavior, and private-network support before implementation.

## 2026-07-05 compile additions: Anthropic chip discussions and provisional Meta benchmark claims

### Source-backed claims
- TechCrunch/The Information reporting says Anthropic has discussed a possible custom AI chip collaboration with Samsung, while Anthropic publicly emphasized that a diversified hardware stack across Google, Amazon, and Nvidia remains central to its compute strategy. Source: `raw/2026-07-05-rss-tldr-ai-anthropic-exploring-a-samsung-chip-partnership-2-minute-read.md`. confidence: 1 secondary news source, last-confirmed 2026-07-05.
- The same source frames AI-lab custom silicon as a response to compute shortages, task-specific efficiency, and partial independence from Nvidia, with OpenAI/Broadcom Jalapeno cited as nearby competitive context. Source: `raw/2026-07-05-rss-tldr-ai-anthropic-exploring-a-samsung-chip-partnership-2-minute-read.md`; page: [[openai-frontier-models-and-codex-2026]]. confidence: 1 source, last-confirmed 2026-07-05.
- LetsDataScience/Business Insider reporting says Meta's AI chief claimed internally that the unreleased Watermelon model had caught up with GPT-5.5 on unspecified benchmarks, while the article explicitly treats the claim as single-sourced and not reproducible public evaluation evidence. Source: `raw/2026-07-05-rss-tldr-ai-meta-s-watermelon-matches-gpt-5-5-benchmarks-3-minute-read.md`. confidence: 1 secondary/aggregated source, last-confirmed 2026-07-05.
- The Watermelon source says the more decision-useful signal is Meta's reported compute-scaling trajectory, not the unverified parity claim. Source: `raw/2026-07-05-rss-tldr-ai-meta-s-watermelon-matches-gpt-5-5-benchmarks-3-minute-read.md`. confidence: 1 source, last-confirmed 2026-07-05.

### Typed entities
- company: Anthropic
- company: Samsung
- company: Nvidia
- company: Google
- company: Amazon
- company: Meta
- model codename: Watermelon
- model codename: Muse Spark / Avocado
- model/reporting target: GPT-5.5
- concept: custom AI silicon
- concept: internal benchmark claim

### Explicit relationships
- AI-lab model roadmaps depend-on compute supply, custom silicon options, cloud partnerships, and inference efficiency.
- Custom AI silicon complements diversified cloud hardware but does not supersede public performance, cost, availability, or lock-in evidence.
- Internal benchmark claims contradict procurement-grade model evidence until model cards, benchmark methodology, and independent evals are public.

### HoneyDrunk implications
- Keep provider fallback paths because model access and cost may be shaped by provider-specific hardware supply.
- Treat unreleased-model parity claims as scouting only; do not change HoneyDrunk model routing until public access and local evals exist.

### Quality notes
- Both sources are secondary reporting/aggregation. No model or hardware procurement decisions should rely on these claims without primary docs and local benchmarks.

## 2026-07-07 compile additions: data sovereignty and distributed cloud-native control

### Source-backed claims
- CNCF's data-sovereignty source argues that sovereignty is jurisdictional control rather than simple data residency: region placement can keep data local while parent-company legal obligations may still create external access risk. Source: `raw/2026-07-07-web-how-data-sovereignty-is-changing-cloud-native-infrastructure-design.md`; page: [[cloud-sovereignty-and-platform-governance]]. confidence: 1 CNCF blog/practice source, last-confirmed 2026-07-07.
- The source frames Kubernetes, OpenStack, GitOps, policy-as-code, OPA/Gatekeeper, Kyverno, SBOMs, image signing, and local reconciliation as a pattern for sovereign platforms where compliance becomes enforceable platform behavior. Source: `raw/2026-07-07-web-how-data-sovereignty-is-changing-cloud-native-infrastructure-design.md`. confidence: 1 source, last-confirmed 2026-07-07.
- The source says AI training and federated learning are increasingly evaluated through the same sovereignty lens as data, because training can happen where data resides while only aggregated updates cross jurisdictional boundaries. Source: `raw/2026-07-07-web-how-data-sovereignty-is-changing-cloud-native-infrastructure-design.md`. confidence: 1 source, last-confirmed 2026-07-07.

### Typed entities
- concept: data sovereignty
- law/framework: U.S. CLOUD Act
- proposed framework: EU Cloud and AI Development Act / CADA
- platform: Kubernetes
- platform: OpenStack
- practice: GitOps
- policy engine: OPA/Gatekeeper
- policy engine: Kyverno
- concept: federated learning

### Explicit relationships
- Data sovereignty depends-on jurisdictional control, operational control, supply-chain transparency, portability, and resilience, not only cloud region.
- Kubernetes policy enforcement complements OpenStack sovereign infrastructure by joining workload placement policy to operator-controlled compute/storage/network/identity.
- GitOps complements sovereignty by making per-jurisdiction desired state reviewed, local, auditable, and continuously reconciled.
- Federated learning complements sovereign AI because it can keep training data local while sharing only approved model updates.

### HoneyDrunk implications
- If HoneyDrunk handles regulated customer or AI-training data, classify controls by residency, jurisdiction, operator access, supply chain, portability, and audit evidence.
- Treat "hosted in region X" as insufficient evidence for sovereignty-sensitive workloads unless legal/control-plane ownership and support access are also reviewed.
- Keep platform policy-as-code and GitOps provenance in mind before moving sensitive workloads to managed services that centralize control outside the required jurisdiction.

### Quality notes
- CNCF blog is practice guidance and regulatory interpretation; verify legal obligations with counsel before applying to customer commitments.

## 2026-07-08 compile additions: AMD training fault tolerance, local GLM-scale hardware, and Hy3

### Source-backed claims
- PyTorch's Monarch-on-ROCm source describes single-controller distributed training on AMD Instinct GPUs using an actor runtime, process mesh abstraction, supervision tree, tensor sharding, RDMA, RCCL/NCCL integration, and support for SLURM, Kubernetes, and SkyPilot. Source: `raw/2026-07-08-rss-tldr-ai-bringing-pytorch-monarch-to-amd-gpus-single-controller-distrib.md`. confidence: 1 PyTorch/AMD source, last-confirmed 2026-07-08.
- The source reports Monarch integrated with TorchTitan and TorchFT to recover from node/GPU failures through local restart, peer checkpoint transfer, quorum coordination, and continued training by healthy replicas rather than full job restart from global checkpoints. Source: `raw/2026-07-08-rss-tldr-ai-bringing-pytorch-monarch-to-amd-gpus-single-controller-distrib.md`. confidence: 1 source, last-confirmed 2026-07-08.
- The same source reports validation on 16-node MI300 and 32-node MI355 AMD clusters with injected failures while training continued and loss convergence remained smooth; treat as vendor/project benchmark evidence until reproduced. Source: `raw/2026-07-08-rss-tldr-ai-bringing-pytorch-monarch-to-amd-gpus-single-controller-distrib.md`. confidence: 1 project/vendor benchmark source, last-confirmed 2026-07-08.
- James O'Beirne's local LLM guide documents a 4x RTX PRO 6000, 384GB VRAM, PCIe Gen4 switch setup for running very large local models, with BIOS, kernel, ACS, P2P, power-cap, model-weight storage, and Docker runner considerations. Source: `raw/2026-07-08-rss-tldr-ai-jamesob-s-guide-to-running-sota-llms-locally-12-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 practitioner source, last-confirmed 2026-07-08.
- Simon Willison reports Tencent Hy3 as an Apache-2.0 295B-parameter MoE model with 21B active parameters, 3.8B MTP layer parameters, 256K context, 598GB full weights, and a 300GB FP8 quantized variant; treat as model-watch evidence. Source: `raw/2026-07-08-rss-tldr-ai-hy3-1-minute-read.md`. confidence: 1 model-watch source, last-confirmed 2026-07-08.

### Typed entities
- runtime/project: PyTorch Monarch
- framework: TorchTitan
- framework: TorchFT
- hardware: AMD Instinct MI300 / MI355
- software stack: ROCm
- collective library: RCCL
- pattern: actor runtime
- pattern: process mesh
- pattern: supervision tree
- pattern: quorum allreduce
- model: GLM-5.2-Int8Mix-NVFP4-REAP-594B
- model: Tencent Hy3
- hardware: RTX PRO 6000 Blackwell Workstation
- interconnect: PCIe Gen4 switch
- concept: local SOTA LLM rig

### Explicit relationships
- Large-scale training reliability depends-on fault isolation, local restart, quorum coordination, peer state transfer, and elastic worker recovery, not only periodic global checkpoints.
- ROCm support complements CUDA-only distributed runtimes by making AMD GPU clusters viable for advanced fault-tolerant training workflows.
- Local SOTA model serving depends-on VRAM, P2P topology, kernel/BIOS configuration, power budget, storage, and serving-container discipline.
- Hy3 complements the open-weight MoE watchlist but does not supersede local evals, hosting cost checks, or license review.

### HoneyDrunk implications
- If HoneyDrunk ever runs distributed training, evaluate fault-tolerance architecture as early as scaling efficiency; wasted checkpoint intervals and idle clusters are cost drivers.
- For local high-end LLM hardware, require a real workload/cost case before procurement. Operator complexity, power, cooling, Linux/NVIDIA tuning, and model churn can dominate the value.
- Keep Hy3 on the scouting list for open-weight model comparisons, but benchmark against HoneyDrunk tasks and hosting constraints before routing changes.

### Quality notes
- PyTorch/AMD and Tencent/Willison sources are current model/infrastructure signals but require live verification for hardware availability, prices, runtime support, model license terms, and benchmark transferability.

## 2026-08-12 compile additions: multimodal plugin stack and AI infrastructure market watch

### Source-backed claims
- Qwen-MM-Plugins positions Qwen-family multimodal capabilities as installable agent skills and optional MCP servers for image, video, document, code/data, 3D, search, video-memory, video-editing, Blender, FreeCAD, and education workflows. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-08-12.
- The Qwen-MM-Plugins source claims some core local processing works without an API key while other capabilities depend on external APIs, search providers, local binaries, and DCC applications; this makes environment shape part of capability assessment. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 README source, last-confirmed 2026-08-12.
- Fowler's August 4 fragments mention market commentary around AI infrastructure financing and memory-stock exposure; the captured source is useful as market-watch context but does not establish a technical adoption decision. Source: `raw/2026-08-12-rss-martin-fowler-fragments-august-4.md`. confidence: 1 practitioner/curator source, last-confirmed 2026-08-12.

### Typed entities
- project: Qwen-MM-Plugins
- model family: Qwen
- capability: multimodal local processing
- capability: API-backed multimodal inference
- capability: reverse image search
- application: Blender
- application: FreeCAD
- concept: AI infrastructure financing
- concept: memory-chip supply exposure

### Explicit relationships
- Multimodal plugin stacks depend-on both model capability and host environment: local binaries, DCC installs, API keys, search providers, and shared config.
- Agent multimodality complements local/open model strategy but does not supersede security review of executable plugins.
- AI infrastructure market commentary is a weak signal for capacity planning unless paired with primary pricing, availability, and workload data.

### HoneyDrunk implications
- Treat Qwen-MM-Plugins as scouting material for multimodal local-agent workflows; run security/install review before any global setup.
- Keep market/infrastructure commentary separate from technical routing decisions unless HoneyDrunk has workload, cost, and availability data.

### Quality notes
- README and commentary sources are not enough for procurement or routing decisions. Promote only after local install, security, license, and task-quality validation.

## 2026-08-13 compile additions: Muse Glimmer local multimodal model

### Source-backed claims
- Hugging Face's Muse Glimmer source presents Meta Muse Glimmer as a 30B-parameter Apache-2.0 multimodal model with a 2B vision encoder, 28B text decoder, local/private deployment positioning, and day-0 support across Transformers, llama.cpp, vLLM, Inference Endpoints, and related tooling. Source: `raw/2026-08-13-web-meta-is-back-with-muse-glimmer-local-agentic-multimodal-and-open-sourc.md`. confidence: 1 Hugging Face blog/source source, last-confirmed 2026-08-13.
- The model supports text, image, video-without-audio, multimodal tool calling, open-ended object detection, speculative decoding through a DFlash drafter, GGUF/llama.cpp serving, and OpenAI-compatible hosted endpoints. Source: `raw/2026-08-13-web-meta-is-back-with-muse-glimmer-local-agentic-multimodal-and-open-sourc.md`. confidence: 1 source, last-confirmed 2026-08-13.
- The source includes benchmark claims across agentic, coding, multimodal, safety, and reasoning tasks; treat the numbers as vendor/model-release evidence until reproduced with HoneyDrunk harnesses. Source: `raw/2026-08-13-web-meta-is-back-with-muse-glimmer-local-agentic-multimodal-and-open-sourc.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 source with local-validation caveat, last-confirmed 2026-08-13.

### Typed entities
- model: Muse Glimmer 30B
- company: Meta
- organization/platform: Hugging Face
- license: Apache 2.0
- runtime: Transformers
- runtime: llama.cpp
- runtime: vLLM
- service: Hugging Face Inference Endpoints
- technique: DFlash speculative decoding
- artifact: GGUF quantization

### Explicit relationships
- Muse Glimmer complements local/open model strategy by combining multimodal inputs, coding-agent use, and OpenAI-compatible deployment paths.
- DFlash speculative decoding complements serving performance but depends-on additional memory and correctness validation.
- Hosted Inference Endpoints and local llama.cpp serving provide different trust, cost, latency, and operations boundaries for the same model family.

### HoneyDrunk implications
- Add Muse Glimmer to local/open multimodal model eval queues only after checking license, exact model availability, hardware needs, tool-call behavior, safety posture, and endpoint cost.
- For private image/video/code workflows, compare local GGUF serving against managed endpoints with the same prompts, tools, and validation harness before routing work.

### Quality notes
- Hugging Face source is useful release evidence but includes benchmark and demo positioning. Do not change routing without local evals.

## 2026-08-17 compile additions: Kimi K3 routing and local model workstations

### Source-backed claims
- Thoughtworks frames Moonshot AI's Kimi K3 as a frontier-capable open-weight MoE model that pressures single-vendor LLM architectures toward multi-model routing, especially where token cost, data sovereignty, and control matter. Source: `raw/2026-08-17-rss-thoughtworks-insights-kimi-k3-are-we-entering-a-new-multi-model-era.md`; page: [[github-copilot-and-app-token-changes]]. confidence: 1 Thoughtworks strategy source, last-confirmed 2026-08-17.
- The same source describes a heterogeneous agentic stack pattern: cheap/fast models for intake and formatting, with complex reasoning or coding routed to self-hosted or locally operated open-weight models when the workload justifies operational cost. Source: `raw/2026-08-17-rss-thoughtworks-insights-kimi-k3-are-we-entering-a-new-multi-model-era.md`. confidence: 1 source, last-confirmed 2026-08-17.
- Thoughtworks also warns that open-weight deployment removes vendor refusal mechanisms and shifts guardrail responsibility to the application, network, sandboxing, RBAC, fine-tuning, and monitoring layers. Source: `raw/2026-08-17-rss-thoughtworks-insights-kimi-k3-are-we-entering-a-new-multi-model-era.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-17.
- Unsloth positions its desktop/studio/core stack as local run, fine-tune, RAG, OpenAI-compatible serving, MCP, and agent-bridge tooling for models including Kimi K3 and other open/local models. Source: `raw/2026-08-17-rss-tldr-devops-unsloth-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-08-17.
- The Unsloth README says remote access can expose local model servers over LAN or Cloudflare HTTPS tunnels and warns that anyone with the link and API key can use server-side tools, including code execution, unless tools are disabled. Source: `raw/2026-08-17-rss-tldr-devops-unsloth-github-repo.md`; page: [[ai-coding-agent-security]]. confidence: 1 README source, last-confirmed 2026-08-17.

### Typed entities
- model: Kimi K3
- company/lab: Moonshot AI
- pattern: multi-model routing
- product/project: Unsloth
- product: Unsloth Desktop
- product: Unsloth Studio
- package/runtime: Unsloth Core
- protocol/API: OpenAI-compatible API
- protocol/tooling: Model Context Protocol
- service/path: Cloudflare HTTPS tunnel
- concept: local model workstation

### Explicit relationships
- Kimi K3 complements proprietary frontier APIs by creating an open-weight option for long-context coding and agentic workloads.
- Multi-model routing depends-on cost, latency, quality, data-governance, guardrail, and hosting telemetry rather than a static preferred model.
- Open-weight self-hosting supersedes vendor-hosted refusal mechanisms only when application-layer security, sandboxing, identity, and monitoring are in place.
- Unsloth uses local serving and compatibility APIs to connect local/open models to coding agents such as Codex, Claude Code, and OpenClaw.
- Public tunnel access expands the trust boundary of a local model server and depends-on API-key custody, tool disabling, egress policy, and audit.

### HoneyDrunk implications
- Add Kimi K3 and Unsloth-backed local serving to the model-evaluation watchlist, but benchmark against HoneyDrunk coding, Lore, security-review, and multimodal tasks before routing real work.
- For local model workstations, document hardware, model quantization, API compatibility, tool-calling behavior, cost, latency, network exposure, and cleanup.
- Do not expose local model servers with code-execution tools over public tunnels unless API keys, network scope, server-side tools, and audit evidence are explicitly controlled.

### Quality notes
- Thoughtworks is architecture strategy evidence, not a benchmark. Unsloth is README/project-authored evidence. Verify current model availability, license terms, hardware support, tunnel behavior, and security defaults before adoption.

## 2026-08-20 compile additions: Miles post-training and Inkling model architecture

### Source-backed claims
- Miles v0.1 is presented as a full-stack production post-training system built around asynchronous RL loops with SGLang rollout engines, isolated agentic environments, trainer backends, and optimized weight synchronization. Source: `raw/2026-08-20-rss-tldr-ai-miles-v0-1-production-level-post-training-20-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 project/ecosystem source, last-confirmed 2026-08-20.
- Miles supports agentic rollouts with multi-turn sessions, tool execution, sandboxed environments, token-faithful trajectory capture through Token-In-Token-Out, rollout routing replay for MoE training, low-precision recipes, CPU/NVMe optimizer offload, P2P/delta weight updates, LoRA RL, on-policy distillation, diffusion RL, and NVIDIA/AMD GPU support. Source: `raw/2026-08-20-rss-tldr-ai-miles-v0-1-production-level-post-training-20-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-20.
- ByteByteGo's Inkling architecture explainer reports Thinking Machines' open-weights Inkling model as a 975B-parameter sparse MoE with roughly 41B active parameters, a one-million-token context design mixing sliding-window and full-attention layers, relative position encoding, image/audio support without large separately pretrained encoders, and trained reasoning-effort control. Source: `raw/2026-08-20-rss-tldr-ai-the-new-american-ai-model-designed-to-be-customized-26-minute-.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 secondary architecture explainer citing public sources, last-confirmed 2026-08-20.
- The Inkling explainer says the Apache-2.0 weights and quantized checkpoint lower customization barriers relative to closed models, but training data, training code, and exact recipe remain private and safety behavior can change when users retrain the model. Source: `raw/2026-08-20-rss-tldr-ai-the-new-american-ai-model-designed-to-be-customized-26-minute-.md`; page: [[ai-coding-agent-security]]. confidence: 1 secondary source, last-confirmed 2026-08-20.

### Typed entities
- platform/framework: Miles v0.1
- inference engine: SGLang
- technique: fully asynchronous RL
- technique: Token-In-Token-Out / TITO
- technique: Rollout Routing Replay / R3
- training backend: NVIDIA Megatron-LM
- training backend: PyTorch FSDP
- hardware: NVIDIA GB300
- hardware/platform: AMD ROCm
- model: Inkling
- company/lab: Thinking Machines
- architecture: mixture of experts / MoE
- license: Apache 2.0
- setting: reasoning effort

### Explicit relationships
- Agentic post-training depends-on rollout, environment, reward, trainer, and weight-sync systems working as one loop.
- Token-faithful trajectory capture complements RL correctness because parsing/tool/chat-template reserialization can otherwise change the training context.
- Open-weight MoE models complement local/custom model strategy but do not supersede application guardrails or local evals.
- Reasoning-effort controls turn benchmark scores into token/cost/quality curves rather than a single fixed model property.

### HoneyDrunk implications
- Treat Miles as infrastructure-watch material for agentic RL, not an adoption target, unless HoneyDrunk has model-training needs, hardware, and verifier environments.
- For local/open model routing, add Inkling to the watchlist only after verifying primary model card details, license, hardware floor, serving support, tool-call behavior, and safety/guardrail posture.
- If HoneyDrunk compares reasoning models, record effort settings and token limits as first-class eval variables.

### Quality notes
- Miles is project/ecosystem-authored. Inkling source is a secondary explainer via TLDR; verify against Thinking Machines primary model card/docs before procurement or routing decisions.

## 2026-08-21 compile additions: cheaper AI creation modes as access infrastructure

### Source-backed claims
- Replit says Free Mode is powered by OpenAI GPT-5.6 Luna and lets Core subscribers create up to 30x more than before for everyday tasks, with usage limits that reset every five hours and higher limits for Pro users. Source: `raw/2026-08-21-rss-tldr-ai-replit-introduces-free-mode-4-minute-read.md`; page: [[ai-assisted-software-practice]]. confidence: 1 vendor/product source, last-confirmed 2026-08-21.
- The source positions Replit's mode routing as an access/cost layer: Free Mode for fast everyday tasks, Power Mode as the renamed cost-optimized mode for everyday agent work, and Max Mode for larger changes, deeper reasoning, and longer builds. Source: `raw/2026-08-21-rss-tldr-ai-replit-introduces-free-mode-4-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-21.

### Typed entities
- product: Replit Agent
- mode: Free Mode
- mode: Power Mode
- mode: Max Mode
- model: GPT-5.6 Luna
- control: usage-limit reset
- concept: task-to-mode routing

### Explicit relationships
- AI creation access depends-on model cost and mode routing as much as raw model capability.
- Free/cheap modes complement frontier modes when the harness can detect task complexity and escalate deliberately.

### HoneyDrunk implications
- Treat "cheap enough to use freely" as an infrastructure change: it can increase agent volume, review load, and cloud/workspace churn even when per-task model cost drops.
- If HoneyDrunk adopts tiered agent modes, log which mode handled each task so quality, cost, and review burden can be compared.

### Quality notes
- Vendor access and plan claims are time-sensitive. Verify current Replit pricing, data handling, and model routing before adopting the pattern.

## 2026-08-23 compile additions: Muse Video, paged KV memory, and DeepSeek-V4-Pro serving profiles

### Source-backed claims
- TestingCatalog reports early closed-beta access to Meta Muse Video, with 10-second generated videos, native-audio support, strong detail and temporal-consistency claims, and no confirmed public release date. Source: `raw/2026-08-23-rss-tldr-ai-early-outputs-of-muse-video-model-from-meta-3-minute-read.md`; page: [[creative-automation-and-firefly-services]]. confidence: 1 secondary/product-access report, last-confirmed 2026-08-23.
- The Muse Video source says likely distribution paths include Meta AI, the Meta AI app, Meta's Vibes feed, Instagram, Facebook, and potentially Meta Edits, but pricing, limits, and release timing remain unknown. Source: `raw/2026-08-23-rss-tldr-ai-early-outputs-of-muse-video-model-from-meta-3-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.
- The PagedAttention explainer describes PagedAttention as virtual memory for LLM KV cache: fixed-size KV blocks, request block tables, shared physical block pools, and copy-on-write for shared prefixes reduce internal/external fragmentation during inference serving. Source: `raw/2026-08-23-rss-tldr-ai-pagedattention-virtual-memory-for-the-kv-cache-15-minute-read.md`. confidence: 1 educational/practitioner source citing vLLM/SOSP paper, last-confirmed 2026-08-23.
- The PagedAttention source says KV-cache utilization in naive serving can waste most reserved memory, while paged allocation and prefix sharing can substantially increase concurrent requests per GPU without changing model outputs; exact throughput/memory gains need workload validation. Source: `raw/2026-08-23-rss-tldr-ai-pagedattention-virtual-memory-for-the-kv-cache-15-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.
- LMSYS's DeepSeek-V4-Pro serving source argues frontier MoE serving needs multiple measured profiles for prefill, low-latency decode, and high-throughput decode rather than one universal deployment topology. Source: `raw/2026-08-23-rss-tldr-ai-pushing-the-limits-of-serving-deepseek-v4-pro-28-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 engineering source, last-confirmed 2026-08-23.
- The DeepSeek-V4-Pro source reports H20-focused optimizations including Humming MXFP4AFP8, Online C128, PP2/PP4 prefill profiles, PP2-TP8 low-latency decode, DP16/DP32 expert-parallel decode, DSpark speculative decoding, and routing-shape-tuned MoE kernels. Source: `raw/2026-08-23-rss-tldr-ai-pushing-the-limits-of-serving-deepseek-v4-pro-28-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.

### Typed entities
- product/model: Meta Muse Video
- product/model: Muse Image
- product: Meta AI
- product/surface: Vibes
- product: Instagram
- product: Meta Edits
- technique: PagedAttention
- data structure: KV cache
- inference engine: vLLM
- inference engine: SGLang
- technique: copy-on-write prefix sharing
- model: DeepSeek-V4-Pro
- hardware: NVIDIA H20
- hardware: NVIDIA B300
- technique: Humming MXFP4AFP8
- technique: Online C128
- technique: DSpark speculative decoding

### Explicit relationships
- Muse Video complements Meta's open/local multimodal and consumer distribution strategy, but beta access does not supersede public availability, pricing, or rights review.
- PagedAttention uses operating-system-style paging to decouple logical request context from physical KV memory layout.
- Copy-on-write prefix sharing complements PagedAttention when many requests share system prompts or prompt prefixes.
- DeepSeek-V4-Pro serving depends-on workload-specific topology because prefill, latency-sensitive decode, and high-throughput decode bind different resources.
- MoE serving optimization depends-on measured routing skew, communication/computation overlap, KV capacity, and SLO-specific tradeoffs.

### HoneyDrunk implications
- If HoneyDrunk self-hosts LLMs, evaluate KV-cache management, prefix caching, and workload-specific serving profiles before buying more GPU capacity.
- For creative video workflows, treat Muse Video as a scouting signal only; rights, retention, prompt/content policy, audio sync, pricing, and export quality need public-product validation.
- Benchmark serving systems with HoneyDrunk context lengths and concurrency, because hardware peak compute alone is weak evidence for actual agent throughput.

### Quality notes
- Muse Video evidence is a secondary closed-beta report. PagedAttention is educational but cites primary systems work. DeepSeek-V4-Pro serving numbers are engineering-source measurements and should be reproduced before capacity planning.

## 2026-08-26 compile additions: anonymous coding models and fine-tuning decision boundaries

### Source-backed claims
- RuntimeWire reports Ox Alpha reached major coding-agent usage through OpenCode and OpenRouter while the provider, model architecture, knowledge cutoff, and output-limit metadata remained unidentified; the clearest result is demand generated by distribution and price rather than proven model quality. Source: `raw/2026-08-26-rss-tldr-ai-anonymous-ox-alpha-processes-26t-tokens-on-opencode-breaks-ope.md`; page: [[ai-agent-harnesses]]. confidence: 1 secondary/source-backed report, last-confirmed 2026-08-26.
- OpenCode's route reportedly offered zero-day retention and no training use, while OpenRouter's listing reportedly retained prompts and completions but did not use them for training, making endpoint selection a data-governance decision even for the same named model. Source: `raw/2026-08-26-rss-tldr-ai-anonymous-ox-alpha-processes-26t-tokens-on-opencode-breaks-ope.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-26.
- System Design Newsletter's fine-tuning guide frames fine-tuning as behavior specialization rather than reliable factual knowledge injection; prompting, RAG, agents, continued pretraining, and fine-tuning address different failure modes. Source: `raw/2026-08-26-rss-system-design-newsletter-fine-tuning-a-deep-dive.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 newsletter/practitioner source, last-confirmed 2026-08-26.
- The fine-tuning source says useful green flags include recurring structured-output failures, specific voice/persona needs, high steady inference volume, narrow tasks, and data-residency constraints, while red flags include frequently changing facts, insufficient quality data, shifting requirements, prompt sufficiency, and need for instant rollback. Source: `raw/2026-08-26-rss-system-design-newsletter-fine-tuning-a-deep-dive.md`. confidence: 1 source, last-confirmed 2026-08-26.
- The same source warns that training can introduce production failure modes such as overfitting, catastrophic forgetting, and safety degradation, and that chat templates must match the model family because wrong templates can silently degrade responses. Source: `raw/2026-08-26-rss-system-design-newsletter-fine-tuning-a-deep-dive.md`. confidence: 1 source, last-confirmed 2026-08-26.

### Typed entities
- model/provider route: Ox Alpha
- platform: OpenCode
- platform: OpenRouter
- concept: endpoint retention terms
- method: fine-tuning
- method: continued pretraining / CPT
- method: retrieval-augmented generation / RAG
- method: supervised fine-tuning / SFT
- method: RLHF
- method: DPO
- method: ORPO
- method: KTO
- method: GRPO
- technique: LoRA
- technique: QLoRA
- artifact: chat template

### Explicit relationships
- Model-routing decisions depend-on endpoint terms, provider identity, tool-call reliability, cost, context length, and local task quality.
- Fine-tuning complements prompting and RAG when the problem is stable behavior, not current knowledge.
- RAG supersedes fine-tuning for frequently changing facts because retrieval can update without retraining weights.
- Training safety depends-on evaluation before and after tuning because specialization can degrade prior alignment or broader capability.
- Chat-model fine-tuning depends-on the correct chat template; template mismatch can break instruction-role structure without obvious errors.

### HoneyDrunk implications
- Do not treat a free OpenAI-compatible endpoint as safe for proprietary code until provider identity, data handling, retention, training use, and tool-call behavior are confirmed.
- For HoneyDrunk fine-tuning decisions, require a written failure-mode classification: behavior, knowledge, tool access, workflow, or cost. Choose prompt/RAG/agent/fine-tune only after that classification.
- Any fine-tuned model evaluation should include safety regression, format adherence, task accuracy, chat-template validation, and rollback plan.

### Quality notes
- RuntimeWire is secondary reporting over OpenCode/OpenRouter disclosures and issues. System Design Newsletter is practitioner/newsletter evidence and partly paywalled in the captured raw; promote decision framework, not undisclosed implementation details.
## 2026-09-08 compile additions: Apple-silicon local inference for coding agents

### Source-backed claims
- Magnitude is an open-source local inference server for Apple silicon that profiles chip, memory, and bandwidth, estimates model fit and tokens-per-second, ranks models, downloads/tunes them, and serves local models to coding-agent harnesses. Source: `raw/2026-09-08-rss-tldr-devops-magnitude-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-09-08.
- The Magnitude README claims local prompts, files, and models stay on the Mac after download, with no token costs, no API keys, on-demand loading, idle unloading, and Apache 2.0 licensing. Source: `raw/2026-09-08-rss-tldr-devops-magnitude-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-09-08.

### Typed entities
- project: Magnitude
- platform: Apple silicon
- OS requirement: macOS 15+
- license: Apache 2.0
- harnesses: OpenClaw, Codex, Claude Code, OpenCode, Cline

### Explicit relationships
- Local model serving complements cloud LLM routing by reducing external data exposure and per-token cost.
- Local privacy claims depend-on download behavior, telemetry, update checks, model licenses, and actual network use after setup.
- Hardware-aware model routing depends-on measured local throughput and memory pressure, not generic benchmark scores.

### HoneyDrunk implications
- Magnitude is worth a Mac-only scouting spike if HoneyDrunk wants offline coding-agent experiments; verify telemetry, model licenses, quality, and performance before relying on it for sensitive code.

### Quality notes
- README evidence is useful for discovery but not enough for procurement or security approval.

## 2026-09-10 decode megakernel serving pattern

### Sources
- [Cohere: Inside the megakernel serving engine for North Mini Code](../raw/2026-09-10-rss-tldr-ai-inside-the-megakernel-serving-engine-for-north-mini-code-22-mi.md)

### Typed entities
- `company`: Cohere
- `model`: North Mini Code
- `inference pattern`: persistent decode megakernel
- `hardware`: NVIDIA H100
- `serving surface`: OpenAI-compatible endpoint

### Claims
- Cohere reports that North Mini Code uses a single persistent decode megakernel on H100 and claims 1.25x to 1.41x average end-to-end decode throughput over vLLM in its measured setup. confidence: 1 source, last-confirmed 2026-09-10
- The serving engine combines a task-descriptor ABI, fixed warp roles, counter-based cross-SM synchronization, static schedules, local work stealing, continuous batching, paged attention, and an OpenAI-compatible endpoint. confidence: 1 source, last-confirmed 2026-09-10
- Current limitations described by Cohere include decode-only megakernel scope, ordinary PyTorch prefill, no mixed prefill/decode, and batch size currently at 8. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Persistent decode megakernels trade framework dynamism for lower launch overhead and tighter GPU scheduling.
- OpenAI-compatible endpoints complement agent harnesses by reducing adapter work when swapping inference backends.
- Decode throughput claims depend-on workload shape, hardware, batch size, and prefill/decode mix.

### HoneyDrunk implications
- Treat megakernel claims as a signal for future inference architecture, not a procurement decision without local benchmark parity.
- Separate prefill-heavy and decode-heavy workloads when evaluating local or hosted model-serving options.

### Quality notes
- Vendor performance claims are useful but require reproducible benchmarks against HoneyDrunk prompt distributions and hardware constraints.

## 2026-09-15: Cache accounting versus avoided work

### Typed entities

concept: KV cache; concept: token-level auditor; concept: namespace isolation; concept: independent experiment controls.

### Claims and evidence

- Khare's synthetic token-level auditor separates reusable prefixes, engine attestations, observed prompt work, output identity, and evaluator results. Its cases include edits, equal-length different-token inputs, namespace separation, and eviction. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-tldr-ai-a-cache-hit-is-not-proof-that-you-skipped-the-work.md)
- The experiment explicitly does not establish production MLX/vLLM correctness or GPU, latency, or memory savings. A reported hit alone therefore cannot quantify avoided work or realized performance. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-tldr-ai-a-cache-hit-is-not-proof-that-you-skipped-the-work.md)

### Explicit relationships

Cache savings estimates depend-on independent work and performance measurements. This qualifies interpretation of the existing vendor cache-routing reports without refuting their workload-specific results.

### Decision and quality notes

Synthetic experiment summary. Missing measurements remain unknown; neither cached-token counts nor output equality establish speedup. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: What independent controls can distinguish cache hits, actual avoided prompt work, namespace isolation, output correctness, and measured HoneyDrunk latency or cost savings? See [[indexes/gaps]].

## 2026-09-18: Device inference and on-premises platforms are separate choices

### Typed entities

project: Foundry Local; project: Azure Local; project: Azure Arc; project: Kubernetes; concept: device inference; concept: disconnected deployment.

### Claims and evidence

- Microsoft describes Foundry Local 1.2.0 device-runtime updates including multilingual streaming transcription, Linux ARM64, wider cancellation controls, and Windows ML integration. Earlier 1.1 capabilities include embeddings and a Responses API interface; the SDK abstracts model discovery and execution providers. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-foundry-local-edge-deployment.md)
- The separate Foundry Local on Azure Local preview places inference and agent workloads in Arc-managed Kubernetes, with catalog, retrieval, and custom MCP-tool scenarios. This differs operationally from embedding an inference runtime into an application. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-foundry-local-edge-deployment.md)

### Explicit relationships

Application-local inference uses device execution providers; the on-premises preview depends-on a managed Kubernetes platform. Deployment fit depends-on model/device support and tested offline behavior; see [[azure-agent-automation-and-identity]].

### Decision and quality notes

June vendor snapshot, not a refreshed compatibility matrix. Testimonials and internal accuracy figures add no independent benchmark support. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Does the target workload need an embedded device runtime or an on-premises AI platform, and which packaging, model availability, cancellation, and disconnected-operation tests distinguish them? See [[indexes/gaps]].

## 2026-09-18: Versioned adapters across asynchronous training jobs

### Typed entities

project: Hugging Face Jobs; library: TRL; library: vLLM; concept: LoRA; concept: asynchronous GRPO; concept: policy staleness.

### Claims and evidence

- Hugging Face describes separate LoRA trainer and vLLM inference jobs exchanging versioned adapter directories through shared bucket storage. A proxy handles authentication, prefix-aware rollout routing, and adapter-load broadcasts rather than transferring full model weights between jobs. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-huggingface-async-grpo-lora-jobs.md)
- Ongoing rollouts retain their policy version while later requests use newer adapters. The example sizes adapter slots for the allowed staleness window plus replacement overlap; too few slots can evict a policy still serving work. Persistent checkpoints outlive ephemeral jobs. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-huggingface-async-grpo-lora-jobs.md)

### Explicit relationships

Asynchronous training uses versioned adapter exchange; rollout consistency depends-on retained policy versions and storage visibility. Scaling decisions depend-on measured training/generation bottlenecks.

### Decision and quality notes

Vendor experiment tied to specific TRL/vLLM behavior. Pin versions and validate authentication, recovery, and storage consistency; no universal throughput or cost claim is inferred. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which policy-staleness limits, adapter-slot counts, storage visibility checks, authentication controls, and restart tests would qualify asynchronous LoRA training for a HoneyDrunk workload? See [[indexes/gaps]].


## 2026-09-22: Packed GGUF execution depends on the device and kernel path

### Typed entities

library: Transformers; library: ggml; library: kernels; project: llama.cpp; concept: packed GGUF; concept: dequantization fallback; concept: Apple Silicon.

### Claims and evidence

- Hugging Face describes Transformers packed GGUF inference using ggml kernels through the kernels library. The initial path targets Apple Silicon and supported Qwen3.5-family architectures including compatible Qwen3.8 checkpoints, with compatible kernels and development-version Transformers required at publication. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-transformers-packed-gguf-inference-boundaries.md)
- Unsupported kernels can cause dequantization and higher memory use; padded batches remain limited. Published throughput comparisons use different timing conventions, and the authors still recommend llama.cpp when efficient local inference is the primary objective. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-transformers-packed-gguf-inference-boundaries.md)

### Explicit relationships

Packed execution depends-on device, architecture, and kernel support. Fallback can cause a different memory profile; performance comparisons depend-on matched timing protocols.

### Decision and quality notes

Vendor release evidence, not Windows packed-inference support or equal-condition benchmark proof. Record actual kernel selection and fallback before assessing existing Python integration benefits. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which supported device, architecture, kernel, batch shape, and fallback path would a packed-GGUF evaluation use, and can memory/throughput be compared under identical timing conditions? See [[indexes/gaps]].


## 2026-09-26: Container Apps Sandboxes GA retains explicit policy and lifecycle choices

### Typed entities

project: Azure Container Apps Sandboxes; concept: microVM; concept: egress proxy; concept: persistent volume; concept: memory snapshot.

### Claims and evidence

- Microsoft's September 23 announcement describes Container Apps Sandboxes as generally available per-task microVMs with separate Linux kernels. External egress controls can filter destinations, inject credentials outside the guest, and delegate decisions to a webhook; isolation policy and access grants require explicit configuration. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-azure-sandbox-egress-state-and-telemetry.md)
- Disk-only and combined memory/disk snapshots serve different restart needs. Persistent volumes can outlive instance deletion; data disks attach to one sandbox while Blob-backed mounts target shared, read-heavy data. Application and egress telemetry is opt-in per sandbox. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-azure-sandbox-egress-state-and-telemetry.md)
- The captured GA announcement lists Python and TypeScript SDKs with .NET forthcoming. Terraform support and connector integrations retain preview qualifications; core-service GA does not promote every integration to GA. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-azure-sandbox-egress-state-and-telemetry.md)

### Explicit relationships

Sandbox execution uses a separate kernel; credential isolation depends-on external egress enforcement. Lifecycle cleanup depends-on persistent-volume retention. The September GA announcement supersedes the June core-service preview status; see [[ai-coding-agent-security]] for complementary policy controls.

### Decision and quality notes

Official announcement summary, not a conformance or isolation test. Validate allowed destinations, snapshot recovery, persistent-data deletion, opt-in logs, and SDK support before a pilot. June feature details not addressed by this capture remain historical. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which sandbox egress, credential-injection, snapshot recovery, persistent-volume retention, telemetry, and SDK tests qualify isolated HoneyDrunk jobs under the captured GA boundary? See [[indexes/gaps]].


## 2026-09-26: Tokenizer optimization needs output equivalence and realistic cache inputs

### Typed entities

project: Hugging Face; library: tokenizers; concept: Rust release candidate; concept: output-ID hash; concept: thread-local cache; concept: SIMD splitting.

### Claims and evidence

- Hugging Face describes a Rust tokenizers v1 release candidate intended to preserve token IDs and existing APIs while reducing encoding and decoding work. Mechanisms include scratch-memory reuse, batched model calls, thread-local word caches, and SIMD splitting for recognized patterns, with regex fallback for other patterns. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-huggingface-tokenizer-v1-benchmark-contracts.md)
- The benchmark separates vocabulary loading from encoding, verifies output-ID hashes, and distinguishes repeated-document caching from distinct-input streams. Results depend on model family and hardware, exclude Python binding overhead, and include some improvements still planned for 1.0 rather than implemented in the candidate. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-huggingface-tokenizer-v1-benchmark-contracts.md)

### Explicit relationships

Tokenizer adoption depends-on output equivalence and representative end-to-end workload measurement. Benchmark interpretation uses input diversity, cache behavior, and language-binding boundaries. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Maintainer measurements, not independent reproduction. Treat the release candidate and planned work separately; evaluate actual preprocessing paths before adopting a speedup claim. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which tokenizer versions, output-ID checks, diverse corpora, hardware, binding overhead, and cache conditions represent HoneyDrunk preprocessing well enough to qualify the release candidate? See [[indexes/gaps]].


## 2026-09-29: Query-aware inference throughput depends on workload and cache scope

### Typed entities

project: Modal; project: Quail; library: vLLM; concept: analytical query plan; concept: KV eviction; concept: prefill classification; concept: benchmark comparability.

### Claims and evidence

- Modal describes Quail using analytical query plans to optimize repeated LLM filters and joins through cache-aware join ordering, deliberate KV eviction, and pretokenization. Boolean decisions can use one prediction from prefill instead of chat-style multi-token decoding. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-quail-query-aware-inference-cache-tradeoffs.md)
- The billion-token-per-minute result is a favorable multi-join H100 case. Across the released suite, the authors report a 1.84-fold geometric-mean gain over their vLLM baseline and an agent-trace case where Quail loses. Reported limits include GPU-only KV caching and no reuse across query lifetimes. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-quail-query-aware-inference-cache-tradeoffs.md)

### Explicit relationships

Quail scheduling uses future query structure; throughput comparisons depend-on workload, accuracy, and baseline settings. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor-authored benchmark account, not a general interactive-generation rate or reproduced HoneyDrunk cost result. The mechanism is a candidate when an application controls a batch; headline throughput does not establish chat-serving value. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which HoneyDrunk batch workloads, accuracy checks, baseline settings, and cross-query cache needs would make query-aware inference outperform ordinary serving? See [[indexes/gaps]].


## 2026-10-10: Open d1 models classify structured decisions without token generation

### Typed entities

project: Liquid AI; library: d1-3B; library: d1-omni-600M; concept: single-pass decision model; concept: multimodal benchmark.

### Claims and evidence

Liquid AI reports open-weight d1-3B for text/images and experimental d1-omni-600M for text/images or text/audio. These models answer structured questions in one forward pass instead of autoregressive token generation. Reported short-input edge latencies are not long-state or image latencies: the table shows substantially slower 3.4K-token and image cases. No public vision/audio benchmark results or omni speed figures are reported. The example requires model-supplied remote code. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-multimodal-open-d1-decision-models-for-the-edge.md)

### Explicit relationships

d1 structured decisions use single-pass inference; deployment depends-on reviewed model code, input shape, and device-specific measurement. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor release and benchmark only. Open-weight does not establish license suitability, safe remote-code execution, calibration, or medical/robotics fitness. The prose says under 50 ms while its Orin Nano table says 50 ms; use the table value and avoid the blanket wording. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned model/license/code review, device memory/latency, abstention calibration, and held-out multimodal tests qualify HoneyDrunk edge decisions? See [[indexes/gaps]].


## 2026-10-12: GPU time budgets separate occupancy from useful computation

### Typed entities

project: Ai2; concept: hierarchical fair-share; concept: GPU time budget; concept: minimum runtime; concept: preemption; concept: utilization.

### Claims and evidence

- Ai2 describes replacing priority-driven scheduling with hierarchical GPU-time budgets and fair-share over a default seven-day window. Funded jobs receive a protected minimum runtime before possible preemption; unallocated work consumes spare capacity without budget charges and is preemptible immediately. Availability, occupancy, impact, and utilization are distinct measures. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-impactful-scheduling-for-gpu-clusters.md)
- In its reported 30-day rollout, teams received 98% of demand-capped owed time while cluster occupancy stayed at 98%; 18% of delivered time was unallocated. Observed debug-job p90 wait fell from two hours to 30 seconds, distinct from the hand-built simulation's six-hours-to-five-minutes result. The article discloses baseline sample variance, lost volatile interactive state, and possible fragmentation for large jobs. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-impactful-scheduling-for-gpu-clusters.md)

### Explicit relationships

Fair-share scheduling uses budgeted occupancy history; preemption depends-on minimum-runtime and resumability contracts. High occupancy does not establish high GPU utilization.

### Decision and quality notes

First-party operational report, not a transferable performance guarantee. Eight-hour protection caps and planned restorable sessions do not establish safe checkpoint recovery for every workload. Simulated and observed outcomes remain separate. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk workloads need GPU scheduling, and what checkpoint, interactive-state, fragmentation, fairness, and actual-utilization measurements would justify it? See [[indexes/gaps]].


## 2026-10-16: Sparse local-agent model claims need full workload and memory accounting

### Typed entities

project: Liquid AI; project: LFM2.5-24B-A2B; library: vLLM; library: llama.cpp; concept: mixture of experts; concept: local inference.

### Claims and evidence

- Liquid AI describes a reasoning-only model with 24B total parameters, 2B active per token, and a 131K context window. It reports tool/instruction-following strengths with weaker results than some larger comparison models on knowledge and coding tasks; the release benchmarks are vendor-run. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-run-fast-private-agents-on-device-with-lfm2-5-24b-a2b.md)
- The reported 184 tokens/second on M5 Max is a device decode measurement, while over 21K output tokens/second on B300 is high-concurrency throughput. They are different operating points. The source lists local serving integrations but does not establish HoneyDrunk device fit or end-to-end agent reliability. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-run-fast-private-agents-on-device-with-lfm2-5-24b-a2b.md)

### Explicit relationships

Local agents use a model-serving backend and harness; task quality depends-on model, tool policy, and runtime configuration. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor release evidence. Inference: active-parameter count alone does not establish total memory needs, and local inference does not make network tools private. License, quantization, context memory, and actual egress remain unverified. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which model revision/license, quantization, context-memory budget, private-task quality, tool-egress, and end-to-end latency tests qualify a HoneyDrunk local-agent pilot? See [[indexes/gaps]].


## 2026-10-16: MicroVM checkpoints separate local execution from durable publication

### Typed entities

project: DigitalOcean Managed Agents; library: Firecracker; library: PostgreSQL; concept: copy-on-write disk; concept: checkpoint; concept: lazy restore; concept: credential proxy.

### Claims and evidence

- DigitalOcean describes a public-preview architecture using Firecracker/KVM isolation, namespaced networking, metadata leases in PostgreSQL, and content-addressed snapshot artifacts in Spaces. Warm resume uses lazy memory/disk loading; the reported sub-200 ms p50 assumes prepared host/network/cache conditions and is not a cold-import or end-to-end response guarantee. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-building-a-computer-that-can-pause-and-resume-in-milliseconds-inside-t.md)
- Writes enter a private local disk overlay; local acknowledgement can precede remote durability. Checkpointing pauses and seals memory, CPU, and disk state, then execution can resume before artifact publication completes. A checkpoint becomes complete after artifacts publish and metadata commits; it does not roll back external side effects or recreate existing network connections. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-building-a-computer-that-can-pause-and-resume-in-milliseconds-inside-t.md)
- The described service replaces caller-supplied identity headers, authenticates ownership, and uses per-hop mTLS. Optional externally enforced network rules and credential injection can constrain destinations and keep selected provider credentials outside guest memory. Destination allowlisting alone does not authorize each operation, and explicitly supplied environment secrets have different exposure. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-building-a-computer-that-can-pause-and-resume-in-milliseconds-inside-t.md)

### Explicit relationships

Snapshot durability depends-on artifact publication and metadata commit; safe replay depends-on external-operation reconciliation. Proxy credential protection uses host-side policy. See [[distributed-systems-patterns]] and [[ai-coding-agent-security]].

### Decision and quality notes

Detailed vendor architecture, not independent measurements or a HoneyDrunk deployment. Isolation, lease readiness, endpoint health, and durability are distinct properties. Preexisting redaction markers in image URLs remain only in the immutable capture; no secret-like URL material is promoted. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which checkpoint crash-window, external-effect, cold/warm resume, proxy-policy, and credential-exposure tests qualify a HoneyDrunk microVM evaluation? See [[indexes/gaps]].


## 2026-10-25: Vocabulary specialization measures decode cost and preserves decision tokens

### Typed entities

project: Dharma AI; project: VocabX; project: Qwen3-4B; library: vLLM; concept: macro token; concept: cost-weighted vocabulary; concept: LM head; concept: grading decision.

### Claims and evidence

- Dharma AI describes rebuilding subword vocabulary plus budgeted multiword macros using field-dependent token cost, with a statistical estimate for sampled-out candidates. Vocabulary size also affects output-layer work; adding tokens can reduce sequence length while increasing serving cost. The reported 7.4 output/input cost ratio is workload- and hardware-dependent, not a general billing rule. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-specializing-the-vocabulary-of-slms-can-cut-inference-cost-by-77-in-real-applications.md)
- For a Portuguese essay grader, seven tokenizer variants used the same base, training recipe, data, and seed, then 500 requests on an RTX 5090 with vLLM. The selected variant reportedly reduced average response tokens from 350 to 101 and runtime-derived inference cost by 77%, with a composite bench score rising from 0.703 to 0.810. It changes tokenizer/vocabulary and retrains variants; this is not a drop-in change to unchanged deployed weights. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-specializing-the-vocabulary-of-slms-can-cut-inference-cost-by-77-in-real-applications.md)
- A more compact macro fused each grade with its JSON structure and scored 0.689; separating the grade cost two extra tokens per response and improved both measured quality and runtime cost in that experiment. Broader fifteen model/domain comparisons report estimated cost, which is distinct from the grader’s measured runtime-based result. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-specializing-the-vocabulary-of-slms-can-cut-inference-cost-by-77-in-real-applications.md)

### Explicit relationships

VocabX uses cost-weighted vocabulary adaptation; useful compression depends-on preserving task decisions and measuring complete serving behavior. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Author preview of a paper still in preparation/review; detailed tables and methodology are not fully available in this capture. No independent replication, significance estimate, provider invoice savings, retraining amortization, or out-of-domain robustness is established. Title-level savings remain a scoped experimental result. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which specialized workload preserves decision quality and out-of-domain handling while measuring tokenizer retraining, vocabulary memory, batch/context effects, and total serving cost? See [[indexes/gaps]].


## 2026-10-27: Disaggregated KV safety requires rejection propagation and ownership through transfer completion

### Typed entities

project: Cloudflare Workers AI; project: GLM-5.3; library: SGLang; library: Mooncake; concept: KV page lifetime; concept: rejected handoff; concept: deferred release.

### Claims and evidence

- Cloudflare reports 155 cross-request responses for GLM-5.3 prompts exceeding a 681,280-token prefill pool during August 27–September 9, despite an advertised 1,048,576-token window. Rejected requests transferred placeholder state and decode attended over stale pages; successful HTTP streaming and plausible output did not prove request isolation. The provider reports no other hosted model affected and no evidence of deliberate exploitation beyond tests. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-cross-request-kv-cache-exposure-in-the-glm-5-3-workers-ai-model-and-ou.md)
- The account describes enlarging the pool and patching admission/rejection handling before restoration. It separately addresses late RDMA writes, abort confirmations, page offload, and failed transfers with deferred release on both roles and bounded transfer batches. It recommends a build including the relevant fixes, citing SGLang 0.5.22 or later in the captured snapshot. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-cross-request-kv-cache-exposure-in-the-glm-5-3-workers-ai-model-and-ou.md)
- Checksum/canary coverage remains model-dependent; a per-read page-tag prototype had been disabled after reliability issues. Zero-on-release and broader ownership checking are unfinished work in this report. Enabling one detection flag or fitting the nominal context therefore does not prove the whole transfer lifecycle safe. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-cross-request-kv-cache-exposure-in-the-glm-5-3-workers-ai-model-and-ou.md)

### Explicit relationships

Tenant isolation depends-on rejection propagation, page ownership, and transfer completion across nodes. Capacity checking uses actual running-engine metrics. See [[ai-coding-agent-security]] and [[distributed-systems-patterns]].

### Decision and quality notes

Provider incident engineering report; scope, counters, no-exploitation finding, and remediation are reported evidence, not independently reproduced. The release table is more precise than introductory version shorthand. No customer prompt data, marker strings, payload, or reproduction script is copied. Formal verification is future work, not a completed proof. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which inference tests verify actual pool/context capacity, cross-tenant markers, admission failures, abort/disconnect races, late transfers, offload lifetimes, and active checksum coverage for each model? See [[indexes/gaps]].


## 2026-10-28: LFM3 specialization claims require whole-device and task evaluation

### Typed entities

project: Liquid AI; project: LFM3; library: transformers; concept: multimodal model; concept: decision model; concept: edge inference.

### Claims and evidence

- Liquid AI describes six roughly 2B-class text, vision, audio, omni, and decision variants derived from LFM3-1.7B-Base. The backbone mixes convolution, sliding-window attention, and global attention; modality-specific encoders and a speech codec extend the shared model. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-build-specialized-multimodal-models-with-lfm3.md)
- The release offers single-GPU fine-tuning examples and reports model-specific benchmarks, quantized text weights near 1 GB, and a 256K text context window. Weight size is not total runtime memory, and context capacity is not evidence of usable latency on every device. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-build-specialized-multimodal-models-with-lfm3.md)
- The d1 variants answer typed questions with reported calibrated probabilities; the robotics examples separately cover orchestration, navigation, and action chunks. Sample loaders enable remote model code. The release alone does not establish task-specific calibration, safe robot control, or reviewed executable dependencies. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-build-specialized-multimodal-models-with-lfm3.md)

### Explicit relationships

LFM3 variants depend-on a shared backbone and modality adapters; specialization uses task data; deployment depends-on backend, memory, and executable-code trust. See [[robotics-foundation-models-and-embodied-ai]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party model announcement; performance, calibration, and single-GPU claims remain provisional outside the reported setup. Open weights do not establish unrestricted licensing. Do not run sample code or infer HoneyDrunk device acceptance from this ingest. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned LFM3 weights, license, reviewed loader, device memory/latency measurements, and held-out task/calibration tests justify a specific local deployment? See [[indexes/gaps]].


## 2026-11-02: Token sourcing depends on workload quality and utilization

### Typed entities

project: Thoughtworks; project: Agent/works; concept: token sourcing; concept: utilization; concept: workload routing; concept: forecast uncertainty. file: raw/2026-11-02-rss-renting-the-frontier-owning-the-core-ip.md.

### Claims and evidence

- Thoughtworks describes replaying measured gateway traffic across frontier APIs, serverless open-weight serving, managed dedicated inference, and rented GPUs. Workload differentiation, sensitivity, regional constraints, achieved quality, demand shape, and operator capacity determine the proposed mix; a lower listed token price alone does not establish lower task cost. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-renting-the-frontier-owning-the-core-ip.md)
- The account says centralized tiers meter requests, attribute usage and budgets, enforce approved model/region choices, and allow provider changes behind a stable user interface. Dedicated capacity is justified by sustained utilization or isolation needs; bursty interactive use can favor serverless because idle capacity remains a cost. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-renting-the-frontier-owning-the-core-ip.md)
- The 2027/2028 reductions and 70–90% confidence language describe modeled future spend against a do-nothing forecast, not realized savings or a statistical guarantee of budget compliance. The article does not supply enough simulation assumptions and raw traffic to reproduce those projections. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-renting-the-frontier-owning-the-core-ip.md)

### Explicit relationships

Token sourcing uses measured workload traces and depends-on quality thresholds, utilization, operator cost, privacy, and regional controls. See [[cloud-sovereignty-and-platform-governance]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party strategy and services narrative. Regional/legal statements and supplier-information concerns are the author framing, not independently verified legal or contractual conclusions. Open weights do not by themselves guarantee IP rights, privacy, quality, or low cost. Traffic replay must use authorized sanitized data; no procurement, capacity reservation, or model route was changed. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which sanitized workload replay establishes task quality, burst/idle demand, full serving and operations cost, license/privacy constraints, and reproducible forecast sensitivity before changing token sourcing? See [[indexes/gaps]].

## 2026-11-11: BotPsy narrows on-device agent work without establishing autonomous safety

### Typed entities

project: BotPsy-0.8B; project: Qwen3.5-0.8B; library: llama.cpp; concept: on-policy distillation; concept: device-local inference; decision: bounded tool authority. file: raw/2026-11-11-rss-botpsy-on-device-personal-assistant-with-a-sub-billion-parameter-agent.md.

### Claims and evidence

- Tether describes a 0.8B Qwen-based model trained through supervised fine-tuning, three specialist teachers for on-policy distillation, and two RL stages with verifiable rewards. The account targets low-to-medium difficulty tool tasks and links safetensors/GGUF artifacts while also using future-tense release wording. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-botpsy-on-device-personal-assistant-with-a-sub-billion-parameter-agent.md)
- The reported six-benchmark mean rises from 24.7 to 45.0, but the larger Qwen comparator wins Claw-Eval; BotPsy scores only 4.5 on BrowseComp-Plus and 4.1 on banking. These distinct benchmark aggregates do not establish reliable performance for every personal-assistant workflow. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-botpsy-on-device-personal-assistant-with-a-sub-billion-parameter-agent.md)
- Reported unsafe responses remain 21% in automated red-teaming and 31% under prompt injection. English is the recommended language; later-turn accumulation and Hindi/Russian performance are weaker. The source excludes high-stakes and sensitive automated decisions despite broad illustrative application categories. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-botpsy-on-device-personal-assistant-with-a-sub-billion-parameter-agent.md)
- Reasoning-token and turn savings use the common subset all five models solved, with each tokenizer counting its own tokens. That conditional comparison is separate from full-set accuracy and does not measure device latency, energy or total deployment cost. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-botpsy-on-device-personal-assistant-with-a-sub-billion-parameter-agent.md)

### Explicit relationships

BotPsy depends-on Qwen weights and post-training; safe local assistance depends-on tool permissions and data-flow controls beyond model location. See [[agent-evaluation-and-benchmarks]] and [[ai-coding-agent-security]].

### Decision and quality notes

Model-author evaluation, not independent replication. Treat state-of-the-art wording as limited to the tested comparators. Verify artifact availability and actual license text: the capture combines Apache 2.0 language with research/educational intended-use wording. Local inference alone does not prove remote tools or future P2P features keep all data local. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned BotPsy artifacts and license, target-device measurements, multi-turn multilingual tasks and adversarial tool tests establish a safe bounded workload with explicit sensitive-action refusal? See [[indexes/gaps]].


## 2026-11-15: llama.cpp and ggml version library compatibility boundaries

### Typed entities

project: llama.cpp; library: libllama; library: libggml; concept: public C API; concept: ABI compatibility. file: raw/2026-11-15-rss-llama-cpp-v1-0-0-a-stronger-foundation-for-the-local-ai-ecosystem.md.

### Claims and evidence

- The project authors announce llama.cpp and ggml libraries v1.0.0, with API/ABI incompatibilities reflected in major versions. The stated semver table assigns major to public C API breaks, minor to compatible features/backends/model support and patch to fixes without API changes. Backends can be dynamically loaded, making library/plugin compatibility relevant to downstream packaging. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-llama-cpp-v1-0-0-a-stronger-foundation-for-the-local-ai-ecosystem.md)

### Explicit relationships

Local inference uses libllama/libggml and depends-on pinned API/ABI, backend and model support. See [[container-supply-chain-and-compliance]].

### Decision and quality notes

First-party release statement, not a guarantee for every binding, model or hardware combination. Distribution channels and CI expansion are reported intentions/capabilities; no artifact, license, accelerator or performance test was performed. Open question: Which pinned llama.cpp/ggml artifacts, bindings and dynamic backends verify ABI upgrades, model compatibility, provenance and target-device performance? See [[indexes/gaps]].


## 2026-11-19: Spending caps enforce asynchronously and can interrupt products

### Typed entities

project: Cloudflare Spend Management; project: Workers; project: Durable Objects; project: Quicksilver; concept: asynchronous cap; concept: billing cycle; file: raw/2026-11-16-rss-introducing-spend-management-spending-limits-and-alerts-for-cloudflare.md.

### Claims and evidence

- Cloudflare announces a PayGo beta initially for Workers and Durable Objects with alerts and usage-block policies. Blocking pauses billable customer-code invocations, including Worker cron/queue consumers; static assets continue. Raising/removing the cap or a new cycle can resume service. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-introducing-spend-management-spending-limits-and-alerts-for-cloudflare.md)
- Usage aggregation, pending subscription data, allowance/rounding and asynchronous configuration propagation precede local rejection. Under-ten-minute near-real-time visibility is not instantaneous enforcement or a zero-overshoot guarantee. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-introducing-spend-management-spending-limits-and-alerts-for-cloudflare.md)
- AI Gateway budgets cover routed inference requests. Cross-product agent/application attribution and sub-minute enforcement are roadmap items, not the initial Spend Management scope. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-introducing-spend-management-spending-limits-and-alerts-for-cloudflare.md)

### Explicit relationships

Enforcement depends-on metering and asynchronous propagation; product caps can cause outages. See [[distributed-systems-patterns]] and [[ai-agent-harnesses]].

### Decision and quality notes

First-party beta account without an enforcement experiment. Product-wide interruption can affect unrelated applications. No billing policy or notification recipient changed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which budget drill measures observed overshoot, propagation, billing-cycle reset, cron/queue interruption and recovery before relying on a product cap? See [[indexes/gaps]].


## 2026-11-19: Language inference routing changes the provider-key boundary

### Typed entities

project: Hugging Face Inference Providers; project: OpenRouter; concept: provider routing; concept: cache affinity; concept: custom provider key; file: raw/2026-11-17-rss-hugging-face-and-openrouter-join-forces-to-make-open-weight-models-eas.md.

### Claims and evidence

- Hugging Face announces OpenRouter routing for language models with provider failover, provider/fastest/cheapest suffixes and optional stable session-ID cache affinity. Account/organization provider-exclusion settings remain controls. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-hugging-face-and-openrouter-join-forces-to-make-open-weight-models-eas.md)
- Custom provider keys no longer work for language models on this billed route; image/video custom keys remain supported, while image/video/audio retain the non-OpenRouter path. This is a breaking credential/billing boundary despite unchanged client API wording. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-hugging-face-and-openrouter-join-forces-to-make-open-weight-models-eas.md)
- Token shares, price averages, routing gains and model comparisons are dated provider measurements. OpenRouter account linking and more routed tasks are roadmap items rather than shipped scope. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-hugging-face-and-openrouter-join-forces-to-make-open-weight-models-eas.md)

### Explicit relationships

Language inference uses routed providers; permitted destinations/billing depend-on settings and account ownership. See [[distributed-systems-patterns]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party announcement, no request, bill or retention verification. Redacted media paths stay redacted; rankings and prices are not promoted as current advice. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which consented request/billing test verifies custom-key removal, excluded-provider denial, retry destinations, cache affinity and unchanged non-language routing? See [[indexes/gaps]].


### Source interpretation resolution: spending caps

Prior source framing retained (paraphrased): a hard spending limit pauses the product when reached.

superseded-by: [asynchronous cap interpretation](#resolution-2026-11-19-spend-caps); timestamp: 2026-11-19T07:32:28-05:00; reason: The same article details delayed metering, configuration propagation and periodic runtime refresh, narrowing the shorthand.

<a id="resolution-2026-11-19-spend-caps"></a>

Selected interpretation: these product limits interrupt new billable work after asynchronous evaluation and propagation; the capture does not guarantee instantaneous blocking or no overspend. Detailed implementation evidence takes precedence over introductory hard-cap shorthand. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [source](../raw/2026-11-16-rss-introducing-spend-management-spending-limits-and-alerts-for-cloudflare.md)

### Source interpretation resolution: unchanged inference API

Prior source framing retained (paraphrased): code stays the same when language inference moves to OpenRouter.

superseded-by: [credential-aware interpretation](#resolution-2026-11-19-inference-keys); timestamp: 2026-11-19T07:32:28-05:00; reason: The article explicitly documents removal of custom language-provider keys despite the compatibility shorthand.

<a id="resolution-2026-11-19-inference-keys"></a>

Selected interpretation: ordinary token-billed client calls can keep the same API, while custom-key language workflows face a breaking authorization/billing change. The explicit breaking-change section wins over the broad introduction. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [source](../raw/2026-11-17-rss-hugging-face-and-openrouter-join-forces-to-make-open-weight-models-eas.md)

## 2026-11-20: AI infrastructure economics use successful tasks as the denominator

### Typed entities

person: Vanitha Kumar; project: Thoughtworks; concept: inference routing; concept: cost per completed task; concept: utilization; concept: rework; file: raw/2026-11-20-rss-the-ai-factory-stack.md.

### Claims and evidence

- Thoughtworks frames the AI factory as routing/policy, serving/scheduling, storage, network, observability, isolation, durable workflows and resilience. Token price omits idle capacity, repeated context, retries, waiting and human review. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-ai-factory-stack.md)
- The essay proposes tracking GPU-hours per completed task, route/model cache hit rate, queue versus run time, cost per successful workflow and rework. Quality and completion criteria must remain explicit so a cheaper request cannot conceal a more expensive failed task. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-ai-factory-stack.md)
- It recommends measuring one real workflow, identifying a constrained layer, changing that layer and measuring again. Radar labels and named tools are the author organization's adoption assessments rather than HoneyDrunk defaults or independently measured product comparisons. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-ai-factory-stack.md)

### Explicit relationships

Unit cost depends-on useful completion, infrastructure utilization and rework; routing uses quality, latency, budget and residency constraints. See [[opentelemetry-genai-observability-and-ecosystem]], [[distributed-systems-patterns]] and [[ai-agent-harnesses]].

### Decision and quality notes

Practice essay with qualitative economic reasoning, no controlled cost study. The cost formula is conceptual; token charges and human review need explicit accounting in any local implementation. No infrastructure procured or changed. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which real workflow has an agreed success/quality denominator and attributable compute, tokens, queueing, storage/network, telemetry, retries and review costs before an infrastructure change? See [[indexes/gaps]].


## 2026-11-25: MoE expert streaming reports a bounded-cache prototype on limited memory

### Typed entities

project: Transformers; project: Strata; library: PyTorch MPS; concept: routed expert; concept: slot pool; concept: disk-resident n-gram table. file: raw/2026-11-25-rss-180b-parameters-32gb-of-ram-pushing-moe-inference-to-the-limit-with-tr.md.

### Claims and evidence

- The Hugging Face experiment streams only selected MoE experts from SSD into a preallocated slot pool shared across layers, remaps expert indices for grouped_mm and prefetches likely future experts. On the tested large model, disk-streaming its separate n-gram embedding table is also necessary; expert offload alone does not make the full model fit. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-180b-parameters-32gb-of-ram-pushing-moe-inference-to-the-limit-with-tr.md)
- The author reports optimized short decode of 13.9 versus Strata's 14.8 tokens/s on the same 32 GB M5 setup, using matched GGUF weights after earlier differently quantized tests. Prompt length, cache, dense-weight traffic and host synchronization affect results. The generic Transformers PR/API is still under discussion, with model-specific Metal code layered on top. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-180b-parameters-32gb-of-ram-pushing-moe-inference-to-the-limit-with-tr.md)

### Explicit relationships

Local MoE capacity depends-on expert and non-expert memory plus I/O; performance uses routing-aware caching and kernels. See [[microsoft-dotnet-ai-stack]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary engineering experiment, not a released universal Transformers feature or equal-precision comparison across every table. Personal/family/host metadata omitted; no model or PR installed. The author still judges the result too slow for their coding-agent use. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which reproducible equal-weight MoE run measures quality, peak memory, non-expert tables, SSD traffic, short/long-context throughput and host stalls before local adoption? See [[indexes/gaps]].


## 2026-11-25: Cobalt 200 availability is a dated vendor claim with sizing-table defects

### Typed entities

project: Azure Cobalt 200; library: Arm Neoverse V3; project: Azure Boost; concept: deterministic processor mode; concept: workload compatibility. file: raw/2026-11-25-rss-azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built.md.

### Claims and evidence

- Microsoft's November 17 announcement states Cobalt 200 VM general availability in 14 regions, with expansion to 23 planned by year-end. It describes Arm-based physical-core vCPUs, Azure Boost and deterministic/opportunistic processor modes; family eligibility, OS support and regional capacity need current workload-specific checks. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built.md)
- Performance comparisons are vendor/customer observations against Cobalt 100 with workload-specific maxima; they do not predict HoneyDrunk gains. The captured high-memory row contains a malformed vCPU value and capacity figures that are not a reliable sizing contract, so those values are not used here. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built.md)

### Explicit relationships

Cobalt deployment depends-on Arm-compatible software, family/region capacity and mode selection; throughput claims require representative benchmarks. See [[github-actions-platform-operations]].

### Decision and quality notes

Flagged source quality: malformed high-memory sizing table. Use an authoritative size specification before capacity calculations. No VM, runner, subscription or infrastructure changed; endorsements are not independent benchmark replication. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which authoritative Cobalt size/OS matrix corrects the malformed table and which representative Arm workload compares modes, latency, capacity and actual cost in an available region? See [[indexes/gaps]].


## 2026-11-28: AMD inference dashboard distinguishes prefill, decode and context depth

### Typed entities

project: llama.cpp; project: ggml-org; library: llama-bench; concept: PP512; concept: TG128; concept: context scaling; concept: GGUF quantization; file: raw/2026-11-28-rss-introducing-the-llama-cpp-benchmark-dashboard-for-amd-ryzen-and-radeon.md.

### Claims and evidence

- ggml-org describes a public AMD dashboard over prebuilt llama.cpp binaries, with hardware/model/build/quantization selectors, build history and context sweeps. The captured hardware choices are Radeon 8060S and Radeon AI Pro R9700S. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-introducing-the-llama-cpp-benchmark-dashboard-for-amd-ryzen-and-radeon.md)
- PP512 processes 512 prompt tokens without generation; TG128 generates 128 tokens from depth zero. Plots use mean tokens/second; workflows reportedly run weekly with Flash Attention on/off and ten repetitions. Context-scaling results are a separate workload, and public per-build JSONL permits provenance inspection. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-introducing-the-llama-cpp-benchmark-dashboard-for-amd-ryzen-and-radeon.md)

### Explicit relationships

Throughput comparison depends-on workload, context depth, hardware, build and quantization identity. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Project-authored benchmark-method guide; no hardware benchmark or public dataset inspected. Zero-depth throughput does not establish realistic agent latency, output quality or device memory fit. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned local workload compares PP512, TG128 and long-context generation with hardware/driver/build metadata, memory/power measurements and task-quality checks? See [[indexes/gaps]].


## 2026-12-02: Olmicro exposes a small hybrid-model scaling ladder for research

### Typed entities

project: Ai2; project: Olmicro; library: Gated DeltaNet; concept: base model; concept: context memory; file: raw/2026-12-01-rss-introducing-olmicro-small-efficient-hybrid-models-built-in-the-open.md.

### Claims and evidence

- Ai2 releases five base-model sizes from 275M to 2.7B with a shared training recipe, intermediate checkpoints and 64K context support. The architecture uses four recurrent layers per full-attention layer and removes explicit positional encodings. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-introducing-olmicro-small-efficient-hybrid-models-built-in-the-open.md)
- The article estimates 1.55 GiB of context state for 2.7B at 65,536 tokens versus 7.50 GiB for an equivalent all-attention comparison. That excludes weights and runtime overhead. Base-model benchmarks and separate RL/SFT math experiments do not establish an instruction/tool agent or laptop training feasibility; even the smallest reported pretraining uses an eight-GPU B300 node. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-introducing-olmicro-small-efficient-hybrid-models-built-in-the-open.md)

### Explicit relationships

Long-context memory uses recurrent state plus limited growing attention caches; deployability depends-on weights, kernels and task quality. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party research release, no weights downloaded or results reproduced. Research openness and benchmark parity remain source-specific claims. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned inference fixture measures total memory, supported kernels, long-context accuracy and required post-training on the intended consumer device? See [[indexes/gaps]].
