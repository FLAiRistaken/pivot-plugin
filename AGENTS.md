# pivot-plugin: agent guide

`PivotAnalytics`, a Bukkit/Spigot/Paper plugin (Java 8, Maven, OkHttp + Gson) that batches player, performance and profiling events and POSTs them to the Pivot backend `/v1/ingest`. **Progress here means:** a jar that loads on a real server and sends valid batches.

Read `CHECKPOINT.md` first. Other docs only when a task cites them.
**Lane:** fast for the work (commit, test the touched code, move on; no per-task issue or PR). **Production lane only on the release:** a tagged jar reaches real servers, so `develop` to `main` and the tag get a full `mvn verify` and a review of the diff against the invariants below. Everything else has no users yet.

## Never (refuse the task rather than cross one)

- Never log the API key. Pass every logged response or error body through `ApiClient.redactSensitiveInfo(text, key)`; log only a masked key at startup. No `printStackTrace` or raw `getMessage` that can contain the key.
- Never store or send a player IP. Use `PlayerLoginEvent.getHostname()` then `HostnameDetector.detectHostname`. Never call `player.getAddress()` or `event.getRealAddress()`.
- `SLOW_COMMAND` sends the command NAME only (`CommandProfiler` cuts at the first space; arguments can hold passwords such as `/login`).
- HTTPS only: `ApiClient.buildRequest` drops events for a non-`https://` endpoint. Keep it.
- TLS: default `OkHttpClient` trust store. Never add a custom `TrustManager`, `HostnameVerifier` or `sslSocketFactory`.
- Chunk profiling is whole-chain, never per plugin: report the lowest-to-MONITOR time plus the list of plugins with a chunk listener. Never divide or attribute it to one plugin (Bukkit gives no per-listener timing). Pair starts and ends by event instance; the MONITOR handler takes its start before checking `enabled`.
- No push to `main` or `develop` by an agent. Never skip, delete or loosen a test to get green. Never report a build or test result not seen in tool output after your last edit.

## Invariants

- Java 8 bytecode (MC 1.8.8+). `plugin.yml` `api-version: '1.20'` (open issue #136: it may block 1.13 to 1.19). Keep `plugin.yml` minimal: only `pivot.admin` (default `op`).
- Auth header is `X-API-Key: <pvt_ key>` from `config.yml` `api.key`, not `Authorization: Bearer`.
- `onDisable` runs on the main thread: SERVER_STOP and the final flush share `PivotPlugin.SHUTDOWN_BUDGET_MS` (3s) via `ApiClient.sendToAPISync(json, timeoutMs)`, then `EventCollector.shutdown()`. No other blocking network call there.
- Each batch carries a `batch_id` (UUID per flush, reused on every retry), generated in `EventCollector`, not `ApiClient`, so the backend can drop a replay.
- `PivotPlugin.DEFAULT_BATCH_INTERVAL_SECONDS` (30) must equal `config.yml` (`ConfigDefaultsTest` checks). Honor `privacy.anonymize-players` (SHA-256).
- `PlayerLoginEvent` handlers use `EventPriority.MONITOR, ignoreCancelled = true`.
- Payloads must match the backend contract: `pivot-docs/current/EVENT_SCHEMAS.md` and `API_CONTRACT.md` (`~/projects/pivot/pivot-docs`). The backend caps `player_name<=16`, `hostname<=255`, `command<=64`, but uphold the invariants regardless of it.

## Commands

```
mvn -q test       # per change; full output only to diagnose (JUnit + Mockito; mock OkHttpClient via the package-private EventCollector/ApiClient constructors)
mvn -q package    # shaded jar in target/; dependency-reduced-pom.xml is generated, do not edit
mvn -B -ntp verify   # what CI runs (Java 8), on pull requests and pushes to develop and main
```

Release: merge `develop` to `main`, tag `vX.Y.Z`, publish a GitHub Release from the tag. `.github/workflows/release-tag.yml` runs on the published release, sets the pom version from the tag, builds with `-DskipTests` and uploads `PivotAnalytics.jar` and `PivotAnalytics-X.Y.Z.jar`. Joe does the merge and the publish.

Layout: `src/main/java/gg/pivot/` (`PivotPlugin`, `EventCollector`, `ApiClient`, `EventListener`, `CommandProfiler`, `ChunkProfiler`, `TickProfiler`, `TPSUtil`, `util/HostnameDetector`); `src/main/resources/` (`config.yml`, `plugin.yml`).
