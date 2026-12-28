---
source: "https://learn.microsoft.com/en-us/dotnet/core/extensions/channels"
title: "System.Threading.Channels library"
author: "gewarren"
date_published: "unknown"
date_clipped: "2026-12-28"
category: ".NET Ecosystem"
source_type: "web"
date_updated: "2026-04-03"
additional_categories: ["Software Architecture"]
---

# System.Threading.Channels library

The [System.Threading.Channels](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels) namespace provides a set of synchronization data structures for passing data between producers and consumers asynchronously. The library targets .NET, .NET Standard, and .NET Framework, and works on all .NET implementations.

This library is available in the [📦 System.Threading.Channels](https://www.nuget.org/packages/System.Threading.Channels) NuGet package. However, if you're using .NET Core 3.0 or later, the package is included as part of the shared framework.

## Producer/consumer conceptual programming model

Channels are an implementation of the producer/consumer conceptual programming model. In this programming model, producers asynchronously produce data, and consumers asynchronously consume that data. In other words, this model passes data from one party to another through a first-in first-out ("FIFO") queue. Think of channels as any other common generic collection type, such as a `List<T>`. The primary difference is that this collection manages synchronization and provides various consumption models through factory creation options. These options control the behavior of the channels, such as:

- How many elements they're allowed to store and what happens if that limit is reached.
- Whether the channel is accessed by multiple producers or multiple consumers concurrently.

## Basic usage

The following example demonstrates the basic usage of a channel, where a producer writes items and a consumer reads them:

```csharp
static async Task BasicUsageAsync()
{
    Channel<int> channel = Channel.CreateUnbounded<int>();

    Task producer = ProduceAsync(channel.Writer);
    Task consumer = ConsumeAsync(channel.Reader);

    await Task.WhenAll(producer, consumer);

    static async Task ProduceAsync(ChannelWriter<int> writer)
    {
        for (int i = 0; i < 5; i++)
        {
            await writer.WriteAsync(i);
        }

        writer.Complete();
    }

    static async Task ConsumeAsync(ChannelReader<int> reader)
    {
        await foreach (int item in reader.ReadAllAsync())
        {
            Console.WriteLine($"Received: {item}");
        }
    }
}
```

## Bounding strategies

Depending on how a `Channel<T>` is created, its reader and writer behave differently.

To create a channel that specifies a maximum capacity, call [Channel.CreateBounded](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel.createbounded). To create a channel that is used by any number of readers and writers concurrently, call [Channel.CreateUnbounded](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel.createunbounded). Each bounding strategy exposes various creator-defined options, either [BoundedChannelOptions](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchanneloptions) or [UnboundedChannelOptions](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.unboundedchanneloptions) respectively.

Note

Regardless of the bounding strategy, a channel always throws a [ChannelClosedException](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelclosedexception) when it's used after it's been closed.

### Unbounded channels

To create an unbounded channel, call one of the [Channel.CreateUnbounded](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel.createunbounded) overloads:

```csharp
var channel = Channel.CreateUnbounded<T>();
```

When you create an unbounded channel, by default, the channel can be used by any number of readers and writers concurrently. Alternatively, you can specify nondefault behavior when creating an unbounded channel by providing an `UnboundedChannelOptions` instance. The channel's capacity is unbounded and all writes are performed synchronously. For more examples, see [Unbounded creation patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#unbounded-creation-patterns).

### Bounded channels

To create a bounded channel, call one of the [Channel.CreateBounded](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel.createbounded) overloads:

```csharp
var channel = Channel.CreateBounded<T>(7);
```

The preceding code creates a channel that has a maximum capacity of `7` items. When you create a bounded channel, the channel is bound to a maximum capacity. When the bound is reached, the default behavior is that the channel asynchronously blocks the producer until space becomes available. You can configure this behavior by specifying an option when you create the channel. Bounded channels can be created with any capacity value greater than zero. For other examples, see [Bounded creation patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#bounded-creation-patterns).

#### Full mode behavior

When using a bounded channel, you can specify the behavior the channel adheres to when the configured bound is reached. The following table lists the full mode behaviors for each [BoundedChannelFullMode](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchannelfullmode) value:

| Value | Behavior |
| --- | --- |
| [BoundedChannelFullMode.Wait](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchannelfullmode#system-threading-channels-boundedchannelfullmode-wait) | This is the default value. Calls to `WriteAsync` wait for space to be available in order to complete the write operation. Calls to `TryWrite` return `false` immediately. |
| [BoundedChannelFullMode.DropNewest](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchannelfullmode#system-threading-channels-boundedchannelfullmode-dropnewest) | Removes and ignores the newest item in the channel in order to make room for the item being written. |
| [BoundedChannelFullMode.DropOldest](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchannelfullmode#system-threading-channels-boundedchannelfullmode-dropoldest) | Removes and ignores the oldest item in the channel in order to make room for the item being written. |
| [BoundedChannelFullMode.DropWrite](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.boundedchannelfullmode#system-threading-channels-boundedchannelfullmode-dropwrite) | Drops the item being written. |

Important

Whenever a [Channel<TWrite,TRead>.Writer](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel-2.writer) produces faster than a [Channel<TWrite,TRead>.Reader](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel-2.reader) can consume, the channel's writer experiences back pressure.

## Producer APIs

The producer functionality is exposed on the [Channel<TWrite,TRead>.Writer](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel-2.writer). The producer APIs and expected behavior are detailed in the following table:

| API | Expected behavior |
| --- | --- |
| [ChannelWriter<T>.Complete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.complete) | Marks the channel as being complete, meaning no more items are written to it. |
| [ChannelWriter<T>.TryComplete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.trycomplete) | Attempts to mark the channel as being completed, meaning no more data is written to it. |
| [ChannelWriter<T>.TryWrite](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.trywrite) | Attempts to write the specified item to the channel. When used with an unbounded channel, this always returns `true` unless the channel's writer signals completion with either [ChannelWriter<T>.Complete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.complete), or [ChannelWriter<T>.TryComplete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.trycomplete). |
| [ChannelWriter<T>.WaitToWriteAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.waittowriteasync) | Returns a [ValueTask<TResult>](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1) that completes when space is available to write an item. |
| [ChannelWriter<T>.WriteAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.writeasync) | Asynchronously writes an item to the channel. |

## Consumer APIs

The consumer functionality is exposed on the [Channel<TWrite,TRead>.Reader](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channel-2.reader). The consumer APIs and expected behavior are detailed in the following table:

| API | Expected behavior |
| --- | --- |
| [ChannelReader<T>.ReadAllAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.readallasync) | Creates an [IAsyncEnumerable<T>](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1) that enables reading all of the data from the channel. |
| [ChannelReader<T>.ReadAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.readasync) | Asynchronously reads an item from the channel. |
| [ChannelReader<T>.TryPeek](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.trypeek) | Attempts to peek at an item from the channel. |
| [ChannelReader<T>.TryRead](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.tryread) | Attempts to read an item from the channel. |
| [ChannelReader<T>.WaitToReadAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.waittoreadasync) | Returns a [ValueTask<TResult>](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1) that completes when data is available to read. |

## Common usage patterns

There are several usage patterns for channels:

- [Creation patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#creation-patterns)
- [Producer patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#producer-patterns)
- [Consumer patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels#consumer-patterns)

The API is designed to be simple, consistent, and as flexible as possible. All of the asynchronous methods return a `ValueTask` (or `ValueTask<bool>`) that represents a lightweight asynchronous operation that can avoid allocating if the operation completes synchronously and potentially even asynchronously. Additionally, the API is designed to be composable, in that the creator of a channel makes promises about its intended usage. When a channel is created with certain parameters, the internal implementation can operate more efficiently knowing these promises.

### Creation patterns

Imagine that you're creating a producer/consumer solution for a global position system (GPS). You want to track the coordinates of a device over time. A sample coordinates object might look like this:

```csharp
/// <summary>
/// A representation of a device's coordinates, 
/// which includes latitude and longitude.
/// </summary>
/// <param name="DeviceId">A unique device identifier.</param>
/// <param name="Latitude">The latitude of the device.</param>
/// <param name="Longitude">The longitude of the device.</param>
public readonly record struct Coordinates(
    Guid DeviceId,
    double Latitude,
    double Longitude);
```

#### Unbounded creation patterns

One common usage pattern is to create a default *unbounded* channel:

```csharp
var channel = Channel.CreateUnbounded<Coordinates>();
```

But instead, imagine that you want to create an unbounded channel with multiple producers and consumers. Set `SingleWriter = false` and `SingleReader = false` in the channel options:

```csharp
var channel = Channel.CreateUnbounded<Coordinates>(
    new UnboundedChannelOptions
    {
        SingleWriter = false,
        SingleReader = false,
        AllowSynchronousContinuations = true
    });
```

In this case, all writes are synchronous, even `WriteAsync`. This behavior occurs because an unbounded channel always has available room for a write immediately. However, by setting `AllowSynchronousContinuations` to `true`, the writes might end up doing work associated with a reader by executing their continuations. This setting doesn't affect the synchronicity of the operation.

#### Bounded creation patterns

With *bounded* channels, the configurability of the channel should be known to the consumer to help ensure proper consumption. That is, the consumer should know what behavior the channel exhibits when the configured bound is reached. The following examples show some of the common bounded creation patterns.

The simplest way to create a bounded channel is to specify a capacity. The following code creates a bounded channel with a max capacity of `1`.

```csharp
var channel = Channel.CreateBounded<Coordinates>(1);
```

Other options are available. Some options are the same as an unbounded channel, while others are specific to bounded channels. In the following code, the channel is created as a bounded channel that's limited to 1,000 items, with a single writer but many readers. Its full mode behavior is defined as `DropWrite`, which means that it drops the item being written if the channel is full.

```csharp
var channel = Channel.CreateBounded<Coordinates>(
    new BoundedChannelOptions(1_000)
    {
        SingleWriter = true,
        SingleReader = false,
        AllowSynchronousContinuations = false,
        FullMode = BoundedChannelFullMode.DropWrite
    });
```

To observe items that are dropped when using bounded channels, register an `itemDropped` callback:

```csharp
var channel = Channel.CreateBounded(
    new BoundedChannelOptions(10)
    {
        AllowSynchronousContinuations = true,
        FullMode = BoundedChannelFullMode.DropOldest
    },
    static void (Coordinates dropped) =>
        Console.WriteLine($"Coordinates dropped: {dropped}"));
```

Whenever the channel is full and a new item is added, the `itemDropped` callback is invoked. In this example, the provided callback writes the item to the console, but you're free to take any other action you want.

### Producer patterns

Imagine that the producer in this scenario is writing new coordinates to the channel. The producer can do this by calling [TryWrite](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.trywrite):

```csharp
static void ProduceWithWhileAndTryWrite(
    ChannelWriter<Coordinates> writer, Coordinates coordinates)
{
    while (coordinates is { Latitude: < 90, Longitude: < 180 })
    {
        var tempCoordinates = coordinates with
        {
            Latitude = coordinates.Latitude + .5,
            Longitude = coordinates.Longitude + 1
        };

        if (writer.TryWrite(item: tempCoordinates))
        {
            coordinates = tempCoordinates;
        }
    }
}
```

The preceding producer code:

- Accepts the `Channel<Coordinates>.Writer` (`ChannelWriter<Coordinates>`) as an argument, along with the initial `Coordinates`.
- Defines a conditional `while` loop that attempts to move the coordinates using `TryWrite`.

An alternative producer might use the `WriteAsync` method:

```csharp
static async ValueTask ProduceWithWhileWriteAsync(
    ChannelWriter<Coordinates> writer, Coordinates coordinates)
{
    while (coordinates is { Latitude: < 90, Longitude: < 180 })
    {
        await writer.WriteAsync(
            item: coordinates = coordinates with
            {
                Latitude = coordinates.Latitude + .5,
                Longitude = coordinates.Longitude + 1
            });
    }

    writer.Complete();
}
```

Again, the `Channel<Coordinates>.Writer` is used within a `while` loop. But this time, the [WriteAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.writeasync) method is called. The method continues only after the coordinates have been written. When the `while` loop exits, a call to [Complete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.complete) is made, which signals that no more data is written to the channel.

Another producer pattern is to use the [WaitToWriteAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.waittowriteasync) method, consider the following code:

```csharp
static async ValueTask ProduceWithWaitToWriteAsync(
    ChannelWriter<Coordinates> writer, Coordinates coordinates)
{
    while (coordinates is { Latitude: < 90, Longitude: < 180 } &&
        await writer.WaitToWriteAsync())
    {
        var tempCoordinates = coordinates with
        {
            Latitude = coordinates.Latitude + .5,
            Longitude = coordinates.Longitude + 1
        };

        if (writer.TryWrite(item: tempCoordinates))
        {
            coordinates = tempCoordinates;
        }

        await Task.Delay(TimeSpan.FromMilliseconds(10));
    }

    writer.Complete();
}
```

As part of the conditional `while`, the result of the `WaitToWriteAsync` call is used to determine whether to continue the loop.

### Consumer patterns

There are several common channel consumer patterns. When a channel is never ending, meaning it produces data indefinitely, the consumer could use a `while (true)` loop, and read data as it becomes available:

```csharp
static async ValueTask ConsumeWithWhileAsync(
    ChannelReader<Coordinates> reader)
{
    while (true)
    {
        // May throw ChannelClosedException if
        // the parent channel's writer signals complete.
        Coordinates coordinates = await reader.ReadAsync();
        Console.WriteLine(coordinates);
    }
}
```

Note

This code throws an exception if the channel is closed.

An alternative consumer could avoid this concern by using a nested while loop, as shown in the following code:

```csharp
static async ValueTask ConsumeWithNestedWhileAsync(
    ChannelReader<Coordinates> reader)
{
    while (await reader.WaitToReadAsync())
    {
        while (reader.TryRead(out Coordinates coordinates))
        {
            Console.WriteLine(coordinates);
        }
    }
}
```

In the preceding code, the consumer waits to read data. Once the data is available, the consumer tries to read it. These loops continue to evaluate until the producer of the channel signals that it no longer has data to be read. With that said, when a producer is known to have a finite number of items it produces and it signals completion, the consumer can use `await foreach` semantics to iterate over the items:

```csharp
static async ValueTask ConsumeWithAwaitForeachAsync(
    ChannelReader<Coordinates> reader)
{
    await foreach (Coordinates coordinates in reader.ReadAllAsync())
    {
        Console.WriteLine(coordinates);
    }
}
```

The preceding code uses the [ReadAllAsync](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelreader-1.readallasync) method to read all of the coordinates from the channel.

## Multiple producers and consumers

Channels support multiple concurrent producers and consumers. To enable this, create a channel with `SingleWriter = false` and `SingleReader = false` in the channel options. You then fan-out writing across multiple producer tasks and fan-in reading across multiple consumer tasks.

```csharp
static async Task UseMultipleProducersAndConsumersAsync()
{
    Channel<Coordinates> channel = Channel.CreateUnbounded<Coordinates>(
        new UnboundedChannelOptions
        {
            SingleWriter = false,
            SingleReader = false
        });

    // Start three concurrent producer tasks.
    Task[] producerTasks = Enumerable.Range(0, 3)
        .Select(id => ProduceAsync(id, channel))
        .ToArray();

    // Start two concurrent consumer tasks.
    Task[] consumerTasks = Enumerable.Range(0, 2)
        .Select(_ => ConsumeAsync(channel))
        .ToArray();

    // Wait for all producers to finish, then mark the channel as complete.
    await Task.WhenAll(producerTasks);
    channel.Writer.Complete();

    // Wait for all consumers to finish.
    await Task.WhenAll(consumerTasks);

    static async Task ProduceAsync(int id, Channel<Coordinates> channel)
    {
        Coordinates coordinates = new(
            DeviceId: Guid.NewGuid(),
            Latitude: -90 + (id * 30),
            Longitude: -180 + (id * 60));

        while (coordinates is { Latitude: < 90, Longitude: < 180 })
        {
            coordinates = coordinates with
            {
                Latitude = coordinates.Latitude + 0.5,
                Longitude = coordinates.Longitude + 1
            };
                
            await channel.Writer.WriteAsync(coordinates);
        }
    }

    static async Task ConsumeAsync(Channel<Coordinates> channel)
    {
        await foreach (Coordinates coordinates in channel.Reader.ReadAllAsync())
        {
            Console.WriteLine(coordinates);
        }
    }
}
```

The preceding code:

- Creates an unbounded channel that explicitly supports multiple concurrent writers and readers.
- Starts three concurrent producer tasks, each writing a series of coordinates with a unique device identifier.
- Starts two concurrent consumer tasks, each reading from the same channel using `ReadAllAsync`.
- Waits for all producers to finish, then calls [Complete](https://learn.microsoft.com/en-us/dotnet/api/system.threading.channels.channelwriter-1.complete) to signal that no more data is written to the channel.
- Waits for all consumers to finish draining the remaining data from the channel.

Tip

With multiple producers, only call `channel.Writer.Complete()` after **all** producers finish writing. This signals that no more data is written, allowing `ReadAllAsync()` to complete after consuming all remaining items.

## See also

- [On .NET show: Working with Channels in .NET](https://learn.microsoft.com/en-us/shows/on-net/working-with-channels-in-net)
- [.NET Blog: An Introduction to System.Threading.Channels](https://devblogs.microsoft.com/dotnet/an-introduction-to-system-threading-channels)
- [Managed threading basics](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-basics)
