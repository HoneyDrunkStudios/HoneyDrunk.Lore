# Voice Agent Platforms 2026

## Decision-useful summary
The May 2026 OpenAI voice-agent signal is that real-time speech agents are moving from turn-taking transcription/chat toward reasoning, streaming tool use, translation, and speech-specific model families. The raw capture for The Rundown included heavy site scaffolding and public client config values, so only the article/schema and re-fetched readable body were distilled; any reusable secrets or client config were excluded. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]

## Claims
- The Rundown article reports that OpenAI introduced GPT-Realtime-2, GPT-Realtime-Translate, and GPT-Realtime-Whisper as API voice models for AI voice agents and live speech workflows. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]
- The same article says Realtime-2 brings stronger reasoning to live speech, can use multiple tools at once, can talk while thinking, and improves tone control. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]
- The article reports a Big Bench Audio result of 96.6% for Realtime-2 versus 81.4% for the predecessor; treat the number as publisher-reported and vendor-linked, not independently validated. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]
- The article says OpenAI also shipped a live translator covering 70+ languages and a streaming transcription model, with Zillow, Priceline, and Deutsche Telekom named as early builders. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]

## Typed entities
- organization: OpenAI
- publisher: The Rundown AI
- model/product: GPT-Realtime-2
- model/product: GPT-Realtime-Translate
- model/product: GPT-Realtime-Whisper
- benchmark: Big Bench Audio
- company: Zillow
- company: Priceline
- company: Deutsche Telekom
- concept: real-time voice agents
- concept: streaming transcription
- concept: live speech translation
- file: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md

## Explicit relationships
- GPT-Realtime-2 uses real-time speech reasoning and tool use to support voice-agent workflows.
- GPT-Realtime-Translate supports multilingual live translation.
- GPT-Realtime-Whisper supports streaming transcription.
- Voice-agent platforms depend-on low-latency reasoning, interruption handling, speech realism, and tool orchestration.
- [[AI Agent Harnesses]] applies to voice agents because tool calls, state, permissions, and verification remain harness responsibilities even when the interface is spoken.

## HoneyDrunk implications
- Voice-agent experiments should test latency, interruption behavior, tool reliability, and user-flow fit rather than only transcription accuracy.
- For any HoneyDrunk voice workflow, design the harness first: what tools can speech invoke, how approvals work, how partial speech/tool failures recover, and what gets logged.
- Treat newsletter benchmark claims as scouting signal until OpenAI docs or local tests confirm them.

## Confidence and quality notes
- Quality posture: useful scouting signal, but not enough for procurement or model-default decisions.
- Weak spots: source is a newsletter article with vendor-linked claims; raw file included large site scaffolding.
- Privacy filter: raw public Sentry/Stripe/VAPID/client configuration strings and site JavaScript were not copied into wiki content.

## 2026-06-07 compile additions

### Claims
- EVA-Bench Data 2.0 is a voice-agent evaluation dataset with 213 scenarios across Airline CSM, ITSM, and Healthcare HRSD, designed around voice-first enterprise workflows, realistic tool schemas, authentication, adversarial calls, unsatisfiable goals, and reproducibility. confidence: 1 ServiceNow-AI benchmark source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-eva-bench-data-2-0-3-domains-121-tools-213-scenarios.md]
- EVA-Bench's generation/validation process uses jointly generated user goals, initial scenario databases, expected final database states, structural validation, LLM consistency checks, trace verification, manual review, and frontier-model solvability checks. confidence: 1 benchmark source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-eva-bench-data-2-0-3-domains-121-tools-213-scenarios.md]
- The EVA-Bench source says multilingual support is being added by localizing conversation language, names, emails, phone numbers, locations, metrics, and judges rather than translating English-only evals mechanically. confidence: 1 benchmark source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-eva-bench-data-2-0-3-domains-121-tools-213-scenarios.md]
  - superseded-by: [[voice-agent-platforms-2026#EVA multilingual release]] · 2026-12-04T15:44:35-05:00 · The benchmark authors now report the release. The earlier description records its development.

### Typed entities
- benchmark/dataset: EVA-Bench Data 2.0
- dataset split: airline
- dataset split: itsm
- dataset split: medical / HRSD
- concept: voice-first scope
- concept: authentication flow
- concept: adversarial call
- concept: unsatisfiable goal
- pipeline: SyGra

### Explicit relationships
- Voice-agent evaluation depends-on tool execution, authentication, final-state verification, and realistic caller behavior, not just ASR or response wording.
- Multilingual voice evaluation depends-on localized scenario data and judging metrics, not direct text translation alone.
- EVA-Bench complements real-time voice model benchmarks by testing enterprise workflow completion.

### HoneyDrunk implications
- Any HoneyDrunk voice-agent benchmark should include authentication, no-solution cases, tool calls, and final-state checks.
- Treat multilingual voice support as a separate eval dimension with localized data and phone/name/address conventions.

### Quality notes
- Benchmark is open-source per source, but scenario content and leaderboard should be inspected directly before use. No private example phone/email data was copied into the wiki.

## 2026-06-11 compile additions: RT.Assistant .NET voice architecture

### Source-backed claims
- RT.Assistant is a .NET/F# multi-agent voice sample using OpenAI Realtime API over WebRTC for low-latency bidirectional voice, Microsoft.Extensions.AI for portable model access, and .NET MAUI/Fabulous for cross-platform UI. Source: `raw/2026-06-11-web-net-blog-rt-assistant-a-multi-agent-voice-bot-using-net-and-openai-net-blog.md`. confidence: 1 Microsoft/.NET guest post, last-confirmed 2026-06-11.
- RT.Assistant uses multiple specialized agents: Voice Agent, CodeGen Agent, Query Agent, and App Agent, coordinated through RTFlow's typed async bus and deterministic Flow state machine. Source: `raw/2026-06-11-web-net-blog-rt-assistant-a-multi-agent-voice-bot-using-net-and-openai-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-11.
- The sample uses LLM-generated Prolog queries against a structured Prolog knowledge base, so the LLM translates the question while Prolog computes/checks the answer against explicit facts. Source: `raw/2026-06-11-web-net-blog-rt-assistant-a-multi-agent-voice-bot-using-net-and-openai-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-11.

### Typed entities
- project: RT.Assistant
- framework: RTFlow
- library: RTOpenAI
- protocol: WebRTC
- API: OpenAI Realtime API
- framework: .NET MAUI
- framework: Fabulous
- language: F#
- engine: Tau Prolog
- agent role: Voice Agent
- agent role: CodeGen Agent
- agent role: Query Agent
- agent role: App Agent

### Explicit relationships
- RT.Assistant uses WebRTC to reduce realtime voice transport burden versus raw WebSocket audio handling.
- RTFlow uses typed messages and deterministic state machines to constrain multi-agent voice workflows.
- Prolog-backed query execution reduces answer hallucination risk by moving domain fact evaluation into a symbolic engine.

### HoneyDrunk implications
- For voice agents that answer from structured rules/catalogs, prefer LLM-to-query plus deterministic execution over direct answer generation when correctness matters.
- If HoneyDrunk prototypes native voice agents, validate WebRTC device support, typed event handling, interruption behavior, and UI transparency before model choice.

### Quality notes
- Guest post/sample evidence is useful architecture signal; production readiness requires local evals, error handling, and privacy review.

## 2026-09-12 live voice-agent evaluation in ADK

### Source-backed claims
- Google's ADK source says live voice-agent evals can use simulated spoken users, Gemini Live audio models, personas, scenario-based conversations, rubrics, judge models, and `adk eval` so spoken workflows enter the same iteration loop as text agents. confidence: 1 Google Developers source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-google-developers-blog-how-to-evaluate-live-voice-agents-in-adk.md]
- The source distinguishes fixed conversation playback from scenario/persona-based simulation, with limits such as `max_allowed_invocations` and UI reconstruction of audio/transcript evidence in ADK Web. confidence: 1 source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-google-developers-blog-how-to-evaluate-live-voice-agents-in-adk.md]

### Typed entities
- platform: Google Agent Development Kit / ADK
- model family: Gemini Live
- practice: simulated voice user
- artifact: rubric
- tool: `adk eval`
- interface: ADK Web

### Explicit relationships
- Voice-agent reliability depends-on spoken-turn simulation, tool/state checks, rubric scoring, and replayable evidence, not only ASR transcript quality.
- Scenario/persona generation complements fixed scripts when voice agents must handle natural variation.

### HoneyDrunk implications
- Any HoneyDrunk voice-agent proof should keep audio evidence, transcript evidence, state transitions, and tool results together so regressions can be replayed.

### Quality notes
- Google source is vendor practice guidance; validate with local voices, accents, interruptions, latency, and target tool workflows.

## 2026-09-14: Speech LLM 2607 release evidence

### Typed entities

project: Azure AI Speech; concept: phrase-list hints; concept: multilingual transcription.

### Claims and evidence

- Microsoft's captured announcement reports multilingual/entity-recognition improvements and up to threefold latency improvement versus 2605. A dedicated phrase-list parameter accepts recognition hints; the source describes more than 2,000 entities and a service-side update requiring no customer action. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-microsoft-foundry-announcing-azure-ai-speech-llm-2607-better-multiling.md)
- The capture's availability paragraph explicitly names Fast API while the heading mentions real-time access. The narrower explicit statement supports Fast API coverage; broader endpoint coverage remains unconfirmed by this capture. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-microsoft-foundry-announcing-azure-ai-speech-llm-2607-better-multiling.md)

### Explicit relationships

Speech recognition uses structured phrase-list hints; deployment decisions depends-on endpoint-specific availability and regression evaluation.

### Decision and quality notes

Vendor release claims, not local measurements. Real-time availability is not inferred from the heading. Test mixed-language audio, vocabulary, and latency before depending on release benefits. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which Speech LLM 2607 endpoints support the needed phrase-list and multilingual behavior, and what replay suite detects service-side recognition or latency regressions? See [[indexes/gaps]].


## 2026-10-03: Open TTS metrics complement human listening and hardware-specific latency

### Typed entities

project: Hugging Face Open TTS Leaderboard; library: Qwen3 ASR; library: WavLM; concept: WER/CER; concept: TTFA.

### Claims and evidence

The leaderboard separates ASR-based intelligibility, speaker-embedding similarity, offline batched speed, and streaming time-to-first-audio. TTFA uses batch size one, 50 English prompts, three warm-up exclusions, and median results on stated H200 or CPU hardware; non-streaming models cannot play before the full utterance arrives. Multilingual performance cannot be inferred from English ranking. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-open-tts-leaderboard-scalable-evaluation-for-multilingual-text-to-spee.md)

### Explicit relationships

Voice comparison uses complementary metrics; deployment choice depends-on language, listening, and target hardware. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Leaderboard methodology snapshot, not a production voice recommendation. WER/CER and speaker similarity do not measure naturalness, expressiveness, or preference; scripts are announced for future release. Reference voices require appropriate rights and consent. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk languages, consented voices, listener judgments, and target-hardware TTFA tests qualify a TTS model? See [[indexes/gaps]].


## 2026-10-27: Live voice tool execution and result scheduling are separate controls

### Typed entities

project: Google ADK; project: Gemini 3.8 Live; library: FunctionTool; concept: asynchronous generator; concept: response scheduling; concept: single-flight; concept: cancellation.

### Claims and evidence

- The Google guide describes ADK live-session async-generator tools as non-blocking with pending acknowledgement and optional progress yields. A one-yield generator can keep background work conversational without repeated progress, while a return-once FunctionTool with scheduling may not produce an initial verbal acknowledgement. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-ad.md)
- WHEN_IDLE defers result delivery until a natural pause; INTERRUPT and SILENT have different speech/history effects. User barge-in interrupts playback but does not cancel tools. The guide describes stop_streaming cancellation and cleanup, and warns that repeated model calls need implementation-level single-flight or idempotency controls. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-ad.md)
- The source reports first words falling from 14.4 to 1.2 seconds in its sales-report benchmark while backend work still takes about 13 seconds. It requires bidirectional run_live sessions and lists google-adk 2.10.0 or later with Gemini 3.8 Live; these are captured requirements, not measured end-to-end HoneyDrunk behavior. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-ad.md)

### Explicit relationships

Conversational responsiveness uses non-blocking execution; delivery depends-on scheduling, and cancellation depends-on explicit task control. See [[google-agent-platform-and-gemini-api-2026]].

### Decision and quality notes

Official demo/tutorial with synthetic progress/results and image-only summary tables. Never-goes-silent wording is bounded by the explicit no-initial-ack case and network/model failures. No live audio/device/provider session was tested; sample figures and demo endpoint identifiers are omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which live voice tests cover first acknowledgement, duplicate calls, barge-in versus cancellation, connection cleanup, stale results, scheduling modes, and network failure on real audio targets? See [[indexes/gaps]].

## EVA multilingual release

The EVA team reports releasing all 213 enterprise scenarios in nine languages including English. Each localized scenario uses aligned caller data, tool records and expected outcomes. Across six tested systems, no system passed the accuracy check in all nine languages on more than 12% of the common scenarios. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-eva-bench-goes-multilingual-what-english-scores-don-t-tell-you.md)

Entities: EVA-Multilingual (project), localized voice evaluation (concept).

Evidence limit: Simulated callers, English-derived scenarios and language-aware model judges limit transfer. English had three trials per scenario and the other languages one. A mean across languages answers a different question from requiring success in every language.

## Exact values in speech recognition

Voice Code Bench uses 300 human-recorded English workplace clips with 1,482 annotated values. Whisper large-v3 and Parakeet TDT 0.6B v3 both scored near 10% word error rate, yet their Critical Token Entity Match scores were 87.31% and 78.81%, respectively. Its pinned model judge credits values recoverable from the transcript, including unambiguous spoken spellings. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-voice-code-bench-joins-the-open-asr-leaderboard.md)

Entities: Voice Code Bench and Open ASR Leaderboard (projects), Critical Token Entity Match (concept).

Evidence limit: A benchmark-specific 8.50 percentage-point difference. This measures short-form transcription. End-to-end action success and performance in other languages require separate evidence.
