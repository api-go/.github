[English](README.md) | [简体中文](README.zh-CN.md)

# @go Development Guide (INDEX)

## Design Philosophy & Principles

This project provides an ultra-lean, friction-free, secure, and high-performance Go development infrastructure.

- **Unity**: Standardized toolset to reduce cognitive load.
- **Ease of Use**: Simplified APIs for rapid development.
- **Reliability & Security**: Security-first approach in encryption and memory management.
- **Performance**: Optimized for execution efficiency.
- **Problem Solving**: Focuses on core friction points like type conversion and service discovery.

---

## Module Inventory & API Reference

Docs: https://github.com/api-go/


Versions and APIs below refer to released tags; local unreleased changes are not included.

### go/jsmod v1.5.6
Registry for JS modules with unsafe method tracking.
- **API**: `Register`, `GetModules`, `NewContext`, `Get`, `IsSafeMode`, `MakeError`

### go/timer v1.5.2
Time stream control and retries.
- **API**: `Retry`, `Start`, `WithBackoff`, `WithMaxRetries`, `NewDebouncer`, `NewThrottler`, `NewTimeWheel`, `RunTimeout`, `Tracker`

### go/cast v1.5.9
Semantic type conversion and generic utilities.
- **API**: `To`, `Convert`, `As`, `ToMap`, `ToSlice`, `FillMap`, `FillSlice`, `ToJSON`, `ToJSONBytes`, `PrettyToJSON`, `FromJSON`, `UnmarshalJSON`, `ToYAML`, `FromYAML`, `UnmarshalYAML`, `ParseTime`, `FormatTime`, `Int`, `String`, `Bool`, `Duration`, `RealValue`, `GetLowerName`, `GetUpperName`, `FixUpperCase`

### go/rand v1.5.5
High-concurrency random generation.
- **API**: `Int`, `FastInt`, `Float`, `FastFloat`, `Byte`, `Bytes`, `Perm`, `Shuffle`

### go/encoding v1.5.9
Standard and integer encoding.
- **API**: `Hex`, `UnHex`, `Base64`, `UnBase64`, `Base64Raw`, `URLBase64`, `UnURLBase64`, `URLBase64Raw`, `URLEncode`, `UnURLEncode`, `HTMLEscape`, `HTMLUnescape`, `UTF8Valid`, `NewIntEncoder`, `EncodeInt`, `AppendInt`, `DecodeInt`, `ExchangeInt`, `FillInt`, `HashInt`, `FoldInt`, `SortJoin`

### go/js v1.5.21
- **已发布 / Released v1.5.20**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
Named-function validation uses parsed syntax, preserving matching text in literals and comments.
Lightweight low-code engine based on goja with automatic bridging and safe mode.
- **API**: `Define`, `Call`, `CallContext`, `Doc`, `CheckVersion`, `FuncList`, `NewPool`, `Start`, `Stop`, `Status`

### go/shell v1.5.10
- Windows process support and Unix process-group isolation.
Terminal styling and command execution.
- **API**: `Run`, `RunCommand`, `Start`, `InteractiveRun`, `Pipeline`, `PipelineCommands`, `Style`, `StripANSI`, `Red`, `Green`, `Blue`, `Yellow`

### go/safe v1.5.6
- **已发布 / Released v1.5.6**: SealSelfContained / OpenSelfContained: versioned authenticated self-contained obfuscation; all recovery material embedded, offline recovery possible.
Memory protection and secure erasure.
- **API**: `NewSafeBuf`, `NewSafeString`, `LockMemory`, `UnlockMemory`, `DisableCoreDump`, `ZeroMemory`, `EncryptChaCha20`, `DecryptChaCha20`, `MakeSafeToken`, `Concat`, `Base64`, `Hex`, `UrlEncode`

### go/id v1.5.10
Distributed and DB-optimized IDs.
- **API**: `NewIDMaker`, `Get8Bytes4KPerSecond`, `Get9Bytes90KPerSecond`, `Get10Bytes14MPerSecond`, `Get11Bytes900MPerSecond`, `Get12BytesUltraPerSecond`, `GetForMysql`

### go/crypto v1.5.11
- **已发布 / Released v1.5.11**: SetDefaultAESFromSafeBuf: ownership transfers only on successful one-shot installation; errors retain caller ownership.
- **v1.5.9**: `EncryptAutoIV`, `EncryptBytesAutoIV`, `EncryptAndEraseAutoIV`; AES-GCM writes `12-byte nonce || ciphertext || 16-byte tag`. Common Decrypt authenticates embedded-IV first, then legacy configured-IV; raw explicit-IV APIs and existing encryption remain unchanged. Optional `AutoIVCipher` preserves engine interface compatibility. Prefer automatic IVs for new data.
Mainstream and hybrid encryption.
- **API**: `NewAESGCM`, `NewRSA`, `NewECDSA`, `NewED25519`, `NewX25519`, `EncryptBytes`, `DecryptBytes`, `Sign`, `Verify`, `MD5`, `SHA1`, `SHA256`, `SHA512`, `HMACSHA256`

### go/file v1.5.11
- **已发布 / Released v1.5.11**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
High-performance IO and memory files.
- **API**: `Exists`, `EnsureParentDir`, `Read`, `ReadBytes`, `Write`, `WriteBytes`, `Copy`, `Move`, `Remove`, `Mkdir`, `Search`, `UnmarshalFile`, `MarshalFile`, `PatchFile`, `Archive`, `Compress`, `LoadFileToMemory`

### go/config v1.5.10
- **已发布 / Released v1.5.10**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
Configuration loading with env overrides.
- **API**: `Load`, `To`

### go/crypto-sm v1.5.10
- **已发布 / Released v1.5.10**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
National Cryptographic Standard (SM2/3/4).
- **API**: `NewSM2`, `SM3`, `SM3ToHex`, `SM3ToBase64`, `SM3ToURLBase64`, `NewSM4CBC`, `NewSM4GCM`, `Encrypt`, `Decrypt`

### go/document v1.5.11
- **已发布 / Released v1.5.11**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
Lean and high-performance Office bridge, supporting Excel/Word/PPT/PDF/Graph/CSV/MD to JSON/Markdown conversion.
- **API**: `Open`, `Create`, `Save`, `ToJSON`, `ToMarkdown`, `ToMarkdownWithAssets`, `ReadText`

### go/vision v1.5.10
- **已发布 / Released v1.5.10**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
High-performance image processing, QR/Barcode, FFmpeg video orchestration, and transformations.
- **API**: `Load`, `Save`, `Convert`, `New`, `ParseColor`, `RandColor`, `Capture`, `Recognize`, `GenerateImagePreview`, `GenerateVideoPreview`, `GenerateAudioPreview`, `NewAnimation`, `NewVideo`, `ProcessVideoFrames`

### go/watch v1.5.12
- **已发布 / Released v1.5.12**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
AI-friendly file watching.
- **API**: `Start`, `EasyStart`, `Watcher`
- **CLI**: `watch` — 文件变更时执行命令，支持 `-go`/`-web`/`-js`/`-py` 预设

### go/keys v1.5.16

- **Released v1.5.16**: Uses Service v1.5.62 and Shell v1.5.10.
- **Released v1.5.14**: Hidden terminal input and byte-preserving pipelines for CLI encryption and decryption. Named keys can use the agent without prompting.
- **已发布 / Released v1.5.13**: Go self-contained export; CLI help before authentication, --non-interactive, strict decryption and nonzero failures; LoadPasswordStrict.
- **v1.5.11**: AES-GCM keystore/password/CLI/REPL writes use embedded random IVs, retaining legacy reads and export callbacks. CBC/SM4 formats unchanged. Release validation uses published crypto v1.5.9 and crypto-sm v1.5.8, without replacements. Upgrade receivers before enabling new writers.
Secret management and cross-language encryption tool.
- **CLI**: `keys list/create/remove`, `keys export <name> <language>`, `keys keep-key <name> [--ttl duration]`, `keys forget-key <name>` / `keys forget-key --all`, `keys <name> list/create/remove/encrypt/decrypt`.
- **Temporary key authorization**: `keys list-keep-key` reports key names and expiry in the current store. `keep-key` defaults to 24 hours and accepts durations such as `1d`. The per-user, per-store agent supports export, encryption and decryption, checks the source-file fingerprint and supports explicit clearing.
- **Exports and storage**: preserve 12–16 byte IVs in all five languages; Go directly sets default AES (register observers during package variable initialization). Strict keystore authentication, confined paths, exclusive key creation and Unix 0600 secret files.
- **Library additions**: `RemoveKeystore`, `KeySet.SourceFingerprint`, `OpenMemoryKeySet`. Windows agent/library cross-compile; the CLI remains blocked by shell v1.5.8 platform isolation.

### go/log v1.5.27

- Console rendering, local queries and command APIs no longer require shell or Bleve.

- Shared file workers preserve per-file order. Use AddSensitive to extend masking.

- Use `collector.Client.LatestTopology(ctx, apps)` for a five-minute snapshot scoped to source apps. Check `Partial` during warm-up.

- `collector.Client.CallTopology` and `StreamTopology` report cancellations in `CallEdge.Canceled`. They count toward request rate and leave success, failure and health unchanged. Legacy `context canceled` records are recognized. Health is unknown if an old snapshot retains only a cancellation.

- **Released v1.5.23**: Incremental call topology statistics and `collector.Client.StreamTopology`.
- **Released v1.5.22**: Compressed archive collection, daily indexing, live Tail, call topology and index rebuilds.
- **已发布 / Released v1.5.21**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **Query API**: `QueryOptions`, `LogPath`, `DefaultConfig`, `Query`, `QueryFile`, `FormatStream`, `FormatArchiveStream`, `RunCommand`, `FileWriter.Err`, `Config.NoCompress`.
Meta-driven asynchronous logging.
- **API**: `Debug`, `Info`, `Warning`, `Error`, `As`, `New`, `NewLogger`, `SetDefaultConfig`, `SetDefaultName`, `Viewable`, `ToJSON`, `GetEntry`, `WithEntry`, `RegisterType`, `GetMeta`, `LoadMeta`, `SetMetaFilePath`, `Marshal`, `RegisterWriterMaker`, `AddStdLogFilter`, `SetStdLogOutput`, `GetDroppedLogs`, `WriterService.Start`, `WriterService.Stop`, `WriterService.Status`
- **File output**: defaults to compressed .gz/.dict pairs; NoCompress=true retains plain JSON arrays. Empty SplitTag uses a fixed file, otherwise files split by the tag. Synchronous flush outside service lifetime; buffered asynchronous writes while running.

### go/log/collector v1.5.27

- Install `github.com/api-go/log/collector` separately for Client.Run, Server.ServeHTTP, Tail, LatestTopology and Bleve daily indexes. The import path is unchanged. Requires log v1.5.27 or newer.

### go/http v1.5.21

- OriginDNS.Validate, LookupFunc and OriginDialer support UDP, TCP, DoH and DoT. The zero value uses system resolution. Replace the transport and retire idle connections when the policy changes.

- Default HTTP clients share a dedicated idle pool (128 per host, 1024 total).
- **已发布 / Released v1.5.19**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **External address**: `ExternalAddressPolicy`, `NewExternalAddressResolver`, `ExternalAddressResolver.Prepare`, `RequestExternalAddress`, `PreparedExternalAddress`, `ExternalAddress.IsHTTPS/SameOrigin/RelayHeaders`. Default controlled-service Request-ID relay; optional Mode direct/trusted and direct-peer CIDRs. Paired single-value forwarding headers, pinned snapshots and structured Origin checks; Forwarded is unsupported. Request-ID is relay context, not authentication.
- **JS request contract**: JS GET/DELETE retain response objects instead of entering the error-return slot; HTTP JS calls propagate cancellation and Multipart DELETE authorizes local files.
- **WebSocket**: replace client WebSocket/WebSocketContext with Open/OpenContext, returning connection, handshake response and error; http.Header preserves multiple values. New Client.Clone, Client.WebSocketDialer and Client.SetWebSocketDialer support independent HTTP/1.1 dialing. Rejected bodies are capped and their lengths normalized.
High-performance HTTP client.
- **API**: `NewClient`, `NewClientH2C`, `Get`, `Post`, `Put`, `Delete`, `Head`, `Do`, `DoContext`, `ManualDoContext`, `To`, `Open`, `OpenContext`, `Client.Clone`, `Client.WebSocketDialer`, `Client.SetWebSocketDialer`, `Client.SetWebSocketHTTP2`, `Client.SetWebSocketOptions`, `IsWebSocketRequest`, `UpgradeWebSocket`

### go/mail v1.5.12
- **已发布 / Released v1.5.11**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
Lean and high-performance email client.
- **API**: `Send`, `MustSend`, `Recv`, `MustRecv`, `New`, `MustNew`, `NewWithConfig`, `GetMailbox`, `ParseAddr`, `FormatAddr`

### go/task v1.5.19
- **已发布 / Released v1.5.18**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
Task scheduling and lifecycle management.
- **API**: `Add`, `Scheduler.Start`, `Scheduler.Stop`, `Get`, `List`, `Remove`, `Run`, `WithPolicy`, `WithTimeout`, `NewScheduler`, `WithLogger`, `Logger`, `State`, `Snapshot`, `Disable`, `Enable`, `Config.FailureRetryDelay`, `Snapshot.RetryAt`
- **Library**: `github.com/api-go/task/queue`: `Add`, `Fetch`, `FetchDecoded`, `Finish`, `AddAfter`, `Retry`, `Fail`, `Stats`, `PeekFailed`

### go/redis v1.5.27
- **v1.5.26**: Redis 6.0+ ACL authentication accepts usernames in connection URLs or `Config.Username`. Encrypted passwords and password-only authentication are supported.
- **已发布 / Released v1.5.25**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **v1.5.22**: Redis.StartAsync provides nonblocking subscription recovery; Stop cancels reconnect waits; reset callbacks run outside locks after acknowledgement; PUBLISH reports zero-subscriber success.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
Redis client with Pub/Sub.
- **API**: `GetRedis`, `NewRedis`, `Do`, `Subscribe`, `PUBLISH`, `NewIDMaker`, `SetConfig`, `SetConfigIfAbsent`, `ZRangeByScore`
- **ID restart handling**: named pool replacement discards cached reservations before allocation; retaining business data requires retained Redis counters.

### go/starter v1.5.19
- Windows process and signal support.
- **已发布 / Released v1.5.17**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **Built-in commands**: `log` (default -tail 100 -f) and `logv`; dispatched before lifecycle startup, custom AddCommand can override.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
Service lifecycle and background management.
- **API**: `Register`, `Start`, `Wait`, `SetAppInfo`, `SetUsage`, `AddCommand`, `AddRemoteCommand`, `OnStarting`, `OnStarted`, `OnStopping`, `OnStopped`

### go/api v1.5.25
- **已发布 / Released v1.5.24**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
Released patch: dynamic Action configuration stays out of provider payloads; inherited explicit payload defaults and caller fields remain intact.
**WebSocket**: managed WebSocket uses HTTP OpenContext and closes handshake responses.
Third-party API orchestration engine.
- Explicit CallOptions.Mode=mock uses declared test fixtures without networking; MockInputError identifies rejected test inputs; simulated results never imply delivery.
- **API**: `Call`, `CallBy`, `Load`, `RegisterAction`, `RemoveAction`, `RegisterSigner`, `RegisterJSSigner`, `GetSigner`, `RemoveSigner`, `RegisterFilter`, `RegisterJSFilter`, `RemoveFilter`, `ParseActionYAML`, `PatchActionTokens`, `ConvertActionJSONToYAML`, `ModelConfigured`, `Action`, `CallOptions`, `MockInputError`, `Result`

### go/db v1.5.28
- **已发布 / Released v1.5.27**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
Convention-over-configuration ORM with shadow-delete, auto-versioning, and FTS.
- **API**: `GetDB`, `Sync`, `To`, `ToSlice`, `Insert`, `Replace`, `Update`, `Delete`, `Query`, `Exec`, `Begin`, `SetConfig`
- **SQLite FTS**: integer rowid links support string primary keys; single-table schema and fulltext migration commit or roll back together.
- **JSON result decoding**: declared JSON/JSONB string or byte objects/arrays decode into `any` destinations; explicit byte destinations, ordinary BLOB, invalid JSON and NULL retain their values. Public API is unchanged.
- Fixed CHAR/BPCHAR string results remove right storage padding; leading whitespace and VARCHAR/TEXT trailing spaces remain unchanged.
- PostgreSQL schema reconciliation: reconcile generated ordinary/unique indexes atomically, including hashed long names; preserve constraint-backed and externally named indexes. No public API change.

### go/discover v1.5.32

`ParseTarget`, `GetAppNodes` and callers resolve `app:port` using the base grant. `StartWithServices` publishes endpoint capabilities and optional authenticated streams under the registration lease. An empty key selects a protected default while retaining the deployment address. `PrimaryAddr` preserves instance identity. `PrivateIP` selects a private address. Use `NewStreamServer`, `Authorize` and `NodeInfo.OpenStream` for protected TCP.

- StartWithPorts and NodeInfo.Endpoint expose named ports per instance. UpdateCalls applies grants and revocations at runtime.

- `CallLog.Canceled` marks errors matching `context.Canceled` via `errors.Is`. Cancellations retain the trace ID and error at INFO. HTTP failures and timeouts remain at WARNING. Uses Log v1.5.24.

- **Released v1.5.28** Shared HTTP clients no longer store or replay upstream cookies. Pass Cookie explicitly for session continuity. Responses retain all Set-Cookie headers.

- **Released v1.5.27**: Go applies caller credentials before startup returns, attempts a batched Redis node snapshot, and shares bounded lookups for targets with no local nodes. Callers should wait for Start to return.
- **Released v1.5.26**: Unified request IDs and call logs. `SetRequestIDMaker` reuses the framework ID generator.
- **Released v1.5.25**: removed the fixed Discover health route across the SDKs. Applications can explicitly mount the health handler on their chosen route. Redis dependency updated to v1.5.26.
- **已发布 / Released v1.5.24**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **v1.5.21**：Go 及 Python/Node.js/Java/Ruby/常驻 PHP 异步启动恢复任务；Start 表示任务启动，IsRegistered/isRegistered 单独表示注册状态；周期快照补偿通知丢失，默认服务端健康未注册时 503。调用失败只影响本地评分，不删除全局注册。使用显式本地 Redis replace，已发布并升级下游。
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
- **External context**: `PrepareExternalRequest` explicitly prepares native ingress with HTTP policy. Normalized browser context is relayed separately from RPC destinations, credentials and TLS; raw legacy context is not trusted evidence. No default Origin relay.
- **WebSocket**: Caller.Open/OpenContext returns connection, response, node and error; Caller.WebSocketClient injects TLS/dialer settings. Business handshake rejections do not retry or evict nodes; transient failures retain failover. Redis subscription/reset lock inversion removed.
- **SDK**: native Go, Java, Python, Node.js/TypeScript, resident PHP/FPM and Ruby sources released with the tag; no package-registry uploads. Unified headers/X-App-* relay, consecutive failure reset.

- **Lifecycle**: per-run heartbeat stop/done channels, serialized Start/Stop, captured registration context, repeatable multi-waiter Wait.
Service discovery and load balancing.
- **API**: `Init`, `Start`, `Stop`, `Wait`, `EasyStart`, `NewCaller`, `Get`, `Post`, `Put`, `Delete`, `Head`, `Caller.Open`, `Caller.OpenContext`, `Caller.WebSocketClient`, `AddExternalApp`, `GetAppNodes`, `SetNode`, `SetLoadBalancer`, `SetRoute`, `SetHTTPClient`, `Caller.DoRequest`, `HealthHandler`, `SetHealthHandler`, `Middleware`, `PrepareRequest`, `NodeInfo.State`

### go/service v1.5.69

Explicit proxies can call `WebServer.SetProxyRequestGate` before startup to retain HTTP destinations over TLS HTTP/2. CONNECT preserves its authority and ordinary HTTPS requests keep their origin paths. `service.RelayWriter` records the final status without sampling proxy bodies. Managed reverse proxies accept `app:port`. `HostPolicy.CompileProxyMatch` compiles optional `ProxyRule.Match` predicates once. A predicate runs after path matching. False tries the next rule and an error returns 403.

`WebServer.SetTransportHandler` and `TransportBindings` manage TCP/UDP listeners. `TCPMux.Serve` accepts registered protocols only. Optional `TCPMux.Wrap` and `WebServer.SetTCPMux` dispatch client-first TCP protocols on a shared listener with bounded pending and active connections.

- Uses log and the separate log/collector module at v1.5.27. Existing collection settings remain valid.

- ListenTCP supports macOS socket activation. UpdateCalls and UpdateAccessTokenCallers replace live authorization snapshots.

- **Released v1.5.65** HTTP proxies targeting a service name forward only the current request’s cookies and preserve separate Set-Cookie response headers.

- SessionMode and DeviceMode default to off. URL rules opt in via ProxyRule.DiscoverHeaders. Named services retain automatic metadata relay.

- **Released v1.5.63** ClientIP.Mode accepts secure. An empty allowlist uses the socket peer. Only listed peers may supply client IP headers. The default retains Request-ID relay. Trusted HTTP peers use X-Real-IP first and fall back to X-Forwarded-For.

- **Released v1.5.63** Call WebServer.EnableProxyProtocol(client, external) before Start to accept optional PROXY Protocol v1/v2 on HTTP and TLS listeners. Parsing is off by default. Only matching peers in trusted or secure mode can supply a PROXY address. Empty policies consume the preamble and retain internal X-Real-IP relay with Request-ID, without an allowlist. The caller controls both ingress policies across service reloads.

- **Released v1.5.62**: Uses Discover v1.5.27, Starter v1.5.18 and Shell v1.5.10.
- **Released v1.5.61**: Optional archive collection via `LOG_COLLECTOR_URL` and `LOG_COLLECTOR_TOKEN`. Shares the request ID generator with Discover.
- **v1.5.59**: Downstream call tokens and AccessTokens keys accept confAES ciphertext and fall back to the original value if decryption fails.
- **Released v1.5.58**: removed the automatic Discover health route and its per-server switch. Applications register their own health routes. Uses Discover v1.5.25 and Redis v1.5.26.
- **已发布 / Released v1.5.56**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **Logging**: `ServiceConfig.CompactProxyLog` (default false), `ProxyLog`; service.Start/starter.Start expose embedded log/logv. Static and business RequestLog remain enabled.
- **v1.5.22**: asynchronous Discover startup/cleanup integration; registration readiness is separate from worker startup. Development uses explicit Discover/Redis replacements; released and downstream upgraded.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
- **External addressing**: `ServiceConfig.ExternalAddress`, `WebServer.SetExternalAddressPolicy`, `Request.ExternalAddress`; pinned safe MakeUrl, HTTPS redirects and transparent proxy relay. Preparation precedes missing Request-ID generation; incoming internal IDs preserve outer addressing by default. Optional direct/trusted modes are independent of ClientIPPolicy; RPC targets and credentials are unchanged.
- JavaScript uses esbuild whitespace compression without syntax/identifier minification. Parser-selected embedded HTML templates retain JS escape/interpolation boundaries; unsafe entity rewrites skip only the HTML optimization. HTML preserves structural tags, attribute quotes, defaults and comments. Policy-versioned caches exclude former compressor results; HTTP execution and lifecycle tests cover both static sources.
- Static minification cache isolates source scope, path and content, including replaced mounts.
- **Proxy API**: ServiceConfig.WebSocketProxy configures handshake/write/idle timeouts, message limits and compression; WebServer.SetProxyHTTPClient and SetProxyWebSocketDialer configure transports. Discovery handshake responses are preserved; streaming failures never finalize partial messages.
**WebSocket**: Discover WebSocket proxy preserves handshake cookies and rejection responses.
- **WebSocket**: authenticated WebSocket proxy supports negotiated H2 and dedicated H1 fallback connections while ordinary HTTP/2 / H2C calls retain their transport.
- Proxy preserves upstream status before body, Location, multiple Set-Cookie headers and the public Host.
- **Discover integration**: ingress metadata preparation after trusted IP resolution, with unified source headers.

Core microservice framework.
- **Static boundary**: native Static anchors URL suffixes to the registered filesystem root, including encoded traversal paths.
- **Ingress**: `Handler`, `SetRequestGate`, `SetClientIPPolicy`, `RelayClientIP`, `PrepareHostPolicy`, `ReplaceHostPolicies`, `SetCertificateProvider`; request-pinned managed policies and explicit proxy CIDR trust. Legacy internal relay remains the default.
- **API**: `Start`, `AsyncStart`, `Host`, `Register`, `Restful`, `RegisterWebsocket`, `Static`, `Proxy`, `VerifyStruct`, `GetInjectT`

### go/jump v0.0.5

- [jump](https://github.com/api-go/jump/releases/tag/v0.0.4) · SSH bastion with outbound node registration, background temporary tunnels, live session counts, group access, delegated administration, command auditing with grouped exec sessions, optional group-based terminal replay and vi/vim diffs.
- **API**: `api/enroll`, `api/groups`, `api/register-command`, `api/policy`, `api/policy?live=1`, `api/temporary`, `api/operators`, `api/accounts`, `api/password`, `api/me`, `api/keys`, `api/invitations`, `api/activity`, `api/audit`, `api/audit?page=1&category=session&merge=1`, `api/media/{kind}/{id}`, `api/keys/{id}/reveal`

### go/gateway v1.5.49

Layer 4 and both Host proxy modes use `app:port`. Stream rules match configured local listeners and support source IP affinity, explicit dual-stack wildcard access and per-instance SOCKS5 UDP. `Manager.ChangeLayer4` accepts a `draftKey` to change protocol and port on publication. Rollback restores the former binding. Both Host editors start with a path under Request target and no source filter. Legacy split destinations remain valid. Host ACL and quotas support both directions. HTTP/1.1 and HTTP/2 proxy requests share the same HTTPS listener. Selected upstream services handle proxy credentials.

- Uses Service v1.5.68 with log and log/collector at v1.5.27.

- Local foreground processes can inherit a listener on fd 3. Signal readiness with byte 1 on fd 4 and wait for byte 1 on fd 5 before accepting. A restart without a retained listener can interrupt traffic. Origin connections to an active gateway listener are blocked and logged.


- Host and forward proxy ACLs use the first matching rule, then a fallback action. NewACLWithDefault sets the fallback. Startup backs up legacy rules before migration. Supports opt-in HTTP and CONNECT forwarding, remote process supervision, socket activation and live call grants.

- Set the minimum to zero and publish to stop instances before deletion. The admin UI loads cards, nodes, history and editor data on demand and uses Log v1.5.25 for topology snapshots.

- In the service graph and list, select a red count to inspect current probe failures, calls and error logs. The latest failed release has a separate history button with its time, nodes and error. It does not count as a live alert. A failed deployment without probe data does not inherit a shared service’s online count. The `canceled` count leaves call health unchanged.

- **Released v1.5.43** When proxying by application name over HTTP/1.1 or h2c, anonymous requests no longer inherit another user’s cookies. No route changes are required.
- Local H2C peers advertise loopback addresses only with a local loopback registry.

- Local process deployments support ZIP reuse, monitoring and logs. URL rules opt in to internal metadata via discoverHeaders.

- **Released v1.5.40** Deployments support TCP health checks and still default to HTTP GET /healthz. With healthProtocol set to tcp, bare PONG, non-JSON payloads and missing status pass. An explicit JSON status must be ok.

- **Released v1.5.40** Business listeners accept PROXY Protocol v1/v2. Only TCP peers in ClientIP.TrustedProxies can supply a client address. An empty list ignores both the advertised address and client IP headers.

- **Released v1.5.39**: Single-row navigation, independent panes, fixed monitoring headers, shared service checks for log-collector and timestamped alerts.

- **Released v1.5.38**: Preserves artifact file modification times during ZIP assembly and rolling deployments.

- **Released v1.5.37**: Services topology SSE with a five-second HTTP fallback and actionable alert details. Uses Log v1.5.23.

- **Released v1.5.36**: Uses Service v1.5.62 and Discover v1.5.27.
- **Released v1.5.35**: SSH-managed Docker deployments, artifact replication, rolling releases, application logs and call topology.
- **Released v1.5.34**: Local monitoring history keeps recent samples ordered when probes complete in the same millisecond.
- **Released v1.5.33**: Host-scoped monitoring, full Bearer administration, editable key permissions and Host scope, and copying of encrypted keys. Dashboard navigation and Key/certificate dialogs restore from the URL hash.
- **Released v1.5.32**: on first save, the admin editor probes `/healthz` for new Hosts using default proxy monitoring. It adopts `/` only after every target returns 404 and the root probe passes everywhere.
- **Released v1.5.31**: `Config.HealthHostID` enables the local `GET /healthz` on the selected published Host, behind its existing ACL and rate limits. Other Hosts keep their upstream routes. Gateway returns 404 on `/_discover/health`.
- **Released v1.5.30**: new Hosts in the admin UI default to `GET /healthz` with HTTP 200. Manual testing offers an explicit root fallback on HTTP 404; scheduled checks use the published path. Monitor task failures log the cause and Host when available.
- **已发布 / Released v1.5.29**: safe v1.5.6 / crypto v1.5.11 dependency alignment; published dependencies, no local replacements.
- **Host trash**: Delete moves complete records into shared persistent trash; restore reactivates the original publication while preserving drafts, with conflict checks and monotonic revisions. Purge only accepts trashed records. Redacted listings, encrypted credentials, CAS convergence, restart/recovery, scoped APIs and explicit confirmations.
- **AES-GCM compatibility**: Released dependencies select crypto v1.5.9; shared symmetric decryption accepts embedded random IVs and legacy configured IVs. Existing public APIs remain unchanged.
- **External addressing**: independent `Config.ExternalAddress` / `Config.AdminExternalAddress`; HTTPS reverse-proxy login, Secure Cookie and management writes use one HTTP snapshot. Business ingress defaults to direct and overwrites client metadata even with a supplied ID. AdminHandler defaults to controlled internal relay, so HTTPS self-proxy works without source configuration. Optional policies enhance each independent listener.
- **Authentication patch**: permanent API keys survive zero-instant and legacy zero-time serialization across UTC, Shanghai and New York; finite expiry and Host permissions remain enforced.
- **Affinity and clustering**: Host.AffinityRules supports off/auto/hash/manual, path/method rules and primary/backup chains. Local auto maps, bounded journal, encrypted paginated snapshots and checkpoints; no request-path Redis access. Shared4096-shard tables allocate low-load-first once topology/reports agree, without timed migration quotas. Internal revisions fence stale synchronization; later H2 requests use the current table while existing WS/SSE retain their upstream. Configuration/key recovery and Service.Register reuse.
High-performance, event-driven dynamic API gateway.
- **Management**: default-enabled native Host UI, drafts/publication/rollback, node/Redis quotas, strict ingress trust, encrypted certificate library and adaptive per-domain HTTPS. Hosts and monitoring share creation order. Sole-administrator Cookie/CSRF sessions are encrypted and survive restarts for eight hours.
- **Program access**: named, scoped, expiring and revocable API Keys. Read keys can query authorized Host monitoring data. Wildcard admin keys can use the full management API, including scripts, alert bindings and key management. Authoritative credentials are checked on each request.
- **Tests and discovery**: immediate configuration validation without upstream requests; separate bounded GET tests. Read-only native registry lists all services and addresses with actual Gateway caller protocols. Gateway runs as a discovery client and removes its own registration.
- **Monitoring and alert update**: latest-result period colors, successful/total after failure, up to five actual dots with missing results blank. Channels centrally select Hosts (all by default) and failure thresholds (default3), consuming the same monitor samples; policy edits preserve streaks. Quiet hours and reminders control delivery only.
- **Monitoring**: published proxy Hosts start automatically, all domains by default, every 60 seconds; HTTP 2xx/3xx accepted unless configured otherwise. Matrix periods contain counts, average latency, failures and one bounded representative response, preferring the latest failure. Old missing details are explicit. One Hash per Host retains at most 30 daily fields, 24 hourly fields and 10 recent alert-state slots. Dated application logs default to 30 days.
- **Alerts**: encrypted DingTalk/WeCom/Feishu channels, native signatures through API, failure thresholds, repeat reminders, quiet hours and standalone HTTP low-code with a DingTalk example. Real OA delivery remains environment-specific; signing/receipts use local receiver tests.
- **Notifications and WebSocket**: Redis subscriptions follow application lifecycle; normal requests retain HTTP/2/H2C; WebSocket supports negotiated H2 and H1 fallback with preserved handshake responses.
- **Dependencies**: released Service v1.5.62, Discover v1.5.27, HTTP v1.5.19, API v1.5.24 and JS v1.5.20. No local replacements.
- **Library**: `github.com/api-go/gateway/core`; existing certificate, quota, password and configuration APIs remain supported; CLI stays at module root. Full API reference: [中文](https://github.com/api-go/gateway/blob/main/README.md), [English](https://github.com/api-go/gateway/blob/main/README.en.md).
- **API**: `NewGatewayApp`, `GatewayApp.Start`, `GatewayApp.Stop`, `GatewayApp.Reload`, `GatewayApp.Status`, `NewManager`, `Manager.AdminHandler`, `Manager.SaveDraft`, `Manager.Publish`, `Manager.Rollback`, `Manager.Delete`, `Manager.Trash`, `Manager.Restore`, `Manager.Purge`, `DeletedHost`, `Manager.CheckHost`, `Manager.TestUpstream`, `Manager.RegistryServices`, `ReadRegistryServices`, `Manager.MonitorStatuses`, `Manager.MonitorHistory`, `Manager.MonitorMatrix`, `Manager.MonitorTick`, `Manager.RunMonitorCheck`, `Manager.SendAlert`, `Manager.SyncAffinity`, `Manager.AffinityStatus`, `AffinityConfig`, `AffinityRule`, `AffinityMapping`, `PruneGatewayLogs`

## RFC 8441 WebSocket — HTTP v1.5.14 / Service v1.5.48 / Gateway v1.5.20

- HTTP adds `Client.SetWebSocketHTTP2`, `Client.SetWebSocketOptions`, `IsWebSocketRequest` and `UpgradeWebSocket`, retaining Gorilla connection APIs; H2/H2C streams remain isolated and connections reusable. Open negotiates WSS automatically; business rejections and certificate errors do not downgrade.
- Service accepts H2 CONNECT in native routes/proxies; upstream WSS prefers H2 and falls back to H1 only for unsupported protocol. Ordinary WS uses H1; no new service configuration.
- Gateway inherits H2 WebSocket through Service, including TLS multi-stream and route-update coverage. Set `GODEBUG=http2xconnect=1` before server startup.
- Released dependency order: HTTP → Service → Gateway. Verify the full chain with `GOWORK=off` and no local replacements.

## Default external address relay / 默认外部地址续传

Released and remote-tag verified: HTTP v1.5.16 / Discover v1.5.19 / Service v1.5.50 / Gateway v1.5.22.

Default addressing restores the existing controlled-service Request-ID relay convention: no incoming ID uses actual TLS/Host before generating an ID; subsequent internal hops preserve the first external address with no extra configuration. Public Gateway business ingress explicitly defaults to direct and overwrites client metadata even with a supplied ID; its independent AdminHandler defaults to internal relay, so HTTPS self-proxy login and Secure Cookie work without configuring sources.

`ExternalAddressPolicy.Mode`: empty/legacy for controlled internal relay, direct for actual connection only, trusted for explicit direct-peer restrictions. Supplying TrustedProxies without Mode retains the released explicit-proxy behavior. Origin stays unchanged and RPC destinations/credentials remain independent. Strict configuration is optional. Development integration used explicit local replace before user acceptance; release validation uses GOWORK=off and released dependencies without replace.

## AES-GCM adaptive decryption rollout — 2026-10-26

All 16 affected modules are released and remote-tag verified. Every downstream graph selects crypto v1.5.9 without replacements. New keys AES-GCM writes carry a random 12-byte IV; shared symmetric readers accept both formats. Existing compiled applications must upgrade dependencies and rebuild before receiving new-format data. Full version and validation matrix: [release verification](TEST.md).

## Web

- [state](https://github.com/api-go/state) — [@api-go/state](https://www.npmjs.com/package/@api-go/state), v1.0.29
- [bootstrap](https://github.com/api-go/bootstrap) — [@api-go/bootstrap](https://www.npmjs.com/package/@api-go/bootstrap), v1.0.16
- [ui](https://github.com/api-go/ui) — [@api-go/ui](https://www.npmjs.com/package/@api-go/ui), v1.0.12

## Released compressed-log integration — 2026-11-12

Log v1.5.19 / Starter v1.5.16 / Discover v1.5.23 / Service v1.5.54 / Gateway v1.5.28 are released with verified GitHub tags. Updated consumers use published dependencies without development replacements; full tests and benchmarks passed with GOWORK=off.

Logs default to independently compressed blocks and a per-file .dict. Retain, transfer and delete each pair together; generic zcat does not restore records. Read through logv or embedded log/logv commands. `./server log` defaults to -tail 100 -f; explicit -tail/-head/-cat selects the range before decoding. Pipe decoded output into grep/awk. -json restores object JSONL; -raw restores array JSONL. NoCompress opts into plaintext; legacy plaintext remains readable.

Use service.Start() or starter.Start() for command dispatch; AsyncStart alone does not dispatch. Put business initialization in lifecycle Start hooks. Business services retain RequestLog, Discover retains outbound CallLog, and Gateway uses compact ProxyLog for proxies while preserving static RequestLog. Failures include bounded sanitized details; use the injected logger to preserve TraceID.

Integration examples: [Service README](https://github.com/api-go/service/blob/v1.5.54/README.en.md). Verification: [TEST.md](../TEST.md).


## 2026-11-13 日志更新

Log v1.5.20、Service v1.5.55：默认彩色可视化，-json 无 ANSI；`./server log -tail -f -json` 默认最近 100 条并跟随。压缩仅用于文件写入，控制台和其他写入器不压缩。
