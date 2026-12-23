---
source: "https://devblogs.microsoft.com/dotnet/whats-new-for-ai-dotnet-11/"
title: "What’s new for AI in .NET 11"
author: "Luis Quintanilla"
date_published: "2026-12-17"
date_clipped: "2026-12-23"
category: ".NET Ecosystem"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# What’s new for AI in .NET 11

`Microsoft.Extensions.AI` (MEAI) started with a few core types. `IChatClient` chatted with a model, `IEmbeddingGenerator` turned text into vectors, and `IImageGenerator` was an early start on images. You sent messages, got text back, and maybe let the model call a C# method.

Since then, the industry has moved fast. Models got good enough to do real, multistep work, and teams started talking about context engineering, loop engineering, harness engineering, and software factories. Under the names, those patterns rest on the same few primitives: intelligence from models, context from your data, tools that let a model act, and evaluations that measure how well it all works. Once the primitives are solid, a pattern is just a way to compose them to fit your app.

That’s what we’ve been building across the .NET AI stack in the .NET 11 release cycle. MEAI and its sibling libraries for vector data, data ingestion, and document extraction now cover many more of the jobs in an AI app. Your code describes the job, and the provider you plug in does the work. When a better model or service comes along, you change the provider, not your app. There’s more to do, but we’re proud of how far the stack has come and excited about what’s next.

In this post, you’ll see:

- What’s new for each job, with a short snippet for most of them.
- Which APIs are stable and which are experimental.

If you saw our .NET Conf 2026 session, [The .NET AI Stack: What’s New, What’s Next, and How It Fits Together](https://www.youtube.com/watch?v=ziD2ugBywDM&list=PLJL9Ln_f6sGM), this post follows the same layers, with more detail and links to the deep dives. The [session materials](https://github.com/dotnetConf/2026/tree/main/Technical/BRK005) are also available on GitHub.

What’s new for AI in .NET 11

## Where it fits

The .NET AI stack is a set of libraries, organized in layers. At the bottom, next to the models, are the building blocks: `Microsoft.Extensions.AI` for models, tools, and telemetry, and `Microsoft.Extensions.VectorData`, `Microsoft.Extensions.DataIngestion`, and `Microsoft.Extensions.DocumentExtraction` for your data. Frameworks like Microsoft Agent Framework build on their types. Here’s each job and the building block that defines it.

![Diagram: .NET AI stack with frameworks on top, one API per job in the middle, and providers grouped by kind below](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-stack.webp)

| Job | API | Building block package | Status |
| --- | --- | --- | --- |
| Chat with a model | `IChatClient` | [`Microsoft.Extensions.AI`](https://www.nuget.org/packages/Microsoft.Extensions.AI) | Stable |
| Pick a model | `RoutingChatClient`, `FailoverChatClient` | `Microsoft.Extensions.AI` | Experimental |
| Make a decision | `IDecisionClient` | `Microsoft.Extensions.AI` | Experimental |
| Extract document content | `DocumentExtractionClient` | [`Microsoft.Extensions.DocumentExtraction`](https://www.nuget.org/packages/Microsoft.Extensions.DocumentExtraction) | Experimental |
| Ingest data | Ingestion pipelines, chunkers, `IEmbeddingGenerator`, vector stores | [`Microsoft.Extensions.DataIngestion`](https://www.nuget.org/packages/Microsoft.Extensions.DataIngestion), `Microsoft.Extensions.AI`, [`Microsoft.Extensions.VectorData.Abstractions`](https://www.nuget.org/packages/Microsoft.Extensions.VectorData.Abstractions) | Experimental, Stable |
| Listen and speak | `ISpeechToTextClient`, `ITextToSpeechClient`, `IRealtimeClient` | `Microsoft.Extensions.AI` | Experimental |
| Call tools | `AIFunction`, hosted tools, MCP servers, approvals | `Microsoft.Extensions.AI` | Stable, with some experimental additions |
| Observe and evaluate | `UseOpenTelemetry()`, evaluators and reports | `Microsoft.Extensions.AI`, [`Microsoft.Extensions.AI.Evaluation`](https://www.nuget.org/packages/Microsoft.Extensions.AI.Evaluation) | Stable |

These packages define the abstractions and the middleware. In your app, you’ll usually install a provider, such as OpenAI, Anthropic, or a vector store, and it brings the abstractions along. You write your code against the abstraction, and the provider does the work.

You don’t need every piece. Each one works on its own, so take the ones you need. The Status column shows which APIs are experimental, and [What experimental means](https://devblogs.microsoft.com/dotnet/whats-new-for-ai-dotnet-11/#what-experimental-means) at the end explains what that means for your app.

New to the stack? [.NET AI Essentials: The Core Building Blocks Explained](https://devblogs.microsoft.com/dotnet/dotnet-ai-essentials-the-core-building-blocks-explained/) covers `IChatClient`, middleware, and telemetry from the start. To see several layers working together in one app, read [Building an AI-Powered Conference App with .NET’s Composable AI Stack](https://devblogs.microsoft.com/dotnet/building-ai-conference-app-dotnet-composable-stack/).

## Chat with any model

`IChatClient` is still where most apps start, and it’s still the API you’ll use most. The official OpenAI and Anthropic SDKs for .NET both give you an `IChatClient`, so you can keep each vendor’s SDK and still write your app once.

```csharp
#:package Microsoft.Extensions.AI.OpenAI@11.1.0
#:package Anthropic@13.18.0

using Anthropic;
using Microsoft.Extensions.AI;
using OpenAI;

IChatClient gpt = new OpenAIClient(Environment.GetEnvironmentVariable("OPENAI_API_KEY"))
    .GetChatClient("gpt-6.1-sol")
    .AsIChatClient();

// Reads ANTHROPIC_API_KEY from the environment.
IChatClient claude = new AnthropicClient()
    .AsIChatClient("claude-sonnet-5-5");

ChatOptions options = new() { Reasoning = new() { Effort = ReasoningEffort.Low } };

foreach (IChatClient client in new[] { gpt, claude })
{
    ChatResponse response = await client.GetResponseAsync("Suggest a name for a .NET meetup.", options);
    Console.WriteLine(response.Text);
    Console.WriteLine($"Reasoning tokens: {response.Usage?.ReasoningTokenCount}");
}
```

That snippet uses two features that became stable this year. A third helps with slow requests.

- **Reasoning options.** `ChatOptions.Reasoning` sets how hard a model thinks (`Effort`) and how much of that thinking you get back (`Output`). Each provider maps them to its own settings. When a model returns its reasoning, you get it as `TextReasoningContent`.
- **Better usage numbers.** `UsageDetails` now reports `CachedInputTokenCount` and `ReasoningTokenCount`, so you can see what prompt caching saved you and what thinking cost you.
- **Background responses.** For long-running requests, set `AllowBackgroundResponses` and poll with the `ContinuationToken` the response gives you. Your app doesn’t have to hold a connection open while a model works. The example below assumes `client` supports background responses.

```csharp
ChatOptions options = new() { AllowBackgroundResponses = true };
ChatResponse response = await client.GetResponseAsync("Write a migration plan for our database.", options);

while (response.ContinuationToken is { } token)
{
    await Task.Delay(TimeSpan.FromSeconds(2));
    options.ContinuationToken = token;
    response = await client.GetResponseAsync([], options);
}
```

Background responses depend on the provider. With OpenAI, use the Responses API through `GetResponsesClient().AsIChatClient()`, which is experimental in the OpenAI SDK (`OPENAI001`).

To try OpenAI and Anthropic side by side, run the [OpenAI and Anthropic taste test](https://aka.ms/meai/start). It asks GPT and Claude the same question, hides which is which, and lets you vote. Both lanes run the same `IChatClient` code.

## Pick the right model for the job

Once you have more than one `IChatClient`, you’ll want to choose between them per request. A planning task deserves your strongest model, routine work doesn’t, and an outage at one provider shouldn’t take your app down. MEAI now has routing and failover clients for this.

```csharp
#:package Microsoft.Extensions.AI@11.1.0
#:property NoWarn=$(NoWarn);MEAI001

// Send planning and other hard tasks to claude. Everything else goes to gpt.
IChatClient router = RoutingChatClient.Create((context, ct) =>
    new(context.ChatOptions?.Reasoning?.Effort >= ReasoningEffort.High ? claude : gpt));

// If the cloud call fails, a local model keeps the app answering.
IChatClient app = new OrderedFailoverChatClient([router, localModel]);

var plan = await app.GetResponseAsync("Plan the migration to .NET 11.",
    new ChatOptions { Reasoning = new() { Effort = ReasoningEffort.High } });
var summary = await app.GetResponseAsync("Summarize this changelog.");
```

`RoutingChatClient` calls your selector on every request and forwards the call to the client you return. Here the selector reads the reasoning effort the app asks for, so the caller says how hard the task is. `OrderedFailoverChatClient` tries clients in order, falling back only if the current client fails before producing output. Both are `IChatClient` implementations themselves, so your app calls them like any other chat client. The example assumes `claude`, `gpt`, and `localModel` are already configured.

![Diagram: a router sends hard tasks to claude and everyday work to gpt, then falls back to a local model](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-routing.webp)

To judge complexity from the request itself instead of by rules, `SemanticRoutingChatClient` compares each request to examples you give it, using embeddings. Or your selector can ask an `IDecisionClient`, covered next, to classify the request.

[Routing and Failover for Microsoft.Extensions.AI](https://devblogs.microsoft.com/dotnet/routing-and-failover-for-microsoft-extensions-ai/) covers all four types and how options flow through them. If you want a local model in the mix, [Run local models in your .NET apps with Llama on Windows](https://devblogs.microsoft.com/dotnet/local-models-dotnet-llama-windows/) shows how to get one behind `IChatClient`, and [Serve open models with vLLM, .NET, and Aspire](https://devblogs.microsoft.com/dotnet/vllm-dotnet-aspire/) does the same with open models on your own GPUs.

## Ask for a decision, not a paragraph

A lot of AI calls aren’t really asking for text. Is this ticket about billing? How urgent is it? Does the customer want a refund? You can ask a chat model and parse what it writes. A *decision model* instead answers from the options you allow and tells you how sure it is.

![Diagram: the same ticket gets a paragraph from IChatClient and a typed record with a probability from IDecisionClient](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-decision.webp)

`IDecisionClient` is the new MEAI interface for those models. You list the questions you want answered and the options each one allows. The model answers each question with a probability, and MEAI fills in a typed result for you. Here a support ticket gets a category and the chance that the customer wants a refund:

```csharp
#:package Microsoft.Extensions.AI@11.1.0
#:property NoWarn=$(NoWarn);MEAI001

var ticket = new SupportTicket("T-1001", "I was charged twice this month. Can I get my money back?");

var definition = DecisionDefinition<TicketDecision>.Create(builder =>
{
    builder.Choice(result => result.Category);
    builder.BinaryProbability(result => result.RefundProbability, "Is the customer asking for a refund?");
});

DecisionResponse<TicketDecision> response = await decisions.GetDecisionAsync(ticket, definition);
Console.WriteLine($"{response.Result.Category}, refund: {response.Result.RefundProbability:P0}");

record SupportTicket(string Id, string Text);
record TicketDecision(TicketCategory Category, double RefundProbability);
enum TicketCategory { Billing, Technical, Account }
```

The example assumes `decisions` is an `IDecisionClient` that’s already configured. The same code works whether the model runs in Microsoft Foundry or on your laptop. [Introducing IDecisionClient](https://devblogs.microsoft.com/dotnet/decisions-dotnet-preview/) covers the packages, the providers, and how to pick a threshold. To see decisions inside an agent, read [Build a .NET decision agent with Microsoft Agent Framework and Foundry](https://devblogs.microsoft.com/dotnet/build-a-decisionpowered-dotnet-agent-with-microsoft-agent-framework-and-microsoft-foundry/).

## Extract content from documents

A model only knows the data it was trained on and the messages you send it. It doesn’t have your data, and that’s usually the context that matters most. For most apps, that data lives in PDFs, scans, and slide decks. This year, the stack added building blocks that turn those documents into context a model can use.

- **Extraction.** `DocumentExtractionClient` turns a document into sections of text, tables, and images, whichever provider does the extraction.
- **Ingestion.** `Microsoft.Extensions.DataIngestion` chunks and enriches that content. The new `DocumentTokenChunker` splits by token count with a tokenizer from `Microsoft.ML.Tokenizers`. [Introducing Data Ingestion Building Blocks](https://devblogs.microsoft.com/dotnet/introducing-data-ingestion-building-blocks-preview/) explains the pipeline.
- **Vector data.** `Microsoft.Extensions.VectorData.Abstractions` moved into the dotnet/extensions repo, so it now ships alongside MEAI. [Vector Data in .NET](https://devblogs.microsoft.com/dotnet/vector-data-in-dotnet--building-blocks-for-ai-part-2/) shows how to use it.

![Diagram: documents flow through extract, chunk, embed, and store steps, with AI Community Toolkit providers plugged in](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-documents.webp)

```csharp
#:package Microsoft.Extensions.DocumentExtraction@11.0.0-preview.1.26560.3
#:package CommunityToolkit.DocumentExtraction.PdfPig@1.0.0-preview
#:property NoWarn=$(NoWarn);MEDE0001;EXTEXP0019;CTDE0001

using CommunityToolkit.DocumentExtraction.PdfPig;
using Microsoft.Extensions.DocumentExtraction;
using Microsoft.Extensions.Documents;

using DocumentExtractionClient extractor = new PdfPigDocumentExtractionClient();

await using var input = File.OpenRead("handbook.pdf");
ExtractionDocument document = await extractor.ExtractAsync(input, "handbook.pdf", "application/pdf");
Console.WriteLine($"{document.Sections.Count} sections");
```

To extract content from scans instead, swap PdfPig for a vision model behind any `IChatClient`, or for a cloud service. The rest of your code stays the same. [Introducing DocumentExtractionClient](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/) walks through the providers and the ingestion pipeline. [Add semantic search to Jellyfin with the .NET AI stack](https://devblogs.microsoft.com/dotnet/jellyfin-semantic-search-dotnet-ai-stack/) puts all three to work in a real app.

## Meet the AI Community Toolkit

The building blocks work best when the team that builds a service also ships its provider. For chat, that’s already happening: the OpenAI and Anthropic SDKs implement `IChatClient` themselves. If you build a model, a database, or a document service, the abstractions are designed so you can ship a provider alongside your own SDK. Providers are only part of the picture, though. Most of the value is in middleware and libraries: build caching, telemetry, or an evaluator against the abstractions, and it works with every provider.

To help you get started with vector stores and document extraction, the [AI Community Toolkit](https://github.com/CommunityToolkit/AI) offers a set of implementations you can use today. The PdfPig extractor in the previous section is one of its packages. The toolkit has two families of packages:

- **Vector stores.** `CommunityToolkit.VectorData.*` packages implement `Microsoft.Extensions.VectorData` for In-Memory, Azure AI Search, Azure Cosmos DB, Azure DocumentDB, PostgreSQL, Qdrant, Redis, SQL Server, and Weaviate. They’re stable. Chroma, Milvus, and SQLite (sqlite-vec) are in preview.
- **Document extraction.** `CommunityToolkit.DocumentExtraction.*` packages extract content with PdfPig, Azure Content Understanding, Azure Document Intelligence, Mistral, or a vision language model behind any `IChatClient`. They’re in preview.

If you use vector stores from Semantic Kernel, this is the change to know about. Those connectors never depended on Semantic Kernel. They only implemented the VectorData abstractions, so they moved out of the Semantic Kernel repo and into the toolkit, where any .NET app can use them. The old `Microsoft.SemanticKernel.Connectors.*` packages are deprecated on NuGet, and each one points to its replacement.

![Diagram: Semantic Kernel vector store packages map to CommunityToolkit.VectorData packages, and your VectorData code stays](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-toolkit-move.webp)

For most connectors, moving over is a package swap and a namespace swap:

```diff
- <PackageReference Include="Microsoft.SemanticKernel.Connectors.Qdrant" Version="1.74.0-preview" />
+ <PackageReference Include="CommunityToolkit.VectorData.Qdrant" Version="1.0.1" />
```

Then change `using Microsoft.SemanticKernel.Connectors.Qdrant;` to `using CommunityToolkit.VectorData.Qdrant;`. Your collections, records, and searches don’t change, because they’re written against `Microsoft.Extensions.VectorData`. The two Azure Cosmos DB connectors were also renamed. The NoSQL one is now `CommunityToolkit.VectorData.AzureCosmosDB` (`CosmosVectorStore`, `AddCosmosVectorStore`), and the MongoDB vCore one is now `CommunityToolkit.VectorData.AzureDocumentDB` (`DocumentDBVectorStore`, `AddDocumentDBVectorStore`). The [vector stores documentation](https://learn.microsoft.com/dotnet/ai/vector-stores/overview) lists every provider and its package.

## Listen and speak

Text isn’t the only way in or out. MEAI already had an interface for speech to text (`ISpeechToTextClient`). This year it added two more: `ITextToSpeechClient` for turning text into audio, and `IRealtimeClient` for live voice conversations.

```csharp
#:package Microsoft.Extensions.AI.OpenAI@11.1.0
#:property NoWarn=$(NoWarn);MEAI001

using Microsoft.Extensions.AI;
using OpenAI;

using ITextToSpeechClient speech = new OpenAIClient(Environment.GetEnvironmentVariable("OPENAI_API_KEY"))
    .GetAudioClient("gpt-4o-mini-tts")
    .AsITextToSpeechClient();

TextToSpeechResponse response = await speech.GetAudioAsync(
    "Your order shipped today.", new() { VoiceId = "alloy" });

DataContent audio = response.Contents.OfType<DataContent>().First();
await audio.SaveToAsync("order-update.mp3");
```

`DataContent.SaveToAsync` and `LoadFromAsync` are new too. They’re handy whenever a model sends you a file or you need to send it one.

A realtime session works more like a phone call than a request. You open a session, stream audio in, and read messages as they come back:

```csharp
using IRealtimeClient realtime = new OpenAIRealtimeClient(apiKey, "gpt-realtime");
await using IRealtimeClientSession session = await realtime.CreateSessionAsync(
    new() { Instructions = "You help customers check on their orders." });

await session.SendAsync(new InputAudioBufferAppendRealtimeClientMessage(new DataContent(pcm, "audio/pcm")));

await foreach (RealtimeServerMessage message in session.GetStreamingResponseAsync())
{
    if (message.Type == RealtimeServerMessageType.OutputAudioTranscriptionDelta &&
        message is OutputTextAudioRealtimeServerMessage { Text: { } text })
    {
        Console.Write(text);
    }
}
```

For a local example, [Beyond Chat: live Speech-to-Text with Foundry Local and C#](https://devblogs.microsoft.com/dotnet/foundry-local-live-speech-to-text-csharp/) runs speech recognition on your own machine. For a full voice app, [RT.Assistant: A Multi-Agent Voice Bot Using .NET and OpenAI](https://devblogs.microsoft.com/dotnet/rt-assistant-a-realtime-multiagent-voice-bot-using-dotnet-and-open-ai-api/) pairs the OpenAI Realtime API with MEAI.

## Give models tools, with approvals

Tools are how a model takes action, and several tool APIs that were experimental a year ago are now stable:

- **Hosted tools.** `HostedImageGenerationTool` joins `HostedCodeInterpreterTool` and `HostedWebSearchTool` as a stable tool that runs on the provider’s side.
- **Hosted MCP servers.** `HostedMcpServerTool` points the provider at a remote MCP server, and `ApprovalMode` controls which calls need your OK.
- **Approvals.** Wrap a function in `ApprovalRequiredAIFunction`, and the model’s call comes back to you as a `ToolApprovalRequestContent` before it runs. You answer with `request.CreateResponse(approved)`.

```csharp
ChatOptions options = new()
{
    Tools =
    [
        new HostedWebSearchTool(),
        new HostedMcpServerTool("learn", "https://learn.microsoft.com/api/mcp")
        {
            ApprovalMode = HostedMcpServerToolApprovalMode.NeverRequire,
        },
        new ApprovalRequiredAIFunction(AIFunctionFactory.Create(RefundOrder)),
    ],
};
```

The `learn` server in that example is the [Microsoft Learn MCP Server](https://devblogs.microsoft.com/dotnet/microsoft-learn-mcp-server-elevates-development/), which gives a model up-to-date Microsoft documentation. For policy checks on MCP tool calls beyond a yes or no, see [Governing MCP tool calls in .NET with the Agent Governance Toolkit](https://devblogs.microsoft.com/dotnet/governing-mcp-tool-calls-in-dotnet-with-the-agent-governance-toolkit/).

![Diagram: an approval round-trip where the app gets ToolApprovalRequestContent, approves it, and then RefundOrder runs](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/meai-dotnet-11-approvals.webp)

Some newer additions go further. `HostedToolSearchTool` lets a model find tools when it needs them, instead of loading every definition up front. `IHostedFileClient` uploads and manages files on the provider, for tools like code interpreter. `ToolApprovalRequestContent.RequiresConfirmation` tells you whether a call really needs someone to approve it, or whether your app can approve it without asking.

## Observe and evaluate your app

When an AI feature misbehaves, you need to see what it did. `UseOpenTelemetry()` is up to date with the OpenTelemetry semantic conventions for generative AI. It records spans for tools that run on the provider’s side, and it emits streaming metrics such as time to first chunk. Any OpenTelemetry backend, including the Aspire dashboard, can show them.

For quality, `Microsoft.Extensions.AI.Evaluation` has a redesigned HTML report with overview, cases, history, and comparison views. Quality metrics also fail closed now: if an evaluator can’t produce a valid score, the metric fails instead of passing.

## Around the stack

Here’s what’s new in the libraries that build on these building blocks:

- **MCP.** The MCP C# SDK [went stable with v1.0](https://devblogs.microsoft.com/dotnet/release-v10-of-the-official-mcp-csharp-sdk/) and then [reached v2.0](https://devblogs.microsoft.com/dotnet/announcing-v20-of-the-official-mcp-csharp-sdk/), with stateless HTTP by default. Tasks for long-running requests now live in `ModelContextProtocol.Extensions.Tasks`, and v2.4 added MCP Skills in `ModelContextProtocol.Extensions.Skills`. The .NET 11 SDK includes the `dotnet new mcpserver` template.
- **Agents.** [Microsoft Agent Framework](https://devblogs.microsoft.com/dotnet/microsoft-agent-framework-building-blocks-for-ai-part-3/) turns any `IChatClient` into an agent with `AsAIAgent`, and you can [deploy it as a Foundry hosted agent](https://devblogs.microsoft.com/dotnet/from-dotnet-run-to-foundry-hosted-agent-in-3-lines-of-csharp/).
- **Agent UI.** The [AG-UI SDK for .NET](https://devblogs.microsoft.com/dotnet/ag-ui-dotnet-sdk/) and [agentic UI components for Blazor](https://devblogs.microsoft.com/dotnet/build-agentic-ui-blazor/) put an agent in front of your users.
- **GitHub Copilot.** The [GitHub Copilot SDK for .NET](https://github.com/github/copilot-sdk/tree/main/dotnet) builds on `Microsoft.Extensions.AI.Abstractions`. The custom tools you give a Copilot session are `AIFunction`s, so tools you’ve written for `IChatClient` work there too.

## Notable changes

Most apps can update their packages and rebuild. A few things were removed or moved along the way:

- **Azure AI Inference.** `Microsoft.Extensions.AI.AzureAIInference` was removed. Use `Microsoft.Extensions.AI.OpenAI` with your Microsoft Foundry endpoint.
- **OpenAI Assistants.** Support for the Assistants API was removed. Move to the Responses API.
- **OpenAI diagnostics.** OpenAI-specific experimental APIs now report the OpenAI SDK’s diagnostic IDs, such as `OPENAI001`, instead of `MEAI001`.
- **Tool reduction.** The experimental tool reduction APIs were removed. To give a model fewer tools at a time, look at `HostedToolSearchTool`.
- **Semantic Kernel vector stores.** Switch to `CommunityToolkit.VectorData.*`, as described earlier.

For the full list, see the [dotnet/extensions releases](https://github.com/dotnet/extensions/releases).

## What experimental means

Routing, decisions, document extraction, data ingestion, speech, realtime, and some tool APIs are experimental. Their designs are in place, but the details aren’t final until more apps use them and more providers implement them, so they can still change. The more providers implement an API, and the more feedback confirms its design, the sooner we can mark it stable. The core you already depend on, like `IChatClient`, `IEmbeddingGenerator`, tools, telemetry, and vector data, is stable. You opt in to experimental APIs by suppressing their diagnostic, such as `MEAI001`, only in the code that uses them, so the rest of your app isn’t affected. If you try one of these APIs, we’d love to hear how it fits your app, especially where it doesn’t.

## Next steps

- **Start a new app** with the [AI Chat Web App template](https://learn.microsoft.com/dotnet/ai/quickstarts/ai-templates). Run `dotnet new install Microsoft.Extensions.AI.Templates`, then `dotnet new aichatweb`.
- **Read the deep dives** on [routing and failover](https://devblogs.microsoft.com/dotnet/routing-and-failover-for-microsoft-extensions-ai/), [decisions](https://devblogs.microsoft.com/dotnet/decisions-dotnet-preview/), and [document extraction](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/).
- **Find a vector store provider** in the [vector stores documentation](https://learn.microsoft.com/dotnet/ai/vector-stores/overview).
- **Learn the building blocks** in the [`Microsoft.Extensions.AI` documentation](https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai).
- **Get the slides** from [our .NET Conf 2026 session](https://github.com/dotnetConf/2026/tree/main/Technical/BRK005).

Thanks to everyone who filed issues, sent pull requests, and built providers this year. If something doesn’t work the way you expect, [open an issue in dotnet/extensions](https://github.com/dotnet/extensions/issues). We’d love to hear what you’re building, so share it in the comments.
