---
source: "https://devblogs.microsoft.com/cosmosdb/improve-search-relevance-with-semantic-reranking-and-bm25-score-projection-in-azure-cosmos-db/"
title: "Improve search relevance with semantic reranking and BM25 score projection in Azure Cosmos DB"
author: "Madeline Egan"
date_published: "2026-11-17"
date_clipped: "2026-12-26"
category: "Azure & Cloud"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Improve search relevance with semantic reranking and BM25 score projection in Azure Cosmos DB

At Ignite 2026 on November 17, we are announcing two generally available capabilities in Azure Cosmos DB to help you build better search experiences:

- Semantic reranker in Azure Cosmos DB
- Score projection for full-text ranking

These capabilities let you improve result quality and make ranking behavior easier to inspect and tune.

## Semantic reranker in Azure Cosmos DB

Semantic reranker uses an AI model to score and reorder candidate results against a user query or task context. You first run retrieval, then rerank the returned candidates so the most semantically relevant items move to the top.

When to use semantic reranker:

- Natural-language queries where intent matters more than exact term overlap
- RAG pipelines where top-k quality strongly affects answer quality
- Hybrid retrieval stacks (vector + full-text) that need better final ordering

### Getting started with semantic reranker

1. Open the **Azure portal** and go to your **Azure Cosmos DB for NoSQL account**.
2. In the account menu, open **Semantic Reranker**.
3. If prompted, register the provider in **Azure Cloud Shell** (in the portal) or a local terminal with Azure CLI:
   `az provider register -n Microsoft.InferenceService –subscription <subscriptionId>`
4. Refresh the Semantic Reranker page.
5. Use the **Semantic Reranker toggle** to turn it on for the account.
6. In **Access control (IAM)**, assign your calling identity the **Semantic Reranker User** role (or owner/operator roles for admins).
7. Wait a few minutes for RBAC propagation.
8. In your app, use **Microsoft Entra ID** credentials and set the semantic reranker inference endpoint environment variable required by your SDK.
9. Run retrieval first (vector, full-text, or hybrid), then send the candidate documents plus rerank context to the semantic rerank call.
10. Start with top_k and sorted output, then tune thresholds, latency, and cost using real traffic.

Semantic reranker can improve relevance, but because it adds an extra inference call, you should evaluate the quality gains against the slight increase in latency and cost.

Learn more about semantic reranker [here](https://learn.microsoft.com/azure/cosmos-db/gen-ai/semantic-reranker?tabs=dotnet).

## Score projection for full-text ranking

Score projection exposes ranking scores in the query output so applications can inspect and use relevance directly, instead of only receiving pre-sorted results.

When to use score projection:

- Search explainability in UX (for example, showing why an item ranked higher)
- Relevance tuning and thresholding (drop low-confidence hits)
- Debugging ranking behavior across query changes

See examples and learn more about score projection [here](https://learn.microsoft.com/cosmos-db/full-text-indexing).

## Coming in early 2027

Next, we’re expanding Azure Cosmos full-text search capabilities with the following features in very early 2027:

- **Additional language support** making a total of 22 languages supported for full text search
- **Custom stopword selection** for better domain-specific tuning
- **Hit highlighting** to show exactly why a result matched
- **Fuzzy matching enhancements** for typo tolerance and near-match retrieval
- **Weighted BM25 scoring enhancements** to improve ranking control
