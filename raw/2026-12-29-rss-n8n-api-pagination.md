---
source: "https://blog.n8n.io/api-pagination/"
title: "API Pagination: Methods, Examples, and Best Practices"
author: "Yulia Dmitrievna, n8n team"
date_published: "2026-12-23"
date_clipped: "2026-12-29"
category: "Workflow Automation"
source_type: "rss"
additional_categories: ["Software Architecture"]
---

# API Pagination: Methods, Examples, and Best Practices

When you don’t handle API pagination properly, your code could stop after the first page. And you wouldn’t notice — since the API still returns a normal 200 response — at least until someone downstream trips over the missing data.

This happens because a paginated API typically doesn’t send everything at once. Instead, it breaks large datasets into bite-sized pages and returns one per request.

How you retrieve the remaining pages depends on the pagination method the API uses. This guide covers the four common ones and where long pulls break under [rate limits](https://blog.n8n.io/api-rate-limiting/).

## Types of pagination methods

The four common types of pagination are offset-based, page-based, cursor-based, and hybrid. Which one you’re dealing with depends on the API provider — who chooses it when designing the endpoint. What you can control, however, is how quickly you identify it and how well your loop follows its rules.

Conveniently, the first response usually gives it away. A field like next_cursor signals cursor-based pagination, while a total_pages count points to a page-based setup. Here’s how they compare:

Scroll for more →

| Method | How it works | Pros | Cons | Best for |
| --- | --- | --- | --- | --- |
| Offset-based | Skips a set number of records using `offset` and `limit` query parameters | Simple, with jumps to arbitrary positions | Slow at deep offsets, and inserts or deletes cause duplicates or skips | Small, stable datasets |
| Page-based | Requests a page number and page size | Maps to the page numbers users see | Shares offset’s speed and consistency issues | Numbered-page interfaces |
| Cursor-based | Passes an opaque pointer to the last record’s ID | More stable as data changes, steady speed at depth | No page jumps, harder to implement | Large datasets or real-time feeds |
| Hybrid | Pairs page or offset navigation with a cursor, keyset, or timestamp | Page jumps with more stability than offset alone | No agreed definition, which means behavior varies | Large datasets that still need page jumps |

## Why REST API pagination matters, and what breaks without it

APIs paginate because sending every record in one response doesn’t scale. For instance, a single HTTP GET request for a few million rows would tie up the database and likely time out. Even if it finished, the JSON payload could be too large for some clients to hold in memory.

The bigger risk is on the consumer side, where mistakes often go unnoticed. Say you request 500 results per page from most [GitHub](https://github.com/) REST API endpoints. GitHub [caps it at 100](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) and returns no error. As a result, your workflow continues with a partial dataset, and every downstream step inherits that flaw.

But when it’s handled correctly, data pagination works well for both the provider and the API consumer.

### Key benefits of API pagination

- **Steady server load:** Each request returns a capped number of items, which keeps response sizes and database work predictable as the dataset grows.
- **Bounded memory:** Your client only holds one page at a time instead of buffering the full dataset.
- **Resumable transfers:** A pull that fails at page 40 can restart from the last stored cursor or offset rather than starting over.
- **Rate-limit headroom:** Smaller chunks let you pace a long pull so it stays within the provider’s limits.

## How each API pagination method looks in practice

The pagination examples below all send an HTTP GET request to the same fictional endpoint, /v1/orders. The only thing that changes is which query parameters drive the next page.

### Offset-based pagination

You get the next page by adding limit to offset on each request. The last page is the one that returns fewer items than limit, or none at all.

GET /v1/orders?offset=100&limit=50

{ "data": [...], "offset": 100, "limit": 50 }

### Page-based pagination

Here, you increment page instead, but it’s usually the same math behind the scenes, since page 3 at 50 per page is offset 100. You’ve hit the last page when page reaches total_pages.

GET /v1/orders?page=3&page_size=50

{ "data": [...], "page": 3, "total_pages": 12 }

### Cursor-based pagination

The response hands you the next cursor as an opaque, encoded string, and there’s nothing to calculate. Pagination ends when has_more comes back false or next_cursor is null.

GET /v1/orders?limit=50&cursor=eyJpZCI6MTUwfQ==

{ "data": [...], "next_cursor": "eyJpZCI6MjAwfQ==", "has_more": true, "next": "/v1/orders?limit=50&cursor=eyJpZCI6MjAwfQ==" }

### Hybrid pagination

There is no single definition of what hybrid pagination is. However, in most sources it pairs a countable position with an anchor like a cursor or timestamp. In this one, created_before excludes orders placed after you started. New orders can’t shift your pages, and you can still jump to any page up to total_pages.

GET /v1/orders?created_before=2026-12-01T00:00:00Z&page=3&page_size=50

{ "data": [...], "page": 3, "total_pages": 12 }

## Handling API pagination in n8n

Implementing the pagination loop yourself means handling all the edge cases we’ve talked about so far. For example, if your counter starts at zero, but the API counts from one, you’ll fetch page one twice. And if your stop check reads the wrong field, the loop ends early without an error flag.

[n8n](https://n8n.io/) is a source-available, AI-native workflow automation platform that combines visual building with code. The platform offers thousands of pre-built nodes, some of them have a Return All toggle that retrieves data from every page for you. However, a more general pagination approach is to use the [HTTP Request node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest), which lets you configure how the loop counts pages and when it stops, instead of coding both yourself.

Under **Add Option** > [**Pagination**](https://docs.n8n.io/build/code-in-n8n/cookbook/http-request-node/pagination), you pick one of [two modes](https://docs.n8n.io/build/code-in-n8n/cookbook/http-request-node/pagination)**. Response Contains Next URL** follows a next link like the one in the cursor example. **Update a Parameter in Each Request** changes parameters like page, offset, or a cursor on every call. Since $pageCount starts at zero, {{ $pageCount + 1 }} matches APIs that count from one.

From there, three settings control how the loop runs:

- **Pagination Complete When:** Stops the loop on an empty response, specific status codes, or a custom expression
- **Max Pages:** Caps the number of requests once you turn on **Limit Pages Fetched**
- **Interval Between Requests:** Adds a pause between calls to [stay under rate limits](https://docs.n8n.io/integrations/builtin/handle-rate-limits)

Once a run finishes, you can open it from your [past executions](https://docs.n8n.io/build/understand-workflows/understand-executions/view-executions-for-a-single-workflow) and see the items each node returned. This makes a short pull easy to spot.

Here’s a simplified example in which the next URL is taken directly from the API response.

![n8n HTTP Request node calling the Spaceflight News API with a limit query parameter, and JSON output showing a next URL for pagination](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/api-pagination-01-1.png)

**First, we call a space news API endpoint via the HTTP Request node. Each page contains only two articles**

![n8n HTTP Request node pagination settings using Response Contains Next URL with $response.body.next, max pages 5 and a 500 ms interval](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/api-pagination-02--1-.png)

**In the Pagination Mode settings, we provide the next URL. Note, that the pagination data is stored in the $response expression. We also limit the max pages number to 5 and add a 0.5-sec. delay between each request**

If a specific API scheme doesn’t fit into any of the HTTP Request pagination modes, you can build your own mode with [Loop Over Items](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches), [Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait), and the optional [Code node](https://docs.n8n.io/build/code-in-n8n/using-the-code-node).

## API pagination best practices

If you’re the one building the endpoint, following these best practices can save teams a lot of trial and error:

- **Consistent parameter names:** Pick one pair (like offset and limit or page and page_size) and use it on every list endpoint.
- **Pagination metadata:** Return totals where counting is cheap and a has_more flag where it isn’t, since counting rows on large tables gets slow.
- **Navigation links:** Include next and prev links (a [HATEOAS pattern](https://en.wikipedia.org/wiki/HATEOAS)) in the body or a Link header, and fetch one extra record internally to confirm a next page exists.
- **Capped page sizes:** Set a default and a hard maximum, and reject oversized client requests as invalid instead of just trimming them quietly.
- **Stable sorting:** Sort on a unique column, or add id as a tie-breaker, because the underlying backend databases like [PostgreSQL can return inconsistent pages](https://www.postgresql.org/docs/current/queries-limit.html) without it.

A pagination API built this way is easier to automate. With a clear end signal and consistent parameter names, a tool like n8n can run a deterministic loop from configuration.

## Build API pagination you can audit

Offset and page-based pagination are easy to work with, but they can skip or repeat records when the data changes mid-pull. Cursors, on the other hand, hold up better at scale, and hybrid approach tries to combine the two.

Whichever one you’re dealing with, your loop can still stop early without an error flag to let you know. Handling API pagination through configuration, with each run recorded in your execution history, makes missing paginated pages much easier to catch.
