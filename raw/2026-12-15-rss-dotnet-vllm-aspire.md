---
source: "https://devblogs.microsoft.com/dotnet/vllm-dotnet-aspire/"
title: "Serve open models with vLLM, .NET, and Aspire"
author: "Luis Quintanilla"
date_published: "2026-12-09"
date_clipped: "2026-12-15"
category: ".NET Ecosystem"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling", "Azure & Cloud"]
---

# Serve open models with vLLM, .NET, and Aspire

Open models, like the ones on Hugging Face, give you a lot of control. You pick the model, you decide where it runs, and your data stays inside infrastructure you own. The tricky part is serving those models well. Someone has to load them onto a GPU, handle many requests at once, and expose an API your apps can call.

That’s what vLLM does. With the new vLLM integrations in the [Aspire Community Toolkit](https://github.com/CommunityToolkit/Aspire), it takes a few lines of C# to run vLLM next to your .NET apps, on your machine or in Azure.

In this post, you’ll:

- Learn what vLLM is and when to use it.
- Start from the .NET AI Chat Web App template and swap its model provider for vLLM.
- Chat with your own documents from .NET through `IChatClient` and `IEmbeddingGenerator`.
- Use a vision-language model (VLM) with `DocumentExtractionClient` to read scanned PDFs.
- Deploy everything to Azure Container Apps serverless GPUs with `aspire deploy`.

You can find the complete code in the [vLLM, .NET, and Aspire sample repository](https://github.com/luisquintanilla/vllm-dotnet-aspire).

## What is vLLM?

[vLLM](https://docs.vllm.ai/) is an open source inference server for large language models. You tell it which model to serve, usually by its name on Hugging Face. vLLM downloads the weights, loads them onto your GPU, and serves them over an HTTP API.

Four features make vLLM well suited to serving models in production:

- **It’s fast with many users.** vLLM manages GPU memory in small blocks (a technique called PagedAttention) and adds new requests to batches that are already running (continuous batching). In plain terms, it keeps the GPU busy and serves many concurrent requests without running out of memory.
- **It speaks the OpenAI API.** vLLM exposes OpenAI-compatible endpoints like `/v1/chat/completions` and `/v1/embeddings`. Any OpenAI client can talk to it.
- **It runs a huge catalog of models.** Chat models, VLMs, and embedding models all work, often on the day they’re released. Hugging Face is the most common source, but vLLM can also load models from a local folder or from ModelScope.
- **It ships as a container.** The official `vllm/vllm-openai` image runs on NVIDIA GPUs, and a CPU image is available for testing on machines without one.

![Diagram: vLLM loads model weights onto the GPU, batches requests, and serves an OpenAI-compatible API to .NET and other apps](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/vllm-aspire-how-vllm-works.webp)

### When should you use vLLM?

There’s no single right way to run a model. Here’s a quick way to choose:

| If you want to… | Consider |
| --- | --- |
| Run a model on your own PC for yourself | [Llama on Windows](https://devblogs.microsoft.com/dotnet/local-models-dotnet-llama-windows/), [Ollama](https://ollama.com/), or [Foundry Local](https://learn.microsoft.com/azure/foundry-local/what-is-foundry-local) |
| Use a hosted model without managing infrastructure or GPUs | [Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/) |
| Serve an open model to many users on GPUs you control | vLLM |

vLLM is built for the last row, a GPU server that many users or services share.

## What you’ll build

You’ll take the chat app from the [AI Chat Web App template](https://learn.microsoft.com/dotnet/ai/quickstarts/ai-templates) and run it entirely on open models served by vLLM. The app answers questions about a set of documents and cites its sources.

![Architecture diagram: a .NET chat app calls a GPU vLLM server for chat and PDF reading, and a CPU vLLM server for embeddings](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/vllm-aspire-architecture.webp)

The app uses two vLLM servers:

- **`vllm`** serves `Qwen/Qwen3-VL-8B-Instruct`, a VLM. A VLM understands both text and images, so this one model powers the chat (including tool calling) *and* reads scanned PDF pages. On Azure, it runs on a serverless GPU.
- **`vllm-embeddings`** serves `Qwen/Qwen3-Embedding-0.6B`, a small embedding model used for semantic search. It’s small enough to run on CPU, so it doesn’t need a second GPU.

vLLM serves one model per server, which is why there are two. Aspire starts both, wires up their connection strings, and deploys them alongside the web app.

## What you’ll need

- [.NET 11 SDK](https://dotnet.microsoft.com/download)
- [Aspire CLI](https://aspire.dev/get-started/install-cli/) 17.0 or later
- A container runtime, such as [Docker Desktop](https://www.docker.com/products/docker-desktop/) or Podman
- An NVIDIA GPU with the NVIDIA Container Toolkit, if you want fast local inference (optional)
- An Azure subscription with [serverless GPU quota for Azure Container Apps](https://learn.microsoft.com/azure/container-apps/gpu-serverless-overview), to deploy

You don’t need a GPU to follow along. Without one, the sample runs vLLM’s CPU image with a smaller model. It’s slow, but it works.

## Start from the AI Chat Web App template

The [AI Chat Web App template quickstart](https://learn.microsoft.com/dotnet/ai/quickstarts/ai-templates) walks through the template in detail. Install the templates and create an app that uses Aspire and a local vector store:

```bash
dotnet new install Microsoft.Extensions.AI.Templates
dotnet new aichatweb -n VllmChat --provider ollama --vector-store local --aspire
```

If you installed the templates before, the `install` command updates them to the latest version. The steps in this post assume a recent version.

You get three projects:

- **VllmChat.AppHost** is the Aspire AppHost that starts the model server and the web app.
- **VllmChat.Web** is a Blazor chat app that ingests documents from `wwwroot/Data` and answers questions about them.
- **VllmChat.ServiceDefaults** holds shared health checks and OpenTelemetry setup.

The Ollama provider is a convenient starting point because it already runs the model server as a container from the AppHost. Next, you’ll swap it for vLLM.

## Swap the AppHost to vLLM

Replace the Ollama hosting package with the vLLM hosting integration:

```bash
cd VllmChat/VllmChat.AppHost
dotnet remove package CommunityToolkit.Aspire.Hosting.Ollama
dotnet add package CommunityToolkit.Aspire.Hosting.VLLM
```

The hosting integration comes down to two calls. `AddVLLM` adds a vLLM server, and `AddModel` tells it which Hugging Face model to serve. The model resource is what your other projects reference.

Replace the Ollama resources in `AppHost.cs` with two vLLM servers. Most of the file picks a model and a device; the vLLM integration calls are `AddVLLM`, `WithGPUSupport`, `AddModel`, and `WithDataVolume`:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// Run on an NVIDIA GPU with: aspire run -- --VLLM:Device gpu
var useGpu = string.Equals(builder.Configuration["VLLM:Device"], "gpu", StringComparison.OrdinalIgnoreCase)
    || builder.ExecutionContext.IsPublishMode;

var chatModel = useGpu ? "Qwen/Qwen3-VL-8B-Instruct" : "Qwen/Qwen3-VL-2B-Instruct";

// On CPU, size vLLM's startup image profiling to the app's PDF pages (rendered at 150 DPI).
var imageLimits = useGpu
    ? """{"image":2,"video":0}"""
    : """{"image":{"count":2,"width":1280,"height":1664},"video":0}""";

// vLLM server #1: chat, tool calling, and vision.
var vllm = builder.AddVLLM("vllm")
    .WithArgs(
        "--max-model-len", "16384",
        "--enable-auto-tool-choice",
        "--tool-call-parser", "hermes",
        "--limit-mm-per-prompt", imageLimits);

if (useGpu)
{
    vllm.WithGPUSupport();
}
else
{
    UseCpuImage(vllm);
}

var chat = vllm.AddModel("chat", chatModel);

// vLLM server #2: embeddings, on CPU.
var vllmEmbeddings = builder.AddVLLM("vllm-embeddings")
    .WithArgs("--runner", "pooling", "--max-model-len", "8192");
UseCpuImage(vllmEmbeddings);

var embeddings = vllmEmbeddings.AddModel("embeddings", "Qwen/Qwen3-Embedding-0.6B");

if (builder.ExecutionContext.IsRunMode)
{
    // Cache downloaded models between runs.
    vllm.WithDataVolume();
    vllmEmbeddings.WithDataVolume();
}

builder.AddDotnetProject("aichatweb-app", "../VllmChat.Web/VllmChat.Web.csproj")
    .WithExternalHttpEndpoints()
    .WithReference(chat)
    .WithReference(embeddings)
    .WaitFor(chat)
    .WaitFor(embeddings);

builder.Build().Run();

static void UseCpuImage(IResourceBuilder<VLLMResource> server) =>
    server
        .WithImage("vllm/vllm-openai-cpu", "v0.33.0")
        .WithEnvironment("VLLM_CPU_KVCACHE_SPACE", "2")
        .WithArgs("--dtype", "bfloat16");
```

Here’s what the integration handles for you:

- **`AddVLLM`** runs the `vllm/vllm-openai` container and exposes its OpenAI-compatible endpoint. It also gives the container the extra shared memory vLLM’s engine needs, and adds a health check on vLLM’s `/health` endpoint. That endpoint only succeeds once the model is loaded, so `WaitFor(chat)` keeps the web app from starting until the model can answer.
- **`AddModel`** sets the model the server loads. Its connection string carries both the server endpoint and the model name, so clients know where to send requests and which model to ask for. A server serves one model, so a second model means a second `AddVLLM`.
- **`WithGPUSupport()`** passes your NVIDIA GPU to the container.
- **`WithDataVolume()`** keeps downloaded models in a Docker volume, so you only download them once.
- **`WithArgs()`** passes anything else straight to the vLLM server.

A few of those server arguments matter more than they look:

- **`--enable-auto-tool-choice` and `--tool-call-parser hermes`** turn on tool calling. The template’s chat uses a search tool to look up documents, so without these flags, the model can’t search. The right parser depends on the model family; `hermes` is the one for Qwen models. The [vLLM tool calling docs](https://docs.vllm.ai/en/latest/features/tool_calling.html) list the others.
- **`--limit-mm-per-prompt`** caps how many images a single request can include, which keeps memory use predictable. At startup, vLLM also runs a test pass with the largest image the model accepts. On CPU, that pass took more than 30 minutes in my testing, so the CPU configuration caps the image size at the size of the app’s PDF pages. With the cap, the test pass took about 5 minutes.
- **`--runner pooling`** tells the second server to serve embeddings instead of generating text.
- **`--max-model-len`** sets the context window. Smaller values use less GPU memory.

The sample also exposes the model names and context length as configuration settings, so you can try other models without changing code.

## Swap the web app clients

In the web project, replace the Ollama client packages with the vLLM client integration, and add `Aspire.OpenAI` for embeddings:

```bash
cd ../VllmChat.Web
dotnet remove package CommunityToolkit.Aspire.OllamaSharp
dotnet remove package OllamaSharp
dotnet add package CommunityToolkit.Aspire.VLLM
dotnet add package Aspire.OpenAI --prerelease
```

Then register the clients in `Program.cs`:

```csharp
// Chat: the vLLM client integration reads the "chat" connection string from Aspire.
builder.AddVLLMClient("chat")
    .AddChatClient()
    .UseFunctionInvocation()
    .UseOpenTelemetry(configure: c =>
        c.EnableSensitiveData = builder.Environment.IsDevelopment());

// Embeddings: vLLM speaks the OpenAI API, so any OpenAI client works.
builder.AddOpenAIClient("embeddings", settings =>
    {
        settings.Endpoint = new Uri(settings.Endpoint!, "v1");
        settings.Key ??= "unused"; // vLLM doesn't require a key unless you start it with --api-key
    })
    .AddEmbeddingGenerator();
```

The code that uses the models doesn’t change. It already depends on `IChatClient` and `IEmbeddingGenerator<string, Embedding<float>>` from [Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai), so it doesn’t care which server is behind them. The same goes for document ingestion and search. The template’s [data ingestion](https://learn.microsoft.com/dotnet/ai/conceptual/data-ingestion) pipeline and [vector store](https://learn.microsoft.com/dotnet/ai/vector-stores/overview) embed text through `IEmbeddingGenerator`, so they use vLLM too.

A few details are worth calling out:

- **Swapping providers is a registration change.** Because the chat, ingestion, and search code all talk to the Microsoft.Extensions.AI abstractions, moving from Ollama to vLLM means changing packages and the client registration above. The same is true if you later move to Azure OpenAI or another provider.
- **`AddVLLMClient("chat").AddChatClient()` is the vLLM-specific part.** It reads the endpoint and model name from the `chat` connection string, registers `IChatClient`, and adds a health check against the vLLM server and tracing for its requests.
- **Embeddings use `Aspire.OpenAI` for now.** Embedding support for the vLLM client integration has been [merged](https://github.com/CommunityToolkit/Aspire/pull/2740) but isn’t in a released package yet. Until it ships, `Aspire.OpenAI` works because vLLM is OpenAI-compatible. vLLM’s connection string points at the server root, while the OpenAI client expects the `/v1` base path and a key, so the settings callback adds both.
- **Delete the template’s `AddOllamaResilienceHandler` call and its extension class.** It changes the timeouts for `HttpClient` instances created by `IHttpClientFactory`, but both OpenAI-based clients manage their own HTTP connections. Each request to vLLM gets a 100-second timeout and up to three retries, which is plenty for a model on a GPU.

Finally, update the vector size in `IngestedChunk.cs` to match the embedding model. `Qwen/Qwen3-Embedding-0.6B` produces 1,024-dimension vectors:

```csharp
public const int VectorDimensions = 1024;
```

One more change matters when you deploy. The template keeps the SQLite vector store in `AppContext.BaseDirectory`, next to the app’s binaries. .NET container images run as a non-root user that can’t write there, so ingestion fails with “unable to open database file”. Store the database in the user’s data folder instead:

```csharp
// Container images run as a non-root user that can't write to /app, so keep the
// local vector store in the user's data folder instead of next to the binaries.
var vectorStoreDirectory = Directory.CreateDirectory(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData, Environment.SpecialFolderOption.Create), "VllmChat"));
var vectorStorePath = Path.Combine(vectorStoreDirectory.FullName, "vector-store.db");
var vectorStoreConnectionString = $"Data Source={vectorStorePath}";
```

## Read scanned documents with a VLM

The template ingests Markdown and PDF files. A scanned PDF, though, is just pictures of pages, so there’s no text to extract. A VLM can read those pictures.

[`DocumentExtractionClient`](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/) is a new abstraction for turning documents into structured content, with pluggable providers. The Community Toolkit’s VLM provider uses any `IChatClient` that can see images. Because the chat model is already a VLM, you can reuse it. Swap the template’s PDF packages for the extraction packages:

```bash
dotnet remove package Microsoft.Extensions.DataIngestion.MarkItDown
dotnet add package Microsoft.Extensions.DocumentExtraction --prerelease
dotnet add package CommunityToolkit.DocumentExtraction.VisionLanguageModel --prerelease
dotnet add package PDFtoImage
```

vLLM VLMs accept images but not PDF files, so the PDF pages need to become images first. The extraction pipeline supports middleware, like the `IChatClient` pipeline in Microsoft.Extensions.AI, so the registration ends with a `Use` call that adds a small `PdfPageRenderingClient` from the sample:

```csharp
builder.Services.AddDocumentExtractionClient(services =>
    new VisionLanguageModelDocumentExtractionClient(
        services.GetRequiredService<IChatClient>(),
        new VisionLanguageModelDocumentExtractionClientOptions
        {
            Prompt = """
                Transcribe all of the text on this page into GitHub-flavored Markdown.
                Use headings for titles, lists for lists, and Markdown tables for tables.
                Reply with the Markdown only. Do not describe the page or add commentary.
                """,
        }))
    .Use(inner => new PdfPageRenderingClient(inner));
```

`PdfPageRenderingClient` derives from `DelegatingDocumentExtractionClient`. When it gets a PDF, it renders each page to a PNG, sends the pages to the VLM one at a time, and combines the results into one document. Other file types pass straight through:

```csharp
internal sealed class PdfPageRenderingClient(DocumentExtractionClient innerClient, int dpi = 150)
    : DelegatingDocumentExtractionClient(innerClient)
{
    public override async Task<ExtractionDocument> ExtractAsync(Stream stream, string identifier, string mediaType,
        DocumentExtractionOptions? options = null, CancellationToken cancellationToken = default)
    {
        if (mediaType != "application/pdf")
        {
            return await base.ExtractAsync(stream, identifier, mediaType, options, cancellationToken);
        }

        using var pdf = new MemoryStream();
        await stream.CopyToAsync(pdf, cancellationToken);

        var document = new ExtractionDocument(identifier);
        var pageNumber = 0;
        await foreach (var page in Conversion.ToImagesAsync(pdf.ToArray(), options: new(Dpi: dpi), cancellationToken: cancellationToken))
        {
            pageNumber++;
            using (page)
            using (var png = page.Encode(SKEncodedImageFormat.Png, 100).AsStream())
            {
                var extracted = await base.ExtractAsync(png, $"{identifier}#page={pageNumber}", "image/png", options, cancellationToken);
                foreach (var section in extracted.Sections)
                {
                    document.Sections.Add(section);
                }
            }
        }

        return document;
    }
}
```

The sample updates the template’s `DocumentReader` to connect document extraction to the data ingestion pipeline, the same bridge the [DocumentExtractionClient post](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/) shows. For a PDF, it asks the extraction client for the document and hands the result to the template’s Markdown reader:

```csharp
private async Task<IngestionDocument> ReadPdfAsync(Stream source, string identifier, CancellationToken cancellationToken)
{
    var extracted = await extractionClient.ExtractAsync(source, identifier, "application/pdf", cancellationToken: cancellationToken);

    using var markdown = new MemoryStream(Encoding.UTF8.GetBytes(ExtractionMarkdown.From(extracted)));
    return await _markdownReader.ReadAsync(markdown, identifier, "text/markdown", cancellationToken);
}
```

Why go through Markdown? The VLM returns each page’s Markdown as plain text. `ExtractionMarkdown.From`, a small helper in the sample, joins that text back into one Markdown document, and the Markdown reader parses its headings and tables. That structure is what the template’s chunker uses to split the document, so everything after this point works unchanged. This also replaces the MarkItDown MCP server that the template uses for PDFs, so you can remove that container from the AppHost.

![Diagram: PDF pages are rendered to images, Qwen3-VL transcribes them to Markdown, and the Markdown is chunked and embedded](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/vllm-aspire-scanned-pdf-flow.webp)
`DocumentExtractionClient` and the VLM provider are in preview, and page rendering support is being added to the provider. When it ships, delete the `Use` call and the middleware class. The reader doesn’t change.

## Run it locally

From the solution folder, start the AppHost:

```bash
aspire run
```

With an NVIDIA GPU, pass the device setting instead:

```bash
aspire run -- --VLLM:Device gpu
```

The Aspire dashboard shows both vLLM servers, their logs, and their health. The first run downloads the container images and model weights, so give it a few minutes. When both servers are healthy, you can try the OpenAI-compatible API directly. Use the `vllm` endpoint from the dashboard:

```bash
curl http://localhost:<port>/v1/models
```

Then open the `aichatweb-app` endpoint and ask a question. The app ingests the documents in `wwwroot/Data` the first time you ask, so the first answer takes a while. On CPU, it’s slow. On my 16-core machine without a GPU, with the model weights already downloaded, both vLLM servers took 10 to 15 minutes to start, and the first answer took about 15 minutes. Your times will vary with your hardware. Transcribing a PDF page on CPU also takes longer than the client’s default 100-second request timeout, so on CPU only the Markdown document gets ingested. To chat with the PDF, use a GPU.

## Deploy to Azure Container Apps with serverless GPUs

[Azure Container Apps serverless GPUs](https://learn.microsoft.com/azure/container-apps/gpu-serverless-overview) give you NVIDIA A100 and T4 GPUs on demand. You pay per second while a replica is running, and the app can scale to zero when it’s idle. That’s a good fit for a vLLM server.

Aspire deploys to Container Apps from the same AppHost, but a GPU model server needs a few things that a typical web app doesn’t. If your AppHost doesn’t already reference it, add the Container Apps hosting package:

```bash
cd ../VllmChat.AppHost
dotnet add package Aspire.Hosting.Azure.AppContainers
```

### Add a GPU workload profile

Serverless GPUs are a workload profile on the Container Apps environment. Add the environment and the profile in `AppHost.cs`, along with a setting for the minimum number of GPU replicas:

```csharp
using Aspire.Hosting.Azure;
using Azure.Provisioning;
using Azure.Provisioning.AppContainers;

// ...

var gpuProfileName = "gpu";
var gpuProfileType = builder.Configuration["VLLM:AcaGpuProfile"] ?? "Consumption-GPU-NC24-A100";
var gpuMinReplicas = int.TryParse(builder.Configuration["VLLM:MinReplicas"], out var minReplicas) ? minReplicas : 0;

var acaEnvironment = builder.AddAzureContainerAppEnvironment("aca-env");
acaEnvironment.ConfigureInfrastructure(infra =>
{
    var environment = infra.GetProvisionableResources().OfType<ContainerAppManagedEnvironment>().Single();
    environment.WorkloadProfiles.Add(new ContainerAppWorkloadProfile
    {
        Name = gpuProfileName,
        WorkloadProfileType = gpuProfileType,
    });
});
```

The smaller, cheaper T4 GPU (`Consumption-GPU-NC8as-T4`) has 16 GB of memory, which isn’t enough for this model. Use it with a smaller or quantized model. GPU types are available in [specific regions](https://learn.microsoft.com/azure/container-apps/gpu-serverless-overview#supported-regions), and new subscriptions need to [request GPU quota](https://learn.microsoft.com/azure/container-apps/gpu-serverless-overview#request-serverless-gpu-quota) first.

### Configure the vLLM container app

`WithGPUSupport()` is a `docker run` setting, so it doesn’t carry over to Azure. Instead, customize the generated container app with `PublishAsAzureContainerApp`:

```csharp
if (useGpu)
{
    vllm.WithGPUSupport()
        .PublishAsAzureContainerApp((infra, app) => ConfigureVllmApp(app, gpuProfileName, gpuProfileType, gpuMinReplicas));
}

static void ConfigureVllmApp(ContainerApp app, string workloadProfile, string workloadProfileType, int minReplicas)
{
    app.WorkloadProfileName = workloadProfile;
    app.Template.Scale.MinReplicas = minReplicas;
    app.Template.Scale.MaxReplicas = 1;

    // Wait 15 minutes without traffic before scaling to zero. The default (5 minutes) is shorter than
    // vLLM's cold start, so a new revision would scale to zero before it ever became ready.
    app.Template.Scale.CooldownPeriod = 900;

    // Each serverless GPU replica gets the whole GPU, so ask for all of the profile's CPU and memory.
    var (cpu, memory) = workloadProfileType switch
    {
        "Consumption-GPU-NC24-A100" => (24, "220Gi"),
        "Consumption-GPU-NC8as-T4" => (8, "56Gi"),
        _ => (4, "8Gi"),
    };
    var container = app.Template.Containers.Single().Value!;
    container.Resources.Cpu = cpu;
    container.Resources.Memory = memory;

    // Model downloads and warm-up take a while, and Hugging Face download speeds vary. If the probe gives up,
    // the container restarts and the download starts over, so allow about an hour (240 checks, 15 seconds apart).
    container.Probes.Add(new ContainerAppProbe
    {
        ProbeType = ContainerAppProbeType.Startup,
        HttpGet = new ContainerAppHttpRequestInfo { Path = "/health", Port = 8000 },
        InitialDelaySeconds = 30,
        PeriodSeconds = 15,
        FailureThreshold = 240,
    });

    // vLLM uses shared memory. Container Apps doesn't support --shm-size, so mount a scratch volume instead.
    app.Template.Volumes.Add(new ContainerAppVolume { Name = "shm", StorageType = ContainerAppStorageType.EmptyDir });
    container.VolumeMounts.Add(new ContainerAppVolumeMount { VolumeName = "shm", MountPath = "/dev/shm" });
}
```

Here’s what each piece does:

- **Workload profile, CPU, and memory** place the app on the GPU profile and size it to match.
- **The startup probe** gives vLLM time to download the model and warm up before Container Apps decides it’s unhealthy. vLLM reports ready on `/health`. Download speeds from Hugging Face vary. In one of my runs, the weights took more than 20 minutes, longer than the window I first used. When the probe gives up, Container Apps restarts the container and the download starts over, so the sample allows about an hour: 240 checks, 15 seconds apart.
- **The `/dev/shm` volume** gives vLLM the shared memory it expects. Locally, the hosting integration handles this for you; on Container Apps, an `EmptyDir` volume does the same job.
- **`MinReplicas`** controls scale to zero. The sample reads it from the `VLLM:MinReplicas` setting and defaults to `0`.
- **`CooldownPeriod`** sets how long the app waits without traffic before it scales to zero. Container Apps defaults to 5 minutes, which is shorter than vLLM’s cold start. With the default, I watched a new revision scale back to zero before the model finished loading. The revision never became ready, and requests to it failed. A 15-minute cooldown avoids that and keeps the GPU around between bursts of use. The cooldown counts from the last request, not from when vLLM becomes ready, so it only helps if startup finishes within it. If yours might take longer, for example without a Hugging Face token, deploy with `VLLM__MinReplicas=1` or raise the cooldown.

The embedding server uses the same method with the regular `Consumption` profile, so it runs on CPU:

```csharp
var vllmEmbeddings = builder.AddVLLM("vllm-embeddings")
    .WithArgs("--runner", "pooling", "--max-model-len", "8192")
    .PublishAsAzureContainerApp((infra, app) => ConfigureVllmApp(app, workloadProfile: "consumption", workloadProfileType: "Consumption", minReplicas: 1));
```

### Deploy with aspire deploy

Sign in to Azure and deploy:

```bash
az login
aspire deploy
```

The Aspire CLI asks for your subscription, region, and resource group, then provisions the Container Apps environment, a container registry, and the three apps. It builds and pushes the web app’s image, and points the vLLM apps at the public vLLM images. When it finishes, it prints the web app’s URL.

**Tip**

Many organizations require Container Apps environments to run inside a virtual network. If a policy like that blocks your deployment, set the sample’s `Azure__UseVirtualNetwork` environment variable to `true` before you run `aspire deploy`, and the sample adds one.

### What to expect

Here’s what happened when I deployed the sample to an A100 in Sweden Central. These are numbers from my runs, not benchmarks. Your times will depend on the model, GPU, region, and configuration.

- The first `aspire deploy` took about 19 minutes, including provisioning the environment. Later deploys took about a minute.
- A cold start of the GPU app took about five and a half minutes. Pulling the 9.7 GB vLLM image took about 1.5 minutes, downloading 16 GB of model weights took 2 minutes, and vLLM took about 1.5 minutes to compile and warm up the model.
- The first question triggered ingestion. Reading the 12-page scanned PDF took about 40 seconds, roughly 3 seconds per page.
- Once warm, answers that included a document search came back in about 4 seconds.

The answers cite the documents they come from, including the scanned PDF:

![The chat app answering a question about a first aid kit and citing the scanned emergency survival kit PDF](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/vllm-aspire-chat-scanned-pdf.webp)

The slowest part of ingestion was the embedding server on CPU. Embedding the sample’s Markdown file took about 2.5 minutes, because the template’s semantic chunker embeds every sentence. For larger document sets, you have a few options:

- Give the embedding app more CPU.
- Use a chunker that makes fewer embedding calls, such as a header-based or token-based chunker.
- Run the embedding server on a GPU too. Because vLLM serves one model per server, that means a second GPU app, which you pay for separately.

## Cold starts, costs, and cleanup

Scale to zero is what makes serverless GPUs affordable for experiments. When nobody’s using the app, the GPU replica goes away and you stop paying for it. The trade-off is the cold start described earlier, so the first request after an idle period waits several minutes for the model to load.

Here’s what that looked like in my testing. After the app had been idle for 15 minutes, the GPU app had scaled to zero. I asked a question in the chat, and the request woke it up. vLLM was ready about six minutes later, and the chat request waited the whole time instead of failing. The OpenAI client that the vLLM integration creates retries a request that times out, and four attempts of 100 seconds each covered the cold start. Because I had just redeployed the web app, the same question also triggered document ingestion, so the first answer took about 11 minutes in total. After that, answers took seconds again.

![Timeline: the GPU app pulls the image, downloads weights, and warms up while the chat request retries until vLLM is ready](https://devblogs.microsoft.com/dotnet/wp-content/uploads/sites/10/2026/12/vllm-aspire-cold-start.webp)

To keep the model warm while you demo, deploy with one minimum replica:

```bash
VLLM__MinReplicas=1 aspire deploy
```

Remember that a warm GPU replica bills for every second it runs. Check the [Container Apps pricing page](https://azure.microsoft.com/pricing/details/container-apps/) for current rates.

A few ways to make cold starts shorter:

- **Use a smaller model.** Weight download and warm-up time grow with model size.
- **Download with a Hugging Face token.** Hugging Face applies lower [rate limits](https://huggingface.co/docs/hub/rate-limits) to anonymous requests, and counts them per IP address. Pass your [Hugging Face access token](https://huggingface.co/docs/hub/security-tokens) to vLLM with `WithHuggingFaceToken`. The sample does this when you set its `hf-token` parameter.
- **Cache the model weights.** Mount an Azure Files share at the Hugging Face cache path so replicas don’t download the model every time.
- **Pick a smaller GPU for smaller models.** The T4 profile costs less but doesn’t support every model or data type, so test your model on it first.

When you’re done, delete the resource group to remove everything you deployed:

```bash
az group delete --name <your-resource-group>
```

## Summary

You used vLLM to run a .NET AI chat app entirely on open models. The Community Toolkit’s hosting and client integrations replaced the template’s provider, a VLM and `DocumentExtractionClient` read the scanned PDF, and `aspire deploy` put it all on Azure Container Apps serverless GPUs.

Because the app talks to `IChatClient` and `IEmbeddingGenerator`, only the startup code knows it’s using vLLM. You can switch providers or models without touching the rest of your app.

## Next steps

- Create your own app with the [AI Chat Web App template](https://learn.microsoft.com/dotnet/ai/quickstarts/ai-templates), then swap in vLLM.
- Try the [vLLM, .NET, and Aspire sample](https://github.com/luisquintanilla/vllm-dotnet-aspire).
- Read about the [CommunityToolkit.Aspire.Hosting.VLLM](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.VLLM) and [CommunityToolkit.Aspire.VLLM](https://www.nuget.org/packages/CommunityToolkit.Aspire.VLLM) packages.
- Learn how to [extract documents in .NET with DocumentExtractionClient](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/).
- Explore the [.NET AI documentation](https://learn.microsoft.com/dotnet/ai/), including Microsoft.Extensions.AI and data ingestion.
- Browse the [models vLLM supports](https://docs.vllm.ai/en/latest/models/supported_models.html).
