---
source: "https://devblogs.microsoft.com/dotnet/jellyfin-semantic-search-dotnet-ai-stack/"
title: "Add semantic search to Jellyfin with the .NET AI stack"
author: "Luis Quintanilla"
date_published: "2026-12-07"
date_clipped: "2026-12-07"
category: ".NET Ecosystem"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Add semantic search to Jellyfin with the .NET AI stack

It’s December, and you want to watch something festive. Not too festive, though. You want some action in it, something like *Die Hard*, if you’re in the camp that counts it as a Christmas movie. That’s easy to describe and hard to search for. Nothing in the title says Christmas, and the genre just says action. Titles and genres don’t capture a mood, so you end up scrolling.

Your own media library has the same problem. The difference is that when you host it yourself, you can do something about it. That’s especially true with open-source, extensible software like [Jellyfin](https://jellyfin.org/), a media server built on .NET. Its plugins are .NET assemblies that run inside the server. Starting with [Jellyfin 12](https://github.com/jellyfin/jellyfin.org/blob/8e602e35292a38ad1a89eb29fe5a0b936d2338c9/blog/2026/09-07-jellyfin-release-12.0/index.mdx), a plugin can also answer searches and fill in the “More Like This” row on an item’s page.

In this post, you’ll see how to add semantic search to Jellyfin with the .NET AI building blocks, so you can describe what you’re in the mood for and find it, even when none of those words are in the title. A small plugin connects Jellyfin to a .NET service. The service does the AI work with Microsoft.Extensions.AI, DocumentExtraction, DataIngestion, and VectorData. Along the way, you’ll:

- See semantic search and More Like This working in Jellyfin.
- Follow a scanned book with no text layer, from PDF to searchable chunks that remember their page.
- Follow a query from a few words to a Jellyfin result that respects who can see what.
- Learn where to swap each building block, then run the sample yourself.

You can find the complete code in the [Jellyfin Semantic Discovery sample](https://github.com/luisquintanilla/jellyfin-semantic-discovery/tree/ebf708311952a5fa7b7f539c5db2ec440117a6b7). Every snippet links to its exact lines. If `DocumentExtractionClient` is new to you, start with [Introducing DocumentExtractionClient (preview)](https://devblogs.microsoft.com/dotnet/document-extraction-dotnet-preview/).

## See it in action

The demo library has three movies with captions, three audio episodes with transcripts, and four illustrated PDF books, all original content about the .NET AI stack.

The recording types a description into Jellyfin’s search box, opens a result, and scrolls to More Like This.

[<https://raw.githubusercontent.com/luisquintanilla/jellyfin-semantic-discovery/ebf708311952a5fa7b7f539c5db2ec440117a6b7/artifacts/ui/jellyfin-semantic-search.mp4>](https://raw.githubusercontent.com/luisquintanilla/jellyfin-semantic-discovery/ebf708311952a5fa7b7f539c5db2ec440117a6b7/artifacts/ui/jellyfin-semantic-search.mp4?_=1)

The query *documents into context for a model* doesn’t name any title. Jellyfin’s own results page lists the *Context Pipelines* audio episode under **Songs** and three books under **Books**.

Opening *Context Pipelines* shows the regular item page. Its **More Like This** row now comes from the same semantic index, so it suggests the other two episodes about AI workflows.

One of those three books, *Retrieval Field Notes*, is a scan. Its PDF holds pictures of pages and no text layer at all. A plain PDF reader returns nothing for it, so a keyword index would only ever know its title. The rest of this post shows how it ended up in those results.

## The shape of the solution

The solution has two main parts, a Jellyfin plugin and a semantic service.

The **plugin** runs in the Jellyfin server on .NET 10, Jellyfin’s runtime. It sends item text and book PDFs to the semantic service, asks it for search results and similar items, and hands Jellyfin back item IDs and scores. Jellyfin still owns the results page, permissions, and playback.

The **semantic service** is an ASP.NET Core minimal API on .NET 11, and every AI building block lives there. Model calls, PDF rendering, and their dependencies stay out of the server process, so you can change any of them without rebuilding the plugin.

Here’s where each building block fits:

- **Your app.** Jellyfin, plus a plugin that implements its search and similar-items contracts.
- **Context.** [Microsoft.Extensions.DocumentExtraction](https://learn.microsoft.com/dotnet/api/microsoft.extensions.documentextraction) reads PDFs, [Microsoft.Extensions.DataIngestion](https://learn.microsoft.com/dotnet/ai/conceptual/data-ingestion) splits them into chunks, and [Microsoft.Extensions.VectorData](https://learn.microsoft.com/dotnet/ai/vector-stores/overview) stores and searches the vectors in Qdrant.
- **Models.** [Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai) `IChatClient` and `IEmbeddingGenerator`, backed by Azure OpenAI and local models in Ollama.
- **Orchestration.** [Aspire](https://aspire.dev/) starts Qdrant, Ollama, the service, and Jellyfin with one command.

## Follow a scanned book

The plugin’s sync task sends each book’s PDF to the service with `PUT /index/books/{id}`. Before anything can be searched, the service has to turn those bytes into text, with its structure and the page each piece came from.

### PdfPig reads what it can

Microsoft.Extensions.DocumentExtraction gives every document reader one abstraction, `DocumentExtractionClient`. Bytes go in, and an `ExtractionDocument` comes out, with sections, headings, tables, figures, and their page numbers. You add behavior with middleware, which are classes that derive from [`DelegatingDocumentExtractionClient`](https://learn.microsoft.com/dotnet/api/microsoft.extensions.documentextraction.delegatingdocumentextractionclient) and wrap another client. It’s the same idea as middleware in ASP.NET Core.

The sample’s book reader starts with PdfPig, from the [.NET Community Toolkit for AI](https://github.com/CommunityToolkit/AI). It reads the text layer, headings included. The sample’s own middleware, `ScannedPageFallback`, wraps it ([PageReading.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PageReading.cs#L63-L73)):

```
// The first middleware you add is the outermost: logging, then the scanned-page fallback, then PdfPig.
builder.Services.AddKeyedDocumentExtractionClient(BookReader, _ => CreateTextReader())
    .UseLogging()
    .Use((inner, sp) => sp.GetService<IChatClient>() is { } chat
        ? new ScannedPageFallback(
            inner,
            CreateVisionReader(chat),
            minimumCharactersPerPage,
            forceVision,
            sp.GetRequiredService<ILogger<ScannedPageFallback>>())
        : inner);
```

`ScannedPageFallback` lets PdfPig read first, then counts the characters PdfPig found on each page. A page with 100 or fewer characters is probably a scan, so that page, and only that page, goes to a vision model ([ScannedPageFallback.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/ScannedPageFallback.cs#L43-L45)):

```
int[] scannedPages = Enumerable.Range(1, pageCount)
    .Where(page => forceVision || characters[page] <= minimumCharactersPerPage)
    .ToArray();
```

The vision model’s sections replace that page’s sections, in page order. A PDF that mixes typed and scanned pages keeps PdfPig’s text for the typed ones. The threshold is a heuristic. A typed page that’s mostly a picture goes to the vision model too, which costs a model call but still gets the page read.

### A vision model reads the rest

A vision model reads images, not PDFs, so each scanned page goes through a small stack of its own ([PageReading.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PageReading.cs#L108-L111)):

```
internal static PdfPageRasterizer CreateVisionReader(IChatClient chat) =>
    new PdfPageRasterizer(new PlainMarkdownRetry(
        new VisionLanguageModelDocumentExtractionClient(chat, new() { UseStructuredOutput = true }),
        new VisionLanguageModelDocumentExtractionClient(chat, new() { UseStructuredOutput = false })));
```

- [`PdfPageRasterizer`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PdfPageRasterizer.cs#L45-L66) renders one page to a PNG with PDFtoImage. It also stamps the page number on the result, because the model only ever sees one page.
- [`PlainMarkdownRetry`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PdfPageRasterizer.cs#L69-L93) asks for structured output first. If the reply doesn’t match the schema, it reads the page again as plain markdown. Small local models need that second chance more often.
- `VisionLanguageModelDocumentExtractionClient`, from the Community Toolkit, sends the image to an `IChatClient` and turns the reply into an `ExtractionDocument`.

That last detail matters. The reader takes an [`IChatClient`](https://learn.microsoft.com/dotnet/ai/ichatclient), not a specific SDK, so you can plug in any provider that implements it. Azure OpenAI, Ollama, or another provider all work with the same reader code.

### Fast model first, local model as a backup

A cloud model reads pages quickly, but the page images leave your machine. A local model is private and free, but it may be slower on your machine. You shouldn’t have to pick one forever, and one broken deployment shouldn’t stop your books from being read.

The sample registers each configured model as a keyed chat client. `page-reader` is an Azure OpenAI deployment, and `vision-model` is a local model in Ollama. Then [`OrderedFailoverChatClient`](https://learn.microsoft.com/dotnet/api/microsoft.extensions.ai.orderedfailoverchatclient) wraps them as the app’s one `IChatClient`.

`OrderedFailoverChatClient` is one of the routing chat clients in Microsoft.Extensions.AI. A routing chat client is an `IChatClient` that passes each request on to another `IChatClient`. This one tries its clients in order and moves to the next one when a client fails. To learn more, see [Routing and failover for Microsoft.Extensions.AI](https://devblogs.microsoft.com/dotnet/routing-and-failover-for-microsoft-extensions-ai/). Here’s how the sample registers it ([PageReading.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PageReading.cs#L44-L58)):

```
string[] routes = ResolveRoutes(builder.Configuration);
foreach (string route in routes)
{
    Providers[route](builder, route);
}

if (routes.Length > 0)
{
    // One IChatClient for the app. It tries each route in order and moves on when one fails
    // (each route's UseLogging() records the failure).
    builder.Services.AddChatClient(sp => new OrderedFailoverChatClient(
            routes.Select(route => sp.GetRequiredKeyedService<IChatClient>(route)).ToList(),
            leaveOpen: true))
        .UseLogging();
}
```

[`ResolveRoutes`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PageReading.cs#L82-L93) reads the order from `Reading:ChatRoutes`, which defaults to `page-reader` then `vision-model`, and skips any route without a connection string. If a client fails before it starts returning a response, the next one gets the request. Cancellation doesn’t trigger failover, and if every client fails, you get the last error.

One warning if you go local only. Vision models want a GPU. On a laptop CPU, `qwen3-vl:8b-instruct` took several minutes per page, which is longer than the service’s default request timeout. Give Ollama a GPU, or put Azure OpenAI first and keep the local model as the backup.

### Chunks that remember their page

We have the book’s text now, but an embedding model works best on short passages, and a search hit is far more useful when you know its page. Microsoft.Extensions.DataIngestion handles both with an `IngestionPipeline`, which connects a reader, a chunker, optional chunk processors, and a writer ([BookIngestion.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Ingestion/BookIngestion.cs#L51-L60)):

```
using VectorStoreWriter<string> writer = new(store, SemanticSearch.Dimensions, new()
{
    CollectionName = BookPages.CollectionName,
    IncrementalIngestion = true, // replaces this book's old chunks
});
using IngestionPipeline<string> pipeline = new(
    new ExtractionReader(reader),
    new HeaderChunker(new(Tokenizer) { MaxTokensPerChunk = 384 }),
    writer);
pipeline.ChunkProcessors.Add(new PageNumberProcessor(sha256));
```

- [`ExtractionReader`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Ingestion/ExtractionReader.cs#L15-L57) connects DocumentExtraction to DataIngestion. It’s an `IngestionDocumentReader` that wraps any `DocumentExtractionClient`. Headings stay headings, tables become markdown, and repeated page headers and footers are dropped.
- `HeaderChunker` is built in. It splits on those headings and keeps each chunk to 384 tokens, counted by a [Microsoft.ML.Tokenizers](https://learn.microsoft.com/dotnet/api/microsoft.ml.tokenizers) tokenizer.
- [`PageNumberProcessor`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Ingestion/PageNumberProcessor.cs#L10-L21) is an `IngestionChunkProcessor<string>`. It tags each chunk with the page it starts on and the PDF’s hash.
- `VectorStoreWriter` is built in. It writes each chunk to Qdrant’s `book-pages` collection, and the store’s embedding generator turns the text into a vector.

`ExtractionReader` and `PageNumberProcessor` are the sample’s own code. Each one extends a base class that DataIngestion provides, so the pipeline treats them just like the built-in pieces.

Before the pipeline runs, the service compares the PDF’s hash with the stored one and skips unchanged books, so a scan is read once until the file changes.

*Retrieval Field Notes* is now a set of vectors, each tagged with a page number. Next, we’ll show what happens when someone searches for it.

## Follow a query

### Find the closest matches

[`IEmbeddingGenerator`](https://learn.microsoft.com/dotnet/ai/conceptual/embeddings) turns text into a vector, a list of numbers where similar meanings land close together. Here it’s `embeddinggemma` in Ollama, which returns 768 numbers per text. VectorData stores those vectors and finds the closest ones, with Qdrant behind the [CommunityToolkit.VectorData.Qdrant](https://www.nuget.org/packages/CommunityToolkit.VectorData.Qdrant) connector. Each takes one registration in the service ([Program.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Program.cs#L10-L16)):

```
// Embeddings: a local Ollama model, exposed as IEmbeddingGenerator<string, Embedding<float>>.
builder.AddOllamaApiClient("embedding-model").AddEmbeddingGenerator();

// Vector store: the Qdrant container from the AppHost, exposed as a VectorStore.
// The store picks up the IEmbeddingGenerator above, so collections can search by text.
builder.AddQdrantClient("qdrant");
builder.Services.AddQdrantVectorStore(sp => sp.GetRequiredService<QdrantClient>());
```

There are two collections. `book-pages` holds the chunks you just followed. `media` holds one [record](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Search/MediaIndex.cs#L10-L23) per Jellyfin item, built from its title, overview, genres, tags, year, and caption or transcript text. A search embeds the query once and asks both ([SemanticSearch.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Search/SemanticSearch.cs#L21-L33)):

```
public async Task<IReadOnlyList<SearchHit>> SearchAsync(string query, int limit, CancellationToken cancellationToken)
{
    ReadOnlyMemory<float> vector = await embeddings.GenerateVectorAsync(query, cancellation[redacted-secret-like-value]);

    List<SearchHit> hits = await media.Collection.CollectionExistsAsync(cancellationToken)
        ? await media.Collection.SearchAsync(vector, limit, cancellation[redacted-secret-like-value])
            .Select(r => new SearchHit(r.Record.Id, r.Score ?? 0, null, null))
            .ToListAsync(cancellationToken)
        : [];
    hits.AddRange(await pages.SearchAsync(vector, limit * 3, cancellationToken));

    return Merge(hits, _minScore, limit);
}
```

A book can match on its description and on several pages, so the search asks for more page hits than items. `Merge` drops weak matches (below 0.35 by default) and keeps each item’s best hit. Here’s the service’s answer to one of the test queries, trimmed:

```
curl "http://localhost:<port>/search?q=reading%20scanned%20pages%20with%20a%20vision%20model&limit=3"
```

```
[
  {
    "id": "e2d125b4-0402-eb07-2f5c-895600164b2c",
    "score": 0.553,
    "page": 4,
    "snippet": "Vision reading is slower and costs more, so use it only when the cheap path fails. Count the characters the text extractor returned. If there are almost none, the document is probably a scan, and only then is it worth sending each page to a vision model. ..."
  },
  {
    "id": "158d3522-7cfb-9afd-1202-a0c69798ed05",
    "score": 0.385,
    "page": 1,
    "snippet": "RELIABLE SEMANTIC DISCOVERY IN .NET\n"
  },
  {
    "id": "64cdd3fc-e602-6564-c4e5-2da377f6e0d6",
    "score": 0.377,
    "page": null,
    "snippet": null
  }
]
```

The top hit is *Retrieval Field Notes*, page 4, along with the passage that matched. A vision model wrote that text. PdfPig found none of it. The third hit, the *Context Pipelines* audio track, has no page because it isn’t a book.

### Back into Jellyfin

Results need to look and behave like the rest of Jellyfin, and they must respect who can see what. The plugin implements two Jellyfin 12 contracts, `IInternalSearchProvider` for the search box and `ILocalSimilarItemsProvider<T>` for More Like This. A scheduled task keeps the service’s index in sync with the library.

The search provider is the whole idea in a few lines ([SemanticSearchProvider.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.Plugin/SemanticSearchProvider.cs#L21-L33)):

```
public async Task<IReadOnlyList<SearchResult>> SearchAsync(SearchProviderQuery query, CancellationToken cancellationToken)
{
    if (query.UserId is not { } userId || userManager.GetUserById(userId) is not { } user)
    {
        return [];
    }

    IReadOnlyList<SearchHit> hits = await service.SearchAsync(query.SearchTerm, Math.Clamp(query.Limit ?? 20, 1, 100), cancellationToken);

    // GetItemById(id, user) returns null when the user can't see the item.
    return Visible(hits, id => libraryManager.GetItemById<BaseItem>(id, user)?.GetBaseItemKind(),
        query.IncludeItemTypes, query.ExcludeItemTypes);
}
```

The service doesn’t know about users. The plugin asks Jellyfin for each item as the current user, drops anything that comes back `null`, applies the type filter, and converts the score to Jellyfin’s 0 to 100 scale. Jellyfin’s search contract takes item IDs and scores, so the page number stops here, and a hit opens the book rather than the page.

More Like This doesn’t call the embedding model at all. It searches with the item’s stored vector. The closest match is always the item itself, so the service asks for one extra result and drops it ([SemanticSearch.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Search/SemanticSearch.cs#L35-L49)). The plugin then applies the same permission check and keeps items of the same kind.

## Aspire runs the whole stack

The sample has a lot of moving parts. Qdrant, Ollama and its models, the service, Jellyfin with the plugin, and a one-time setup step all need to start in order and know where the others are. Aspire describes all of that in C#, so one command starts everything and wires it together. Here’s the part that starts the AI building blocks, trimmed from [AppHost.cs](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.AppHost/AppHost.cs#L16-L40):

```
IResourceBuilder<QdrantServerResource> qdrant = builder.AddQdrant("qdrant");

IResourceBuilder<OllamaResource> ollama = builder.AddOllama("ollama").WithDataVolume("jellyfin-semantic-discovery-ollama");
IResourceBuilder<OllamaModelResource> embeddings = ollama.AddModel("embedding-model", "embeddinggemma:latest");

IResourceBuilder<DotnetProjectResource> semanticService = builder
    .AddDotnetProject("semantic-service", "../Jellyfin.SemanticDiscovery.SemanticService/Jellyfin.SemanticDiscovery.SemanticService.csproj")
    .WithHttpEndpoint(name: "http")
    .WithHttpHealthCheck("/health")
    .WithReference(qdrant).WaitFor(qdrant)
    .WithReference(embeddings).WaitFor(embeddings);
```

`WithReference` passes connection details by name. That’s why the service only has to say `AddQdrantClient("qdrant")` and `AddOllamaApiClient("embedding-model")`. `WaitFor` sets the start order. The [Qdrant](https://aspire.dev/integrations/databases/qdrant/), [Ollama](https://aspire.dev/integrations/ai/ollama/), and [Azure OpenAI](https://aspire.dev/integrations/cloud/azure/azure-openai/) integrations supply both sides of each connection.

The rest of the AppHost follows the same pattern for the vision models and for Jellyfin, which runs from the official image with the plugin mounted in.

## Swap any block

Each block sits behind an abstraction, so a swap stays in one place:

| Block | The sample uses | To swap it |
| --- | --- | --- |
| Document reader | PdfPig, with a vision model for scanned pages | Register a different inner `DocumentExtractionClient`. The middleware and pipeline don’t change. |
| Chat models | Azure OpenAI first, then a local model in Ollama | Reorder or remove names in `Reading:ChatRoutes`. To add a provider, add one keyed `IChatClient` registration to [`PageReading.Providers`](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/src/Jellyfin.SemanticDiscovery.SemanticService/Reading/PageReading.cs#L14-L36) and list its name. |
| Chunker | `HeaderChunker`, 384 tokens | Use another chunker, change the budget, or add chunk processors. |
| Embeddings | `embeddinggemma` in Ollama | Register a different `IEmbeddingGenerator`, update `Dimensions`, and reindex. |
| Vector store | Qdrant | Use a different [vector store connector](https://learn.microsoft.com/dotnet/ai/vector-stores/overview) and its Aspire integration. The search code only sees `VectorStore`. |
| Host app | Jellyfin 12 | Any .NET app with an extension point. Put a thin adapter inside the app and keep the service behind an HTTP API. |

## Try it

It’s a sample, not a supported Jellyfin plugin, but it runs end to end on your machine. You’ll need the [.NET SDK 11.0.100](https://dotnet.microsoft.com/download/dotnet/11.0), Docker, and PowerShell 7. The repository pins the Aspire CLI as a local .NET tool.

```
git clone https://github.com/luisquintanilla/jellyfin-semantic-discovery
cd jellyfin-semantic-discovery
dotnet tool restore
dotnet build Jellyfin.SemanticDiscovery.slnx
dotnet tool run aspire -- run --apphost src/Jellyfin.SemanticDiscovery.AppHost/Jellyfin.SemanticDiscovery.AppHost.csproj
```

That gives you semantic search over every item’s text. To read the scanned book too, give the service a vision model, either an Azure OpenAI deployment or a local model in Ollama. The [README](https://github.com/luisquintanilla/jellyfin-semantic-discovery/blob/ebf708311952a5fa7b7f539c5db2ec440117a6b7/README.md) shows how to set that up, along with signing in and running the tests.

## Next steps

- [Run the sample](https://github.com/luisquintanilla/jellyfin-semantic-discovery) and try your own searches. Then add some of your own media and see what it finds.
- Read the docs for [Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai), [data ingestion](https://learn.microsoft.com/dotnet/ai/conceptual/data-ingestion), [vector stores](https://learn.microsoft.com/dotnet/ai/vector-stores/overview), and [Aspire](https://aspire.dev/).
