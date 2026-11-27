# Fetiche engine code review

Reviewed on 2026-11-27 against `fetiche-engine` 0.30.0. This revisits the earlier review of startup, storage, tokens,
source adapters, and actor orchestration. It covers the active Ractor engine. [Pipeline design and HCL schemas](DESIGN.md)

The actor layout, typed HCL configuration, and separation of source, storage, and token responsibilities remain useful.
Job execution uses bounded queues, supervised tasks, and typed outcomes. The main remaining concerns are delivery
semantics, job ID persistence, and errors that surface only when a job runs.

## Current layout

The crate root explicitly exports the public API. `config.rs` owns the engine schema and defaults. The `engine/`
directory groups startup, lifecycle, parsing, job operations, catalogs, and token calls. The runner handles actor
coordination, metrics, and outcome publication. `pipeline.rs` owns stage validation, wiring, cancellation, and joins.
The source registry, HCL loader, and selectors have separate modules. Provider-specific code lives under
`sources/adapters/`. [Crate exports](../src/lib.rs), [Engine handle](../src/engine/mod.rs), [Runner](../src/actors/runner.rs),
[Pipeline](../src/pipeline.rs), [Source registry](../src/sources/registry.rs), [Selectors](../src/sources/selection.rs)

## Earlier findings revisited

| Topic | Current status |
| --- | --- |
| Engine constructors | Resolved. `Engine::new` and `Engine::single` delegate to the fallible `load` method, and their docs describe startup errors. [Constructors](../src/engine/startup.rs) |
| Storage registration | Resolved. Local areas must be directories, and registration preserves the underlying I/O cause with the area name and path. [Storage](../src/storage.rs) |
| Rotation syntax | Resolved. The parser consumes the complete input, requires a positive interval, and checks multiplication into `u32` seconds. [Storage](../src/storage.rs) |
| Startup validation | Resolved for engine runtime settings. Startup validates the schema version, worker count, intervals, and channel capacity. The read limit is a nonzero `u32`. The shipped HCL is version 3 and has a schema regression test. [Schema and tests](../src/config.rs), [Startup](../src/engine/startup.rs), [HCL example](../src/engine.hcl) |
| Scheduler dispatch | Resolved. Dispatch fills available runner slots without awaiting jobs in the mailbox. A watcher releases the dispatched ID when the runner replies or the reply port closes. Queue removal uses job IDs, and tests cover out-of-order completion and control-message responsiveness. [Scheduler](../src/actors/scheduler.rs), [Runner](../src/actors/runner.rs) |
| Graceful shutdown and workspace ownership | Resolved. Clones share one lifecycle owner. Startup claims a per-workspace marker and rolls back on failure. Shutdown closes admission, drains or cancels jobs, requests an acknowledged state flush, and joins tracked actors. Both submission paths resolve relative stage paths against the workspace. [Startup](../src/engine/startup.rs), [Lifecycle](../src/engine/lifecycle.rs), [Submission](../src/engine/jobs.rs), [Workspace](../src/workspace.rs) |
| Token registration and tracing | Resolved for the reported paths. Token operations return errors for unknown keys, missing files, malformed data, and read failures. Standalone synchronous helpers return errors. Engine-run ASD uses the token actor. Token values are omitted from the audited authentication traces and token debug output. [Token actor](../src/actors/tokens.rs), [ASD fetch](../src/sources/adapters/asd/fetch.rs), [Token model](../src/sources/adapters/asd/token.rs) |
| Error typing | Improved. Typed storage, token, parser, scheduler, and outcome errors coexist with `eyre`. The meaningful gaps are at individual boundaries, especially adapter construction and `Store` setup. [Errors](../src/error.rs), [Outcomes](../src/job.rs) |
| HCL stage validation | Resolved for the reported stages. `Convert` and `Archive` fail during parsing. `Read` requires a nonempty literal string. The parser checks the site's declared capability, and the producer resolves the adapter at execution. [Parser](../src/engine/parse.rs), [Selectors](../src/sources/selection.rs) |
| Adapter selection | Resolved. Registry lookups and pipeline producers share the selectors. Tests cover Avionix variants and legacy authentication, OpenSky modes, and disabled adapters. [Registry](../src/sources/registry.rs), [Selectors](../src/sources/selection.rs) |
| Feature gating and CI | Resolved. Default builds include FlightAware. The engine workflow checks all targets and runs tests for default, no-default, and all-feature builds, and builds documentation with all features. [Cargo features](../Cargo.toml), [Engine CI](../../.github/workflows/engine-features.yml) |
| Observability | Improved. Startup logs effective runtime settings with structured fields. Job IDs and outcomes are available. Per-edge pressure and worker utilization are still missing, and some source counters use adapter-specific tags. [Startup](../src/engine/startup.rs), [Scheduler](../src/actors/scheduler.rs), [Runner](../src/actors/runner.rs) |
| Tests | Improved. Public API tests cover local jobs, isolated workspaces, startup rollback, shutdown, and token restart persistence. Pipeline tests cover full channels, stage errors and panics, and cancellation. [Lifecycle tests](../tests/lifecycle.rs), [Pipeline tests](../src/pipeline.rs) |
| Listing APIs | Resolved. The engine exposes formatted source, token, and storage listings. Source and cache URLs are still printed as configured. [Catalog](../src/engine/catalog.rs), [Token methods](../src/engine/tokens.rs) |
| Documentation | The design and shipped HCL now describe the active schema and execution model. The README and actor README still attribute the periodic state sync timer to the state actor. The scheduler sends sync messages, and the state actor writes the snapshot. The actor README also still describes token storage as a work in progress. [Design](DESIGN.md), [README](../README.md), [Actor README](../src/actors/README.md), [Scheduler](../src/actors/scheduler.rs) |

## Remaining findings

### High — Senhive acknowledges data before the pipeline accepts it

Both the normal and dead-letter data feeds acknowledge the broker delivery before conversion and before sending
into the bounded channel. A conversion error or cancellation during a blocked send can leave an acknowledged
delivery absent from the output. An acknowledgement after a successful send would cover local enqueue. A persistence
guarantee would also require sink acknowledgement and a retry or deduplication policy.
[Senhive actor](../src/sources/adapters/senhive/actors.rs), [Prefetch configuration](../src/sources/adapters/senhive/feed.rs)

### Medium — The persisted job ID counter can lag the scheduler

Startup seeds the scheduler from the state snapshot. On the `parse_job` and `submit_job` path, allocation advances
the scheduler's counter, while submission only updates the scheduler's queue. The separate `create_job` path sends
`StateMsg::Submit`, which updates the snapshot's recorded ID. A restart can therefore reuse an ID assigned through
the normal HCL submission path. Existing `Store` output under the same destination and job ID can then receive
additional data. Persist the allocation high-water mark at a defined boundary and cover a submit, shutdown, and
restart with the same destination.
[Parser](../src/engine/parse.rs), [Job operations](../src/engine/jobs.rs), [Scheduler](../src/actors/scheduler.rs),
[State](../src/actors/state.rs), [Store](../src/consumer/store.rs)

### Medium — Some invalid inputs reach stage execution

Parsing checks stage kinds and the source's declared capability. It does not check adapter availability or all
provider-specific fields. For example, ASD requires a `get` route and panics on an incompatible configured auth
variant. Aeroscope also unwraps the `get` route. A supervised stage panic becomes a failed outcome, but a direct
registry lookup also builds these adapters and can panic in its caller. Return configuration errors from adapter
construction and report them before scheduling where possible.

`Store::new` logs a failed directory creation and continues. On Windows, where it skips symlink setup, it can
return a consumer whose destination is missing. Propagate the original I/O cause at construction so the parser can
reject the job. [Parser](../src/engine/parse.rs), [ASD setup](../src/sources/adapters/asd/mod.rs),
[Aeroscope setup](../src/sources/adapters/aeroscope/mod.rs), [Store](../src/consumer/store.rs)

### Medium — Review credential-bearing URLs at output boundaries

The earlier direct ASD token and Avionix key traces have been removed. Source configuration debug output also omits
URLs and routes, and a tracing regression checks credential redaction. Two deliberate output paths still render
configured URLs verbatim. The source listing prints `base_url`, and the storage listing prints cache URLs. A URL
with user information or a secret query parameter can therefore appear in command output. Avionix also carries the
API and user keys in an internal worker URL before writing the authentication lines to the TCP connection.
Use redacted display values in listings and consider passing Avionix credentials as separate data.
[Source listing](../src/sources/registry.rs), [Storage listing](../src/storage.rs), [Avionix setup](../src/sources/adapters/avionix/server.rs),
[Avionix worker](../src/sources/adapters/avionix/actors.rs), [Redaction test](../src/engine/parse.rs)

## Verification and next coverage

Ran `cargo test -p fetiche-engine --lib --tests -j 1` for each feature configuration.

| Feature configuration | Unit tests passed | Integration tests passed |
| --- | ---: | ---: |
| Default | 174 | 4 |
| `--no-default-features` | 166 | 4 |
| `--all-features` | 181 | 4 |

The test suite now exercises concurrent local-file jobs, scheduler slot refill, cancellation, and shared engine
shutdown. The next useful tests would cover job IDs across restart, adapter configuration errors by provider, and
Senhive delivery behavior with a failing conversion or a slow sink. Live source and broker behavior was reviewed
from code. The local tests do not contact those services.
[Lifecycle tests](../tests/lifecycle.rs), [Scheduler tests](../src/actors/scheduler.rs), [Pipeline tests](../src/pipeline.rs),
[Engine feature matrix](../../.github/workflows/engine-features.yml)
