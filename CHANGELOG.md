# Changelog

All notable changes to **Mqtt.Client** are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [SemVer](https://semver.org/) (post-1.0).

## [1.2.0] — 2026-12-29

### Added
- Add `net11.0` to Mqtt.Client and Mqtt.Client.Testing, including NativeAOT validation. Keep all five existing targets: `netstandard2.0`, `netstandard2.1`, `net8.0`, `net9.0`, and `net10.0`.

### Fixed
- Pin transitive System.Text.Json to 10.0.16 on existing targets and 11.0.1 on `net11.0` to address two high-severity .NET denial-of-service advisories.

### Changed
- Build with .NET SDK 11.0.101. Use .NET runtime packages 11.0.1 and SourceLink 11.0.101 on `net11.0`; keep the existing targets on runtime packages 10.0.16 and SourceLink 10.0.405.
- Update Microsoft.NET.Test.Sdk to 18.13.0, TUnit to 1.96.0, Meziantou.Analyzer to 3.0.366, and Roslynator analyzers to 5.1.1.

## [1.1.7] — 2026-11-16

### Changed
- Update .NET 10 runtime and test packages to 10.0.15 and the pinned SDK to 10.0.404.
- Update Microsoft.NET.Test.Sdk, coverlet.collector, SourceLink, and Meziantou.Analyzer to current compatible releases; use setup-dotnet v6.1.0 in workflows.
- Update TUnit to 1.85.0 after qualifying the authentication round-trip cap test on net8.0, net9.0, and net10.0.
- Pin interop CI to Ubuntu 24.04: the last successful run used Mosquitto 2.0.18 there, while Ubuntu 26.04 with Mosquitto 2.0.22 timed out waiting for listeners; the pinned run passed.
- Retain netstandard2.0, netstandard2.1, net8.0, net9.0, and net10.0 support.

## [1.1.6] — 2026-10-26

### Changed
- Update .NET 10 runtime and test packages to 10.0.14 and the pinned SDK to 10.0.403.
- Update Microsoft.NET.Test.Sdk, SourceLink, and Meziantou.Analyzer to current compatible releases.

## [1.1.5] — 2026-10-11

### Changed
- Update runtime dependencies to the latest stable releases, including .NET libraries 10.0.12 and Pipelines.Sockets.Unofficial 2.3.1, while retaining all existing target frameworks.
- Update analyzers, versioning, SourceLink, TUnit, MQTTnet, coverage, fuzzing and benchmark dependencies; pin .NET SDK 10.0.401, local coverage/fuzzing tools and current workflow actions.
- Update the pinned libfuzzer-dotnet driver to its latest published Ubuntu release.

### Fixed
- Preserve the underlying channel-closed exception when reporting that the client is not connected.
- Instrument the compiled client assembly when collecting coverage and reject empty reports or failed collection steps.
- Pass benchmark filters as individual shell arguments, default push-triggered runs to all benchmarks, and reject missing or empty measurements.

## [1.0.2] — 2026-06-27

### Added
- **netstandard2.0 support.** `Mqtt.Client` and `Mqtt.Client.Testing` now also target `netstandard2.0` (alongside `netstandard2.1`/`net8.0`/`net9.0`/`net10.0`), broadening reach to .NET Framework 4.6.1+ and older runtimes. The TCP, TLS and SOCKS5 transports are fully supported. The **WebSocket transport is unavailable on netstandard2.0** — its `WebSocketPipe` dependency targets netstandard2.1+ — and a `ws://`/`wss://` endpoint throws `PlatformNotSupportedException` there. Every adaptation is a netstandard2.0-gated polyfill or extension method (span `Encoding`, Memory-based stream I/O, `SequenceReader<T>`, the nullable-annotation and `init`/`required` attributes, and an `SslClientAuthenticationOptions` shim), so the net8.0+/netstandard2.1 code paths — and their performance — are byte-for-byte unchanged.
- **`Mqtt.Client.Testing` — an embeddable, in-process MQTT broker for tests.** A new companion NuGet package exposing `MqttTestBroker`: a pure-managed MQTT 3.1.1 + 5.0 broker that listens on an ephemeral loopback port and is started/stopped entirely in-process, with no native dependencies and nothing to install. It supports QoS 0/1/2, `+`/`#` wildcards, retained messages, Last Will and keep-alive; runs on every target framework (`netstandard2.1`–`net10.0`); and allows many isolated broker instances to run at once for parallel tests. It is published to the GitHub Packages feed and nuget.org alongside `Mqtt.Client`.
- **Cross-implementation interop tests + benchmarks against Eclipse Mosquitto (C).** A new `Mqtt.Client.InteropTests` project drives a real Mosquitto broker and the `mosquitto_pub`/`mosquitto_sub` C client tools, covering QoS 0/1/2 round-trips, our-publish→C-subscribe (retained), C-publish→our-subscribe, Last Will, MQTT 5 properties and TLS. A `--crosslang` mode in the benchmarks measures end-to-end publish→receive throughput for Mqtt.Client, MQTTnet and two native-C datapoints side-by-side — the `mosquitto_pub` CLI tool and a purpose-built **paho.mqtt.c** publisher (synchronous `MQTTClient` v5 API, one persistent connection, QoS 1 pipelined) for a true apples-to-apples library baseline — recorded in the **Cross-implementation throughput** section of `docs/benchmarks.md`. All skip when their dependencies are not installed; a new `interop` CI job runs them on Linux (apt-installing `libpaho-mqtt-dev` and compiling the harness), and `scripts/interop.ps1` reproduces them locally via Docker.

## [1.0.1] — 2026-06-24

### Added
- **Inbound QoS 2 exactly-once delivery.** The client now tracks received QoS 2 packet identifiers between an inbound PUBLISH and its PUBREL: a message is delivered exactly once, a redelivered PUBLISH is re-acked with PUBREC without re-dispatching, and the state is released on PUBREL → PUBCOMP.
- **Session persistence + redelivery on reconnect (opt-in via `WithPersistence`).** `IPersistentSessionStore` / `FileSessionStore` are now wired into the client: outbound QoS 1/2 publishes are saved on send and removed on their terminal ack; on a Session-Present reconnect they are resent with DUP = 1 (packet-identifier reservations restored) and the original `PublishAsync` awaiter completes on the post-reconnect ack; a clean-session reconnect discards them. A new companion interface `IPersistentInboundQoS2Store` (implemented by both built-in stores) persists inbound QoS 2 receipt state so exactly-once de-duplication also survives a reconnect.
- **Receive Maximum flow control.** Outbound in-flight QoS > 0 publishes are bounded to the broker's advertised Receive Maximum. `MqttClientOptions.ReceiveMaximumBehavior` / `WithReceiveMaximumBehavior(...)` selects `Backpressure` (await a slot — default) or `Reject` (throw when full).
- **Honour CONNACK limits.** Outbound publishes are checked against the broker's Maximum QoS, Retain Available, Maximum Packet Size and Topic Alias Maximum. `MqttClientOptions.BrokerLimitBehavior` / `WithBrokerLimitBehavior(...)` selects `Reject` (throw — default) or `Adapt` (downgrade QoS, drop an unavailable retain flag / over-limit alias); an oversized packet always throws.
- **MQTT 5 request/response helper.** `MqttClient.RequestAsync(requestTopic, payload, MqttRequestOptions?, …)` publishes with a Response Topic and unique Correlation Data and completes on the correlated reply, over a lazily-established shared response subscription. `MqttRequestOptions` configures the response topic, request QoS and timeout.

## [1.0.0] — 2026-06-24

First stable release. The pre-1.0 API changes consolidated under the entries below are now the
stable 1.0 baseline, and the library follows [SemVer](https://semver.org/) from here on.

### Added
- **SOCKS5 proxy support** (RFC 1928) for the TCP and TLS transports, with optional RFC 1929
  username/password authentication. Configure via `MqttClientBuilder.WithSocks5Proxy(...)` or
  `MqttClientOptions.Proxy` (`Socks5ProxyOptions`). Broker host names are resolved at the proxy
  by default (remote DNS); set `ResolveHostnamesRemotely = false` to resolve locally. WebSocket
  transports do not support SOCKS5. New public `Socks5ProxyException` surfaces proxy failures.
- `tests/README.md`, `src/README.md` — per-folder content guides.
- `PublishAsync(string, ReadOnlySequence<byte>, …)` overload — publish payloads that span
  multiple buffer segments (pre-chunked / pipelined data) without first concatenating them.
- `MqttMessage.PayloadMemory` and `MqttLastWill.PayloadMemory` — contiguous `ReadOnlyMemory<byte>`
  views and convenience initializers over the new sequence-typed `Payload`.
- **Inline-handler subscriptions:** `SubscribeAsync(string, Func<MqttMessage, ValueTask>, …)`
  delivers each message on the receive loop with a **true zero-copy** payload (a slice of the
  receive buffer, valid only inside the handler). Back-pressure flows to the broker while it runs.
- **Async credential reload on reconnect.** New `IMqttCredentialsProvider` (`ValueTask<MqttCredentials> GetCredentialsAsync(CancellationToken)`) is consulted on every connect — initial and each automatic reconnect — so freshly-loaded username/password (a rotated SAS token, a refreshed JWT/OAuth bearer used as the password) are presented each time rather than captured once. Configure via `MqttClientBuilder.WithCredentialsProvider(...)` (interface or `Func<…>` delegate) or `MqttClientOptions.CredentialsProvider`; when set it overrides the static `Username`/`Password`. The MQTT 5 enhanced-auth handler (`IMqttAuthenticationHandler`) was already re-driven per (re)connect. AOT-clean; no wire-format change.
- **Kubernetes service-account-token auth with reconnect-on-rotation.** New `KubernetesServiceAccountTokenCredentialsProvider` reads a SAT from a mounted file (default `/var/run/secrets/kubernetes.io/serviceaccount/token`) and presents it as the MQTT password (optional fixed username), and watches the file — periodic polling (5-min default) plus a `FileSystemWatcher` — so when the kubelet rotates the token the client reconnects to present the fresh one. Configure via `MqttClientBuilder.WithKubernetesServiceAccountToken(...)`. Enabled by two supporting additions: `MqttClient.ReconnectAsync(...)` (force a credential-refreshing reconnect) and the optional `IMqttCredentialsChangeNotifier` change-signal interface that the client subscribes to. BCL-only and AOT-clean; the client disposes an `IDisposable`/`IAsyncDisposable` credentials provider on disposal.

### Changed
- **Transport — socket-backed duplex pipes (zero-copy I/O).** The TCP, TLS, and WebSocket transports now bridge to `System.IO.Pipelines` via [Pipelines.Sockets.Unofficial](https://github.com/mgravell/Pipelines.Sockets.Unofficial) (`SocketConnection` for raw TCP, `StreamConnection` for the TLS `SslStream`) and [WebSocketPipe](https://github.com/devlooped/WebSocketPipe) (WebSockets) — both MIT-licensed and verified NativeAOT/trim-clean. `SocketConnection` drives the socket with a pooled `SocketAsyncEventArgs` scatter-gather **directly over the pipe buffers** (no `NetworkStream`, no per-write allocation), replacing the hand-rolled stream pumps. The SOCKS5 proxy flow is preserved — the connector's already-connected socket is handed to `SocketConnection.Create`.
- **MQTTnet parity — large-payload send, connect memory, and decode overhead.** Outbound TCP writes now go out as a single scatter-gather `Socket.SendAsync(IList<ArraySegment<byte>>)` per flush instead of one awaited `NetworkStream.WriteAsync` per 8 KB pipe segment (128 awaits/syscalls → 1 for a 1 MiB payload), removing the large-payload publish regression; inbound reads go straight through `Socket.ReceiveAsync`, bypassing `NetworkStream` (TLS/WebSocket keep the stream path). The 8 KB packet-id bitmap is now allocated lazily and `DisconnectAsync` drops a `Task.Delay`/`Task.WhenAny` pair, taking connect-cycle allocation below MQTTnet (≈ 1.12× → 0.88×). PUBLISH decode drops redundant `ReadOnlySequence<byte>` accesses (duplicate `IsSingleSegment`/`FirstSpan`) and inlines its span helpers, shaving the fixed per-decode overhead. AOT-clean; covered by a new multi-segment large-payload round-trip integration test.
- **Encode/decode performance — now faster than MQTTnet across the codec micro-benchmarks.** PUBLISH
  encoding writes the remaining-length varint at its exact width up front for the common
  property-less case (no 1-byte placeholder + body-shift back-patch), `PipeBufferWriter` indexes a
  cached `byte[]`+offset instead of re-deriving `Memory<byte>.Span` on every field write, and the
  non-pooled decode path skips the redundant zero-init of the payload buffer
  (`GC.AllocateUninitializedArray`). Result (Job.Default, same hardware): PUBLISH encode ≈ 0.70–0.75×
  MQTTnet at every payload size (was ≈ 1.3×), large-payload decode ≈ 1.0× (was 1.38×), with all
  memory ratios ≤ 1.0. AOT-clean.
- **Graceful disconnect.** `DisconnectAsync` now waits briefly (≤ 2 s) for the broker to close the
  TCP connection after the client sends `DISCONNECT`, so the broker is the active closer and the
  client's ephemeral port is not parked in `TIME_WAIT`. This prevents local port-range exhaustion
  (`SocketException 10048`) under rapid connect/disconnect churn; it falls back to a client-side
  close if the broker doesn't close in time.
- **Codec performance.** The encoder no longer reserves 4 bytes for every remaining-length field and
  shifts the body to fit (it reserves 1 and grows in place only for large packets), and MQTT 5
  property blocks are written **inline** behind a 1-byte length placeholder instead of into a second
  pooled `MqttBufferWriter` that was copied in — removing a pool rent + copy per properties-bearing
  packet. The decoder reads contiguous (single-segment) packets directly from the segment span via
  `BinaryPrimitives`, falling back to `SequenceReader<byte>` only for multi-segment input, and avoids
  a `List<uint>` allocation for the common single subscription identifier. Result (256 B PUBLISH,
  same hardware): encode ≈ 100 → 60 ns and per-encode allocation 64 → 0–32 B; small-packet decode
  ≈ 229 → 158 ns. All AOT-clean (no `unsafe`/suppressions).
- **API (breaking, pre-1.0):** the default payload type is now `ReadOnlySequence<byte>`.
  `MqttMessage.Payload` and `MqttLastWill.Payload` changed from `ReadOnlyMemory<byte>` to
  `ReadOnlySequence<byte>`; the `ReadOnlyMemory<byte>` form is available via the `PayloadMemory`
  property/initializer and the `PublishAsync(ReadOnlyMemory<byte>)` overload (unchanged signature).
- **Inbound payloads are pooled by default (breaking behavior).** Channel-delivered `MqttMessage`s
  now own an `ArrayPool<byte>` buffer and **must be disposed** after use; the decoder no longer
  allocates a `byte[]` per PUBLISH. Set `MqttClientOptions.RetainableInboundMessages = true` to
  restore garbage-collected payloads that may be retained freely (replaces the former
  `ReuseInboundBuffers` opt-in, with the default inverted). MQTT 5 `CorrelationData` rides in the
  same pooled buffer.
- QoS > 0 publish, SUBSCRIBE and UNSUBSCRIBE acks await a pooled `IValueTaskSource`
  (`AckCompletionSource`) instead of allocating a `TaskCompletionSource<object?>` + `Task` per
  operation. Publish-ack latency timing uses `Stopwatch.GetTimestamp()` (no `Stopwatch` allocation).
- Outbound MQTT 5 authentication data is held as `ReadOnlyMemory<byte>` and written directly (no
  `byte[]` copy); `FileSessionStore` writes through a pooled buffer.
- **Testing/CI:** the full unit-test suite now runs under **NativeAOT** in CI — the
  `net8.0`/`net9.0`/`net10.0` TUnit suite is additionally published with `PublishAot` on `net10.0`
  and the native binary is executed as a trim/AOT gate — replacing the standalone `AotTests` smoke
  project. The reflection-based public-API snapshot test moved to a dedicated
  `Mqtt.Client.ApiTests` project so it is excluded from the AOT-published suite.

### Notes
- The receive hot path now allocates **no `byte[]`**: inline handlers are fully zero-copy, and the
  channel path copies into pooled buffers. Remaining copies are confined to data that escapes to the
  caller with indefinite lifetime (inbound auth data, persisted-message reads, one-time password
  encoding) and are documented in source.
- The library now takes two small **MIT-licensed** transport dependencies — `Pipelines.Sockets.Unofficial` and `WebSocketPipe` (both built on `System.IO.Pipelines`, NativeAOT/trim-clean, `netstandard2.1`-compatible). The internal pooling/`IValueTaskSource` techniques (inspired by [.NEXT](https://github.com/dotnet/dotNext)) remain BCL-only (`ManualResetValueTaskSourceCore<T>`, `ArrayPool<T>`, `ReadOnlySequence<T>`).

## [0.9.3] — 2026-06-17

### Added
- `src/README.md` and `tests/README.md` describing every file / project.
- Unit tests for subscription overflow modes (Wait / DropOldest / DropNewest), decoder property branches for SUBACK/UNSUBACK/DISCONNECT/AUTH, sequence-reader segmented input.

### Changed
- `MqttClient.ReadLoopAsync` tracks bytes consumed via a running counter delta instead of `buffer.Slice(start, end).Length` (no segment walk).
- `OutboundEnvelope` is now a `readonly struct` (was a sealed class). Saves ~50 B per publish; verified at 256 B QoS 0.

### Coverage
- Unit: 76.6 % → **81.1 %** line, 58.3 % → **65.4 %** branch.
- Combined (+ integration): 83.1 % → **86.4 %** line, 65.2 % → **71.9 %** branch.

## [0.9.2] — 2026-06-17

### Added
- `FakePipeTransport` + `FakeBroker` test infrastructure — in-process `IMqttTransport` over paired `Pipe`s so `MqttClient` can be driven end-to-end without a real broker.
- 8 new unit-test files (51 tests added): MqttClient via fake, codec all-packets, persistence, exceptions/event args, DI extensions, subscription extensions, builder additional, decoder malformed-input.
- `MqttClientOptions.ClearPooledBuffers` (opt-in) — zero pooled payload buffers on `ArrayPool.Return` for callers handling secrets.
- Security audit findings F1–F8 documented in `docs/security-audit.md` (post-v0.9 branch re-audit).

### Fixed
- **Real bug** — `UnsubscribeOnServerAsync` waited forever on `CancellationToken.None` for UNSUBACK. Bounded wait now linked to `OperationTimeout` and client-shutdown CTS so disposing the client or hitting the operation timeout unblocks any pending unsubscribe.
- `EncodePublishHeader` length arithmetic now `checked()` (defence in depth on top of `PatchRemainingLength`'s 268,435,455 cap).
- `WriteRawAsync` chunk loop defensively throws on a zero-length `PipeWriter.GetMemory` result (would otherwise spin forever per contract violation).

### Changed
- Pipe `PauseWriterThreshold` now scales with `MaxIncomingPacketSize × 2` (with a 1 MiB floor). Previously hardcoded 1 MiB; raising `MaxIncomingPacketSize` above 1 MiB now works without deadlocking.

### Coverage
- Unit: 36.4 % → **76.6 %**; combined: 65.7 % → **83.1 %**. Tests: 30 → **81**.

## [0.9.1] — 2026-06-17

### Changed (performance)
- **Zero-copy publish** — `MqttPacketEncoder.EncodePublishHeader` writes only the fixed + variable header (with payload length pre-counted into the var-int). `MqttClient.PublishAsync` / `TryPublish` then submit the payload as a separate `PipeWriter` write, eliminating the per-publish memcpy through `MqttBufferWriter`.
- 8 KB minimum pipe segment size in `StreamPipeReader` / `StreamPipeWriter` to reduce segment churn on large inbound payloads.
- `SubscribeReceiveBenchmark` made fair (pre-built `MqttApplicationMessage` on both paths; previously the Mqtt.Client side rebuilt per iteration, inflating its alloc count).

### Benchmarks (vs MQTTnet 5.x, 256 B payload)
- Publish QoS 0: 0.19× → **0.12×** time.
- Publish QoS 1: 0.84× → **0.95×** time.
- Publish QoS 2: 0.85× → **0.97×** time.
- Subscribe receive: 1.07× → **0.99×** time, alloc 1.62× (at 64 KB) → **0.75×**.
- Connect: 1.05× → **0.86×** time.

## [0.9] — 2026-06-17

### Added
- Initial public release. High-performance, low-allocation MQTT 3.1.1 + 5.0 client for .NET.
- Multi-TFM: `netstandard2.1`, `net8.0`, `net9.0`, `net10.0` (NativeAOT-clean on net10.0).
- Channels-style API (`MqttSubscription.Reader: ChannelReader<MqttMessage>`, `TryPublish` / `PublishAsync`).
- TCP, TLS, WebSocket, Secure WebSocket transports.
- QoS 0/1/2 publish; auto-reconnect with exponential backoff; MQTT 5 outbound topic alias.
- Fluent `MqttClientBuilder`, source-generated logging, `System.Diagnostics.Metrics`, ActivitySource, DI extensions.
- BenchmarkDotNet comparison vs MQTTnet 5.x; SharpFuzz harnesses (Linux); unit + integration + AOT smoke + fuzz reproducer suites.
- Secure defaults: TLS 1.2/1.3, CRL on, `MaxIncomingPacketSize` capped at 1 MiB.
- `Nerdbank.GitVersioning` for `version.json`-driven versioning; pack with SourceLink + symbols.

[1.1.7]: https://github.com/marcschier/mqtt-client/releases/tag/v1.1.7
[1.1.6]: https://github.com/marcschier/mqtt-client/releases/tag/v1.1.6
[1.1.5]: https://github.com/marcschier/mqtt-client/releases/tag/v1.1.5
[1.2.0]: https://github.com/marcschier/mqtt-client/releases/tag/v1.2.0
[Unreleased]: https://github.com/marcschier/mqtt-client/compare/v1.2.0...HEAD
[1.0.1]: https://github.com/marcschier/mqtt-client/releases/tag/v1.0.1
[1.0.0]: https://github.com/marcschier/mqtt-client/releases/tag/v1.0.0
[0.9.3]: https://github.com/marcschier/mqtt-client/releases/tag/v0.9.3
[0.9.2]: https://github.com/marcschier/mqtt-client/releases/tag/v0.9.2
[0.9.1]: https://github.com/marcschier/mqtt-client/releases/tag/v0.9.1
[0.9]: https://github.com/marcschier/mqtt-client/releases/tag/v0.9
