# API Testing and Verification

## Decision-useful summary

API test planning should name the risk class being tested instead of asking generally for "more tests." The 2026-09-08 and 2026-09-11 System Design Newsletter captures are partial/paywalled, but together they provide a useful taxonomy for layered API verification: fast smoke and contract checks, behavior and integration suites, performance/reliability tests, and security/compliance tests. For HoneyDrunk, this strengthens the rule that agent-authored API work needs explicit verification level, not only generated code.

## Source-backed claims

- The September 8 API-testing source enumerates common API test layers including smoke, functional, unit, integration, end-to-end, regression, acceptance, negative, boundary, validation, exploratory, contract, consumer-driven contract, load, stress, performance, spike, soak, scalability, latency, concurrency, security, authentication, and authorization testing. confidence: 1 newsletter source with paywalled tail, last-confirmed 2026-09-08. [source: raw/2026-09-08-rss-system-design-newsletter-i-struggled-with-api-testing-until-i-learned-.md]
- The September 11 continuation adds advanced and resilience/security-oriented categories including fuzz testing, penetration testing, injection attack testing, encryption/TLS testing, policy/compliance testing, reliability testing, chaos testing, circuit-breaker testing, backpressure testing, fault-injection testing, failover/recovery testing, idempotency testing, timeout/retry testing, caching testing, data-integrity/consistency testing, state-transition testing, UI-level API testing, developer-experience testing, documentation testing, rate-limiting testing, backward-compatibility testing, mutation testing, mock/stub testing, synthetic monitoring, scenario/workflow testing, and component testing. confidence: 1 partial newsletter source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-system-design-newsletter-api-testing-was-hard-until-i-learned-these-53.md]
- The visible September 11 sections explain that fuzz testing is machine-generated malformed input testing, penetration testing is context-aware simulated attack work, injection testing verifies that user input cannot escape into executable server behavior, TLS testing checks HTTPS/cert/protocol/cipher posture, compliance testing maps regulatory or organizational requirements to executable checks, reliability testing measures sustained error/availability behavior, and chaos testing injects bounded failures to verify graceful degradation. confidence: 1 partial newsletter source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-system-design-newsletter-api-testing-was-hard-until-i-learned-these-53.md]

## Typed entities

- concept: API testing
- test type: fuzz testing
- test type: penetration testing
- test type: injection attack testing
- test type: encryption/TLS testing
- test type: policy/compliance testing
- test type: reliability testing
- test type: chaos testing
- test type: idempotency testing
- test type: backward compatibility testing
- test type: synthetic monitoring

## Explicit relationships

- API verification depends-on matching test type to risk class; one broad "test" request can hide missing security, reliability, compatibility, or workflow coverage.
- Fuzz, injection, and penetration tests complement ordinary functional tests by exploring malformed input, hostile behavior, and chained attack paths.
- Reliability, chaos, failover, retry, backpressure, and circuit-breaker tests complement load/performance tests by validating behavior under failure, not only capacity.
- Compliance, documentation, developer-experience, and backward-compatibility tests depend-on explicit contracts outside implementation code.

## HoneyDrunk implications

- When asking agents to add API coverage, specify the verification layer and target risk: contract, auth, injection, concurrency, idempotency, performance, workflow, or compatibility.
- Treat security-oriented API tests as potentially high signal but expensive/noisy; triage findings with evidence and avoid promoting payload recipes into public wiki prose.
- Use this taxonomy as a checklist for API planning, not as proof that every API needs all 53 categories at release.

## Confidence and quality notes

- Quality posture: useful taxonomy from newsletter/practitioner material, but the capture is partial and paywalled after early sections. Use as planning vocabulary, not exhaustive implementation guidance.
- Privacy filter: no exploit payloads or offensive testing recipes were promoted.


## 2026-09-22: SDK generator continuity requires compatibility tests

### Typed entities

project: Google; project: Speakeasy; concept: OpenAPI compiler; concept: SDK compatibility; concept: generator supply dependency; concept: license scope.

### Claims and evidence

- Google describes replacing a proprietary generator after its provider announced closure, while preserving client interfaces, streaming, errors, and language-specific types. The replacement keeps formal OpenAPI compilation deterministic, with AI helping custom development around the compiler. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-openapi-sdk-generator-supply-dependency.md)
- The post describes opening the Speakeasy generator suite under AGPLv3 and distinguishes generator licensing from generated-output ownership. Reported lower staffing needs remain a vendor account; intended generator use and modifications require checking the actual license. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-openapi-sdk-generator-supply-dependency.md)

### Explicit relationships

Reproducible SDKs depend-on generator availability and build inputs as well as an open API specification. Generator replacement uses compatibility tests for generated clients.

### Decision and quality notes

Vendor migration account, not legal interpretation or independently measured productivity. Treat generator continuity as a supply dependency and verify interface, streaming, error, and type contracts. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which generated SDK contracts and pinned build inputs protect HoneyDrunk from generator-provider loss, and what generator-use license terms require review before a replacement? See [[indexes/gaps]].


## 2026-10-03: Runtime response validation complements deployment contract tests

### Typed entities

project: n8n; concept: API contract; concept: schema drift; concept: runtime validation.

### Claims and evidence

n8n distinguishes integration behavior, payload schema validation, and provider/consumer contracts. A successful HTTP response may still violate expected types or required fields after deployment. The article proposes explicit HTTP Request, Code validation, and violation-routing steps plus versioned contracts and execution history; validation is not automatic and the described approach does not work with built-in nodes. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-how-api-contract-testing-prevents-production-failures.md)

### Explicit relationships

Downstream safety depends-on validation before response use; deployment tests and runtime checks detect different drift windows.

### Decision and quality notes

Vendor workflow guidance, not a delivered HoneyDrunk integration. Schema conformance alone cannot establish that consumer semantics or full end-to-end behavior are correct. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk external API contracts need per-response validation, safe violation routing, versioning, and scheduled drift probes? See [[indexes/gaps]].


## 2026-10-18: Hermetic service graphs test composition within explicit emulator limits

### Typed entities

project: Azure Chaos Studio; project: Aspire; library: Aspire.Hosting.Testing; library: WireMock; concept: hermetic environment; concept: readiness check.

### Claims and evidence

- The May 28 Chaos Studio account describes real service binaries composed with Cosmos/Storage emulators, a community Key Vault emulator, and a WireMock dependency stub. It reports roughly 90 hermetic scenarios covering long-running operations and fault flows beyond per-service tests with mocked collaborators. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-azure-chaos-studio-ships-with-hermetic-aspire-end-to-end-tests.md)
- The author emphasizes health-based readiness, production-like AppHost wiring, teardown, and recording stub assumptions. These tests supply reproducible feedback for agent changes, but emulator and stub boundaries remain part of the evidence. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-azure-chaos-studio-ships-with-hermetic-aspire-end-to-end-tests.md)

### Explicit relationships

Composition testing uses real service graphs; validity depends-on resource isolation and modeled dependencies. See [[microsoft-dotnet-ai-stack]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

The source calls the design per-test isolation, but fixture lifetime and resource uniqueness must be checked in an actual suite. Its illustrative readiness call checks a named resource, not automatically every service. Local fault scenarios do not establish live cloud identity, regional outage, or provider acceptance. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk scenario verifies fixture lifetime, unique state, all required readiness checks, cleanup after failure, and explicit emulator/stub assumptions before provider validation? See [[indexes/gaps]].


## 2026-11-02: JiTTests turn risky diffs into executable behavioral evidence

### Typed entities

project: Meta JiTTesting; project: RubFake; concept: mutation-guided testing; concept: weak catch; concept: human-on-the-loop. file: raw/2026-11-02-rss-catching-bugs-before-they-land-jittesting-s-human-on-the-loop-approach.md.

### Claims and evidence

- Meta describes overnight risk-targeted generation using spare capacity. The dodgy-diff path treats the change as a mutant and generates tests distinguishing it from its parent; the intent-aware path infers intent, constructs risk mutants, then runs generated tests on the real diff. Behavioral difference is only a weak catch until assessed against intended behavior. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-catching-bugs-before-they-land-jittesting-s-human-on-the-loop-approach.md)
- An LLM judge ensemble combines test code, failure traces, diff, and inferred intent; deterministic RubFake checks complement the ranking before selected engineer outreach. Human criteria and aggregate review reduce per-result inspection without making model judgment deterministic or eliminating human oversight. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-catching-bugs-before-they-land-jittesting-s-human-on-the-loop-approach.md)
- Meta reports engagement by 589 engineers (64% of outreach), 60% true positives among the engaged feedback described, and 74 serious privacy bugs caught in the first half of 2026 with a reported 20% reduction in privacy SEVs. These are deployment-account outcomes, not a controlled causal estimate or a guaranteed catch rate for all diffs. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-catching-bugs-before-they-land-jittesting-s-human-on-the-loop-approach.md)

### Explicit relationships

JiTTesting uses mutation-guided executable evidence and depends-on intent validation, false-positive filtering, and human policy. See [[agent-evaluation-and-benchmarks]] and [[ai-assisted-software-practice]].

### Decision and quality notes

First-party deployment account. Preserve the outreach/feedback denominator and note that overnight risky-diff selection is not necessarily a synchronous pre-merge gate. The article mixes an over-the-last-year narrative with a five-month deployment phrase; no precise rollout chronology is inferred. Images and the linked paper were not independently assessed. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which local diff-testing pilot measures generated-test validity, parent/child behavior, intended-change false positives, risk-selection coverage, engineer feedback denominators, latency, and compute cost? See [[indexes/gaps]].

## 2026-11-07: Pinned small-model contracts catch integration regressions within explicit coverage limits

### Typed entities

project: Transformers Model Integration Contracts; library: transformers-mic; project: UMT5; project: Whisper; concept: pinned fixture; concept: human-reviewed baseline; concept: attention-path coverage. file: raw/2026-11-07-rss-transformers-model-integration-contracts.md.

### Claims and evidence

- Hugging Face proposes a Model Integration Contract comprising a reduced pinned model, runnable usage path, and human-reviewed baselines. Fixtures preserve layer kinds, preprocessing files, vocabulary, input shape, and weight format; a frozen fleet revision and package versions make replay possible. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-transformers-model-integration-contracts.md)
- The UMT5 replay caught a causal-attention regression with the SDPA path, while eager-only testing missed it. The reported 13.4-second CPU runner step excludes setup. Generation tokens, loss, finite gradients, and changed weights after optimization test more than successful forward execution. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-transformers-model-integration-contracts.md)
- Overfit Whisper fixtures caught more injected faults than random fixtures in the reported study, but both missed a real assisted-decoding bug exposed by the full checkpoint. As of November 1, the MIC CI job reports failures without blocking PRs; real pre-merge catch rate, false alarms, baseline-review cost, and coverage remain open. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-transformers-model-integration-contracts.md)

### Explicit relationships

Regression sensitivity depends-on representative layer/input/runtime paths and reviewed expectations; small-model contracts complement full-weight integration tests. See [[agent-evaluation-and-benchmarks]] and [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

First-party proposed testing standard with replay and synthetic-fault evidence, not universal equivalence to real checkpoints. The LLM drafts contracts but does not approve changed expectations. No fixture was downloaded, model executed, paid inference invoked, or CI gate changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned small-model contracts catch broken/fixed behavior on production attention and preprocessing paths while measuring false alarms, review cost, setup time, and regressions requiring full weights? See [[indexes/gaps]].


## 2026-11-12: Tests as data separates behavioral examples from runner code

### Typed entities

person: Matteo Vaccari (public author); concept: customer test; concept: external test DSL; concept: approved scenario; concept: oracle; concept: mutation testing. file: raw/2026-11-12-rss-tests-as-data.md.

### Claims and evidence

- Vaccari proposes black-box customer examples stored as tables or structured scenarios, interpreted by a smaller runner. The purpose is to make inputs, expected results and state changes easier to review across refactors, with service/component entry points available when full UI tests are slow or fragile. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-tests-as-data.md)
- The article separates expected changes to production code, test data and runner code by task type. It recommends external controls or CI checks for protected files and warns that agent hooks alone are not bypass-proof. A DSL with mandatory assertions still depends on a correct parser, printer, runner and expected outcome. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-tests-as-data.md)
- Mutation testing tests sensitivity to injected faults, while domain experts, authoritative documents or an alternate implementation validate expected behavior. Local dependency simulators support repeatable feedback but need fidelity checks; property-based and human exploratory testing remain complementary. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-tests-as-data.md)

### Explicit relationships

Behavioral verification uses reviewed examples; assurance depends-on trustworthy runners, oracles and protected expectations. See [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner proposal with an interview anecdote from 26 developers, not causal evidence that AI degrades all tests or that a DSL guarantees correctness. The source itself limits the added machinery for early prototypes and acknowledges review/maintenance costs. No testing policy or framework was changed. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which representative behavior suite verifies DSL parser/printer fidelity, mutation sensitivity, independent expected-output oracles, protected runner/data changes and provider-simulator limits before relying on tests as data? See [[indexes/gaps]].

### Consolidated confidence: reviewed expectations are separate from observed behavior

Meta JiTTesting distinguishes a behavioral difference from an intended bug; Hugging Face model integration contracts require reviewed baselines and production execution paths; Vaccari separates mutation sensitivity from independent expected-output oracles. Together they reinforce the qualitative need to validate test expectations independently of generated implementation. confidence: 3 sources, last-confirmed 2026-11-12; stronger conceptual support, not three independent implementation replications. [Meta](../raw/2026-11-02-rss-catching-bugs-before-they-land-jittesting-s-human-on-the-loop-approach.md) [Hugging Face](../raw/2026-11-07-rss-transformers-model-integration-contracts.md) [Vaccari](../raw/2026-11-12-rss-tests-as-data.md)


## 2026-12-02: Authorization tests need object, property, function and business-flow context

### Typed entities

project: OWASP API Security Top 10; project: Harness; concept: object authorization; concept: business-flow abuse; concept: runtime monitoring; file: raw/2026-12-02-rss-owasp-api-security-top-10-2023-risks-explained-and-how-to-prevent-them.md.

### Claims and evidence

- The vendor explainer distinguishes authentication from object-, property- and function-level authorization in the 2023 API list, alongside consumption limits, SSRF, inventory and external-data validation. A schema-valid request can still cross an authorization boundary. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-owasp-api-security-top-10-2023-risks-explained-and-how-to-prevent-them.md)
- Runtime inventory and behavioral detection complement pre-release tests; neither syntactic validity nor scanner silence proves a request is authorized. The article is a secondary vendor explanation with promotional/self-referential links, not a current verification of OWASP editions or demonstrated Harness control effectiveness. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-owasp-api-security-top-10-2023-risks-explained-and-how-to-prevent-them.md)

### Explicit relationships

Authorization verification depends-on caller/resource relationships; abuse detection uses runtime evidence and bounded business rules. See [[ai-coding-agent-security]].

### Decision and quality notes

Secondary security explainer. No product installed, live target tested or standard adopted; retain practical test questions without promoting marketing claims. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which two-user/two-tenant API fixture covers object/property/function denial, bulk flows, bounded consumption and outbound destination checks alongside runtime inventory? See [[indexes/gaps]].

## Testing a smaller mobile response

Grab’s menu API uses identifiers plus fingerprints of visible fields to pool repeated options. Mobile clients rebuild the original shape and retry once in legacy format after reconstruction or integrity failure. A canonical JSON hash cannot establish typed null and default handling. Grab reports about 20% fewer bytes per request at the gateway across platforms and higher reconstruction costs, especially on Android. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-the-art-of-sending-less-reducing-mobile-api-payloads-without-breaking.md)

Entities: Grab menu API (project), entity pooling and model reconstruction (concepts).

Test both typed models and include retries in elapsed time. The separate 38.1% estimate concerns matched Android gzip traffic only.

## Testing payment failures after authorization

InfoQ reports that Lyft’s simulated payment provider uses the internal provider interface. Follow-up operations recover the scenario from the parent authorization, so a successful authorization can lead to a failed capture and a different retry result. Independent checks restrict the fake to simulated users, and transactions carry separate tags. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-infoq-lyft-payment-provider-load-testing.md)

Entities: Lyft payment router (project), simulated provider (concept), retry behavior (concept).

Test whether retries preserve one financial outcome and whether simulated traffic stays isolated. Retain processor sandbox tests for request construction, parsing and error translation. This secondary report describes webhook simulation as future work.

## Comparing a migration around one model call

Anthropic reports that its Rust port passed about 98% of tests while roughly a quarter of sampled production inputs matched Python early on. The denominators differ. Auditors also found over 100 weakened assertions in ported tests. The team compared prompt construction, replayed a single model response through both parsers and kept billing and limits on one path.

Entities: Messages API (project), shadow comparison (concept), mismatch fingerprint (concept).

Relationship: The shadow path uses the original model output.

Record the first differing stage, component, offset and lengths without request text. Reproduce with synthetic input, require a failing regression before the fix and compare like traffic across builds afterward. Review dependencies too. A copied tool description passed the comparison while bypassing the live service.

confidence: 1 source, last-confirmed 2026-12-25 (first-party migration report, changing sample and comparison criteria). [Source](../raw/2026-12-25-web-anthropic-verifying-api-migration.md)

## Detecting a successful but incomplete page walk

The n8n HTTP Request node can follow a returned next URL or change a parameter on each request. Its page counter starts at zero. A server can cap the requested size and still return HTTP 200, so a short page alone can be misleading. Offset positions can shift after inserts or deletes.

Entities: n8n (project), continuation cursor (concept), terminal condition (concept).

Relationship: Completion depends-on the endpoint’s end signal. A page budget limits requests independently of that signal.

Test a one-based endpoint with a smaller server cap than requested. Persist the last completed page’s continuation, interrupt the run, then compare the resumed IDs with a known set. Report truncation if a next link remains at the budget limit. Test mutation separately from a stable snapshot.

confidence: 1 source, last-confirmed 2026-12-29 (n8n guide with illustrative endpoints, provider behavior varies). [Source](../raw/2026-12-29-rss-n8n-api-pagination.md)

## Checking what the receiving system saved

In n8n’s example a workflow can complete successfully while a null field clears a stored email address. A controlled response can reproduce that input. Authentication and data compatibility with the provider still require a separate check against an isolated service.

Entities: n8n (project), integration test and side effect (concepts).

Relationship: The test uses known starting data and depends-on reading the receiving record and any follow-up actions.

Seed a synthetic record and define what omission, explicit null and replacement mean for the endpoint. Replay a delivery, count writes and notifications, then reset the fixture. Include a mixed success and failure sequence like [[gamedev-production-and-community-signals#Keeping a partially loaded shop usable]].

confidence: 1 source, last-confirmed 2026-12-30 (workflow guide, illustrative example). [Source](../raw/2026-12-30-rss-n8n-integration-testing.md)

## Checking access to a record and its exported file

OWASP recommends a default denial and an authorization decision on every protected request, including access to static files. A policy can use a role to identify a job function and still require an ownership or tenant check before permitting an edit.

Build a small fixture with an owner, a peer with the same role and a user in another tenant. Exercise reads, updates and downloads through the trusted enforcement point. Check that a failed policy lookup releases no data and leaves state unchanged. Keep diagnostic details out of the response. See [[ai-agent-identity-and-workload-auth]].

Entities: OWASP Cheat Sheet Series (project), object authorization and least privilege (concepts).

confidence: 1 source, last-confirmed 2027-01-02 (OWASP guidance, no application tested). [Source](../raw/2027-01-02-web-owasp-authorization-checks.md)

The [OWASP guide](../raw/2027-01-02-web-owasp-authorization-checks.md), [access-control design](../raw/2026-11-24-rss-who-can-see-this-record-designing-reusable-access-control-lists-for-az.md) and [API risk review](../raw/2026-12-02-rss-owasp-api-security-top-10-2023-risks-explained-and-how-to-prevent-them.md) reinforce testing the requested action against the specific object even after authentication succeeds.

confidence: 3 sources, last-confirmed 2027-01-02 (reinforced guidance, the API review also draws on OWASP).
