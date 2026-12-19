# RateKit

[![Build](https://github.com/VprasannaK/ratekit/actions/workflows/ci.yml/badge.svg)](https://github.com/VprasannaK/ratekit/actions/workflows/ci.yml)
[![NuGet](https://img.shields.io/nuget/v/RateKit.svg)](https://www.nuget.org/packages/RateKit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Rate limiting for .NET, with in-memory, Redis and PostgreSQL storage.

> **Status:** early development. The library is not yet implemented or published.

## Quick start

The API below is a sketch of the intended usage and may change.

```csharp
// dotnet add package RateKit
using RateKit;

var limiter = new TokenBucketLimiter(capacity: 100, refillPerSecond: 10);

var result = await limiter.TryAcquireAsync("user:42");
if (!result.IsAllowed)
{
    Console.WriteLine($"Retry after {result.RetryAfter}");
}
```

## Algorithms

| Algorithm | How it works | Good for | Status |
|---|---|---|---|
| Token bucket | Tokens refill at a steady rate; each request spends one | Allowing short bursts | Planned |
| GCRA | Tracks the theoretical arrival time of the next request | Smooth limiting with little state per key | Planned |

## Documentation

Full documentation is not written yet.

- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## License

[MIT](LICENSE)
