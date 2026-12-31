# @qtsurfer/api-client

## 0.38.0

### Minor Changes

- Adopt OpenAPI 0.128.108. Read backtest, sweep and sweep-group history with `listBacktests`. Compare sweep results by ranked metrics, run sweep groups at several attach offsets, and preview their trial counts with `validateSweepGroup`.

  Use `entryPct` for entry sizing and send either a single initial funding amount or amounts by quote currency. Paper results report lost positions and instruments without funding.

## 0.37.0

### Minor Changes

- Adopt OpenAPI 0.128.104. Use `listPlans` to read public plan limits and `validateSweep` to check a sweep and its offsets without running it. Account and live-run responses expose live limits and feed information. A completed sweep keeps its final status when you request cancellation.

  Send numbers or booleans as well as strings in notice data and backtest or sweep attachment context. The strategy and returned context read those values as strings. Inspect field paths and reasons on validation errors and honor `Retry-After` on gateway rate limits.

## 0.36.0

### Minor Changes

- Adopt OpenAPI 0.128.101. Sweep one strategy over several of your datasets with `executeSweepGroup`, read the cross-dataset leaderboard with `getSweepGroupResult` (each `byDataset` cell says whether the vector `entered`) and stop it with `cancelSweepGroup`.

  Pass `attachContext` to `executeBacktest`, `executeSweep` or `executeSweepGroup` to hand the strategy's attach the data a notice would carry live. Backtest, sweep, sweep-group and paper results carry `runInfo`: the engine versions that ran the work, the API and contract versions, the emulator and the fees actually charged, the first data point and a configuration fingerprint; paper accounts carry `effective`. Sweep-group fields are never null: `winRate` and `profitRatio` are absent when a vector has no entries.

## 0.35.0

### Minor Changes

- Adopt OpenAPI 0.128.99. Set `offset` and `attachDelay` on a backtest or sweep to attach after the start of its prepared data. Read `attachedAt` in the result to see when the strategy actually attached.

  Use `offsets` on `executeSweep` to run the same parameter grid at 2–16 attach points. The default leaderboard ranks vectors by their weakest offset and exposes the results for each offset in `byOffset`. Pass `offset` to `getSweepResult` or `getSweepSensitivity` to inspect one offset. The plan counts the grid size multiplied by its number of offsets.

## 0.34.0

### Minor Changes

- Adopt OpenAPI 0.128.97. Read the paper trading of all your runs in a few requests: `getLivePaperRunsSummary` (totals grouped by run, strategy, or instrument), `getLivePaperAccounts` (every account, paged), and `getLivePaperCurvesAcrossRuns` (curves added per currency, or one per account). Read a run's paper totals, instruments, and PnL per interval with `getLiveRunPaperSummary`, `getLiveRunPaperInstruments`, and `getLiveRunPaperPnl`; paper reads accept `If-None-Match`.

  Backtest results, sweep rows, paper KPIs, and paper totals carry the trade outcome: `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy`, and `recoveryFactor` (not in totals). A ratio that cannot be defined is absent.

  Also read an exchange's listings and delistings (`listExchangeListings`) and the recording of an attachment's signals (`getLiveAttachmentSignals`, `deleteLiveAttachmentSignals`).

## 0.33.0

### Minor Changes

- Adopt OpenAPI 0.128.81. Read paged live run deliveries, instruments, and closed paper trades. Read run details conditionally with ETags and page live signals newest first with kind and instrument ID filters.

  Expose attachment transitions and notice data, strategy property type and built-in flags, strategy state property lists, and the account's collection quota. Signal-channel notices reuse a reference only until expiry.

## 0.32.0

### Minor Changes

- Generate the OpenAPI 0.128.70 contract. Organize datasets into collections, access signal channels and subscriptions, and read strategy names and languages, Solana pool listings, and import usage. Live parameter updates omit their effective time for waiting runs. DEX signals include the instrument identifier and strategy-driven detaches appear in REST signal history.

## 0.31.0

### Minor Changes

- Regenerate for OpenAPI 0.128.57. API tokens expose an API key's optional `key_exp` and account responses include `apiKeyExpiresAt`. Starting a live run may omit its source; new attach and detach operations manage sources while a run remains active. CSV timestamp descriptions now specify date-only and zone-less UTC forms.
- The `/auth/token` `401` now uses `AuthTokenRejected` with `error: 'invalid_credentials'` for missing, unknown, revoked, or expired keys; the response does not distinguish those causes.

## 0.30.0

### Minor Changes

- Regenerate for OpenAPI 0.128.54. Execution and live-start operations now type HTTP 409 responses for compiled strategies incompatible with the current platform version.

  Add one-shot `api2.qtsurfer.net` and `storage2.qtsurfer.net` network failover for requests whose primary fetch fails before an HTTP response.

## 0.29.0

### Minor Changes

- Regenerate for OpenAPI 0.128.50. DEX imports now accept Solana pool addresses, build candles at the plan default, and document the 180-day candle history limit and sparse bars.

## 0.28.0

### Minor Changes

- Regenerate for OpenAPI 0.128.49. Prepare and import requests now type plan-limited cadence refusals as HTTP 402 `PlanRequiredError`; accepted responses report the cadence in effect when known. Omitted cadence follows the plan's default, while native per-trade DEX imports remain available when the plan includes the source's native rate.

## 0.27.0

### Minor Changes

- Regenerate for OpenAPI 0.128.47–0.128.48. Live starts accept and report `sandboxMinutes`; strategy compilation reports required plan capabilities, and plan exclusions return typed HTTP 402 `PlanRequiredError` responses with an optional upgrade URL.

## 0.26.0

### Minor Changes

- Regenerate for OpenAPI 0.128.38–0.128.46. Protected operations now return typed `403 InsufficientScopeError` responses; `ResponseError` and execution `JobState` expose retry guidance; datasets can be prepared as candles; and paper live-trading accounts expose per-instrument results and a typed `LivePaperEquityCurve` response with shaping, instrument, measure, and paging options.
- Pin security-patched development dependencies `handlebars@4.7.10` and `tar@7.5.22`; runtime output is unchanged.

## 0.25.0

### Minor Changes

- Discover CEX and DEX venues, list typed pool catalogues, start pool kline live runs, and import centralized exchange history with the full cadence vocabulary from OpenAPI 0.128.37.

  Instrument routes now return `InstrumentCatalogueResponse` (`InstrumentListResponse | PoolListResponse`), distinguished by `meta.venueType`. Instruments require `symbol`; unknown price, volume, and pool creation dates are omitted. Exchange discovery includes required `venueType`, `segments`, and `liveSegments`; live sources use `cex` and `dex`.

  Read resource-to-actions `KeyScopes` from tokens and accounts instead of a scope list. Resources without actions are omitted; a key with no grants is `{}`. Individual operations currently report these grants without enforcing missing scopes. A deployment can require at least one resource/action scope to issue a token: authentication returns `403` with `AuthTokenError.code` `apikey_without_scopes` and mints no token. Create a key with at least one scope before authenticating again; retrying the same key does not fix this rejection.

  Hourly downloads cover the last seven days, expose provisional and timestamp-unit headers through `response`, and return structured `ResponseError.reason` and `ErrorNextCall` recovery details. Lastra uses `application/vnd.qtsurfer.lastra` and microsecond timestamps; Parquet remains in milliseconds. Recent hours can be provisional or `NOT_YET_AVAILABLE`; honour `Retry-After` on retryable failures and use dataset imports for older history.

## 0.24.0

### Minor Changes

- [`acf7e59`](https://github.com/QTSurfer/api-client-ts/commit/acf7e59ba03ec39047db14f9df75f779c951d2fe) Thanks [@mrmx](https://github.com/mrmx)! - Regenerate for OpenAPI 0.128.25. Add the optional `sandbox` field to `startLive` and document inherited sandbox verdicts and live-stage starts.

## 0.23.1

### Patch Changes

- Regenerate the sweep cancellation documentation for OpenAPI 0.128.24, including the meaning of `pendingShards` while a cancellation drains.

## 0.23.0

### Minor Changes

- Allow live-run requests to omit instruments and let the strategy's declared instrument list select the feed when available.

## 0.22.0

### Minor Changes

- Add `warmFrom` to live-run start requests and the start/current-run/detail responses. It is optional, never nullable, and absent only on historical runs started before the field existed (OpenAPI 0.128.20).

## 0.21.0

### Minor Changes

- Add live run lookup by id, stream URL rotation and revocation, stream-aware live responses, and run statistics from OpenAPI 0.128.17.

## 0.20.0

### Minor Changes

- Add `sendLiveCommand` to deliver commands to running strategies without restarting them, and let `listStrategies` and `listDatasets` include soft-deleted entries with `includeDeleted`. `getAccount` now exposes `maxSweepCartesian`, the plan limit for full-grid sweeps; generated models also report deletion times and live-run stop reasons (OpenAPI 0.128.14).

## 0.19.0

### Minor Changes

- Add the `paper` option to `startLive`, `getLiveRunPaper` and `getLiveRunPaperEquity` for simulated accounts and equity curves, and a signal-type filter to `getLiveRunSignals`. Export the `LivePaper` account/equity models and nullable account-level paper-signal fields from OpenAPI 0.127.0.

## 0.18.0

### Minor Changes

- Add the `listLive` endpoint and its typed live-run response models from OpenAPI 0.126.2.

## 0.17.0

### Minor Changes

- Add live execution, account, and signal API contracts.

## 0.16.0

### Minor Changes

- Regenerate for OpenAPI 0.123.0: `Dataset` gains `status` (`ready`/`failed`/`pending`) plus
  `bytes`/`rows`/`gaps`/`largestGapSteps`/`error`.

## 0.15.0

### Minor Changes

- Regenerate for OpenAPI 0.119.0 with dataset imports and backtest base configuration.

## 0.14.1

### Patch Changes

- Regenerate for OpenAPI 0.115.1. `executeBacktest` now accepts scalar strategy parameters and
  returns them with its result; datasets expose their stored data URL and format.

## 0.14.0

### Minor Changes

- Regenerate for OpenAPI 0.112.0. `executeBacktest` now accepts scalar strategy-property overrides
  through `params` and returns the submitted values in `BacktestJobResult.results.params`.

## 0.13.0

### Minor Changes

- [`5c6c015`](https://github.com/QTSurfer/api-client-ts/commit/5c6c015a83354a633c502c833094e02a28231cd2) Thanks [@mrmx](https://github.com/mrmx)! - Regenerate for OpenAPI 0.111.2 with renewable dataset upload sessions.

## 0.12.0

### Minor Changes

- Regenerate for OpenAPI 0.110.3, including equity-curve transforms, retained sweep-run curves, and declared strategy properties.

## 0.11.0

### Minor Changes

- Regenerate for OpenAPI 0.110.1: prepare and backtest against a dataset you upload yourself, not just a managed exchange.

  Six new endpoints back a **Dataset** you own: `listDatasets`/`createDataset` (`GET`/`POST /datasets`), `getDataset`/`deleteDataset` (`GET`/`DELETE /datasets/{datasetId}`), `finalizeDatasetUpload` (`POST /datasets/{datasetId}/uploads/{uploadId}/finalize`), and `getDatasetUpload` (`GET /datasets/{datasetId}/uploads/{uploadId}`). `createDataset` returns a `DatasetCreated` — the dataset plus a presigned URL to `PUT` a CSV to directly, no API credentials needed on that request. Once the `PUT` completes, `finalizeDatasetUpload` kicks off ingestion; poll `getDatasetUpload` for the resulting `DatasetVersion` (cadence and range are discovered from the file, not declared by the caller). `listDatasets` never 404s — an empty array means you have none — and `deleteDataset` is a soft delete: it stops the dataset appearing in `listDatasets`/`getDataset`, but backtests already run against it are unaffected.

  To actually backtest against one, use the reserved `exchangeId: user` on the _existing_ prepare/execute endpoints. `PrepareRequest.instrument` is now optional — required only against a managed exchange — and gains `datasetId`/`datasetVersionId`: send `datasetId` in place of `instrument` against `exchangeId: user` (`datasetVersionId` optionally pins a past version; omitted, it defaults to the dataset's current one). `PrepareJobState` reports coverage differently for a dataset-backed prepare: `cadence`/`gaps`/`largestGapSteps` (the dataset's own discovered cadence, gap count, and largest gap) replace the hour-walked `totalHours`/`hoursWithData`/`hoursWithoutData`, which are absent in that case — `dataFrom`/`dataTo`/`coverageRatio` are present either way. `executeBacktest`/`executeSweep` are unchanged; they only ever consume the `prepareJobId` from whichever prepare ran.

  `PrepareRequest.cadence` widens from `1s | 5s | 1m | 5m | 15m | 1h | 4h | 1d` to also include `3m | 30m | 2h | 8h | 12h | 1w | 1q`.

  `@qtsurfer/sdk` does not yet wrap these six dataset endpoints into higher-level calls — use this package's generated functions directly for dataset management until that lands.

## 0.10.0

### Minor Changes

- Regenerate for OpenAPI 0.109.2: list, release, and read back a registered strategy's source.

  `listStrategies` (`GET /strategies`) returns every strategy you have registered and not deleted,
  most recently compiled first — `{ strategies: [{ strategyId, compiledAt?, requiredSources? }] }`.
  Never a `404`; an empty array if you have none. It deliberately omits validation state to stay
  cheap regardless of how many strategies you have — check a specific one with the existing
  `getStrategy`.

  `deleteStrategy` (`DELETE /strategy/{strategyId}`) removes a strategy from both `getStrategy` and
  `listStrategies`, returning `{ strategyId, deleted: true }`, or a `404 ResponseError` if there is no
  such registered strategy for you. Re-submitting the same source to `compileStrategy` afterwards
  registers a **new** strategy with a **new** id — it does not "undelete" the old one. Backtests
  already run against the deleted strategy are completely unaffected, and deleting your own copy of a
  strategy never touches anyone else's copy of the same source (e.g. a shared/marketplace listing).

  `getStrategyCode` (`GET /strategy/{strategyId}/code`) returns the exact source last submitted for a
  strategy id — `{ strategyId, code: string }`. Its `404 ResponseError` covers two cases that are
  deliberately indistinguishable from the response alone: the id was never registered by you, or it
  resolves only through a shared/marketplace reference that carries no source of its own.

  `StrategyState` gains an optional `_links: StrategyLinks`, currently just `{ code: HalLink }`
  pointing at `getStrategyCode`. It is present on a full `StrategyState` body — `getStrategy`, and
  `validateStrategy`'s already-validated `200` — and absent from that same operation's `202`, which
  stays a deliberately partial stub.

  Docs-only: the spec's staging server entry is now `https://api.qtsurfer.net` (previously
  `https://api.staging.qtsurfer.com`). This is the host generated clients were already defaulting to
  in practice; nothing about where requests go has changed.

## 0.9.0

### Minor Changes

- Regenerate for OpenAPI 0.107.0: a sweep now says why its leaderboard is empty, and the validate
  endpoint returns one type instead of two.

  `ExecuteSweepResult` gains an optional `failReason: string` — the cause reported by the **first**
  shard to fail. The backend always sent this; it was simply undeclared, so the client discarded it.
  It is what turns an inscrutable result into an answer: a sweep can come back `PARTIAL` with
  `progress.done: 0` because the strategy could not be loaded at all, and until now the response said
  only that nothing finished. Read it next to `progress.failedShards` — first failure wins, so it
  names one cause rather than all of them, and it is absent on a healthy sweep.

  `validateStrategy`'s `202` response is now typed as `StrategyState`, the same type as its `200`,
  where it used to be an anonymous `{ strategyId, validation: 'pending' }`. `ValidateStrategyResponse`
  therefore collapses from a two-member union to plain `StrategyState`. Nothing is lost: the old
  inline shape was a subset, and fields such as `compiledAt`, `requiredSources` and `detail` are now
  reachable on the result without narrowing first, where before the union made them a type error.
  `validation` was already the full `'not_validated' | 'pending' | 'passed' | 'failed'` union when
  read off the response, and still is.

  The payload was never how you tell the two responses apart, and that has not changed: discriminate
  on `response.status === 202`. A `200` can also carry `validation: 'pending'`, left by a check an
  earlier call queued, so only the status code says whether _this_ call started one.

  `getSweepSensitivity` now declares bearer security, which it had been missing. Callers who
  configure the client with the `auth` option rather than a static `Authorization` header were
  getting no token attached to that one request; they now do. No change for callers who set the
  header themselves.

## 0.8.0

### Minor Changes

- Regenerate for OpenAPI 0.106.0: sweep walk-forward validation and a new sensitivity endpoint.

  `executeSweep` (`POST`) gains an optional `walkForward: WalkForwardRequest` (`folds`,
  `inSamplePct`). Its `202` response, `ExecuteSweepAccepted`, gains an optional
  `walkForward: WalkForwardAccepted` (`folds`, `inSamplePct`, `totalRuns`) echoing what was
  accepted.

  `getSweepResult` (`GET`) gains an optional `ranking` query param (`'plateau' | 'raw'`, default
  `'plateau'`). This changes the _default_ ordering of the existing `ranked` view — same shape,
  different sort — not a schema break. Its response, `ExecuteSweepResult`, gains `ranking` (which
  ordering was actually applied), `pbo` and `pboSplits` (probability of backtest overfitting), and
  an optional `walkForward: WalkForwardResult` (`folds`, `inSamplePct`, `completedFolds`,
  `paramDrift`, `results: WalkForwardFold[]`) once a walk-forward sweep completes.

  `SweepProgress` gains three required fields — `failedShards`, `retrying`, `notStarted` — that
  split out what was previously folded into `aborted`, plus optional `stalledSeconds` and
  `etaSeconds`. `SweepRunRow` gains optional `plateauScore`, `neighbourCount` and `deflatedSharpe`,
  populated on the `ranked` view.

  Adds `getSweepSensitivity` (`GET
/backtest/{exchangeId}/{type}/executeSweep/{requestId}/{sweepId}/sensitivity`), returning
  `SweepSensitivity` (`marginals: SweepMarginal[]`, `heatmaps: SweepHeatmap[]`,
  `heatmapsTruncated`) or a `404 ResponseError` if the sweep is unknown.

## 0.7.0

### Minor Changes

- `compileStrategy` (`POST /strategy`) is now always synchronous.

  The `X-Compile-Async` header and the `202`/`AcceptedJob` response branch are gone from
  `CompileStrategyData`/`CompileStrategyResponses`. A `200` returns `{ strategyId }`, a `400` is a
  compile error, and a new `429` means too many compilations are already in flight.

  Adds `validateStrategy` (`POST /strategy/{strategyId}/validate`): `200` returns the already-recorded
  `StrategyState` verdict, `202` means a check was just queued (`{ strategyId, validation: 'pending' }`).

  `getStrategy` (`GET /strategy/{strategyId}`) is retyped from the old `{ jobId?, status, strategyId?,
statusDetail? }` shape to `StrategyState` (`validation: 'not_validated' | 'pending' | 'passed' |
'failed'`, plus `compiledAt`, `requiredSources`, `validatedAt`, `detail`, `notices`,
  `noticesTruncated`, `dryRunIncomplete`, `validationStalled`) — a strategy's validation verdict, not a
  compile job status.

  `ResultMap` (in `BacktestJobResult.results`) gains optional `notices: Notice[]` and
  `noticesTruncated: number`, the same diagnostics shape `StrategyState` carries.
