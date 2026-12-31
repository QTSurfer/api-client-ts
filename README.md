# @qtsurfer/api-client

<p align="center">
  <a href="https://github.com/QTSurfer/api-client-ts/actions/workflows/ci.yml"><img src="https://github.com/QTSurfer/api-client-ts/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/@qtsurfer/api-client"><img src="https://img.shields.io/npm/v/@qtsurfer/api-client" alt="npm"></a>
  <a href="https://qtsurfer.github.io/api-client-ts/"><img src="https://img.shields.io/badge/docs-typedoc-blue" alt="TypeDoc"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License"></a>
</p>

Auto-generated TypeScript API client for the [QTSurfer API](https://github.com/QTSurfer/qtsurfer-api), produced from the OpenAPI 3.1 spec with [`@hey-api/openapi-ts`](https://heyapi.dev/).

This package is intentionally thin: one function per operation, 1:1 with the spec. For workflow orchestration (polling, retries, domain objects, unified errors), use [`@qtsurfer/sdk`](https://github.com/QTSurfer/sdk-ts).

- Tree-shakeable standalone functions.
- Full type safety for requests, responses, and error shapes.
- Native `fetch` based client via `@hey-api/client-fetch`.
- Works in Node.js `>=20`, modern browsers, Deno, and Bun.

## Installation

```bash
pnpm add @qtsurfer/api-client
# or
npm install @qtsurfer/api-client
```

## Quick start

```ts
import { client, listExchanges, prepareBacktest } from '@qtsurfer/api-client';

client.setConfig({
  baseUrl: 'https://api.qtsurfer.net/v1', // Staging beta server
  headers: {
    Authorization: `Bearer ${process.env.QTSURFER_TOKEN}`,
  },
});

const { data: exchanges, error } = await listExchanges();
if (error) throw error;

console.log(exchanges);
```

Requests whose first hostname label is `api` automatically retry once after `fetch` fails before
receiving an HTTP response: `api.qtsurfer.net` retries at `api2.qtsurfer.net`, and
`api.qtsurfer.com` retries at `api2.qtsurfer.com`. HTTP status responses are returned as-is, and
the next request starts at the primary hostname again. The same transport wrapper supports signed
URLs whose first hostname label is `storage`, retrying at `storage2` while preserving the domain
suffix, path, and query.
If you supply a custom `fetch` implementation, wrap it with `withNetworkFailoverFetch`:

```ts
import { client, withNetworkFailoverFetch } from '@qtsurfer/api-client';

client.setConfig({ fetch: withNetworkFailoverFetch(customFetch) });
```

### API key → JWT

Every endpoint above expects a short-lived JWT in `Authorization: Bearer …`.
Exchange a long-lived API key for one via `authenticate`:

```ts
import { authenticate } from '@qtsurfer/api-client';

const { data, error } = await authenticate({
  baseUrl: 'https://api.qtsurfer.net/v1', // Staging beta server
  headers: { 'X-API-Key': process.env.QTSURFER_APIKEY! },
});
if (error) throw error;

const { access_token: jwt } = data;  // feed to client.setConfig() for the rest
console.log(data.scopes); // e.g. { exchanges: ['read'], backtests: ['read', 'execute'] }
```

An invalid, missing, unknown, revoked, or expired key returns `401` with `error: 'invalid_credentials'`. If the key
has an expiry, `data.key_exp` reports it in seconds since epoch; the same expiry appears as
`apiKeyExpiresAt` on `getAccount()`. A key that never expires has no `key_exp`. This is the key's
expiry, not the JWT's `expires_in`, so a token issued just before key expiry remains valid for its
own remaining lifetime. Rotate the API key before `key_exp`. Where a deployment requires scopes, a key
with none returns `403` with `AuthTokenError.code === 'apikey_without_scopes'`, and no token is
minted. Create a key with at least one resource/action scope in the web app; retrying the same
scope-less key does not fix the rejection. Read the code from `error` and the status from `response`.

For production use, prefer the [`@qtsurfer/sdk`](https://github.com/QTSurfer/sdk-ts)
`authenticate(apikey)` helper — it returns a session that refreshes the JWT
transparently, reads `QTSURFER_APIKEY` from the environment, and supports
pluggable token stores so callers don't reinvent that plumbing.

## API surface

All operations are exported as standalone functions; every operation accepts an `Options` object and returns `{ data, error, response }`.

The table is exhaustive: `src/generated/` is produced from the OpenAPI spec, so **all 97 operations**
the spec declares are exported. The rows below describe **spec version 0.128.108**, which is versioned
independently of this package.

| Function | Method | Path | Purpose |
| -------- | ------ | ---- | ------- |
| `authenticate` | POST | `/auth/token` | Exchange an API key for a short-lived JWT; an expiring key's `key_exp` is included |
| `getAccount` | GET | `/account` | Read the authenticated account tier and limits, including the full-grid sweep limit and `apiKeyExpiresAt` |
| `listPlans` | GET | `/plans` | Read the available plans and their limits without credentials |
| `getAccountUsage` | GET | `/account/usage` | Read current resource and storage use |
| `listExchanges` | GET | `/exchanges` | List the available exchanges |
| `listExchangeListings` | GET | `/listings/{exchangeId}` | Read what happened to an exchange's instruments (listings and delistings) |
| `listInstruments` | GET | `/exchange/{exchangeId}/instruments` | List CEX instruments or DEX pools in the default segment |
| `listSegmentInstruments` | GET | `/exchange/{exchangeId}/{segment}/instruments` | List CEX instruments or DEX pools in a discovered segment |
| `downloadTickers` | GET | `/exchange/{exchangeId}/tickers/{base}/{quote}` | Download one hour of tickers as a Lastra segment |
| `downloadKlines` | GET | `/exchange/{exchangeId}/klines/{base}/{quote}` | Download one hour of klines as a Lastra segment |
| `listStrategies` | GET | `/strategies` | List your registered strategies, optionally including deleted strategies and their deletion times |
| `compileStrategy` | POST | `/strategy` | Compile and register a strategy |
| `validateStrategy` | POST | `/strategy/{strategyId}/validate` | Check that a registered strategy can actually run |
| `getStrategy` | GET | `/strategy/{strategyId}` | Get a strategy by id, including its validation state |
| `deleteStrategy` | DELETE | `/strategy/{strategyId}` | Release a registered strategy |
| `getStrategyCode` | GET | `/strategy/{strategyId}/code` | Get a registered strategy's source, if you still have one to read |
| `prepareBacktest` | POST | `/backtest/{exchangeId}/{type}/prepare` | Prepare backtest data at an allowed cadence; the `202` includes the effective cadence and a plan refusal is typed `402` |
| `getPrepareStatus` | GET | `/backtest/{exchangeId}/{type}/prepare/{jobId}` | Get the status of a prepare job |
| `executeSweep` | POST | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}` | Execute a parameter sweep over prepared data with optional late attach at one or more offsets and notice data (`attachContext`). HTTP `409` can require re-registering a strategy compiled for an older platform version |
| `validateSweep` | POST | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}/validate` | Check a prepared sweep and its offsets without starting it |
| `getSweepResult` | GET | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}/{sweepId}` | Get sweep progress and results, optionally at a single offset |
| `cancelSweep` | DELETE | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}/{sweepId}` | Cancel a running parameter sweep |
| `getSweepSensitivity` | GET | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}/{sweepId}/sensitivity` | Get sweep sensitivity surfaces across offsets or at a single offset |
| `getSweepRunEquityCurve` | GET | `/backtest/{exchangeId}/{type}/executeSweep/{requestId}/{sweepId}/runs/{runIx}/equityCurve` | Get one sweep trial's equity curve |
| `executeSweepGroup` | POST | `/backtest/user/{type}/executeSweepGroup` | Sweep a strategy over several of your datasets at once |
| `validateSweepGroup` | POST | `/backtest/user/{type}/executeSweepGroup/validate` | Preview a sweep group and check offsets against each dataset |
| `getSweepGroupResult` | GET | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Get the progress and the cross-dataset leaderboard of a sweep group |
| `cancelSweepGroup` | DELETE | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Cancel a sweep over several datasets |
| `executeBacktest` | POST | `/backtest/{exchangeId}/{type}/execute` | Execute a compiled strategy against a prepared dataset with optional late attach and notice data (`attachContext`). HTTP `409` can require re-registering a strategy compiled for an older platform version |
| `cancelBacktest` | DELETE | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Cancel a running backtest execution |
| `listBacktests` | GET | `/backtests` | Page your backtests, sweeps and sweep groups |
| `getBacktestResult` | GET | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Get the result of a backtest execution job |
| `listDatasets` | GET | `/datasets` | List datasets, optionally filtered by collection or including deleted datasets and their deletion times |
| `createDataset` | POST | `/datasets` | Create a dataset and obtain its first upload session |
| `deleteDataset` | DELETE | `/datasets/{datasetId}` | Soft-delete a dataset |
| `getDataset` | GET | `/datasets/{datasetId}` | Get dataset metadata |
| `openDatasetUpload` | POST | `/datasets/{datasetId}/uploads` | Open an upload session for a later dataset version |
| `finalizeDatasetUpload` | POST | `/datasets/{datasetId}/uploads/{uploadId}/finalize` | Queue ingest after uploading a file |
| `getDatasetUpload` | GET | `/datasets/{datasetId}/uploads/{uploadId}` | Get an upload's ingestion state |
| `importDataset` | POST | `/datasets/imports` | Import CEX market history or DEX pool history at a plan-allowed cadence; the `202` reports its cadence when known and plan refusals are typed `402` |
| `getDatasetImport` | GET | `/datasets/{datasetId}/imports/{importId}` | Get an import's fetch and ingestion state |
| `moveDataset` | PATCH | `/datasets/{datasetId}` | Move a dataset into a collection, or back to the root |
| `createCollection` | POST | `/collections` | Create a collection |
| `listCollections` | GET | `/collections` | List your collections |
| `getCollection` | GET | `/collections/{collectionId}` | Get a collection by id |
| `updateCollection` | PATCH | `/collections/{collectionId}` | Rename a collection or change its description |
| `deleteCollection` | DELETE | `/collections/{collectionId}` | Delete a collection |
| `startLive` | POST | `/strategy/{strategyId}/live` | Start a compiled strategy with one source or no source (the run waits); request a sandbox with `sandbox: true`, set warm-up with `warmFrom`, configure simulated fills with `paper`, or request a plain WebSocket stream URL |
| `getLive` | GET | `/strategy/{strategyId}/live` | Read a strategy's current or most recent live run |
| `stopLive` | DELETE | `/strategy/{strategyId}/live` | Request a strategy's active live run to stop |
| `listLive` | GET | `/live` | Page all live runs owned by the authenticated account |
| `listPublicLive` | GET | `/live/public` | Page publicly visible live runs |
| `getLiveRun` | GET | `/live/{runId}` | Read one owned run by its id, including its latest stats and last-change time. Supports conditional reads with `If-None-Match` |
| `updateLive` | PATCH | `/live/{runId}` | Change a run's visibility, name, or description |
| `updateLiveParams` | PUT | `/live/{runId}/params` | Change parameters while a run stays active |
| `rotateLiveStream` | POST | `/live/{runId}/stream` | Replace a run's stream URL and retire the old one |
| `revokeLiveStream` | DELETE | `/live/{runId}/stream` | Permanently revoke a run's stream URL |
| `sendLiveCommand` | POST | `/live/{runId}/commands` | Send a command to a running strategy without restarting it |
| `attachLiveSource` | POST | `/live/{runId}/attachments` | Attach a market-data source to a waiting or running live run |
| `detachLiveSource` | DELETE | `/live/{runId}/attachments/{attachmentId}` | Detach a source without stopping the live run |
| `getLiveAttachmentSignals` | GET | `/live/{runId}/attachments/{attachmentId}/signals` | Read the recording of an attachment's signals |
| `deleteLiveAttachmentSignals` | DELETE | `/live/{runId}/attachments/{attachmentId}/signals` | Delete the recording of an attachment's signals |
| `getLiveRunSignals` | GET | `/live/{runId}/signals` | Page retained signals in either order and filter by instrument or instrument ID, signal type, and kind |
| `listLiveRunDeliveries` | GET | `/live/{runId}/deliveries` | Page a run's deliveries across its signal subscriptions |
| `listLiveRunInstruments` | GET | `/live/{runId}/instruments` | Page a run's current and past instruments with attachment and paper-trading summaries |
| `listLiveRunTrades` | GET | `/live/{runId}/trades` | Page closed paper trades, newest first |
| `getLiveRunPaper` | GET | `/live/{runId}/paper` | Read simulated accounts, open positions, equity, and KPIs for a paper-trading run |
| `getLiveRunPaperEquity` | GET | `/live/{runId}/paper/equity` | Read a paper account equity or instrument PnL curve with shaping and paging options |
| `getLiveRunPaperSummary` | GET | `/live/{runId}/paper/summary` | Read a paper run's totals per currency, with optional PnL windows. Supports conditional reads with `If-None-Match` |
| `getLiveRunPaperInstruments` | GET | `/live/{runId}/paper/instruments` | List a paper run's instruments, sorted and paged by the server |
| `getLiveRunPaperPnl` | GET | `/live/{runId}/paper/pnl` | Read a paper run's PnL per interval |
| `getLivePaperRunsSummary` | GET | `/live/paper/summary` | Read the totals of all your paper runs, grouped by run, strategy, or instrument |
| `getLivePaperAccounts` | GET | `/live/paper/accounts` | Page the accounts of all your paper runs |
| `getLivePaperCurvesAcrossRuns` | GET | `/live/paper/equity` | Read the curves of your paper runs, added per currency or one per account |
| `mintLiveConnectionToken` | POST | `/live/token` | Mint a short-lived Centrifugo connection token |
| `createSignalChannel` | POST | `/signals/channels` | Create a signal channel |
| `listSignalChannels` | GET | `/signals/channels` | List your signal channels |
| `listPublicSignalChannels` | GET | `/signals/channels/public` | Browse public signal channels |
| `getSignalChannel` | GET | `/signals/channels/{channelId}` | Read a signal channel |
| `updateSignalChannel` | PATCH | `/signals/channels/{channelId}` | Change a signal channel of yours |
| `deleteSignalChannel` | DELETE | `/signals/channels/{channelId}` | Delete a signal channel of yours |
| `publishSignalNotice` | POST | `/signals/channels/{channelId}/notices` | Publish a notice on a channel of yours |
| `listSignalNotices` | GET | `/signals/channels/{channelId}/notices` | List the notices of a channel of yours |
| `createSignalOffer` | POST | `/signals/channels/{channelId}/offers` | Create an offer of a channel of yours |
| `listSignalOffers` | GET | `/signals/channels/{channelId}/offers` | List the offers of a channel of yours |
| `mintSignalCodes` | POST | `/signals/offers/{offerId}/codes` | Mint codes for an offer of yours |
| `listSignalCodes` | GET | `/signals/offers/{offerId}/codes` | List the codes of an offer of yours |
| `revokeSignalCode` | DELETE | `/signals/codes/{codeId}` | Revoke a code of yours |
| `redeemSignalCode` | POST | `/signals/subscriptions` | Redeem a code |
| `listSignalSubscriptions` | GET | `/signals/subscriptions` | List your subscriptions |
| `getSignalSubscription` | GET | `/signals/subscriptions/{subscriptionId}` | Read a subscription of yours |
| `cancelSignalSubscription` | DELETE | `/signals/subscriptions/{subscriptionId}` | Cancel a subscription of yours |
| `renewSignalSubscription` | POST | `/signals/subscriptions/{subscriptionId}/renew` | Renew a subscription of yours with a code |
| `feedSignalSubscriptionRun` | POST | `/signals/subscriptions/{subscriptionId}/runs` | Feed one of your runs from a subscription |
| `stopFeedingSignalSubscriptionRun` | DELETE | `/signals/subscriptions/{subscriptionId}/runs/{runId}` | Stop feeding a run from a subscription |
| `listSignalDeliveries` | GET | `/signals/subscriptions/{subscriptionId}/deliveries` | List what a subscription of yours received |
| `publishSignalNoticeByHook` | POST | `/signals/hook/{hookKey}` | Publish a notice through a channel's webhook address |

For a conditional run read, pass the previous response's `ETag` as
`headers: { 'If-None-Match': etag }` to `getLiveRun()`. With the default
`throwOnError: false`, check `response.status === 304` before using the payload and keep the
previous run data when the response has no body.

All generated types (`Exchange`, `InstrumentDetail`, `BacktestJobResult`, `PrepareJobState`, `ResultMap`, `AuthTokenRejected`, `LiveRunStats`, `LiveRunDetail`, `LiveAttachment`, `LiveAttachmentAccepted`, `AttachLiveSourceRequest`, `LiveRunWithStream`, `LiveStreamUrl`, `LiveStreamRevoked`, `LivePaper`, `LivePaperAccount`, `LivePaperEquityCurve`, `SendLiveCommandRequest`, `LiveCommandResult`, etc.) are re-exported from the root.

CSV and Parquet dataset uploads accept a timestamp column with ISO date or date-time text, or numeric
epoch seconds, milliseconds, or microseconds. A date alone and a date-time without a zone are UTC;
an explicit offset is honored. Ambiguous day-first and month-first dates are not accepted.

### Venue discovery, history, and scopes

`Exchange.venueType` is `cex` or `dex`; `segments` lists its catalogues and `liveSegments` the
segments a live run can consume. Both instrument operations return `InstrumentCatalogueResponse`,
a union of `InstrumentListResponse` and `PoolListResponse`, distinguished by `meta.venueType`.
Pool `id` is its address and `symbol` is the pair. Solana pool addresses are base58 and
case-sensitive. Unknown prices, volumes, fee tiers, and pool creation dates are absent. A DEX
live source uses `type: 'kline'` and one identifier: an EVM pool address or a Solana token mint,
depending on the market. Discover supported live segments with `listExchanges()`.
New requests use `cex`/`dex`; the server still accepts the older `cx`/`dx` spelling.

`DatasetImportRequest` accepts `type: 'cex'` with a `cex` block (`exchange`, `segment: 'spot'`,
`dataType: 'ticker' | 'klines'`), or `type: 'dex'` with its `dex` block. CEX import and kline
preparation support all fifteen cadence labels from `1s` through `1q`.

`AuthTokenResponse.scopes` and `Account.scopes` use `KeyScopes`, a resource-to-actions map such
as `{ exchanges: ['read'], backtests: ['read', 'execute'] }`; a key with none reports `{}`.
A scope is one resource and one action; resources with no actions are omitted. Protected
operations reject a valid token whose key lacks the needed scope with a typed `403`
`InsufficientScopeError` (`code: 'insufficient_scope'`, `required: 'resource:action'`). Update
the key's grants and obtain a fresh token; retrying the same token cannot add a grant. This is
distinct from `POST /auth/token` returning `403 apikey_without_scopes` before issuing a token.

`ResponseError.retryable` says whether resending the same request may succeed; honor
`Retry-After` when present. `JobState.retryable` reports whether a failed execution may succeed
if submitted again.

Execution and live-start routes can return HTTP `409` when the compiled strategy no longer works
with the current platform because a release removed something it calls. Nothing is queued; register
the same source again with `compileStrategy` and submit the new `strategyId`. `startLive` also uses
`409` when a run is already active, so read the error message to distinguish the cases.

```ts
const { data, error, response } = await listDatasets();
if (error) {
  if (response?.status === 403 && error.code === 'insufficient_scope' && 'required' in error) {
    console.error(`Grant ${error.required} to this API key and obtain a fresh token.`);
  } else if ('retryable' in error && error.retryable) {
    console.error('Retry this request only after any Retry-After delay.');
  } else {
    throw error;
  }
} else {
  console.log(data?.datasets);
}
```

Hourly downloads cover the last seven days. Lastra content is `application/vnd.qtsurfer.lastra`
and its `ts` column uses microseconds (`X-Ts-Unit: micros`); Parquet timestamps use milliseconds.
Inspect `response.headers` for `X-Data-Status: provisional` and `X-Data-Through`: provisional
bytes may grow and must be fetched again to obtain the stored hour. Some deployments instead
answer recent hours with `404` `NOT_YET_AVAILABLE` and `Retry-After`. `ResponseError.reason`
distinguishes that case from `NO_DATA`, `OUTSIDE_WINDOW` (`400`, with `next` describing a dataset
import), and `TEMPORARILY_UNAVAILABLE` (`503`, with `Retry-After`). Treat unknown reasons like an
absent reason, and add caller-specific fields such as a dataset name to a suggested `ErrorNextCall`.

`sendLiveCommand` sends a command to every execution behind an owned live run. The strategy must
implement the engine's `CommandRequestHandler`; `202` means the command was accepted, not that the
strategy has completed handling it:

```ts
import { sendLiveCommand } from '@qtsurfer/api-client';

const { data, error } = await sendLiveCommand({
  path: { runId },
  body: { command: 'flatten', properties: { instrument: 'BTC/USDT' } },
});
if (error) throw error;
console.log(data.commandId, data.effectiveAtMs);
```

## Configuring the client

The default client points to the staging server. Override via `setConfig` or by passing options inline:

```ts
import { client, listExchanges } from '@qtsurfer/api-client';

// Global
client.setConfig({
  baseUrl: 'https://api.qtsurfer.net/v1', // Staging beta server
});

// Per-call
await listExchanges({
  baseUrl: 'https://api.qtsurfer.net/v1', // Staging beta server
  headers: { 'X-Request-Id': '...' },
});
```

To build your own isolated client (e.g. per-tenant), use `createClient` from `@hey-api/client-fetch`.

## Error handling

Each function returns a discriminated union. Narrow via `error` before using `data`:

```ts
const { data, error } = await prepareBacktest({
  body: {
    /* PrepareRequest */
  },
});

if (error) {
  console.error(error.code, error.message);
  return;
}

console.log(data.jobId);
```

## Regenerating the client

The `src/generated/` directory is a committed artifact produced from the OpenAPI spec hosted at [`QTSurfer/qtsurfer-api`](https://github.com/QTSurfer/qtsurfer-api/blob/main/openapi.yaml).

```bash
pnpm install
pnpm generate   # runs @hey-api/openapi-ts against the remote spec
pnpm lint       # tsc --noEmit
pnpm build      # emits dist/ with .js + .d.ts
```

Configuration lives in `openapi-ts.config.ts`. To generate against a local checkout instead, change `input` to a relative path (e.g. `../qtsurfer-api/openapi.yaml`).

## Development

| Script | Description |
| ------ | ----------- |
| `pnpm generate` | Regenerate the client from the OpenAPI spec |
| `pnpm lint` | Type-check without emitting |
| `pnpm build` | Compile to `dist/` |

## License

Apache-2.0 — see [LICENSE](./LICENSE).
