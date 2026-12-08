# Tedd.ThreadPatterns

Small helpers for repeated background-thread work. `ThreadLoopAction` runs an
action on a named background thread, logs exceptions, and retries after a
configurable delay. Cancellation is cooperative.

## Install

```sh
dotnet add package Tedd.ThreadPatterns
```

## Example

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging.Abstractions;
using Tedd;

using var cancellation = new CancellationTokenSource();

var worker = ThreadLoopAction.StartNewBackgroundThread(
    NullLogger.Instance,
    "Example worker",
    token =>
    {
        if (!token.IsCancellationRequested)
            Console.WriteLine("Perform one unit of work");
    },
    cancellation.Token,
    retryDelayMs: 250);

await Task.Delay(1000);
cancellation.Cancel();
```

Supply an `ILogger` from your application to capture diagnostic messages.
An optional `exceptionAction` callback receives exceptions thrown by the
worker action. The delay applies after each iteration, including failed
iterations. Cancellation is checked between iterations; the sleep interval
itself is not interruptible. This helper is not a thread pool or task scheduler
and does not expose a join operation.

Targets .NET Standard 2.0.

[NuGet package](https://www.nuget.org/packages/Tedd.ThreadPatterns) |
[Source](https://github.com/tedd/Tedd.ThreadPatterns)

## License

[Apache License 2.0](LICENSE).
