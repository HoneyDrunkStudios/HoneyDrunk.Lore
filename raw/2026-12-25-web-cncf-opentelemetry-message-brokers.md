---
source: "https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/"
title: "When OpenTelemetry context survives a message broker, and when it doesn’t"
author: "Joe Horsnell"
date_published: "2026-12-25"
date_clipped: "2026-12-25"
category: "DevOps & CI/CD"
source_type: "web"
additional_categories: ["Software Architecture"]
---

# When OpenTelemetry context survives a message broker, and when it doesn’t

A request comes in over HTTP, a service publishes a message to Kafka, and another service picks it up. Both services create spans and nothing logs an error. But the consumer’s spans are in a different trace, and the baggage that said which tenant the request belonged to has gone.

Context propagation is how information about a request travels through a distributed system, alongside the request itself. Distributed tracing depends on it, and so does anything that reads [W3C baggage](https://www.w3.org/TR/baggage/), for example to route a request or to work out which tenant it belongs to.

For synchronous calls over HTTP and gRPC, [OpenTelemetry](https://opentelemetry.io/) generally takes care of this for you. In our experience it’s the asynchronous hops, through a message broker like Kafka or RabbitMQ, where things go wrong, and they tend to go wrong quietly.

We run into this regularly at Signadot. Our environments use context propagation to route each request to the right version of a service, and most of the teams we work with have Kafka or another message broker somewhere along the way. While helping them work out where context was getting lost, we found it wasn’t always clear what to expect from a particular language, client library and broker, and we couldn’t find a single place to check.

So we built an open source test harness to find out, and ran it against nine OpenTelemetry setups across eight languages. This post covers what we found for Kafka and RabbitMQ, why it happens and what you can do about it.

In summary, publishing works nearly everywhere: eight of the nine setups write the trace context and baggage into both Kafka and RabbitMQ messages. Consuming is where it gets lost. In five of the nine, a request that arrives as a message loses its trace, its baggage or both, on at least one of the two brokers. Only Java and Node.js passed everything with no code changes. Go and Rust also passed, but only where we wired up the propagation by hand.

## **What needs to happen at a message broker**

For context to make it across a broker, three things have to happen. First, the producer has to write the current context into the message, as Kafka record headers or AMQP message headers. Then the consumer has to read those headers back out when it receives the message. Finally, and this is the part that gets missed, that context has to be made the current context for the code that handles the message, so that whatever the handler calls next carries it onwards.

![Extracting the headers isn't enough. The context also has to be current when the handler runs.](https://www.cncf.io/wp-content/uploads/2026/12/image-077b67b6.png)

*Extracting the headers isn’t enough. The context also has to be current when the handler runs.*

The [W3C Trace Context](https://www.w3.org/TR/trace-context/) and Baggage specs are written in terms of HTTP headers. OpenTelemetry uses the same header names inside messages, but what happens on the consuming side is largely left to each instrumentation library.

## **How we measured it**

For each language we wrote a deliberately naive relay application. It receives a message over one protocol and, from inside the handler or consumer callback, sends a new one over another. It never touches the headers itself, so anything that turns up downstream was carried by the instrumentation. An uninstrumented test driver sends in known traceparent, tracestate and baggage values, and an uninstrumented sink records every header that comes out. Kafka (3.9.1) and RabbitMQ (3.13) are real brokers running in containers.

Three outcomes matter for this post: a pass, where the value arrived intact, a fail, where it didn’t arrive at all, and a new trace, where a traceparent did arrive but with a different trace ID. That last one is the most misleading, because everything looks fine in a tracing UI.

We attached OpenTelemetry in the way the docs describe for each language, with `OTEL_PROPAGATORS=tracecontext,baggage.` The exceptions are the hand-wired Go and Rust setups, where the application calls the propagator API itself, so a pass there only shows that the API works when you do the wiring.

The results are from 14 December 2026. Each relay makes its outbound call directly from the handler, so if your service hands work off to a thread pool or a background job, you can lose the context even where we show a pass.

## **What we found**

In the table below, “publish” means a request that comes in over HTTP or gRPC and results in a message being published. “Consume” means a message being consumed, followed by any outbound call.

| **Setup** | **Kafka: publish** | **Kafka: consume** | **RabbitMQ: publish** | **RabbitMQ: consume** |
| --- | --- | --- | --- | --- |
| Java, agent 2.34.0, zero-code | Pass | Pass | Pass | Pass |
| Node.js, auto-instrumentations 0.84.1, zero-code | Pass | Pass | Pass | Pass |
| Python, distro 0.67b1, zero-code | Pass | New trace, baggage lost | Pass | Pass |
| .NET, auto-instrumentation 1.20.0, zero-code | Pass | New trace, baggage lost | Pass | Trace continues, baggage lost |
| Ruby, SDK 1.14.0, initialiser only | Pass | Pass | Pass | New trace, baggage lost |
| PHP, SDK 1.15.0, zero-code | Nothing injected | Pass | Nothing injected | New trace, baggage lost |
| Go, otelc 1.3.0, compile-time | Pass | New trace, baggage lost | Pass | New trace, baggage lost |
| Go, SDK 1.48.0, hand-wired | Pass | Pass | Pass | Pass |
| Rust, SDK 0.33.1, hand-wired | Pass | Pass | Pass | Pass |

A few of these need a caveat. Ruby’s publish results are for requests that come in over HTTP. Its gRPC server isn’t instrumented, so anything that starts from gRPC begins a new trace. And PHP’s Kafka consume result is for an outbound HTTP call, which is the only outbound client its instrumentation covers. PHP’s RabbitMQ consume result also depends on the outbound call: HTTP starts a new trace, and the other three protocols carry no trace context at all. Its publish results are for HTTP only, as there’s no gRPC server in the PHP test application.

Wherever a new trace is started, the `tracestate` entry we sent is lost as well. These results are from run-2026-12-14.2, and the raw headers behind every one are published with the run.

## **Why consuming is the hard part**

There are two reasons behind nearly all of the failures above, and in most cases the instrumentation is doing what it was designed to do.

The first is that OpenTelemetry’s [messaging semantic conventions](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/messaging/messaging-spans.md) recommend span links, rather than a parent-child relationship, as the default way to connect a producer to its consumers. That makes sense for a batch of messages, which has many producers and so no single correct parent. For a single message, the conventions also allow the producer’s context to be the parent. But a link on its own doesn’t make the producer’s context current and doesn’t carry baggage, so unless the instrumentation also activates that context, the next outbound call starts a new trace.

The second is the shape of the client library’s API. If the library calls your code via a callback, the instrumentation can extract the context, make it current and then call your handler. If your code fetches the next message itself, that call has returned before your handler runs, so the instrumentation has to leave the right context active afterwards. That’s harder, but PHP’s Kafka instrumentation does it. A callback is no guarantee either: Ruby’s bunny instrumentation has one and still keeps the producer only as a link.

Python is a nice illustration of this, because it does both. The pika instrumentation (RabbitMQ) wraps the callback and attaches the context, and it passes every test. The confluent-kafka instrumentation wraps `poll()` and makes its own consumer span current, with the producer only as a link, so every hop that starts from Kafka begins a new trace without the baggage. That’s the same language and the same SDK, with the result decided entirely by the client library.

![Both Python instrumentations make a context current. Only pika's is the producer's.](https://www.cncf.io/wp-content/uploads/2026/12/image-034341aa.png)

*Both Python instrumentations make a context current. Only pika’s is the producer’s.*

None of this is unique to OpenTelemetry: asynchronous messaging is hard for any tracing tool, because each one has to decide how to carry context from a message into the code that handles it.

## **The details for each language**

### **Python**

RabbitMQ via pika works. The confluent-kafka (2.16.2) behaviour described above was first reported back in February 2023 ([python-contrib #1674](https://github.com/open-telemetry/opentelemetry-python-contrib/issues/1674)), and on a similar issue with aiokafka, a maintainer’s advice was to attach the context yourself ([#3465](https://github.com/open-telemetry/opentelemetry-python-contrib/issues/3465)).

### **.NET**

For Kafka (Confluent.Kafka 2.16.0), the auto-instrumentation has deliberately not used the producer as the parent of the consumer span since version 1.7.0, in line with the semantic conventions ([dotnet-instrumentation #3434](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/issues/3434)), so this one is by design. To continue the trace, extract from the record headers with `Propagators.DefaultTextMapPropagator`, set Baggage.Current, and start your processing activity with the extracted parent. Register your `ActivitySource` name in `OTEL_DOTNET_AUTO_TRACES_ADDITIONAL_SOURCES`, or the processing activity won’t be picked up.

RabbitMQ (RabbitMQ.Client 7.3.0) is a bit different, because the propagation is done by the client library itself rather than by OpenTelemetry. It picks up the trace ID and trace state but not the baggage, so the trace continues and the baggage is dropped. There’s an open issue for that ([dotnet-instrumentation #3662](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/issues/3662)). Until that is fixed, extract the baggage from the message headers yourself and set `Baggage.Current.`

### **Ruby**

Kafka via rdkafka works. With bunny (3.6.0), the parent of the consumer span is a local receive span, and the producer is only kept as a link. There’s been an issue open for this since June 2023 ([ruby-contrib #526](https://github.com/open-telemetry/opentelemetry-ruby-contrib/issues/526)). To fix it, call `OpenTelemetry.propagation.extract` on the delivery headers and wrap the consumer block in `OpenTelemetry::Context.with_current.`

### **PHP**

Consuming from Kafka works. Publishing to Kafka only injects the headers if you call `producev()` with its optional `$headers` argument, even if that’s just an empty array, which is an easy one to miss. There’s no instrumentation at all for php-amqplib, so nothing is propagated for RabbitMQ in either direction. You’ll need to inject on publish and extract on consume by hand, using the propagator API.

### **Go (compile-time instrumentation)**

Publishing works without any source changes, because the producer call takes a context.Context. Consuming doesn’t yet, because the consume loop is your own code running with a background context. There’s an upstream proposal to cover message processing at compile time, starting with at least one Kafka client ([go-compile-contrib #74](https://github.com/open-telemetry/opentelemetry-go-compile-contrib/issues/74)). Until that lands, extract from the message headers in your consume loop with `otel.GetTextMapPropagator()` and pass the resulting context to your outbound calls.

### **A note on versions**

A pass is only a pass for the versions we tested. For example, a Node.js application using amqplib 2.x got no RabbitMQ propagation at all (and no warning) until auto-instrumentations-node 0.78.0 widened its supported version range in July 2026 ([js-contrib PR #3573](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3573)).

## **How to check your own services**

You can’t rely on your traces to tell you whether this is working, because a tracing backend can only show you the context that made it through. The only way to know for sure is to look at the headers.

For a single consumer, you can do this by hand. Publish a message to the topic or queue that your service consumes, with `traceparent` and `baggage` headers set to values you know:

```
from confluent_kafka import Producer

producer = Producer({"bootstrap.servers": "localhost:9092"})
producer.produce("orders", value=b'{"order_id": 1}', headers={
    "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    "baggage": "tenant=acme",
})
producer.flush()
```

Run it without instrumentation, so the headers arrive exactly as written, and swap in your own topic and message body. Then point the outbound call that your handler makes at something that logs the request headers it receives. If you see the same trace ID (with a new span ID), the trace was continued. If the trace ID is different, a new trace was started. And if there’s no baggage header, the baggage was lost, which can happen even when the trace was continued.

The test harness does the same thing automatically, for all 16 combinations of protocol. You’ll need Docker (with Compose) and Go 1.26 or later:

```
git clone https://github.com/signadot/context-propagation-matrix.git
cd context-propagation-matrix
docker compose up -d kafka rabbitmq sink
./run.sh otel-python
```

Each run records the headers that were sent, the headers that arrived and the outcome for each one. You can pin your own library versions in the relay application to try out an upgrade before you roll it out, then compare the two runs to see whether any hop has changed.

## **How to fix it**

The fix is essentially the same in every language. You extract the context from the message headers yourself, and make it current before your handler runs. For Python with confluent-kafka, a small wrapper does the job:

```
from opentelemetry import context, propagate

def handle_with_context(msg, handler):
    fields = propagate.get_global_textmap().fields
    headers = msg.headers() or []
    carrier = {k: v.decode("utf-8") for k, v in headers if k in fields and v is not None}
    token = context.attach(propagate.extract(carrier))
    try:
        handler(msg)
    finally:
        context.detach(token)
```

Any outbound calls made from inside `handler` will now continue the producer’s trace and carry its baggage. The sections above cover the fixes for the other languages.

You probably don’t want to do this everywhere. For consumers that process messages in batches, links are still the better way to model the trace. Activate the context per message where something downstream depends on it, eg routing or tenancy decisions based on baggage.

If you’re affected by one of these gaps, it’s also worth adding your use case to the relevant upstream issue (linked above).

## **Wrapping up**

Whether your context makes it through a message broker comes down to the client library and the version of the instrumentation, more than the language or OpenTelemetry itself. Consuming is the part to test, and where it doesn’t work, the fix is usually only a few lines of your own code. We re-run the tests automatically as new versions are released, so these results will change (hopefully for the better).

Full results and the open-source harness, maintained by Signadot, are at [contextpropagation.io](https://contextpropagation.io/?utm_source=cncf&utm_medium=referral&utm_campaign=context-propagation-launch&utm_content=member-blog). Corrections and contributions are welcome.
