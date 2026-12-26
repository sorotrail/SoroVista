# Configuration

All configuration is via environment variables. With Docker Compose, set them in `.env`.

| Variable | Default | Description |
|---|---|---|
| `SOURCE_MODE` | `rpc` | `rpc` for standalone mode, `sorotrail` for upstream mode. |
| `NETWORK` | `testnet` | Which Stellar network the RPC endpoint belongs to: `testnet` \| `mainnet` \| `futurenet` \| `custom`. Verified against the node at startup. Standalone mode only. |
| `RPC_URL` | per `NETWORK` | Stellar RPC endpoint; overrides the network preset. Required and used only when `SOURCE_MODE=rpc`. |
| `NETWORK_PASSPHRASE` | per `NETWORK` | Overrides the preset network passphrase. Required with `NETWORK=custom` (private standalone networks). |
| `SOROTRAIL_URL` | — | Base URL of a SoroTrail instance's API. Required and used only when `SOURCE_MODE=sorotrail`. |
| `DATABASE_URL` | — | Postgres connection string. Required only in standalone mode. |
| `POLL_INTERVAL` | `5s` | How often standalone mode polls the RPC for new events. |
| `WATCHED_CONTRACTS` | (empty) | Comma-separated `C...` addresses to restrict standalone ingestion to. Empty = index everything. |
| `START_LEDGER` | unset | Force a cold start from this ledger. Leave unset to reach back `RETENTION_LEDGERS` from the tip. |
| `RETENTION_LEDGERS` | `17280` | Cold-start reach-back **only**, in ledgers (~24h). This does not prune stored events. |
| `EVENT_RETENTION` | unset (keep forever) | **Delete** stored events older than this duration, measured against `ledger_closed_at`. Examples: `720h` (30 days), `2160h` (90 days). Unset keeps everything. Standalone mode only. |
| `HTTP_ADDR` | `:8080` | Listen address for the UI and API. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error`. |
| `CORS_ALLOWED_ORIGINS` | (empty) | Comma-separated browser Origins allowed to call the API cross-origin. Empty (the default) disables CORS; same-origin pages, including SoroVista's own UI, never need it. See [Deployment](../operations/deployment.md) for production guidance. |
| `RATE_LIMIT_RPS` | unset (off) | Sustained requests/second per client for `/api`. |
| `RATE_LIMIT_BURST` | unset (off) | Burst allowance per client for `/api`. |
| `RATE_LIMIT_TRUSTED_PROXY` | `false` | Trust `X-Forwarded-For` for per-client API rate-limit keys. |
| `OTEL_ENABLED` | `false` | Enables OpenTelemetry tracing. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` | OTLP/HTTP collector endpoint used when tracing is enabled. |
| `OTEL_SAMPLE_RATE` | `0.1` | Fraction of traces to sample, from `0` to `1`. |
| `OTEL_SERVICE_NAME` | `sorovista` | Service name reported with exported traces. |

SoroVista validates configuration at startup: if `SOURCE_MODE=rpc` but `DATABASE_URL` is missing, or `SOURCE_MODE=sorotrail` but `SOROTRAIL_URL` is missing, it fails fast with a clear message rather than starting in a broken state.

## API rate limiting

`RATE_LIMIT_RPS` sets the sustained requests/second allowed per client for `/api`, and `RATE_LIMIT_BURST` sets the maximum instantaneous burst allowance. Set both variables together; setting only one is a configuration error. Leaving both unset disables rate limiting (the default).

Rejected requests receive `429 Too Many Requests` with a `Retry-After` response header.

## Tracing

- `OTEL_ENABLED=false` disables tracing; set it to `true` to export spans.
- `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318` sets the OTLP/HTTP collector endpoint.
- `OTEL_SAMPLE_RATE=0.1` sets the trace sampling fraction from `0` (none) to `1` (all).
- `OTEL_SERVICE_NAME=sorovista` names this service in exported traces.

See [Tracing](../operations/deployment.md#tracing) for collector setup and operational details.

## Trusted proxies for API rate limiting

`RATE_LIMIT_TRUSTED_PROXY=false` by default. When enabled, the limiter uses the first entry of `X-Forwarded-For` as the client key instead of the connection address. Enable it only behind a load balancer or reverse proxy that overwrites this header for every request. If clients can reach SoroVista directly while this setting is enabled, they can spoof `X-Forwarded-For` and evade the per-client limit.

### `RETENTION_LEDGERS` vs `EVENT_RETENTION`

These names are similar but do opposite things, so keep them straight:

- **`RETENTION_LEDGERS` is not a retention policy.** It only decides how far behind the chain tip a fresh ingester starts reading when `START_LEDGER` is unset. Once ingested, an event is kept forever unless `EVENT_RETENTION` is set.
- **`EVENT_RETENTION` is the retention policy.** It is a duration. A background sweeper in standalone mode deletes events whose on-chain `ledger_closed_at` is older than the horizon, in bounded batches. `ingest_state` is never touched, so restarting does not send the ingester back to the cold-start horizon.

An invalid or non-positive `EVENT_RETENTION` fails at startup. Deleting events is irreversible: set this only if you deliberately want bounded storage, and prefer upstream mode if you need durable long history.

## Choosing a mode

See [Operating modes](../concepts/operating-modes.md) for the full comparison. Short version: standalone is simplest to start with and needs nothing else running; upstream gives you SoroTrail's deeper history and avoids running two separate ingestion loops if you already run SoroTrail.

**Example:** set the mode in your `.env`:

```bash
# Standalone mode (polls Stellar RPC and stores events in Postgres)
SOURCE_MODE=rpc
DATABASE_URL=postgres://sorovista:sorovista@localhost:5432/sorovista?sslmode=disable

# Or upstream mode (reads from an existing SoroTrail instance)
# SOURCE_MODE=sorotrail
# SOROTRAIL_URL=http://localhost:8080
```

## Choosing an RPC endpoint (standalone mode)

- **Testnet**: the public endpoint works out of the box, rate-limited to roughly 10 requests/second — fine for exploration.
- **Mainnet**: use a dedicated RPC provider URL for reliability.

**Example:** configure an RPC endpoint:

```bash
# Testnet (public endpoint, default)
RPC_URL=https://soroban-testnet.stellar.org

# Mainnet (dedicated provider endpoint recommended)
RPC_URL=https://soroban-mainnet.stellar.org
```
