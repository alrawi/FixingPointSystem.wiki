# Log

This page is the append only record of wiki operations. [Wiki Maintenance](Wiki-Maintenance) defines the entry format. The publish workflow builds this page from the files in `docs/wiki/log/`, one file per entry, oldest first.

## [2026-11-02] plan | Initial work package catalog

We created the catalog of 111 work packages for Phases 1 to 3 in `plan/work-packages.yaml` and generated the three phase pages from it.

## [2026-11-02] ingest | Swarm coordination, coding standards, and testing

We added the Swarm Protocol, the handoff template, Coding Standards, Testing, Project Board Setup, and Wiki Maintenance pages. Sources were the specification, decision records D1 to D9, `CONTRIBUTING.md`, and the Gate 0 report.

## [2026-11-02] plan | Phase 0 in the catalog and issues seeded

We added the six Phase 0 packages to the catalog and created their issues. Five are closed as done (#4, #5, #6, #8, #9). SPK-03 (#7) stays open until spike S3 runs on a KVM host with the harness from #2. We created the label set and seeded the 48 Phase 1 issues (#10 to #57), of which eight are ready.

## [2026-11-02] ingest | CON-03 Extension interface v0.1

We added the WIT package `fps:extension@0.1.0` with the five hooks, a typed template function catalog, and six engine calls, together with its semantics and the mapping to the Rust traits in `contracts/extension/README.md`. Decision record D10 proposes native first party extensions behind the same traits and waits for the owner. We updated Home, the seam table in Implementation Plan, and the module layout in Coding Standards. The evidence is `docs/handoff/CON-03.md` on the branch `wp/CON-03`.

## [2026-11-02] ingest | OPS-01 Repository scaffolding for Phase 1

We added the root `Makefile` with `lint`, `test`, and per workstream targets, switched the root `Cargo.toml` to a glob member list, and added `go.work`, `CODEOWNERS`, and the first workstream workflow `.github/workflows/ops.yml`. We rewrote the Commands section of [Testing](Testing), which had described the `Makefile` as future work, and added its CI workflows section. Cargo rejects a member glob that matches nothing, so the list uses one character class glob for `spikes/` and `engine/` and defers `modules/*/native` to the first native module crate. The evidence is `make test-ops-workspace` and the handoff file `docs/handoff/OPS-01.md`.

## [2026-11-02] ingest | CON-02 Counter catalog v0.1

We added the metric catalog `contracts/metrics/catalog.yaml` with 48 metrics, its JSON Schema, and the validator rule that every metric in test criteria and in OpenAPI `x-fps-metric` annotations exists in the catalog. We added a Counter catalog section to [Implementation Plan](Implementation-Plan). Evidence is in `docs/handoff/CON-02.md` and `tools/contracts/test_contracts.py`.

## [2026-11-02] ingest | CON-01 Agent control protocol v0.1

We drafted the agent control protocol in `contracts/proto/fps/agent/v1/agent.proto`. The agent serves `AgentService` with Register, Heartbeat, Prepare, Start, Stop, and StreamCounters, and the controller is its only client. The `Plan` message carries scenario sources, module digests, host pool slices, per worker rates, load phases, and the seed. Its canonical JSON form is the proto3 JSON mapping, which the standalone agent mode reads. The [contracts README](https://github.com/alrawi/FixingPointSystem/blob/main/contracts/README.md) records the state machine, the error codes, the module tree digest, and the host address rule. `tools/contracts/check_plans.py` validates the example plan, and the CI job `proto` runs `buf lint`, `buf breaking`, and the plan checker. Counter fields name metrics from the CON-02 catalog. We updated the Contracts row of [Home](Home) and the seam table of the [Implementation Plan](Implementation-Plan). The package waits for owner approval, and the handoff is `docs/handoff/CON-01.md`.

## [2026-11-02] ingest | OPS-02 Swarm helper command

We added `tools/swarm/fps_swarm.py`, which runs every step of the [Swarm Protocol](Swarm-Protocol) over the REST API, and updated that page to show each helper command next to its raw calls. The page now also defines the `fps:block` marker that the promotion sweep reads. The evidence is `docs/handoff/OPS-02.md` and the offline tests in `tools/swarm/test_fps_swarm.py`, which include two agents that claim one issue at the same time and resolve to one holder.

## [2026-11-02] ingest | QA-02 Golden file helpers

We added one golden file helper per language under `tests/golden/`, which are the Rust crate `fps-golden`, a Go module, and a pytest fixture. Each helper rewrites a golden file only when `UPDATE_GOLDEN=1` is set and fails with a unified diff that names the file. We added the `lint-qa` and `test-qa` targets, the workflow `.github/workflows/qa.yml`, and a Golden files section in [Testing](Testing). The root `Cargo.toml` lists `tests/golden/rust` as a member, because the member glob covers only `spikes/` and `engine/`, and the `test-ops-workspace` probe copies that crate. The evidence is `make test-qa` and the handoff file `docs/handoff/QA-02.md`.

## [2026-11-02] ingest | CON-04 Scenario contract v0.2

We extended the scenario contract to v0.2. Templates gain module function calls with keyword arguments, nested calls, float and boolean literals, and the reference `last` for the bytes that the previous `expect` of the same side consumed. On UDP one `expect` reads exactly one datagram, and the new field `max_datagram` bounds its size. Module manifests now list their template functions under `functions`, so `tools/contracts/validate.py` checks every module call and argument type without running extension code, and the engine rejects a module whose extension returns a different catalog. The [contracts README](https://github.com/alrawi/FixingPointSystem/blob/main/contracts/README.md#template-grammar) holds the grammar and the rules. We updated the seam table of [Implementation Plan](Implementation-Plan) and merged the duplicate Decision records and Contracts rows of [Home](Home). The evidence is `docs/handoff/CON-04.md` and the tests in `tools/contracts/test_contracts.py`.

## [2026-11-02] ingest | QA-01 Two arm network namespace harness

We added `tests/harness/netns.sh` with the commands `up`, `down`, `exec`, `capture`, and `info`. It connects a client namespace and a server namespace through a routing namespace with configurable prefixes, MTU, an optional VLAN on each arm, and optional NAT. Captures come from tcpdump in immediate mode on the router and are converted to pcapng by `tests/harness/pcapng.py`, because dumpcap dropped the last packets on stop. We added the targets `lint-qa`, `test-qa`, and `e2e-qa`, the aggregate `make e2e`, and the workflow `.github/workflows/qa.yml`. We added a Namespace harness section to [Testing](Testing) and corrected its claim that `make e2e` was still to come, and we added the harness README to [Home](Home). The evidence is the self test `tests/harness/selftest.sh`, its CI job `harness`, and `docs/handoff/QA-01.md`.

## [2026-11-02] ingest | AGT-03 Capability detection

We created the crate `engine/fps-agent` with capability detection. It reads cores, NUMA nodes, memory, port drivers, the kernel version, and AF_XDP support from `/proc` and `/sys` under an injectable system root and fills a Rust mirror of the proto `Capabilities` message, which a contract test compares with `agent.proto`. We added the Capability detection section and a seam row to [Implementation Plan](Implementation-Plan) and the `test-agt` target to [Testing](Testing). NUMA nodes, the kernel release, and per port XDP hints have no field in contract version 0.1.0, and follow up #74 proposes them. The evidence is `docs/handoff/AGT-03.md` and `engine/fps-agent/tests/detect.rs`.

## [2026-11-02] ingest | CTL-01 Controller skeleton

We added the Go module `github.com/alrawi/FixingPointSystem/controller` with the `fps-controller` binary, YAML configuration with strict keys, `log/slog` JSON logging, `GET /healthz`, and graceful shutdown on SIGINT and SIGTERM. We added the page [Controller](Controller) and linked it from [Home](Home). We corrected two stale claims in [Testing](Testing), which said that `go.work` lists no modules and named the CTL workflow `ctl.yml`, and added the `lint-ctl` and `test-ctl` targets to its table. The workflow `.github/workflows/controller.yml` pins golangci-lint v2.12.2 through its action. The evidence is `make lint-ctl test-ctl` and the handoff file `docs/handoff/CTL-01.md`.

## [2026-11-02] ingest | ENG-01 Engine crate skeleton

We created the engine crates `fps-io`, `fps-flow`, `fps-interp`, and `fps-stats` under `engine/` and added the [Engine](Engine) page, which records the four rules of the `SessionIo` seam, the in memory duplex, and the four changes that the port of the S1 program model and template parser made. `fps-interp` and `fps-stats` stay empty until ENG-04 and ENG-09. Spike S1 keeps its own copy of the ported files, and the Engine page records that duplication. We added the `test-eng` target to [Testing](Testing) and linked the new page from [Home](Home). The root `Cargo.toml` glob picked up the new crates without an edit. The evidence is `make test-eng` and `docs/handoff/ENG-01.md` on the branch `wp/ENG-01`.

## [2026-11-02] ingest | OPS-03 Stale lease scanner and dependency promoter

We added the workflow `.github/workflows/swarm-scan.yml`, which runs `fps_swarm.py sweep` every 30 minutes with only the repository token, and a manual dispatch with a `dry_run` input that defaults to true. The stale sweep now posts one comment with the `fps:stale` marker and the expiry time when it marks an item stale. We added the section The scanner to [Swarm Protocol](Swarm-Protocol) and a note to [Project Board Setup](Project-Board-Setup) that relabels made with the repository token start no OPS-04 workflow. The evidence is `docs/handoff/OPS-03.md` and the `test_scan_*` tests in `tools/swarm/test_fps_swarm.py`.

## [2026-11-02] ingest | RLM-01 Realism runner and nDPI conformance

We added the realism runner in `realism/`, which scores a pcap or pcapng capture against a labels file and writes a JSON report that follows `realism/schema/realism-report.schema.json`. The conformance check runs `ndpiReader -d` out of process and compares the share of sessions classified as the intended application with the 99% threshold. We added a Realism report section and a schema link to the seam table of [Implementation Plan](Implementation-Plan), and the `lint-rlm` and `test-rlm` rows to [Testing](Testing). The evidence is `docs/handoff/RLM-01.md` and the tests in `realism/tests/`, which include a run of the real ndpiReader 4.2.0 on synthetic HTTP and DNS captures.

## [2026-11-02] decision | Agents register with the controller

The owner decided that agents dial the controller and register themselves, which reverses the direction in the CON-01 draft. We added CON-06 to the catalog to change the agent control protocol, and AGT-02 and CTL-06 now depend on it.

## [2026-11-03] plan | Conflict free merges

We replaced the files that every package used to edit with files that one package owns. The log is now one file per entry under `docs/wiki/log/`, the root `Makefile` includes `mk/*.mk`, the Cargo workspace uses plain globs with a module template crate, Go builds run with `GOWORK=off`, contract changes go to `contracts/changes/`, and workflow files are named after their area. We added `tools/plan/plan.py batch` to start only batches whose paths do not overlap, and the coordinator role that runs the merge train. [Swarm Protocol](Swarm-Protocol#conflict-free-merges) describes the rules.

## [2026-11-03] ingest | OPS-04 Project board status sync

We added the workflow `.github/workflows/project-sync.yml` and the command `tools/swarm/project_sync.py`, which copy the status label of each work item into the Status field of the owner's user project over GraphQL. The workflow runs on issue label events for the one issue of the event, on a schedule at minutes 7 and 37 to catch the relabels of the scanner, and on manual dispatch with a `dry_run` input. It uses the secret `FPS_PROJECT_TOKEN` and the optional repository variable `FPS_PROJECT_NUMBER`, and it exits with 0 and changes nothing when the secret is absent. We created the component page [Operations](Operations) with the owner setup steps, and with the coordinator's approval we added one line to [Project Board Setup](Project-Board-Setup) that links it. The evidence is `docs/handoff/OPS-04.md` and `tools/swarm/test_project_sync.py`, which replays GraphQL responses and never reaches the network. Nobody has run the sync against the live API yet, because sandboxed agents cannot reach it.

### Shared page notes

- [Project Board Setup](Project-Board-Setup), section Keeping the Status field current. Our pull request already appends one line that links [Operations](Operations), so `plan.py lint` passes. We suggest that the coordinator also replace the last two paragraphs of the section with the following text, which states that the workflow now exists.

  > The [scanner](Swarm-Protocol#the-scanner) changes labels every 30 minutes with the repository token, and GitHub starts no workflow for events from that token. The OPS-04 workflow `project-sync` therefore runs on label events and also on a schedule a few minutes after each scanner run.
  >
  > The workflow needs a token with project access, because the default workflow token cannot write to a user owned project. The owner creates a fine grained token with read and write access to projects and read access to the issues of this repository, and stores it as the repository secret `FPS_PROJECT_TOKEN`. Without the secret the workflow succeeds and changes nothing.

- `_Sidebar.md` and [Home](Home). Add a link to [Operations](Operations) next to the other component pages.

## [2026-11-03] ingest | CON-06 Agent initiated control connection

We reworked the unreleased agent control protocol 0.1.0 in `contracts/proto/fps/agent/v1/agent.proto`, which applies the owner decision that agents register with the controller. The controller now serves `ControllerService` with the unary `Register` and the bidirectional `Session` stream, and we removed `AgentService` entirely. The session carries heartbeats and their acknowledgements, the `prepare`, `start`, and `stop` commands with their results, and counter snapshots. Failed commands carry the new `ErrorCode` enum, whose numbers equal the gRPC status codes. The `Plan` message and the capability messages are unchanged. The [contracts README](https://github.com/alrawi/FixingPointSystem/blob/main/contracts/README.md) now describes registration, the session messages, the agent state machine, connection loss, and both error code tables. The OpenAPI `registerAgent` operation now enrolls an agent identity ahead of time, and OpenAPI moved to 0.2.0. `tools/contracts/test_plans.py` gained tests for the protocol shape. We created the component page [Contracts](Contracts). The handoff is `docs/handoff/CON-06.md`, and the package waits for owner approval.

### Shared page notes

- Home and the sidebar list [Contracts](Contracts) under Engineering, which this package added as an approved exception.
- The seam table of the [Implementation Plan](Implementation-Plan) should say that agents dial the controller and that the controller serves `ControllerService`.
- The AGT-02 entry in `plan/work-packages.yaml` still asks for "A tonic server and a client loop". After CON-06 the agent serves no gRPC service, so the deliverable should read "A tonic client loop that registers with a configured controller and serves commands on the session stream". The CTL-06 deliverable should read "The controller side of Register and the Session stream" in place of "Register and Heartbeat".
- The Rust mirror comment in `engine/fps-agent/src/proto.rs` names `AgentService`, which AGT-02 should update when it adds generated types.

## [2026-11-03] ingest | TRN-01 Kernel TCP backend

We created the crate `engine/fps-backend-kernel`, which implements `SessionIo` over kernel TCP sockets, and added the [Transport](Transport) page. Clients bind host pool source addresses with `IP_BIND_ADDRESS_NO_PORT` and an optional per socket port range through `IP_LOCAL_PORT_RANGE`, listeners accept on pool addresses with a configurable backlog, and both apply buffer size, Nagle, and linger options. The acceptance test opens 10,000 sessions from 100 source addresses in 127.0.0.0/8 without an address error. Because `socket2` 0.6 exposes neither socket option, the crate denies `unsafe` code and allows it in one private module that calls `setsockopt`, which the Transport page records. We linked the page from [Home](Home) and the sidebar with the coordinator's approval. The evidence is `cargo test -p fps-backend-kernel` and `docs/handoff/TRN-01.md` on the branch `wp/TRN-01`.

## Shared page notes

The coordinator may apply the notes below.

1. [Engine](Engine) states that every engine crate carries `#![forbid(unsafe_code)]`. The crate `fps-backend-kernel` carries `#![deny(unsafe_code)]` with one allowed module, so the sentence should name it as the exception and link [Transport](Transport#unsafe-code).
2. [Implementation Plan](Implementation-Plan) may mark TRN-01 as done after the merge. TRN-02 and TRN-03 share the path `engine/fps-backend-kernel/`, so they cannot run in the same batch.

## [2026-11-03] ingest | ENG-09 Statistics collection

We implemented `fps-stats` with per worker shards keyed by the catalog names of `contracts/metrics/catalog.yaml`, HDR histograms, the merge of cumulative worker snapshots, and the proto3 JSON mapping of `CounterSnapshot`. The [Engine](Engine) page gained the section "Statistics collection", which records the recording rules, the merge, and the JSON form. The crate depends on `hdrhistogram` with only its serialization feature, `base64`, `serde_json`, and `thiserror`, and its tests on `serde`, `serde_norway`, and `proptest`. The evidence is `cargo test -p fps-stats` and `docs/handoff/ENG-09.md` on the branch `wp/ENG-09`.

## Shared page notes

The crates table on the [Engine](Engine) page still says that `fps-stats` is empty. We left the table alone because other engine packages edit the page in the same batch. The coordinator should replace the `fps-stats` row with the text below.

| Crate | Contents | Next package |
|---|---|---|
| [`fps-stats`](https://github.com/alrawi/FixingPointSystem/tree/main/engine/fps-stats) | The catalog table, per worker shards, HDR histograms, the snapshot merge, and the proto3 JSON mapping of `CounterSnapshot` | ENG-10 publishes one snapshot per second from the worker runtime |

## [2026-11-03] ingest | HST-01 Host pool allocator

We created the crate `fps-hosts` under `engine/` and the [Hosts](Hosts) page, which records the mapping from host index to IPv4, IPv6, and MAC address, the four rules of slicing by agent and by worker, and the three host selection modes. Property tests show that slices by agent and then by worker are disjoint and cover the pool. A contract test reads every example test configuration and plan under `contracts/examples/`. We linked the page from [Home](Home) and the sidebar, which the coordinator approved for this package. While deriving the session generator we found that `Pcg64Mcg::new` sets the two lowest state bits, so the `session_rng` example in [Coding Standards](Coding-Standards) gives one stream to four neighboring session ids, and we filed bug #90. The evidence is `cargo test -p fps-hosts` and `docs/handoff/HST-01.md` on the branch `wp/HST-01`.

### Shared page notes

- [Testing](Testing) could name `fps-hosts` in the `test-eng` row, which already runs it through the engine crate glob.
- [Coding Standards](Coding-Standards) should replace the `session_rng` example once bug #90 lands, because the current example collapses session ids that differ only in the two lowest bits.
- The example plan `contracts/examples/plans/http_dns_smoke.json` gives the pool `servers` a `poolCount` of 2, while `contracts/examples/tests/http_smoke.yaml` gives it a `count` of 1. A CON package may want to align them.

## [2026-11-03] ingest | RLM-02 Parser error checks with Zeek and tshark

We added the `parser_errors` check to the realism runner in `realism/`. It runs tshark and Zeek out of process, joins their findings to the session table, and reports parser errors and malformed packets per application, with the report format raised to 0.2.0. We created the component page [Realism](Realism) and linked it from Home and the sidebar, as the coordinator approved. The evidence is `docs/handoff/RLM-02.md` and the tests in `realism/tests/`, which include a run of the real tshark 4.2.2 on a capture with one malformed DNS message that reports exactly one parser error.

### Shared page notes

- [Testing](Testing) row `test-rlm` should read "the realism runner tests, including the ndpiReader, tshark, and Zeek tests when the tools are installed".
- The Realism report section of [Implementation Plan](Implementation-Plan) can name the `parser_errors` check next to the conformance check.
- The metric catalog lacks a parser error metric. Issue #89 proposes `realism.parser_errors` with the labels `application` and `parser` for a CON package.

## [2026-11-03] ingest | CTL-05 Test compiler

We added the package `controller/internal/compiler`, a pure function that compiles a test configuration and an agent inventory into one plan per agent, and a Test compiler section at the end of the [Controller](Controller) page. The plan types mirror the canonical JSON mapping of `fps.agent.v1.Plan` by hand, because the controller generates no protobuf code yet. The mix normalizes by sessions, and host pools and rates divide over the workers of all agents, so each agent gets a share that follows its core count. Golden tests cover one agent, two agents with unequal cores, a pool that does not divide evenly, and the 10 Gbps enterprise example, and the contract plan checker accepts every golden plan. The module `controller/go.mod` gained a `require` and a `replace` line for the Go golden file helper. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-05.md` on the branch `wp/CTL-05`.

## Shared page notes

The coordinator may apply three notes.

1. The Layout table of [Controller](Controller) can gain the row `internal/compiler/` with the purpose "Compiles a test configuration and an agent inventory into per agent plans". We left the table alone so that CTL-02 and CTL-05 do not edit the same lines.
2. [Testing](Testing) can list `controller/internal/compiler/testdata/` among the golden file locations and mention that `check_plans.py` accepts the compiler goldens.
3. [Home](Home) can mark CTL-05 as ready for review.

## [2026-11-03] ingest | ENG-03 Template compiler with module functions

We replaced the v0.1 template parser in `engine/fps-flow` with a compiler for the full v0.2 grammar, which follows the reference parser in `tools/contracts/validate.py`. Module calls compile into call slots with keyword arguments and nested calls, and they dispatch at render time through the new trait `fps_flow::TemplateFn`, whose argument types mirror the extension interface. The compiler folds session independent parts into literal segments, and `Scenario::fold_constants` folds the run variables that no `set` binds. `Template::dump` and `Scenario::dump` give a stable program dump that the golden tests compare. All five example scenarios now compile, including `dns.resolve` and `http1.web_page`. We described the design in the Templates section of [Engine](Engine). The evidence is `docs/handoff/ENG-03.md`, the golden files under `engine/fps-flow/tests/testdata/`, and the property test that rendering is deterministic for a fixed seed and session id.

## Shared page notes

- [Testing](Testing), section Golden files. The example call `UPDATE_GOLDEN=1 cargo test -p fps-flow` now rewrites real files, the grammar golden `grammar.seed42.txt` and the example dumps under `tests/testdata/examples/`. No text change is required.
- [Home](Home). ENG-03 is ready for review, and ENG-04 can start from the `TemplateFn` seam and the new `last` and `functions` fields of `RenderCtx`.

## [2026-11-03] ingest | ENG-08 Session scheduler

We added the crate `engine/fps-sched` with constant and Poisson arrivals, a concurrency cap with a defer and a skip policy, hold, linear, and step phases, and a schedule iterator that a worker drains with an injected clock. Scheduled times depend only on the configuration, the run seed, and the stream. We added a section on the scheduler to [Engine](Engine). The evidence is `docs/handoff/ENG-08.md` and `cargo test -p fps-sched`, which runs the determinism, KS, phase boundary, property, and contract tests.

### Shared page notes

1. The Crates table of [Engine](Engine) can gain a row for `fps-sched` with the contents "Load profile, session schedule, drain iterator, and injected clock" and the next package ENG-10.
2. The `session_rng` example in the Rust section of [Coding Standards](Coding-Standards#rust) builds the state as `seed << 64 | session_id`. `Pcg64Mcg::new` forces the two lowest state bits to 1, so session ids 0 to 3 get the same stream. The scheduler shifts the stream above those bits, and the example should do the same or hash the id.

## [2026-11-03] ingest | CTL-02 REST layer from the OpenAPI contract

We added the package `controller/internal/api/`, which serves every operation of `contracts/openapi/fps-api-v1.yaml` under `/v1`. The types and the server interface come from oapi-codegen v2.6.0, the operation table with each `x-required-scope` comes from the same contract, and a test fails when either generated file is stale. Bearer tokens carry the nested scopes read, run, and admin, every error is an RFC 9457 problem, and `api.Unimplemented` answers each operation with a 501 problem until its package implements it. The contract test calls every operation with five kinds of token and validates each request and response against the contract with kin-openapi. We added the REST layer section to [Controller](Controller). The evidence is `docs/handoff/CTL-02.md` and the tests in `controller/internal/api/`.

## Shared page notes

- [Home](Home), Controller row. Change the summary to "The controller module, its flags, configuration file, logging, health endpoint, REST layer, and checks".
- [Testing](Testing), the CTL rows. `make test-ctl` now also runs the contract test of the REST layer and the check that the generated code in `controller/internal/api/` matches the contract.
- Follow up for the CTL workstream. The binary does not mount the API yet, because the controller configuration has no token setting. The package that adds `tokens` to `controller/internal/app` (CTL-01 paths) also adds one line to `controller/cmd/fps-controller/main.go` after `app.New`, namely `api.New(api.Unimplemented{}, tokens, logger).Mount(a)`, or the implementation that embeds `api.Unimplemented`.
- Follow up for the CON workstream. The contract writes enums such as `RunState` without a type, which OpenAPI 3.1 allows. Adding `type: string` to those enums would let the code generator read the contract without the rewrite in `controller/internal/api/contract/`.

## [2026-11-03] ingest | QA-03 Benchmark baseline comparison

We added `bench/compare.py`, which compares a result with a baseline in the format `fps-bench/v1` and applies per metric tolerances with a direction, and `bench/s1_adapter.py`, which converts a Spike S1 results directory into that format. The Spike S1 phase 0 run is the first baseline in `bench/baselines/s1-engine-phase0-container.json`, with its host details. The new component page [Benchmarks](Benchmarks) describes the comparison, the S1 baseline, and the refresh rule, and `bench/README.md` gives the format and the commands. `mk/qa-bench.mk` adds `lint-qa-bench`, `test-qa-bench`, and the manual target `bench-s1`, and `.github/workflows/qa-bench.yml` runs only the unit tests. The evidence is `make test-qa-bench` and `docs/handoff/QA-03.md` on the branch `wp/QA-03`.

## Shared page notes

The coordinator should link [Benchmarks](Benchmarks) from Home and the sidebar. On the Testing page, the CI workflows table should gain a row for `qa-bench.yml`, and the targets table should gain the rows below.

| Target | Runs |
|---|---|
| `lint-qa-bench` | ruff and mypy over `bench/`, each skipped with a notice when missing |
| `test-qa-bench` | The unit and component tests of `bench/compare.py` and `bench/s1_adapter.py` |
| `bench-s1` | A real Spike S1 run compared with the S1 baseline, outside `make test` |

## [2026-11-03] ingest | TRN-03 Operating system profiles for the kernel backend

We added the operating system profiles windows11, linux6, and macos14 to the kernel backend in `engine/fps-backend-kernel` and documented them in the section [Operating system profiles](Transport#operating-system-profiles) of the Transport page. The profiles are YAML files under `profiles/` that `OsProfile` loads and validates. The backend applies the TTL, MSS, and window clamp of a profile per socket through three new `SocketOptions` fields, and each profile lists the SACK, timestamp, window scaling, and receive buffer sysctls that Linux offers only per network namespace. The limits table names every option that the backend cannot set per socket, among them the TCP option order and the exact SYN window. The capture test `tests/netns/profiles.sh` runs on the QA-01 harness with an MTU of 9000 and shows the TTL, MSS, and window scale of each profile in the SYN and the SYN-ACK, and a baseline session without a profile shows the kernel defaults. The new workflow `.github/workflows/trn.yml` runs it with sudo, and the new area file `mk/trn.mk` adds the targets `lint-trn`, `test-trn`, `build-trn-probe`, and `e2e-trn`. The crate now depends on `serde` and `serde_norway`, which the workspace already used. The evidence is `docs/handoff/TRN-03.md` on the branch `wp/TRN-03`.

## Shared page notes

The coordinator may apply the notes below.

1. [Testing](Testing) lists the make targets per area. It may add `lint-trn`, `test-trn`, and the root only `e2e-trn`, which needs `make build-trn-probe` first, and name `trn.yml` among the workstream workflows.
2. [Implementation Plan](Implementation-Plan) may mark TRN-03 as done after the merge. RLM-09 can read the `reference` section of each profile file for its transport behavior check.

## [2026-11-03] ingest | UI-00 Web UI stack decision

We proposed the web UI stack as decision record [D11](https://github.com/alrawi/FixingPointSystem/blob/main/docs/decisions/0011-web-ui-stack.md) with status Proposed and added it to the decision index. The record compares React 19 with Vite, Svelte 5 with SvelteKit 3 in static mode, and Vue 3.5 with Vite against license, bundle size, accessibility, OpenAPI 3.1 client generation, live charts, test tools, and maintenance health, with sources from the npm registry and project documentation. It proposes React 19 with Vite 8, TypeScript 6 in strict mode, React Aria Components, openapi-typescript with openapi-fetch, TanStack Query, uPlot, Vitest, and Playwright. We measured baseline bundles of 68.7 kB, 24.9 kB, and 12.8 kB gzip for React, Vue, and Svelte, and openapi-typescript generated types from `contracts/openapi/fps-api-v1.yaml` without warnings. `ui/docs/README.md` lists the stack and the rules that UI packages follow once the owner accepts the record. We created the component page [Web UI](Web-UI). The handoff is `docs/handoff/UI-00.md`, and the package waits for owner approval.

### Shared page notes

- Home and the sidebar should list [Web UI](Web-UI) under Engineering.
- The TypeScript section of [Coding Standards](Coding-Standards) says the stack is pending UI-00. Once the owner accepts D11, it should name React 19, Vite 8, and TypeScript 6 in strict mode and link the record.
- The specification decision table should gain a D11 row once the owner decides.

## [2026-11-03] ingest | ENG-04 Flow program interpreter

We filled the crate `engine/fps-interp/`, which runs one side of one TCP session from a compiled flow program over any `SessionIo`. It covers every v0.1 action except `spawn` and UDP behavior, the three `expect` stop rules with timeouts, `last`, fixed, uniform, exponential, lognormal, and Pareto delays, and the three close modes. `session_rng` derives each side's generator from the run seed and the session id without the low bit collision of bug #90. Every failure carries a reason of the metric catalog, a catalog action index, and an action type. The tests run client and server programs against each other over the in memory duplex, with one test for each of the nine failure reasons. We added the interpreter section to [Engine](Engine#the-flow-program-interpreter). The evidence is `docs/handoff/ENG-04.md` and the tests in `engine/fps-interp/tests/`.

## Shared page notes

- [Engine](Engine), crate table, `fps-interp` row. Change the contents to "The session interpreter, the `Opener` seam, `session_rng`, delay sampling, and failure reasons, see [The flow program interpreter](#the-flow-program-interpreter)" and the next package to "ENG-05 adds vectored fill writes, ENG-06 UDP, ENG-07 multi flow instances". We left the row alone because the brief asks for additions at the end of the page.
- [Coding Standards](Coding-Standards), the `session_rng` example. It still puts the session id at bit 2 and the seed in the high half, which avoids the collision but differs from `fps_interp::session_rng`, which also takes the side. Pointing the example at `fps_interp::session_rng` would keep one source of truth.
- Bug #90 asks for a fix in `engine/fps-flow/tests/common/mod.rs` as well, which belongs to the fps-flow paths, so the bug stays open for that file.
- Follow up for the ENG workstream. `send` has no timeout, so a peer that never reads blocks a session until the `stop` future fires. The contract defines no send timeout, and a write timeout in `Limits` would need a reason, for which `expect_timeout` is the closest catalog value.
- Follow up for the ENG workstream. The interpreter reports bytes and failures per side but not `transactions.*` or `sessions.response_time`, which ENG-10 can derive when it wires `fps-stats` into the runtime.

## [2026-11-03] ingest | CTL-04 Module registry

We added the package `controller/internal/registry/`, which keeps installed modules in a local directory with an `index.json` file and serves `listModules`, `installModule`, `getModule`, and `deleteModule` through a type that embeds `api.Unimplemented`. An install unpacks a tar archive or copies a directory, validates the manifest against `contracts/schemas/module-manifest.schema.json`, checks the SPDX license expression against a GPL-3.0 compatible allow list, checks the files that the manifest names, and records the module tree digest that plans carry. The example `http1` and `dns` modules install with the digests of `contracts/examples/plans/http_dns_smoke.json`, and manifests with unknown or incompatible licenses fail with a 422 problem whose finding names `/license`. `registry.Lookup` gives CTL-03 the manifest of a module by name and version, or the latest version. We added the module registry section to [Controller](Controller). The evidence is `docs/handoff/CTL-04.md` and the tests in `controller/internal/registry/`.

## Shared page notes

- [Home](Home), Controller row. Add "module registry" to the summary.
- [Testing](Testing), the CTL rows. `make test-ctl` now also runs the registry tests, including the check that the embedded manifest schema matches the contract and that the example module digests match the example plan.
- Follow up for the CTL workstream. The binary does not mount the registry yet. The package that wires the API into `controller/cmd/fps-controller` opens `registry.Open(<data dir>/modules, registry.Limits{})` and passes `registry.NewAPI(reg, logger)`, or a type that embeds it, to `api.New`. The controller configuration needs a data directory setting for that.
- Follow up for CTL-03. The configuration store resolves mix entries with `registry.Lookup` and `Registry.List`, which returns the scenario names of every installed module.
- Follow up for CTL-11 (signing). Archives are not signed yet, and `ModuleSummary.signed_by` stays empty until the signing package verifies archives before `Registry.Install`.

## [2026-11-03] ingest | ENG-02 Scenario loader and semantic checks

We brought the scenario loader in `engine/fps-flow` to parity with the semantic rules of `tools/contracts/validate.py`. Every `LoadError` now carries a typed `Location` with the file, the flow, the side, and the action path, and `Location::pointer` prints the same JSON pointer as the Python validator. The loader checks flows, `after`, `spawn`, `branch`, delays, datagram limits, the placement of `last`, and module calls against the manifest `functions` catalog, which the new `ModuleSet` and `ModuleContext` read. `Scenario::check` gives the contract verdict, and `Scenario::load` also rejects the features that the engine does not run yet. A shared fixture set under `engine/fps-flow/tests/fixtures/` with 43 scenarios feeds a Rust test and a Python test, and both reach every verdict in `verdicts.yaml`. We also fixed the session generator helper of the template tests for bug #90 and added a regression property. We described the design in [The scenario loader](Engine#the-scenario-loader) of [Engine](Engine). The evidence is `docs/handoff/ENG-02.md`, `engine/fps-flow/tests/fixtures.rs`, and `engine/fps-flow/tests/test_fixtures.py`.

## Shared page notes

- `mk/eng.mk`. Add `$(PYTHON) -m pytest -q engine/fps-flow/tests` to `test-eng`, so `make test` runs the Python half of the parity test. The new workflow `.github/workflows/eng.yml` already runs it in CI.
- [Testing](Testing), table of targets. `test-eng` then runs the loader parity fixtures in both languages.
- [Home](Home). ENG-02 is ready for review. The interpreter of ENG-04 and the WebAssembly loader of ENG-11 can call `Scenario::load_with` with a `ModuleContext` to check module calls before a run.
- Bug #90. The test helper `session_rng` in `engine/fps-flow/tests/common/mod.rs` now follows the Coding Standards example, and no other copy of the old construction remains in `engine/` or `spikes/`, so the bug can close after this pull request merges.

## [2026-11-03] ingest | CTL-06 Agent manager

We added the agent manager `controller/internal/agents`, the generated protocol package `controller/internal/agents/agentpb`, and the fake agents `controller/internal/fakeagent`, and an Agent manager section at the end of the [Controller](Controller) page. The manager serves `Register` and `Session` of `ControllerService`, keeps the inventory with enrollment, reservation, release, and heartbeat timeouts, and serves the `/v1/agents` operations as a type that embeds `api.Unimplemented`. The generator compiles `agent.proto` with protocompile and runs the pinned plugins through `go tool`, and a test keeps the generated files current. `TestThreeAgents` covers registration, reservation, release, and a missed heartbeat with three fake agents and a fake clock. The module `controller/go.mod` gained `google.golang.org/grpc`, `google.golang.org/protobuf`, and `github.com/bufbuild/protocompile`, two `tool` lines for the plugins, and newer indirect `golang.org/x` modules. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-06.md` on the branch `wp/CTL-06`.

## Shared page notes

The coordinator may apply four notes.

1. The Layout table of [Controller](Controller) can gain the rows `internal/agents/` with the purpose "Agent manager, Register and Session, inventory, and /v1/agents", and `internal/fakeagent/` with the purpose "Fake agents for controller tests".
2. [Testing](Testing) can name `controller/internal/fakeagent` as the fake for agent neighbors in controller component tests.
3. CTL-05 can move from its hand written plan types to `agentpb.Plan` in a follow up, since the controller now generates protobuf code.
4. [Home](Home) can mark CTL-06 as ready for review.

## [2026-11-03] ingest | CTL-03 Configuration store and validation

We added the package `controller/internal/store` and a Configuration store section at the end of the [Controller](Controller) page. It stores test configurations as canonical JSON in SQLite behind the interface `store.Repository`, using the pure Go driver `modernc.org/sqlite`, and serves `POST /v1/configs`, `GET /v1/configs/{id}`, and `POST /v1/configs/{id}:validate` through `store.Handler`, which embeds `api.Unimplemented`. Create accepts JSON and YAML and checks the body against `contracts/schemas/test-config.schema.json`, and a body that breaks the schema gets a 422 problem whose errors name each failing field with a JSON Pointer. Validate adds cross references, scenario references through `store.ModuleCatalog`, agent capacity through `store.AgentInventory`, and a dry run of the test compiler. Every example under `contracts/examples/tests/` stores and validates, and each fixture under `controller/internal/store/testdata/` fails at the field that its first line names. The module `controller/go.mod` gained `modernc.org/sqlite` v1.46.1, `github.com/santhosh-tekuri/jsonschema/v6` v6.0.2, and a direct `golang.org/x/text`, and its go directive now reads `go 1.24.0`. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-03.md` on the branch `wp/CTL-03`.

## Shared page notes

The coordinator may apply five notes.

1. The Layout table of [Controller](Controller) can gain the row `internal/store/` with the purpose "Stores and validates test configurations and serves the /v1/configs operations".
2. The controller command does not mount the REST layer yet. When a package wires it, `cmd/fps-controller` opens the store with `store.Open(ctx, path)`, builds `store.NewHandler(repo, store.Options{Modules: registry, Agents: agents, Logger: logger})`, and passes the handler to `api.New`. The configuration file then needs a key for the database path, such as `store_path`, in `internal/app`. Until CTL-04 and CTL-06 land, `Modules` and `Agents` stay nil, and the validate report says that it skipped those checks. The registry and the agent manager satisfy the interfaces with the methods `Scenarios(ctx) ([]compiler.Scenario, error)` and `AvailableAgents(ctx) ([]compiler.Agent, error)`, or through small adapters in the command.
3. The workflow `.github/workflows/controller.yml` does not run on changes under `contracts/`, so a schema change alone does not run the test that compares the embedded copy in `controller/internal/store/schema/` with the contract. Adding `contracts/schemas/**` to its paths would close that gap.
4. CTL-04 and CTL-06 also change `controller/go.mod`. Our additions are the three `require` lines above, the indirect lines of the SQLite driver (`modernc.org/libc`, `mathutil`, `memory`, `github.com/dustin/go-humanize`, `github.com/ncruces/go-strftime`, `github.com/remyoudompheng/bigfft`, `github.com/mattn/go-isatty`, `golang.org/x/exp`, `golang.org/x/sys`), upgrades of `golang.org/x/mod`, `sync`, and `tools`, and the go directive `go 1.24.0`. The merge train resolves a conflict there with `go mod tidy`.
5. [Testing](Testing) can list `controller/internal/store/testdata/invalid/` and `unresolved/` as the fixtures of the configuration validation, and [Home](Home) can mark CTL-03 as ready for review.

## [2026-11-03] ingest | HST-02 Kernel port setup

We added kernel port setup to the crate `fps-hosts` and a section on it at the end of the [Hosts](Hosts) page. Setup moves a test interface into the namespace `fps-port-<name>`, applies a per namespace sysctl profile, adds an optional VLAN subinterface and interface address, adds `local` routes that cover exactly the addresses of the slice, and adds the default route through the gateway. It refuses any interface that looks like a management interface before it changes anything. We drive iproute2 through a narrow command wrapper instead of the `rtnetlink` crate, because namespace work needs unsafe code that the crate forbids, and the page records the reasons. An integration test in the QA-01 harness opens 20,000 TCP sessions from 20,000 pool addresses, and every test checks that teardown leaves no namespace, route, or link behind. The new file `mk/hst.mk` adds the root target `e2e-hst`, and the workflow `.github/workflows/hst.yml` runs it as root. The evidence is `make e2e-hst` and `docs/handoff/HST-02.md` on the branch `wp/HST-02`.

### Shared page notes

- [Testing](Testing) could add the row `e2e-hst` to the target table, which runs the kernel port integration tests in the namespace harness and needs root.
- [Home](Home) and the sidebar already link the Hosts page, so no link change is needed.
- AGT packages that start the kernel backend can call `fps_hosts::port::setup` once per port and run their sockets in the returned namespace, and `FakeIp` serves their component tests.

## [2026-11-03] ingest | CTL-10 Capabilities endpoint

We added `controller/internal/api/capabilities.go` and its test, and a Capabilities endpoint section at the end of the [Controller](Controller) page. The type `CapabilitiesAPI` serves `GET /v1/capabilities` with the engine API version 0.2.0, the REST contract version, the union of the agent backends, the agents, and the modules. It reads the two interfaces `ModuleLister` and `AgentInventory`, which the same file defines, so `internal/api` imports neither the registry nor the agent manager. `TestContractCapabilities` serves two fake agents and two modules and validates the response against the OpenAPI document with the existing contract loader. No dependency changed. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-10.md` on the branch `wp/CTL-10`.

## Shared page notes

The coordinator may apply three notes.

1. Follow up #102 can name the two adapters that the binary needs, which are a `ModuleLister` over `Registry.List` and an `AgentInventory` over `Manager.List` that keeps every backend of the latest registration.
2. [Testing](Testing) can name the capabilities contract test in the `test-ctl` row next to the REST layer contract test.
3. [Home](Home) can mark CTL-10 as ready for review.

## [2026-11-03] ingest | ENG-06 UDP datagram sessions

We added the `DatagramIo` trait, its async helpers, and the in memory `datagram_pair` to `engine/fps-io/`, and UDP sessions to `engine/fps-interp/` with `DatagramOpener`, `Session::run_datagram_program`, `Session::open_datagram`, `Session::run_datagram`, and `Session::set_max_datagram`. Each `send` writes one datagram, each `expect` reads and consumes exactly one datagram that also becomes `last`, an oversized datagram fails with reason `pattern_mismatch`, and `close` releases the socket. The DNS lookup example of the contract passes over the in memory pair, and the datagram limit and the timeouts have tests. Existing public items are unchanged, and the additions are new items plus two new `FailureKind` variants. We added the section [UDP datagram sessions](Engine#udp-datagram-sessions) to the Engine page. The evidence is `docs/handoff/ENG-06.md` and the tests in `engine/fps-interp/tests/datagrams.rs` and `engine/fps-io/tests/datagram.rs`.

## Shared page notes

- [Engine](Engine), crate table. The `fps-io` row can add "and the `DatagramIo` seam with the in memory `datagram_pair`", and the `fps-interp` row can drop ENG-06 from its next packages and mention UDP sessions, see [UDP datagram sessions](Engine#udp-datagram-sessions).
- [Engine](Engine), the SessionIo seam section. It can point to the new section for UDP flows.
- Follow up for the ENG workstream, in the `fps-flow` paths. `Op::Expect` drops the per action `max_datagram` of the contract, so the interpreter applies one limit per side through `Session::set_max_datagram`. Carrying the field in `Op::Expect` would let the interpreter honor each action, and it would change a public enum of `fps-flow`.
- Follow up for ENG-10. The runtime picks `run_program` or `run_datagram_program` from `Flow::l4`, and it calls `set_max_datagram` when a scenario sets a side wide limit.
- `FailureKind` gained `DatagramTooLarge` and `DatagramMismatch`. A downstream `match` over `FailureKind` without a wildcard arm needs the two arms.

## [2026-11-03] ingest | ENG-10 Worker runtime

We added the crate `fps-runtime` and the section [The worker runtime](Engine#the-worker-runtime) at the end of the [Engine](Engine) page. The runtime runs one single threaded Tokio runtime per worker thread with optional core pinning through `core_affinity`, keeps a shared nothing session model, backs the `fps-sched` clock with the Tokio timer, and sends one cumulative statistics snapshot per worker and second to a collector. A stop lets open sessions finish within the ramp down time and resets the rest, and an abort resets every session at once. A loopback test drives the http1 `web_get` example at a fixed rate with client and server workers and checks that both sides report matching counters. The evidence is `cargo test -p fps-runtime` and `docs/handoff/ENG-10.md` on the branch `wp/ENG-10`.

### Shared page notes

- [Engine](Engine) could add the row `fps-runtime` to the crate table, with the contents "Worker threads, optional core pinning, the Tokio clock of the scheduler, statistics snapshots, stop and abort" and the next package AGT-01, which builds a `RuntimeConfig` from the agent plan.
- [Testing](Testing) could name `fps-runtime` among the crates of `test-eng`, which picks it up without an edit to `mk/eng.mk`.
- The session metrics of `contracts/metrics/catalog.yaml` carry no `side` label, so an agent that runs client and server workers of one flow must keep the two sides apart. The collector merges per side today, and a CON package could decide whether the catalog needs the label.

## [2026-11-03] ingest | MOD-01 HTTP/1.1 module

We added the `http1` module under `modules/http1/` and the new component page [Modules](Modules). The native crate `fps-module-http1` implements `http1.request` and `http1.response` behind the `TemplateFn` trait of `fps-flow`, as decision D10 allows, and the manifest lists both under `functions` with contract v0.2. Six scenarios cover a single fetch, keepalive browsing with a chunked page, length delimited and chunked uploads, and HTTP/1.0 with and without keepalive, all with synthetic content. The tests validate the module, run client and server against each other over the in memory duplex, compare golden byte transcripts at seed 42, and compare the native catalog with the manifest. The example `fixture_peer` runs every scenario over the kernel TCP backend in the QA-01 harness, and nDPI classifies 120 of 120 fixture sessions as HTTP with no tshark parser errors. The new file `mk/mod-http1.mk` adds `lint-mod-http1`, `test-mod-http1`, and `e2e-mod-http1`, and `.github/workflows/mod-http1.yml` runs them. The evidence is `make lint-mod-http1 test-mod-http1`, `sudo make e2e-mod-http1`, and `docs/handoff/MOD-01.md` on the branch `wp/MOD-01`.

### Shared page notes

- [Home](Home) and the sidebar could link the new [Modules](Modules) page.
- [Testing](Testing) says that `validate.py --modules modules/<name>` passes, but the validator treats each subdirectory of the given directory as a module. Either the sentence or the validator should change, for example by accepting a directory that holds a `manifest.yaml`. Until then `lint-mod-http1` validates through a parent directory that links to the module.
- [Testing](Testing) could add the rows `test-mod-http1` and `e2e-mod-http1` to the target table. The second one needs root.
- The root `.gitignore` ignores `*.pcapng` except under `contracts/examples`, so the fixture was added with `git add -f`. An OPS change could add `!modules/*/fixtures/*.pcapng`.
- MOD-02 can copy `native/examples/fixture_peer.rs` and `fixtures/capture.sh` to record its fixture before the agent runs plans.

## [2026-11-03] ingest | UI-01 Web UI skeleton

We created the web UI project in `ui/` with the stack of decision D11 and added the section UI skeleton at the end of the [Web UI](Web-UI) page. The project holds a client generated from the OpenAPI contract with a currency check, a `fetch()` reader for the metrics event stream, token sign in, an accessible layout, a capabilities view, and a mock server built from the contract examples. Every version is pinned and `ui/package-lock.json` locks the tree, and a license check fails on any license outside a GPL-3.0 compatible allow list. The new file `mk/ui.mk` adds the root targets `lint-ui` and `test-ui` and the browser target `e2e-ui`, and the workflow `.github/workflows/ui.yml` runs them. We corrected the claim on the Web UI page that D11 still waits for owner approval. The evidence is `make lint-ui test-ui e2e-ui` and `docs/handoff/UI-01.md` on the branch `wp/UI-01`.

### Shared page notes

- [Testing](Testing) could add the rows `lint-ui`, `test-ui`, and `e2e-ui` to the target table. `e2e-ui` needs a Playwright browser and stays out of `make e2e`.
- [Coding Standards](Coding-Standards) could name the mock server in `ui/mock/` and the client currency check `npm run check:api` in its TypeScript section.
- [Home](Home) and the sidebar could link the [Web UI](Web-UI) page if they do not yet.
- Decision D11 names Prism for the mock API. UI-01 uses a local `node:http` server with Ajv contract tests instead, and the owner may want the record to note this.

## [2026-11-03] ingest | CTL-07 Run orchestrator

We added the run orchestrator `controller/internal/runs` and a Run orchestrator section at the end of the [Controller](Controller) page. The package holds the run state machine with its transition table, the orchestrator that reserves agents, compiles plans, and sends the prepare, start, and stop commands, and the REST type `runs.API` that serves `POST /v1/runs`, `GET /v1/runs/{id}`, and `POST /v1/runs/{id}:stop` and embeds `api.Unimplemented`. An agent that fails, crashes, or misses heartbeats during a run marks the run degraded, and the session failure ratio against the criteria decides whether the run completes or fails. The orchestrator reaches the store, the compiler, the scenario catalog, and the agent manager through interfaces. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-07.md` on the branch `wp/CTL-07`.

## Shared page notes

The coordinator may apply four notes.

1. The Layout table of [Controller](Controller) can gain the row `internal/runs/` with the purpose "Run state machine, orchestrator, and the run operations of /v1/runs".
2. The controller binary does not build the orchestrator yet. A wiring package can create it with the store, the agent manager, and a registry backed `runs.Catalog`, set `agents.Config.Observer` to `Orchestrator.Observe`, and mount `runs.API` next to the other operations.
3. CTL-08 and CTL-09 can read the totals and the verdict of `runs.Run` and replace `Config.Evaluator` with the full criteria evaluation.
4. [Home](Home) can mark CTL-07 as ready for review.

## [2026-11-03] ingest | UI-02 Module library view

We added the module list view and the module detail view to the web UI and a Module library section at the end of the [Web UI](Web-UI) page. The list view at `/modules` shows every installed module and links each one to its detail view at `/modules/{name}/{version}`, which shows the manifest fields, the license and provenance, the scenarios, the parameters, and the template functions. The client follows `next_page_token` across pages, the query cache retries only errors that may heal, and the mock server gained paging and fault injection for module lists. The evidence is `make lint-ui test-ui`, `make e2e-ui`, and `docs/handoff/UI-02.md` on the branch `wp/UI-02`.

## Shared page notes

The coordinator may apply two notes.

1. [Home](Home) can mark UI-02 as ready for review.
2. [Testing](Testing) can note that the UI component tests start one mock server per test when a test needs an empty registry or an injected fault.

## [2026-11-03] ingest | MOD-02 DNS module

We added the `dns` module under `modules/dns/` and a section on it at the end of the component page [Modules](Modules). The native crate `fps-module-dns` implements `dns.query`, `dns.answer_ip`, `dns.response`, and `dns.tcp_length` behind the `TemplateFn` trait of `fps-flow`, with an RFC 1035 codec and a zone file parser, and the manifest lists the four functions under `functions` with contract v0.2. The server answers A, AAAA, CNAME, MX, and TXT queries from `zones/example.test.zone`, truncates UDP answers above 512 bytes, and the scenario `tcp_fallback` repeats a truncated query over TCP. Seven scenarios run over UDP sessions of ENG-06 and one TCP flow. The tests validate the module, run client and server against each other over the in memory datagram pair and duplex, compare golden transcripts at seed 42, and compare the native catalog with the manifest. The example `fixture_peer` records 160 sessions in the QA-01 harness, and nDPI classifies 160 of 160 as DNS with no tshark parser errors. The new file `mk/mod-dns.mk` adds `lint-mod-dns`, `test-mod-dns`, and `e2e-mod-dns`, and `.github/workflows/mod-dns.yml` runs them. The evidence is `make lint-mod-dns test-mod-dns`, `sudo make e2e-mod-dns`, and `docs/handoff/MOD-02.md` on the branch `wp/MOD-02`.

### Shared page notes

- The module table near the top of [Modules](Modules) could gain the row for `dns`, with the crate `fps-module-dns`, the seven scenarios, and the fixture result of 160 sessions with nDPI ratio 1.0 for DNS. We left the table unchanged and added our section at the end of the page.
- [Testing](Testing) could add the rows `lint-mod-dns`, `test-mod-dns`, and `e2e-mod-dns` to the target table. The last one needs root.
- `fixture_peer` of the dns module runs UDP flows over Tokio UDP sockets. When TRN-02 merges, a later package can switch it to the kernel UDP backend.
- A test configuration cannot name a zone file yet. A later contract change could add a module setting for it, which `Dns::new` already accepts.

## [2026-11-03] ingest | CTL-17 Controller binary wiring

We wired every controller package into `fps-controller` and added a Binary wiring section at the end of the [Controller](Controller) page. The new package `controller/internal/wiring` opens the configuration store and the module registry, creates the agent manager and the run orchestrator, adapts the registry and the agent manager to the catalog and inventory interfaces of the store, the orchestrator, and the capabilities endpoint, and combines every REST handler into the one `api.ServerInterface` that `api.New` mounts. The binary serves the REST API and the agent gRPC service side by side and shuts both down on SIGINT or SIGTERM. The configuration gained `tokens` with scopes and token files, `data_dir`, `store_path`, `grpc_listen`, and `agent_auto_enroll`, and the flags `-data-dir` and `-grpc-listen`. An end to end test builds the binary, registers a fake agent over gRPC, installs and lists the example modules, stores and validates a configuration, starts and stops a run over REST, and checks persistence after a restart. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-17.md` on the branch `wp/CTL-17`. This package closes the gap that follow up #102 raised.

## Shared page notes

The coordinator may apply six notes.

1. The Layout table of [Controller](Controller) can gain the row `internal/wiring/` with the purpose "Builds the controller from its packages, the registry and agent adapters, and the combined REST server", and the sentence above the table can say that the module has more than two packages.
2. Three earlier sections of [Controller](Controller) are stale. Running the binary can list the flags `-grpc-listen` and `-data-dir`, Configuration file can point to the new keys in Binary wiring, and the sentence in Tokens and scopes that says the binary does not mount the API yet can go. The sentence in Capabilities endpoint about follow up #102 can say that `internal/wiring` holds the two adapters.
3. Hook for CTL-08. `cmd/fps-controller/main.go` marks the place in `serve`, before `ctl.Mount(a)`, where the metrics package joins with `ctl.SetMetrics(handler)`, `ctl.Observe(observer)`, and `a.Handle("GET /metrics", promHandler)`. When CTL-08 merges first or in the same train, the coordinator or a follow up adds those three lines. `wiring.MetricsHandler` names the two methods that the handler needs.
4. The workflow `.github/workflows/controller.yml` does not run on changes under `contracts/examples/**`, and the end to end test installs `contracts/examples/modules/` and stores `contracts/examples/tests/http_smoke.yaml`. Adding that path would let an example change run the test.
5. [Testing](Testing), the CTL rows. `make test-ctl` now also runs `TestEndToEnd` in `controller/cmd/fps-controller`, which builds the binary and drives it with a fake agent over real sockets, and `TestServerRoutesEveryOperation` in `controller/internal/wiring`.
6. [Home](Home) can mark CTL-17 as ready for review. QA-04 (Gate 1) now has a controller binary that serves the API and the agent service.

## [2026-11-03] ingest | CTL-08 Metrics aggregation and streaming

We added the metrics package `controller/internal/metrics` and a Metrics aggregation section at the end of the [Controller](Controller) page. The aggregator keeps the newest series of every agent and worker of a run, merges counters, gauges, and HDR histograms, recomputes derived ratios, and records the six views once per second. The type `metrics.API` embeds `api.Unimplemented` and serves `GET /v1/runs/{id}/metrics` with views and windows and `GET /v1/runs/{id}/metrics:stream` as Server Sent Events, and `metrics.Prometheus` serves `/metrics`. Counters equal the sums of fake agent snapshots, and the histogram merge matches a reference merge that `engine/fps-stats` wrote. The evidence is `make lint-ctl test-ctl` and `docs/handoff/CTL-08.md` on the branch `wp/CTL-08`.

## Shared page notes

The coordinator may apply five notes.

1. The Layout table of [Controller](Controller) can gain the row `internal/metrics/` with the purpose "Snapshot aggregation, the metrics views and stream, and Prometheus exposition".
2. CTL-17 can wire the package. It creates one `metrics.New(metrics.Config{Clock: clock, Logger: logger})`, calls `Aggregator.Observe` from `agents.Config.Observer` next to `Orchestrator.Observe`, embeds `metrics.NewAPI(agg, orchestrator)` with the other operation sets, and mounts `metrics.NewPrometheus(agg)` at `GET /metrics`.
3. The final snapshot that a `StopResult` carries reaches only the orchestrator. Once a hook exists in `internal/runs`, it can pass that snapshot to `Aggregator.Add`, which today misses at most the last counter interval of a stopped agent.
4. The OpenAPI document does not list `/metrics`, and the generated `MetricSample` holds float32 values. A contract change could add the endpoint and give `values` the format double, after which the package can use the generated type.
5. CTL-09 can read `Aggregator.Totals`, which aggregates every metric over every label with histogram statistics under `<metric>.<stat>`, as test criteria name them. [Home](Home) can mark CTL-08 as ready for review.

## [2026-11-03] ingest | ENG-05 Vectored writes for fill bodies

We made `send` in `engine/fps-interp/` write large `fill()` bodies as vectored writes from the shared filler, which closes Gate 0 carry over item 1. The new public items are `Template::render_parts`, `Part`, and `Filler::as_bytes` in `fps-flow`, and `VECTORED_FILL_MIN` in `fps-interp`. No existing public item changed. The bytes on the wire and the generator draws equal those of the copying render for the same seed, which unit, component, and property tests check. The criterion benchmark `engine/fps-interp/benches/bulk.rs` repeats the S1 bulk workload, and its paired mode recorded `bench/baselines/fps-interp-bulk-container.json`, where the interpreter reaches 1.17 times the hand written session rate on the same host, against 0.77 for the copying send path. We added the section [Vectored writes for fill bodies](Engine#vectored-writes-for-fill-bodies) to the Engine page. The evidence is `docs/handoff/ENG-05.md`, pull request #115, and the tests in `engine/fps-interp/tests/vectored.rs`.

## Shared page notes

- Path exception for the coordinator. `render_parts`, `Part`, and `Filler::as_bytes` live in `engine/fps-flow/src/template.rs` with tests in `engine/fps-flow/src/template/tests.rs`, outside the catalog paths of ENG-05, because the template segments are private to `fps-flow` and the interpreter cannot find `fill()` bodies without them. The change only adds items. The baseline file `bench/baselines/fps-interp-bulk-container.json` is also outside the catalog paths, as the package deliverable asks.
- [Engine](Engine), crate table. The `fps-interp` row can drop ENG-05 from its next packages and mention vectored fill writes, see [Vectored writes for fill bodies](Engine#vectored-writes-for-fill-bodies).
- `bench/README.md`, Recorded baselines table. Add the row `baselines/fps-interp-bulk-container.json`, suite `fps-interp-bulk`, host 2 vCPU Firecracker microVM, Intel Xeon at 2.30 GHz, Linux 6.18.44, source `FPS_BENCH_OUT=<file> cargo bench -p fps-interp --bench bulk` of 2026-11-03. The suite writes fps-bench/v1 itself, so it needs no adapter in `bench/`.
- [Testing](Testing), Performance level. It can name `cargo bench -p fps-interp --bench bulk` as the engine bulk benchmark.
- Gate 0 report, carry over item 1 is done, and item 3 still applies to the bulk run.
- Follow up for the ENG workstream. A `fill()` inside a module call argument, such as `http1.response(body=fill(n))`, is still copied, because the module function receives the bytes. A module seam that accepts filler parts would remove that copy.

## [2026-11-03] ingest | TRN-02 Kernel UDP backend

We added kernel UDP sessions to `engine/fps-backend-kernel` and documented them in the section [Kernel UDP backend](Transport#kernel-udp-backend) of the Transport page. `KernelDatagram` implements `DatagramIo` over a connected UDP socket. `Connector::connect_datagram` binds a pool source address within the configured port range and connects to the peer, and `KernelDatagramListener` binds a pool address and opens one connected session socket per peer in a reuse port group, with the first datagram queued in user space. Server sessions hand datagrams of other peers that reach their socket before the connect back to the listener, which we found necessary when the first acceptance runs lost requests. A pending receive also waits on the error readiness of the socket, so ICMP port unreachable reaches the interpreter as `ConnectionRefused`. `DatagramConnectOpener` and `DatagramAcceptOpener` implement `DatagramOpener` for the interpreter. The loopback test exchanges 10,000 request and response pairs from 100 source addresses in 127.0.0.0/8 in about half a second, and the DNS lookup example of the contract runs through the interpreter over kernel sockets. The crate now depends on `fps-interp`, and its tests on `fps-flow`, both inside the workspace, so `Cargo.lock` changed. The one new `unsafe` block casts the receive buffer for `socket2` inside the existing module `sys`. The evidence is `docs/handoff/TRN-02.md` on the branch `wp/TRN-02`.

## Shared page notes

The coordinator may apply the notes below.

1. [Engine](Engine) says in the section on the DatagramIo seam that TRN-04 implements the trait over kernel UDP sockets. TRN-02 did, so the sentence may name TRN-02 and link [Kernel UDP backend](Transport#kernel-udp-backend). The crate table rows of `fps-io` and `fps-backend-kernel` may drop the note that TRN-02 adds UDP.
2. [Engine](Engine) says that `fps-backend-kernel` has one allowed `setsockopt` module. The module now also casts the receive buffer of UDP sessions, so the sentence may say one allowed socket module.
3. [Implementation Plan](Implementation-Plan) may mark TRN-02 as done after the merge. The runtime can wire UDP flows with the two openers, which a later ENG or AGT package may pick up.

## [2026-11-03] plan | Batch 3 merged

The owner merged the ten batch 3 packages, CON-06, ENG-03, ENG-08, ENG-09, TRN-01, HST-01, CTL-02, CTL-05, RLM-02, and OPS-04, through the merge train. CON-06 merged with its `buf breaking` step red as a one time owner exception, because protocol 0.1.0 never shipped. We applied the shared page notes of the batch to Home, the sidebar, Implementation Plan, Engine, Controller, Testing, Project Board Setup, and Coding Standards. The Coding Standards `session_rng` example now keeps the session id above the two state bits that `Pcg64Mcg` forces, which bug #90 reported. The AGT-02 and CTL-06 deliverables now describe the agent initiated session stream. A new component page now counts as linked when its log entry links it, so packages no longer edit Home for that reason.

## [2026-11-03] ingest | bug-119 Metrics API and /metrics in the controller binary

We fixed bug #119 and added a Metrics in the binary section at the end of the [Controller](Controller) page. The binary `fps-controller` now creates one `metrics.Aggregator`, adds `Aggregator.Observe` to the agent manager observers with `Controller.Observe`, routes the run metrics and the metrics stream to `metrics.NewAPI(agg, ctl.Runs)` with `Controller.SetMetrics`, and serves `metrics.NewPrometheus(agg)` at `GET /metrics` without a token. `TestEndToEnd` sends a snapshot from the fake agent during the run and finds its count in `GET /v1/runs/{id}/metrics` and in `GET /metrics`. The evidence is `make lint-ctl test-ctl` and `docs/handoff/bug-119.md` on the branch `bug/119`.

## Shared page notes

The coordinator may apply three notes.

1. In the Binary wiring section of [Controller](Controller), the routing table row for `GET /v1/runs/{id}/metrics` and `:stream` can name `metrics.API` in place of "or 501", and the subsection Hook for run metrics can point to the section Metrics in the binary, because the hook comment is gone.
2. The end to end step list in Binary wiring can gain the metrics step between steps 8 and 9, which reads a fake agent snapshot from the run metrics and from `GET /metrics`.
3. Shared page note 2 of the CTL-08 ingest entry is done, and note 3 of that entry still holds, because the final snapshot of a `StopResult` reaches only the orchestrator.

## [2026-11-03] ingest | CTL-09 Criteria evaluation and reports

We added `controller/internal/report` and documented it in the section [Criteria and reports](Controller#criteria-and-reports) of the Controller page. The `Evaluator` derives every catalog formula from the merged counters, applies the six operators of the test configuration schema, and gives every criterion the result pass, fail, missing, or invalid with a reason. `Evaluator.RunEvaluator` supplies the `runs.Evaluator` that CTL-07 left open. The type `report.API` wraps `api.Unimplemented` and serves `GET /v1/runs/{id}/report` in JSON, which follows the `RunReport` schema, and in CSV. Golden reports in `controller/internal/report/testdata/` cover a passing run, a run with failing criteria, and a degraded run. The package changes no contract and adds no dependency. The evidence is `docs/handoff/CTL-09.md` on the branch `wp/CTL-09`.

## Shared page notes

The coordinator may apply the notes below.

1. Wiring in `controller/internal/wiring` and `controller/cmd/fps-controller`, which this package may not edit. The orchestrator is created in `wiring.New` before the aggregator, so the evaluator uses the embedded catalog. The one line is `Evaluator: ev.RunEvaluator(),` in the `runs.Config` literal of `internal/wiring/controller.go`, after `ev, err := report.NewEvaluator(nil)`. The report handler needs the aggregator that `mountMetrics` in `cmd/fps-controller/main.go` creates since bug 119, so it joins there as `report.NewAPI(ev, ctl.Runs, agg)` through a hook such as `SetMetrics`. In `wiring.Server` the method `GetRunReport` of `pending` then forwards to that handler, and `TestServerRoutesEveryOperation` expects six pending operations instead of seven once a handler is set. The Controller page table of the combined server may then name `report.API` for `getRunReport`.
2. [Testing](Testing) may add the report goldens in `controller/internal/report/testdata/` to the `test-ctl` row.
3. [Implementation Plan](Implementation-Plan) may mark CTL-09 as done after the merge.
4. A follow up for CTL may add the run id to `runs.Outcome`, so that the evaluator reads the aggregator when a run stops and decides histogram criteria such as `sessions.response_time.p99` in the run state as the report already does.

## [2026-11-03] ingest | ENG-07 Multi flow scenario instances

We added `ScenarioInstance` to `engine/fps-interp/`, which runs all flows of one scenario with `after` ordering, `spawn`, and shared scenario variables, and fails the instance when any flow fails, a spawned flow included. The new public items in `fps-interp` are `ScenarioInstance`, `FlowEnv`, `FlowState`, `InstanceConfig`, `InstanceError`, `SideRecord`, `Sides`, `SpawnQueue`, `SpawnRequest`, and `Session::set_spawn_queue`. No existing public item of `fps-interp` changed. We added the section [Scenario instances](Engine#scenario-instances) to the [Engine](Engine) page. The evidence is `docs/handoff/ENG-07.md`, pull request #120, and the tests in `engine/fps-interp/tests/instances.rs`.

## Shared page notes

- Path exception for the coordinator. `engine/fps-flow/src/program.rs` and `engine/fps-flow/src/lib.rs` changed outside the catalog paths of ENG-07, because the compiled programs dropped `spawn` and the `after` and `spawned` fields of a flow. The change only adds items, which are `Op::Spawn`, the fields `Flow::after` and `Flow::spawned`, and `Scenario::parse_instance` and `Scenario::load_instance`. `Scenario::parse` and `Scenario::load` behave as before. No code outside `fps-flow` and `fps-interp` matches on `Op` or builds a `Flow`.
- [Engine](Engine), crate table. The `fps-interp` row can replace "ENG-07 adds multi flow instances" with a link to [Scenario instances](Engine#scenario-instances), and the sentence on `Scenario::load` in the loader section can mention `Scenario::parse_instance`.
- Contract follow up for a CON package. The contract names no rule for the other flows of an instance after a failure. We chose to fail fast, and the rule could join the flow program semantics of `contracts/README.md`.

## [2026-11-03] ingest | AGT-01 Standalone agent mode

We added `fps-agent run --plan FILE --modules DIR` to `engine/fps-agent` and documented it on the new component page [Agent](Agent). The command reads a plan in the canonical JSON mapping, loads each module from `DIR/<name>` after checking its manifest version and its tree digest, checks and compiles every scenario source, registers the native functions of `http1` and `dns` when the manifest catalog equals the crate catalog, and runs the workers. TCP flows run on `fps-runtime`, and UDP flows run on agent worker threads with the datagram openers of `fps-backend-kernel`, because the runtime has no UDP worker yet. The process prints one aggregate `CounterSnapshot` per second as a JSON line, evaluates the plan criteria from the end of the warmup, and exits with 0 for pass, 1 for fail, and 2 for any error. The options `--side client` and `--side server` split the two sides across processes. The example plan `http_dns_smoke.json` ran unchanged in the QA-01 harness with 38,107 successful sessions of both modules on both arms. The example manifests list other function catalogs than the first party crates, so the example modules run without native functions, which their scenarios do not call. The crate now depends on the engine crates, the two native module crates, `serde`, `serde_json`, `hdrhistogram`, `rand`, `core_affinity`, `tokio`, and the new crate `sha2`, so `Cargo.lock` changed. The evidence is `docs/handoff/AGT-01.md` on the branch `wp/AGT-01`.

## Shared page notes

The coordinator may apply the notes below.

1. [Home](Home) and the sidebar may link the new page [Agent](Agent).
2. [Testing](Testing) may extend the `test-agt` row with the standalone mode component tests in `engine/fps-agent/tests/standalone.rs`, and add the row `e2e-agt`, which runs `engine/fps-agent/tests/netns_smoke.sh` as root in the QA-01 harness through the workflow `agt.yml`.
3. [Implementation Plan](Implementation-Plan) may mark AGT-01 as done after the merge, and may move the AGT-03 paragraph to [Agent](Agent).
4. [Engine](Engine) may note that `fps-runtime` runs TCP flows only and that the standalone mode runs UDP flows with its own workers in `engine/fps-agent/src/udp.rs`. A later ENG package may move that worker into the runtime, after which the agent drops it.
5. The example manifests in `contracts/examples/modules/` list older function catalogs than `modules/http1` and `modules/dns`. A CON package may align them, so the example plan runs with native functions.

## [2026-11-03] ingest | bug-124 Criteria evaluator and run reports in the controller binary

We fixed bug #124 and added a section [Reports in the binary](Controller#reports-in-the-binary) at the end of the [Controller](Controller) page. `wiring.New` now creates the CTL-09 evaluator with `report.NewEvaluator(nil)`, exposes it as `Controller.Evaluator`, and passes `Evaluator.RunEvaluator()` to the run orchestrator. `wiring.Server` forwards `getRunReport` to a `ReportHandler`, which defaults to `report.NewAPI(ev, ctl.Runs, nil)`, and the new hook `Controller.SetReport` lets `mountMetrics` in the binary replace it with `report.NewAPI(ctl.Evaluator, ctl.Runs, agg)`. `TestEndToEnd` fetches the JSON and CSV report after the run stops and checks the results of two criteria, one of which only the CTL-09 evaluator can decide. The evidence is `make lint-ctl test-ctl` and `docs/handoff/bug-124.md` on the branch `bug/124`. The fix changes no contract and adds no dependency.

## Shared page notes

The coordinator may apply the notes below.

1. In the Binary wiring section of [Controller](Controller), the routing table row for `listRuns`, captures, and `getRunReport` can drop `getRunReport` and gain a row that names the `ReportHandler` of `Controller.SetReport`, which defaults to `report.API`. The sentence on `TestServerRoutesEveryOperation` can say six pending operations in place of seven.
2. Shared page note 1 of the CTL-09 ingest entry is done.
3. Note 4 of the CTL-09 ingest entry still holds. The run state verdict comes from the unlabeled totals of the orchestrator, so a histogram criterion such as `sessions.response_time.p99` reads missing in `GET /v1/runs/{id}` while the report decides it from the aggregator.

## [2026-11-03] ingest | RLM-03 Module realism CI job

We added the `realism` workflow, which records a fresh capture of every native module that a pull request touches in the QA-01 namespace harness, scores it with nDPI, tshark, and Zeek, fails on a failed conformance or parser error check, and uploads the capture and the realism report as a workflow artifact. A negative control job breaks the http1 request line and requires the run to fail. We added the module selection as `python3 -m realism modules` and described the job in a new section of [Realism](Realism). The evidence is `docs/handoff/RLM-03.md`, the tests in `realism/tests/test_modules.py`, and the workflow runs of the pull request.

### Shared page notes

- [Testing](Testing) can list the new end to end target `e2e-rlm-modules`, which records and scores every native module as root.
- The plan entry of RLM-03 names `.github/workflows/realism.yml`, and the rlm area already has `rlm.yml`. We kept the module job in `realism.yml`, because its triggers cover `modules/**` and the job is slower than the unit tests of `rlm.yml`.
- A new native module joins the job when it ships `native/Cargo.toml`, `fixtures/capture.sh`, and `fixtures/expected.yaml`, and its capture script follows the interface of the http1 and dns scripts. The module template page can say so.

## [2026-11-03] ingest | AGT-02 Agent gRPC service

We added the controller session to `engine/fps-agent` and documented it in the section Controller session of [Agent](Agent). The command `fps-agent connect --controller URI --agent-id ID --modules DIR` dials the controller, calls `Register` with the detected capabilities and the installed modules, opens the `Session` stream, and serves `prepare`, `start`, and `stop` with the state machine of `contracts/README.md`. The agent serves no gRPC service, as CON-06 decided. It sends heartbeats, command results, and one aggregate counter snapshot per counter interval, dials again with exponential backoff after a lost connection, and aborts its run and releases the plan when the controller stays silent for the heartbeat timeout. The run path of the standalone mode now has three steps, `run::prepare`, `Prepared::start`, and `Active`, which both modes use. `build.rs` generates the messages and stubs of `agent.proto` with `protox` and `tonic-prost-build`, so the build needs no `protoc`. The component tests in `tests/session.rs` drive the agent from an in process fake controller, and the script `tests/controller_e2e.sh` runs the real `fps-controller` against the real agent through a loopback run to `completed` with a passed verdict. The crate gained the dependencies `tonic`, `tonic-prost`, `prost`, `prost-types`, `tokio-stream`, `tracing`, `tracing-subscriber`, and `base64`, and the build dependencies `protox` and `tonic-prost-build`, so `Cargo.lock` changed. The evidence is `docs/handoff/AGT-02.md` on the branch `wp/AGT-02`.

## Shared page notes

The coordinator may apply the notes below.

1. [Agent](Agent) may replace the sentence "AGT-02 will add the client loop that dials the controller" in its introduction with a pointer to the section Controller session.
2. [Testing](Testing) may extend the `test-agt` row with `engine/fps-agent/tests/session.rs`, and add a row for `engine/fps-agent/tests/controller_e2e.sh`, which needs a built `fps-controller`, curl, tar, and python3 but no root.
3. An OPS or AGT package may add a make target and a step of the workflow `agt.yml` that builds `fps-controller` with Go and runs `engine/fps-agent/tests/controller_e2e.sh "$CONTROLLER" "$CARGO_TARGET_DIR/debug/fps-agent"`. This package left `mk/agt.mk` and `agt.yml` unchanged, because they already exist.
4. [Implementation Plan](Implementation-Plan) may mark AGT-02 as done after the merge. GATE-1 can now start a real agent with `fps-agent connect`.

## [2026-11-03] decision | D11 web UI stack accepted

The owner accepted D11, so the web UI uses React with Vite and strict TypeScript, React Aria Components, openapi-typescript with openapi-fetch, TanStack Query, uPlot for live metrics, and Vitest with Playwright and axe-core. UI-01 and later UI packages follow [Web UI](Web-UI).

## [2026-11-03] plan | Batch 4 merged

The coordinator merged the nine batch 4 packages, ENG-02, ENG-04, HST-02, TRN-03, CTL-03, CTL-04, CTL-06, QA-03, and UI-00, after the owner delegated merging on 2026-11-03. The owner accepted D11, the React web UI stack. We applied the shared page notes of the batch to Home, the sidebar, Testing, Controller, Engine, Transport, Coding Standards, the specification decision table, `mk/eng.mk`, and the controller workflow, and we recorded in the [Swarm Protocol](Swarm-Protocol#merge-train) that the coordinator merges and hands the owner only design conflicts, contract changes, and decision records. Bug #90 is closed.

## [2026-11-03] ingest | CON-09 Test configuration and manifest schema additions

We applied decision D12 items 7, 9, 10, 14, and 22 to the contracts and documented them in the section Test configuration and manifest additions of [Contracts](Contracts). The test configuration schema v0.2 requires a seed of at least 1, documents the port location rule with the new spread forms `*/<interface>` and `<interface>`, adds an optional `where` label filter to criteria, and adds `modules.<name>.settings`. The module manifest schema v0.3 adds `settings`, a JSON Schema for those settings, and `expected_bytes` per scenario. The example `dns` manifest describes `zone_file`, and both example manifests carry byte estimates. The new example `seedless_smoke.yaml` has no seed, and the examples under `contracts/examples/tests-pending/` use the other additions. The entry `contracts/changes/CON-09.md` lists the changes. The evidence is `docs/handoff/CON-09.md` on the branch `wp/CON-09`.

The change reached files outside the package paths in five mechanical ways, with no logic change. The controller embeds byte identical copies of both schemas, which we refreshed as `go generate` would. The example manifests changed, so the module digests in `contracts/examples/plans/http_dns_smoke.json` and in the golden plans under `controller/internal/compiler/testdata/` changed. The OpenAPI document refers to both schemas, so we regenerated `ui/src/api/schema.d.ts` with `npm run gen:api`. The fixture `controller/internal/store/testdata/invalid/bad_location.yaml` used the bare location `lo`, which is now valid, so it now uses `local/lo/extra`.

## Shared page notes

The coordinator may apply the notes below.

1. [Testing](Testing) or `mk/con.mk` may add a validator run over `contracts/examples/tests-pending/*.yaml`, so CI checks the pending examples until CTL-18 and CTL-20 move them.
2. CTL-18 and CTL-20 should move the pending examples into `contracts/examples/tests/` as their acceptance, and CTL-18 should drop the rule in the compiler that rejects bare and `*/` locations.
3. A later CON package may teach `tools/contracts/validate.py` three semantic checks, which are module settings against the manifest `settings` schema, `where` keys against the catalog labels of the metric, and `expected_bytes` keys against the scenarios of the module.

## [2026-11-03] ingest | CON-07 API contract fields for failure reasons and cleanup

We applied decision D12 items 19 and 20 to the controller API and documented the result in the section Failure reasons and the metrics endpoint of [Contracts](Contracts). OpenAPI moves to 0.3.0 with additive changes only. `Run.reason` says why a run failed or was aborted. The verdict and its criteria became the named schemas `RunVerdict` and `CriterionResult`, and each criterion result gained `reason` beside `observed` and `passed`. Every enum names `type: string`, and `MetricSample.values` carries format double. The new document `contracts/openapi/fps-metrics.yaml` describes `GET /metrics` on the controller root, open by default and with an optional bearer scheme for the token setting of CTL-19. We regenerated `controller/internal/api` and `ui/src/api/schema.d.ts`, changed `runs.ToAPI` to build the named types, and set `api.APIVersion` to 0.3.0. No handler fills the new fields, which CTL-20 does. The entry `contracts/changes/CON-07.md` records the change, and the evidence is `docs/handoff/CON-07.md` on the branch `wp/CON-07`.

## Shared page notes

The coordinator may apply the notes below.

1. `contracts/README.md` may add a row for `openapi/fps-metrics.yaml` to its file table, with the text "Prometheus exposition at `GET /metrics` outside `/v1` (OpenAPI 3.1)".
2. [Implementation Plan](Implementation-Plan) may mark CON-07 as done after the merge, which unblocks CTL-20 together with CON-09.

## [2026-11-03] ingest | CON-08 Metric catalog views, reasons, and side label

We moved the metric catalog to version 0.2.0. Every metric names its API view, the histogram statistic suffixes form a fixed list in the catalog, the `reason` label gains `datagram_rejected`, `template_error`, and `extension_error`, and session and transport metrics gain the `side` label. The engine mirrors of the labels and reasons follow, because their contract tests read the catalog. [Contracts](Contracts) has a new section, and evidence is in `docs/handoff/CON-08.md` and `contracts/changes/CON-08.md`.

### Shared page notes

- `controller/internal/metrics/catalog.yaml` must become a byte copy of `contracts/metrics/catalog.yaml` again. The controller workflow does not run on catalog changes, so the copy test `TestCatalogMatchesContract` in `controller/internal/metrics/prometheus_test.go` fails on the next controller pull request until a CTL package copies the file. The controller tests pass with the copied file.
- `tools/contracts/validate.py` keeps its own `HISTOGRAM_STATS` list. A small follow up could read the list from `histogram_statistics` in the catalog, so the two can never drift.
- The controller workflow could add `contracts/metrics/**` to its path filters, so a catalog change runs the copy test.

## [2026-11-03] ingest | bug-128 Run ids carry their own run_ prefix

We fixed bug #128 and added a section [Run ids](Controller#run-ids) at the end of the [Controller](Controller) page. The run orchestrator now defaults `runs.Config.NewID` to the new `runs.RandomID`, which returns `run_` and 24 random hex digits in place of the `cfg_` ids of the configuration store. `TestDefaultRunIDsCarryRunPrefix` checks the prefix, the length, the contract id pattern, and a run created with the default generator. No test or script compares run ids with `cfg_`. The evidence is `make lint-ctl test-ctl` and `docs/handoff/bug-128.md` on the branch `bug/128`. The fix changes no contract and adds no dependency.

## [2026-11-03] ingest | QA-04 Gate 1 acceptance suite

We added the Gate 1 acceptance suite under `tests/gates/gate1/` and the new component page [Gates](Gates). The script `run.sh` brings up the QA-01 harness, starts the real `fps-controller` in the client namespace, and starts two identities of the real agent with `fps-agent connect`, one with `--side client` in the client namespace and one with `--side server` in the server namespace, which dials over a management link that the capture does not see. It installs `modules/http1` and `modules/dns`, submits the mix of `single_fetch`, `keepalive_browse`, and `lookup_a` through the REST API, records the router's client arm, fetches the run report and the metrics, scores the capture with nDPI, tshark, and Zeek, and writes `report.md` with the measured values. `prove-threshold.sh` scores a passing capture again with a threshold above the measured ratios and expects the gate to fail. A local run measured 100% conformance for 1,382 `http1` and 982 `dns` sessions, and the capture held every session that the agent attempted. The new files `mk/qa-gate1.mk` and `.github/workflows/qa-gate1.yml` run the lint, the unit tests, and the suite as root on `ubuntu-24.04`. The package added no Rust dependency. The evidence is `docs/handoff/QA-04.md` on the branch `wp/QA-04`.

## Shared page notes

The coordinator may apply the notes below.

1. [Home](Home) and the sidebar may link the new page [Gates](Gates).
2. [Testing](Testing) may add to its section Gate suites that the Gate 1 suite runs with `make build-qa-gate1` and `sudo make e2e-qa-gate1`, and that a suite writes `summary.json` next to `report.md`.
3. [Implementation Plan](Implementation-Plan) may mark QA-04 as done after the merge, which closes the critical path of Phase 1.
4. A CTL follow up may give run ids a prefix of their own, because `runs.Config.NewID` defaults to `store.RandomID`, so run ids start with `cfg_` like configuration ids.
5. A follow up may let one agent place the client side and the server side of a plan in two namespaces, or let the compiler put the two sides on different agents, so a gate needs one agent identity instead of two.

## [2026-11-03] plan | Batch 5 merged

The coordinator merged the six batch 5 packages, ENG-06, ENG-10, CTL-07, CTL-10, MOD-01, and UI-01. MOD-01 is the first application module, and its fixture classified 120 of 120 sessions as HTTP with no tshark parser errors. We applied the batch's shared page notes to Home, the sidebar, Engine, Controller, and Testing, and the root `.gitignore` now keeps module fixture captures. Follow up #102 still owns wiring the REST API, the agent manager, and the run orchestrator into the controller binary.

## [2026-11-03] plan | CTL-17 controller binary wiring

The owner approved adding CTL-17 to the catalog. It serves the REST API and the agent gRPC service from the controller binary, closes the gap that follow up #102 raised, and gates Gate 1 through QA-04.

## [2026-11-03] plan | Batch 6 merged

The coordinator merged the six batch 6 packages, CTL-17, CTL-08, TRN-02, MOD-02, ENG-05, and UI-02. The controller binary now serves the REST API and the agent gRPC service, the DNS module classified 160 of 160 fixture sessions as DNS, and vectored fill writes closed Gate 0 carry over item 1. We applied the batch's shared page notes to Engine, Controller, Testing, Home, the Gate 0 report, `bench/README.md`, and the controller workflow. Mounting the metrics package in the binary is open as a follow up.

## [2026-11-03] plan | Batch 7 merged

The coordinator merged AGT-01, CTL-09, ENG-07, and the fix for bug #119. The standalone agent ran the HTTP and DNS example plan in the namespace harness with 38,107 successful sessions on each side and none failed, and the controller binary now serves run metrics and `/metrics`. Bug #124 tracks wiring the CTL-09 evaluator and report endpoint into the binary. Phase 1 has three open packages, AGT-02, RLM-03, and the Gate 1 suite QA-04.

## [2026-11-03] plan | Batch 8 merged

The coordinator merged batch 8, which held [AGT-02](Agent#controller-session) in PR #129, RLM-03 in PR #127, and bug #124 in PR #126. The cleanup applied the shared page notes of the three entries to [Agent](Agent), [Controller](Controller), [Testing](Testing), [Modules](Modules), and [Home](Home). It added the target `test-agt-controller` to `mk/agt.mk` and the job `controller-e2e` to the `agt` workflow, which runs the real controller against the real agent over loopback. Bug #128 tracks run ids that carry the `cfg_` prefix of configuration ids. QA-04, the Gate 1 suite, is the last open package of Phase 1.

## [2026-11-04] decision | D12 answers to the Phase 1 owner questions

The owner answered all 23 open questions of Phase 1, and decision record `docs/decisions/0012-phase-1-owner-answers.md` keeps them. Agents need Linux 6.3 or newer, `GET /metrics` stays open with an optional token, CI pins one Zeek version, and the owner's Linux server becomes the benchmark host. The plan gains the Phase 1 follow ups CON-07, CON-08, CON-09, CTL-18, CTL-19, CTL-20, AGT-06, ENG-14, RLM-11, QA-08, and MOD-19, which [Work Packages Phase 1](Work-Packages-Phase-1) lists, and the Phase 2 packages CON-10 and CTL-21. [Coding Standards](Coding-Standards) now names the private `sys` module rule for socket options.

## [2026-11-05] ingest | AGT-06 Kernel requirement and redial policy

We applied decision D12 items 3 and 11 to the agent. `fps-agent connect` and `fps-agent run` read the kernel release through the injectable `SystemRoot` and refuse a kernel before Linux 6.3 with an error that names `IP_LOCAL_PORT_RANGE`. The redial backoff now carries jitter, restarts at 200 ms after an abort or after a session that opened, and a new flag `--redial-limit SECONDS`, which defaults to 300, ends the agent with exit code 3 after that much failed redialing, where 0 means no limit. We added the sections Kernel requirement and Redial policy to [Agent](Agent), a crate README, and the target `test-agt-redial` in `mk/agt.mk`. The evidence is `docs/handoff/AGT-06.md`, `engine/fps-agent/tests/detect.rs`, `tests/redial.rs`, and `tests/exit_codes.rs`.

### Shared page notes

- [Testing](Testing): the row `test-agt` could add `tests/redial.rs` and `tests/exit_codes.rs`, and a row could list the new target `test-agt-redial`.
- [Implementation Plan](Implementation-Plan): any seam table that names the kernel version should say that the agent now requires Linux 6.3 or newer.

## [2026-11-05] ingest | CTL-19 Optional token for the metrics endpoint

We applied decision D12 item 2. The controller configuration gained `metrics_token_file` and the flag `-metrics-token-file`. Without the setting `GET /metrics` stays open, and with it the endpoint requires `Authorization: Bearer <token>` and answers 401 otherwise. The setting takes a file so that the secret never lands in the configuration, the command line, or the logs. The check compares SHA-256 digests with `crypto/subtle.ConstantTimeCompare`. The new section Metrics endpoint token of the [Controller](Controller) page documents the setting, and the sentence in Metrics in the binary that said the endpoint needs no token now points to it. Tests cover an open endpoint, a required token, a wrong token, near miss tokens, the file loader, the flag layering, and exit code 2 for an unreadable file. The evidence is `docs/handoff/CTL-19.md` on the branch `wp/CTL-19` and the CI run of its pull request. The local sandbox could not download Go modules, so `make lint-ctl test-ctl` ran in CI.

## Shared page notes

The coordinator may apply two notes.

1. [Testing](Testing), the CTL rows. `make test-ctl` now also runs `TestMetricsEndpointRequiresConfiguredToken` and `TestMetricsEndpointIsOpenByDefault` in `controller/cmd/fps-controller`, which start the controller in process and call `GET /metrics` with and without a token.
2. [Home](Home) can mark CTL-19 as ready for review.

## [2026-11-05] ingest | QA-08 nightly benchmark on the owner host

QA-08 adds the `nightly` job to `.github/workflows/qa-bench.yml`. It runs `make bench-s1 BENCH_COMPARE_ARGS=--require-same-host` on a self hosted runner labeled `fps-bench` at 02:17 UTC and on request, only for `schedule` and `workflow_dispatch` on `main`, so no pull request and no fork queues for it. The [Benchmarks](Benchmarks) page and `bench/README.md` give the owner steps to register the runner and the security caveat. The acceptance item of one scheduled run waits for the owner to register the runner and to merge a baseline recorded on that host.

### Shared page notes

- [Testing](Testing), row Performance: the nightly job now exists in `qa-bench.yml` and needs the owner runner.
- [Operations](Operations) may link the runner steps in `bench/README.md`, section Registering the owner host.
- `mk/qa-bench.mk` gained `BENCH_COMPARE_ARGS`, an empty default that adds flags to the comparison.

## [2026-11-05] ingest | RLM-11 pinned Zeek and visible parser skips

We applied decision D12 items 5 and 23 in `realism/` and the two realism workflows. The file `realism/ci/zeek.version` now holds the only Zeek version, `9.0.1-0`, which `realism/ci/install-tools.sh` installs from the openSUSE Build Service repository `security:zeek`, and both the `rlm` and the `realism` workflow call that script. The `parser_errors` check gained `skipped_parsers`, a list of each parser that `--parsers auto` skipped with its reason, and the report format moved to 0.3.0. The CLI, the module job summary, and the runner README show the skipped parsers too, and the [Realism](Realism) page has a new section. The evidence is `docs/handoff/RLM-11.md` and the tests in `realism/tests/`, including a run with only tshark on the search path that reports Zeek as skipped.

## Shared page notes

- [Testing](Testing): the `rlm` workflow no longer installs Zeek inline, it calls `realism/ci/install-tools.sh`, and the Zeek pin lives in `realism/ci/zeek.version`.
- [Implementation Plan](Implementation-Plan): the realism report seam is at format 0.3.0.

## [2026-11-05] plan | Batch 9 merged

The coordinator merged the Gate 1 suite QA-04 in PR #143, the fix for bug #128 in PR #147, and the four batch 9 packages AGT-06 in PR #151, CTL-19 in PR #149, RLM-11 in PR #150, and QA-08 in PR #148, which four Sonnet worker agents built in parallel. QA-08 merged so that the owner can start its first nightly run from `main`, and its issue stays blocked until the owner registers the `fps-bench` runner. The coordinator approved the contract pull requests of CON-07, CON-08, and CON-09, which wait for the owner, and seeded the 55 Phase 2 packages as issues. We applied the shared page notes of the batch to [Home](Home), the sidebar, [Testing](Testing), [Implementation Plan](Implementation-Plan), and [Operations](Operations), and linked the new page [Gates](Gates). Gate 1 waits for owner sign off.

## [2026-11-06] ingest | QA-08 owner host baseline

The owner registered the `fps-bench` runner on an 8 vCPU Intel Core i7-8705G with Linux 7.0. The first scheduled run and a manual run timed out on almost every scenario after the first, because Tailscale loads conntrack and the suite filled its 262,144-entry table. The owner applied a oneshot unit that exempts loopback from conntrack and sets the `performance` governor, and the next run, 42231498234, finished with no failures. We recorded it as `bench/baselines/s1-engine-owner-host.json` and documented the host tuning in `bench/README.md` and [Benchmarks](../Benchmarks.md).

### Shared page notes

None.

## [2026-11-06] ingest | CTL-20 Run reasons, criterion results, and criterion filters

We applied decision D12 items 14 and 19 and closed note 4 of the CTL-09 log entry in `controller/internal/runs` and `controller/internal/report`. The Controller page documents the result in the new section Reasons of the run orchestrator and in the section Label filters and the side default of the criteria and reports.

`Run.reason` is filled at every end that is not a completion, so every failed run carries a reason, and `GET /v1/runs/{id}` serves it for failed and aborted runs. A failing verdict names up to three failed criteria with their reasons. Each criterion of the verdict carries `observed`, `passed`, and `reason` in `GET /v1/runs/{id}` and in the JSON report, with `passed` false and no `observed` for an invalid criterion, through the new field `runs.CriterionResult.Invalid`.

The `where` filter of a criterion selects among the labeled series of a metric. The orchestrator now keeps every labeled counter of every agent in `runs.Outcome.Series`, and `runs.Outcome.RunID` lets `report.Evaluator.RunEvaluator` read the metrics aggregator by run id. The evaluator that decides the run state is therefore the one that builds the report, and histogram criteria such as `sessions.response_time.p99` decide the state of the run as they decide the report. `report.NewAPI` hands its totals source to the evaluator through `UseSeries`, so the existing call in `mountMetrics` connects it and the binary needs no change.

CON-08 gives scenario and transport metrics the `side` label, and a total over both sides counts each session twice. A criterion on a metric with the `side` label whose `where` names no side evaluates the client side only, and `where: { side: server }` selects the server side. The run totals, the report summary, and the metric rows of the report follow the same rule. A series without a `side` label predates it and counts for a criterion without a side. A counter that an agent reports both with labels and without is counted once, through its labeled series, so a snapshot that repeats each run total without labels does not double it.

Golden reports in `controller/internal/report/testdata/` cover a failed run with a reason (`fail`, `degraded`, `labeled`), filtered criteria and a histogram criterion over two sides (`labeled`), and the earlier passing run. The evidence is `docs/handoff/CTL-20.md` on the branch `wp/CTL-20` and the CI run of its pull request. The local sandbox could not download Go modules, so `make lint-ctl test-ctl` ran in CI.

## Shared page notes

The coordinator may apply the notes below.

1. Compiler gap, owned by CTL-18 or a follow up. `compiler.CriterionConfig` in `controller/internal/compiler/config.go` has no `where` field, and `ParseConfig` rejects unknown keys, so a configuration with `where` still fails to parse and no `where` reaches the evaluator from YAML. This package may not edit the compiler. The change that activates the feature end to end is one field, `Where map[string]string` with the tags `yaml:"where" json:"where,omitempty"`, and in `criteriaOf` of `controller/internal/runs/criteria.go` the assignment `Where: c.Where`. The compiled plan needs no change, because agents ignore the filter. After that change the examples in `contracts/examples/tests-pending/` that use `where` can move to `contracts/examples/tests/`.
2. Finding for `controller/internal/metrics`, which this package may not edit. The API metric views and `Aggregator.Totals` sum the scenario and transport metrics over every label, so once ENG-14 emits the `side` label, `GET /v1/runs/{id}/metrics` for the views `application`, `scenario`, `tcp`, and `tls`, and the run key sample, count every session twice. CON-08 asks the views to report the client side. The fix is a default side filter in `computeView` and `totals` of `metrics/views.go`, with a test for a series with `side=client` and one with `side=server`. The report no longer depends on `Aggregator.Totals` when the aggregator offers series.
3. Test cleanup in `controller/cmd/fps-controller/e2e_test.go`, outside this package. `checkRunMetrics` sends each counter both with and without labels, because the orchestrator once read only unlabeled run totals. The orchestrator now reads labeled counters, so the unlabeled copy is no longer needed. It still passes, because a run total next to labeled series is counted once.
4. [Testing](Testing), the CTL rows. `make test-ctl` now also runs `TestGoldenLabeledReport`, `TestClientSideIsTheDefault`, `TestRunEvaluatorDecidesHistogramsByRunID`, and the reason tests in `controller/internal/runs/reasons_test.go`.
5. [Home](Home) and [Implementation Plan](Implementation-Plan) can mark CTL-20 as ready for review.

## [2026-11-06] ingest | CTL-18 compiler port pinning, host share rates, seeds, and module settings

The test compiler now applies decision D12 items 7, 8, 9, and 22. A port location `<agent>/<interface>` pins the port and its host pools to that agent, and a bare or `*/` interface spreads them across the agents that have it. A mix entry gets rates only on workers that own hosts of its client pool, so a pool with fewer hosts than workers leaves some workers without rates while the total stays as configured. A configuration without a seed gets a random nonzero seed that the compiler draws once per run, and a seed of 0 is rejected. `modules.<name>.settings` validates against the settings schema of the manifest and the plan carries the settings in the module entry. Golden plans cover a pinned port, a pool smaller than the worker count, and a module setting. We documented the rules in [Controller](../Controller.md#test-compiler).

### Shared page notes

- [Contracts](../Contracts.md): `fps.agent.v1.ModuleRef` has no field for module settings, so the compiler writes `settings` ahead of the contract and an agent that parses plans with the current proto rejects a plan with settings. A contract change package needs to add `ModuleRef.settings` as a `google.protobuf.Struct`, and AGT needs to read it.
- [Contracts](../Contracts.md): after CTL-18, `contracts/examples/tests-pending/port_locations.yaml` and `dns_zone.yaml` compile. `filtered_criteria.yaml` still waits for CTL-20.

## [2026-11-06] ingest | ENG-14 failure reasons and side label in engine statistics

We added `Side`, `FailureReason`, `SessionCounters`, and `TransportCounters` to `engine/fps-stats/` (`src/series.rs`). They register and record the `sessions.failed` counters for all 12 reasons, including `datagram_rejected`, `template_error`, and `extension_error`, and the session and transport counters with the `side` label of catalog 0.2.0. The tests in `engine/fps-stats/tests/series.rs` show each new reason and both sides in a merged snapshot and in the proto3 JSON, and compare both enums with `contracts/metrics/catalog.yaml`. The catalog contract tests in `tests/catalog.rs` stay green, and the catalog table in `src/catalog.rs` already followed CON-08. We added the section [Side label and failure reasons](Engine#side-label-and-failure-reasons) to the Engine page. The evidence is `docs/handoff/ENG-14.md`.

## Shared page notes

- [Engine](Engine), crate table. The `fps-stats` row can mention the typed side and reason counter sets.
- Follow up package for `engine/fps-interp/`. `FailureKind::reason` maps `DatagramTooLarge` and `DatagramMismatch` to `pattern_mismatch`, `Render` to `internal`, and no variant to `template_error` or `extension_error`. The catalog says `datagram_rejected` means a datagram that broke the size limit or the stop rule, so the two datagram variants map to `Reason::DatagramRejected`. A template failure maps to `Reason::TemplateError` and a failed module function to `Reason::ExtensionError`, which needs `Render` to separate its template and module causes. The doc comments of the three new `Reason` variants say that `FailureKind::reason` does not report them, and they need an update.
- Follow up package for `engine/fps-runtime/`. `src/metrics.rs` registers its session series without `side` and has its own `Reason::ALL` loop. It can use `fps_stats::SessionCounters::register(shard, module, scenario, side)` with `worker.side` (a `fps_interp::Side`, mapped to `fps_stats::Side`), call `failed` with the mapped reason, and register `sessions.concurrent` and `sessions.duration` with the `side` label too.
- Follow up package for `engine/fps-agent/`. `src/udp.rs` has a second copy of the same registration and needs the same change. `src/criteria.rs` evaluates totals and ratios (`sessions.failed_ratio`, `tls.resumption_ratio`), and with two sides in one run it must select `side=client` unless a criterion selects the server, as the catalog says. Today it sums series without that label.
- Follow up for `controller/internal/metrics/testdata/refgen/src/main.rs`, which registers `tcp.handshakes` without `side`. It stays valid, because a key may omit labels, and it can add `side` when the controller tests need per side reference data.
- No engine code records `tcp.*` or `tls.*` series yet. `TransportCounters` waits for the TRN workstream.

## [2026-11-06] ingest | MOD-19 dns zone_file setting

The dns module now reads the module setting `zone_file` (decision D12 item 22). The manifest carries a settings schema with `zone_file`, and the crate has `Settings` and `Dns::from_settings`, which load the zone, resolve a relative path against the module directory, and reject an unknown key, a wrong type, an unreadable file, a malformed zone with its file and line, and a zone without an SOA record. Without a setting the server answers from the shipped zone as before. `fixture_peer` takes `--settings JSON`, and `capture.sh` passes the setting to both peers, so the fixture capture comes from a configured zone. New transcript tests show that naming the shipped zone through the setting renders the same bytes as the default, and that another zone changes the answers and not the queries. We documented the accepted subset of RFC 1035 master file syntax in the module README and the result in [Modules](../Modules.md#the-dns-module).

### Shared page notes

- [Contracts](../Contracts.md): the agent protocol's `ModuleRef` has no settings field yet, so the setting does not reach an agent through the controller. This is the gap that the CTL-18 entry already names. When the field exists, the agent should call `Dns::from_settings` with the module directory as the base path.
- [Implementation Plan](../Implementation-Plan.md) and the catalog: the summary of MOD-19 cites D12 item 22, which is right, and the work assignment cited item 14, which is the criterion `where` filter. No change needed.
- The root `Cargo.lock` gained one line, because `fps-module-dns` now depends on `serde_json`, which the workspace already uses.

## [2026-11-06] plan | Batch 10 merged, Phase 1 complete

The coordinator merged the contract changes CON-07, CON-08, and CON-09 with owner approval, then CTL-18 in PR #211, CTL-20 in PR #212, ENG-14 in PR #210, and MOD-19 in PR #213, which four Sonnet worker agents built. CON-08 left the controller's embedded copy of the metric catalog at 0.1.0, which PR #208 fixed. On the CTL-18 branch the coordinator changed a runs test whose `local/eth1` location now pins to an agent, and added the `where` field to `compiler.CriterionConfig` so that the criterion filter of CTL-20 works from YAML. QA-08 closed after the owner registered the benchmark runner, tuned the host so loopback is not connection tracked, and a run on that host passed against its new baseline.

No Phase 1 issue remains open. The workers reported gaps outside their paths, and the coordinator added five Phase 2 packages for them: CON-11 adds `ModuleRef.settings` to the agent protocol, AGT-07 applies module settings and the side label in the agent, ENG-15 reports the new failure reasons and the side label in the interpreter and runtime, CTL-22 wires settings schemas and the new location forms through the store and the catalog adapter, and CTL-23 adds the client side default to the metric views, takes run seeds from the plans, fixes two intermittent controller tests, and runs the controller workflow on catalog changes. We applied the shared page notes of the batch to [Home](../Home.md), [Testing](../Testing.md), [Engine](../Engine.md), and [Contracts](../Contracts.md).

### Shared page notes

None.

## [2026-11-06] ingest | ENG-11 WebAssembly extension host

We added the crate `engine/fps-wasm/`, which loads components of the `extension` world with wasmtime 48 and runs their hooks. `WasmFunctions` implements `fps_flow::TemplateFn`, so the renderer reaches WebAssembly and native extensions through one trait. Every hook call gets a fresh fuel budget, and every session instance has a memory limit that turns a refused growth into a trap. Every extension failure maps to the failure reason `extension_error` of `fps-stats`, with the finer label `extension_<kind>`. The acceptance test builds an extension from WAT text, shows that an endless loop stops at its fuel limit, and shows that a second session of the same extension keeps working. We added the section [The WebAssembly extension host](Engine#the-webassembly-extension-host) to the Engine page. The evidence is `docs/handoff/ENG-11.md`.

## Shared page notes

- [Engine](Engine), crate table. The `fps-wasm` row is already in the table, and the `fps-interp` and `fps-runtime` rows can say that they wire `WasmFunctions` into the session module table.
- Contract note for `contracts/extension/README.md`. It says that the engine instantiates the component once per worker. `fps-wasm` instantiates once per session, because a trap leaves an instance unusable, and one instance per worker would let a looping extension fail every session of its worker. The text can say "once per session from one compiled component".
- Contract note for the same page. The `random-u64` and `random-bytes` calls have no error case, so the table cell `not-allowed` for `on-close` can only be a trap. `fps-wasm` traps the guest.
- Follow up for `engine/fps-interp/`. `FailureKind::reason` can return `Reason::ExtensionError` when a render failure carries a `WasmFailure`. `fps_flow::FnErrorKind` has no case for traps and limits, so the adapter reports them as `Internal` and keeps the `WasmFailure` in `WasmFunctions::take_failure`.
- Follow up for the module loader. Nothing yet reads `extension.wasm` from the manifest and builds a `WasmExtension`, and nothing implements the `Host` trait for a session. The seeds for `random_u64` should derive from the run seed and the session id.
- Follow up for decision record 0010. Its conformance tests need a native extension and the `Extension` and `ExtensionSession` traits, which no crate defines yet.
- Root `Cargo.lock` gained the wasmtime tree (70 packages). Every license is on the `deny.toml` allow list, and `cargo deny` was not run locally.

## [2026-11-06] ingest | IMG-01 qcow2 base image

IMG-01 adds `image/`, which builds an Ubuntu 24.04 LTS qcow2 appliance with Packer's QEMU builder from the official cloud image. The image holds the controller and the agent with systemd units, cloud-init NoCloud defaults, and an isolated management interface `mgmt0`. The controller listens on the management address only. The nftables table `inet fps_isolation` drops forwarded packets into and out of `mgmt0` and drops connections to ports 22, 8443, and 8444 on other interfaces, and sysctl keeps `ip_forward` off. `image/build.sh` and `image/boot-test.sh` give a copy and paste build and a boot test that checks `GET /v1/capabilities` on the management interface and that forwarding between the management and test interfaces drops. We documented the design in the new page [Image](Image).

The sandbox has no KVM, Packer, or `ip`. We ran ShellCheck, `nft -c`, and the static checks locally, and the owner's host runs the build and the boot test.

### Shared page notes

- Home and the sidebar: link the new page [Image](Image) under the component pages.
- [Testing](Testing): IMG has `make lint-img`, `make test-img`, and `make e2e-img` (the namespace test of the rules). The boot test stays out of `make` because it needs KVM and a built image, and IMG-04 runs it in CI.
- `mk/img.mk` is new, and it follows the one file per workstream rule of the root Makefile.
- The module trees `modules/http1` and `modules/dns` ship in the image unfiltered. The plan digest of a module covers its tree, so a later package must decide whether the agent loads modules from the image or from the controller registry.

## [2026-11-06] ingest | TRN-04 TLS transport module

The crate `fps-module-tls` in `modules/tls/native` wraps any `SessionIo` in TLS 1.2 or 1.3 with rustls and the ring provider, the combination of spike S2. It has client and server profiles for versions, SNI, ALPN, key exchange groups, and cipher suite order, a `RunAuthority` that issues server certificates per run, resumption through a connector that owns its ticket store, handshake reports for the `tls.*` metrics and the `side` label, error values that carry the `alert` label names, and an `NssKeyLog` for the SSLKEYLOGFILE format. The session wrapper is written over `rustls::Connection`, so the crate needs no `tokio-rustls`, and it adds only `thiserror` to the dependencies of the spike, which the workspace already uses.

The benchmark `handshake_bench` repeats the method of spike S2. Three alternating rounds with the spike on the same sandbox gave a lowest median ratio of 0.922 over 30 figures, and every figure lies within 5% of the phase 0 results. The sandbox varies by 6% on its own, so the owner host can repeat the comparison with `modules/tls/bench/run_s2.sh`. A capture test writes a pcap with its key log for TLS 1.2 and 1.3. A Python script decrypts the TLS 1.3 capture with the exported keys and fails on a corrupted key log, and the tshark test checks the same capture where tshark is installed. We described the module, its measurements, and its limits in [Transport](../Transport.md#tls-module).

### Shared page notes

- [Testing](../Testing.md): the `test-eng` row names the crates under `engine/`, and the crate `fps-module-tls` runs in `cargo test --workspace` of the `rust` job only. A row for `modules/tls` could list the commands of its README, including `FPS_REQUIRE_CAPTURE_TOOLS=1 cargo test -p fps-module-tls --test capture`.
- `.github/workflows/`: the tshark test of `tests/capture.rs` skips itself in the `rust` job, which has no tshark. A new workflow `mod-tls.yml` that copies the install step of `mod-dns.yml` (`apt-get install -y tshark`, with the `wireshark-common` debconf line) and runs `FPS_REQUIRE_CAPTURE_TOOLS=1 cargo test -p fps-module-tls --test capture` on changes to `modules/tls/**` and `engine/**` completes acceptance item 2 in CI. Both ends are outside the paths of TRN-04.
- `mk/`: no make target runs `modules/tls/bench/run_s2.sh` or the capture test. A `mk/mod-tls.mk` could register `test-mod-tls` for the cargo tests and `bench-tls` for the script.
- [Home](../Home.md): the Transport row could mention TLS next to the kernel backend.
- The root `Cargo.lock` gained the entry of `fps-module-tls`, with dependencies that the workspace already locks.
- [Implementation Plan](../Implementation-Plan.md) and TRN-05: the ClientHello extension order is fixed by rustls and it sends no GREASE, so a JA4 match to browsers may need more than the profile fields, as the limits table of the Transport page notes.

## [2026-11-06] ingest | CON-10 behavior profiles and distributions

Scenario contract v0.3 adds the top level `profiles` object and the template functions `dist.pareto`, `dist.lognormal`, `dist.exponential`, and `dist.uniform` (decision D12 item 18). The specification example now validates as `contracts/examples/modules/http1/scenarios-pending/web_profile.yaml`. The change is additive, and the entry `contracts/changes/CON-10.md` states the compatibility, including the new reserved names `profiles` and `dist`. The validator checks both features, and the example plan and the compiler golden plans carry the new `http1` module digest.

### Shared page notes

- `contracts/README.md` still describes scenario contract v0.2. The change note ends with the grammar text to fold, because the file lies outside this package.
- [Testing](../Testing.md) and the engine: neither the Rust template parser nor the controller compiler knows `profiles` or `dist`, so a follow up package must teach them before the pending example moves into `scenarios/`.

## [2026-11-06] ingest | CTL-21 throughput rate calibration

The new package `controller/internal/runs/calibrate/` (decision D12 item 10) corrects the session rate of a `throughput_bps` objective from measured bytes per session. A pure `State.Update` pools the bytes and sessions of each mix entry with decay, derives the factor that meets the objective, and bounds the move with a step limit of 1.5x, a dead band with a wider reverse band, and a factor range of 1/64 to 64. A closed loop test with estimates of 0.25x to 4x the true bytes per session and noisy measurements stays within 5 percent of the objective and does not oscillate. The package is not wired in. The [Controller](../Controller.md#throughput-rate-calibration) page says what the orchestrator must pass and where to call it.

### Shared page notes

- [Implementation Plan](../Implementation-Plan.md) and the catalog: the orchestrator wiring (a calibration loop in `internal/runs/`) and the agent side are not in any package of CTL-21. The wiring needs `UpdateRates` of CON-05 and its handler in AGT-05, so the coordinator should add it to CTL-12 (`mixcontrol`) or to a follow up issue.
- The rates use the client side counters `bytes.tx` plus `bytes.rx` and `sessions.succeeded` of the scenario view. If the metrics catalog gives a per mix entry bytes per session metric later, the orchestrator can read it directly.

## [2026-11-06] ingest | CON-05 agent control protocol v0.2

The agent control protocol moves to 0.2.0. `SessionResponse` carries the new commands `update_rates`, `start_capture`, and `stop_capture`, and `CommandResult` carries their results. `ModuleRef` gains the fields `signature` and `signature_key_id`, and its field number 6 stays free for the `settings` field of CON-11. `buf breaking` reports no finding against 0.1.0, and a control run that moved a field number showed that the check detects breaks. We described the additions in [Contracts](../Contracts.md#version-020-additions), and `contracts/changes/CON-05.md` states the compatibility.

### Shared page notes

- [Contracts](../Contracts.md): the table of contract files in `contracts/README.md` still names protocol 0.1.0, and that file lies outside the paths of CON-05. The coordinator should update the row when it folds the entry.
- [Testing](../Testing.md) and the catalog: nothing changes, but the shape test `tools/contracts/test_plans.py` now lists the new command arms and checks the `ModuleRef` field numbers.
- Generated and mirrored code that must follow the proto file, owned by other packages: `controller/internal/agents/agentpb/agent.pb.go` and `agent_grpc.pb.go` (run `go generate .` in that directory, and the test `TestGeneratedCodeIsCurrent` fails until then), `engine/fps-agent/src/proto.rs` and `tests/contract.rs` (the `ModuleRef` mirror), `engine/fps-agent/src/convert.rs` (two `pb::ModuleRef` literals), and `engine/fps-agent/src/capabilities.rs` (`ENGINE_API` and the header test).

## [2026-11-06] ingest | MOD-03 content generators

The new module `content` ships five native template functions: `content.html`, `content.json`, `content.text`, `content.email`, and `content.binary`. Each takes a `size` in bytes and a `seed`. A seed of zero or more fixes the bytes, and the default of -1 draws from the session generator, so a replay reproduces the bytes. Every generator is synthetic: it builds its output from word lists and sentence grammars that the crate holds, reads no file, opens no connection, and uses names from invented syllables and addresses under the reserved `.test` domain. The module README carries the provenance note. Text and email bodies come in English, German, French, Spanish, Italian, Russian, and Chinese. The binary kinds are PNG, GIF, JPEG, PDF, ZIP, GZIP, and raw bytes, with correct lengths, offsets, and checksums and without a compression library. The JPEG kind has the marker structure of a JFIF file but no image scan.

The generator tests measure the duplicate payload ratio over 10,000 bodies per generator type, with the seed unset, with the seeds 0 to 9999, and at 512 bytes, and require at most 1%. Further tests check determinism, the size bounds, and the framing of every format. We described the result in [Modules](../Modules.md#the-content-module).

### Shared page notes

- [Modules](../Modules.md): the table of existing modules has no row for `dns`. MOD-03 added its own row and the section "The content module", and left the dns row to the coordinator.
- Workflows: the module needs no workflow like `mod-dns.yml`, because it has no fixture capture and speaks no protocol. The Rust tests run in the rust job of `ci.yml` through `cargo test --workspace`, and `lint-mod-content` validates the manifest. If the coordinator wants a path filtered job anyway, it would run `make lint-mod-content test-mod-content` on changes under `modules/content/**` and `mk/mod-content.mk`. The tests take about 45 seconds in a debug build, because they generate 10,000 bodies for 25 generator types three times, so `cargo test --release -p fps-module-content` takes about 8 seconds.
- Realism: `python3 -m realism modules` finds modules by `native/Cargo.toml`, `fixtures/capture.sh`, and `fixtures/expected.yaml`. The content module has no capture script, so we expect the job to skip it. We could not run the job locally.
- Contracts: a module calls these functions by listing `{ module: content, version: ">=0.1" }` under `requires` in its manifest, as the scenario contract's function rule allows, and then writing `content.html(size=8192)`. The functions return bytes, so a `set` action can also bind the result. The dependent packages, the smtp, imap, pop3, and ftp modules, should do the same. We did not test a scenario of another module that calls `content`, because none exists yet.
- The root `Cargo.lock` gained the entry of the new crate `fps-module-content`, whose dependencies the workspace already uses.

## [2026-11-06] plan | Batch 11 merged, first Phase 2 batch

Seven Sonnet worker agents built the first Phase 2 batch. The coordinator merged CTL-21 in PR #223, CON-10 in PR #222, ENG-11 in PR #226, MOD-03 in PR #225, CON-05 in PR #221, and TRN-04 in PR #227, with the owner's approval of the two contract changes. A container restart stopped the workers once, and the coordinator saved their uncommitted work as WIP commits and released their leases so new workers could resume. CON-05 changed the agent protocol, and the worker sandbox cannot download Go modules, so the coordinator added the `regen-agentpb` workflow in PR #228, which regenerates the Go bindings on a hosted runner and prints them as a patch that the coordinator applies. IMG-01 in PR #224 waits for its build and boot test on the owner host.

We folded the CON-05 and CON-10 grammar and version text into `contracts/README.md`, added the dns row to [Modules](../Modules.md), a `test-mod-content` row to [Testing](../Testing.md), the TLS module to the Transport row of [Home](../Home.md), and a `mod-tls` workflow that makes tshark decrypt the TLS sample capture. The catalog gains ENG-16 (profiles and distributions in the template engine), ENG-17 (load WebAssembly extensions into sessions), and CTL-24 (throughput calibration in the run loop).

### Shared page notes

None.

## [2026-11-07] ingest | CTL-22 module settings and port locations in the controller

The catalog adapter in `internal/wiring` now fills `Scenario.SettingsSchema` from the `settings` key of the manifest, so the compiler checks `modules.<name>.settings` in the running controller and an installed dns module reports its schema. `internal/store/validate.go` splits port locations as the compiler does. A bare `eth1` or `*/eth1` spreads the port across the available agents that have the interface, `<agent>/<interface>` pins it, and the capacity check and the compiler dry run use those agents. The compiler path pattern covers `modules`, so a settings error names `/modules/<name>/settings`. Tests in both packages read the three examples in `contracts/examples/tests-pending/`. We documented the rules in [Controller](../Controller.md#validation).

### Shared page notes

- [Contracts](../Contracts.md): `port_locations.yaml`, `dns_zone.yaml`, and `filtered_criteria.yaml` now pass validation through the store and the REST API of the controller, so CON-11 can move them to `contracts/examples/tests/`. Its tests that read the directory `tests-pending` need the new path.

## [2026-11-07] ingest | ENG-12 session sampling and capture

ENG-12 added the crate `engine/fps-capture`. It samples sessions by a seeded rate or every nth session, records the bytes of a sampled session through `Tapped` and `TappedDatagram` wrappers, synthesizes Ethernet, IPv4, IPv6, TCP, and UDP frames around them, and writes the frames into a bounded ring of pcapng files with the TLS key log of each session embedded as a decryption secrets block, written next to the file, or both. We updated [Engine](../Engine.md) with a section on sampling, the cost when sampling is off, frame synthesis, the ring, the key log modes, and the tests.

The tshark tests of the crate skip themselves without tshark and fail with `FPS_REQUIRE_CAPTURE_TOOLS=1`. They passed locally on tshark 4.2.2, but no workflow installs tshark for the crate yet.

### Shared page notes

1. Testing, `test-eng` row: the target already runs `cargo test -p fps-capture` through the crate glob in `mk/eng.mk`. The row could name the capture tests, which read the ring back with an independent pcapng reader and, where tshark exists, decrypt TLS sessions from the embedded secrets and from the sidecar key log.
2. CI: no workflow runs the tshark tests of `fps-capture` with `FPS_REQUIRE_CAPTURE_TOOLS=1`. A job in `eng.yml` or a new `eng-capture.yml` could install tshark as the `mod-tls` workflow does and run `cargo test -p fps-capture --test capture`.
3. Implementation Plan and Home: the Engine row may list `fps-capture` as built. The open points that AGT-05 must settle are in the last section of Engine.

## [2026-11-07] ingest | ENG-15 failure reasons and side label in the interpreter and runtime

`FailureKind::reason` in `engine/fps-interp/src/failure.rs` now reports `datagram_rejected` for `DatagramTooLarge` and `DatagramMismatch`, `extension_error` for a `Render` failure whose cause is `TemplateError::Function`, and `template_error` for every other render failure. A WebAssembly function failure reaches the renderer as an `FnError`, so it takes the `Function` path and needs no dependency on `fps-wasm`. `fps-stats` gained `SessionCounters::started` and `ended`, and its session counter set now also registers `sessions.concurrent` and `sessions.duration` with the `side` label. `engine/fps-runtime/src/metrics.rs` registers its series through `SessionCounters` with the worker side and no longer loops over `Reason::ALL`. The unit tests in `failure.rs`, the cases in `tests/failures.rs` and `tests/datagrams.rs`, `tests/series.rs` in `fps-stats`, and `tests/loopback.rs` in `fps-runtime` show the three reasons and both sides in a runtime snapshot. The Engine page describes the new mapping. The evidence is `docs/handoff/ENG-15.md`.

## Shared page notes

- [Engine](Engine), crate table. The `fps-runtime` row can mention that its session series carry the `side` label.
- Follow up for `engine/fps-agent/` (AGT-07). `src/udp.rs` registers its series by hand without `side` and loops over `Reason::ALL`. It can call `fps_stats::SessionCounters::register` with the side and use `started` and `ended`, and map `fps_interp::Reason` to `fps_stats::FailureReason` as `fps-runtime/src/metrics.rs` does. UDP datagram failures now report `datagram_rejected` instead of `pattern_mismatch`, so any criterion or test there that expects the old reason must change. `src/criteria.rs` still has to select `side=client` by default.
- Follow up for the hook failures of the WebAssembly host. `WasmFunctions::take_failure` exposes the `WasmFailure` of the last failed call, but the render path already maps every function error to `extension_error`. A failure of the `on_data` hook has no interpreter path yet, which the runtime package for extensions (ENG-17) must route to `extension_error`.

## [2026-11-07] ingest | CTL-23 side default in metric views, run seeds, and test stability

The API metric views of `controller/internal/metrics` now report the client side unless a caller selects the server side with `Window.Side` or `Aggregator.LatestSide`, which finishes the side default of CON-08 outside the criteria. The run record takes its seed from the compiled plans: the orchestrator no longer draws a seed of its own, leaves it to the compiler when `Config.Seed` is nil, and rejects a plan without a seed, so a run never records seed 0. Two intermittent tests had races in their assumptions, not in the product. `TestCrashMarksOfflineAndFailsPendingCommand` read the offline event as soon as the state was offline, but the manager marks the state first and delivers the event after it released its lock. `TestEveryFailedRunHasAReason/forced_stop` stopped a run when the agent already ran the plan but the orchestrator still waited for the answer to the start command, which gives the reason `stopped while starting` and not `stopped by request`. The test now waits for the log line `run started on every agent`. The workflow `ctl` also runs on changes to `contracts/metrics/**`. The [Controller](../Controller.md) page describes the views, the stop reasons, and the new tests.

### Shared page notes

- [Testing](../Testing.md): a test that waits for an agent state must not read the events of that state without waiting for them, because the manager delivers events after it updates the state.
- The REST contract (`GetRunMetricsParams`) has no `side` parameter, so the API cannot select the server side. A contract change package would add it, and the aggregator already supports it.

## [2026-11-07] ingest | ENG-13 run time rate adjustment

The crate `engine/fps-sched/` now changes the target of a running schedule without a restart. `Schedule::rate_handle()` returns a `RateHandle`, one atomic cell that any thread may set and that the owning worker loads at every `drain`. The arrival process keeps its operational time and only the map to time changes, so the expected count is continuous across a change, with no burst that catches up and no gap. A rate of 0 pauses the schedule and a resume owes nothing. `RateControl` maps a scenario id to the handles of its workers and applies `update` (a total per scenario, divided in proportion to the current worker targets) and `scale` (a factor per scenario, as CTL-21 produces) completely or not at all. An unknown id, a repeated id, a kind mismatch, or an invalid value changes nothing. The tests run on a simulated clock and show new rates within 5% for Poisson arrivals and within 1% for constant arrivals after two changes, a KS test of the rescaled gaps across two changes, and thread safety under concurrent writers. The [Engine](../Engine.md#run-time-rate-adjustment) page describes the behaviour.

### Shared page notes

- [Implementation Plan](../Implementation-Plan.md) and the catalog: AGT-05 should register one `RateHandle` per worker rate under its mix entry name in a `RateControl` and call `update` for `UpdateRates`. The CTL-21 calibration loop can use `scale` with its factors, or send totals, which the agent turns into `update`.
- ENG-10 (`fps-runtime`): a client worker that sleeps while `next_due` is `None` (paused, or at the cap) must wake on its own about every 100 ms to see a new target. `next_due` already returns a time that is not after the clock while a change waits, so a worker that re reads it after a wake ticks at once. The runtime is not changed by ENG-13, because it is outside the paths of the package. A follow up for the runtime should add the bounded sleep and expose the handle of each worker rate.
- `UpdateRates` in CON-05 gives a total per mix entry for the whole agent, and `RateControl::update` implements that division. A mix entry whose workers are all paused divides equally on resume, which differs from the proportional rule only when all current targets are 0.

## [2026-11-07] ingest | ENG-16 profiles and distributions in the template engine

The template compiler of `fps-flow` now follows scenario contract v0.3. It accepts `profiles.<name>`, which renders as `Name: value` and CRLF for each entry in declaration order, and the four functions `dist.pareto`, `dist.lognormal`, `dist.exponential`, and `dist.uniform`, which draw an integer from the session generator and limit it to `cap` (default 2,147,483,647). The draws use inverse transform sampling and Box-Muller, so `fps-flow` gained no dependency. The loader reads the scenario's `profiles` object and folds each reference into text, so `fps-interp` and the runtime needed no change. A literal argument out of range fails at load time, and a computed one fails the render. `contracts/examples/modules/http1/scenarios-pending/web_profile.yaml` loads and checks. We described the design in [Engine](../Engine.md#profiles-and-distributions).

### Shared page notes

- [Testing](../Testing.md): the Rust tests of `fps-flow` gained `tests/profiles.rs` and `src/template/tests_dist.rs`. The statistical tests draw 200,000 samples per function with fixed seeds and compare means and medians within 3%, so they are deterministic and take about 3 seconds in a debug build.
- Contracts: nothing in `contracts/` changed. The example `web_profile.yaml` stays in `scenarios-pending/`, because the controller compiler of CTL does not know `profiles` and `dist` yet. `tests/contract_examples.rs` reads only `scenarios/`, so `tests/profiles.rs` loads the pending file by path. When the controller learns the syntax, a CON package can move the file to `scenarios/`, list it in the manifest, and add its golden dump.
- Controller: the controller compiler, which Go code in `controller/` implements, still rejects `profiles` and `dist`. No work package covers it yet, so the coordinator may want a CTL follow-up that teaches it the two roots before a plan can carry such a scenario.
- Implementation Plan: the follow-up ENG-16 of batch 11 is done.

## [2026-11-07] plan | Batch 12 merged

Sonnet worker agents built batch 12, and the coordinator merged ENG-15 in PR #233, ENG-16 in PR #234, ENG-13 in PR #235, ENG-12 in PR #236, CTL-23 in PR #238, and CTL-22 in PR #237. A stopped launch left leases on CTL-22 and CTL-23, which the coordinator released before it dispatched them again. CTL-23 found that the two intermittent controller tests raced in their own assumptions and fixed both, and CTL-22 merged after it picked up that fix. IMG-01 now builds a static musl agent and a static controller, so the image no longer depends on the host's C library, and it waits for the owner host test.

We added the `eng-capture` workflow, which runs the tshark tests of `fps-capture` with `FPS_REQUIRE_CAPTURE_TOOLS=1`, a row for it in [Testing](../Testing.md), and the Home status. The catalog gains ENG-18 (rate handles and paused worker wake in the runtime, which AGT-05 now depends on), CTL-25 (scenario contract v0.3 in the controller registry), and CON-12 (side selection in the run metrics API).

### Shared page notes

None.

## [2026-11-08] ingest | CON-11 module settings in the agent protocol

`ModuleRef.settings` (field 6, `google.protobuf.Struct`) carries the module settings of a test to the agent, and the protocol moves from 0.2.0 to 0.2.1. We chose a patch number because the controller admits agents by major and minor (`DefaultEngineAPIs` lists `0.1` and `0.2`), so 0.3.0 would have refused every agent. The Rust agent mirrors the field in `proto.rs`, `plan.rs`, and `convert.rs`, accepts `modules[].settings` in a plan file, and reports `engine_api` 0.2.1. A unit test round trips a plan with nested settings through the generated types. `port_locations.yaml`, `dns_zone.yaml`, and `filtered_criteria.yaml` moved from `contracts/examples/tests-pending/` to `contracts/examples/tests/`, and the Go tests that read the old directory now read the new one. We documented the change in [Contracts](../Contracts.md#module-settings-in-the-agent-protocol).

### Shared page notes

- [Controller](../Controller.md): the sentence about the tests under `contracts/examples/tests-pending/` now applies to `contracts/examples/tests/`. `TestPendingExamplesValidateThroughTheAPI` is renamed `TestSettingsExamplesValidateThroughTheAPI` and `TestValidatePendingExamples` is renamed `TestValidateSettingsExamples`.
- [Agent](../Agent.md) and the dns module README: the agent carries `modules[].settings` and reports `engine_api` 0.2.1, and AGT-07 applies the settings. The README sentence that the protocol has no field for them is out of date.
- Implementation Plan and Work Packages: `ENGINE_API` and `DefaultEngineAPI` in the controller (`controller/internal/api/capabilities.go`, `compiler/compile.go`) stay at 0.2.0, which still admits 0.2.1 agents. A later package may raise them to 0.2.1 so the controller sends settings only to agents at 0.2.1 or later.

## [2026-11-08] ingest | ENG-18 rate handles and paused worker wake in the runtime

The crate `engine/fps-runtime/` now exposes the rate handles of its client workers. Each client worker builds its schedule before it reports ready and reports the `RateHandle` with the name of its mix entry, and `Runtime::start` registers all handles in one `fps_sched::RateControl`, which `RuntimeHandle::rate_control()` returns as an `Arc`. The entry name is the new optional field `FlowRef::entry`, or the scenario name when it is `None`. A client worker now sleeps at most 100 ms, so a worker paused at rate 0 or held at the cap sees a new target within 100 ms. An invalid schedule now fails `Runtime::start` and no longer ends the worker after the start. Two loopback tests cover the change: one pauses a scenario, resumes it, and changes its rate twice through `RateControl` and finds every window within 15 percent on wall time, and one uses a snapshot interval of 30 seconds to show that a paused worker wakes within 300 ms of a resume, which fails without the bounded sleep. The [Engine](../Engine.md#run-time-rates) page describes the behaviour and the API.

### Shared page notes

- AGT-05 (`engine/fps-agent/`): keep `let control = handle.rate_control();` from the TCP `RuntimeHandle`, set `FlowRef::entry = Some(mix_entry.id.clone())` for every flow in `assemble.rs` (today `FlowRef::new` leaves it `None`, so the registry keys by scenario name, which is wrong when two entries share a scenario), and serve `UpdateRates` with `control.update(&[(entry_id, Objective::SessionsPerSecond(total))])`, or `control.scale(...)` for CTL-21 factors. The UDP runtime in `fps-agent/src/udp.rs` has its own workers and no handles yet, so UDP mix entries are not in the registry and AGT-05 must decide how `UpdateRates` treats them (the Engine page notes the gap).
- Testing page: the runtime rate test measures wall time with a 15 percent tolerance, which is flaky only on a host that starves threads for more than about 100 ms.

## [2026-11-08] ingest | CTL-13 HTML report

The package `controller/internal/report/html` renders the run report of CTL-09 as one self contained HTML page with a summary, the criteria with observed values, results, and reasons, the realism results, and inline SVG line charts of the per second series. The page has an inline style sheet, follows `prefers-color-scheme`, prints well, and makes no external request. Golden pages for the pass, fail, degraded, and labeled reports and a parser based check for external references guard it. The [Controller](../Controller.md) page has a section `HTML report`.

### Shared page notes

- Controller REST: `GET /v1/runs/{id}/report?format=html` is in the OpenAPI contract and answers 501 from `report.API.GetRunReport`. A follow up in `controller/internal/report/` must call `html.FromReport` and `html.Render`, with samples from `Aggregator.Samples`, and serve the body as `html.ContentType`. CTL-13 owns only the new subpackage, so the handler change is left out.
- Objective: `report.Report` does not hold the load objective, so the page takes it from `html.Options.Objective`. The handler needs the configuration of the run to fill it.
- Realism: the report has an empty `realism` list, and the page shows rows once `Options.Realism` has them.
- Testing: the new Make targets `lint-ctl-report-html` and `test-ctl-report-html` are in `mk/ctl.mk`. `lint-ctl` and `test-ctl` already cover the package.

## [2026-11-08] ingest | CTL-26 Serve the HTML report

`GET /v1/runs/{id}/report?format=html` now answers 200 with the page of `report/html`, the content type `text/html; charset=utf-8`, and `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'`. The handler builds the report as for JSON and adds the per second samples of the run (`report.SampleSource`, set by `NewAPI` from the aggregator) and its objective (`report.ObjectiveSource`, `report.ConfigObjectives` over the configuration store). `report` cannot import `report/html`, so the page comes from a `report.HTMLRenderer` function that `html.Renderer` implements. The [Controller](../Controller.md) page has the details in `HTML report`, section `Serving`.

### Shared page notes

- Wiring: `controller/internal/wiring/controller.go` gained `htmlReport`, called on the `report.API` of `New` and of `SetReport`. `cmd/fps-controller` is unchanged. CTL-27 edits the same package, so expect a small merge in `controller.go`.
- Testing: the API tests are in `controller/internal/report/html/serve_test.go` and run under the existing `lint-ctl-report-html` and `test-ctl-report-html` targets, which cover the subpackage. The `report` package targets cover the rest. No new target.

## [2026-11-08] ingest | CTL-15 mutual TLS between controller and agents

The package `controller/internal/pki/` gives the control channel mutual TLS. `pki.Open` generates an ECDSA P-256 controller CA on the first start and stores `ca.key` with mode 0600 in a 0700 directory, and it refuses a loose key, half a CA, a mismatched pair, or a damaged state. `NewToken` creates a single use enrollment token for one agent identity with an expiry, and the state keeps only a SHA-256 digest that the check compares in constant time. `Enroll` exchanges a valid token and a CSR for a 24 hour client certificate whose subject common name is the agent id, `Renew` replaces a certificate that the agent presents before it expires, and `Revoke` ends an identity through an allow list of issued serials, so a certificate without a record fails closed. `ServerTLSConfig` builds the gRPC server configuration with `RequireAndVerifyClientCert`, and `Handler` with `EnrollTLSConfig` serves `POST /enroll` and `POST /renew`. Tests on real TLS connections over loopback show that a fresh certificate is accepted and that no certificate, a certificate of another CA, an expired certificate, and a revoked identity are rejected, and that a reused or expired token is refused. The [Controller](../Controller.md#mutual-tls) page describes the package and the wiring that remains.

### Shared page notes

- The package is not wired into the gRPC server or the agent. The Controller page lists six changes of the controller wiring (CTL-17 owner or a follow up) and four changes of the Rust agent (AGT follow up). `agents.PeerCertIdentity` already reads the common name, so the agent manager needs no change for the identity, only a method that ends one session for `Config.OnRevoke`.
- Contract question for the owner: enrollment is served as an HTTPS endpoint of `pki`, which needs no proto change but adds an HTTP client to the agent. `Enroll` and `Renew` RPCs in `fps.agent.v1` would reuse the tonic stubs. Operators also need token and revoke operations in the OpenAPI contract, or a subcommand of the binary.
- [Testing](../Testing.md) and the Makefile: `make test-ctl-pki` and `make lint-ctl-pki` run the package alone; `make lint-ctl test-ctl` already cover it.
- `docs/wiki/Image.md` (IMG-01, pull request #224) says the controller and gRPC are plain until TLS lands. That note stays true until the wiring follow up merges.
- [Agent](../Agent.md): the line that mutual TLS waits for CTL-15 on the controller side becomes "the agent needs the TLS channel, enrollment, and renewal described on the Controller page".

## [2026-11-08] ingest | CLI-01 Python SDK

The new package `sdk/python/` provides `fixingpoint`, a Python 3.10 client of the controller API with no runtime dependency. A committed generator, `sdk/python/scripts/generate_client.py`, turns `contracts/openapi/fps-api-v1.yaml` into `fixingpoint/_generated.py`, which holds TypedDicts and one method per operation, and `--check` fails when the committed file drifts from the contract. `Client` adds bearer token support, problem detail errors, and the helpers `start_run` (from a config id or document), `wait_for_run` (timeout, exponential backoff, failure reason), `get_report` (JSON, CSV, HTML), and `run_and_report`. The 30 tests run against a standard library stub server that answers each operation with the examples of the OpenAPI document. We described the design in [SDK](SDK).

### Shared page notes

- Home and sidebar: link the new page [SDK](SDK) once the batch merges.
- Testing: add the SDK row, `cd sdk/python && python3 -m pytest -q` for the tests and `python3 scripts/generate_client.py --check` for the currency check, which needs PyYAML from `sdk/python/requirements-dev.txt`.
- Coding Standards: the SDK follows the Python section (ruff, `mypy --strict`, pytest). The generated file is excluded from ruff and from mypy errors.
- Makefile area: no `mk/cli.mk` exists, and the package may not add shared files, so `make lint test` does not run the SDK yet. Suggested file, which CLI-02 can extend for the Go client: `LINT_TARGETS += lint-cli-sdk`, `lint-cli-sdk: ruff format --check`, `ruff check`, and `mypy --config-file sdk/python/pyproject.toml sdk/python/fixingpoint sdk/python/scripts sdk/python/tests`, all with `cd sdk/python`; `TEST_TARGETS += test-cli-sdk` with `cd sdk/python && $(PYTHON) -m pytest -q`.
- CI: no workflow covers `sdk/python/`. A new `.github/workflows/cli-sdk.yml` is needed: triggers on `sdk/python/**`, `contracts/openapi/**`, and `.github/**`; one job on `ubuntu-24.04` with `actions/setup-python@v5` at 3.12, `pip install -r sdk/python/requirements-dev.txt`, then the commands above. Add a matrix entry for Python 3.10 for the tests only, because the SDK promises 3.10 and the repository CI uses 3.12 everywhere else.
- Contracts: the OpenAPI document has no per operation response examples, only `examples` on a few properties. The stub therefore builds bodies from the schemas. A CON package could add `examples` to the responses of `getRun`, `getRunReport`, and `startRun`, and the stub would use them without change. The SDK does not generate the SSE stream `streamRunMetrics`, which a follow-up may add with a small iterator helper.
- Implementation Plan: CLI-01 is done once merged.

## [2026-11-08] ingest | CTL-25 scenario contract v0.3 in the controller registry

The module registry now validates scenario files, which it did not do before: it read only the `scenario` name and left the rest to later stages. `internal/registry` embeds `contracts/schemas/scenario.schema.json` (v0.3) and checks every scenario that the manifest lists and every `scenarios-pending/*.yaml` file against it. A small Go parser for the template grammar then applies the v0.3 rules of CON-10 to the action templates: `profiles.<name>` must name a profile that the scenario declares, and `dist.pareto`, `dist.lognormal`, `dist.exponential`, and `dist.uniform` follow the argument and literal range rules. A module whose scenario declares profiles and calls dist installs, and a scenario with an undeclared profile is rejected with a finding at `file:<path>#<JSON Pointer>`. See [Controller](../Controller.md#install).

### Shared page notes

- Testing: `controller/internal/registry/scenario_test.go` adds the schema copy equality test, installs of the example `web_profile.yaml` (pending and listed), and a table of rejected profile and dist cases. `make test-ctl-registry` and `make lint-ctl-registry` run the package alone.
- Contracts: nothing changed. `go generate ./internal/registry` now refreshes the scenario schema copy as well. The CON-10 note says the controller compiler does not know the syntax, and this package did not change `internal/compiler`, so a plan that carries such a scenario still needs a follow-up there.
- Implementation Plan: CTL-25 of batch 12 is done once merged.

## [2026-11-08] plan | Batch 13 merged, image passes on the owner host

The owner host built the qcow2 image of IMG-01 and passed all 26 boot checks, after IMG-01 switched to a static musl agent and a static controller and the coordinator fixed the Packer output directory that the host test found. The coordinator merged IMG-01 in PR #224, CTL-25 in PR #243, CLI-01 in PR #245, ENG-18 in PR #246, CTL-13 in PR #244, CTL-15 in PR #247, and CON-11 in PR #248, whose Go bindings the `regen-agentpb` workflow regenerated. CON-11 moved the three pending example tests into `contracts/examples/tests/` and set the agent protocol to 0.2.1.

We added the `cli-sdk` workflow, linked [Image](../Image.md) and [SDK](../SDK.md) from Home and the sidebar, added the SDK row to [Testing](../Testing.md), and updated the Home status. The catalog gains CTL-26 (serve the HTML report), CTL-27 (mutual TLS in the controller), and AGT-08 (mutual TLS and enrollment in the agent).

### Shared page notes

None.

## [2026-11-08] ingest | CTL-11 module signing and signed index

The controller has a new package, `internal/registry/signing`, that signs and verifies module archives and a registry index with Ed25519 from the standard library. An archive signature covers the UTF-8 bytes of the module tree digest, as `ModuleRef.signature` in CON-05 defines it, and `ArchiveDigest` computes that digest from a tar archive without unpacking it. The signed index has a canonical JSON form (sorted modules, fixed key order, no escapes, a `serial` against replay) and a `SignedIndex` file. Key ids derive from the public key. A trust store keeps active, retired (verifies strictly before a cutoff), and revoked (never verifies) keys and reads and writes a JSON file of public keys. Verification fails for a modified archive or index, an unknown, revoked, or expired key, a wrong key id, and a truncated signature. Nothing calls the package yet. See [Controller](../Controller.md#module-signing-and-signed-index) for the interface, the rotation procedure, and what install, the compiler, and the agent must do.

### Shared page notes

- Testing: `make test-ctl-signing` and `make lint-ctl-signing` (in `mk/ctl.mk`) run the package alone, and `make test-ctl` covers it. The tests include golden vectors that an agent verifier can reuse, and a test that `ArchiveDigest` equals `registry.TreeDigest`.
- Implementation Plan: CTL-11 of batch 13 is done once merged. AGT-04 (signature verification in the agent, which depends on CTL-11 and CON-05) can start from the golden vectors and the rules in the Controller page.
- Follow ups for the coordinator to file: (1) wire `VerifyArchive` and the trust policy into `Registry.Install`, with a development setting for unsigned modules, and store the signature next to the index entry; (2) have the compiler fill `ModuleRef.signature` and `signature_key_id` from the stored signature; (3) a publisher command that generates keys, signs archives, and writes the signed index; (4) the setting that points the controller at a trust store file.

## [2026-11-08] ingest | AGT-05 capture and rate update handlers

The agent in `engine/fps-agent/` now serves the three v0.2 commands of CON-05. `UpdateRates` maps each entry to a total for the whole agent and applies all of them or none, across two registries: the `RateControl` that `fps-runtime` fills for TCP client workers, and a registry of its own that the UDP workers of `src/udp.rs` fill, so UDP entries are driven too. `assemble.rs` sets `FlowRef::entry` to the mix entry id. `StartCapture` builds an `fps-capture` ring that samples every session and puts it into a cell that the workers read when a session opens, so a capture that starts mid run reaches them. `StopCapture`, a limit, and the end of the run end a capture. The agent joins the ring files, oldest first, into one pcapng file, which is valid because each ring file is a complete section, and reports the size, the packet count, and the SHA-256 of that file. The file stays on the agent at a path that the controller computes from the plan id, the capture id, and the agent's capture directory, because CON-05 defines no transfer. The [Agent](../Agent.md#run-time-rates-and-captures) page has the details. The evidence is the component test `tests/run_control.rs`, where a fake controller changes the rates of a TCP and a UDP entry, starts a capture in the middle of the run, stops it, and reads the file back with its digest and packet count checked.

Findings:

- TCP sessions are not captured. `fps-runtime` opens its sessions with the kernel stream type and offers no tap hook, so the cell reaches the UDP workers only. A follow up in `fps-runtime` must read `CaptureCell` (or an equivalent shared cell) when a session opens and wrap the stream with `Capture::tap`.
- `StartCapture` refuses a non empty `filter` (`INVALID_ARGUMENT`), a named `port` and a non zero `snap_length` (`UNIMPLEMENTED`). `fps-capture` samples whole sessions and has no pcap-filter compiler, no per port tap, and no snap length. CTL-14 (filtered captures) must expect these errors until an engine package adds them.
- `StopCaptureResult.dropped` counts dropped sessions and not packets, and a capture that fills its ring (64 MiB by 8 files by default) loses its oldest sessions.
- The agent runs one capture at a time.
- The pre existing ENG-15 follow up for `src/udp.rs` (register series with the `side` label through `SessionCounters`, `Reason` mapping) is not part of this package and stays for AGT-07.

### Shared page notes

- Engine, open points of the capture section: point 1 is half done. The agent builds the `Capture` from the command and keeps a shared cell, which only the UDP workers of the agent read. Point 3 is settled by AGT-05: the digest covers the concatenation of the ring files, one pcapng file. Point 2 is unchanged.
- Engine, run time rates: the UDP workers of `fps-agent` now register their rate handles in `UdpRuntime::rate_control()`, so the gap that the section names is closed.
- Testing: `tests/run_control.rs` runs for about 25 seconds, because it measures session rates over half second snapshot windows. Its tolerances are wide (a paused entry below 4 per second, a resumed one above 60 of 120).
- CON-05 follow up for the owner: define how the controller fetches a capture file. Until then the file stays on the agent.

## [2026-11-09] ingest | CTL-27 mutual TLS in the controller

The controller serves the agent gRPC service over mutual TLS by default. `wiring.New` opens the CTL-15 authority from `pki_dir` (default `data_dir/pki`), the gRPC server uses `ServerTLSConfig` and keeps `PeerCertIdentity`, and a second listener (`enroll_listen`, default `localhost:8445`) serves `POST /enroll` and `POST /renew` over `EnrollTLSConfig`. The new settings are `pki_dir`, `tls_names`, `enroll_listen`, `admin_socket`, and `insecure_plain_grpc`, with the flags `-pki-dir`, `-tls-names`, `-enroll-listen`, `-admin-socket`, and `-insecure-plain-grpc`. The agent manager gained `EndSession`, which the authority calls on revocation, and it refuses a certificate that expired and ends the session of an idle agent whose certificate expired. Operators mint tokens and revoke identities with `fps-controller token` and `fps-controller revoke`, which call a unix admin socket (mode 0600) of the running controller, so the controller stays the only writer of the PKI state. A token mint also adds the identity to the inventory. With certificates `agent_auto_enroll` decides whether a valid certificate for an identity outside the inventory is admitted, and it never admits an agent without a certificate. The plain mode stays behind `insecure_plain_grpc` and logs `INSECURE` warnings. Tests with real TLS show that an agent with no certificate, a certificate of another CA, another identity, or a revoked certificate cannot register, and `TestEndToEndMutualTLS` runs the binary with a Go fake agent through minting, enrollment, registration, revocation, and a new enrollment. The [Controller](../Controller.md#mutual-tls-in-the-controller) page describes the design.

### Shared page notes

- [Image](../Image.md) (IMG-01) says in item 1 of its trust notes that the controller serves plain gRPC until the TLS packages land. That is no longer true, and the image breaks until it follows: the controller of the image (`image/files/etc/fps/controller.yaml` and the unit `fps-controller.service`) now requires mutual TLS on `grpc-listen`, but the agent of the image (`fps-agent-start`) dials `http://` with no certificate, so the pair cannot register. Until AGT-08 gives the agent TLS, the image can set `insecure_plain_grpc: true` in `controller.yaml`, which keeps the old behavior with loud warnings, and after AGT-08 it must write an enrollment token for the agent (run `fps-controller token -agent-id <id>` on first boot, after the controller starts) and pass the CA file from `/var/lib/fps/pki/ca.crt`. The unit passes `-grpc-listen ${FPS_MGMT_ADDR}:8444`, and the controller adds that host to its certificate names, so the image needs no `tls_names`, but it must pass `-enroll-listen ${FPS_MGMT_ADDR}:8445` too and open the port 8445 in `isolation.nft`.
- [Agent](../Agent.md): line 81 ("The controller speaks plain TCP until CTL-15 adds mutual TLS") becomes "The controller requires mutual TLS unless it runs with `insecure_plain_grpc`, so the agent dials `http://` addresses only against a controller in that mode", and line 155 ("Mutual TLS waits for CTL-15 on the controller side") becomes "Mutual TLS, enrollment, and renewal wait for AGT-08, and the controller side is done (CTL-27)".
- [Testing](../Testing.md) and the Makefile: `make test-ctl-tls` and `make lint-ctl-tls` (in `mk/ctl.mk`) run the CTL-27 tests alone, and `make lint-ctl test-ctl` covers them. `TestEndToEndMutualTLS` builds the binary and opens a unix socket and real TLS connections on loopback.
- Edits outside the paths of the package, which the owner asked for and which CTL-27 could not avoid: `controller/internal/app/` gained the five settings, because the YAML keys live in `app.Config` and an unknown key is an error, and the two scripts that start the controller with the real Rust agent (`engine/fps-agent/tests/controller_e2e.sh` and `tests/gates/gate1/run.sh`) set `insecure_plain_grpc: true` until AGT-08.
- Contract and plan: no contract changed. AGT-08 needs the pieces that the Controller page lists under "What the agent must change", and it can read the CA from `pki_dir/ca.crt` or pin the fingerprint that the controller logs as `ca_sha256`.

## [2026-11-09] ingest | IMG-02 first boot roles and tuning

IMG-02 adds a role selector and tuning profiles to the appliance image. The seed writes `/etc/fps/role.env` through cloud-init `write_files`, with `FPS_ROLE` set to `controller`, `agent`, or `all-in-one` (the default, which keeps the behavior of IMG-01). `fps-role.service` marks, enables, and disables the units of the role at every boot, and the controller and agent units start only when their marker exists. `fps-tune.service` applies the profile of the role. The agent profile isolates CPUs (`isolcpus`, `nohz_full`, `rcu_nocbs`, and `taskset` for the agent), reserves 2 MiB hugepages, sets the sysctls of the agent (port range, `somaxconn`, file limits) and loads the loopback notrack table when `nf_conntrack` is loaded, all sized from the CPU count and the memory of the VM. The kernel options need one reboot, which the VM does by itself, and the step is idempotent and records its result in `/etc/fps/tune.applied`. The controller role has no tuning, and all-in-one gets the sysctls only. `image/boot-test.sh` takes `--role controller|agent|all-in-one|all`, seeds the role, and checks which units run and which do not, plus the tuning (`/proc/cmdline`, isolated CPUs, hugepage count, agent pinning). The new page section is [Image](Image#roles-and-tuning).

The sandbox has no KVM. We ran ShellCheck, `make lint-img test-img`, and the offline tests of the role parser and the tuning logic (`image/tests/role-test.sh` and `image/tests/tune-test.sh`, with a fake systemctl, update-grub, sysctl, and nft). The owner's host runs the boot test for each role.

### Shared page notes

- [Testing](Testing): `make test-img` now also runs two offline tests (`role-test.sh`, `tune-test.sh`), and the boot test has a `--role` option. The agent role boots with 4 CPUs and 4 GiB.
- `mk/img.mk` lists the new scripts in `IMG_SHELL_FILES`.
- `agent_auto_enroll` stays true in every role, so a controller VM accepts any agent on its management network without enrollment. CTL-27 and AGT-08 should decide how the controller role narrows this.
- IMG-04 (CI boot test) should boot `--role all-in-one` first, and the agent role there needs a runner with at least 4 vCPUs and 4 GiB, plus time for the self reboot.

## [2026-11-09] ingest | CTL-28 signature checks at install and in plans

`Registry.Install` now verifies the signature of a module archive before it unpacks, when the controller has a trust store. The registry copies the archive to a staging file, runs `VerifyArchive`, unpacks the same bytes, and checks that the unpacked tree has the signed digest. A modified archive, an unknown, revoked, or expired key, and a bad or truncated signature fail with `ErrUntrusted`, which wraps the cause from the signing package. A module without a signature fails too, unless the development setting `allow_unsigned_modules` is on. Without a trust store (`trust_store_file`) the registry requires nothing and logs a warning, so existing setups and the example modules keep working. The index entry stores the signature (base64) and the key id, and the compiler copies both into `PlanModule.signature` and `signatureKeyId`. The REST operation reads the signature from the headers `X-Module-Signature` and `X-Module-Signature-Key-Id`. See [Controller](../Controller.md#signature-checks-at-install-and-in-plans) for the rules and the tests.

### Shared page notes

- Testing: `make test-ctl-trust` (in `mk/ctl.mk`) runs the registry, compiler, app, and wiring packages. The registry tests reuse the key of the CTL-11 golden vectors.
- Implementation Plan: CTL-28 of phase 2 is done once merged. Follow ups for the coordinator: (1) the OpenAPI contract should name the two signature headers of `installModule`, and the 403 response, in a CON package; (2) a publisher command that generates keys and signs archives, which CTL-11 already listed, is still open; (3) the CLI should send the headers when it installs a signed module; (4) the flag form of the two settings (`-trust-store-file`) belongs to `controller/cmd/fps-controller`, outside this package.
- Paths outside the catalog entry: the package edited `controller/internal/app/config.go` (two keys, additive), `controller/internal/wiring/controller.go` (passes the two settings to `registry.Open`), and `controller/internal/wiring/adapters.go` (copies the stored signature into `compiler.ModuleRef`), because without the wiring the settings and the plan fields would have no effect.

## [2026-11-09] ingest | CON-12 side selection in the run metrics API

`GET /v1/runs/{id}/metrics` and `GET /v1/runs/{id}/metrics:stream` take the optional query parameter `side` (`client` or `server`, default `client`), and the controller API moves from 0.3.0 to 0.4.0. We chose a minor number because the change adds a parameter, as CON-07 added fields, and the REST version has no admission rule like the `engine_api` rule of CON-11. Omitting `side` keeps the client side answer. The handler in `controller/internal/metrics/rest.go` passes the side to `Window.Side` and `Aggregator.LatestSide`, and `api.APIVersion` names 0.4.0. The UI schema and the Python SDK are regenerated, and `api.gen.go` waits for the coordinator's regeneration. We documented the change in [Contracts](../Contracts.md#side-selection-in-the-run-metrics-api).

### Shared page notes

- [Controller](../Controller.md): the metrics endpoints accept `side`, and the controller API is at 0.4.0.
- Testing: the Go test job fails on the generated code currency test until `api.gen.go` is regenerated on this branch.

## [2026-11-09] ingest | CTL-29 rebuild the agent inventory after a restart

The controller now rebuilds the agent inventory from the PKI state at start. `pki.Authority.ValidIdentities` returns the sorted identities that hold a certificate which the CA issued, which revocation did not end, and whose `NotAfter` is still ahead of the authority clock. `agents.Manager.Seed` adds those identities as enrolled agents without labels, skips identities that the inventory already holds and identities outside the Id pattern, and returns the identities that it added. `wiring.New` calls `c.Agents.Seed(c.PKI.ValidIdentities())` once after it creates the manager, which closes the known gap of CTL-27: an agent with a valid certificate registers again after a restart with `agent_auto_enroll` off. A revoked identity, an identity with only expired certificates, and an identity with only an unused token are not seeded. Operator labels and reservations are still in memory only, so a restart drops them. `TestRestartRebuildsInventoryFromPKIState` covers enrollment, a restart from the same state directory, a revoked and an expired identity, and `TestSeed` and `TestValidIdentities` cover the two methods. The [Controller](../Controller.md#agent_auto_enroll-with-certificates) page describes the behavior.

### Shared page notes

- Edit outside the paths of the package: one three-line call in `controller/internal/wiring/controller.go` (guarded by `c.PKI != nil`), because the manager and the authority meet only there. No setting, flag, contract, or make target changed; `make lint-ctl test-ctl` covers the new tests.
- [Testing](../Testing.md): the acceptance test lives in `internal/agents` and imports `internal/pki`, so it runs without a TLS listener. A wiring level test that restarts `wiring.New` on one data directory would also be worth adding, and it belongs to a package that CTL-29 does not own.

## [2026-11-09] plan | Batch 14 merged

The coordinator merged CTL-11 in PR #256, CTL-26 in PR #255, CTL-27 in PR #257, CON-12 in PR #254, and AGT-05 in PR #259, with the owner's approval of CON-12 and of the HTTPS enrollment endpoint for mutual TLS. The regen workflow gained a package input in PR #253, which regenerated the REST API types for CON-12. Since CTL-27 the controller requires mutual TLS on agent gRPC, so the image of IMG-02 sets the explicit `insecure_plain_grpc` flag until AGT-08 gives the agent mutual TLS. IMG-02 waits for its boot tests on the owner host.

We applied the shared page notes to [Agent](../Agent.md), [Controller](../Controller.md), and [Home](../Home.md). The catalog gains ENG-19 (capture TCP sessions in the runtime), CTL-28 (verify module signatures at install and in plans), and CTL-29 (rebuild the agent inventory after a restart). How the controller fetches a capture file from an agent is an open owner decision, because CON-05 defines no transfer.

### Shared page notes

None.

## [2026-11-09] ingest | AGT-08 mutual TLS and enrollment in the agent

`fps-agent connect` dials an `https://` controller over mutual TLS with rustls (the ring provider, as in `fps-module-tls`) and keeps `http://` for a controller that runs with `insecure_plain_grpc`. The new module `fps_agent::identity` trusts the controller CA from a CA file (`--tls-ca`), from the CA that an earlier enrollment stored, or from a pinned SHA-256 fingerprint (`--tls-ca-sha256`, the `ca_sha256` that the controller logs). When `--cert-dir` holds no valid certificate, the agent makes an ECDSA P-256 key (file mode 0600), sends a CSR with the common name set to `--agent-id` and a one time token to `POST /enroll` over HTTPS at `--enroll-address` (default: the controller host, port 8445), writes the key and certificate atomically, and deletes the token file or unsets the variable. The token comes from `--enroll-token-file` or from `--enroll-token-env` (default `FPS_ENROLL_TOKEN`) and never from the command line. A task calls `POST /renew` at `renew_at` on its own HTTPS connection, which never touches the open session, so the agent never redials just to renew (D12 item 12). A handshake failure, `UNAUTHENTICATED`, a refused token, and a missing trust anchor are permanent: the agent aborts any run and exits with code 2 and a message that names the cause. An unreachable controller and `PERMISSION_DENIED` still redial with the limit of D12 item 11. A token file that exists at a dial replaces a valid certificate, which is how an operator re-enrolls an agent after `fps-controller revoke`. `tests/mtls.rs` runs a fake enrollment endpoint and a fake controller over mutual TLS (14 tests), `tests/controller_e2e.sh` now mints a token with the real controller, enrolls the real agent, runs a plan over mutual TLS, and checks the handshake failures against the real controller, and a throwaway Go server around the real `pki` package accepted the agent's CSR, issued and verified its certificate, and refused it after `Revoke` with exit code 2. The [Agent](../Agent.md#mutual-tls-and-enrollment) page describes the design.

### Shared page notes

- [Image](../Image.md) and `image/` (not edited here): to drop `insecure_plain_grpc` from `image/files/etc/fps/controller.yaml` the image needs four changes.
  1. **Provision a token.** On the all in one VM an `ExecStartPre=` helper of `fps-agent.service` (next to `fps-init-token` of the controller unit) runs when `/var/lib/fps-agent/pki/agent.crt` and the token file are both missing. It waits up to 30 seconds for the admin socket `/var/lib/fps/pki/admin.sock`, then runs `fps-controller token -agent-id "$FPS_AGENT_ID" -ttl 10m -config /etc/fps/controller.yaml` with `umask 077` into `/var/lib/fps-agent/enroll.token`. On a separate agent VM the operator mints the token on the controller (`fps-controller token -agent-id <id>`) and hands it over through the cloud-init user data that `fps-role` reads, which writes the same file. Never put a token in `FPS_AGENT_EXTRA_ARGS` or any other command line. The agent deletes the file after it enrolls, so a reboot does not enroll again, and a leftover file makes it enroll again.
  2. **Pass the flags.** `fps-agent-start` builds the default URI as `http://${FPS_MGMT_ADDR}:8444` and it must say `https://${FPS_MGMT_ADDR}:8444`, and it adds `--cert-dir /var/lib/fps-agent/pki --tls-ca /var/lib/fps/pki/ca.crt --enroll-address "${FPS_MGMT_ADDR}:8445" --enroll-token-file /var/lib/fps-agent/enroll.token`. The unit gets `StateDirectory=fps-agent` with mode 0700. An agent on another VM needs the CA certificate in its cloud-init payload for `--tls-ca`, or `--tls-ca-sha256` with the weaker first exchange that the Agent page describes. A controller URI that names a DNS name or an address other than `FPS_MGMT_ADDR` needs `-tls-names` on the controller.
  3. **Open the enrollment port.** `isolation.nft` lists `{ 22, 8443, 8444 }` for the management address and needs 8445, and `fps-controller.service` needs `-enroll-listen ${FPS_MGMT_ADDR}:8445`, because the controller listens on `localhost:8445` by default.
  4. **Remove the stopgap.** Delete `insecure_plain_grpc: true` and its comment. `agent_auto_enroll: true` can stay, and it should, because the inventory lives in memory and a restart of the controller empties it while the agents keep valid certificates.

  The agent now exits with code 2 on a failure that redialing cannot fix, and `fps-agent.service` has `RestartPreventExitStatus=2`, so systemd does not restart it. That fits a bad CA or a refused token, and after a revocation the operator mints a new token, writes it to the token file, and restarts the unit.
- [Controller](../Controller.md): the section "What the agent must change" is done, and "Plain mode" says that the plain mode exists "until the Rust agent has TLS (AGT-08)". It can say that the agent has TLS since AGT-08 and that only the image and `tests/gates/gate1/run.sh` still use the plain mode. The sentence "The Rust agent has no TLS yet" in the Mutual TLS section needs the same change. For item 4 it can point to [Permanent failures](../Agent.md#permanent-failures).
- [Testing](../Testing.md): `make test-agt` now includes `tests/mtls.rs`, which needs no root and no Go. `make test-agt-controller` (the `controller-e2e` job of `agt.yml`) needs `openssl` besides curl, tar, and python3, and it now covers enrollment, mutual TLS, a wrong CA, a revocation, and a new enrollment.
- `Cargo.lock` changed, which is a shared file that the package could not avoid: `tonic` gained the feature `tls-ring`, so the lock gains `tokio-rustls` and `time-macros`, and the dev dependency `rcgen` with `x509-parser` (the fake enrollment endpoint reads the CSR of the agent) adds `x509-parser`, `asn1-rs`, `der-parser`, `oid-registry`, `nom`, `data-encoding`, `thiserror` 1.x, and their helpers. The licenses job (`cargo deny`) did not run here, because cargo-deny is not installed, but the `license` field of every new crate reads MIT or Apache-2.0, and `thiserror` 1.x next to 2.x only triggers the `multiple-versions` warning.
- `tests/gates/gate1/run.sh` still starts the controller with `insecure_plain_grpc: true` and the agent with an `http://` address, and both keep working, so the package left it alone. Switching it means the same four changes as `controller_e2e.sh`: an `enroll_listen`, a token, `--cert-dir`, and `--tls-ca`.
- Findings for the coordinator and the owner. (a) The controller sends only its leaf certificate in the TLS handshake. If `serverCertificate` in `controller/internal/pki/tlsconfig.go` also sent the CA certificate (`Certificate: [][]byte{der, caDER}`), the agent could verify a pinned fingerprint before it sends the token, and `--tls-ca-sha256` would be as safe as a CA file. This is a CTL follow up of one line plus a test, and the agent code would then need a verifier that looks for the pinned certificate in the chain. (b) A pinned fingerprint that does not match is detected after the exchange, so the token is spent. (c) The agent renews with the key it enrolled with. A key rotation needs one atomic switch of the key and certificate pair, for example one file with both. (d) `Register` and `Session` now end on SIGTERM while a silent controller holds the call, which `session.rs` did not do before.

## [2026-11-09] ingest | CON-13 capture download over the agent connection

The owner chose to stream a finished capture over the existing agent connection, and CON-13 defines it in protocol 0.2.2. The agent dials the controller, so the controller asks with the new command `fetch_capture` on `Session`, and the agent answers with the size and digest and then opens the new client streaming call `UploadCapture` on the same connection. We took this shape and not chunks on `Session` because the upload is a separate HTTP/2 stream with its own flow control, so it needs no credit scheme and cannot hold up heartbeats. Chunks carry an offset and at most 256 KiB, the end message carries the total size and the digest that `StopCaptureResult` reported, and the controller resumes by sending a new command with the offset it holds. We chose a patch number because the controller admits agents by major and minor. The Rust agent reports 0.2.2 and answers `ERROR_CODE_UNIMPLEMENTED` until AGT-09. We documented the change in [Contracts](../Contracts.md#capture-download-over-the-agent-connection).

### Shared page notes

- [Agent](../Agent.md): the section "How the controller gets the file" and the known gaps still say that CON-05 defines no transfer. CON-13 defines it, AGT-09 serves it, and the agent reports `engine_api` 0.2.2.
- [Controller](../Controller.md): CTL-14 sends `fetch_capture` only to agents that report 0.2.2 or later, stores the uploaded bytes, and verifies the digest of the whole file.
- Testing: the Go test job fails on the generated code currency test until the coordinator regenerates `controller/internal/agents/agentpb` on this branch.

## [2026-11-09] ingest | CTL-24 throughput calibration in the run loop

The run orchestrator in `controller/internal/runs/` now calls the CTL-21 calibration for `throughput_bps` objectives. It builds `calibrate.State` from the compiled plans and the `expected_bytes` of the catalog, samples the client side `bytes.tx`, `bytes.rx`, and `sessions.succeeded` of each mix entry every window (5 s by default, configurable), and sends `UpdateRates` with each agent's whole total per entry (compiled rates times the factor) when the factor changes. Agents with `engine_api` below 0.2.0 never get the command and are logged once. Each change of the factor is a log line and a `CalibrationStep` in `Run.Calibration`. Other objectives are untouched. An end to end test with simulated agents whose sessions carry four times the expected bytes ends within 5 percent of the objective. The [Controller](../Controller.md#throughput-calibration-in-the-run-loop) page describes the loop.

### Shared page notes

- Follow up for CTL-06 (`controller/internal/agents/`, `controller/internal/fakeagent/`): `agents.Manager` needs `UpdateRates`, and `fakeagent` needs to answer the command, or the calibration stays off on a real controller (the orchestrator logs `throughput calibration is off: the agent manager cannot send UpdateRates`). The manager method is the same as `Start`:

  ```go
  // UpdateRates sends an update rates command to agent id and waits for its result.
  func (m *Manager) UpdateRates(ctx context.Context, id string, cmd *agentpb.UpdateRatesCommand) (*agentpb.UpdateRatesResult, error) {
  	res, err := m.command(ctx, id, &agentpb.SessionResponse{Body: &agentpb.SessionResponse_UpdateRates{UpdateRates: cmd}}, false)
  	if err != nil {
  		return nil, err
  	}
  	return res.GetUpdateRates(), nil
  }
  ```

  The `fakeagent` change is a case in `apply` that accepts `SessionResponse_UpdateRates` in the running state and returns `CommandResult_UpdateRates`. The CTL-24 test then no longer needs its `rateManager` wrapper.
- [Implementation Plan](../Implementation-Plan.md) and the catalog: the metrics catalog has no mix entry label, so the orchestrator matches a mix entry to the `scenario` label of its scenario. Two mix entries of one scenario split the counters by weight. A `mix_entry` label on the scenario view metrics would make the match exact.
- `Run.Calibration` is not in the REST API. A report or the web UI that wants the factor history needs a field in the run schema of the OpenAPI document (a contract change).
- The bytes of sessions that fail or are still open count in `bytes.tx` and `bytes.rx` but not in `sessions.succeeded`, so a high failure ratio biases the bytes per session upward and the rate downward. A per entry bytes per completed session metric in the catalog would remove the bias.

## [2026-11-09] ingest | ENG-19 capture TCP sessions in the runtime

`fps-capture` now owns the capture cell as `CaptureCell`, with the same behavior as the cell that AGT-05 built in `fps-agent`: one atomic flag and an `RwLock<Option<Capture>>`, so a read costs one atomic load while no capture runs. `fps-runtime` takes the cell in `RuntimeConfig::capture` (with `with_capture` to share one) and returns it from `RuntimeHandle::capture_cell()`. Every worker wraps the opener of each session in a `TapOpener`, which reads the cell once when the session opens and wraps the kernel stream in `Tapped`, so client and server TCP sessions are recorded from the moment `set` runs. We chose the opener over a change in `fps-interp` because the interpreter stays free of capture. The opener asks the socket for its addresses only while a capture runs. The evidence is `engine/fps-runtime/tests/capture.rs`: a capture that starts one second into a three second run holds only sessions that opened later, and each one reassembles into a complete `web_get` session with the independent reader of the `fps-capture` tests. The same test lets tshark parse the ring where it is installed. The [Engine](../Engine.md#capture-of-tcp-sessions) page has the details.

The agent has not switched yet. Replacing the agent cell takes two lines in `engine/fps-agent/src/control.rs`: remove the `CaptureCell` definition and write `pub use fps_capture::CaptureCell;`, and give the TCP runtime the same cell with `cfg.capture = cell.clone()` (or `RuntimeConfig::with_capture`) before `Runtime::start` in `src/run.rs`. The `tap_datagram` method of the shared cell has the signature that the UDP workers call now.

Findings:

- `fps-runtime` now depends on `fps-capture`, so `Cargo.lock` gains one dependency line.
- A process that runs a client and a server runtime over one `Capture` records each connection twice, once per side and under two session ids. The agent runs one role per process.
- tshark could not run in the sandbox of this package, so the tshark half of the test ran only in CI.

### Shared page notes

- CI: the `eng-capture` workflow runs only `cargo test -p fps-capture --test capture`. Add `cargo test -p fps-runtime --test capture -- --nocapture` with `FPS_REQUIRE_CAPTURE_TOOLS=1` to the same job, so a missing tshark fails the runtime capture test too.
- Testing: `engine/fps-runtime/tests/capture.rs` runs for about 5 seconds and includes `engine/fps-capture/tests/common/mod.rs` by path.
- AGT-05 log entry, gap 1 is closed by this package once the agent switches to the shared cell.

## [2026-11-09] plan | Batch 15 merged

The coordinator merged CTL-29 in PR #267, CTL-28 in PR #268, ENG-19 in PR #271, AGT-08 in PR #272, CTL-24 in PR #269, and CON-13 in PR #270, with the owner's choice to stream capture files over the agent connection. The coordinator regenerated the Go agent bindings for CON-13 with the regen workflow, and added an `UploadCapture` stub to the fake controller of the AGT-08 mutual TLS tests when the two branches met. The agent protocol is 0.2.2.

We applied the shared page notes to [Agent](../Agent.md), [Controller](../Controller.md), [Testing](../Testing.md), and [Home](../Home.md), and the `eng-capture` workflow now also runs the runtime capture test of ENG-19 with tshark required. The catalog gains CTL-30 (UpdateRates in the agent manager, which turns the CTL-24 calibration on), CTL-31 (CA in the TLS chain and trust store flags), AGT-10 (shared capture cell and pinned enrollment check in the agent), IMG-06 (mutual TLS in the image, replacing the plain gRPC stopgap), and CON-14 (signature headers and calibration history in the REST contract, which needs owner approval).

### Shared page notes

None.

## [2026-11-09] ingest | CTL-31 CA in the enrollment chain and trust store flags

`serverCertificate` in `controller/internal/pki/tlsconfig.go` now presents `[leaf, CA]`, so the gRPC listener (`ServerTLSConfig`) and the enrollment HTTPS listener (`EnrollTLSConfig`) both send the CA certificate after the leaf. This is finding (a) of the AGT-08 log entry. An agent that pins the CA fingerprint can now find the CA in the handshake before it sends the enrollment token, and an agent that trusts a CA file verifies the same chain as before. `TestServerPresentsCAAfterLeaf` (`internal/pki/chain_test.go`) dials both listeners and reads the presented chain from the handshake: two certificates, the leaf first, the CA second, with the fingerprint of the authority. `fps-controller` gained the flags `-trust-store-file` and `-allow-unsigned-modules`, which map to `trust_store_file` and `allow_unsigned_modules` with the usual layering (defaults, file, flags), and `TestLoadConfigLayersTrustStoreSettings` shows that they reach the configuration. The [Controller](../Controller.md) page describes both changes.

### Shared page notes

- [Agent](../Agent.md) and `engine/fps-agent/` (not edited here): AGT-10 can now look for the pinned CA in the presented chain before it sends the token. The existing agent needed no change, and the `controller-e2e` job proves that it still works with the longer chain.
- [Controller](../Controller.md): the AGT-08 note that the agent "has no TLS yet" is stale elsewhere on the page, and the coordinator can reword it together with the AGT-08 notes.

## [2026-11-09] ingest | IMG-06 mutual TLS in the image

The image drops the `insecure_plain_grpc` stopgap and follows the four steps of the AGT-08 log entry. `fps-agent.service` runs the new helper `/usr/libexec/fps/fps-enroll-token` as root before the agent: it moves a token that cloud-init wrote to `/etc/fps/enroll.token` into `/var/lib/fps-agent/enroll.token`, and in the all-in-one role, when the agent has neither `agent.crt` nor a token file, it waits up to 30 seconds for the admin socket and runs `fps-controller token -agent-id <id> -ttl 10m` with umask 077 and standard output redirected into that file. No token is on a command line, in a unit, or in a log. `fps-agent-start` dials `https://` and passes `--cert-dir`, `--enroll-token-file`, `--enroll-address`, and `--tls-ca` (the controller CA file) or `--tls-ca-sha256`. The agent role takes the CA from `/etc/fps/controller-ca.pem` or the `role.env` key `FPS_CA_SHA256`, and the controller address of enrollment from the optional key `FPS_ENROLL_ADDRESS`. `fps-role` refuses a token in `role.env`. The unit has `StateDirectory=fps-agent` (0700), the controller unit has `-enroll-listen ${FPS_MGMT_ADDR}:8445`, and `isolation.nft` opens 8445. `fps-role` also had a parser bug that the new key exposed: its key pattern `[A-Z_]+` rejected a name with digits, so `FPS_CA_SHA256` fell into "cannot read the line". The pattern is `[A-Z0-9_]+` now. The offline tests gained `tests/enroll-token-test.sh` (helper and agent arguments), new cases in `role-test.sh` and `static-check.sh`, and `vm-checks.sh` and `boot-test.sh` check mutual TLS in the VM.

### Shared page notes

- [Testing](../Testing.md): `make test-img` now also runs `image/tests/enroll-token-test.sh`. The `lint-img` target in `mk/img.mk` lists scripts by name and does not list `fps-enroll-token` or `enroll-token-test.sh`, so ShellCheck skips both in CI (I ran it on them by hand, clean). `mk/` is a shared file, and the coordinator can add the two names.
- [Controller](../Controller.md): "Plain mode" says that only the image (until IMG-06) and `tests/gates/gate1/run.sh` still use the plain mode. Since IMG-06 only `tests/gates/gate1/run.sh` does.
- The boot test counts changed. The checks that the owner host test prints rise from the earlier 34 (all-in-one), 35 (controller), and 35 (agent) by the new mutual TLS checks, which `image/README.md` lists, and by two more in the agent role when `FPS_TEST_CONTROLLER_BIN` is set.
- Not verifiable here: Packer, QEMU, and Go are not usable in this sandbox, so no boot ran. The VM checks and the unit changes ran only through ShellCheck and the offline tests.

## [2026-11-09] ingest | AGT-07 module settings, side label, and client default in the agent

The agent now applies `ModuleRef.settings`, registers its UDP session series through `fps_stats::SessionCounters`, and counts the client side in its criteria. `modules::NativeFunctions::for_modules` takes the module entries of the plan and the module directory. For `dns` it resolves `zone_file` against `<modules dir>/dns`, refuses a path with `..` and any path whose canonical form lies outside the module directory (CON-11 allows no path outside it), and builds the server from that zone with `Dns::from_settings`. Settings that the agent cannot apply, for a module without native functions here or one whose functions take none (`http1`), end `prepare` with `InvalidArgument` instead of being skipped, because a silent skip would measure another test. `src/udp.rs` registers its series with `SessionCounters` and the side of the worker, as `fps-runtime` does for TCP. A snapshot of a run, in standalone mode and toward the controller, now holds the client and the server series of the process, because the side label keeps them apart; before, the agent sent one side because the series had no label. `criteria::evaluate_for` counts one side, which is the client side, or the server side for a process without client workers, and `evaluate` is the client case.

Evidence: `cargo test -p fps-agent` passes locally, with `cargo clippy -p fps-agent --all-targets -D warnings` clean. `tests/standalone.rs` runs a plan with the dns module copy and `zone_file: zones/corp.zone`; it passes because the lookups for `www.corp.test` are answered, and the same plan without the setting fails with no succeeded session. A setting with `..`, an absolute path outside the module directory, or a missing file ends the run. The unit tests in `src/modules.rs` cover the path rules, a symbolic link out of the directory, and the refusals. `src/criteria.rs` shows both sides in one snapshot with the client default and the server choice, and `src/udp.rs` and `tests/run_control.rs` show the side label on every series and both sides in a snapshot. `tests/controller_e2e.sh` adds the run of a dns zone test through the real controller, with a control run without the setting that must fail; the controller e2e job runs it through `make test-agt-controller`. It ran only in CI, because the Go modules cannot be downloaded in the sandbox of this package.

Findings:

- The wire `Criterion` has no labels, so a criterion cannot name a side in the agent, although the test configuration schema has `where` and the controller evaluator honors it. The agent default matches the controller default. A contract change would be needed to evaluate a named side in the agent, and the controller already evaluates the final verdict.
- `contracts/examples/tests/dns_zone.yaml` names `dns/resolve`, which only the example `dns` module has. Its manifest catalog differs from the crate `fps-module-dns`, so that module has no native functions in the agent and the agent now refuses its settings. The e2e test therefore follows the shape of `dns_zone.yaml` with the first party module and `dns/lookup_a`, on loopback pools. Pointing the example at `dns/lookup_a` of the first party module would need a CON change.
- The e2e script copies `modules/dns` without `native/` and `tests/` and adds one zone file, so the agent directory and the controller registry hold the same tree. The controller had not installed a first party module through the REST API before, so a refusal there shows in the CI log of the controller e2e job.
- `docs/wiki/Agent.md` records that sums over all labels of an agent snapshot line count each session of a two sided process twice. Readers of the JSON lines must select `side`, as `tests/standalone.rs` does now.
- The agent keeps its own `CaptureCell` for now. AGT-10 switches it to `fps_capture::CaptureCell`.

### Shared page notes

- `modules/dns/README.md` (MOD-19) still says that the agent protocol has no field for module settings and points to `contracts/examples/tests-pending/dns_zone.yaml`. Both statements are out of date: CON-11 added the field, the example lives in `contracts/examples/tests/`, and AGT-07 applies the setting.
- Testing: `controller_e2e.sh` now runs two more runs of about five seconds each, so the controller e2e job takes about ten seconds longer. No workflow change is needed, because the job runs `make test-agt-controller`.

## [2026-11-09] ingest | CTL-30 send UpdateRates from the agent manager

`agents.Manager.UpdateRates` (`controller/internal/agents/updaterates.go`) sends `UpdateRatesCommand` and returns `UpdateRatesResult`, like `Start`. The manager now implements `runs.RateUpdater`, and `internal/wiring` already hands the `*agents.Manager` to `runs.Config.Agents`, so the CTL-24 throughput calibration is live on a real controller with no wiring change. The fake agent (`controller/internal/fakeagent/rates.go`) takes `UpdateRates` in the running state, checks every entry against the mix of its plan, applies all of them or none (CON-05), and keeps the session rate it runs (`Agent.Rates`). With the new `Options.Traffic` it simulates sessions at that rate and reports the client side bytes and sessions, so the bytes follow the commands. The CTL-24 end to end test dropped its `rateManager` wrapper and its simulated agent: it runs on the real manager and the fake agent, and shows the calibration steps in `Run.Calibration` for an 8 Mbit/s `throughput_bps` objective. The [Controller](../Controller.md#throughput-calibration-in-the-run-loop) page no longer says that the calibration needs the manager method.

### Shared page notes

- [Testing](../Testing.md): `fakeagent.Options.Traffic` is a reusable traffic simulation for controller tests that need counters that follow the rate of the plan.
- The fake agent still announces `engine_api` 0.1.0 by default and accepts `UpdateRates` anyway. The orchestrator gates the command on the announced version, so a test that wants the calibration sets `Capabilities.EngineApi` to 0.2.0 or later.

## [2026-11-09] ingest | CTL-14 captures API

The package `controller/internal/captures/` serves `POST` and `GET /v1/runs/{id}/captures` and the capture download. It starts a capture on every working agent of a running run with `start_capture`, records the state per capture, and on a download ends a capture that still runs, fetches each agent's file with `fetch_capture` and the agent initiated `UploadCapture` call of CON-13, and serves the files as one `application/vnd.tcpdump.pcap` stream. Files live under `<data_dir>/captures` (or a temporary directory). A broken transfer resumes with a new transfer id at the offset held, and a file counts only when its size and SHA-256 equal the end message and the `stop_capture` result. `controller/internal/agents/capture.go` adds `StartCapture`, `StopCapture`, `FetchCapture`, and `UploadCapture` to the manager, with the checks of the session token and the single use transfer id, and the engine_api gates (0.2.0 and 0.2.2). The [Controller](../Controller.md#captures) page describes it.

### Shared page notes

- [Testing](../Testing.md): the capture tests run under `make test-ctl` and `make test-ctl-captures`. They use the fake agent in `controller/internal/fakeagent/capture.go` with options to break, corrupt, or refuse an upload. A test name list for the page: `TestCaptureLifecycleAgainstTheContract`, `TestDownloadResumesAfterAnInterruptedUpload`, `TestDigestMismatchIsRejected`, `TestAgentThatCannotServeTheFile`, `TestOldAgentGetsNoFetchCommand`, `TestUploadCaptureChecksTheTransfer`.
- [Agent](../Agent.md) and AGT-09: the controller side is ready for the agent to serve `fetch_capture`. The agent must open `UploadCapture` after it answered, repeat the `transfer_id`, and send `end.digest` equal to the `stop_capture` digest. The controller refuses a file whose size or digest differs from what `stop_capture` reported, so the agent must keep the joined file unchanged until the download.
- The REST contract has no operation that stops a capture, so the download of a running capture ends it. A `POST /runs/{id}/captures/{capture_id}:stop` or a `ready` state in `Capture` would be a contract change (CON package) if the owner wants a separate step.
- `export_tls_keys` is accepted and has no effect, because `StartCaptureCommand` has no such field and the agent writes the key log lines whenever it has them. A command field (CON package) would let the agent leave them out.
- The `Capture` schema has no way to name which agent a file came from. The download concatenates the files of all agents and lists the agents in `X-FPS-Capture-Agents` and `X-FPS-Capture-Missing`.
- `controller/internal/wiring/wiring_test.go`: `pendingOps` no longer lists the three capture operations, because they now reach `captures.API`.
- No retention exists for stored capture files. A later package (CTL or OPS) should decide how long the controller keeps them and add the removal.

## [2026-11-09] ingest | ENG-17 load WebAssembly extensions into sessions

`fps-runtime` now loads module extensions into sessions. `ExtensionSet` compiles each `extension.wasm` once, through `fps-wasm`, and checks its catalog against the manifest. `FlowRef::extensions` shares the set across every worker, and a session that calls a module of the set instantiates its own `WasmSession` at the first call. A per session `SessionHost` serves the `random-*` calls from `extension_rng`, which derives from the run seed, the module name, the session id, and the side through `session_rng`, so a replay reproduces the draws and the stream is separate from the template stream. A looping extension stops at its fuel limit and fails only its own session with `extension_error`, while other sessions on the same worker thread and the same compiled component succeed. A flow without an extension set takes no wrapper. `FailureKind::reason` needed no change, because ENG-15 already returns `extension_error` for every `TemplateError::Function`, which is how a `WasmFailure` reaches the renderer. We added the section [WebAssembly extensions in sessions](Engine#webassembly-extensions-in-sessions) to the Engine page. The evidence is `docs/handoff/ENG-17.md`.

## Shared page notes

- [Engine](Engine), crate table. The `fps-wasm` row now points at the new section, and the `fps-runtime` row can name `ExtensionSet` next to `RateControl`.
- Follow up for AGT-01 (`engine/fps-agent/`). The agent plan loader (`modules.rs`) does not read `extension.wasm` yet. For each plan module it should call `ExtensionSet::load_module_dir(&manifest, &dir, Limits::default())`, which returns `Ok(false)` for a module without an extension, and set `FlowRef::extensions` on every flow of the plan. The agent shares one `Arc<ExtensionSet>`. The extension digest is already part of the tree digest of the module.
- Follow up for `fps-flow`. `Manifest` does not read `extension.hooks`, so the runtime cannot skip `on-close` for a module that does not list it. The schema field exists in `contracts/schemas/module-manifest.schema.json`.
- Follow up for `fps-interp`. The interpreter has no seam for transport writes, timers, or received bytes, so the runtime calls `render` and `on-close` only. `send` and `set-timer` return `not-allowed`, `on-data` and `on-timer` are never called, and `on-open` runs at the first template call and not after `connect` or `accept`. A package that adds a per session extension hook to the interpreter closes this gap.
- Contract note for `contracts/extension/README.md`, repeated from ENG-11. It says one instance serves every session of a worker, while the engine instantiates once per session from one compiled component.
- The UDP path of `fps-agent` runs its own session loop and does not use `FlowRef::extensions`. UDP flows with extensions need the same wrapper, built with `ExtensionSet::session_functions` and a `SessionKey`.
- `Cargo.lock` gained one entry set: `fps-runtime` now depends on `fps-wasm`, `rand`, `tracing`, `wat`, `wit-component`, and `wit-parser`, all already in the lock file.
- The test component of `fps-wasm` refuses session id 13 in `on-open`. The runtime test uses client worker ids 20 and 21 so that no local session id 13 of worker 0 occurs, which is a property of the fixture and not of the runtime.

## [2026-11-09] ingest | AGT-09 capture downloads in the agent

The agent serves `fetch_capture` of CON-13. The session loop checks the command, answers with the size, digest, and chunk size of the finished file, and then spawns an upload task that opens `UploadCapture` on the tonic channel of the same session (so the same TCP connection and mutual TLS identity), repeats the transfer id and the session token, and sends chunks of at most 256 KiB in ascending offsets from `start_offset`, ending with `total_bytes` and the digest of `StopCaptureResult`. Unknown ids answer `NOT_FOUND`, a running capture `FAILED_PRECONDITION`, an offset beyond the size or a bad transfer id `INVALID_ARGUMENT`, and a second transfer `RESOURCE_EXHAUSTED`. A new flag `--capture-retention SECONDS` (default 86400, 0 keeps every file) deletes finished capture files after that time, never one with a transfer in flight. The [Agent](../Agent.md#capture-download) page describes it.

### Shared page notes

- [Testing](../Testing.md): the download is tested in `tests/run_control.rs` (a fake controller downloads a real capture in two parts, resumed at an offset after a broken call, and checks the SHA-256 against `StopCaptureResult`) and in the unit tests of `src/control.rs` (`a_transfer_reads_the_file_from_an_offset_and_refuses_what_it_must`, `a_capture_that_runs_cannot_be_downloaded`, `the_retention_deletes_old_files_and_spares_a_transfer_in_flight`, `without_a_retention_no_file_is_deleted`). Both run under `make test-agt`.
- [Controller](../Controller.md) line "The Rust agent answers `UNIMPLEMENTED` until AGT-09" and [Contracts](../Contracts.md) line "answers `ERROR_CODE_UNIMPLEMENTED` until AGT-09" are stale now: the agent serves `fetch_capture`.
- Gap between the controller and the agent that blocks a real end to end capture: `POST /v1/runs/{id}/captures` requires a non-empty `port` (the OpenAPI contract, and `captures.Service` rejects an empty one), while the agent refuses any non-empty port with `UNIMPLEMENTED` (AGT-05, "the agent captures sessions and cannot tell the ports of a plan apart"), which the controller reports as 501. So no capture starts through REST against the real agent, and `controller_e2e.sh` has no capture step. A fix is a small package: either the agent accepts a plan port and captures all its sessions (it records more than the port, which AGT-05 chose not to do), or the controller sends an empty port to the agent. Once one of them lands, the script can add start, stop (the download stops it), and `GET /v1/runs/{id}/captures/{capture_id}` against a `dns` run, since the agent captures UDP sessions only.
- The retention clock starts when the agent wrote the file. The controller should download soon after the capture ends, and a resume after the retention gets `NOT_FOUND`, which the controller treats as "no file".

## [2026-11-09] plan | Batch 16 merged

The coordinator merged CTL-31 in PR #279, CTL-30 in PR #280, CTL-14 in PR #282 (after resolving a fakeagent conflict with CTL-30), AGT-07 in PR #283, and ENG-17 in PR #284, and fixed a start race in the runs reason test in PR #285 that failed ENG-17's CI. IMG-06 merged in PR #281 after the owner host boot test passed for every role (all in one 43 checks, controller 37, agent 40, and 42 against a real host controller with the agent online over mutual TLS); `mk/img.mk` now lints its two new scripts.

We applied the shared page notes to [Testing](../Testing.md), [Home](../Home.md), and `modules/dns/README.md`. The catalog gains AGT-11 (WebAssembly extensions in the agent), CTL-32 (capture file retention), and CON-15 (capture and criteria contract gaps, which needs owner approval).

### Shared page notes

None.

## [2026-11-09] ingest | CTL-12 byte weighted mix control

The new package `controller/internal/mixcontrol/` estimates the bytes per session of each mix entry and returns one rate multiplier per entry, so that the byte share of each scenario converges to its weight. It is pure (standard library only, no clock, no random source, time passed in). The CTL-24 calibration loop in `controller/internal/runs/` owns it when the test sets `profile.basis: bytes` and the objective is `throughput_bps`: one loop per run sends `UpdateRates`, with `compiled rate * calibration factor * multiplier` per entry and one command per agent and window. The multipliers keep the weighted mean bytes per session of the compiled mix, so the factor of CTL-24 still scales the total to the objective. The schema already has `profile.basis`, so no contract change was needed. `CalibrationConfig.ByteMixOff` turns the control off, and the loop window is 1 s (the catalog value) unless the configuration sets one. The simulation with a fake agent (scenarios of 20 kB, 200 kB, and 200 B per session, manifest estimates off by 2x to 5x) reaches byte shares within 2 points of the weights within 30 simulated seconds and stays there for 120, with the throughput within 5 percent of the objective. The [Controller](../Controller.md#byte-weighted-mix-control) page describes the package and the loop.

### Shared page notes

- [Implementation Plan](../Implementation-Plan.md) and [Testing](../Testing.md): `make lint-ctl-mixcontrol test-ctl-mixcontrol test-ctl-bytemix` are new targets in `mk/ctl.mk`. `fakeagent.Traffic.BytesByScenario` and `Agent.ScenarioBytes()` give tests scenarios with different bytes per session.
- Follow up for CTL-05 (`controller/internal/compiler/`): the compiler still normalizes the weights as session shares for the `bytes` basis, so the controller corrects the mix from the first window and the first seconds of a run show the session weighted byte shares. A compiler that turns byte weights into session shares with the manifest estimates (and `throughput_bps` into rates from them) would start the run near the target. `mixcontrol.Entry` keeps the byte weight and the compiled session weight apart, and `newByteMix` in `internal/runs/bytemix.go` is the only place to change.
- Follow up for the run loop: a `bytes` basis with a `sessions_per_second` or concurrency objective gets no control yet. The `PreserveSessions` mode of `mixcontrol` exists for `sessions_per_second`, but the run loop only starts for `throughput_bps` objectives, and concurrency objectives would need `concurrent_sessions` targets in `UpdateRates`.
- The OpenAPI run schema has no field for `Run.Calibration`, which now also carries the multipliers (same note as CTL-24). Gate 2 (`tests/gates/gate2/`) can read the multipliers from the log line `byte mix step`, or from the run record once the schema has the field.
- The edits outside `internal/mixcontrol/` are additive: `internal/runs/calibration.go` and `orchestrator.go` (one call), the new `internal/runs/bytemix.go`, and `internal/fakeagent/rates.go`.

## [2026-11-09] ingest | CTL-32 capture file retention in the controller

The controller now deletes stored capture files after `capture_retention` (default `168h`, flag `-capture-retention`). `captures.Service` sweeps once at start and then on its own ticker, by an injectable clock, and `Service.Close` stops the ticker. The sweep deletes a capture, its files and its record, when its newest file is older than the retention, so a download answers 404 afterwards. It never deletes a running capture, a capture whose transfer holds the `work` lock, or a capture with an open `Download` (`Prepare` counts it, `Download.Close` releases it). It also removes directories that a restart orphaned. The REST contract has no delete operation for runs, so no deletion follows a run delete. The [Controller](../Controller.md#retention-of-capture-files) page describes it.

### Shared page notes

- [Testing](../Testing.md): the tests are in `controller/internal/captures/retention_test.go` and run under `make test-ctl-captures`. Names: `TestSweepKeepsAFileBeforeTheRetentionEndsAndDeletesItAfter`, `TestSweepDeletesOnlyTheExpiredCapture`, `TestSweepKeepsARunningCapture`, `TestSweepKeepsTheFilesOfAnOpenDownload`, `TestSweepSkipsACaptureWhoseTransferIsRunning`, `TestSweepDeletesOrphanedDirectoriesByAge`, `TestWithoutRetentionNothingIsDeleted`, `TestTheServiceSweepsOnItsTickerUntilClosed`. Config and flag tests: `TestParseConfigReadsCaptureRetention`, `TestLoadConfigLayersCaptureRetention`.
- `controller/internal/wiring/controller.go` changed outside the catalog paths of CTL-32: it passes `Retention` and `Clock` to `captures.New`, keeps the service in the `Controller`, and closes it in `Controller.Close`.
- `controller/cmd/fps-controller/main.go` gained the flag `-capture-retention`, which follows the pattern of CTL-31.

## [2026-11-09] ingest | IMG-03 Image format conversion

IMG-03 adds `image/convert.sh`, which converts the qcow2 image to raw, VHDX, a fixed VHD aligned to 1 MiB (Azure), and an OVA with a streamOptimized VMDK, an OVF 1.0 descriptor, and a SHA256 manifest. It writes `SHA256SUMS` and runs `qemu-img check` where the format supports it. `image/tests/convert-test.sh` tests it on a tiny qcow2 and runs inside `make test-img`. We updated the [Image](../Image.md) page and `image/README.md`.

### Shared page notes

- `mk/img.mk`: add `image/convert.sh` and `image/tests/convert-test.sh` to `IMG_SHELL_FILES` so that `make lint-img` checks them.
- Gate 3 (QA-10) can call `image/convert.sh` for its image formats check.

## [2026-11-09] ingest | OPS-05 release workflow

The workflow `.github/workflows/release.yml` builds the agent (static musl), the controller (CGO off), one archive per module that has a manifest, and the Python sdist and wheel from a tag `v*` or a manual run. It writes `SHA256SUMS` and release notes from `contracts/CHANGELOG.md` and the merged pull request titles since the previous tag. A real tag creates the GitHub release in a separate `publish` job with `contents: write`, and a dry run (the default for manual runs) keeps the files as the workflow artifact `release-<version>`. The [Operations](../Operations.md#release-workflow) page describes it and how the owner attaches the VM image.

### Shared page notes

- [Testing](../Testing.md): `.github/workflows/release.yml` is not covered by `make` targets. `actionlint` passes on it, and a dry run is the check (workflow_dispatch).
- Controller: `fps-controller -version` reads the Go build info and has no variable for `-ldflags -X`, so a release cannot stamp a version into it. A CTL package could add `var version = "dev"` in `cmd/fps-controller` and a `-X main.version=...` flag in the release workflow.
- Python SDK: `sdk/python/pyproject.toml` has version 0.1.0 and is not tied to the tag. The release job only warns on a mismatch.
- `modules/tls/` has no `manifest.yaml` and is skipped with a notice until it has one.
- Implementation Plan and Swarm Protocol: the owner decides when to cut the first release candidate tag.

## [2026-11-09] ingest | MOD-07 SMTP module

MOD-07 adds the `smtp` module under `modules/smtp`. Its native crate `fps-module-smtp` implements ten template functions for the EHLO reply, synthetic credentials and addresses, `AUTH PLAIN` and `AUTH LOGIN` tokens, `RCPT TO` lines, MIME messages with a base64 attachment, and the dot stuffed DATA payload. Six scenarios cover relay on port 25 (sequential, pipelined, and text only) and submission on port 587 (`AUTH PLAIN`, `AUTH LOGIN`, and a batch of pipelined messages). The scenarios take the message body and the attachment from the content module, so attachment sizes vary per session. `fixtures/zeek_check.py` checks `smtp.log`, `files.log`, and `weird.log` of a capture, and `capture.sh` runs it where Zeek is installed. We updated the [Modules](../Modules.md) page and `modules/smtp/README.md`. The module has no STARTTLS scenario because the scenario language has no action that upgrades the transport of a running flow.

### Shared page notes

- `engine/fps-agent/src/modules.rs`: `NativeFunctions` dispatches only `http1` and `dns`. A plan with an smtp scenario fails every call until the agent also dispatches `fps_module_smtp::Smtp` and `fps_module_content::Content`, and `engine/fps-agent/Cargo.toml` lists both crates.
- Contract and engine follow up: STARTTLS needs an action in the scenario language, for example `upgrade: tls`, that hands the stream of a running flow to a transport module. The TLS wrapper of TRN-04 takes a whole `SessionIo`, so the engine would wrap the stream in place. A new package should own it, and MOD-07 can then add `starttls_submission`.
- Testing: the module adds a fifth proof for mail modules, which is a Zeek log check of the capture (`modules/smtp/fixtures/zeek_check.py`). The IMAP and POP3 modules can reuse it.
- `mk/mod-smtp.mk` and `.github/workflows/mod-smtp.yml` are new files in the style of the dns module. The `realism` workflow already selects the module, because it ships `fixtures/capture.sh` and `fixtures/expected.yaml`.

## [2026-11-09] ingest | AGT-11 load WebAssembly extensions in the agent

The agent now runs the `extension.wasm` of a plan module. `modules::load` checks the tree digest and the signature of each module first, then calls `ExtensionSet::load_module_dir` and keeps one shared `Arc<ExtensionSet>` in `LoadedModules::extensions`, which `assemble` sets as `FlowRef::extensions` on every flow, so the TCP workers of `fps-runtime` use it without more code. The UDP session loop of the agent wraps its native functions through `ExtensionSet::session_functions` with a `SessionKey` and calls `finish` with a `CloseReason` after the outcome is recorded. A module without `extension.wasm` costs one stat call and starts no engine. An extension that does not compile or whose catalog differs from the manifest refuses the plan at prepare with `ModuleError::Extension`, which maps to `FAILED_PRECONDITION`. The extension is part of the module tree, so the tree digest and the signature of AGT-04 already cover it, and `tests/extensions.rs` shows that a changed `extension.wasm` fails the digest check. The test runs a plan with TCP and UDP scenarios over the WAT component of `fps-wasm`: good sessions succeed on both sides and every session of the looping scenarios fails with `extension_error` only. We added the section [WebAssembly extensions](Agent#webassembly-extensions) to the Agent page. The evidence is `docs/handoff/AGT-11.md`.

## Shared page notes

- [Engine](Engine), `fps-runtime` row and the section on extensions. The agent is now the first user of `FlowRef::extensions` outside the runtime tests, and the UDP path of the agent no longer lacks it.
- Follow up for `fps-runtime` (ENG). `close_reason` is `pub(crate)`, so the agent repeats the mapping from a session outcome to `CloseReason` in `udp.rs`. Export it, and the agent can drop its copy. Also `SessionExtensions::open` fixes the transport at `Transport::Tcp`, so a UDP session tells its extension `tcp`. `SessionKey` needs a transport field, or the wrapper needs to read the flow's `l4`.
- Follow up for AGT-12 (`NativeFunctions` registry). `modules::load` removes the note `module X has no native functions in this agent, so its template calls fail` for a module with an extension, using the helper `no_native_functions`. A registry that replaces `for_modules` should take the set of extension modules, and `for_modules` still refuses settings for a module without native functions, extension or not.
- Follow up for AGT-12/13 and MOD. The extension limits are `fps_wasm::Limits::default()`. A plan or agent setting for the fuel and memory limits needs a contract field, which would be a CON change.
- Follow up for the contract (`contracts/README.md`). A module extension can fail a plan at prepare with `FAILED_PRECONDITION`, which the module install check of the controller does not catch, because the controller does not compile `extension.wasm`. A controller side compile check at install would give an earlier error.
- `Cargo.lock` gained `fps-wasm`, `wat`, `wit-component`, and `wit-parser` as dependencies of `fps-agent` (all already in the lock for other crates), and `fps-agent` has the dev dependencies the tests of `fps-runtime` have.
- A residual race: the agent checks the digest of the module tree and then `ExtensionSet::load_module_dir` reads `extension.wasm` again from disk. A process that can write the modules directory can swap the file in between. The same holds for the scenario and manifest reads of the loader, so a modules directory must not be writable by others. Reading the file once and digesting those bytes would close it.

## [2026-11-09] ingest | CTL-34 byte weights in the compiler

For `profile.basis: bytes` the compiler (`controller/internal/compiler/`) now turns the byte weights into session shares with the manifest `expected_bytes` of each scenario: `share_i = (weight_i / bytes_i) / sum_j (weight_j / bytes_j)`. The worker rates of a `throughput_bps` objective follow from the weighted mean bytes per session of these shares, so sessions at the compiled rates carry the byte weights and the objective when the estimates are right. A scenario without a positive finite estimate fails the compilation with `ErrNoByteEstimate` for the bytes basis, whatever the objective: a silent fallback would run another mix than the test asks for, and the mix control needs the estimate. The sessions basis is unchanged, and its goldens are byte identical. `newByteMix` in `controller/internal/runs/bytemix.go` takes the compiled weight as the session weight and the compiled weight times the estimate as the byte weight, which gives back the configured byte weights, so mixcontrol keeps its target and starts from the compiled mix. The golden `enterprise_mix_10g` (the only example with basis bytes) shows the converted shares 0.0827, 0.6875, and 0.2298. The new test `TestByteMixExactEstimatesStartOnTarget` shows byte shares within 2 points from the first window with exact estimates, and `TestByteMixConvergesAndStays` still converges from wrong estimates. The [Controller](../Controller.md) page describes it in plan rule 1 and in the byte weighted mix control section.

### Shared page notes

- [Testing](../Testing.md): the target `test-ctl-bytemix` (CTL-12, `mk/ctl.mk`) now also covers `TestByteMixExactEstimatesStartOnTarget`; the compiler tests run with `test-ctl`.
- Contract note for the owner (no change made here): the comment of `MixEntry.weight` in `contracts/proto/fps/agent/v1/agent.proto` says "normalized weight within the basis". The compiler now always writes the session share, and the engine only passes the field through (`engine/fps-agent/src/convert.rs`). A CON package may reword the comment to "session share".
- The `bytes` basis with `sessions_per_second` or concurrency objectives now starts at the right byte shares, but still gets no run time correction (CTL-12 follow up).

## [2026-11-09] plan | Batch 17 merged

The coordinator merged CTL-32 in PR #291, CTL-12 in PR #292, OPS-05 in PR #293, and AGT-09 in PR #294, and stabilized the refused certificate test of the agent in PR #295, which had failed three times on unrelated PRs because of the TLS 1.3 alert and close race. IMG-03 merged in PR #290 after the owner host test converted the real 8 GiB image in 287 s with every check passing, and its scripts joined `mk/img.mk`.

We applied the shared page notes to [Controller](../Controller.md), [Contracts](../Contracts.md), [Testing](../Testing.md), and [Home](../Home.md). The catalog gains AGT-12 (a port filter for captures and a real end to end capture, which the REST contract needs before a capture can start against the real agent), CTL-33 (a version stamp in fps-controller for releases), and CTL-34 (byte weights in the compiler). AGT-10 now also owns the agent side fix of the TLS 1.3 race.

### Shared page notes

None.

## [2026-11-09] ingest | CAP-01 Capture session extraction

CAP-01 adds the `capture/` Python package and the command `python3 -m capture sessions --pcap FILE [--out FILE]`. It reads pcap and pcapng with the standard library, decodes Ethernet, IPv4, IPv6, TCP, and UDP, reassembles each TCP direction (retransmissions, overlaps, out of order buffering, holes), detects handshakes and closes, handles sessions without a handshake, groups UDP flows by 5-tuple with an idle timeout, and writes session JSON that `capture/sessions.schema.json` describes. 44 tests with synthetic captures cover the acceptance items. We created the [Capture](Capture) page, which documents the rules and the JSON fields that CAP-02 to CAP-04 read.

### Shared page notes

- `docs/wiki/_Sidebar.md`: add `[Capture](Capture)` next to the other workstream component pages.
- `docs/wiki/Home.md` and `docs/wiki/Implementation-Plan.md`: link the new Capture page where the CAP workstream appears.
- `docs/wiki/Testing.md`: the table row `test-capture` belongs to the engine capture. Add a row for `lint-cap test-cap` (ruff, mypy strict, pytest, no root, no external tools) and the workflow `cap` once it exists.
- CI: no workflow covers `capture/`. A job `cap` on `ubuntu-24.04` with `actions/checkout@v4`, `actions/setup-python@v5` (3.12), `python -m pip install -r capture/requirements-dev.txt`, and `make lint-cap test-cap PYTHON=python`, triggered by changes to `capture/**`, `mk/cap.mk`, `Makefile`, and `.github/**`, covers it. `.github/workflows/ci.yml` is a shared file, so the coordinator adds the job or a new `cap.yml`.

## [2026-11-09] ingest | AGT-10 shared capture cell and pinned enrollment check in the agent

Three changes in `engine/fps-agent`. First, `fps_agent::control::CaptureCell` is now `pub use fps_capture::CaptureCell`, and `Prepared::start_with` puts the cell into `RuntimeConfig::capture` next to the UDP hooks, so one `StartCapture` records TCP and UDP sessions. A process with clients and servers gives its server runtime an empty cell, so a connection is recorded once, as the UDP workers already did. `tests/run_control.rs` reads the capture file of the HTTP (TCP) and DNS (UDP) plan with its own pcapng reader and finds TCP packets on the HTTP port and UDP packets in it.

Second, with `--tls-ca-sha256` and no CA file the agent now verifies the enrollment endpoint inside the TLS handshake. `PinnedVerifier` finds the pinned SHA-256 among the certificates that follow the leaf, builds a root store of that certificate, and delegates to the webpki verifier with the server name, so the leaf must chain to it. A refusal ends the connection before the HTTP request. `tests/mtls.rs` has three fake endpoints (another CA, only the leaf, a leaf of another CA under the pinned CA) and asserts that each saw no request and still holds the token, and that the agent exits permanently and keeps its token file. The fake endpoint of the older tests now presents `[leaf, CA]` as the controller does since CTL-31. The agent still checks that the `ca_pem` of the answer holds the pinned certificate before it writes `ca.pem`.

Third, the TLS 1.3 race. When the agent presented a client certificate and the first `Register` call on a fresh connection fails with `UNAVAILABLE`, `UNKNOWN`, or `CANCELLED` and a cause that says connection closed, broken pipe, reset, or unexpected EOF, the agent dials again at once, and it exits with the permanent `TLS failure` when the second dial ends the same way. One close stays redialable, so a controller that restarts at the wrong moment does not end the agent, and a controller that is down still gives `connection refused` and the backoff. The rule and its limits are in [Agent](../Agent.md#a-close-right-after-the-handshake). `a_certificate_that_the_controller_refuses_is_a_permanent_failure` requires `Permanent` again and ran 50 times alone and 100 times under CPU load without a failure, and a new test shows that one close is redialed and two in a row are permanent.

Findings:

- A pinned fingerprint alone now needs a controller that presents the CA in the enrollment chain (CTL-31). An older controller makes the agent fail with `the endpoint presented no certificate with the pinned fingerprint`, and a CA file still works.
- The IMG-06 and e2e flows that pass `--tls-ca-sha256` need the CTL-31 controller, which the e2e script already builds.
- Not done, by design: AGT-11 (port filter) and AGT-12.

### Shared page notes

- [Engine](../Engine.md): the open point "the agent has not switched to the shared cell" is closed by this package.
- AGT-05 log entry gap 1 and AGT-08 log entry (token open to a rogue endpoint for the first exchange) are closed by this package.
- [Testing](../Testing.md): `tests/mtls.rs` now has 19 tests and `tests/run_control.rs` checks TCP and UDP packets in one capture.

## [2026-11-09] ingest | CLI-02 fps command line client

The new Go module `cli/` (`github.com/alrawi/FixingPointSystem/cli`, standard library only) provides the command `fps` with `config validate|upload|list|show`, `run start|list|show|stop`, `watch`, and `report`. It reads the API token from `FPS_TOKEN_FILE`, `--token-file`, or `FPS_TOKEN` and never prints it, trusts an extra CA file for HTTPS, prints JSON with `--json`, and documents its exit codes. `fps watch` follows the Server Sent Events stream with reconnection and falls back to polling. The unit tests run against a stub server, and the end to end test runs the real controller with fake agents. We described the client in the new page [CLI](CLI).

The package adds one directory outside `cli/`, as the work package allowed: `controller/cmd/fps-fakeagent`, a thin `main` around `controller/internal/fakeagent`, because `cli/` cannot import the internal packages of the controller. It also adds `mk/cli.mk`, which the root Makefile includes by wildcard, so the root Makefile did not change.

### Shared page notes

- Home and sidebar: link the new page [CLI](CLI) once the batch merges. CLI.md did not exist, so CLI-02 created it.
- Testing: add a row for the CLI. `make lint-cli` runs gofmt, go vet, and golangci-lint in `cli/`, and `make test-cli` runs `go test -race ./...` there, including `TestEndToEnd`, which builds `fps-controller` and `fps-fakeagent` from `controller/` and skips with the build error when that fails. `make test-cli-e2e` runs the end to end test alone. The CLI row of the level table has unit and end to end levels.
- CI: no workflow covers `cli/`. A new `.github/workflows/cli-go.yml` is needed. It triggers on `cli/**`, `controller/**`, `contracts/**`, `.github/**`, `Makefile`, and `mk/cli.mk`, has one job on `ubuntu-24.04` with `GOWORK=off`, and runs from `actions/checkout@v4` and `actions/setup-go@v5` (`go-version-file: cli/go.mod`, `cache-dependency-path: controller/go.sum`), then `gofmt -l .` and `go vet ./...` in `cli/`, `golangci/golangci-lint-action` pinned as in `controller.yml` with `working-directory: cli`, and `go test -race -count=1 ./...` in `cli/`. The test step needs network access to the Go module proxy, because the end to end test builds the controller.
- Controller: the controller workflow already covers `controller/cmd/fps-fakeagent`, so `make lint-ctl` and `make test-ctl` build and lint it. The Controller page can list the helper under the binary section.
- Contracts: the API has no operation that lists configurations, so `fps config list` shows the uploads of the local machine. A CON package could add `GET /configs`. The controller answers 501 to `listRuns`, which `fps run list` reports with exit code 5, until a CTL package implements it.
- Makefile area: `mk/cli.mk` holds the Go client targets only. The SDK targets that the CLI-01 entry suggests (`lint-cli-sdk` and `test-cli-sdk`) are still open and can join the same file.
- Implementation Plan: CLI-02 is done once merged.

## [2026-11-09] ingest | CON-14 signature headers and calibration history

The OpenAPI document moves to 0.5.0. `installModule` names the optional headers `X-Module-Signature-Key-Id` and `X-Module-Signature` and the 400 and 403 answers that CTL-28 already gives, and `Run` gains the optional `calibration` array of `CalibrationStep` objects that CTL-24 and CTL-12 fill. The change is additive. The Python SDK and the UI schema are regenerated, and the controller maps the steps in `runs.ToAPI`. The coordinator regenerates `controller/internal/api/api.gen.go` on the branch, because the header parameters add `InstallModuleParams` to the `InstallModule` signature. See [Contracts](../Contracts.md#signature-headers-and-calibration-history).

### Shared page notes

- Controller page: the section "Passing the signature" says that the OpenAPI contract does not name the headers yet. It does now, from 0.5.0.
- Implementation Plan: CON-14 of phase 2 is done once merged. CON-15 follows on the same files.
- Testing: the repository has no automatic OpenAPI breaking check, only `buf breaking` for the proto files. A tool such as oasdiff in CI would check the additive rule for the REST contract.
- Paths outside the catalog entry: `controller/internal/api/capabilities.go` (version constant), `controller/internal/api/unimplemented.go` and `controller/internal/registry/http.go` (new `InstallModule` argument), `controller/internal/runs/rest.go` and `rest_calibration_test.go` (mapping and its test), `sdk/python/fixingpoint/_generated.py`, and `ui/src/api/schema.d.ts`.

## [2026-11-09] ingest | CTL-33 version stamp in fps-controller

`fps-controller` has `var version = ""` in package main. The release workflow builds with `-ldflags "-X main.version=<version>"`, and `-version` and the startup log report the stamped value, with the Go build information as the fallback when the variable is empty. The release job's check step fails when `-version` does not print the stamped version. A test builds the command with `-X main.version=1.2.3-test` into a temporary directory and reads the version back. The [Operations](../Operations.md#release-workflow) and [Controller](../Controller.md) pages describe it.

### Shared page notes

- Contract: `GET /v1/capabilities` does not report the controller version, because `Capabilities` has no field for it and `api_version` is the REST contract version. A CON package could add an optional `controller_version`, and the api package would take the value through an option.
- Testing: `TestVersionStamp` runs `go build` and is skipped with `-short`.

## [2026-11-09] ingest | MOD-08 IMAP module

MOD-08 adds the `imap` module under `modules/imap`. Its native crate `fps-module-imap` implements fourteen template functions. The client counts its tags up from `A001` with `imap.next`, and the server copies the tag out of the command line in `last` with `imap.tagged`, so the tagged responses match the commands. `imap.fetch` parses a `FETCH` command and renders the requested items, with the body items as literals `{n}` that carry MIME messages from the content module. The same crate renders `SELECT` and `EXAMINE` data, `SEARCH` and `STORE` responses, and `EXPUNGE` numbers, and `imap.literal_marker` and `imap.literal_size` handle the literals that the client sends. Five scenarios cover a message list with header literals (`mailbox_sync`), whole messages from a read-only mailbox (`fetch_messages`), `SEARCH`, `STORE`, and `EXPUNGE` (`search_store`), a literal password and an `APPEND` literal with continuation requests (`login_append`), and `IDLE` with a pushed `EXISTS` (`idle_push`). We updated the [Modules](../Modules.md) page and `modules/imap/README.md`.

nDPI 4.2 classifies any flow with an `AUTHENTICATE` command as IMAPS, so the module has no `AUTHENTICATE PLAIN` scenario and the acceptance (at least 99% IMAP) holds. A port of the nDPI dissector to Python classifies all 40 sessions of the committed capture as IMAP at the fifth payload packet. The real ratio comes from the realism job in CI. The module has no STARTTLS scenario, and ENG-20 adds the engine action that it needs.

### Shared page notes

- `engine/fps-agent/src/modules.rs`: `NativeFunctions` dispatches only `http1` and `dns`, and the MOD-07 note about `smtp` and `content` still holds. A plan with an imap scenario fails every call until the agent also dispatches `fps_module_imap::Imap` and `fps_module_content::Content`, and `engine/fps-agent/Cargo.toml` lists both crates. AGT-13 adds the registry, so MOD-08 did not edit the agent.
- Testing: a mail module that has a Zeek analyzer can reuse `modules/smtp/fixtures/zeek_check.py`. We could not confirm that the Zeek release of the realism job logs IMAP messages, so this module has no log check and relies on the parser error check of the realism runner and on tshark.
- Realism: `realism/labels.py` has no default label names for `smtp` or `imap` (`DEFAULT_CLASSIFIER_NAMES` lists `http1` and `dns`). The module labels name the classifier names in `expected.yaml`, so nothing needs to change. A later nDPI that stops setting IMAPS on `AUTHENTICATE`, or a label that accepts `IMAPS`, would let a scenario with `AUTHENTICATE PLAIN` join.
- `mk/mod-imap.mk` and `.github/workflows/mod-imap.yml` are new files in the style of the smtp module. The workflow runs on `ubuntu-24.04`, a GitHub hosted runner, and never on a self hosted one. The `realism` workflow already selects the module, because it ships `fixtures/capture.sh` and `fixtures/expected.yaml`.
- `Cargo.lock` gained the entry of `fps-module-imap`, as for the other modules.

## [2026-11-09] plan | Batch 18 merged

The coordinator merged CTL-33 in PR #302, CTL-34 in PR #304, MOD-07 in PR #308, AGT-10 in PR #307, CON-14 in PR #303 (after the coordinator applied the regenerated Go API code), CAP-01 in PR #305, and CLI-02 in PR #306. The coordinator added the workflows `cap` and `cli-go`; the first `cli-go` run caught a lint finding and the first real run of the CLI end to end test, which the worker fixed.

We applied the shared page notes to [Controller](../Controller.md), [Testing](../Testing.md), [Home](../Home.md), and the sidebar, which now link [CLI](../CLI.md) and [Capture](../Capture.md). The catalog gains AGT-13 (first party native modules in the agent, so smtp plans run), ENG-20 (TLS upgrade of a running flow for STARTTLS), CTL-35 (list runs), and CON-16 (controller version, configuration listing, and an OpenAPI breaking check, which needs owner approval).

### Shared page notes

None.

## [2026-11-09] ingest | CTL-35 List runs

`GET /v1/runs` (`listRuns`) no longer answers 501. `runs.API` serves it from the new `Orchestrator.List`, which returns the runs newest first with the `state` filter, `page_size` (1 to 500, default 50), and an opaque `page_token`. The order follows a creation sequence that the orchestrator assigns under its lock, and the token names the last sequence of the page, so a run that starts between two requests never shifts or repeats an item. A bad `state`, `page_size`, or token is a 400 problem. The wiring drops the pending stub, and `pendingOps` of the wiring test loses `listRuns`. The contract tests validate every response against the OpenAPI document, and the CLI end to end test now expects exit 0 from `fps run list` and the started run in its output. We described the operation in [Controller](Controller) and [CLI](CLI).

The package changed `cli/e2e/e2e_test.go`, which is outside its catalog paths, because its acceptance names that test.

### Shared page notes

- Testing: `TestServerRoutesEveryOperation` now expects two pending operations, `getRunMetrics` and `streamRunMetrics`, if a count is stated anywhere.
- Contracts: none. `listRuns` is implemented exactly as the OpenAPI document defines it.
- Implementation Plan: CTL-35 is done once merged.

## [2026-11-09] ingest | AGT-04 signed module verification

The agent verifies the signature of every plan module against a trust store before it loads the module. `--module-trust-store FILE` takes the file format of the controller's `trust_store_file` (CTL-11), and `--dev-modules` accepts a module that fails the signature check with one warning per module. The signature is Ed25519 over the UTF-8 bytes of the tree digest, which `ModuleRef.signature` and `signature_key_id` carry. The plan mirror of the agent now reads both fields, which its strict JSON reader refused before. Without a trust store the agent requires no signature and logs one warning, like a controller without a trust store, so the controller end to end test with unsigned example modules is unchanged. A tree digest that differs from the plan digest fails in both modes. Tests reuse the seed 0x07 vectors of CTL-11 and a tree digest vector that Python computed. See [Agent](../Agent.md#signed-modules).

### Shared page notes

- Controller page: the sentence "The agent verifies the signature against its own trust store (AGT-04)" is true now. The key rotation steps need one more line: a rotation reaches an agent only when the new trust store file is on the agent and the agent restarted, because the agent reads the file at startup.
- Testing: `tests/signing.rs` of `fps-agent` is a component test that needs no root and no network.
- Implementation Plan: AGT-04 of phase 2 is done once merged.
- Paths outside the catalog entry: `Cargo.lock` gains `ring` in the dependency list of `fps-agent`. The package was in the lock already (rustls).

## [2026-11-09] ingest | CON-15 capture and criteria contract gaps

The OpenAPI document moves to 0.6.0 and the agent protocol to 0.2.3, both additively. REST gains `stopCapture` (`POST /runs/{id}/captures/{capture_id}:stop`) and the optional `Capture.files` with the agent of each file. The protocol gains `StartCaptureCommand.export_tls_keys` and `Criterion.labels`. `contracts/examples/tests/dns_zone.yaml` uses `dns/lookup_a`, and `tools/contracts/validate.py` validates it against the first party `modules/dns`. The capture `port` stays required, because AGT-12 makes the agent filter by it. See [Contracts](../Contracts.md#capture-and-criteria-gaps) and `contracts/changes/CON-15.md`.

### Shared page notes

- Controller page: the lines that say the REST contract has no stop operation and that `export_tls_keys` has no effect are stale once CTL serves them. The contract has both from 0.6.0 and 0.2.3.
- Agent page: the agent reports 0.2.3, ignores `export_tls_keys` (it writes the key lines whenever it has them), and refuses a plan with a labeled criterion until an AGT package applies `Criterion.labels`. The note about "no labels on the wire Criterion" in the AGT-07 entry is resolved on the contract side.
- Testing: `engine/fps-agent/tests/contract.rs` checks the field numbers and the round trips of the two new fields.
- Follow-up work, for the coordinator to plan: CTL serves `stopCapture`, fills `Capture.files` from `captures.AgentFile`, sends `export_tls_keys`, and sends labeled criteria only to agents of 0.2.3 or later; AGT applies `Criterion.labels` and `export_tls_keys`.
- Go code the coordinator regenerates (`agentpb`, `api.gen.go`) then needs: `StopCapture` in `controller/internal/api/unimplemented.go`, `APIVersion` 0.6.0 in `capabilities.go`, `stopCapture` in `pendingOps` of `wiring_test.go`, and `dns/lookup_a` handling in `wiring/settings_test.go` and `store/locations_test.go` (they load `dns_zone.yaml` against the example modules, which have `resolve` and no `lookup_a`).
- Implementation Plan and the work package list: CON-16 depends on CON-15, which is done once merged.

## [2026-11-09] ingest | ENG-20 Upgrade a running flow to TLS

ENG-20 adds the flow action `tls_upgrade`, which wraps the transport of a running session in TLS in place, so STARTTLS (SMTP, IMAP, POP3, FTP, LDAP) is expressible. `fps-flow` compiles it to `Op::UpgradeTls` with a profile name, an optional role (the default is the role of the side), and an optional server name. `fps-interp` calls a `TlsUpgrader` seam, which the runner sets with `Session::set_tls_upgrader`, over a swappable transport. A program without the action runs over its stream unchanged. `fps-runtime` adds `TlsProfiles`, a registry of named `TlsConnector` and `TlsAcceptor` values of the TRN-04 module, and `RuntimeConfig::tls` hands it to every session. The capture tap of ENG-19 stays below the TLS layer, so a capture holds the encrypted records, and the `NssKeyLog` that the profiles share receives the secrets, so the capture decrypts. A failed handshake is `tls_failure`, and a missing profile, a missing upgrader, bytes buffered before the handshake, or a UDP flow is `internal`.

The loopback test `engine/fps-runtime/tests/tls_upgrade.rs` runs an inline SMTP scenario (greeting, EHLO, STARTTLS, `220`, handshake, EHLO, `MAIL FROM`, QUIT) between two runtimes with a capture. It checks that the first half is plaintext on the wire, that the mail transaction appears nowhere on the wire, and that the exported key log decrypts the second half of both directions with a decrypter built on `ring` that is independent of the TLS module. A key log with flipped digits decrypts nothing. We described the action, the seam, and the tests in [Engine](../Engine.md#tls-upgrade-of-a-running-session).

### Shared page notes

- Contract change needed (a CON package, because `contracts/` is out of the paths of ENG-20): the scenario schema allows no other action keyword, so `tls_upgrade` fails the schema and the Python validator. The engine side parses it already. Add to `$defs/action/properties` of `contracts/schemas/scenario.schema.json`:

  ```json
  "tls_upgrade": {
    "description": "TCP flows only. Upgrades the transport of the running session to TLS in place, as STARTTLS does. The client role starts the handshake and the server role accepts it. Every later action of the side runs over TLS.",
    "type": "object",
    "additionalProperties": false,
    "required": ["profile"],
    "properties": {
      "profile": { "description": "Name of a TLS profile of the run.", "type": "string", "minLength": 1 },
      "role": { "description": "The part in the handshake. Defaults to client on the client side and server on the server side.", "enum": ["client", "server"] },
      "server_name": { "description": "Name that a client handshake verifies and sends as SNI. The engine chooses when it is missing.", "type": "string", "minLength": 1 }
    }
  }
  ```

  In the action table of `contracts/README.md`, next to `spawn`: "`tls_upgrade` | Wrap the transport of the running session in TLS in place. The side's role starts or accepts the handshake, and every later action runs over TLS. TCP flows only." In the semantic rules of `tools/contracts/validate.py` and in `check_action` of `fps-flow`, a `tls_upgrade` in a UDP flow is an error (a new `LoadError` kind, for example `TlsUpgradeOnUdp`, with the same code in both). `fps-flow` accepts the action in every mode today, and the runtime fails a UDP session at the action with reason `internal`. Add a changelog line to `contracts/CHANGELOG.md`.
- Plan: a follow up for MOD-07 (or a later MOD package) can add the scenario `starttls_submission` to `modules/smtp` once the contract change merges. The test scenario of ENG-20 is a template for it, with the greeting, EHLO, STARTTLS, `220`, `tls_upgrade`, EHLO, and the mail transaction. The IMAP, POP3, FTP, and LDAP modules can use the action as well.
- `engine/fps-agent`: the agent does not build `TlsProfiles` yet, so a plan whose scenario holds `tls_upgrade` fails every session with `internal` until an agent package creates the profiles of the run (a `RunAuthority`, one connector and one acceptor per profile name, and an `NssKeyLog` that the capture download can ship) and sets `RuntimeConfig::tls`. The plan or the test configuration needs a place to name the profiles, which is a contract question for that package.
- Metrics: the runtime does not record the `tls.*` metrics of the handshake yet. `TlsSession::report()` has the values, and the interpreter would have to return it.
- [Testing](../Testing.md): the `test-eng` row names the crates under `engine/`, and `fps-runtime` now runs `tests/tls_upgrade.rs`, which needs no external tool.
- The root `Cargo.lock` gained `fps-module-tls` and `ring` in the dependency list of `fps-runtime`, both already locked. `ring` is a dev dependency of the new test.

## [2026-11-09] ingest | IMG-04 Image boot test in CI

IMG-04 adds the workflow `image.yml`. It builds the controller and the static musl agent, builds the image with Packer and QEMU on a GitHub hosted runner, boots the all-in-one role with KVM (TCG as fallback), runs the boot checks and a short HTTP and DNS run inside the VM through the controller REST API and the image's own agent over mutual TLS, uploads the logs and reports, and writes a job summary. The new scripts are `image/tests/vm-run.sh` and `image/ci-summary.sh`, `image/boot-test.sh` gained `--run` and `FPS_TEST_ARTIFACT_DIR`, and `image/build.sh` gained `FPS_SSH_TIMEOUT`. We updated [Image](../Image.md) with the section CI boot test.

### Shared page notes

- [Operations](../Operations.md): the security rules list may name `image.yml` as a workflow that runs on hosted runners only, with a read only token and no secrets.
- [Testing](../Testing.md): the table of workflows may list `image.yml` as the CI boot test of the image.
- `mk/img.mk`: add `image/tests/vm-run.sh` and `image/ci-summary.sh` to `IMG_SHELL_FILES`.

## [2026-11-09] ingest | RLM-04 TLS decryption and JA4 checks

We added the `encryption` check to the realism report. A labels file with a `tls` section names the client profiles and the JA4 fingerprint of each, and a session rule with `tls_profile` ties sessions to a profile. The check samples up to `tls.sample` of those sessions, runs tshark once with the keys that a pcapng capture embeds and with an optional `--keylog` file, and counts a session as decrypted when tshark reads the Finished message of both sides. It computes JA4 for each sampled ClientHello with `realism/ja4.py`, which follows the FoxIO specification and reproduces its worked example `t13d1516h2_8daaf6152771_e5627efa2ab1`, and it compares the result with the profile and with the `tls.handshake.ja4` field of tshark 4.2. A mismatch fails the check and names the parts of the fingerprint that differ. The report format moved to 0.4.0. The evidence is `docs/handoff/RLM-04.md` and the tests `realism/tests/test_ja4.py` and `realism/tests/test_encryption.py`, which build TLS 1.2 and 1.3 captures from real handshakes and run the installed tshark for a matching and a mismatched profile, with embedded and sidecar keys. We described the check in [Realism](Realism#encryption-check).

### Shared page notes

- [Implementation Plan](Implementation-Plan): the realism report seam is at format 0.4.0 and has the `encryption` entry.
- [Testing](Testing): `test-rlm` now also runs `realism/tests/test_encryption.py`, which needs `tshark` and `openssl` and skips without them. The `rlm` workflow already installs tshark through `realism/ci/install-tools.sh`, and its runner has openssl, so the tests run there and in the `realism` workflow without a workflow change.
- [Transport](Transport) and TRN-05: a browser profile needs a documented JA4, because the labels file takes the expected value from the profile. The `ClientProfile` of TRN-04 has no JA4 field, so TRN-05 or the controller must supply the string per profile. TRN-05 acceptance reads "RLM-04 reports the expected JA4 value for every profile", which this check satisfies once a labels file lists the profiles.
- Metric catalog: the check leaves `metrics` empty. `realism.decrypted_ratio` and `realism.ja4_match_ratio`, both gauges with the label `application`, would let the controller read the check, as issue #89 proposes for parser errors.

## [2026-11-09] ingest | MOD-10 FTP module

MOD-10 adds the `ftp` module under `modules/ftp`. Its native crate `fps-module-ftp` implements eleven template functions for the passive mode replies (`pasv_reply`, `epsv_reply`) and their parsers (`pasv_port`, `epsv_port`), the multi line `FEAT` reply, `ls -l` listings, synthetic credentials and file names, and three readers (`number`, `arg`, `length`) that carry transfer sizes between the two sides. Five scenarios cover a listing over PASV (`list_pasv`), a PDF download over EPSV (`retr_epsv`), a ZIP upload (`stor_pasv`), a session with a listing, a download, and an upload on one control connection (`mixed_session`), and a batch of downloads (`batch_download`). Each is a scenario instance with a `control` flow and spawned data flows, so it is the first module that uses `spawn`: the server binds the passive port in the spawned flow before it announces it, the client reads the port out of the 227 or 229 reply with `set` and spawns the same flow after its transfer command, and the spawned side reads the port through the variables of its parent. The files come from `content.binary` with a fixed seed, so the server can measure a file before it sends it. We updated the [Modules](../Modules.md) page and `modules/ftp/README.md`.

The acceptance, one control and one data connection per transfer, is verified by `modules/ftp/fixtures/structure_check.py`. RLM-08 does not exist yet, so the script reads the capture with the CAP-01 extractor `python3 -m capture sessions --payloads`, attributes each data connection to a control connection, compares its port with the 227 or 229 reply, and fails on a refused, repeated, orphaned, or reset connection. It passes on the committed capture of 40 control and 80 data connections, and the unit tests of the script cover every failure. The first recording of the fixture had a refused data connection for every transfer, because the client dialed before the spawned server side had bound the port, so the scenarios now spawn the server side before the reply. The Zeek check `zeek_check.py` could not run in the sandbox, which has no Zeek. The first CI run showed what Zeek 9.0.1 logs: `ftp.log` has a `PASV` or `EPSV` row with the data channel for every transfer and a `RETR` or `STOR` row for every file transfer, with no data channel in the second, and no row for `LIST`, and `files.log` has an `FTP_DATA` file for every data connection, so the check now counts listings through `files.log` and compares the ports of the files with the announced ports. The nDPI 4.2 classifier labels 40 of 40 control connections FTP_CONTROL in the realism job.

### Shared page notes

- `engine/fps-agent/src/modules.rs` dispatches only `http1` and `dns` (the MOD-07 and MOD-08 notes still hold). A plan with an ftp scenario fails every call until the agent also routes `ftp` to `fps_module_ftp::Ftp` and `content` to `fps_module_content::Content`. The dispatch needs a field `ftp: Option<fps_module_ftp::Ftp>` in the module set, an arm for `fps_module_ftp::MODULE_NAME` that checks `catalog_diff(&manifest.functions, &native)` against `fps_module_ftp::FUNCTIONS` like the arm of `http1`, a `"ftp"` arm in the render dispatch, and the dependency `fps-module-ftp` in `engine/fps-agent/Cargo.toml`. The agent must also run the scenario as a `ScenarioInstance` and give it a `FlowEnv` whose opener binds a data port on `accept` and tolerates a `connect` that arrives before the listener, because the control flow spawns the data flow and a plan that runs only single sessions fails at `spawn`.
- Scenario language: a spawned flow cannot be waited for, and a flow cannot read until the peer closes. The module works around both (a delay before `226`, and sizes that travel in `SIZE`, `ALLO`, and the variable `list_entries`). A CON package could add an `expect` stop rule `until_close` and an action that waits for a spawned flow, which would also give the `226` reply a real ordering. A reference to the address of the local host (the client address for `PORT`, the server address for the 227 reply) would remove the variable `server_ip` and make active mode possible. Both are contract changes that MOD-10 does not make.
- Testing: the table of Testing can list `lint-mod-ftp test-mod-ftp e2e-mod-ftp` and the workflow `mod-ftp` with the smtp and imap rows.
- Realism: `realism/labels.py` has no default label names for `ftp`, and the module labels name the classifier names in `expected.yaml`, so nothing needs to change. RLM-08 can replace `structure_check.py` with its scenario graph check for the control and data connections. Passive data connections have no nDPI label in this module, because nDPI classifies a data connection only when it recognises the content, so they stay unlabelled.
- `mk/mod-ftp.mk` and `.github/workflows/mod-ftp.yml` are new files in the style of the imap module. The workflow runs on `ubuntu-24.04`, a GitHub hosted runner, and never on a self hosted one, and it also runs the unit tests and the structure check of the fixture. The `realism` workflow already selects the module, because it ships `fixtures/capture.sh` and `fixtures/expected.yaml`.
- `Cargo.lock` gained the entry of `fps-module-ftp`, as for the other modules.

## [2026-11-09] ingest | MOD-09 POP3 module

MOD-09 adds the `pop3` module under `modules/pop3`. Its native crate `fps-module-pop3` implements thirteen template functions for plain POP3 on port 110. The server greeting carries a timestamp banner from `pop3.banner`, and the client computes the `APOP` digest, the MD5 of the banner and a synthetic secret, with `pop3.apop_digest` from the greeting line in `last`. The server answers each command with a function that reads the command line from `last`: `stat_reply`, `list_reply`, and `uidl_reply` agree on sizes and Dovecot style identifiers, and `retr_reply` and `top_reply` write dot stuffed multi line responses that carry MIME messages from the content module. Six scenarios cover `USER` and `PASS` with `CAPA`, `STAT`, `LIST`, `UIDL`, and `RETR` (`retrieve_all`), an accepted `APOP` (`apop_login`), an `APOP` that the server rejects followed by `USER` and `PASS` (`apop_fallback`), `TOP` previews (`top_preview`), `RETR` with `DELE` and `RSET` (`fetch_delete`), and a short polling session (`poll_new_mail`). We updated the [Modules](../Modules.md) page and `modules/pop3/README.md`.

nDPI 4.2 detects POP3 from a stage counter (`+OK` and `-ERR` packets) plus the distinct commands from the list `AUTH`, `APOP`, `USER`, `PASS`, `CAPA`, `LIST`, `STAT`, `UIDL`, `RETR`, `DELE`, `STLS`. It needs a `PASS` that saved a password, or a stage above 3, which cannot happen because `mail_pop_stage` is a bit field of two bits in `ndpi_typedefs.h`. A session that logs in with `APOP` alone is therefore never identified by DPI (`ndpiReader` 4.2.0 guesses it by port, which the realism runner counts as unknown), and the first capture of this package showed 8 of 40 sessions unknown in the realism job. The module keeps `apop_login` and its `capture.sh` leaves it out of the fixture with `--skip apop_login`. `apop_fallback` tries `APOP`, gets `-ERR [AUTH]`, and logs in with `USER` and `PASS`, so nDPI identifies it at payload packet 6. With that, `ndpiReader` 4.2.0 classifies 40 of 40 sessions of the committed capture as POP3 with the confidence DPI, and the realism runner reports the ratio 1.0. The module has no STLS scenario, and ENG-20 adds the engine action that it needs.

### Shared page notes

- `engine/fps-agent/src/modules.rs`: `NativeFunctions` dispatches only `http1` and `dns`, as the MOD-07 and MOD-08 notes say. A plan with a pop3 scenario fails every call until the agent also dispatches `fps_module_pop3::Pop3` for `fps_module_pop3::MODULE_NAME` (and `fps_module_content::Content` for `content`), and `engine/fps-agent/Cargo.toml` lists `fps-module-pop3 = { path = "../../modules/pop3/native" }`. AGT-13 adds the registry, so MOD-09 did not edit the agent.
- Testing: the module has no Zeek log check, for the reason that the imap module gives, and relies on the parser error check of the realism runner and on tshark.
- Realism: `realism/labels.py` has no default label names for `pop3`. The label in `expected.yaml` names the classifier name `POP3`, so nothing needs to change. nDPI also has a `POPS` name for port 995, which this module does not use.
- `mk/mod-pop3.mk` and `.github/workflows/mod-pop3.yml` are new files in the style of the smtp and imap modules. The workflow runs on `ubuntu-24.04`, a GitHub hosted runner, and never on a self hosted one. The `realism` workflow already selects the module, because it ships `fixtures/capture.sh` and `fixtures/expected.yaml`.
- `Cargo.lock` gained the entry of `fps-module-pop3`, as for the other modules.
- The sandbox of this package had `tshark` and `dumpcap`, and `apt-get install libndpi-bin` gave `ndpiReader` 4.2.0, the version of the CI runners, so the nDPI ratio was measured locally. It had no `zeek` or `ip`, so the capture comes from loopback and the Zeek parser check runs in CI only.
- nDPI follow up: a nDPI release that widens `mail_pop_stage` would let `apop_login` join the fixture. A report to the nDPI project is the owner's call.

## [2026-11-09] ingest | AGT-13 First party native modules in the agent

AGT-13 replaces the two fields of `NativeFunctions` with one registry in `engine/fps-agent/src/modules.rs`. A table maps a module name to the function catalog of its crate and a constructor, and it holds `http1`, `dns`, `content`, `smtp`, `imap`, `pop3`, and `ftp`. A module whose native functions take no settings needs one line, and `dns` keeps its constructor for `zone_file`. `for_modules` takes the set of modules with a WebAssembly extension, as the AGT-11 note asked, so the registry adds no "no native functions" note for them and still refuses their settings. The agent also registers a module that a plan module requires and the plan omits, because the controller lists only the modules of the mix scenarios: an smtp plan names smtp and never `content`, and without this the `content.email` calls of every mail scenario fail in the agent. `tests/first_party.rs` runs an smtp, an imap, and a pop3 scenario through `run` with such a plan, and fails when `content` is removed from the registry. The unit tests resolve every function of every first party manifest. `tests/controller_e2e.sh` installs `content` and `smtp` in the controller and the agent and runs `smtp/relay` through the real pair. We updated [Agent](../Agent.md).

FTP is registered, but its scenarios do not run: the agent refuses scenarios with more than one flow, and `fps-runtime` has no worker that drives a `ScenarioInstance`.

### Shared page notes

- Testing: the table can list `tests/first_party.rs` of the agent and the smtp run of `controller_e2e.sh`. The e2e script needs the Go controller, which the sandbox of this package cannot build, so the CI job `controller-e2e` is its first run.
- Plan, new package for the coordinator: run multi flow scenario instances in `fps-runtime` (a worker that drives `fps_interp::ScenarioInstance` with a `FlowEnv` over the kernel backend, whose opener binds the data port on `accept` and tolerates a `connect` that arrives before the listener, with the session ids, series, and capture of the TCP workers), then lift the one flow check in `engine/fps-agent/src/assemble.rs`. It unblocks the ftp scenarios of MOD-10 and the spawned RTP flows of the SIP module. The `ftp` functions need no further agent change.
- Controller option: the compiler could list the modules that a scenario module requires in `Plan.modules` (with their digests), so the agent verifies them like any module. The agent does not wait for it, because the native crates are linked in and the catalog check covers the manifest when it is installed.

## [2026-11-09] ingest | CTL-36 stopCapture, capture files, and labeled criteria

The controller serves `POST /v1/runs/{id}/captures/{capture_id}:stop` (`captures.Service.Stop`, `captures.API.StopCapture`) and fills `Capture.files` from `captures.AgentFile` in every capture answer. `export_tls_keys` of the REST request reaches `StartCaptureCommand`. The compiler copies the `where` filter of a criterion into `Criterion.labels` and refuses a plan when an agent reports an engine_api below 0.2.3 (`compiler.ErrAgentTooOld`, fed by one line in the run orchestrator), and `agents.Manager.Prepare` refuses to send such a plan (`agents.ErrPlanUnsupported`). `stopCapture` left `pendingOps` of the wiring test, and `pending.StopCapture` forwards to the `CaptureHandler`. The flake in `TestDownloadResumesAfterAnInterruptedUpload` was a race in the fake agent, which cancelled the upload call after a 50 ms sleep and could discard chunks that the controller had not read, so the controller resumed below the offset that the test computed from the bytes that the fake agent counted. The fake agent now half closes the call, which keeps the order of the stream. See [Controller](../Controller.md#captures).

### Shared page notes

- Testing: `controller/internal/captures/stop_test.go`, `controller/internal/compiler/labels_test.go`, and `controller/internal/agents/labels_test.go` are the new test files, and they run under `make test-ctl` and `make test-ctl-captures`.
- Agent page: until AGT-14 applies `Criterion.labels`, the Rust agent refuses every plan with a labeled criterion, so a configuration with `where` fails at the prepare command of the real agent, after the controller sent it (the agent reports 0.2.3). `export_tls_keys` still has no effect in the agent.
- Implementation plan and the work package list: CTL-36 is done once merged. The unlabeled variants of the contract examples run as before.
- Follow-up for the coordinator: `wiring.Inventory.AvailableAgents` leaves `compiler.Agent.EngineAPI` empty on purpose, so the validation of a configuration (`POST /v1/configs/{id}:validate`) does not refuse `where` for a fleet that has one old agent. A later package may add a finding there that names the agents that are too old.
- Follow-up: `controller/internal/fakeagent` and `controller/internal/runs/orchestrator.go` (one line, `EngineAPI` in the compiler inventory) lie outside the catalog paths of CTL-36. Both changes are needed by the acceptance and are small.

## [2026-11-09] ingest | TRN-05 TLS client fingerprint profiles

We added four browser like client profiles to `fps-module-tls`, `chrome-136`, `edge-134`, `firefox-139`, and `safari-18.5`, in `modules/tls/native/src/browser.rs`. Each carries the `ClientProfile`, the `expected_ja4` that this implementation produces, the `browser_ja4` of the real browser, its sources, and a list of gaps. `ClientProfile` gained `sig_schemes`, which orders the `signature_algorithms` extension. The CI test `modules/tls/tests/ja4.rs` runs a real handshake per profile, computes the JA4 of the recorded ClientHello with `realism/ja4.py`, and asserts it equals `expected_ja4`. A second test reads the fingerprint from tshark 4.2 and asserts the same. Finding: rustls with the ring provider cannot reproduce a browser ClientHello. It offers 10 suites against 15 to 20, sends 11 extensions against 16 or 17, and cannot send SCT, application_settings, record_size_limit, delegated credentials, renegotiation_info, ECH GREASE (ring has no HPKE), or certificate compression (no decompressor). No profile matches its browser's JA4, and Chrome, Edge, and Safari end up with one fingerprint, `t13d1011h2_61a7ad8aa9b6_6d021c4c45cd`, while Firefox has `t13d1011h2_61a7ad8aa9b6_f674693fb0dc`. We described the gaps in [Transport](Transport#browser-profiles-and-ja4). The evidence is `docs/handoff/TRN-05.md` and the tests above.

### Shared page notes

- [Testing](Testing) and the `mod-tls` workflow: `.github/workflows/mod-tls.yml` runs only `cargo test -p fps-module-tls --test capture`, so the tshark half of the JA4 test does not run there. Add this step after the capture step: `- name: Check the JA4 of the browser profiles with tshark` with `env: FPS_REQUIRE_CAPTURE_TOOLS: "1"` and `run: cargo test -p fps-module-tls --test ja4 -- --nocapture`. The workflow's `paths` already include `modules/tls/**`, and python3 is on the runner. The Python half runs without it in the `rust` job of `ci.yml`, which runs `cargo test --workspace`.
- [Realism](Realism#encryption-check): a labels file takes the `ja4` of a profile from `expected_ja4` in `browser::BROWSER_PROFILES`, for example `tls.profiles.chrome-136.ja4: t13d1011h2_61a7ad8aa9b6_6d021c4c45cd`. The list form also accepts `browser_ja4`, but traffic from these profiles never carries it.
- [Implementation Plan](Implementation-Plan): a browser accurate fingerprint needs a TLS stack with free control of the suite list and the extensions, for example BoringSSL, whose license needs a review against GPL-3.0, or a patched rustls with a ClientHello hook. This needs an owner decision, and no work package covers it.

## [2026-11-09] plan | Batch 19 merged

The coordinator merged CTL-35 in PR #314, AGT-04 in PR #319, ENG-20 in PR #320, MOD-08 in PR #318, RLM-04 in PR #316, IMG-04 in PR #315 (after adding its scripts to `mk/img.mk`), and CON-15 in PR #317. For CON-15 the coordinator regenerated `agentpb` and `api` with the regen workflow, added the `stopCapture` 501 stub and resolved it on the wiring server, set `APIVersion` to 0.6.0, and mapped `dns/lookup_a` to the example dns module in the Go tests that install the example modules. The image boot test of IMG-04 ran green on CON-15 as its first real use.

We applied the shared page notes to [Controller](../Controller.md), [Testing](../Testing.md), and [Home](../Home.md). The catalog gains CON-17 (the `tls_upgrade` action in the scenario contract, which needs owner approval), CTL-36 (serve `stopCapture`, capture files, export of TLS keys, and labeled criteria), AGT-14 (TLS profiles, key export, and labeled criteria in the agent), and MOD-20 (STARTTLS scenarios for smtp and imap).

### Shared page notes

None.

## [2026-11-09] ingest | CON-16 controller version, configuration listing, and REST breaking check

The OpenAPI document moves to 0.7.0, additively. `Capabilities` gains the optional `controller_version`, and `GET /configs` (`listConfigs`) lists the stored configurations with `page_size` and `page_token` like `listRuns`. The comment of `MixEntry.weight` says "session share"; the protocol stays at 0.2.3 because a comment changes no wire behavior. The new workflow `openapi-breaking.yml` runs oasdiff on the OpenAPI documents against the base and fails on a breaking change, and `tools/contracts/test_openapi_breaking.py` proves it with a deliberately breaking fixture. See [Contracts](../Contracts.md#version-configuration-listing-and-breaking-check) and `contracts/changes/CON-16.md`.

### Shared page notes

- Testing: the REST documents now have an automatic breaking check (`openapi-breaking.yml`, oasdiff `v1.11.7` built with `go install`). The line that says the repository has none, in the CTL-34 and CON-14 entries, is stale.
- Controller page: `listConfigs` answers 501 until a CTL package serves it, and `controller_version` stays absent until the api package takes the build version through an option (CTL-33 finding). CLI page: `fps config list` can use `listConfigs` once the controller serves it.
- CI: the pinned oasdiff version is in `.github/workflows/openapi-breaking.yml` (`OASDIFF_VERSION`). A dependency bot or the coordinator raises it by hand.
- Go code the coordinator regenerates (`api.gen.go`): the stub, `APIVersion` 0.7.0, the `pending` method, and `pendingOps` were already edited by this package.

## [2026-11-09] ingest | IMG-05 Container images

IMG-05 adds container images and a compose lab under `image/containers/`. `Dockerfile.controller` builds the static controller (Go, CGO off) into an empty root file system as user 10001, and has a second target, `tools`, with the lab helpers. `Dockerfile.agent` builds the static musl agent into an empty root file system as user 10002, with the `http1` and `dns` module trees. Base images are pinned by digest. `compose.yaml` runs one controller and two agents on a lab network: the step `prep` writes the admin API token to a volume, `enroll` mints one enrollment token per agent through the admin socket and publishes the public CA certificate, and the agents enroll over HTTPS and register over mutual TLS. `lab/run-test.sh` runs a short `http1` and `dns` test with the client side in agent1 and the server side in agent2. The workflow `containers.yml` builds the images, runs the lab on a GitHub hosted runner, and uploads the logs. We updated [Image](../Image.md) with the section Containers.

### Shared page notes

- [Operations](../Operations.md): the security rules list may name `containers.yml` as a workflow that runs on hosted runners only, with a read only token, no secrets, and no registry login or push.
- [Testing](../Testing.md): the table of workflows may list `containers.yml` as the build of the container images and the compose lab test.
- `mk/img.mk`: add `image/containers/run-lab.sh`, `image/containers/static-check.sh`, and the three scripts in `image/containers/lab/` to `IMG_SHELL_FILES`, and let `test-img` call `image/containers/static-check.sh` (it needs no Docker daemon).

## [2026-11-09] ingest | RLM-05 Content variety check

We added the `content` check to the realism report. The runner reassembles the payloads of each TCP direction from the sequence numbers, splits HTTP/1 streams into messages and UDP into datagrams, and hashes each normalized unit with SHA-256. HTTP units drop the headers that vary without changing the content, such as `Date` and `ETag`, DNS units drop the transaction identifier, and a labels file can drop more headers. The duplicate ratio is counted per application and direction, and the check fails when an application is above `content.max_duplicate_ratio`, which defaults to 1% and which `--max-duplicate-ratio` overrides. The entry also reports the size distribution (quantiles, standard deviation, and coefficient of variation) and compares it with `content.sizes` when the labels give one. Encrypted sessions are skipped and counted, because the RLM-04 decryption path gives no plaintext. The report format moved to 0.5.0. The evidence is `docs/handoff/RLM-05.md` and `realism/tests/test_content.py`, which builds a capture with repeated bodies that fails and a varied capture that passes. We described the check in [Realism](Realism#content-variety-check).

### Shared page notes

- [Implementation Plan](Implementation-Plan): the realism report seam is at format 0.5.0 and has the `content` entry. The check is opt in, so labels files of earlier packages behave as before. GATE2 and CTL-12 must add a `content` section, or pass `--max-duplicate-ratio`, to include the check.
- [Testing](Testing): `test-rlm` now also runs `realism/tests/test_content.py`, which needs no external tool and no workflow change.
- Metric catalog: the check leaves `metrics` empty. `realism.duplicate_payload_ratio`, a gauge with the label `application`, would let the controller read the check, as issue #89 proposes for parser errors.
- Encryption check: the check would cover TLS sessions if RLM-04 exposed the decrypted application data, for example through `tshark -T fields -e tls.app_data`. It skips them now.

## [2026-11-09] ingest | MOD-04 HTTPS scenarios

MOD-04 adds four http1 scenarios over TLS: `https_fetch` (Chrome 136, TLS 1.3, port 8443), `https_keepalive_browse` (Firefox 139, TLS 1.3, port 8444), `https_fetch_tls12` (Safari 18.5, TLS 1.2, port 8445), and `https_keepalive_browse_tls12` (Edge 134, TLS 1.2, port 8446). Each side runs `tls_upgrade` as its first action. The client names the browser profile and the SNI `www.example.test`, and the server names `server-tls13` or `server-tls12`. The browsers offer `h2` and `http/1.1`, the servers select `http/1.1`, and the certificate comes from the run authority of the TLS module.

The tests in `modules/http1/tests/https.rs` run the scenarios over TLS in memory and check the version, ALPN, SNI, the encrypted wire, the key log, and the JA4 of every ClientHello against the `expected_ja4` of its profile. The fixture `http1.pcapng` now holds 120 plain and 80 TLS sessions, and it embeds the TLS keys as a decryption secrets block (`editcap --inject-secrets`). The labels give each port a `tls_profile` and the JA4. The realism runner reports nDPI conformance 1.0 for both groups (HTTP for the plain sessions, TLS for the https sessions), no tshark parser errors, and 80 of 80 decrypted sessions with 80 of 80 matching JA4. We described the module in [Modules](../Modules.md#https-scenarios).

nDPI cannot see inside TLS, so the acceptance item "nDPI classifies at least 99% of decrypted fixture sessions as HTTP" is measured by `fixtures/decrypted_check.py`: it decrypts the capture with tshark and the embedded keys, writes the plaintext as plain TCP sessions with the same endpoints, and scores that view with the realism runner. nDPI 4.2.0 classifies 80 of 80 decrypted sessions as HTTP, and tshark parses 200 requests and 200 responses in the 80 TLS sessions of the capture. The view is synthetic (built from tshark's output), which the README states.

### Shared page notes

- Workflow `.github/workflows/mod-http1.yml` (out of the paths of MOD-04): add `modules/tls/**` to both `paths` lists, because the http1 tests now depend on `fps-module-tls`, and add this step to the `module` job after "Score the committed fixture":

  ```yaml
      - name: Check the HTTP inside the TLS sessions of the committed fixture
        run: python modules/http1/fixtures/decrypted_check.py modules/http1/fixtures/http1.pcapng
  ```

  The job already installs `libndpi-bin` and `tshark`, and `tools/contracts/requirements.txt` gives the realism runner its Python packages. The `harness` job needs nothing: `capture.sh` runs the check itself and `editcap` comes with `tshark`. The test `modules/http1/tests/fixture.rs` runs the same check inside `cargo test`, skips itself without the tools, and fails instead with `FPS_REQUIRE_CAPTURE_TOOLS=1`, so the `rust` job runs it only where the tools exist.
- Contract and engine: the scenario schema allows `transport: {module: tls, profile: ...}` on a flow, but `fps-flow` rejects the keyword in every runnable mode (`unsupported: a transport module`), and the validator does not look at it. The https scenarios therefore use `tls_upgrade`. Decide whether the schema should drop `transport` (a CON package) or the engine should implement it as an upgrade right after `connect` or `accept` (an ENG package). Until then the keyword is a trap, because a scenario that names it validates and then fails to load.
- [Transport](../Transport.md#browser-profiles-and-ja4), for the TRN workstream: the expected JA4 of a browser profile holds only for the first handshake of a connector. A connector with `ClientResumption::InMemory` sends `session_ticket` (0x0023), and its second TLS 1.3 handshake adds `pre_shared_key` (0x0029), which changes the extension count and hash. A connector with `ClientResumption::Disabled` never sends `session_ticket`, so its JA4 has 10 extensions and the hash `648ed004696a` for Chrome. The module tests of MOD-04 build a connector per session, which keeps every handshake at the documented value. `TlsProfiles` in `fps-runtime` shares one connector per profile, so AGT-14 must build a connector per session, or the labels of a run must list the fingerprints of resumed sessions too.
- AGT-14: the agent must register the profile names of the https scenarios, which are the four browser profile names on the client side and `server-tls13` and `server-tls12` on the server side (TLS 1.3 only and TLS 1.2 only, ALPN `http/1.1`, a certificate for `www.example.test`), and it must ship the key log with the capture so the realism runner decrypts it. `modules/http1/tests/common/tls.rs` is a reference for the registry.
- [Realism](../Realism.md#encryption-check), for the RLM workstream: nDPI has no decrypted view, so a module over TLS cannot meet an acceptance item about the protocol inside TLS with the conformance check alone. `decrypted_check.py` builds a decrypted view from `tshark -z follow,tls,raw,N` and scores it with the runner. A later RLM package could move that into the runner as a check (an option `decrypted_view: true` on the `tls` labels) so MOD-06 and MOD-20 do not copy the script.
- MOD-06 and MOD-20 will want the same profile registry. `modules/http1/tests/common/tls.rs` and `common/http.rs` are candidates for a shared test crate under `tests/`.
- [Testing](../Testing.md): `make test-mod-http1` now also runs `tests/fixture.rs`, which calls python3, tshark, and ndpiReader.
- The root `Cargo.lock` gained `fps-module-tls` and `rustls` in the dev dependencies of `fps-module-http1`, both already locked.
- The sandbox of this package had `ip`, `tcpdump`, `tshark`, `editcap`, and `ndpiReader` after `apt-get install iproute2 tcpdump`, and network namespaces worked, so the committed capture comes from the QA-01 harness and not from a loopback recording.

## [2026-11-09] ingest | CON-17 The tls_upgrade action in the scenario contract

CON-17 adds the flow action `tls_upgrade` to the scenario schema and moves the scenario contract from v0.3 to v0.4, an additive minor change like CON-04 and CON-10. The validator reports the action in a UDP flow as an error, at any depth of `loop` and `branch`, and `tools/contracts/test_contracts.py` covers a valid TCP scenario and the UDP failure. The controller's embedded copy of the scenario schema is refreshed so the Go registry accepts the keyword. We described the change in [Contracts](../Contracts.md#the-tls_upgrade-action).

### Shared page notes

- Engine, for an ENG package: `check_action` of `fps-flow` should reject `tls_upgrade` in a UDP flow with a new `LoadError` kind (for example `TlsUpgradeOnUdp`), and `engine/fps-flow/tests/fixtures/verdicts.yaml` should gain a case so the Rust test and `test_fixtures.py` agree with the validator. It was left out of CON-17, because `engine/fps-flow/` is outside its paths.
- Go: no code change is needed. `controller/internal/registry/schema/scenario.schema.json` is a byte copy of the contract and was refreshed in this pull request, as `TestEmbeddedScenarioSchemaMatchesContract` requires. Go cannot build in the worker sandbox, so CI runs it.
- [Testing](../Testing.md) and the plan: no change. MOD-20 (STARTTLS variants) depends on CON-17 and AGT-14.

## [2026-11-09] ingest | ENG-22 Refuse tls_upgrade on UDP in the flow loader

ENG-22 closes the gap that CON-17 left between the two validators. `tools/contracts/validate.py` refused `tls_upgrade` in a UDP flow, but `check_action` of `fps-flow` accepted it and the runtime failed the session with `internal`. `check_action` now returns the new `LoadError::TlsUpgradeOnUdp` with the message "tls_upgrade applies only to TCP flows", at the location of the action. The check runs on every action that `walk` visits, so it holds at any depth of `loop` and `branch`. Three fixtures carry the verdicts for both validators in `engine/fps-flow/tests/fixtures/verdicts.yaml`: `tls_upgrade_tcp` (accept, top level and inside a loop, both sides), `tls_upgrade_udp` (reject), and `tls_upgrade_udp_nested` (reject, a branch arm inside a loop). `tests/fixtures.rs` and `tests/test_fixtures.py` both pass, with the same error pointers. We described the rule in [Engine](../Engine.md#tls-upgrade-of-a-running-session).

### Shared page notes

- Testing: no change. The new fixtures run in the existing `test-eng` target, which runs `cargo test -p fps-flow` and the pytest of `engine/fps-flow/tests`.
- The `internal` reason for a UDP flow in the failure table of ENG-20 stays as a defence for programs that bypass the check, for example a `Program` compiled from a hand built document.

## [2026-11-09] plan | Batch 20 merged

The coordinator merged CTL-36 in PR #327, RLM-05 in PR #328, TRN-05 in PR #329, AGT-11 in PR #331, MOD-09 in PR #333, MOD-10 in PR #332 (after resolving a Modules.md conflict), IMG-05 in PR #330 (after adding its scripts to `mk/img.mk`), CON-16 in PR #326 (after regenerating `api` and `agentpb` and resolving the wiring merge with CTL-36), and CON-17 in PR #334. Two tests failed once and passed on re-run, the CLI end to end test and the agent enrollment test; CLI-03 and AGT-15 track them.

We applied the shared page notes to [Testing](../Testing.md) and [Home](../Home.md), and the `mod-tls` workflow now runs the JA4 test of the browser profiles with tshark required. The catalog gains CLI-03 and AGT-15 (flaky tests), ENG-21 (extension seams), CTL-37 (serve listConfigs and the controller version), and ENG-22 (refuse tls_upgrade on UDP in the flow loader).

TRN-05 found that rustls cannot produce a browser ClientHello: all four profiles produce a JA4 that differs from the real browser's, and three of them share one value. A browser accurate fingerprint needs another TLS stack or a patched rustls, which is an owner decision.

### Shared page notes

None.

## [2026-11-09] plan | Batch 21 merged

The coordinator merged ENG-22 in PR #341, RLM-08 in PR #343, CTL-37 in PR #342, AGT-13 in PR #345, MOD-04 in PR #346, and ENG-21 in PR #344, and fixed the flaky controller e2e test for CLI-03 in PR #347. The CLI-03 worker found that the failure was in `controller/cmd/fps-controller/e2e_test.go`, not in `cli/e2e`: the orchestrator moves a run to running before Start reaches the agent. For MOD-04 the coordinator made the report print step of seven workflows accept entries without `applications`, and added the decrypted HTTPS check to `mod-http1`. For ENG-21 the coordinator added the two agent lines after AGT-13 merged.

With AGT-13 the real agent runs the smtp, imap, and pop3 modules; the controller e2e test relays mail through smtp and content. FTP is registered but needs multi flow instances in the runtime.

The catalog gains ENG-23 (multi flow scenario instances in the runtime), AGT-16 (multi flow scenarios and digested extension bytes in the agent), and CON-18 (decide the transport keyword of the scenario contract, which needs owner approval). AGT-14 now also carries the per session TLS connector and the server profiles that MOD-04 found it needs.

### Shared page notes

None.

## [2026-11-10] ingest | ENG-21 extension seams found by AGT-11

`fps-runtime` now closes the three seams that AGT-11 found. `fps_runtime::close_reason` is public, so a runner outside the crate maps a session outcome to a `CloseReason` with the same function as the worker. `SessionKey` has a `transport` field (`fps_runtime::Transport`, a re-export of `fps_wasm::Transport`), and `SessionExtensions::open` passes it to the extension, so a UDP session's extension sees `udp`; the worker sets `Transport::Tcp`. `ExtensionSet::load_module_bytes(&manifest, bytes, limits)` compiles bytes that the caller holds and checks the catalog against the manifest, and `load_module_dir` calls it, so existing callers are unchanged. The tests show that a test extension which refuses `udp` fails a UDP session and serves a TCP session, and that the compiled component is the passed bytes and not the file on disk. We updated the section on extensions in [Engine](Engine). The evidence is `docs/handoff/ENG-21.md`.

## Shared page notes

- Follow up for a later AGT package (`engine/fps-agent`, not edited here because AGT-13 edits it). In `udp.rs`, delete the private `close_reason` and call `fps_runtime::close_reason`. In the `SessionKey { .. }` literal of the UDP loop, add `transport: fps_runtime::Transport::Udp`. In `modules.rs`, read `extension.wasm` once, digest those bytes with the rest of the module tree, and call `ExtensionSet::load_module_bytes(manifest, &bytes, WasmLimits::default())` with the same bytes, instead of `load_module_dir`. A module without the file still loads no extension.
- Any other `SessionKey { .. }` literal outside `fps-runtime` fails to compile until it sets `transport`. In this repository only the UDP loop of `fps-agent` builds one.

## [2026-11-10] ingest | CTL-37 List configurations and controller version

`GET /v1/configs` (`listConfigs`) no longer answers 501. `store.Handler` serves it from the new `Repository.List`, newest first, with `page_size` (1 to 500, default 50) and an opaque `page_token`, in the design of `listRuns`: the order is a creation sequence, and the token names the last sequence of the page, so a configuration stored between two requests never shifts or repeats an item. The sequence is a new column `seq` (`INTEGER PRIMARY KEY AUTOINCREMENT`, schema version 2), which a migration fills from the old rows in creation order, so tokens survive a restart and `VACUUM`. `GET /v1/capabilities` reports `controller_version` from the version stamp of CTL-33 (`buildVersion()` in `cmd/fps-controller`), passed through `api.WithControllerVersion` and `wiring.Options.Version`. `fps config list` asks the controller and uses its history file only when the first request answers 501. The contract tests validate every `listConfigs` response against the OpenAPI document, and the controller and CLI end to end tests cover the listing and the version. We described the changes in [Controller](Controller) and [CLI](CLI).

The package changed files outside its catalog paths: `controller/internal/wiring/` (the `pending.ListConfigs` stub, `pendingOps` of the wiring test, and `Options.Version`) and `cli/` including `cli/e2e`, because its deliverables and acceptance name them.

### Shared page notes

- Testing: `TestServerRoutesEveryOperation` now expects two pending operations, `getRunMetrics` and `streamRunMetrics`, if a count is stated anywhere.
- Contracts: none. `listConfigs` and `controller_version` are implemented exactly as the OpenAPI document defines them. A dev build reports `(devel)` as `controller_version`, because `buildVersion()` returns it when no stamp and no module version exist.
- Implementation Plan: CTL-37 is done once merged.

## [2026-11-10] ingest | RLM-08 Session structure check

We added the `session_structure` check to the realism report. The runner reads the flow graph of a scenario file (flows with their transport and server port, `after` edges, and `spawn` edges with their loop and branch counts), groups the sessions of the capture by client address into scenario instances, and compares the connection count and the order with the graph. A flow occurs as often as its parent spawns it, an `after` edge requires the later flow to start once the earlier flow completed, and a `spawn` edge requires the child to start while its parent runs. A failure names the scenario, the instance, and the violated edge with both sessions and their times. The check is opt in, through a `structure` section in the labels or `--scenario FILE`, and the report format moved to 0.6.0. The evidence is `docs/handoff/RLM-08.md` and `realism/tests/test_structure.py`, where the `web_browse` scenario of the specification (a lookup, then the page) passes and a capture with the page fetch before the lookup fails on the edge `after lookup -> page`, and where the `mixed_session` scenario of `modules/ftp` checks one control and three data connections. We described the check, its grouping rule, and its limits in [Realism](Realism#session-structure-check).

### Shared page notes

- [Modules](Modules): the MOD-10 section says that RLM-08 does not exist yet. It exists now. `modules/ftp/fixtures/structure_check.py` still checks what the new check does not: the data port against the 227 and 229 reply, a FIN of both sides, and the ban on active mode. The committed `ftp.pcapng` mixes five scenarios on one address, so the new check needs one capture per scenario, or a `match` per scenario, to replace the count.
- [Implementation Plan](Implementation-Plan): the realism report seam is at format 0.6.0 and has the `session_structure` entry. The check is opt in, so earlier labels files behave as before. GATE2 and CTL-12 must add a `structure` section or `--scenario`, and QA-05 can name the check as the evidence of the connection count criterion of MOD-10.
- [Testing](Testing): `test-rlm` now also runs `realism/tests/test_structure.py`, which needs no external tool and no workflow change. The check needs PyYAML to read scenario files, which `realism/requirements-dev.txt` already lists. A job that runs the check outside the test environment installs `fps-realism[yaml]`.
- Contracts: the specification and the examples both have a scenario named `web_browse`, one with a `lookup` and a `page` flow and one with a single `browse` flow. A contract change could rename the second one, so the name means one scenario.
- Module realism job: `realism/ci/module-realism.sh` could pass `--scenario` for each scenario that a module fixture records, once the fixture scripts record one scenario per capture. No workflow change is needed for this package.

## [2026-11-10] ingest | AGT-14 TLS profiles, TLS key export, and labeled criteria in the agent

The agent builds the TLS profiles of a plan, ships the TLS key log in the capture file, and applies the labels of a criterion. `fps_agent::tls` scans the compiled scenarios of the mix for `tls_upgrade`, refuses a plan at prepare when an action names a profile that the table of its role lacks, and builds a `TlsProfiles` for `RuntimeConfig::tls`: the four browser profiles of TRN-05 on the client side, `server-tls13` and `server-tls12` (one version, ALPN `http/1.1`, a certificate for `www.example.test`, `localhost`, and the server names of the actions) on the server side. The authority of a run is derived from the run seed, so a client agent and a server agent trust each other without an exchange. Every connector and acceptor writes its secrets to a `KeyTap`, which keeps lines only while a capture with `export_tls_keys` runs. The capture assembly puts them into the joined pcapng as one decryption secrets block per section, ahead of the packets, so the download decrypts alone. `Criterion.labels` select series (catalog labels only, `side` picks the side), and the refusal of labeled criteria in `convert.rs` is gone. `tests/tls.rs` runs https through the agent with a server side criterion, a client process and a server process with one seed, a capture that decrypts with the lines of the file alone (a `ring` decrypter), and a ClientHello shape check over three handshakes. `tests/controller_e2e.sh` runs `http1/https_fetch` under the real controller with a `where: {side: server}` criterion and a negative control. We described it in [Agent](../Agent.md#tls-profiles).

### Shared page notes

- Outside the catalog paths: `modules/tls/native/src/authority.rs` gained `RunAuthority::from_pkcs8_der` (additive, one unit test), because `ServerIdentity` can only come from a `RunAuthority` and `generate` draws from the system random source. The root `Cargo.lock` lists `fps-module-tls` and `num-bigint` (both already locked) in the dependencies of `fps-agent`.
- [Testing](../Testing.md): `make test-agt` now runs `tests/tls.rs`, which needs no external tool. The e2e script installs the first party `http1` module instead of the example one (same name and version), and its first test runs `http1/single_fetch`.
- [Controller](../Controller.md) lines 244 and 595 are stale: the Rust agent applies labels and puts the key log into a capture only when `export_tls_keys` is true. [Contracts](../Contracts.md) line 175 says the agent refuses labeled criteria, which no longer holds.
- No SMTP STARTTLS scenario exists yet (MOD-20), so the acceptance item about SMTP STARTTLS is met with https in the e2e script and the agent tests, and the STARTTLS path is covered by ENG-20's runtime test. MOD-20 needs a client profile that is not a browser. It can use `chrome-136` with `server-tls13` today, or add a profile to `tls::client_profiles` and `tls::build`.
- A real REST capture of an https run still needs AGT-12 (the REST contract requires a port and the agent refuses one), and CI has no tshark in the `controller-e2e` job. The decryption is verified in `tests/tls.rs`.
- Follow up for ENG: `TlsProfiles` shares one connector per profile. The agent works around the resumption that this causes by disabling tickets on its own servers, which does not help against a third party server that issues them. A factory that builds a connector per session in `fps-runtime` would remove the workaround. The runtime also records no `tls.*` metrics yet.
- Follow up for CON: the seed derived authority means that anyone who has the plan can sign a certificate that the clients accept. A plan field that carries a certificate and key would fix that if a run ever needs it.

## [2026-11-10] ingest | CAP-02 Scenario generation from sessions

We added `python3 -m capture scenario`, which turns a CAP-01 sessions document (with payloads) into a module directory of `manifest.yaml` and one scenario per session, with client and server flows. Each turn is a `send` and an `expect` that matches by a delimiter or a length derived from the data. Field detection replaces Content-Length and chunked sizes, random tokens, UUIDs and transaction ids that repeat across a request and response, HTTP dates, epoch timestamps, and cookies that a later request echoes. Every heuristic has a false positive guard, and the generator renders each template again and falls back to literal bytes when the length does not match. All 608 sessions of the module fixture captures generate scenarios that validate and whose modeled byte counts are exact. The replay with the real `fps-agent` (loopback mode) gave equal byte counts, and the namespace mode runs in CI. We described the command, the heuristics, the limits and the replay job in [Capture](Capture). The evidence is `docs/handoff/CAP-02.md`, `capture/tests/test_fields.py`, `capture/tests/test_scenario.py`, and `capture/tests/replay.py`.

### Shared page notes

- [Testing](Testing): `capture/tests/test_replay_harness.py` needs root, `tcpdump`, `ip` and the `fps-agent` binary, and skips without them. `cap.yml` does not run it. The job to add (namespace mode) is on the Capture page, under Replay test.
- [Implementation Plan](Implementation-Plan): CAP-03 must scrub captures before a scenario is valid, because the default manifest of CAP-02 records `source: capture` with `scrubbed: false`, which the schema rejects. CAP-04 reads the same sessions document and is not affected.
- Contracts: the core template functions have no integer to bytes function (so a binary length prefix stays a literal), no clock function (so an HTTP date becomes a scenario variable), and the contract does not say whether `after` carries variables (the generator uses `spawn`, which does). The validator strips placeholders and then rejects a remaining `{{` or `}}`, so literal braces next to a placeholder have to be written as `hex(..)`.

## [2026-11-10] ingest | CON-18 The transport keyword

We decided the flow keyword `transport` of the scenario contract and moved the contract to v0.5. The keyword is now sugar for a leading `tls_upgrade` on each side, the client role on the client side with `server_name` and the server role on the server side, and the validator and `Scenario::load` both accept it. It applies only to TCP flows, and a UDP flow reports the existing `TlsUpgradeOnUdp` verdict. We chose this over removing the keyword because the engine already built `Op::UpgradeTls`, so the sugar costs one op per side. The change to `engine/fps-flow` is minimal and sits in this package because the two validators must agree. The evidence is `contracts/changes/CON-18.md`, `tools/contracts/test_contracts.py`, and the shared fixtures `transport_tcp.yaml` and `transport_udp.yaml`, which run in the Rust test and in `test_fixtures.py`. We described the rule in [Contracts](Contracts#the-transport-keyword).

### Shared page notes

- [Engine](Engine): line 46 says that `Scenario::load` still rejects transport modules. It desugars `transport` now, and the TLS upgrade section can name the keyword.
- [Modules](Modules) and `modules/http1/README.md`: both say that the loader rejects `transport: {module: tls}`. The MOD-04 scenarios keep `tls_upgrade`, because their sides use different profiles, so only the wording changes.
- Contracts: `contracts/changes/README.md` says the coordinator folds entries into `CHANGELOG.md`. CON-18 also added its own section to `contracts/CHANGELOG.md`, as the package deliverable asked, so the coordinator need not fold it again.

## [2026-11-10] ingest | ENG-23 Multi flow scenario instances in the runtime

`fps-runtime` runs scenarios with more than one flow. A worker whose `FlowRef` points at a scenario with several flows drives one `fps_interp::ScenarioInstance` for every session start (client) or accepted connection (server), through a new `InstanceEnv` that implements `FlowEnv` over the kernel backend. The entry flow dials, or takes the accepted connection, as a single session does. Every other flow dials the rendered port and retries a refused connect for up to two seconds, or binds the rendered port on the address of the entry connection, accepts one connection, and releases it, retrying a bind that finds the port in use. Every flow side gets its own capture tap, session id, native functions, and extension instances, and counts in the session series of its flow under `application`, `scenario`, and `side`. A scenario with one flow keeps the single session path, with no extra series and no extra allocation. The config check refuses a spawned entry flow and a scenario with a UDP flow. The acceptance test runs `modules/ftp` `mixed_session` between a client runtime and a server runtime: eight instances give 32 sessions on each side, all succeeded, and the capture of the client sessions shows one control and three data connections per instance. We updated [Engine](../Engine.md).

### Shared page notes

- Agent, for AGT-16 (`engine/fps-agent`, not edited here because AGT-14 edits it). In `assemble.rs`, delete the `s.flows.len() != 1` refusal and refuse instead a scenario with any `L4::Udp` flow among several flows (`s.flows.len() > 1 && s.flows.iter().any(|f| f.l4 == L4::Udp)`), because the runtime refuses it at `Runtime::start` with a less specific error. The rest of `assemble` already reads flow 0 for the L4, the accept port, and `FlowRef::new(scenario, 0)`, which is the entry flow that the runtime expects. In `modules.rs`, `compile` calls `Scenario::parse_with`, which refuses `spawn` (`LoadError::Unsupported`); call `Scenario::parse_instance(&s.source, ctx.as_ref())` for every scenario (it accepts what `parse_with` accepts), and `with_params` and constant folding stay as they are. The ftp scenarios need nothing else: the server workers bind data ports themselves, and `ClientConfig::port` replaces only the entry connect, so `ExternalServer.port` in a client simulator topology reaches the control connection and the data connections go to the ports that the 227 and 229 replies announce.
- Testing: the table can list `cargo test -p fps-runtime --test instances`. `engine/fps-runtime` gained the dev dependencies `fps-module-ftp` and `fps-module-content`, so `Cargo.lock` gained two entries in the dependency list of `fps-runtime`.
- Follow up for a package on `engine/fps-interp` (ENG-07): `ScenarioInstance` builds its sessions without a `TlsUpgrader`, so a `tls_upgrade` action in an instance flow fails with `internal`. An `InstanceConfig` field or a `FlowEnv` method that returns the upgrader would fix it, and `fps-runtime` would pass `TlsProfiles` through. The same package could pass the session id to `FlowEnv::stream`, `datagram`, and `functions`: the runtime now predicts it by counting starts (a side's id is the first id plus the number of sides started before it, valid while an instance runs one side per flow) and a debug assertion checks the prediction against every `SideRecord`.
- Follow up for SIP (MOD package) and a runtime package: a worker instance runs TCP flows only. A scenario with spawned RTP flows needs an `InstanceEnv::datagram` opener that connects or binds `KernelDatagram` sockets as the UDP workers of the agent do, and the agent has its UDP workers in `udp.rs` outside this runtime.
- Capture (CAP): the ring writes a session when it ends, so a capture of an instance has the control connection after its data connections and the file is not in time order, which the `packets` helper of the `fps-capture` tests rejects. Wireshark and `reordercap` accept it, and the test of this package parses frames without the order check. A capture of such sessions could sort within the flush if a consumer needs time order.
- Metrics: the series carry no `flow` label, because the metric catalog has none, so flows of one module share their series (`application=ftp` counts control and data connections together). A distinct application per flow needs a different `module` on the flows.

## [2026-11-10] ingest | RLM-06 Temporal distribution check

We added the `temporal` check to the realism report. The runner compares the inter arrival times of sessions (the gaps between their first packets, per application and over all sessions) and the payload sizes (the units of the content check, per application and direction) with target distributions of the labels through the Kolmogorov Smirnov test. A target is constant, exponential, uniform, lognormal, or Pareto, written with the parameter names of a scenario `delay` for arrivals and in bytes for sizes, or an empirical sample, a file of values, or a reference capture. The significance level α is a parameter (default 0.01, `temporal.alpha` or `--ks-alpha`), and a comparison with fewer than `min_samples` observations (default 30) reports `insufficient_data` and fails the check. The entry reports the statistic, the p value, the method, the sample size, the observed spread, and a reason in words. The KS tests are in pure Python (`realism/ks.py`), exact for small samples and asymptotic above that, because the runner has no numeric dependency. The check is opt in, through a `temporal` section in the labels or `--ks-alpha` or `--ks-min-samples`, and the report format moved to 0.7.0. The evidence is `realism/tests/test_ks.py`, which matches the critical value tables and `scipy.stats` values, and `realism/tests/test_temporal.py`, where pcapgen captures from the target pass and captures with a shifted mean gap, a fixed pace, shifted lognormal sizes, or a wrong constant fail. We described the check, its targets, and its limits in [Realism](Realism#temporal-distribution-check).

### Shared page notes

- [Implementation Plan](Implementation-Plan): the realism report seam is at format 0.7.0 and has the `temporal` entry. The check is opt in, so earlier labels files behave as before. GATE2 and CTL-12 must add a `temporal` section with the target distributions, or pass `--ks-alpha` with one, and the targets must follow the test configuration of the run, because the test configuration has no arrival process or size distribution of its own (load objective and phases only), so the labels author derives them, for example a Poisson process of r sessions per second has exponential gaps with `mean_ms` 1000 / r.
- [Testing](Testing): `test-rlm` now also runs `realism/tests/test_ks.py` and `realism/tests/test_temporal.py`, which need no external tool and no workflow change. The check needs no new dependency, and `numpy` and `scipy` stay out of `realism/requirements-dev.txt`.
- Specification: the temporal row of the realism table says that the KS test passes at α = 0.05. The check defaults to α = 0.01, so the gate suite sets α explicitly. The metric catalog has `realism.ks_statistic` and `realism.ks_p_value` with the labels `application` and `property`, and the check emits them per application for `inter_arrival`, `request_bytes`, and `response_bytes`. Comparisons over all sessions and over both directions have no catalog label, because the label `application` is a module name and the property list has no `both`, so a contract change could add them, for example an `all` value for `application`.
- Module realism job: `realism/ci/module-realism.sh` could add a `temporal` section per module once a module fixture records enough sessions, because a short fixture has fewer than 30 gaps and reports `insufficient_data`. No workflow change is needed for this package.

## [2026-11-10] ingest | UI-03 Test configuration editor

The UI has a configuration list at `/configs` and an editor at `/configs/new` and `/configs/{id}`. Forms for network, profile, load, timeline, and criteria (plus name and topology) and a YAML view edit one text, so an edit in either shows in the other. Ajv checks the text against `contracts/schemas/test-config.schema.json` in the browser and puts each failure at its field by JSON Pointer. Save as new posts the YAML text to `createConfig`, and Validate on controller runs `validateConfig` on the stored copy, storing the text first when it changed, and shows the findings next to the fields. The round trip definition is: text stays byte for byte until a form edits it, an edit goes through a `yaml` Document serialized with `lineWidth: 0` so comments, key order, and style survive, and JSON from the controller shows as canonical YAML in schema key order. `ui/src/config/roundtrip.test.ts` runs every file of `contracts/examples/tests/` through the model and asserts byte identity. We described the editor, the definition, and the mock routes in [Web UI](Web-UI).

The package added `ajv` and `yaml` as runtime dependencies of `ui/package.json` (they were development dependencies), which changes `ui/package-lock.json` only by dropping their `dev` flags. The editor route loads lazily, so the initial JavaScript stays at 112.2 kB gzip against 250 kB. The mock server gained the four configuration operations, and `mock/configs.test.ts` validates their responses against the OpenAPI document.

### Shared page notes

- Testing: the UI level now includes `mock/configs.test.ts` and `ui/e2e/configs.spec.ts`. Both run inside the existing `make test-ui` and `make e2e-ui` targets, so no target changes.
- Contracts: no change. Two observations for the owner. `getConfig` returns only JSON, so comments in a stored YAML are lost when the editor reloads a stored configuration. An update operation (`PUT /configs/{id}`) does not exist, so the editor can only save as new.
- Implementation Plan: UI-03 is done once merged. UI-07 can use `/configs/new` and the labels in `ui/e2e/configs.spec.ts` for the configuration flow.

## [2026-11-10] ingest | MOD-05 HTTP/2 framing and HPACK functions

We added the native crate `fps-module-http2` under `modules/http2/native/`. It has twenty template functions: encoders for the connection preface, `SETTINGS` and its acknowledgment, `HEADERS` with `CONTINUATION`, `DATA` with padding and `END_STREAM`, `WINDOW_UPDATE`, `PING` and its acknowledgment, `GOAWAY`, and `RST_STREAM`, and readers for a server (`frame_length`, `frame_stream`, `frame_field`, `headers_decode`, `header_value`, `settings_value`, `data_payload`, `data_frames`, `headers_frames`). The HPACK encoder follows a documented policy per field (static table, dynamic table with size updates, Huffman) and the module value keeps one encoder and one decoder per connection side. The evidence is `docs/handoff/MOD-05.md`: the RFC 7541 Appendix C.2 to C.6 vectors, an interop test with the `h2` crate 0.4 in both directions, a catalog test, an interpreter flow test with a scenario that reads frames, and a seeded fuzz loop that ran 461350 rounds in 60 seconds without a panic. We described the module in [Modules](Modules#the-http2-module).

### Shared page notes

- [Modules](Modules): the page has a table row and a section for `http2`, written in this package. The row says that the module has no scenarios and no fixture yet, because `modules/http2/manifest.yaml` belongs to MOD-06.
- Agent registry: `engine/fps-agent/src/modules.rs` needs a dependency `fps-module-http2 = { path = "../../modules/http2/native" }` in `engine/fps-agent/Cargo.toml` and this entry in `REGISTRY`. `stateless!` does not fit, because `Http2` is a struct with state and not a unit value, so the entry is `Registration { name: fps_module_http2::MODULE_NAME, catalog: || catalog_of!(fps_module_http2), build: |ctx| { if ctx.given.is_some() { return Err(BuildError::Settings("the plan gives settings, but its native functions take none".to_owned())); } Ok(Box::new(fps_module_http2::Http2::default())) } }`. The test `the_module_value_is_clone_send_and_sync` shows that the type satisfies the `NativeModule` bounds. The agent test that lists the registered modules (`["http1", "dns", ...]`) needs the new name.
- Module build files: `mk/mod-http2.mk` and the CI step are not part of this package. The 60 second fuzz test is `cargo test -p fps-module-http2 --release --test fuzz -- --ignored fuzz_60s`, and a workflow step for it is `run: cargo test -p fps-module-http2 --release --test fuzz -- --ignored fuzz_60s --nocapture` in the rust job, or in a scheduled job if 60 extra seconds per push is too much. The short fuzz run, the Appendix C vectors, and the `h2` interop run with `cargo test --workspace` already.
- Cargo.lock: the file gains only the entry of `fps-module-http2`, because every dependency, `h2`, `http`, `bytes`, `tokio`, `rand_pcg`, `serde_norway`, `fps-interp`, and `fps-io`, is in the lock already.
- MOD-06 (manifest and scenarios): `cargo run -p fps-module-http2 --example print_catalog` prints the `functions:` list that the manifest must hold, and `tests/catalog.rs` compares `modules/http2/manifest.yaml` with the native catalog as soon as the file exists. A scenario reads a frame with two `expect` actions and keeps the payload in `last`, because `set` renders to lossy text. `tests/data/h2c_flow.yaml` shows the idiom.
- [Testing](Testing): the realism job needs HTTP/2 detection by nDPI and tshark on a cleartext (h2c prior knowledge) capture, which MOD-06 must confirm, because browsers and most servers use h2 over TLS only.

## [2026-11-10] plan | Batch 22 merged

The coordinator merged CON-18 in PR #352, RLM-06 in PR #353, ENG-23 in PR #354, UI-03 in PR #355, CAP-02 in PR #358, MOD-05 in PR #356, and AGT-14 in PR #357. AGT-14 derives the run's TLS authority from the run seed so that client and server agents trust each other without an exchange; the key protects nothing, which is acceptable only because these certificates serve test traffic, and the TLS module documents it.

We applied the shared page notes to [Engine](../Engine.md), [Modules](../Modules.md), [Controller](../Controller.md), [Contracts](../Contracts.md), and [Home](../Home.md), and the `cap` workflow gains the `replay` job of CAP-02, which replays generated scenarios with the real agent in the namespace harness. The catalog gains ENG-24 (per session TLS connectors, TLS inside instance flows, and tls metrics), MOD-21 (parser errors on live http1 captures, seen twice in CI), and CON-19 (contract gaps from CAP-02 and RLM-06, which needs owner approval). AGT-16 now also registers http2 and lifts the one flow refusal per ENG-23, and MOD-06 carries the http2 manifest catalog and the fuzz job.

### Shared page notes

None.

## [2026-11-10] ingest | MOD-06 HTTP/2 module

We added the manifest, four scenarios, tests, and a fixture to the `http2` module. The scenarios are `h2c_browse` (port 8082) and `h2c_upload` (8081) with prior knowledge, and `https_browse` (8443, `chrome-136`) and `https_upload` (8444, `firefox-139`) over TLS 1.3 with ALPN `h2`. They show six concurrent streams with interleaved DATA frames, browser shaped SETTINGS with `SETTINGS_ENABLE_PUSH` 0, WINDOW_UPDATE flow control, PING, and a graceful two step GOAWAY. We also added `mk/mod-http2.mk` and `.github/workflows/mod-http2.yml` (GitHub-hosted runners only) with the module, harness, and 60 s fuzz jobs. The evidence is `docs/handoff/MOD-06.md` and the module README: tshark 4.2.2 parses all 80 sessions of the capture without parser errors, `decrypted_check.py` decrypts 40 of 40 TLS sessions and counts 180 requests with 180 responses, the `h2` crate accepts both directions of every scenario, and nDPI 4.14.0 (built in the workflow, run on GitHub Actions) classifies 40 of 40 cleartext sessions and 40 of 40 decrypted sessions as HTTP2. nDPI 4.2.0 has no HTTP/2 protocol and reports the cleartext sessions as Unknown. We described the module in [Modules](Modules#the-http2-module).

### Shared page notes

- [Modules](Modules): the table row and the http2 section are updated in this package.
- Agent registry (AGT-16): `engine/fps-agent/src/modules.rs` needs the `Http2` entry that the MOD-05 note describes (`Registration { name: fps_module_http2::MODULE_NAME, catalog: || catalog_of!(fps_module_http2), build: ... Box::new(fps_module_http2::Http2::default()) }`, and the dependency in `engine/fps-agent/Cargo.toml`). We did not touch `engine/fps-agent`.
- Agent TLS profiles: the https scenarios name the server profile `server-tls13-h2`, which is TLS 1.3 only and selects ALPN `h2`. `engine/fps-agent/src/tls.rs` has only `server-tls13` and `server-tls12`, which select `http/1.1`, so the agent needs a `server-tls13-h2` profile and the browser profiles `chrome-136` and `firefox-139` (the fixture harness registry in `modules/http2/tests/common/tls.rs` builds it).
- Testing and CI, `realism.yml` (outside this package): `realism/ci/install-tools.sh` installs `libndpi-bin`, which is nDPI 4.2.0 on ubuntu-24.04. That nDPI has no HTTP/2 protocol and labels every cleartext h2c session Unknown (with `-d`), so the job `module (http2)` of `realism.yml` fails the `http2` conformance check (0 of 40) until the install builds a newer ndpiReader. The `mod-http2` workflow does it: it builds nDPI tag 4.14 (verified on Actions: `ndpiReader -H` lists HTTP2, 40 of 40 cleartext and 40 of 40 decrypted sessions classify as HTTP2) and selects it with `FPS_NDPI_REAL_READER` and the wrapper `modules/http2/fixtures/ndpi_reader_compat.py` as `FPS_NDPI_READER`, because the `-C` flow file of nDPI 4.14 uses `|` as the separator and `ndpiReader -h` ends with 1, which `realism/classifier.py` does not accept. The owner can move this into `install-tools.sh`, or teach `parse_ndpi_csv` the `|` separator (it also needs `ndpiReader -h` exit codes to be tolerated). The Testing page needs the rows `lint-mod-http2`, `test-mod-http2`, `fuzz-mod-http2`, and `e2e-mod-http2`. `make test-mod-http2` skips the fixture score when tshark or an ndpiReader that lists HTTP2 is missing.
- Zeek: the HTTP analyzer of Zeek 9.0.1 starts on port 8080 and reported one parser error per h2c session there, so the cleartext scenarios use ports 8082 and 8081. Zeek has no HTTP/2 analyzer, so it ignores h2c on other ports.
- nDPI and the client first rule: nDPI detects HTTP2 on a cleartext flow only when the client sends first. With the server SETTINGS ahead of the client preface, 26 of 40 flows were classified. Every scenario server therefore waits for the 24 octet preface.
- TLS module bug (outside this package): `TlsSession::poll_fill` in `modules/tls/native/src/session.rs` fails with "received plaintext buffer full" when one 16.5 KiB chunk of ciphertext completes more than 16 KiB of plaintext while the earlier plaintext is unread. Large bursts over TLS fail. Our https scenarios run with small bodies in tests and fixture (`--var-tls`). The fix is to treat that rustls error as backpressure: stop reading, keep the unconsumed ciphertext, and retry after the application drains the plaintext.
- Cargo.lock: the file gains the dev dependency entries of `fps-module-http2` (`fps-backend-kernel`, `fps-golden`, `fps-module-tls`, and `rustls`).
- Catalog summaries: seven function summaries in `modules/http2/native/src/catalog.rs` were shortened to 200 characters, the limit of the manifest schema. Names, parameters, types, and defaults did not change.

## [2026-11-10] ingest | AGT-12 port filter for captures and a real end to end capture

The agent accepts `StartCaptureCommand.port` and records only the sessions that it selects, for TCP and UDP. `fps_agent::portfilter` reads the port as, in this order, empty (every session), the name of a port of the plan (the sessions whose client or server host lies in a pool on that port, which is what the REST contract of `startCapture` requires), or a server port, a comma separated list, or a range (`53`, `80,443`, `8000-8999`), matched against the server port of the session for both transports. Anything else is `ERROR_CODE_INVALID_ARGUMENT`. The `filter` and `snap_length` fields stay refused. `tests/controller_e2e.sh` now captures through `POST /v1/runs/{id}/captures` on the real agent: a dns run with port 18681, with port 9 (a valid file with no packet), and with the port name `server0`, and an https run with `export_tls_keys` true (the file holds a decryption secrets block of type 0x0A with the TLS key log) and false (none). Each capture is stopped with `POST .../captures/{id}:stop`, downloaded, and checked against `Capture.files[]` for content type, size, SHA-256, and packet count, and parsed by a small reader in the script (and by tshark when it is installed). The [Agent](../Agent.md#port-filter) page describes the filter.

Decisions. First, the contract says the REST `port` is a port name and the catalog says "server port"; the agent takes both, with a name winning, so a client that follows the OpenAPI document and a client that asks for "port 53" both work. Second, the TCP taps live in `fps-runtime` and read `fps_capture::CaptureCell`, outside the paths of this package, so the filter acts when `StopCapture` joins the ring: it reads the synthesized Ethernet frames, finds where a session starts, takes the server end from its first frame, and drops the frames of other sessions. The reported `packets`, `bytes`, and `digest` describe the filtered file. Third, the ring still takes the sessions that the filter drops, so `max_bytes` and the ring bound count them.

### Shared page notes

- [Controller](../Controller.md): the lines that say a capture through the REST API fails with `501` against the real agent are stale. The agent accepts a port name of the plan and a server port, and `controller_e2e.sh` downloads captures. The controller sends the port through unchanged and does not check it against the plan, so an unparsable port reaches the agent and comes back as `INVALID_ARGUMENT` (HTTP 400 if the controller maps it so).
- [Testing](../Testing.md): the filter is tested by `tests/run_control.rs::a_capture_with_a_port_skips_the_sessions_of_other_ports` and the unit tests of `src/portfilter.rs` (`make test-agt`), and the controller e2e job (`make test-agt-controller`) runs the REST captures. The `controller-e2e` job installs no tshark, so the script uses its own pcapng reader and calls tshark only when it exists.
- Follow-up for the ENG workstream: a predicate on the flow in `fps_capture::Capture::begin` (or a per worker cell in `fps-runtime`) would keep the other sessions out of the ring, so the byte limit and the ring bound would count only what the filter keeps. The agent code needs no change when it lands, except that `Captures::start` hands the filter to the capture.
- Follow-up for the coordinator: the end to end script could not run in the worker sandbox, which has no Go toolchain access, so the PR's `controller-e2e` job is its first run.

## [2026-11-10] ingest | RLM-07 Mix accuracy check

We added the `mix_accuracy` check to the realism runner in `realism/mix.py`. It measures the achieved mix in two ways, from the run metrics (`sessions.attempted`, `bytes.tx`, and `bytes.rx` per scenario) and from nDPI on the capture (sessions and application payload bytes per application), and compares each with the configured weights of the test configuration (`profile.mix`, `profile.basis`) for the session basis, the byte basis, or both. The tolerance is 2 percentage points by default and configurable, and the comparison is exact. Per application and basis the entry reports the configured share, both achieved shares, both deltas, the counts, and a reason in words for each failing source. A scenario maps explicitly to an application in the labels (`mix.scenarios`), and the application gives the nDPI names of the conformance check. Sessions that nDPI names as no application of the mix form an `(unmatched)` row with a configured share of 0. The check is opt in: a `mix` section in the labels, or `--test-config`, `--run-report`, `--mix-tolerance`, or `--mix-basis`. The report format is at 0.8.0. A run report that is 3 points off for one application fails, and shares within 2 points pass, in `realism/tests/test_mix.py` with synthetic run reports and pcapgen captures (a stub, a fake ndpiReader, and the real ndpiReader when installed). The [Realism](../Realism.md#mix-accuracy-check) page describes the check, and the runner README gives the formats. The evidence is `docs/handoff/RLM-07.md`.

### Shared page notes

- Contract note for the controller (CTL): the `RunReport` of `GET /v1/runs/{id}/report` has no counts per scenario, so the check reads the series of `GET /v1/runs/{id}/metrics?view=scenario&side=client`, saved as a file (alone, or under `metrics` next to the report). A report that carries a `scenarios` table with `scenario`, `sessions`, and `bytes` would let the check run on one file, and the check already reads that table. Gate 2 (`tests/gates/gate2/`) can save the metric series of a run next to its capture and call `python3 -m realism score --test-config ... --run-report ...`.
- [Testing](../Testing.md): the tests run under `make test-rlm`. `realism/tests/test_mix.py` runs the real ndpiReader when it is installed, as `test_ndpi_reader.py` does.
- The report version moved to 0.8.0 and the four test modules that asserted 0.7.0 now assert 0.8.0. A package that adds an entry at the same time takes the next minor version, so two such packages may conflict on that line of `realism/report.py` and on the four assertions.
- Metric catalog (CON): `mix.share_pct` and `mix.abs_error_pp` have the label `application` only, so this entry leaves `metrics` empty, as the structure check does. A label for the source (`metrics` or a classifier) would let the check report them.
- Follow up for RLM: a scenario with several connections per session (`web_browse`) needs a way to count nDPI sessions per scenario instance, for example through the structure reconstruction of RLM-08. Until then the bytes basis is the way to check such a mix.

## [2026-11-10] ingest | UI-04 Run launch and live metrics

The UI has a run list with a start form at `/runs` and a live view of one run at `/runs/{id}`. The form starts a stored configuration with `startRun`, optionally on chosen agents, and the view shows the run state with the states it saw, nine counters, and five SVG line charts of the `application` view that update with every tick, and it stops the run with `stopRun`, forced or not. The view reads the metrics stream with the fetch reader of UI-01, fills history and the gap after a dropped connection from `getRunMetrics`, reconnects with `Last-Event-ID`, and polls `getRunMetrics` once per second when the stream answers 501, as `fps watch` does. The mock server serves the six run and metrics operations, validated against the OpenAPI document by `mock/runs.test.ts`, and a recorded stream in `ui/src/runs/fixtures/run-stream.sse` is replayed by the component tests, which assert the rendered counters and chart points. We described the views, the feed, the mock, and the tests in [Web UI](Web-UI).

We wrote the charts as SVG instead of adding uPlot, which D11 names and the lock file lacks. The initial JavaScript grew from 112.2 kB to 119.6 kB gzip against 250 kB, and no dependency was added.

### Shared page notes

- Testing: the UI level gains `mock/runs.test.ts`, `ui/src/pages/Runs.test.tsx`, and `ui/e2e/runs.spec.ts`. All run inside the existing `make test-ui` and `make e2e-ui` targets, so no target changes.
- Contracts: no change. Observations for the owner. The description of `streamRunMetrics` says only that each event's data is a `MetricSample`. The event `end`, whose data is `{"state": ...}`, the `retry` field, and the tick number as the event id exist in the controller (`controller/internal/metrics/rest.go`) and not in the contract, and the UI depends on `end`. The 501 answer for a controller without a stream is not in the contract either, although the CLI and the UI handle it. The stream sends only the newest tick of each connection, so a client has to read `getRunMetrics` to fill a gap. `Run` has no list of state transitions, so a view that opens late cannot show the earlier states.
- Decisions: D11 names uPlot for live charts, and UI-04 used a small SVG chart instead. The owner may confirm or ask for uPlot.
- Implementation Plan: UI-04 is done once merged. UI-05 can reuse `LineChart`, `format.ts`, and `StateBadge`. UI-07 can use the labels in `ui/e2e/runs.spec.ts`.

## [2026-11-10] ingest | CON-19 Contract gaps found by CAP-02 and RLM-06

We closed the four gaps that CAP-02 and RLM-06 found, with additive changes only. The scenario contract moves to v0.6 and adds the core functions `int_bytes(value, width, endianness)` and `now(format)` (`http_date`, `epoch_s`, `epoch_ms`). `now` reads the clock, so the contract says that goldens and replays pin it and that its output length is fixed, and neither function draws from the seeded generator. The contract also states the rule for variables across `after`: a flow sees the variables of the flows before it on the same role, and the two roles share none during a run, which the engine already does. The test configuration moves to v0.3 and gains optional `arrival` and `size` distributions on the profile and on each mix entry (`constant`, `exponential`, `uniform`, `lognormal`, `pareto`, with the parameter names of the scenario `delay` and of the RLM-06 targets). The metric catalog moves to 0.3.0 with the `application` value `all` and the `property` value `both`, and the module name `all` is reserved. The validator, new tests in `tools/contracts`, the README, the CHANGELOG, the [Contracts](Contracts) page, `contracts/changes/CON-19.md`, and the three embedded controller copies carry the change, and `ui/src/api/schema.d.ts` is regenerated. The evidence is `docs/handoff/CON-19.md` and `tools/contracts/test_contracts.py`.

### Shared page notes

- [Engine](Engine): the core function list says `fill`, `hex`, and `rand_int`, and it should gain `int_bytes` and `now` when ENG implements them. `now` must never fold, and the engine needs a clock seam with a pinned clock for tests. The rule for variables across `after` needs no engine change, and an ENG test could pin it.
- [Capture](Capture): the notes that there is no clock function and that combined scenarios use `spawn` can change once the engine accepts the functions, because CAP-02 can then emit `int_bytes`, `now`, and `after`.
- [Realism](Realism): the temporal check can read its targets from `profile.arrival` and `size` of the test configuration and emit the `all` and `both` series. `realism/schema/realism-report.schema.json` needs the new values.
- [Controller](Controller): the compiler decodes the test configuration with `KnownFields(true)`, so a configuration that declares `arrival` or `size` passes the schema and fails in the compiler until a CTL package accepts the fields. The `coreResult` table of the registry can gain `int_bytes` and `now`.
- [Implementation Plan](Implementation-Plan): CON-19 leaves four follow ups, which are ENG (functions and clock), CTL (compiler fields and result types), RLM (targets from the test configuration), and CAP (use the functions).

## [2026-11-10] ingest | ENG-24 TLS per session connectors, instance TLS, and tls metrics

`fps-runtime` builds a client connector for every session when the profile is registered with `TlsProfiles::with_client_factory`, gives every flow of a scenario instance a `TlsUpgrader`, and records the `tls.*` handshake metrics. A session of a factory profile has a fresh resumption store, so it never resumes and its ClientHello keeps the JA4 of its profile against a server that issues tickets. The factory keeps the resumption setting of the profile and does not disable it, because a TLS 1.2 ClientHello without `session_ticket` has another JA4. `TlsProfiles::with_client` stays and stays shared, so existing callers compile and behave as before. `fps_interp::FlowEnv` gained `tls_upgrader(flow, side)` with a default of `None`, and `InstanceEnv` implements it, so a `tls_upgrade` in a spawned flow succeeds. The upgrader collects the `HandshakeReport` of every handshake in a sink that the worker drains into its shard when the session or instance ends: `tls.handshakes`, `tls.resumptions`, `tls.handshake_failures`, `tls.alerts.tx`, `tls.alerts.rx`, and `tls.handshake_time` with the `port` and `side` labels. A handshake that the open timeout cancels counts as a failure through a drop guard. `FlowRef::port` carries the test port name for the `port` label (default `default`). `tests/tls_sessions.rs` checks three sessions with one JA4 (computed with `realism/ja4.py` from a ClientHello that a relay records), a shared connector control whose later sessions resume and change JA4, a spawned flow with `tls_upgrade`, a failed handshake with its alerts, and the series in the proto JSON of a snapshot. We updated [Engine](../Engine.md#tls-upgrade-in-the-runtime).

### Shared page notes

- Agent, for AGT-16 (`engine/fps-agent`, not edited here because AGT-12 edits it). In `tls.rs` `build`, replace `let connector = TlsConnector::new(&profile, roots.clone()).map_err(tls_error)?; profiles = profiles.with_client(browser.name, connector);` with `let roots = roots.clone(); profiles = profiles.with_client_factory(browser.name, move || TlsConnector::new(&profile, roots.clone()));` (validate once with a first `TlsConnector::new` so a bad profile still fails at prepare). Then the server profiles may issue tickets again (`ServerResumption::Tickets` or leave `ServerProfile::default()`), the module documentation section "One connector per session" can go, and the ClientHello shape check of `tests/tls.rs` still holds. In `assemble.rs`, set `flow_ref.port = Some(<test port name of the mix entry>)` so the `tls.*` series carry the `port` label of the plan instead of `default`. The criteria code reads `tls.resumption_ratio` from `tls.resumptions` and `tls.handshakes`, which now exist.
- [Testing](../Testing.md): the `test-eng` row can list `cargo test -p fps-runtime --test tls_sessions`, which needs `python3` (for `realism/ja4.py`) and no other tool.
- `engine/fps-runtime/src/config.rs` carries `#[allow(clippy::large_enum_variant)]` on `Role`: the new `FlowRef::port` field pushed `ServerConfig` over the lint threshold, and boxing the variant would break every caller that builds a `Role`. A package that changes `Role` anyway can box it.
- Follow up for the TLS module (TRN): `TlsConnector` cannot clone itself with a fresh store, so `with_client` cannot become per session. A `TlsConnector::fresh()` that shares the `ClientConfig` pieces and replaces `resumption` would let the registry give a per session connector to the existing API and drop the factory closure from callers.
- Follow up for STATS: `TransportCounters` still registers the three `tls.*` counters for a port and side up front but nothing uses it. The runtime registers its `tls.*` series on demand with `Shard`, because the alert and histogram series have no helper. A helper in `fps-stats` could replace both.
- A client's `tls.handshake_time` runs from the ClientHello to the Finished message, and a server's from the start of `accept`, as `HandshakeReport::elapsed` defines it, so the server value includes the wait for the ClientHello.

## [2026-11-10] ingest | MOD-21 http1 captures repeat a source port

The realism job `module (http1)` failed on three fresh captures with 2 to 4 parser errors on plain HTTP sessions and passed on re-run. Each failed capture held fewer plain sessions than the peers ran (116, 116, and 118 of 120) and as many parser errors as lost sessions. The cause is a client source port that the kernel picks a second time for destination port 8080, which gives two sessions one 5-tuple. The fixture peer of `http1` now gives every session its own source port, and `capture.sh` fails with the cause when the capture holds fewer sessions than ran. The evidence is `docs/handoff/MOD-21.md`.

### Shared page notes

- [Modules](Modules): the http1 section gained one sentence about the source ports. The same fault can hit the peers of `dns`, `ftp`, `smtp`, `imap`, and `pop3`, because they use the kernel connector with a kernel chosen source port, and a module with many sessions to one destination is most exposed. A follow up could add a per session source port to `fps-backend-kernel` (`Connector`), or let `capture.sh` of every module check the session count as the http1 script does.
- [Testing](Testing) and the realism runner: the session table keys sessions by 5-tuple, so a repeated tuple shows up as a lost session and not as an error of the runner. A realism check that compares the session count with the number the peers ran would name the cause for every module.

## [2026-11-10] ingest | CAP-03 Scrubbing and provenance

We added `python3 -m capture scrub`, which rewrites a CAP-01 sessions document so that it holds no real addresses, user names, passwords, tokens, cookies, or email addresses, and writes a `scrub` record into it. Credentials get synthetic values of the same length and character classes, addresses go into 192.0.2.0/24 and the next documentation ranges (IPv4) and 2001:db8::/32 (IPv6), emails become `userN@example.test`, and one value gets one replacement across the capture. The rules cover HTTP Basic, Bearer and Digest, cookies, token headers, query, form, JSON and XML parameters, JWTs and common API key formats, URL credentials, SMTP and IMAP SASL (PLAIN, LOGIN, CRAM-MD5, XOAUTH2), IMAP LOGIN, POP3 USER and APOP, and FTP USER, PASS and the PORT and 227 addresses. `--hostnames`, `--hostname`, `--redact`, `--redact-file` and `--drop-port` cover what the rules cannot know. The scenario generator now takes `source: capture`, `scrubbed: true`, and the consent note only from an intact scrub record, so `scenario --consent` and `--scrubbed` are gone. The contract's provenance object has no field for the capture digest, the rule versions, or the date, so the manifest `notes` carry them in one sentence and the sessions document holds the full record. A seeded capture with 44 known secrets leaves none in the sessions JSON, in any payload, or in the generated module, searched raw, percent decoded and Base64 decoded, and the module validates. The 608 sessions of the module fixtures scrub and generate valid scenarios. The payload byte count changed by -1.0 percent on the seeded capture and by 0 to 80 bytes on the fixtures. We described the command, the rules, the replacements, and the limits in [Capture](Capture). The evidence is `docs/handoff/CAP-03.md` and `capture/tests/test_scrub.py`.

### Shared page notes

- [Testing](Testing): `make test-cap` now also runs `capture/tests/test_scrub.py`, which scrubs the six module fixture captures (about 11 seconds) and needs no root or network.
- [Implementation Plan](Implementation-Plan): CAP-03 is done. Binary protocols are not parsed (DNS wire names, TLS handshakes), so the scrubber reports the bytes it only swept and offers `--drop-port`. A capture of real users still needs a person to read the output before it is published.
- Contracts: the provenance object of the module manifest has only `source`, `consent`, `scrubbed`, and `notes`. If the owner wants the capture digest, the scrub rules with versions, and the date as fields, that is a contract change for a CON package. Until then they live in `notes` and in the `scrub` record of the sessions document.
- [Coding Standards](Coding-Standards): the CAP-02 options `scenario --consent` and `--scrubbed` changed meaning (they now exit with an error), which only matters to a script that used them.

## [2026-11-10] ingest | MOD-20 STARTTLS scenarios for smtp and imap

We added the scenario `starttls_submission` to the smtp module and `starttls_mailbox` to the imap module, both on the `tls_upgrade` action of ENG-20. The smtp client uses `firefox-139` on TLS 1.3 against `server-tls13`, and the imap client uses `safari-18.5` on TLS 1.2 against `server-tls12`. `smtp.ehlo_reply` gained the parameter `starttls`. Both modules have a TLS-aware test harness (`tests/common/mod.rs` and `tests/common/tls.rs`), STARTTLS tests, golden transcripts, and a fixture that `capture.sh` records with the exported keys. The client peer writes an NSS key log, `capture.sh` injects it with `editcap --inject-secrets`, the labels name the profile and its JA4, and the encryption check of the realism runner decrypts all 8 STARTTLS sessions of each fixture and matches every JA4. The fixtures use the ports 5587 (smtp) and 1143 (imap) for the STARTTLS sessions, because the labels tell sessions apart by port and the ports 587 and 143 carry the plain sessions.

nDPI 4.2.0 labels the smtp STARTTLS sessions `SMTP` (it settles at the greeting and keeps the label through the handshake) and the imap STARTTLS sessions `IMAPS`. The labels accept `SMTP` and `SMTPS` for the first and `IMAPS` for the second. Zeek 9.0.1 cannot decrypt TLS, so each module has `fixtures/decrypted_check.py`. It decrypts the capture with tshark, checks the dialogue inside TLS, builds a decrypted view of plain sessions, scores the view with nDPI (`SMTP` and `IMAP`, ratio 1.0), and reads the view with Zeek when `--zeek` is given. For smtp that is the check of `zeek_check.py`, for imap a conservative check of `conn.log` and `weird.log`, because Zeek has no IMAP analyzer. Zeek was not installed in the sandbox that wrote the package, so the Zeek part of the view check is proven by the CI run of the `realism` workflow, where it passed: for smtp Zeek 9.0.1 logged 8 messages and 16 files from the view, and for imap it logged the 8 connections with no service and no `imap.log`. The same package fixed the direction of the `follow,tls` stream in the check, which now reads it from the header of each stream and no longer assumes that node 0 is the server.

### Shared page notes

- Workflow `.github/workflows/mod-smtp.yml`, in the job `module`, after the step "Check smtp.log, files.log, and weird.log of the committed fixture" (the step names the committed fixture, which now holds 56 sessions, 64 messages in the plain ones, so the counts stay right):

  ```yaml
      - name: Decrypt the STARTTLS sessions of the committed fixture and read the decrypted view with Zeek
        run: python modules/smtp/fixtures/decrypted_check.py modules/smtp/fixtures/smtp.pcapng --sessions 8 --zeek /opt/zeek/bin/zeek
  ```

- Workflow `.github/workflows/mod-imap.yml`, in the job `module`, after the step "Score the committed fixture":

  ```yaml
      - name: Test the decrypted check
        run: PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s modules/imap/fixtures
      - name: Decrypt the STARTTLS sessions of the committed fixture and read the decrypted view with Zeek
        run: python modules/imap/fixtures/decrypted_check.py modules/imap/fixtures/imap.pcapng --sessions 8 --zeek /opt/zeek/bin/zeek
  ```

  The jobs already install tshark 4.2.2 and Zeek through `realism/ci/install-tools.sh`, and `editcap` comes with `tshark`. The `realism` workflow needs no change, because `realism/ci/module-realism.sh` runs `capture.sh`, which now runs `decrypted_check.py` with Zeek when Zeek is installed.
- `mk/mod-smtp.mk`, target `test-mod-smtp`: after the `zeek_check.py` block add

  ```make
  	@zeek="$${FPS_ZEEK:-$$(command -v zeek || true)}"; \
  	if [ -z "$$zeek" ] && [ -x /opt/zeek/bin/zeek ]; then zeek=/opt/zeek/bin/zeek; fi; \
  	if command -v tshark >/dev/null 2>&1 && command -v ndpiReader >/dev/null 2>&1; then \
  	  $(PYTHON) modules/smtp/fixtures/decrypted_check.py modules/smtp/fixtures/smtp.pcapng --sessions 8 $${zeek:+--zeek "$$zeek"}; \
  	else \
  	  echo "test-mod-smtp skipped the decrypted check because tshark or ndpiReader is not installed"; \
  	fi
  ```

  The same lines go into `mk/mod-imap.mk` with `imap` for `smtp`, together with the line `PYTHONDONTWRITEBYTECODE=1 $(PYTHON) -m unittest discover -s modules/imap/fixtures` after `$(CARGO) test -p fps-module-imap`. The comment above `test-mod-imap` says that the module has no Zeek check, which stays true for the plain sessions. Both modules run the same check inside `cargo test` already (`tests/fixture.rs`), which skips itself when a tool is missing, so these lines are optional for coverage and needed only for the Zeek part.
- Agent (AGT-13 and AGT-14): the registry must dispatch `smtp`, `imap`, and `content` calls, and its TLS profile builder must offer `firefox-139`, `safari-18.5`, `server-tls13`, and `server-tls12` for `tls_upgrade`. The browser profiles offer the ALPN ids `h2` and `http/1.1`, which a mail client never sends, and the server profiles select none. The agent therefore needs a non-browser mail client profile without ALPN (for the plan to show the ClientHello of a mail client) and the server profiles without ALPN. We did not define such a profile here, because the TLS module owns the registry, and we used the browser profiles as the brief allows. The profiles of the two `tests/common/tls.rs` files are copies of the registry of the `http1` tests and go away when the agent offers a builder that the tests can call.
- [Realism](Realism) and RLM: the labels file already supports `tls_profile` and the `tls` section, so the fixtures needed no change of the runner. The check that Zeek or nDPI sees the messages inside TLS has no home in the runner. Both `decrypted_check.py` scripts are copies of one another except for the protocol. A shared RLM check, for example `python3 -m realism decrypted --pcap ... --view-port ... --protocol smtp|imap`, would replace the two copies and the one of MOD-04.
- [Testing](Testing): `tests/fixture.rs` of both modules honors `FPS_REQUIRE_CAPTURE_TOOLS=1`, as the tests of the TLS module do, and skips itself when `python3`, `tshark`, or `ndpiReader` is missing.
- [Modules](Modules): the rows and the sections of `smtp` and `imap` were updated in this package, which is the workstream component page.

## [2026-11-10] plan | Batch 23 merged

The coordinator merged CAP-03 in PR #365, UI-04 in PR #368, ENG-24 in PR #366, AGT-12 in PR #369, MOD-20 in PR #370, MOD-21 in PR #367, RLM-07 in PR #363, and CON-19 in PR #364. Several CI jobs hung for one to two hours in the step that installs nDPI, tshark, and Zeek (an apt mirror problem), so the coordinator merged where the jobs that test each change had passed and only unrelated module installs were pending, and said so in each review. MOD-06 (PR #371) stays open: the realism job installs nDPI 4.2.0, which has no HTTP/2 protocol, so RLM-12 brings a current nDPI first.

With AGT-12 a capture starts, stops, and downloads through the REST API against the real agent over mutual TLS, and AGT-14's TLS key block lands in the file when export_tls_keys is set. We applied the shared page notes to [Controller](../Controller.md) and [Home](../Home.md), and the mod-smtp and mod-imap workflows run the decrypted STARTTLS checks of MOD-20. The catalog gains RLM-12 (current nDPI, install timeout, shared decrypted view), TRN-15 (TLS plaintext backpressure, mail and h2 profiles), ENG-25 (int_bytes and now), CTL-38 (distributions in the compiler, scenario counts in the report), and CON-20 (stream events, metric source label, provenance fields, which needs owner approval). AGT-16 now also switches the agent to per session connectors and offers the TRN-15 profiles.

### Shared page notes

None.

## [2026-11-10] ingest | CAP-04 Profile extractor

We added `python3 -m capture profile`, which reads a capture or a sessions document (scrubbed or not, with or without payloads) and writes the `profile` object of a test configuration: the application mix with a weight per application on a sessions or a bytes basis, an arrival model for the whole run, and an arrival model and request and response size models for each mix entry. Applications come from the server port through a table of the module ports and `--app` rules, and sessions that no rule names stay out of the mix and are listed. Each model is the best of constant, exponential, uniform, lognormal, and Pareto by Kolmogorov Smirnov distance, written with the parameter names of the contract, and the report keeps the distance of every candidate. The command builds on the CAP-01 reader and checks the CAP-03 scrub record with the function that `scenario` uses, so a profile says whether its input was scrubbed and how many sessions the scrub dropped. On the committed fixtures the http1 capture gives 60 and 40 percent by sessions and 47.7126 and 52.2874 percent by bytes for plain and TLS HTTP, and generated runs with a configured 50, 30, and 20 percent mix come back exactly within the 2 point limit. We described the command, the output, the fit, and the limits in [Capture](Capture). The evidence is `docs/handoff/CAP-04.md` and `capture/tests/test_profile.py`.

### Shared page notes

- [Testing](Testing): `make test-cap` now also runs `capture/tests/test_profile.py` (28 tests, about 5 seconds), which needs no root or network.
- [Implementation Plan](Implementation-Plan): CAP-04 is done. The profile names applications by port, not by protocol, so a capture with several scenarios of one protocol on one port gives one mix entry that a person renames or splits. A TCP size unit is a whole direction of a session, because the compiler does not split streams into messages, which differs from the HTTP message unit of the realism content check.
- [Realism](Realism): the arrival and size objects that `profile` writes follow the contract names that the temporal check reads (`mean_ms`, `scale_ms`, lognormal `unit`). The first run of a profile through `realism score` has not happened, because the namespace harness cannot run in the authoring sandbox.

## [2026-11-10] ingest | MOD-11 ssh module

We added the `ssh` module under `modules/ssh`. Its crate `fps-module-ssh` implements a real SSH 2.0 transport as a native extension (decision D10): the identification lines, `SSH_MSG_KEXINIT`, a `curve25519-sha256` key exchange, an `ssh-ed25519` host key that the client verifies, the key derivation of RFC 4253, and `chacha20-poly1305@openssh.com` packets. There are four scenarios, `interactive_shell`, `remote_command`, `scp_upload`, and `scp_download`, and `commands`, `typed`, and `file_bytes` set the length of a session. `fixtures/capture.sh` recorded `fixtures/ssh.pcapng` in the QA-01 harness: 16 sessions with 16 different 5-tuples (one source port per session, the MOD-21 fix), nDPI 4.2.0 labels all 16 `SSH`, and tshark 4.2.2 reports no parser error. The tests run every scenario between two in-memory peers, flip a bit to prove that a damaged packet fails the session, and compare the bytes at seed 42 with golden files.

The library finding: the RustCrypto crates (`ssh-key`, `ssh-encoding`, `x25519-dalek`, `chacha20`, `poly1305`, `sha2`) are licensed Apache-2.0 or MIT, which GPL-3.0 accepts. A full SSH library such as `russh` runs its own async session loop and cannot be driven one packet at a time by the interpreter, so the module writes the packet layer and the key exchange on those primitives. The scenario language has no action that gives received bytes to a function, so each receive is an `expect` with the count `ssh.size(last)`, a second `expect`, and a `set` that calls `ssh.recv(last, ...)`. Zeek was not installed in the sandbox, so `zeek_check.py` is tested against synthetic logs and proven by the CI run.

### Shared page notes

- `mk/mod-ssh.mk` (new file, a coordinator file):

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD ssh module under modules/ssh/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # Scratch files go under the Cargo target directory, which Git ignores.
  MOD_SSH_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-ssh

  # validate.py treats each directory under --modules as a module, so the target
  # validates the module through a parent directory that holds only a link. The
  # module requires no other module.
  LINT_TARGETS += lint-mod-ssh
  lint-mod-ssh:
  	mkdir -p $(MOD_SSH_OUT)/modules
  	ln -sfn $(CURDIR)/modules/ssh $(MOD_SSH_OUT)/modules/ssh
  	$(PYTHON) tools/contracts/validate.py --modules $(MOD_SSH_OUT)/modules --tests --no-openapi

  # The interpreter, catalog, and golden transcript tests, the tests of the Zeek
  # check, then the realism score of the committed fixture, which needs
  # ndpiReader and tshark, and the Zeek check, which needs Zeek. The count is the
  # number of sessions that capture.sh records with its default of 4 sessions per
  # scenario.
  TEST_TARGETS += test-mod-ssh
  test-mod-ssh:
  	$(CARGO) test -p fps-module-ssh
  	PYTHONDONTWRITEBYTECODE=1 $(PYTHON) -m unittest discover -s modules/ssh/fixtures
  	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
  	  mkdir -p $(MOD_SSH_OUT); \
  	  echo "$(PYTHON) -m realism score --pcap modules/ssh/fixtures/ssh.pcapng --labels modules/ssh/fixtures/expected.yaml --parsers tshark"; \
  	  $(PYTHON) -m realism score --pcap modules/ssh/fixtures/ssh.pcapng \
  	    --labels modules/ssh/fixtures/expected.yaml --parsers tshark \
  	    --output $(MOD_SSH_OUT)/fixture.report.json; \
  	else \
  	  echo "test-mod-ssh skipped the fixture score because ndpiReader or tshark is not installed"; \
  	fi
  	@zeek="$${FPS_ZEEK:-$$(command -v zeek || true)}"; \
  	if [ -z "$$zeek" ] && [ -x /opt/zeek/bin/zeek ]; then zeek=/opt/zeek/bin/zeek; fi; \
  	if [ -n "$$zeek" ]; then \
  	  echo "modules/ssh/fixtures/zeek_check.py modules/ssh/fixtures/ssh.pcapng --sessions 16"; \
  	  $(PYTHON) modules/ssh/fixtures/zeek_check.py modules/ssh/fixtures/ssh.pcapng \
  	    --zeek "$$zeek" --sessions 16; \
  	else \
  	  echo "test-mod-ssh skipped the Zeek check because zeek is not installed"; \
  	fi

  # Records a fresh capture in the QA-01 harness, scores it, and runs the
  # session count check and the Zeek check. It needs root, so make test leaves it
  # out, and it never overwrites the committed fixture.
  E2E_TARGETS += e2e-mod-ssh
  e2e-mod-ssh:
  	modules/ssh/fixtures/capture.sh $(MOD_SSH_OUT)/capture

  .PHONY: lint-mod-ssh test-mod-ssh e2e-mod-ssh
  ```

  The recipe lines start with a tab. If the Makefile includes `mk/*.mk` by a wildcard, no other change is needed. If it lists them, add `mk/mod-ssh.mk`.
- `.github/workflows/mod-ssh.yml` (new file, a coordinator file):

  ```yaml
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # Workflow of the ssh module under modules/ssh/. The rust job of ci.yml runs
  # its Rust tests. The module job validates the manifest and scenarios and
  # scores the committed fixture with nDPI, tshark, and Zeek, so nDPI must
  # classify at least 99% of its sessions as SSH, no parser reports an error, and
  # ssh.log holds one row for every session with the negotiated algorithms.
  # The realism workflow records a fresh capture of the module in the QA-01
  # namespace harness and checks it the same way. The job runs on a GitHub hosted
  # runner, never on a self hosted one.
  name: mod-ssh

  on:
    push:
      branches: [main]
      paths:
        - modules/ssh/**
        - realism/**
        - capture/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-ssh.mk
        - .github/workflows/mod-ssh.yml
    pull_request:
      paths:
        - modules/ssh/**
        - realism/**
        - capture/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-ssh.mk
        - .github/workflows/mod-ssh.yml

  permissions:
    contents: read

  env:
    GOWORK: "off"

  jobs:
    module:
      runs-on: ubuntu-24.04
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: "3.12"
        - name: Install nDPI, tshark, and Zeek, which the checks call out of process
          run: realism/ci/install-tools.sh
        - run: python -m pip install -r tools/contracts/requirements.txt
        - run: make lint-mod-ssh PYTHON=python
        - name: Unit tests of the Zeek check
          run: PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s modules/ssh/fixtures
        - name: Score the committed fixture
          run: |
            python -m realism score --pcap modules/ssh/fixtures/ssh.pcapng \
              --labels modules/ssh/fixtures/expected.yaml --parsers tshark,zeek --output report.json
            python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
        - name: Check ssh.log of the committed fixture
          run: |
            python modules/ssh/fixtures/zeek_check.py modules/ssh/fixtures/ssh.pcapng --sessions 16
  ```

- Modules page rows: this package added the `ssh` row to the table and the section "The ssh module" to `docs/wiki/Modules.md` (the workstream component page), so the page needs no further edit.
- `Cargo.lock`: this package adds `ssh-key`, `ssh-encoding`, `x25519-dalek`, `chacha20`, `poly1305`, `signature`, and their dependencies. The lock file is part of the PR. `cargo deny` was not run here, so the CI job that runs it is the proof that the licenses pass.
- The realism job: `realism/ci/module-realism.sh` runs `capture.sh` of every touched module, and `capture.sh` of `ssh` needs only the tools that the other modules need.
- Agent (AGT-13 and AGT-14): the registry must dispatch `ssh` calls and build one `Ssh` per flow side, because the value holds the keys and the packet counters of one session. `fixture_peer` shows the pattern.

## [2026-11-10] ingest | UI-05 Reports and run comparison

The UI has a report view at `/runs/{id}/report` and a comparison view at `/compare?a=&b=`. The report shows the verdict, the run facts, a table of the criteria with observed value, result, and reason, a table of the realism results, and the totals. The comparison puts two runs side by side with the facts, the totals and their change from A to B, the criteria, and the realism results, marks every row as Same, Now fails, Now passes, Differs, or only in one run, and counts the results that got worse. Both views read only `GET /runs/{id}/report`, and the comparison selects read `GET /runs`. The Runs page and the live run view link to the report. The mock server serves `getRunReport` with a verdict that it computes from the configuration criteria, and `mock/runs.test.ts` validates the reports against the OpenAPI document. Component tests cover a passing run, a failing run, and a comparison, with literal numbers. We described the views, the model, the mock, and the tests in [Web UI](Web-UI).

No dependency was added. The initial JavaScript grew from 119.6 kB to 123.0 kB gzip against 250 kB.

### Shared page notes

- Testing: the UI level gains `ui/src/pages/Reports.test.tsx`, `ui/src/reports/compare.test.ts`, `ui/src/runs/format.test.ts`, and report cases in `ui/mock/runs.test.ts`. All run inside the existing `make test-ui`, so no target changes. No Playwright test covers the report views, because the sandbox has no browser. UI-07 can cover them through the labels in `Reports.test.tsx`.
- Contracts: no change. Observations for the owner. `CriterionResult` has no `where`, so a report cannot tell two criteria that differ only in their label filter apart, and the UI pairs them in order of appearance. `RunReport.realism` is always empty in the controller today (`controller/internal/report/report.go`, `Report.API`), so the UI shows a sentence in place of the realism table for real runs until a package fills it. `RunReport` has no per application or per scenario breakdown, so the comparison covers run totals only. `GET /runs/{id}/report` answers any run, including one that is still active, and its verdict is absent until the run ends, which the UI treats as No verdict.
- Decisions: none.
- Implementation Plan: UI-05 is done once merged. UI-07 can use the headings and table names of the report and comparison views.

## [2026-11-10] ingest | AGT-16 Multi flow scenarios and digested extension bytes in the agent

The agent runs scenarios with several flows. `assemble.rs` no longer refuses them, and `assemble::check_flows` refuses at prepare a scenario with several flows of which any is UDP and a scenario whose entry flow is `spawned`. `modules.rs` compiles every scenario with `Scenario::parse_instance`, so `spawned` flows and `spawn` load, and registers `fps-module-http2` as a stateful value (`Http2::default()`, cloned per session). The digest pass of `modules.rs` now reads `extension.wasm` once and keeps the bytes, and `ExtensionSet::load_module_bytes` compiles those bytes, so a file that changes after the digest check is never read. `tls::build` registers every client profile with `TlsProfiles::with_client_factory` (one connector per session, after one connector built at prepare to validate the profile), the server profiles issue tickets again, and `assemble` sets `FlowRef::port` to the port of the client pool (client workers) or the server pool (server workers), so the `tls.*` series carry the port names of the plan. The agent also offers a client profile `mail-client` (`firefox-139` without ALPN) and the server profiles `server-tls13-h2` and `server-tls13-noalpn`, built in `tls.rs` from what `modules/tls` has on main. The evidence is `docs/handoff/AGT-16.md`: `tests/first_party.rs` runs the ftp scenario `mixed_session` (a control flow and three spawned data flows) through `run`, `tests/extensions.rs` swaps `extension.wasm` between the digest and the compile through the hook of `modules::load_with` and the plan loads with the digested extension, `tests/tls.rs` checks the port labels, the per session connectors against a ticket issuing server, and the new profiles, and `controller_e2e.sh` gained an ftp run through the real controller and agent (its first run is the CI job `controller-e2e`). We updated [Agent](../Agent.md).

### Shared page notes

- TRN-15 (`modules/tls/`, runs in parallel, not edited here). When it has merged, switch `tls::mail_client_profile` and `tls::SERVER_SPECS` in `engine/fps-agent/src/tls.rs` to the registry of the TLS module under the names that TRN-15 chose. The agent uses `mail-client`, `server-tls13-h2`, and `server-tls13-noalpn`, so a TRN-15 that names its mail client profile differently needs one rename (`MAIL_CLIENT`) and the scenarios that use it. The agent builds the three profiles itself until then: `mail-client` is `firefox-139` with `alpn` cleared, `server-tls13-h2` selects `h2` and then `http/1.1`, and `server-tls13-noalpn` selects none. The agent does not claim a JA4 for `mail-client`.
- MOD-06 (`modules/http2/manifest.yaml`). The registry holds `http2`, but the manifest is not on main yet, so the unit tests of `modules.rs` skip `http2` while `modules/http2/manifest.yaml` is missing (`registered_with_manifest`, which asserts that only `http2` may lack a manifest). After MOD-06 merges, those tests cover `http2` with no change, and the exception in the helper can go. If the manifest catalog differs from `fps_module_http2::FUNCTIONS`, `for_modules` leaves the module without native functions and notes it, which the unit test `first_party_manifests_get_their_native_functions` then reports.
- [Testing](../Testing.md): the `test-agt` row can list `tests/first_party.rs` (ftp instance), `tests/extensions.rs` (swapped extension), and `tests/tls.rs` (port labels, mail client, h2 and no-ALPN servers). The controller e2e row can list the ftp run.
- [Modules](../Modules.md): the ftp section can say that the agent runs the ftp scenarios as instances since AGT-16 (the tests of this package run `mixed_session`), and the http2 row can say that the agent registers the native functions.
- `engine/fps-agent/Cargo.toml` gained `fps-module-http2`, so `Cargo.lock` gained one entry in the dependency list of `fps-agent`.
- Follow up for `fps-flow` or the agent: `load_module` reads `manifest.yaml` twice before the digest pass (`Manifest::load`, then `manifest_version`), so the manifest has the same check-then-use gap that `extension.wasm` had. A `Manifest` reader over bytes, fed from the bytes that the digest pass keeps, closes it. It is outside the acceptance of AGT-16.
- Follow up for a runtime package: a scenario with several flows and a UDP flow (SIP with RTP) stays refused. `assemble::check_flows` is the place to lift the check once `InstanceEnv` opens datagram sockets.
- Controller: `controller_e2e.sh` installs `ftp` beside `content`, and the controller accepted the plan in no local run, because the sandbox cannot build the Go controller. If the controller rejects a multi flow scenario, the failure shows in the CI log of `controller-e2e`.

## [2026-11-10] ingest | MOD-18 mqtt module

We added the `mqtt` module under `modules/mqtt`. Its crate `fps-module-mqtt` implements 23 template functions for MQTT 3.1.1 and MQTT 5.0 as a native extension (decision D10): the variable byte integer, `CONNECT` and `CONNACK`, `PUBLISH` with the QoS 0, 1, and 2 flows (`PUBACK`, `PUBREC`, `PUBREL`, `PUBCOMP`), `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `PINGREQ`, `PINGRESP`, `DISCONNECT`, the properties of version 5, and a packet reader that checks every packet against the standard. There are five scenarios, `publish_qos0`, `publish_qos1`, `publish_qos2`, `subscribe`, and `keepalive`, and `version` selects 3.1.1 (4) or 5.0 (5). `fixtures/capture.sh` recorded `fixtures/mqtt.pcapng` in the QA-01 harness: 40 sessions with 40 different 5-tuples (one source port per session, the MOD-21 fix), half in each version. nDPI 4.2.0 labels 40 of 40 `MQTT`, and tshark 4.2.2 reports no parser error. The tests run every scenario in both versions between two in-memory peers, flip a bit to prove that a damaged packet fails the session, and compare the bytes at seed 42 with golden files.

The library finding: the Rust MQTT libraries (`rumqttc`, `paho-mqtt`) run a client or a broker on a network loop of their own, and the interpreter needs a writer and a reader that handle one packet when it asks, so the module writes the packets itself and adds no dependency. A packet has a variable length, so a flow reads it with one `expect` of one byte, six `expect` actions of `mqtt.feed(last)` bytes, and a `set` that calls `mqtt.recv`. A read of size 0 is a no-op at runtime, which lets the six reads serve a packet of any length up to four length bytes. The keep alive timing uses absolute time pacing as `sip_rtp.pace` does (MOD-14): `mqtt.pace` moves the due time on by one interval per call, a paused time test runs 200 pings at 30 seconds with exact spacing, and the pings of the capture are 2.000 seconds apart. nDPI 4.14, the version of CI, was not available in the sandbox, so the CI run of the `mod-mqtt` workflow is the proof for that version.

### Shared page notes

- `mk/mod-mqtt.mk` (new file, a coordinator file):

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD mqtt module under modules/mqtt/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # Scratch files go under the Cargo target directory, which Git ignores.
  MOD_MQTT_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-mqtt

  # validate.py treats each directory under --modules as a module, so the target
  # validates the module through a parent directory that holds only a link.
  LINT_TARGETS += lint-mod-mqtt
  lint-mod-mqtt:
  	mkdir -p $(MOD_MQTT_OUT)/modules
  	ln -sfn $(CURDIR)/modules/mqtt $(MOD_MQTT_OUT)/modules/mqtt
  	$(PYTHON) tools/contracts/validate.py --modules $(MOD_MQTT_OUT)/modules --tests --no-openapi

  # The interpreter, catalog, and golden transcript tests, then the realism score
  # of the committed fixture, which needs ndpiReader and tshark.
  TEST_TARGETS += test-mod-mqtt
  test-mod-mqtt:
  	$(CARGO) test -p fps-module-mqtt
  	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
  	  mkdir -p $(MOD_MQTT_OUT); \
  	  echo "$(PYTHON) -m realism score --pcap modules/mqtt/fixtures/mqtt.pcapng --labels modules/mqtt/fixtures/expected.yaml --parsers tshark"; \
  	  $(PYTHON) -m realism score --pcap modules/mqtt/fixtures/mqtt.pcapng \
  	    --labels modules/mqtt/fixtures/expected.yaml --parsers tshark \
  	    --output $(MOD_MQTT_OUT)/fixture.report.json; \
  	else \
  	  echo "test-mod-mqtt skipped the fixture score because ndpiReader or tshark is not installed"; \
  	fi

  # Records a fresh capture in the QA-01 harness and scores it. It needs root,
  # so make test leaves it out, and it never overwrites the committed fixture.
  E2E_TARGETS += e2e-mod-mqtt
  e2e-mod-mqtt:
  	modules/mqtt/fixtures/capture.sh $(MOD_MQTT_OUT)/capture

  .PHONY: lint-mod-mqtt test-mod-mqtt e2e-mod-mqtt
  ```

  The recipe lines start with a tab. If the Makefile includes `mk/*.mk` by a wildcard, no other change is needed. If it lists them, add `mk/mod-mqtt.mk`.
- `.github/workflows/mod-mqtt.yml` (new file, a coordinator file):

  ```yaml
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # Workflow of the mqtt module under modules/mqtt/. The rust job of ci.yml runs
  # its Rust tests. The module job validates the manifest and scenarios and
  # scores the committed fixture with nDPI and tshark, so nDPI must classify at
  # least 99% of its sessions as MQTT and tshark must report no parser error
  # (MOD-18 acceptance). The realism workflow records a fresh capture of the
  # module in the QA-01 namespace harness and checks it the same way. The job
  # runs on a GitHub hosted runner, never on a self hosted one.
  name: mod-mqtt

  on:
    push:
      branches: [main]
      paths:
        - modules/mqtt/**
        - engine/fps-flow/**
        - Cargo.lock
        - realism/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-mqtt.mk
        - .github/workflows/mod-mqtt.yml
    pull_request:
      paths:
        - modules/mqtt/**
        - engine/fps-flow/**
        - Cargo.lock
        - realism/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-mqtt.mk
        - .github/workflows/mod-mqtt.yml

  permissions:
    contents: read

  env:
    GOWORK: "off"

  jobs:
    module:
      runs-on: ubuntu-24.04
      timeout-minutes: 25
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: "3.12"
        - name: Install nDPI and tshark, which the checks call out of process
          run: realism/ci/install-tools.sh
        - run: python -m pip install -r tools/contracts/requirements.txt
        - run: make lint-mod-mqtt PYTHON=python
        - name: Score the committed fixture
          run: |
            python -m realism score --pcap modules/mqtt/fixtures/mqtt.pcapng \
              --labels modules/mqtt/fixtures/expected.yaml --parsers tshark --output report.json
            python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
  ```

- Modules page rows: this package added the `mqtt` row to the table and the section "The mqtt module" to `docs/wiki/Modules.md` (the workstream component page), so the page needs no further edit.
- `Cargo.lock`: this package adds 15 lines for the new crate `fps-module-mqtt`, which has no dependency that the lock file did not already hold. The lock file is part of the PR.
- The realism job: `realism/ci/module-realism.sh` runs `capture.sh` of every touched module, and `capture.sh` of `mqtt` needs only the tools that the other modules need.
- Agent (AGT follow-up): the registry must dispatch `mqtt` calls. `Mqtt` is `Clone`, and a clone of a fresh value starts a new session, so the plain form fits. The exact entry for the `REGISTRATIONS` list of `engine/fps-agent/src/modules.rs`, and the `fps-module-mqtt` dependency in `engine/fps-agent/Cargo.toml`, are:

  ```rust
  Registration {
      name: fps_module_mqtt::MODULE_NAME,
      catalog: || catalog_of!(fps_module_mqtt),
      build: |ctx| {
          if ctx.given.is_some() {
              return Err(BuildError::Settings(
                  "the plan gives settings, but its native functions take none".to_owned(),
              ));
          }
          Ok(Box::new(fps_module_mqtt::Mqtt::default()))
      },
  },
  ```

## [2026-11-10] ingest | CON-20 Stream events, metric source label, and provenance fields

We documented the events of `GET /v1/runs/{id}/metrics:stream` in the REST contract (the first `retry` field, the tick ids, the `end` event with its `MetricStreamEnd` data, no replay, and the 501 of a controller without a stream), added the label `source` to the three mix metrics of the metric catalog, and added the optional provenance fields `capture_sha256`, `scrub_rules`, and `scrubbed_at` to the module manifest schema. The owner approved the change on 2026-11-10, and every part is additive. OpenAPI moves to 0.8.0, the catalog to 0.4.0, and the manifest schema to v0.4. We updated [Contracts](../Contracts.md) and the entry `contracts/changes/CON-20.md`.

### Shared page notes

- [Controller](../Controller.md): the stream section can cite the contract text now. The controller sends the first `retry` field, `id` equal to the tick number, and the `end` event, as the operation describes, and it ignores `Last-Event-ID`.
- Coordinator, outside the catalog paths of CON-20: refresh `controller/internal/metrics/catalog.yaml` (byte copy), set `APIVersion` to 0.8.0 in `controller/internal/api/capabilities.go`, regenerate `api.gen.go`, update the mirror `engine/fps-stats/src/catalog.rs` (labels of `mix.*`, `LABEL_NAMES`, `LABEL_VALUES`), change `test_catalog_is_0_3_0_with_property_both` in `tools/contracts/test_contracts.py` to 0.4.0, and regenerate `sdk/python/fixingpoint/_generated.py` and `ui/src/api/schema.d.ts`.
- Follow up: RLM can report `mix.share_pct` and `mix.abs_error_pp` with `source=classifier` in the `metrics` list of `mix_accuracy`, and CAP can write the three provenance fields instead of the sentence in `notes`.

## [2026-11-10] ingest | ENG-25 int_bytes and now in the engine

`fps-flow` compiles, checks, and renders the two core functions of scenario contract v0.6 (CON-19). `int_bytes(value, width, endianness='big')` writes an unsigned integer as exactly `width` bytes in network or little endian order. A literal argument that breaks a rule fails the load, and a computed one fails the session with `template_error`. The engine never truncates, wraps, or encodes a negative value, and a width of 8 takes 0 to 2^63 - 1. `now(format)` renders `'http_date'` (29 bytes, UTC), `'epoch_s'`, or `'epoch_ms'`, a literal format fixes the result type, and the compiler never folds it. `int_bytes` folds when its arguments are known and valid. The clock is a seam next to the random source: `fps_flow::Clock` with `SystemClock` (the default) and `PinnedClock` (one instant, optional fixed step per call), carried by `RenderCtx` and set with `Session::set_clock` and `ScenarioInstance::set_clock`. `SessionCtx` and `InstanceConfig` did not change, so `fps-runtime`, `fps-agent`, and `fps-backend-kernel` compile as before and run on the wall clock. Fourteen parity fixtures in `engine/fps-flow/tests/fixtures/` (two accepted, twelve rejected) give the same verdicts in Rust and in `tools/contracts/validate.py`. The package also pins the rule for variables across `after` with instance tests: a later flow and a flow behind a chain read what an earlier flow bound, and a client instance and a server instance each see only their own bindings. We updated [Engine](../Engine.md#the-functions-int_bytes-and-now).

### Shared page notes

- [Testing](../Testing.md): the `test-eng` row can add `fps-flow/src/template/tests_core.rs`, `fps-interp/tests/core_functions.rs`, and the `tests/instances.rs` tests of variables across `after`, and the fixture count of `fps-flow` is now 61 scenarios.
- CTL-38: `controller/internal/registry/scenario.go` `coreResult` can type `int_bytes` as bytes and `now` by its literal format (`http_date` text, `epoch_s` and `epoch_ms` int, any otherwise), the same rule as `check.rs` and `validate.py`.
- Agent and runtime: a harness or replay that needs equal bytes of `now` has no way to pin the clock yet, because `SessionCtx` and `InstanceConfig` gained no field. A later ENG or AGT package can pass a `PinnedClock` through `fps-runtime` (`InstanceEnv` and the worker session builder call `Session::set_clock` or `ScenarioInstance::set_clock`) when a golden needs it. The CAP-02 replay job compares byte counts, which hold without a pinned clock.
- [Capture](../Capture.md) and [Realism](../Realism.md): the passages that say there is no clock function and that combined scenarios use `spawn` can be reworded now that the engine accepts `now` and `int_bytes` and the `after` rule is tested.
- The `http_date` format fails the session when the clock reads a year outside 1 to 9999 (reason `template_error`). The contract only promises the 29 byte length from 2001 to 2286 and does not name this case, so a later contract change may state it.

## [2026-11-10] ingest | TRN-15 TLS plaintext backpressure and mail and h2 profiles

`TlsSession` no longer fails with "received plaintext buffer full". Rustls keeps at most 16 KiB of received plaintext and makes `read_tls` return an `ErrorKind::Other` error while it holds more, which a 16.5 KiB ciphertext chunk with a full record and small records behind it triggers (MOD-06, HTTP/2 frames). `poll_fill` now keeps the ciphertext that rustls refused in the session, returns to the reader so it drains the plaintext, and feeds the rest before it reads the transport again. Three new burst tests failed with the exact error before the change and pass after it, and `one_mebibyte_in_one_burst_both_ways` moves 1 MiB each way on TLS 1.3 and 1.2. `fps_module_tls::mail` adds the client profile `mail-client` (the Firefox 139 lists without ALPN) and the server profiles `server-tls13-h2` (`h2`, then `http/1.1`) and `server-tls13-noalpn`, both TLS 1.3 only and ticketless like `server-tls13` of the agent. The tests handshake six pairings and check the ALPN of both reports, and parse the ClientHello of `mail-client` to show that it has no ALPN extension. We described both changes in [Transport](Transport#mail-and-h2-profiles). The evidence is `docs/handoff/TRN-15.md` and `modules/tls/tests/burst.rs`.

### Shared page notes

- [Modules](Modules) and the READMEs of `smtp` and `imap`: the two gaps that the MOD-20 text names (a mail client profile and a mail server profile without ALPN) are closed on the TLS side. The scenarios still name `firefox-139` and `safari-18.5` for the client and `server-tls13` and `server-tls12` for the server, so they change only when AGT-16 registers `mail-client` and a server profile for mail in the agent. `server-tls13-noalpn` is the server for a mail plan.
- [Agent](Agent#tls-profiles): AGT-16 offers `mail-client`, `server-tls13-h2`, and `server-tls13-noalpn` through `fps_module_tls::mail` (`mail_client()`, `server_profile(name)`). The issue named only the two server profiles, so `mail-client` is a name that this package chose. The server profiles carry `ServerResumption::Disabled`, and AGT-16 sets `Tickets` on its own copy once it builds a connector per session.
- [Testing](Testing): the `burst` test of `fps-module-tls` runs in the `rust` job of `ci.yml` with `cargo test --workspace` and needs no tool beyond the toolchain. The `mod-tls` workflow runs only the capture test, so it does not cover the burst test.

## [2026-11-10] ingest | RLM-12 A current nDPI and a shared decrypted view in the realism runner

The realism CI now builds nDPI 4.14 and the runner has one decrypted view command. `realism/ci/ndpi.version` pins the release and the commit of its tag (`4.14 90090b9ae841fce67d00c52ac87e755dcea7c95f`), and `realism/ci/build-ndpi.sh` fetches that commit, checks the id, builds `ndpiReader`, installs it under `/opt/ndpi`, and links it into `/usr/local/bin` ahead of the `libndpi-bin` package. `install-tools.sh` calls the script last, so the `rlm` and `realism` workflows share it. We pinned a commit and not a tarball because a GitHub archive of a tag is not byte stable, and we built in the script and not in an `actions/cache` step because a cache step lives in a workflow, outside `realism/`. `NdpiClassifier` reads both CSV dialects (nDPI 4.2 separates with commas, 4.14 with `|`, chosen by the header line) and accepts the exit code 1 of `ndpiReader -h`.

`python3 -m realism decrypted --pcap F --labels L` decrypts the TLS sessions with tshark, writes their plaintext as plain TCP sessions (IPv4 and IPv6) with the addresses of the originals, and scores that view with the labels `L` and the parsers. `--plaintext upgrade` puts the plain start of a STARTTLS dialogue in front, without the STARTTLS command and its reply, `--view-port` moves the sessions to the port of their protocol, and `--sessions N` fixes the number of TLS sessions that the capture must hold. `realism/examples/decrypted/` has the labels of the four fixtures. With the real tools (nDPI 4.14.0, tshark 4.2.2) the command decrypted 80 of 80 TLS sessions of the http1 fixture, 8 of 8 of smtp, 8 of 8 of imap, and 40 of 40 of http2 (taken from `wp/MOD-06`), and nDPI named every view session `HTTP`, `SMTP`, `IMAP`, and `HTTP2`. nDPI 4.14 named 40 of 40 cleartext sessions of the http2 fixture `HTTP2`.

### Shared page notes

- Module workflows (`mod-http1.yml`, `mod-smtp.yml`, `mod-imap.yml`, and `mod-http2.yml` once MOD-06 merges): they install `libndpi-bin` themselves, which is nDPI 4.2.0. A job that runs the commands below needs nDPI 4.14 and calls `realism/ci/install-tools.sh` instead, or `realism/ci/build-ndpi.sh` when it installs its own tools (it needs `sudo`, `git`, and network access to GitHub, and it takes a few minutes). The `http2` job needs it for `HTTP2`. The three commands for the modules of this branch, to run from the repository root where `python3 -m realism` is importable (or after `pip install ./realism`), replace the `decrypted_check.py` calls:

  ```bash
  python3 -m realism decrypted --pcap modules/http1/fixtures/http1.pcapng \
    --labels realism/examples/decrypted/http1.labels.yaml --sessions 80 --parsers tshark
  python3 -m realism decrypted --pcap modules/smtp/fixtures/smtp.pcapng \
    --labels realism/examples/decrypted/smtp.labels.yaml --sessions 8 \
    --plaintext upgrade --view-port 587 --parsers tshark,zeek --zeek /opt/zeek/bin/zeek
  python3 -m realism decrypted --pcap modules/imap/fixtures/imap.pcapng \
    --labels realism/examples/decrypted/imap.labels.yaml --sessions 8 \
    --view-port 143 --parsers tshark,zeek --zeek /opt/zeek/bin/zeek
  python3 -m realism decrypted --pcap modules/http2/fixtures/http2.pcapng \
    --labels realism/examples/decrypted/http2.labels.yaml --sessions 40 --parsers tshark
  ```

  Each command exits with 0 on success, 1 when a session does not decrypt, the count is wrong, or the view fails a check, and 2 when a tool cannot run. Add `--view FILE` to keep the decrypted view and `--output FILE` for the JSON result. We ran the tshark variants against the committed fixtures and the http2 fixture of `wp/MOD-06`. Zeek is not installed in the sandbox, so the `--parsers tshark,zeek` variants of smtp and imap are untested here, and the smtp message and attachment check of Zeek (`modules/smtp/fixtures/zeek_check.py`) stays in the module, because the command scores only the parser errors of Zeek. The same switch applies to the `capture.sh` scripts of the four modules (call `python3 -m realism decrypted` with `cd "$root"` in front) and to `mk/mod-smtp.mk` and `mk/mod-imap.mk`, whose Makefile lines in the MOD-20 log entry call `decrypted_check.py`. The counts that `decrypted_check.py` printed per protocol (requests, SMTP commands, IMAP literals) are not part of the command. Then the three scripts and the one of `wp/MOD-06` can go.
- `realism/ci/install-tools.sh` and the apt hang (branch `ci/apt-hang`): this package left the two `apt-get` lines of the script alone. `build-ndpi.sh` has one `apt-get install` line of its own for the build dependencies (`build-essential git autoconf automake libtool pkg-config gettext flex bison libpcap-dev libjson-c-dev`), which the helper `tools/ci/apt-install.sh` should wrap as well. Once both branches have merged, `libndpi-bin` can leave the install line of `install-tools.sh`, because `/usr/local/bin/ndpiReader` shadows it, and the line `ndpiReader -h | head -1 || true` that follows the apt lines prints the Ubuntu reader before the pinned one is built.
- [Testing](Testing): the optional tests of the realism runner that need nDPI 4.14 skip on a machine with an older ndpiReader (`realism/tests/test_ndpi_http2.py` and `realism/tests/test_decrypted_fixtures.py`), and `test_ndpi_http2.py` fails instead of skipping on a runner of GitHub Actions that has one, so the pin cannot lapse unseen. Until `modules/http2/fixtures/http2.pcapng` is on `main`, the runner fetches it with `git fetch --depth 1 origin wp/MOD-06` (`FPS_H2_FIXTURE_REF` names another ref), and that fetch is not needed after MOD-06 merges.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none.

## [2026-11-10] plan | Batch 24 merged

The coordinator merged:
- TRN-15 in PR #382 and ENG-25 in PR #383.
- UI-05 in PR #379 and CAP-04 in PR #381.
- RLM-12 in PR #384, AGT-16 in PR #385, and MOD-11 in PR #386.
- CON-20 in PR #380, which the owner approved on 2026-11-10. On its branch the coordinator also:
  - refreshed the embedded catalog and module manifest copies;
  - set APIVersion to 0.8.0;
  - updated the fps-stats label tables and the contract test;
  - regenerated the UI types and the Python SDK. The Go regen produced no change.
- MOD-06 in PR #371, after merging main into its branch. nDPI 4.14 labels every cleartext HTTP/2 session, and all its checks passed, the image boot included.

Before the batch, RLM-12 stopped depending on MOD-06, which removed a dependency cycle (PR #378). The apt hang also left RLM-12's scope.

The CI hang of 10 November had a single cause:
- On runner image 20261101.360, `apt-get update` stalled after the InRelease files, in 14 jobs across realism, agt, trn, rlm, mod-http1 and mod-smtp.
- Each stall lasted until GitHub's 6-hour limit cancelled the job, because no job set `timeout-minutes`.
- The owner's agent fixes it on branch `ci/apt-hang` with an apt timeout and retry helper and job timeouts.

We applied the shared page notes:
- The module workflows mod-http1, mod-http2, mod-smtp and mod-imap call `python3 -m realism decrypted` instead of the module copies of `decrypted_check.py`.
- The ssh module gets `mk/mod-ssh.mk` and `.github/workflows/mod-ssh.yml`.
- [Testing](../Testing.md) describes the realism tools in CI.
- [Home](../Home.md) has the batch 24 status line.

The catalog gains:
- AGT-17: ssh in the agent, TLS profiles from the TLS module, and a digested manifest.
- AGT-18: the run_control capture flake.
- CON-21: scenario totals, criterion filters and realism results in the REST report. It needs owner approval.
- CTL-39: the REST report filled in.
- RLM-13: classifier mix series.
- CAP-05: provenance fields from the scrub record.
- MOD-22: the shared decrypted check in the module capture scripts, removing the old copies.

### Shared page notes

None.

## [2026-11-10] ingest | CTL-38 Distributions in the compiler and scenario counts in the run report

The compiler's strict decoder accepts the `arrival` and `size` objects of test configuration v0.3 (CON-19) on `profile` and on every mix entry, so a configuration that passes the store's schema no longer fails at the compiler. The declarations are targets and add no command: a test with them compiles to the same plans as the test without them, and `Config.Declarations()` carries them to the report (the arrival of an entry is its own, and the size of an entry overrides `profile.size` by direction). The registry types `int_bytes` as bytes and `now` by its literal format, as scenario contract v0.6 says. The run report gets a scenarios table with the sessions and bytes of each scenario, which the RLM-07 mix check reads. The table is in `Report.Scenarios`, `Report.FileJSON()`, and the CSV report, and the REST report keeps its schema until CTL-39. We described the changes in [Controller](Controller).

### Shared page notes

- Realism: the mix check can read `Report.FileJSON()` (the table under `scenarios`) as its run report, in the table form that `realism/mix.py` already accepts. The REST report still holds totals only.
- Implementation Plan: CTL-38 is done once merged. CTL-39 can add `Report.Scenarios` to the REST report after CON-21, and can write `Report.Declared` into the realism results.
- Testing: none.

## [2026-11-10] ingest | MOD-22 Shared decrypted check in the module capture scripts

The capture scripts of http1, http2, smtp and imap call `python3 -m realism decrypted` now, and the module copies of the decrypted check are gone. Each `capture.sh` was already at the repository root (`cd "$root"`), so `realism` is importable. The commands are the ones of the RLM-12 entry, with the session counts taken from the script: `--sessions $(( sessions * 4 ))` for http1 (four https scenarios), `$(( sessions * 2 ))` for http2 (two https scenarios), and `$sessions` for smtp and imap (one STARTTLS scenario each), which is 80, 40, 8 and 8 at the defaults. Each script writes the result as `MODULE.decrypted.json` beside the capture and keeps the decrypted view as `MODULE.decrypted.pcap` when `FPS_FIXTURE_DECRYPTED_DIR` is set. smtp and imap add `zeek` to `--parsers` and pass `--zeek` when Zeek is installed, as the old scripts did. The exit codes are as before: http1 and http2 exit with the first non zero code of the score and the decrypted check, smtp and imap stop at the first failing check.

Removed: `decrypted_check.py` of the four modules, `test_decrypted_check.py` of smtp and imap, `modules/http2/fixtures/ndpi_reader_compat.py`, and the committed `modules/http1/fixtures/http1.decrypted.json`, whose format was the one of the old script (the next run of `capture.sh` writes the new format to its output directory). The four `tests/fixture.rs` files ran the removed scripts, so they run the shared command now (from the repository root, with the labels of `realism/examples/decrypted/`) and skip when python3 has no PyYAML as well as when tshark or ndpiReader is missing. They no longer assert the message and request counts of the old reports.

Kept: `modules/smtp/fixtures/zeek_check.py` with its tests. It checks the plain sessions of the capture, and `capture.sh` now also runs it on the decrypted view of the STARTTLS sessions (kept with `--view`) with one message and one attachment per session, which the old `decrypted_check.py` did and the shared command does not (it scores only the parser errors of Zeek). `modules/imap` has no other check, and ssh, ftp, dns, pop3 have no decrypted check.

Not covered any more, because the shared command does not do it: the counts of HTTP requests and responses inside TLS (http1 200 and 200, http2 180 and 180), the SMTP command and reply sequence and the message check of tshark inside TLS (smtp), the IMAP command sequence and the 16 literals with an RFC 5322 header (imap), and the Zeek `conn.log` check of the imap view (one TCP connection per session with bytes both ways, no `imap.log` surplus). The command still fails when a TLS session does not decrypt, when the session count is wrong, when the nDPI ratio is below 0.99, and on a parser error of tshark or Zeek on the view.

Nothing ran against the real tools here (the sandbox has no tshark, Zeek or ndpiReader). `bash -n` and `shellcheck -S warning` pass on the four scripts, `rustfmt` on the four tests, and `python3 -m unittest discover -s modules/smtp/fixtures` passes. The proof is the `realism` workflow on the pull request for the four modules.

### Shared page notes

- Workflows and mk files are coordinator files, so these edits are for the coordinator to push to `wp/MOD-22`. Until then these jobs are red, because they name files that this package deletes:
  - `.github/workflows/mod-imap.yml`, job `module`: delete the step `Test the decrypted check` (`python -m unittest discover -s modules/imap/fixtures`). `modules/imap/fixtures` holds no test now, and `unittest discover` exits with 5 when it finds none. Red until then.
  - `.github/workflows/mod-http2.yml`, jobs `module` and `harness`: both set `FPS_NDPI_READER` to `modules/http2/fixtures/ndpi_reader_compat.py` and `FPS_NDPI_REAL_READER` to their own build, so the scoring and decrypted steps cannot start the reader. Replace the step `Install tshark and the nDPI build tools` and the step `Build ndpiReader from the pinned nDPI tag` of `module` with one step `run: realism/ci/install-tools.sh`, and the same two steps of `harness` (its apt install and its build) with that step too, which installs the harness tools, tshark, Zeek and the pinned nDPI 4.14 under `/usr/local/bin`. Delete `NDPI_REF` from `env`, the lines `echo "FPS_NDPI_REAL_READER=..."` and `echo "FPS_NDPI_READER=..."`, and in the `harness` step `Record and score a fresh capture` the two lines `FPS_NDPI_REAL_READER=...` and `FPS_NDPI_READER=...` of the `sudo env` call. Rewrite the header comment (lines 8 to 15) that describes the build and the wrapper. Red until then.
  - `.github/workflows/mod-http1.yml`, jobs `module` and `harness`: they install `libndpi-bin` (nDPI 4.2.0) and so run the shared command with the old reader. The conformance of http1 reads HTTP in both versions, so we expect them green, but the command is specified for nDPI 4.14: replace the apt line that installs `libndpi-bin` (and the other tools) by `realism/ci/install-tools.sh` in both jobs.
  - `.github/workflows/mod-smtp.yml` and `mod-imap.yml` call `install-tools.sh` already and need no other edit. `mod-smtp.yml` keeps its `unittest discover -s modules/smtp/fixtures`, which still finds `test_zeek_check.py`.
  - `mk/*.mk`: no edit is needed. `mk/mod-smtp.mk`, `mk/mod-imap.mk`, `mk/mod-http1.mk` and `mk/mod-http2.mk` do not name a deleted file (the RLM-12 note expected `decrypted_check.py` calls in the smtp and imap files, but they have none), and `mk/mod-http2.mk` reads the optional `FPS_NDPI_READER` of the caller. Optional: the comment of `mk/mod-http2.mk` that says "select a newer one with FPS_NDPI_READER" is still true on a machine with nDPI 4.2.
- [Testing](Testing): the optional fixture tests of the four modules (`modules/*/tests/fixture.rs`) now call `python3 -m realism decrypted` from the repository root and need PyYAML in python3, which the rust job of `ci.yml` does not have tshark for anyway, so they skip there.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none.

## [2026-11-10] ingest | RLM-09 Transport behavior check in the realism runner

The realism runner has a seventh check, `transport_behavior`, and the report format is 0.9.0. It compares the SYN and the SYN-ACK of every TCP connection with the operating system profile of the host that sent them, in the IP TTL (or hop limit), the do not fragment flag, the MSS, the window scale, SACK permitted, and timestamps. The labels file names one profile for every host (`transport.os_profile`, or `--os-profile`) or one per IP address (`transport.hosts`), and `client_hops` and `server_hops` give the routers between the hosts and the capture point, because the TTL comparison is exact (the profile TTL less the hops). A server answers only the options that the client offered, so a SYN-ACK is compared in those options with the SYN of its connection. The option order and the SYN window of the SYN decide only with `strict: true` (`--transport-strict`), because the Linux kernel sets both and the kernel backend cannot reproduce the order of windows11 and macos14 or the window of macos14. Without strict they appear in `deviations` with `enforced: false`.

The check reads the profile files of the kernel backend (`engine/fps-backend-kernel/profiles/`) and does not copy them: `socket.ttl` and `socket.mss` give the TTL and MSS, and `reference` gives the window scale, the SYN window, the option list (which also says whether SACK and timestamps are offered), and the do not fragment flag. The runner parses the TCP headers itself, so the check needs no tool, and its tests run in the sandbox. `tests/test_transport.py` builds one capture per profile from option bytes written out in the test, and each passes; a SYN with TTL 64 against windows11 fails with `the profile expects 128, the capture shows 64 in 5 of them`; a TTL one too high or low, a wrong MSS, window scale, timestamp, SACK, or do not fragment setting, an answer with an option that the SYN lacked, and a malformed option list fail too.

Finding: the committed harness fixtures (`modules/*/fixtures/*.pcapng`, recorded without an OS profile) match the `linux6` profile in the TTL, MSS, SACK, timestamps, option order, and SYN window, but their window scale is 10 and the profile says 7, because the namespaces of the harness allow a larger receive buffer than `tcp_rmem_max` of the profile. The two loopback fixtures (ftp, pop3) show the MSS 65495 of the loopback interface. `realism/examples/transport.labels.yaml` replaces the window scale with `expect: {window_scale: 10}` and passes on the http1 fixture; against `windows11` the same fixture fails in the TTL, the window scale, and timestamps.

### Shared page notes

- [Transport](Transport): the capture test `engine/fps-backend-kernel/tests/netns/profiles.sh` keeps its client arm captures as a workflow artifact of the `capture` job of `trn.yml`. A step there can score them with the same profile that the test used, for example `python3 -m realism score --pcap windows11.pcapng --labels L --os-profile windows11 --server-hops 1` (the labels need one session rule, or `default`, for the conformance check), which gives the real per profile evidence that the sandbox cannot record. The kernel backend does not reproduce the option order of windows11 and macos14 or the SYN window of macos14 (the limits table), so leave `--transport-strict` off for them. The profile comparison also depends on the namespace sysctls of `profiles.sh` (`tcp_timestamps` off for windows11, the `tcp_rmem` maximum for the window scale), which the test already sets.
- [Testing](Testing): the optional tests of the realism runner list gained `realism/tests/test_transport.py`, which needs no tool.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. The report format is now 0.9.0 (the `transport_behavior` entry), so consumers that pin 0.8.0 need the bump. [Realism](Realism) is updated.

## [2026-11-10] ingest | CI apt hang: bounded apt calls and job timeouts

Between 05:14 and 06:07 UTC on 2026-11-10, 14 runs on runner image `ubuntu-24.04` 20261101.360.1 hung for exactly 360 minutes each, until GitHub's six hour limit cancelled the job: seven realism runs (`module (pop3)` and `module (dns)`), three agt runs (`standalone-netns`), one trn (`capture`), one rlm (`test`), one mod-http1 and one mod-smtp. In every stuck job `sudo apt-get update -q` printed `Ign:` for each `http://azure.archive.ubuntu.com` entry of `/etc/apt/apt-mirrors.txt`, fell back to `https://archive.ubuntu.com`, fetched the `noble-updates`, `noble-backports` and `noble-security` InRelease files, and then wrote nothing more. The agt job installs only `iproute2 ethtool`, so the Zeek repository is not the cause. apt has no overall time limit and none of the jobs set `timeout-minutes`. The runner-images tracker has the same failover freeze as [actions/runner-images#15040](https://github.com/actions/runner-images/issues/15040), with a 2026-10-28 report of jobs that hit the six hour cap after the same `Get:5 ... noble-security InRelease` line, and the slow Azure mirror as [#14823](https://github.com/actions/runner-images/issues/14823). Successful runs of the same window also spent longer in apt than usual, up to 205 s for `apt-get update` plus `tshark`.

`tools/ci/apt-install.sh` now wraps every apt call of a hosted runner. It writes `Acquire::Retries "3"` and 20 s `http`, `https` and `ftp` acquire timeouts to `/etc/apt/apt.conf.d/zzz-fps-ci` (the name sorts after the image's own `zz-retries`, which would otherwise win), runs `apt-get update` under `timeout` 300 s with three attempts, and `apt-get install -y -q --no-install-recommends` under 600 s with three attempts. After a failed or stopped update it rewrites `/etc/apt/sources.list.d/ubuntu.sources` so that the stanzas use `https://archive.ubuntu.com/ubuntu` and, for `noble-security`, `https://security.ubuntu.com/ubuntu` instead of the mirror list, with the components and `Signed-By` unchanged. A failed install applies the same fallback once and refreshes the lists. Options before the package names go to `apt-get install`, and `--install-recommends` keeps recommends for the steps that installed with them. The workflows agt, cap, eng-capture, hst, image, mod-dns, mod-http1, mod-http2, mod-tls, qa-gate1, qa-harness, release and trn call it, and `realism/ci/install-tools.sh` and `realism/ci/build-ndpi.sh` call it for the module, realism, rlm and gate jobs. `tools/ci/test_apt_install.sh` tests the helper without root or network through stubs of `apt-get`, `dpkg` and `sudo`, and the `scripts` job of `ci.yml` runs it. Every job on a hosted runner has a `timeout-minutes` of about three times its slowest success of the last 20 runs, rounded up to 5 minutes, between 15 and 60; the KVM job of `image.yml` keeps 120.

### Shared page notes

- [Testing](../Testing.md): the owner asked for the paragraph **apt in CI** under CI workflows, so this change edits the page directly and replaces the sentence about the branch `ci/apt-hang`.
- `qa-bench.yml` stays untouched by the owner's rule, so its hosted `test` job is the one job without a `timeout-minutes`.
- `realism/ci/install-tools.sh` keeps `libndpi-bin` on its install line and the `ndpiReader -h` line after it, as the RLM-12 entry notes; this change touched only the two apt lines.

## [2026-11-10] ingest | MOD-12 SMB2 encoding functions

We added the native crate `fps-module-smb2` under `modules/smb2/native/`. It has thirty seven template functions. Ten encoders write the SMB2 requests NEGOTIATE, SESSION_SETUP, TREE_CONNECT, CREATE, READ, WRITE, CLOSE, QUERY_DIRECTORY, TREE_DISCONNECT, and LOGOFF, and eleven encoders write their responses and the error response. Five NTLM functions (`ntlm_negotiate`, `ntlm_challenge`, `ntlm_authenticate`, `spnego_accept`, `ntlm_session_key`) write a synthetic NTLM exchange with a full NTLMv2 response inside SPNEGO tokens, and `sign` signs a message with HMAC-SHA256. Six readers (`message_length`, `header_field`, `body_field`, `security_blob`, `ntlm_field`, `data`) read the messages of the peer, and `hex`, `unhex`, `chunks`, and `add` let a flow keep a token in a variable and count its requests. The evidence is `docs/handoff/MOD-12.md`. tshark 4.2.2 parses every message of four complete sessions (SMB 2.0.2, 2.1, 3.0.2, and 3.1.1, with reads of up to 200000 octets that span TCP segments) with no malformed packet and no expert warning or error. The NTLM functions match the NT hash, NTOWFv2, proof, and session base key of the MS-NLMP section 4.2 vectors. A golden test holds the bytes of two sessions, a flow test runs both sides of a scenario through the interpreter, and a seeded fuzz loop ran 280000 rounds in 60 seconds without a panic. We described the module in [Modules](Modules#the-smb2-module).

### Shared page notes

- [Modules](Modules): the page has a table row and a section for `smb2`, written in this package. The row says that the module has no scenarios and no fixture yet, because `modules/smb2/manifest.yaml` belongs to MOD-13.
- Agent registry: `engine/fps-agent/src/modules.rs` needs a dependency `fps-module-smb2 = { path = "../../modules/smb2/native" }` in `engine/fps-agent/Cargo.toml` and the entry `stateless!(fps_module_smb2, Smb2),` in `REGISTRY`, because `Smb2` is a unit value without state. The test `the_module_value_is_clone_send_and_sync` shows that the type satisfies the bounds. The agent test that lists the registered modules needs the new name.
- Cargo.lock: the file gains `fps-module-smb2` and three RustCrypto crates, `md4` 0.10.2 (NT hash), `md-5` 0.10.6, and `hmac` 0.12.1 (NTLMv2), all `MIT OR Apache-2.0`. The `sha2` crate is in the lock already. We could not run `cargo deny check` here, because the tool is not installed in the sandbox, so the `licenses` job of CI is the check.
- Module build files: `mk/mod-smb2.mk` and the workflow `.github/workflows/mod-smb2.yml` are not part of this package. The tshark test skips itself in the rust job of `ci.yml`, because that job has no tshark, so the acceptance item "tshark parses every encoded message" needs a job that installs it. The exact content of the two files follows. `lint-mod-smb2` and the realism steps belong to MOD-13, which adds the manifest.

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD smb2 module under modules/smb2/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # The tests of the native crate. The tshark test skips itself without tshark.
  TEST_TARGETS += test-mod-smb2
  test-mod-smb2:
  	$(CARGO) test -p fps-module-smb2

  # The 60 s fuzz test of the message readers and the template functions. It is
  # ignored in the normal test run.
  fuzz-mod-smb2:
  	$(CARGO) test -p fps-module-smb2 --release --test fuzz -- --ignored fuzz_60s --nocapture

  .PHONY: test-mod-smb2 fuzz-mod-smb2
  ```

  ```yaml
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # Workflow of the smb2 module under modules/smb2/. The rust job of ci.yml runs
  # the Rust tests of the native crate, but there the tshark test skips itself.
  # The tshark job installs tshark and runs it with FPS_REQUIRE_CAPTURE_TOOLS=1,
  # so tshark must parse every message that the functions encode (MOD-12
  # acceptance). The fuzz job runs the 60 s fuzz test.
  name: mod-smb2

  on:
    push:
      branches: [main]
      paths:
        - modules/smb2/**
        - engine/fps-flow/**
        - Cargo.lock
        - mk/mod-smb2.mk
        - .github/workflows/mod-smb2.yml
    pull_request:
      paths:
        - modules/smb2/**
        - engine/fps-flow/**
        - Cargo.lock
        - mk/mod-smb2.mk
        - .github/workflows/mod-smb2.yml

  permissions:
    contents: read

  jobs:
    tshark:
      runs-on: ubuntu-24.04
      timeout-minutes: 30
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - name: Install tshark
          run: |
            echo "wireshark-common wireshark-common/install-setuid boolean false" | sudo debconf-set-selections
            sudo apt-get update -q
            sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -q --no-install-recommends tshark
        - name: Parse every encoded message with tshark
          env:
            FPS_REQUIRE_CAPTURE_TOOLS: "1"
          run: cargo test -p fps-module-smb2 --test tshark -- --nocapture
    fuzz:
      runs-on: ubuntu-24.04
      timeout-minutes: 30
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - name: Fuzz the readers and the functions for 60 seconds
          run: cargo test -p fps-module-smb2 --release --test fuzz -- --ignored fuzz_60s --nocapture
  ```

- MOD-13 (manifest and scenarios): `cargo run -p fps-module-smb2 --example print_catalog` prints the `functions:` list that the manifest must hold, and `tests/catalog.rs` compares `modules/smb2/manifest.yaml` with the native catalog as soon as the file exists. A scenario reads a message with two `expect` actions, the 4 octet transport header and then `smb2.message_length(last)` octets, and keeps the message in `last`, because `set` renders to lossy text. `tests/data/smb2_flow.yaml` shows the idioms for the session setup exchange, for a token that travels in a variable as `smb2.hex(...)` and `smb2.unhex(vars.name)`, and for a loop that numbers its messages with `smb2.add(vars.mid)`.
- MOD-13 limits that follow from the engine: a flow has no arithmetic and no loop counter, so the crate has `add` and `chunks`. A server answers a read with as many octets as the request names, so a file size that is not a multiple of the read size needs a size variable for the last chunk. The module writes no compound requests, create contexts, leases, or SMB 3.x signing and encryption. nDPI 4.2.0 must classify the sessions as SMB. We did not measure that, because this package has no capture, so MOD-13 must check how nDPI treats the NetBIOS session header, and the transport header of every message of this crate is the 4 octet header of direct TCP that nDPI sees on port 445.
- [Testing](Testing): the page could name the pattern that this package uses for a protocol without a capture of its own. The functions are acceptance tested by writing the encoded messages into a pcap file in the test and running tshark over it, with `FPS_REQUIRE_CAPTURE_TOOLS=1` in the CI job that installs tshark.
- Worker brief: the brief says that the sandbox has no tshark, but tshark 4.2.2 is installed here at `/usr/bin/tshark`, so the tshark test ran locally.

## [2026-11-10] ingest | AGT-17 SSH in the agent, TLS profiles from the TLS module, and the digested manifest

The agent registry now holds `ssh` (MOD-11). `fps_module_ssh::Ssh` keeps the keys and packet counters of one session and is not `Clone`, so the registry holds a wrapper whose clone is a fresh `Ssh`, and the factory that the workers call for every session side gives each side a value of its own. `modules/ssh/native/examples/fixture_peer.rs` follows the same rule with one `Ssh::default()` per session. `tests/first_party.rs` runs `ssh/interactive_shell` and `ssh/scp_upload` through the agent with a real key exchange, and a session succeeds only when both sides derived equal keys, and a unit test shows that a value made after another one ran starts from nothing. `controller_e2e.sh` runs both scenarios under the real controller, one run each.

`tls.rs` no longer holds copies of `mail-client`, `server-tls13-h2`, and `server-tls13-noalpn`. `tls::client_profile` and `tls::server_profile` look them up in `fps_module_tls::mail`, and the names are the module's constants. The module's server profiles disable resumption, and `server_profile` sets stateless tickets on the agent's copy, because the agent builds one connector per session, so the tickets that the agent issued before this package are still issued. A unit test compares every field of the three profiles with the module's and checks the resumption difference. `server-tls13` and `server-tls12` stay in the agent, because the module does not register them.

`modules::load` read `manifest.yaml` twice (the catalog and the version) before the digest pass read the tree, which left the check-then-use gap that AGT-16 closed for `extension.wasm`. The digest pass now keeps the bytes of both files, and the agent parses the manifest from those bytes, so a manifest swapped after the digest is never parsed and one swapped during the pass is either the digested one or fails the digest. `modules::installed` takes name, version, and digest from one pass too. Two tests in `tests/extensions.rs` swap the manifest with the `load_with` hook (garbage and a valid manifest with another catalog) and a third flips it from a writer thread during 300 loads. The test exception that let `http2` lack a manifest is gone (`registered_with_manifest` asserts a manifest for every registered module). The evidence is `docs/handoff/AGT-17.md`.

### Shared page notes

- [Modules](Modules) and the READMEs of `smtp` and `imap`: the agent now registers `mail-client`, `server-tls13-h2`, and `server-tls13-noalpn` from the TLS module registry (since AGT-17), so the mail scenarios may name them when MOD-20 follow-ups change the scenarios. They still name `firefox-139` and `server-tls13`.
- [Testing](Testing): `make test-agt-controller` now also needs the `ssh` module tree and two more runs of three seconds each, and the new component tests run in the `rust` job of `ci.yml` with `cargo test --workspace`.

## [2026-11-10] ingest | CAP-05 provenance fields from the scrub record

CAP-05 (issue #393) makes the capture tools write the provenance fields that CON-20 added to module manifest schema v0.4.

- `capture/scrub.py`: `provenance_fields` builds `capture_sha256`, `scrub_rules` and `scrubbed_at` from an intact scrub record. `check_record` now also refuses a record whose capture digest differs from `source.sha256` of the document, and a record with a malformed digest, date or rule list.
- `capture/scenario.py`: the manifest provenance of a scrubbed capture carries the three fields. The `notes` sentence keeps only the scrubber version, the digest of the sessions file and the payload byte change.
- A record that fails the check gives `scrubbed: false`, no provenance fields and a warning, so the contract validator rejects the module as before. `capture profile` reports such a record as invalid.
- The test scrubs the committed http1 fixture and validates the manifest against schema v0.4 with literal values.

[Capture](../Capture.md) describes the fields and the check.

### Shared page notes

None.

## [2026-11-10] ingest | UI-06 Agents and ports view

The web UI has an agents view at `/agents`. It lists every agent with its state, backend, cores, version, address, and labels, offers Reserve on an `online` agent and Release on a `reserved` one, and shows the ports of every agent (name, driver, speed) in a second table. It uses only `listAgents`, `reserveAgent`, and `releaseAgent` of REST OpenAPI 0.8.0, so `ui/src/api/schema.d.ts` did not change and `npm run check:api` passes. A failed action shows the `detail` of the problem in an alert, and a 409 or 404 re-reads the list so the view shows the state that the controller holds. The mock server now keeps agent states and implements both operations as `controller/internal/agents/rest.go` does (reserve answers 409 for an offline or busy agent and is idempotent, release always succeeds, 404 for an unknown id), exposes the live agents to tests, and `mock/agents.test.ts` validates the answers against the OpenAPI document with Ajv. `ui/src/pages/Agents.test.tsx` has component tests with literal values and axe scans, among them reservation conflicts for an agent that went offline or started a run after the list loaded. The section Agents and ports of [Web UI](Web-UI) has the details.

### Shared page notes

- [Web UI](Web-UI): it is the component page of this package and already holds the new section.
- The OpenAPI contract: it names no status code for a refused reserve and does not say who holds a reservation. The controller answers 409 for an offline or busy agent, and the view works with any problem. A later contract revision could name 409 for `reserveAgent` and add a `reserved_by` field to `Agent`, so the view can say who holds an agent (the controller keeps the holder internally). Reserving an already reserved agent succeeds, so the view cannot show a conflict between two users today.
- [Testing](Testing): none. [Home](Home) and [Implementation Plan](Implementation-Plan): none.

## [2026-11-10] ingest | CON-21 Scenario totals, criterion filters, and realism results in the REST report

We added three optional parts to the run report of the REST contract. `RunReport.scenarios` lists the sessions attempted, succeeded, and failed and the bytes sent and received for each scenario of each application, `CriterionResult.where` carries the label filter of the criterion, and `RunReport.realism` now has the named schema `RealismResult` with the optional `metric` and `labels`, and a text that says where its entries come from. The controller does not measure realism: each metric of a check of the realism report of the run is one entry, and the array stays empty until the controller receives such a report, because the contract has no operation that delivers one. The owner approved the change on 2026-11-10, and every part is additive. OpenAPI moves to 0.9.0. We updated [Contracts](../Contracts.md) and the entry `contracts/changes/CON-21.md`, which lists the consumers (CTL-39, CTL-38, the UI, the SDK, the CLI, and the realism runner).

### Shared page notes

- [Controller](../Controller.md): the REST report section can cite the new properties once CTL-39 fills them. CTL-38 and CTL-39 use the field names of `ScenarioTotals` (`sessions_attempted`, `sessions_succeeded`, `sessions_failed`, `bytes_tx`, `bytes_rx`), which follow `RunSummary`.
- [Web UI](../Web-UI.md): the report and comparison views can pair criteria by `(metric, op, value, where)` and realism results by `metric` and `labels`, and can show the scenario table.
- [Realism](../Realism.md): the mix accuracy check can read the `scenarios` table of the report, with `sessions` from `sessions_attempted` and `bytes` as `bytes_tx` plus `bytes_rx`. How the realism report reaches the controller is open and needs its own package.
- Coordinator, outside the catalog paths of CON-21: set `APIVersion` to 0.9.0 in `controller/internal/api/capabilities.go`, regenerate `controller/internal/api/api.gen.go` with `go generate ./internal/api` (`RunReport.Realism` becomes `[]RealismResult`, so set `out.Realism = []api.RealismResult{}` in `Report.API` of `controller/internal/report/report.go` to compile), regenerate `sdk/python/fixingpoint/_generated.py` with `python3 sdk/python/scripts/generate_client.py`, and regenerate `ui/src/api/schema.d.ts` with `npm run gen:api` in `ui`.

## [2026-11-10] plan | Batch 25 merged

The coordinator merged:
- CAP-05 in PR #395 and CTL-38 in PR #396.
- RLM-09 in PR #399 and UI-06 in PR #400.
- AGT-17 in PR #401 and MOD-12 in PR #402.
- CON-21 in PR #398, which the owner approved on 2026-11-10. On its branch the coordinator also:
  - set APIVersion to 0.9.0;
  - regenerated `controller/internal/api`, the UI types and the Python SDK;
  - adapted `Report.API` to the named `RealismResult` type.
- MOD-22 in PR #397, after merging main into its branch and updating the workflows:
  - mod-http2 installs its tools with `realism/ci/install-tools.sh` and no longer names `ndpi_reader_compat.py`;
  - mod-imap drops the unittest step of the removed script.
- The owner's CI fix in PR #403 (branch `ci/apt-hang`), opened by the coordinator because the owner's agent could not open pull requests:
  - `tools/ci/apt-install.sh` bounds every apt call with a timeout and retries;
  - every hosted job has a `timeout-minutes`;
  - the coordinator fixed one realism test that still looked for the old `apt-get install` line.

Until CTL-39 the controller leaves `RunReport.scenarios` out, as an older controller does, and `RunReport.realism` stays empty. No operation delivers a realism report to the controller yet.

We applied the shared page notes:
- The smb2 functions get `mk/mod-smb2.mk` and `.github/workflows/mod-smb2.yml`, whose tshark job cannot skip.
- [Testing](../Testing.md) names the pattern for a protocol without a capture.
- [Home](../Home.md) has the batch 25 status line.

The catalog gains:
- TRN-16: per profile captures scored with the transport check.
- CON-22: realism report delivery and reservation conflicts in the REST API. It needs owner approval.
- UI-08: scenario table, criterion filters and realism results in the report views.
- AGT-19: SMB2 in the agent, after MOD-13.
- RLM-14: message counts in the decrypted view, which the shared command dropped.
- IMG-07: the heartbeat timeout in the image boot test, which failed twice and passed on rerun.

Two existing packages grew:
- AGT-18 also covers the ftp sessions lost when the first_party tests ran in parallel.
- RLM-13 also reads the scenarios table of the REST report.

### Shared page notes

None.

## [2026-11-10] ingest | MOD-14 SIP with RTP module

We added the `sip_rtp` module under `modules/sip_rtp`. Its crate `fps-module-sip-rtp` implements eleven template functions as a native extension (decision D10): SIP requests and responses (RFC 3261), SDP offers and answers (RFC 3264, RFC 8866), RTP packets for PCMU, PCMA, G.722, G.729, and Opus (RFC 3550, RFC 3551), a pacing function, and the number of packets and the hang up time of a call. There are five scenarios, `call_pcmu`, `call_pcma`, `call_g729`, `call_opus`, and `busy`. A call is a `signaling` flow on UDP port 5060 and a spawned `media` flow. The server spawns the media flow before the ring time, the client spawns it after the `ACK`, both sides send RTP in lock step on one pair of ports, and the client ends the call with a `BYE`. `fixtures/capture.sh` recorded `fixtures/sip_rtp.pcapng` in the QA-01 harness: 15 calls, 27 sessions with 27 different 5-tuples, nDPI 4.2.0 labels all 15 SIP sessions `SIP` and all 12 media sessions `RTP`, tshark 4.2.2 reports no parser error, and all 24 RTP streams have a mean gap within 0.1 ms of the packet time (20.01 to 20.02 ms for 20 ms, 30.02 to 30.04 ms for 30 ms). The tests run every scenario between two in-memory UDP peers on a paused clock, check the RTP gaps exactly, and compare the bytes at seed 42 with golden files.

The acceptance reads "the temporal check accepts RTP inter arrival times at the configured interval, and Zeek logs every call". The temporal check of the realism runner (`realism/temporal.py`) compares the gaps between the starts of sessions and the payload sizes, not the gaps between the packets of one session, so it cannot see RTP inter arrival times. `modules/sip_rtp/fixtures/rtp_check.py` carries the acceptance in the module: it reads every RTP stream with tshark, takes the packet time from the RTP timestamps, and requires a mean gap within 3% and 90% of the gaps within 25%. A per packet inter arrival property in the realism runner is a follow up (see the shared page notes). The Zeek half of the acceptance is `zeek_check.py`, which requires one `INVITE` row in `sip.log` for every call. Zeek was not installed in the sandbox, so `zeek_check.py` is tested against synthetic logs and proven by the CI run. How Zeek 6 or 7 writes the rows of a dialog (which message makes a row, and when it carries the status code) is a guess until that run, and the check is lenient on purpose.

Three findings shaped the scenarios. First, a plain `delay` of the packet time after every packet drifts: the harness showed 21.5 ms for a 20 ms packet time, because every sleep wakes late and the delays add up. The function `sip_rtp.pace` keeps an absolute due time per flow side, so a late wake shortens the next sleep. Second, tshark reports a parser error for every Opus packet with a random first byte, so the Opus payload starts with a valid table of contents byte. Third, when the server spawned the media flow after the ring time, the first RTP packet of the client arrived before the server bound the port and the call failed with a port unreachable, so the server spawns it before the ring time.

The engine limit (AGT-16): the agent refuses a scenario with several flows of which one is UDP, because the instance runner of the runtime opens TCP connections only. The four call scenarios therefore run through the interpreter and `fixture_peer`, and not through the agent. `busy` has one flow and runs in the agent as soon as the registry dispatches `sip_rtp`. The follow up is a datagram opener in the runtime's `InstanceEnv`, built on the Tokio UDP sockets that `fixture_peer` uses, and a registry entry that builds one `SipRtp` per flow side.

### Shared page notes

- `mk/mod-sip.mk` (new file, a coordinator file):

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD sip_rtp module under modules/sip_rtp/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # Scratch files go under the Cargo target directory, which Git ignores.
  MOD_SIP_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-sip_rtp

  # validate.py treats each directory under --modules as a module, so the target
  # validates the module through a parent directory that holds only a link. The
  # module requires no other module.
  LINT_TARGETS += lint-mod-sip
  lint-mod-sip:
  	mkdir -p $(MOD_SIP_OUT)/modules
  	ln -sfn $(CURDIR)/modules/sip_rtp $(MOD_SIP_OUT)/modules/sip_rtp
  	$(PYTHON) tools/contracts/validate.py --modules $(MOD_SIP_OUT)/modules --tests --no-openapi

  # The interpreter, catalog, and golden transcript tests, the tests of the two
  # fixture checks, then the realism score of the committed fixture, which needs
  # ndpiReader and tshark, the RTP interval check, which needs tshark, and the
  # Zeek check, which needs Zeek. The count is the number of calls that
  # capture.sh records with its default of 3 calls per scenario.
  TEST_TARGETS += test-mod-sip
  test-mod-sip:
  	$(CARGO) test -p fps-module-sip-rtp
  	PYTHONDONTWRITEBYTECODE=1 $(PYTHON) -m unittest discover -s modules/sip_rtp/fixtures
  	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
  	  mkdir -p $(MOD_SIP_OUT); \
  	  echo "$(PYTHON) -m realism score --pcap modules/sip_rtp/fixtures/sip_rtp.pcapng --labels modules/sip_rtp/fixtures/expected.yaml --parsers tshark"; \
  	  $(PYTHON) -m realism score --pcap modules/sip_rtp/fixtures/sip_rtp.pcapng \
  	    --labels modules/sip_rtp/fixtures/expected.yaml --parsers tshark \
  	    --output $(MOD_SIP_OUT)/fixture.report.json; \
  	  echo "modules/sip_rtp/fixtures/rtp_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng"; \
  	  $(PYTHON) -I modules/sip_rtp/fixtures/rtp_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng; \
  	else \
  	  echo "test-mod-sip skipped the fixture score and the RTP interval check because ndpiReader or tshark is not installed"; \
  	fi
  	@zeek="$${FPS_ZEEK:-$$(command -v zeek || true)}"; \
  	if [ -z "$$zeek" ] && [ -x /opt/zeek/bin/zeek ]; then zeek=/opt/zeek/bin/zeek; fi; \
  	if [ -n "$$zeek" ]; then \
  	  echo "modules/sip_rtp/fixtures/zeek_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng --calls 15"; \
  	  $(PYTHON) modules/sip_rtp/fixtures/zeek_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng \
  	    --zeek "$$zeek" --calls 15; \
  	else \
  	  echo "test-mod-sip skipped the Zeek check because zeek is not installed"; \
  	fi

  # Records a fresh capture in the QA-01 harness, scores it, and runs the
  # session count check, the RTP interval check, and the Zeek check. It needs
  # root, so make test leaves it out, and it never overwrites the committed
  # fixture.
  E2E_TARGETS += e2e-mod-sip
  e2e-mod-sip:
  	modules/sip_rtp/fixtures/capture.sh $(MOD_SIP_OUT)/capture

  .PHONY: lint-mod-sip test-mod-sip e2e-mod-sip
  ```

  The recipe lines start with a tab. If the Makefile includes `mk/*.mk` by a wildcard, no other change is needed. If it lists them, add `mk/mod-sip.mk`.
- `.github/workflows/mod-sip.yml` (new file, a coordinator file):

  ```yaml
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # Workflow of the sip_rtp module under modules/sip_rtp/. The rust job of ci.yml
  # runs its Rust tests. The module job validates the manifest and scenarios and
  # scores the committed fixture with nDPI, tshark, and Zeek, so nDPI must
  # classify at least 99% of its sessions as SIP or RTP, no parser reports an
  # error, every RTP stream keeps its packet interval, and sip.log holds an
  # INVITE row for every call. The realism workflow records a fresh capture of
  # the module in the QA-01 namespace harness and checks it the same way. The job
  # runs on a GitHub hosted runner, never on a self hosted one.
  name: mod-sip

  on:
    push:
      branches: [main]
      paths:
        - modules/sip_rtp/**
        - realism/**
        - capture/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-sip.mk
        - .github/workflows/mod-sip.yml
    pull_request:
      paths:
        - modules/sip_rtp/**
        - realism/**
        - capture/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-sip.mk
        - .github/workflows/mod-sip.yml

  permissions:
    contents: read

  env:
    GOWORK: "off"

  jobs:
    module:
      runs-on: ubuntu-24.04
      timeout-minutes: 30
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: "3.12"
        - name: Install nDPI, tshark, and Zeek, which the checks call out of process
          run: realism/ci/install-tools.sh
        - run: python -m pip install -r tools/contracts/requirements.txt
        - run: make lint-mod-sip PYTHON=python
        - name: Unit tests of the fixture checks
          run: PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s modules/sip_rtp/fixtures
        - name: Score the committed fixture
          run: |
            python -m realism score --pcap modules/sip_rtp/fixtures/sip_rtp.pcapng \
              --labels modules/sip_rtp/fixtures/expected.yaml --parsers tshark,zeek --output report.json
            python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
        - name: Check the RTP packet interval of the committed fixture
          run: python -I modules/sip_rtp/fixtures/rtp_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng
        - name: Check sip.log of the committed fixture
          run: |
            python modules/sip_rtp/fixtures/zeek_check.py modules/sip_rtp/fixtures/sip_rtp.pcapng --calls 15
  ```

  The module needs no apt package of its own. `realism/ci/install-tools.sh` installs nDPI, tshark, and Zeek, and any other apt package goes through `tools/ci/apt-install.sh`.
- Modules page rows: this package added the `sip_rtp` row to the table and the section "The sip_rtp module" to `docs/wiki/Modules.md` (the workstream component page), so the page needs no further edit.
- `Cargo.lock`: this package adds the crate `fps-module-sip-rtp` with 14 lines. It depends on `fps-flow`, `rand`, and `tokio`, which the workspace already locks, so no new third party package enters the lock file. The lock file is part of the PR.
- Runtime follow up (AGT-16 left the check in place): add a datagram opener to the runtime's `InstanceEnv` and lift the `check_flows` refusal of multi-flow scenarios with a UDP flow in `engine/fps-agent/src/assemble.rs`. `modules/sip_rtp/native/examples/fixture_peer.rs` is a working opener on Tokio UDP sockets: a bound server socket shared by the sessions of its port, a socket per RTP port that is bound when the media flow starts and released when it ends, and a connected client socket with its own source port per flow. The four call scenarios then run in the agent.
- Agent (AGT registry): the registry must dispatch `sip_rtp` calls and build one `SipRtp` per flow side, because the value holds the RTP sequence number, the SSRC, and the pacing state of one side.
- Realism runner (RLM): `realism/temporal.py` has no property for the gaps between the packets inside one session, so "RTP inter arrival times at the configured interval" has no runner check. A follow up should add an inter arrival property per application (the arrival gaps of the packets of a session against a distribution, with the constant distribution that `labels.schema.json` already knows for session gaps). Until then `modules/sip_rtp/fixtures/rtp_check.py` carries the acceptance.
- The realism job: `realism/ci/module-realism.sh` runs `capture.sh` of every touched module. The capture of `sip_rtp` takes about 40 seconds and uses the unique harness name `fpssipfix`.
- nDPI 4.14: the local run used nDPI 4.2.0. The CI runner pins 4.14, and the CI run of this PR is the proof for that version.

## [2026-11-10] ingest | AGT-18 The run_control capture flake and the lost ftp sessions

Both flakes had a cause that the tests did not name, and neither was a shared port or a shared namespace of the tests.

`a_fake_controller_changes_rates_and_reads_a_capture` stopped its first capture while the run went on at 220 sessions per second, and asserted `dropped == 0`. A session that is open when `CaptureCell::clear` and `Capture::stop` run keeps its recorder, ends after the writer thread has gone, and `Shared::drop` counts it in `sessions_dropped_queue` because `try_send` finds the channel disconnected. A temporary diagnostic showed every drop was `Disconnected` and none was `Full`, and three busy loops beside the test made 3 of 4 runs fail with `dropped: 1` or `2`. The test now pauses both entries, waits until `sessions.concurrent` is zero, and stops the capture at rest. `a_capture_that_loses_sessions_reports_them_as_dropped` shows that a really lost session (a ring file too small for the HTTP sessions) reaches `StopCaptureResult.dropped`, so the assertion keeps its teeth. The agent code did not change.

The ftp test lost 2 of 95 sessions because of one instance. `mixed_session` picks each data port with `rand_int(data_port_min, data_port_max)`, the plan seed makes the draws identical in every run, and the 200 port range of the test drew nine ports twice in 72 draws. When two instances that drew the same port overlap, both clients connect to the first listener, which accepts one connection and drops, and the kernel resets the other: the failed counters showed one `unexpected_reset` and one `aborted` on each side in every failing run, which is one failed instance. A temporary log of every bound and connected data port showed the port, with two `connect_ok` before one `accepted`. With the three tests in parallel and three busy loops beside them, the 200 port range failed in 11 of 69 runs, and the range 53000 to 62999, whose 72 draws are all different, passed 44 of 44 runs. The mutex is gone because the tests do not interact: the other tests only slowed the ftp instances until two of them overlapped.

### Shared page notes

- [Testing](Testing): flaky tests of the agent now have ignored repeat tests (`repeat_the_ftp_test`, `repeat_the_ssh_test`, `repeat_the_mail_test`, `repeat_stopping_a_capture_at_rest`), and a reproduction recipe that works on a runner with two cores: three busy loops (`while :; do :; done`) beside the test.
- Follow up for the engine (outside `engine/fps-agent/`): when two concurrent instances draw the same data port, one connection is reset, and the runtime cannot tell. A package for `engine/fps-runtime` could draw data ports without repeats across the concurrent instances of a worker, or let a data listener keep accepting until its own peer arrives. A package for `engine/fps-capture` could count the sessions that are open at the stop apart from the sessions that the full queue dropped, because `StopCaptureResult.dropped` says "packets that the capture missed" and today also holds the sessions that the stop cut off.

## [2026-11-10] ingest | CON-22 Realism report delivery and reservation conflicts in the REST API

We added the operation that delivers a realism report to the controller, a documented refusal for a reservation, and the holder of a reservation to the REST contract. `PUT /v1/runs/{id}/realism` takes the realism report as the runner writes it (referenced, not copied), replaces an earlier report as a whole, accepts only a run that has ended, and limits the body to 4 MiB. Each metric of a check becomes one `RealismResult`, so `RunReport.realism` is no longer always empty once a controller serves the operation. `reserveAgent` documents 404 and 409, which the controller already answers for an agent held by another holder, offline, or busy, and `Agent.reserved_by` names the holder. The owner approved the change on 2026-11-10, and every part is additive. OpenAPI moves to 0.10.0. We updated [Contracts](../Contracts.md) and the entry `contracts/changes/CON-22.md`, which lists the consumers (controller, realism runner, CLI, UI, SDK).

### Shared page notes

- [Controller](../Controller.md): the REST report and agents sections can cite the operation, the mapping, and `reserved_by` once the controller serves them.
- [Realism](../Realism.md): the report reaches the controller through `attachRealismReport`, so the runner needs a delivery option (a follow up RLM package). Only `conformance` and `temporal` carry metrics today, so a failing `parser_errors`, `encryption`, `content`, `session_structure`, `mix_accuracy`, or `transport_behavior` check adds no result to `RunReport.realism`. Closing that needs an owner decision (catalog metrics per check kind, or a per check verdict array on the report).
- [Web UI](../Web-UI.md): the agents view can show `reserved_by` and a readable message for the 409 of reserve.
- Coordinator, outside the catalog paths of CON-22: set `APIVersion` to 0.10.0 in `controller/internal/api/capabilities.go`, regenerate `controller/internal/api` with `go generate ./internal/api`, add `Unimplemented.AttachRealismReport` in `controller/internal/api/unimplemented.go` and `pending.AttachRealismReport` in `controller/internal/wiring/server.go` (otherwise the controller does not compile or the selector is ambiguous), set `ReservedBy` in `ToAPI` of `controller/internal/agents/rest.go`, regenerate `sdk/python/fixingpoint/_generated.py` with `python3 sdk/python/scripts/generate_client.py`, and regenerate `ui/src/api/schema.d.ts` with `npm run gen:api` in `ui`. The exact code is in `contracts/changes/CON-22.md`.

## [2026-11-10] ingest | IMG-07 The agent session gate in the image boot test

The job "Build, boot, and run" of `image.yml` failed twice on 2026-11-10 (jobs 129666780207 and 129934010691) and passed on rerun. We found the cause in the VM journals of the failing jobs and described it in the section The agent session gate of [Image](../Image.md). The controller marks the agent online when it reads the open message of a session, but it sends nothing more until it has a command or a heartbeat to answer. The agent waits for the first frame of the response before it heartbeats, so an idle session has no heartbeat. The controller ends it 5 to 6 s later, and the agent dials again. A command that reaches an unopened session in the last second before that end finds an agent that already counted five seconds of silence, and the agent drops the session, so the run fails in `prepare` with `agent session lost`. Both failed jobs ran on KVM, so a slow guest and a clock step do not explain it.

We changed `image/` only. `image/tests/vm-run.sh` gets a gate that starts the first command on a session that the agent opened and held for 3 s, or that the controller registered at most 2 s ago, and that fails when there is none. `image/boot-test.sh` gets `FPS_TEST_REPEAT` (boots in a row, stop at the first failure) and `FPS_TEST_NEGATIVE=agent-unreachable` (one more boot with the agent pointed at the loopback, which must fail at the agent checks). `image/tests/session-gate-test.sh` replays the journals of the failed job and `image/tests/boot-loop-test.sh` tests the loop and the negative boot with a fake boot. Both run in `make test-img`.

### Shared page notes

- [Controller](../Controller.md): the cause belongs to `controller/internal/agents/service.go`. `Manager.Session` should call `stream.SendHeader(metadata.MD{})` right after `m.open` returns, so that a client that waits for the response headers (the Rust agent, through tonic) opens its session at once and starts its heartbeats. A regression test needs a client that waits for the headers before it sends a heartbeat; the Go client of `fakeagent` does not wait, and the tonic fake of `engine/fps-agent/tests/session.rs` receives the headers when its handler returns, so neither saw the gap. Until that change, an idle agent session ends every 5 to 6 s, and `GET /v1/agents` shows `online` for a session that carries no heartbeat.
- [Agent](../Agent.md): the agent could also heartbeat while it waits for the response headers, which makes it independent of the controller. `session()` in `engine/fps-agent/src/session.rs` sends the first heartbeat only after `client.session(...)` returned.
- [Testing](../Testing.md): the boot test has two new settings, `FPS_TEST_REPEAT` and `FPS_TEST_NEGATIVE`, and one new check in the HTTP and DNS run (`run: the agent local has a session that takes the first command`).
- Coordinator, outside the catalog paths of IMG-07: (1) `mk/img.mk` lists scripts by name in `IMG_SHELL_FILES`, so `make lint-img` does not ShellCheck `image/tests/session-gate-test.sh` and `image/tests/boot-loop-test.sh` until they are added. Both pass `shellcheck -x`. (2) To run the loop in CI, add the two variables to `env:` of the step "Boot the all-in-one role and run HTTP and DNS" in `.github/workflows/image.yml`: `FPS_TEST_REPEAT: "10"` and `FPS_TEST_NEGATIVE: agent-unreachable`. The step needs no other change, because the script writes `boot-N/` and `negative/` below `FPS_TEST_ARTIFACT_DIR`. The 10 boots take about 8 minutes on KVM, and the negative boot about 3 more. A repository variable can turn the loop on for pull requests only, for example `FPS_TEST_REPEAT: ${{ github.event_name == 'pull_request' && '10' || '1' }}`.

## [2026-11-10] ingest | MOD-13 SMB2 module

We added the manifest, three scenarios, and a fixture to the `smb2` module under `modules/smb2/`. The scenarios `browse`, `download`, and `upload` share one session setup (NEGOTIATE, a synthetic NTLMv2 SESSION_SETUP exchange, TREE_CONNECT) and one teardown. `browse` lists the root directory and a subdirectory with QUERY_DIRECTORY, `download` reads a file in READ requests, and `upload` creates a file and writes it in WRITE requests. The sizes of the file and of the requests are variables. A flow has no arithmetic, so the length of the last request is a variable of its own, `tail_size` or `upload_tail`, and the README gives the rule that ties it to the file size. The evidence is `docs/handoff/MOD-13.md`. `native/tests/scenarios.rs` runs both sides of every scenario through the interpreter and checks the commands, the ids, the NTLM fields, the listings, and the sizes of every READ and WRITE for four download sizes and three upload sizes, for SMB 3.1.1, and for the parameter schema of the manifest. Golden transcripts hold the bytes of the three scenarios. `fixtures/smb2.pcapng` holds 18 sessions that `capture.sh` records in the QA-01 harness with a source port of its own per session (MOD-21). nDPI 4.2.0 classifies 18 of 18 as `NetBIOS.SMBv23` (ratio 1.0), and tshark 4.2.2 reports no parser error. The `realism` workflow of the pull request recorded a fresh capture with nDPI 4.14.0, tshark 4.2.2, and Zeek 9.0.1 and got the same result, 18 of 18 and no parser error from tshark or Zeek. We described the module in [Modules](Modules#the-smb2-module) and in `modules/smb2/README.md`.

### Shared page notes

- nDPI and the transport header: the 4 octet header of direct TCP is a zero octet and a 3 octet length, which is also the NetBIOS session header of a session message. nDPI needs nothing else, and it classifies SMB only on port 445: the same scenarios on port 4450 are `Unknown` in nDPI 4.2.0. nDPI 4.2.0 names the protocol `NetBIOS.SMBv23`, so `fixtures/expected.yaml` accepts `SMBv23` and `SMB`, and the manifest lists both. The sandbox has nDPI 4.2.0 only, but the `realism` workflow of the pull request measured nDPI 4.14.0 on a fresh capture: 18 of 18 sessions are `NetBIOS.SMBv23` there too.
- Zeek: the catalog entry asks for no Zeek check, and Zeek is not installed in the sandbox. The `realism` workflow scored a fresh capture with `tshark,zeek` (Zeek 9.0.1) and found no parser error, so the module job below scores the committed capture with Zeek as well.
- The manifest validator (`tools/contracts/validate.py`) limits a function summary to 200 characters, and thirteen summaries of the MOD-12 catalog exceeded it. We shortened them in `native/src/catalog.rs`, moved the list of body fields into the README, and regenerated the `functions` list of the manifest with `print_catalog`. A `set` value must be a string, so a counter starts as `"0"`.
- Cargo.lock: the crate gains the dev dependency `fps-backend-kernel` for the `fixture_peer` example, which is in the lock already, so only the dependency list of `fps-module-smb2` changes.
- `mk/mod-smb2.mk`: replace the file with the following. `lint-mod-smb2` validates the manifest and the scenarios through a directory of links, as `mod-imap.mk` does, but the module needs no link to the content module. `test-mod-smb2` scores the committed fixture when ndpiReader and tshark are installed. `e2e-mod-smb2` records a fresh capture.

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD smb2 module under modules/smb2/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # Scratch files go under the Cargo target directory, which Git ignores.
  MOD_SMB2_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-smb2

  # validate.py treats each directory under --modules as a module, so the target
  # validates the module through a parent directory that holds only a link.
  LINT_TARGETS += lint-mod-smb2
  lint-mod-smb2:
  	mkdir -p $(MOD_SMB2_OUT)/modules
  	ln -sfn $(CURDIR)/modules/smb2 $(MOD_SMB2_OUT)/modules/smb2
  	$(PYTHON) tools/contracts/validate.py --modules $(MOD_SMB2_OUT)/modules --tests --no-openapi

  # The tests of the native crate, then the realism score of the committed
  # fixture, which needs ndpiReader and tshark. The crate tests skip the tshark
  # parts without tshark.
  TEST_TARGETS += test-mod-smb2
  test-mod-smb2:
  	$(CARGO) test -p fps-module-smb2
  	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
  	  mkdir -p $(MOD_SMB2_OUT); \
  	  echo "$(PYTHON) -m realism score --pcap modules/smb2/fixtures/smb2.pcapng --labels modules/smb2/fixtures/expected.yaml --parsers tshark"; \
  	  $(PYTHON) -m realism score --pcap modules/smb2/fixtures/smb2.pcapng \
  	    --labels modules/smb2/fixtures/expected.yaml --parsers tshark \
  	    --output $(MOD_SMB2_OUT)/fixture.report.json; \
  	else \
  	  echo "test-mod-smb2 skipped the fixture score because ndpiReader or tshark is not installed"; \
  	fi

  # The 60 s fuzz test of the message readers and the template functions. It is
  # ignored in the normal test run.
  fuzz-mod-smb2:
  	$(CARGO) test -p fps-module-smb2 --release --test fuzz -- --ignored fuzz_60s --nocapture

  # Records a fresh capture in the QA-01 harness and scores it. It needs root,
  # so make test leaves it out, and it never overwrites the committed fixture.
  E2E_TARGETS += e2e-mod-smb2
  e2e-mod-smb2:
  	modules/smb2/fixtures/capture.sh $(MOD_SMB2_OUT)/capture

  .PHONY: lint-mod-smb2 test-mod-smb2 fuzz-mod-smb2 e2e-mod-smb2
  ```

- `.github/workflows/mod-smb2.yml`: add a `module` job, the path filters it needs, and the `GOWORK` variable that the other module workflows set. In `on.push.paths` and `on.pull_request.paths` add `realism/**`, `tools/contracts/**`, and `contracts/schemas/**`. Add under `permissions`:

  ```yaml
  env:
    GOWORK: "off"
  ```

  and add this job beside `tshark` and `fuzz`:

  ```yaml
    module:
      runs-on: ubuntu-24.04
      timeout-minutes: 25
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: "3.12"
        - name: Install nDPI, tshark, and Zeek, which the checks call out of process
          run: realism/ci/install-tools.sh
        - run: python -m pip install -r tools/contracts/requirements.txt
        - run: make lint-mod-smb2 PYTHON=python
        - name: Score the committed fixture
          run: |
            python -m realism score --pcap modules/smb2/fixtures/smb2.pcapng \
              --labels modules/smb2/fixtures/expected.yaml --parsers tshark,zeek --output report.json
            python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
  ```

  The `tshark` job of the workflow keeps `FPS_REQUIRE_CAPTURE_TOOLS=1` and runs `--test tshark` only. The new test `fixture` also needs ndpiReader and PyYAML, so it skips itself there, and the `module` job covers the same score with Zeek.
- Agent registry: AGT-19 adds `fps-module-smb2` to `engine/fps-agent`, as the log entry of MOD-12 describes. The scenarios call only `smb2.*` functions and the built-ins `fill` and `rand_int`, so they need no other module.
- [Testing](Testing): the realism score of a module fixture is `python3 -m realism score --pcap FIXTURE --labels expected.yaml --parsers tshark`, and `native/tests/fixture.rs` of this module runs it from `cargo test` with the same skip rule as the tshark test (`FPS_REQUIRE_CAPTURE_TOOLS=1` makes a missing tool a failure).
- Worker brief: the sandbox has tshark 4.2.2, ndpiReader 4.2.0, tcpdump, and root, so the namespace harness and `capture.sh` ran here. Zeek and `cargo deny` are not installed.

## [2026-11-10] ingest | RLM-13 Mix accuracy from the classifier as metric series

The mix accuracy check of the realism runner now fills `metrics` with the catalog gauges `mix.share_pct`, `mix.abs_error_pp`, and `mix.max_abs_error_pp` for what the classifier saw in the capture, with `source` `classifier` and the classifier label (`ndpi`), validated against metric catalog 0.4.0 (CON-20). `mix.share_pct` and `mix.abs_error_pp` have one series per application of the mix, and `mix.max_abs_error_pp` has one for the run. The catalog gives the series no label for the basis, so a report carries one basis, which the new field `metrics_basis` names: `profile.basis` of the test configuration, or the only basis that ran, and `null` with an empty `metrics` when the weights come from the labels and both bases ran. The row `(unmatched)` is no application and has no series. The report format is 0.10.0 (additive: the series, `metrics_basis`, and the `rest_report` form).

The check also reads the `RunReport` of the REST API (CON-21) as a run report file. Its `scenarios` list has the application and the scenario apart, so the check joins them as `<application>/<scenario>`, takes `sessions_attempted` as the sessions and `bytes_tx` plus `bytes_rx` as the bytes, and gives the same result as the file table form of CTL-38 (`scenario` as `application/scenario`, `sessions`, `bytes`). A report without `scenarios` (a controller before API 0.9.0) is refused with that explanation, and an empty list counts nothing and fails.

Evidence: `realism/tests/fixtures/mix/` holds a committed capture of 8 HTTP sessions and 2 lookups, its labels, a test configuration of 75 and 25 percent, and the run report in both forms. `tests/test_mix.py` asserts the literal series (80 and 20 percent, errors 5.0 and a maximum of 5.0 by sessions, 73.202614 and 26.797386 percent with 1.797386 by bytes), validates the entry against the report schema and its labels and types against catalog 0.4.0, and shows that a series without `source`, with `source` `metrics`, or with another label is refused. The same series came out of a real nDPI 4.2.0 run on the fixture.

### Shared page notes

- [Realism](../Realism.md): RLM-13 edited the sections on the report format and the mix accuracy check itself (series, `metrics_basis`, the REST report form, version 0.10.0).
- Coordinator: the root `.gitignore` ignores `*.pcapng` except under `modules/*/fixtures/` and `contracts/examples/**/fixtures/`, so the fixture `realism/tests/fixtures/mix/mix.pcapng` is committed with `git add -f`. Add `!realism/tests/fixtures/**/*.pcapng` so a later change to it is not dropped by accident.
- CON-22 (the upload of a realism report to the controller): the mix series are in `checks[].metrics` of the report with `source` `classifier`, and need no other handling than the existing metrics. The controller can map them to the `mix.` gauges of the application view.
- [Testing](../Testing.md): `realism/tests/test_mix.py` gained a test that runs the real ndpiReader on the committed fixture and skips without it.

## [2026-11-10] ingest | CTL-39 Scenario totals and realism results in the REST report

`Report.API` now fills the parts that CON-21 added to the REST report. `RunReport.scenarios` carries one entry per application and scenario with the three session counts and both byte directions of the client side, built from the same rows as the CTL-38 table, so the entries add up to `run.summary`. `CriterionResult.where` carries the label filter of each criterion as the configuration states it. `RunReport.realism` stays an empty list, but `Report` has a `Realism` field that `Report.API` maps, so the package that stores realism results (CON-22 and its controller follow up) only has to set it. The file form of the report keeps the CTL-38 table under `scenarios`. We updated the [Controller](../Controller.md) page, and we repaired its heading `Metrics in the binary`, which CTL-38 had merged with a sentence of its own.

### Shared page notes

- [Web UI](../Web-UI.md): the report and comparison views (UI-05 follow up) can read `scenarios` and `where` from the live controller, and `realism` stays empty until the realism delivery package lands.
- [Realism](../Realism.md): `Report.Realism` in `controller/internal/report` is where a delivered realism report becomes `RunReport.realism`. The mix check keeps reading the table form of the file report, and can also read `scenarios` of the REST report (RLM-13).
- Coordinator: the binary wires `report.NewAPI(c.Evaluator, c.Runs, nil)` in `controller/internal/wiring/controller.go`, so a controller without the aggregator as totals source sends an empty `scenarios`. The `cmd/fps-controller` wiring that passes the aggregator gives the real tables.

## [2026-11-10] ingest | TRN-16 Per profile captures scored with the transport check

`engine/fps-backend-kernel/tests/netns/profiles.sh` now scores the client capture of each OS profile with `python3 -m realism score --os-profile NAME --client-hops 0 --server-hops 1`, strict for linux6 and not strict for windows11 and macos14 (their option order, and for macos14 the SYN window, stay in the report as deviations with `enforced: false`). The test reads the `transport_behavior` entry of the report and not the exit code, because the conformance check of the runner always runs and fails on the probe's protocol, which nDPI reports as Unknown. An entry that is missing counts as a failure.

A capture recorded with the wrong profile fails. After the baseline session the test scores each capture with the next profile of its list and the baseline capture as linux6, and each of these scores must give a failed `transport_behavior` entry. The sandbox ran as root with working namespaces, so the whole test ran here: all three profiles pass (windows11 and macos14 not strict, linux6 strict), the four wrong profile scores fail, and with `ttl: 64` written into `windows11.yaml` the windows11 capture fails with `the profile expects 64, the capture shows 128` (the file was restored). The reports are copied to `FPS_KEEP_CAPTURES` next to the captures, so the artifact of the `capture` job holds them.

Finding, the window scale 10 of the harness fixtures: a new network namespace copies `net.ipv4.tcp_rmem` of the host, which is `4096 131072 33554432` here, and the scale is the number of halvings that bring the limit under 65536, which is 10 for 33554432 and 7 for the 6291456 of linux6. A fresh harness without a profile gives 10 in the SYN and the SYN-ACK (measured). It is the inherited `tcp_rmem` and not `net.core.rmem_max` (4194304 here, below the profile limit). Sessions of the capture test are not affected, because `profiles.sh` writes the profile `tcp_rmem` in both namespaces first. The fixtures stay as they are, and `realism/examples/transport.labels.yaml` keeps `expect: {window_scale: 10}` for them. A side finding: the baseline session of `profiles.sh` runs after macos14 and so keeps its `tcp_rmem` maximum of 4194304, which gives window scale 7, not the 10 of an unconfigured namespace. The test checks only TTL and MSS there, so nothing breaks.

### Shared page notes

- [trn.yml workflow](https://github.com/alrawi/FixingPointSystem/blob/main/.github/workflows/trn.yml) (coordinator file): the `capture` job needs ndpiReader and PyYAML, and nothing else, because the test calls `python3 -m realism` from the repository root (no `pip install ./realism`, no tshark, no Zeek; the runner stdlib only, and the labels file is JSON). Change the install step of that job to:

  ```yaml
      - name: Install the harness tools
        run: tools/ci/apt-install.sh iproute2 tcpdump ethtool libndpi-bin python3-yaml
  ```

  The step runs through `tools/ci/apt-install.sh`, so no bare apt-get. Ubuntu ships nDPI 4.2.0 as `libndpi-bin`, and that is enough, because the test ignores the conformance verdict. `sudo make e2e-trn` uses the system `python3`, where `python3-yaml` is the module that the profile files need, so do not add a `pip install` or `setup-python` for it. The `paths:` filters of the workflow already include `engine/fps-backend-kernel/**`, so the job runs for this change; the filters need `realism/**` if the coordinator wants the capture job to run when the runner changes (optional).
- [Testing](Testing): none. [Home](Home) and [Implementation Plan](Implementation-Plan): none. [Transport](Transport) is updated (section "Scoring with the transport check").
- [Realism](Realism): the statement of RLM-09 that the namespaces allow a larger receive buffer than the profile holds is right, but the cause is the inherited `tcp_rmem`, not `net.core.rmem_max`. A sentence there can say so.

## [2026-11-10] ingest | AGT-19 SMB2 in the agent

The agent registry now holds `smb2` (MOD-12 and MOD-13). `fps_module_smb2::Smb2` is a unit value without state, so the registry line is `stateless!(fps_module_smb2, Smb2),` and `engine/fps-agent/Cargo.toml` depends on `modules/smb2/native`. The unit test `the_registry_covers_every_first_party_module` lists `smb2`, and `registered_with_manifest` finds `modules/smb2/manifest.yaml`, so the manifest tests and the resolution test of every function cover the module. `controller_e2e.sh` installs the module tree (with its fixtures) and runs `smb2/download` and `smb2/upload` under the real controller, one run each. Each run must pass its verdict and count succeeded sessions of the application `smb2`. The runs use the server ports 18687 and 18688, because the script runs without root and a bind to port 445 needs a privilege, and nDPI classifies SMB only on 445, but the script checks sessions and not the classification. The evidence is `docs/handoff/AGT-19.md`.

### Shared page notes

- [Testing](Testing): `make test-agt-controller` now also needs the `smb2` module tree and two more runs of three seconds each. It needs Go, so the check runs in CI.

## [2026-11-10] plan | Batch 26 merged

The coordinator merged:
- RLM-13 in PR #414, MOD-13 in PR #416, IMG-07 in PR #415 and AGT-18 in PR #418.
- CTL-39 in PR #411, after one rerun of the gate job (a single http1 parser error, QA-09).
- TRN-16 in PR #413. On its branch the coordinator added `libndpi-bin` and `python3-yaml` to the `capture` job of trn.yml and `realism/**` to its path filters.
- MOD-14 in PR #417, after merging main into its branch (Modules page rows).
- CON-22 in PR #412, which the owner approved on 2026-11-10. On its branch the coordinator also:
  - set APIVersion to 0.10.0;
  - regenerated `controller/internal/api`, the UI types and the Python SDK;
  - added `AttachRealismReport` stubs to `api.Unimplemented` and the wiring `pending` type, and listed it in the pending operations of the wiring test;
  - mapped `Agent.reserved_by` in `agents.ToAPI`, with a REST test assertion.

What the workers found:
- The image boot flake is a controller handshake gap. The controller sends nothing on an idle session and the agent waits for the first response frame, so a command sent 5 s after the session began fails. IMG-07 gates the boot test on a stable session; the controller fix is CTL-40.
- The run_control capture flake counted sessions open at the capture stop as dropped (ENG-27). The ftp loss came from seeded `rand_int` data ports that repeat across concurrent instances (ENG-26).
- The window scale 10 of the harness fixtures comes from the host's `net.ipv4.tcp_rmem`, which new namespaces inherit.
- SIP with RTP cannot run through the agent until the runtime opens datagram sockets in multi flow instances (ENG-26, AGT-20).

We applied the shared page notes:
- `mk/mod-smb2.mk` is replaced, and mod-smb2.yml gains a `module` job that scores the fixture.
- The sip_rtp module gets `mk/mod-sip.mk` and `.github/workflows/mod-sip.yml`.
- image.yml boots three times and once with an unreachable controller on pull requests (`FPS_TEST_REPEAT`, `FPS_TEST_NEGATIVE`), and `mk/img.mk` lints the two new image test scripts.
- [Testing](../Testing.md) names the flake findings.
- [Home](../Home.md) has the batch 26 status line.

The catalog gains:
- CTL-40: the first response frame of an agent session.
- CTL-41: realism reports attached to a run.
- ENG-26: datagram flows in multi flow instances and data ports without repeats.
- AGT-20: SIP with RTP in the agent.
- ENG-27: dropped counts of a capture.
- RLM-15: packet inter arrival times inside a session.
- RLM-16: deliver the realism report to the controller.
- UI-09: reservation holders in the agents view.
- QA-09: the single http1 parser error of the Gate 1 run.

One question is open for the owner (CON-22): checks without metrics (parser errors, encryption, content, session structure, mix accuracy, transport behavior) add no RealismResult, so RunReport.realism does not show them.

### Shared page notes

None.

## [2026-11-10] ingest | CON-23 Catalog metrics for every realism check

We closed the gap that CON-22 found: of the eight check kinds of the realism report only `conformance` and `temporal` (and the classifier series of `mix_accuracy`) carried metrics, so a failing `parser_errors`, `encryption`, `content`, `session_structure`, or `transport_behavior` check added no `RealismResult`. The owner approved the change on 2026-11-10 and chose catalog metrics per check kind. Metric catalog 0.5.0 adds seven gauges: `realism.check_failures` (every check carries one, 0 exactly when the check passed), `realism.parser_errors`, `realism.decrypted_ratio`, `realism.ja4_match_ratio`, `realism.duplicate_ratio`, `realism.structure_failures`, and `realism.transport_deviations`. The new labels are `check` and `parser`, and `property` gains the transport fields. The entry `contracts/changes/CON-23.md` extends the mapping of CON-22 with a target and a rule for `passed` for every metric (the `mix.` series included), and `contracts/examples/realism/check-metrics.yaml` holds a passing and a failing case for each kind. The report schema lives under `realism/`, so the entry holds its exact change as a patch for the runner package. We updated [Contracts](../Contracts.md) and `contracts/README.md`.

### Shared page notes

- [Realism](../Realism.md): the report format moves to 0.11.0 in the follow up RLM package, which emits the series of every check, applies `contracts/changes/CON-23-realism-report-schema.patch` in the same change (the realism tests validate each report against the schema), and drops the TODO comments of issue #89. The check sections can then list their series.
- [Controller](../Controller.md): the REST report section can cite the mapping table of CON-23 once CTL-41 serves `attachRealismReport`. CTL-41 embeds the patched schema and reads `contracts/examples/realism/check-metrics.yaml` as test literals.
- Coordinator, outside the catalog paths of CON-23: `cp contracts/metrics/catalog.yaml controller/internal/metrics/catalog.yaml`, change the version pin to 0.5.0 in `tools/contracts/test_contracts.py` and `realism/tests/test_mix.py`, add the seven metrics, the two labels, and the `property` values to `engine/fps-stats/src/catalog.rs` (and raise the length in `engine/fps-stats/tests/catalog.rs` from 48 to 55), and regenerate `controller/internal/api/api.gen.go`, `sdk/python/fixingpoint/_generated.py`, and `ui/src/api/schema.d.ts` for the two OpenAPI descriptions. The exact changes are in `contracts/changes/CON-23.md`.

## [2026-11-10] ingest | CTL-40 The first response frame of an agent session

`Manager.Session` in `controller/internal/agents/service.go` now sends the response headers as soon as `m.open` returns, through the new method `session.sendHeader` (`stream.SendHeader(metadata.MD{})`). Before, Go's gRPC server sent them with the first message, so an idle session sent nothing, and the agent, which waits for the headers before it heartbeats, never heartbeated. The controller's sweep ended every idle session 5 to 6 s after it began, which is the cause that IMG-07 found in the journals of two failed boot tests. A command can send the first message before `sendHeader` runs. `session` therefore records that the headers went out (`headerSent`, under the send lock), and `sendHeader` does nothing then, because a second header write is an error. A failed header write detaches the session with the reason `stream closed`.

The regression test `TestIdleSessionSendsHeadersAtOnce` in `controller/internal/agents/headers_test.go` has a client that waits for the response headers before it heartbeats, as tonic does. It holds an idle session open for three heartbeat timeouts. The test commit went to the pull request alone first, and the job `test` of the workflow `ctl` failed on the old code with `the controller sent no response headers within 2 s of the open message ... Sweep after one heartbeat timeout ended [agent-h]` (run 42916193523, job 130179128966). The fix commit follows it.

After this change the session gate of `image/tests/vm-run.sh` (IMG-07) finds a `stable` session on the first try: the agent opens every session at once, heartbeats from the first second, and holds it for the 3 s that the gate asks for. The gate stays as a guard against a controller that regresses.

### Shared page notes

- [Controller](../Controller.md): the section "First response frame of a session" under "Agent manager" is in this pull request, and the CTL-40 work package owns it. Nothing else changes.
- [Agent](../Agent.md): the agent can still heartbeat while it waits for the response headers, as the IMG-07 note says. This is the agent's own change and not part of CTL-40.
- [Image](../Image.md): after the merge, the text of "The agent session gate" can say that the controller sends the headers at once (CTL-40) and that the gate now only guards against a regression. IMG-07 owns that page.

## [2026-11-10] ingest | UI-08 Scenario table, criterion filters, and realism results in the report views

The report view shows the scenario table of `RunReport.scenarios`, with the counts and the failed ratio of each application and scenario. The comparison view puts the scenarios of two runs side by side, pairs them by application and scenario name, and ends each row with the change of the failed ratio. Criteria now pair by metric, operator, value, and `where`, so two criteria that differ only in their label filter are two rows in both views, and the label of a criterion ends in `where application=dns`. Realism results pair by `metric` and `labels` and by property when a result has no metric, and both views show a Labels column. A report without `scenarios` (a controller older than 0.9.0) shows a sentence in place of the table.

The mock serves `scenarios` (the counts of an application divide among its scenarios by weight, so the rows add up to the run summary), `where` on criteria (evaluated over the scenarios of one application for the filter `application`), and `metric` and `labels` on the realism results. `mock/runs.test.ts` validates the new fields against the OpenAPI document with Ajv. Component tests with literal values cover a report with scenarios, two criteria that differ only in `where`, a comparison of those, and a scenario that only one run has. axe scans all of them. No dependency was added. We described the change in [Web UI](Web-UI).

### Shared page notes

- Testing: no change. The new cases run inside `make test-ui` (`ui/src/pages/Reports.test.tsx`, `ui/src/reports/compare.test.ts`, `ui/mock/runs.test.ts`).
- Contracts: no change. The REST 0.10.0 fields were enough.
- Implementation Plan: UI-08 is done once merged. UI-09 (reservations in the agents view) is untouched.

## [2026-11-10] ingest | RLM-14 Message counts in the decrypted view

The realism runner has a ninth check, `messages`, and the report format is 0.11.0. The labels file gained an optional `messages` section: a list of rules, each with a `protocol` (`http1`, `http2`, `smtp`, or `imap`), the match fields of a session rule, and `expect` with the counts that every selected session must show. `requests` and `responses` are for HTTP, `messages` (RFC 5322 messages), `commands` by name, and `replies` by SMTP code or IMAP status are for SMTP and IMAP, and a count is a number or a range with `min` and `max`. tshark reads the counts from the capture, or from the decrypted view when `python3 -m realism decrypted` runs the check, one run for each protocol. A session outside its range fails with a named reason such as `missing smtp message: found 0, expected 1`, and so does a rule that matches no TCP session and a missing tshark. `decrypted` prints the first five reasons under `messages:`.

This brings back what MOD-22 dropped with the module copies of `decrypted_check.py`: the request and response counts of http1 and http2 inside TLS, the SMTP command and reply sequence with its message, and the IMAP command sequence with its `BODY[]` literals. The four example labels in `realism/examples/decrypted/` carry the literal counts of the committed fixtures: http1 one request and response on the ports 8443 and 8445 and four on 8444 and 8446 (200 of each in 80 sessions), http2 seven on 8443 and two on 8444 (180 of each in 40 sessions), smtp per session two EHLO, one AUTH, MAIL, DATA, and QUIT, two RCPT, six replies 250, one each of 220, 235, 354, and 221, and one message, and imap per session one CAPABILITY, LOGIN, SELECT, and LOGOUT, three FETCH, seven replies OK, and two messages (the 16 literals in 8 sessions). `tests/test_messages.py` runs them with the real tshark 4.2.2 on the committed fixtures, which pass, and on the same views with one session cut in half, which fail with `missing` reasons, and it needs no nDPI.

Not brought back, because they are not message counts and stay with the modules: the Zeek `conn.log` check of the imap view and the Zeek message check of the smtp view (`modules/smtp/fixtures/zeek_check.py`).

Findings: the labels file stays at `version: 1`, because every section is optional and the new one changes no other, as for the sections of RLM-04 to RLM-09. The count of a message is the occurrence of the tshark field `imf.from`, which RFC 5322 requires, and not `imf.message_id`, which the old script used. An HTTP/2 interim response (1xx) would count as a response. The sandbox has nDPI 4.2.0, so the http2 view fails the conformance check here (no HTTP/2 in nDPI before 4.14), while its `messages` check passes; CI has 4.14.

### Shared page notes

- [Testing](Testing): the realism row says that generated traffic passes "the eight realism checks", and the runner has nine now. The optional tests of the realism runner list gained `realism/tests/test_messages.py`, which needs tshark and no other tool.
- Consumers that pin the report format 0.10.0 need the bump to 0.11.0 (the `messages` entry, `metrics` empty). `contracts/` has no schema for the entry, and CON-23 is independent of this package, so the catalog still has no metric for message counts (`TODO` in `realism/messages.py`, like the parser error and encryption checks).
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. [Realism](Realism) is updated.

## [2026-11-10] ingest | CTL-41 Realism reports attached to a run

`PUT /v1/runs/{id}/realism` (`attachRealismReport`) is served by `report.API` and left the pending operations of the wiring test. It answers 404 for an unknown run, 409 for a run that has not ended, 415 for a content type other than `application/json`, 413 above 4 MiB, 400 for a body that is not one JSON document, and 422 with JSON Pointer findings when the document breaks `realism/schema/realism-report.schema.json` (an embedded byte copy that a test compares with the source), repeats a `metric` and `labels` pair, or holds a value that a 32 bit float cannot show. A valid report replaces the earlier one as a whole, a refused one leaves it, and the answer says `replaced`. `report.MapRealism` turns each metric of each check into a `RealismResult` by the mapping of CON-22 (conformance threshold and application outcome, KS alpha and comparison status, and `check passed` with the outcome of the check for every other metric, which covers the metrics of CON-23 without a change). `GetRunReport` fills `RunReport.realism` from the store, and the HTML report shows the same rows. We updated the [Controller](../Controller.md) page.

### Shared page notes

- [Contracts](../Contracts.md) and [Realism](../Realism.md): delivery is live in the controller, so the runner follow up (RLM-16, `--attach URL --run ID`) can call it. A report scored again with other labels replaces the first.
- [Web UI](../Web-UI.md): the report views read `realism` from the live controller now. A failing check without a metric (`parser_errors`, `encryption`, and the others until CON-23) still adds no row, so a passing realism table does not mean that every check passed.
- Coordinator: the controller keeps the reports in memory (`report.MemoryRealism`), as the orchestrator keeps its runs, so a restart drops both. `ReportHandler` in `controller/internal/wiring/server.go` now also requires `AttachRealismReport`, so one handler serves the report and the realism of a run, and `Controller.SetReport` swaps both together. The `cmd/fps-controller` call `ctl.SetReport(report.NewAPI(...))` needs no change.
- Coordinator: Go does not build in the worker sandbox, so CI was the first build of this package.

## [2026-11-10] ingest | ENG-26 Datagram flows in instances and shared data ports

The instance runner of `fps-runtime` now opens UDP flows, and two concurrent instances that draw the same data port both succeed. The runtime tests run `call_pcmu` of the sip_rtp module, a SIP dialog with a spawned RTP flow, through a client runtime and a server runtime over loopback: four calls in one second, eight succeeded sessions on each side, 20 RTP packets of 172 bytes each way per call in the capture, and one 5-tuple per flow. A second test makes six calls draw the same RTP port, and all of them succeed.

The datagram opener follows `fixture_peer`. The client dials every flow with `Connector::connect_datagram`, which binds a socket of its own with a source port from the configured range. A server worker whose entry flow is UDP binds UDP sockets and starts one instance for the first datagram of each peer. Every other server flow waits on the port that its program renders, which is bound when the flow starts and released when the last session of the port ends. All sessions of a port share one socket, and a task per port sorts the datagrams by their source address, because several instances of a worker run at once and a socket that each session reads for itself would let them steal each other's datagrams.

The data port fix keeps the listener and does not change the draws. The draw is `rand_int`, a core function of `fps-flow`, and the client renders the same value from its own generator, so the runtime cannot move a port on one side without breaking the other. Every port is now served by one listener or socket for as long as any instance waits on it, and each incoming session goes to the waiter that expects the host it came from. An instance expects the host of its entry session, because all its flows dial from one source address. The new test with eight `mixed_session` instances on one data port failed in two of three runs on the code before this package (27 or 28 of 32 sessions) and passed in five of five runs after it.

The limit of the match is a shared source host. Two concurrent instances whose clients dial from the same host cannot be told apart by the runtime, and the older waiter takes the first session. A client pool with more hosts than concurrent sessions avoids it, and that is what the default selector gives. A datagram from a peer whose session already ended opens a new session, as in the kernel backend, so a late datagram of a finished call starts an instance on a UDP entry port that fails and ends.

### Shared page notes

- AGT-20 (`engine/fps-agent/`): `check_flows` in `assemble.rs` can now allow a UDP flow among several. The runtime refuses only a spawned entry flow. A server worker whose entry flow is UDP reports its bound UDP addresses in `listen_addrs`, so the agent reads the SIP port from there as it reads a TCP port. The registry has to give every flow side its own `SipRtp`, which `FlowRef::functions` already does, because the runtime calls the factory once per flow side. The port override of `ClientConfig::port` replaces the port of the entry connect only.
- `Cargo.lock`: `fps-runtime` gets the dev-dependency `fps-module-sip-rtp`, one line in the lock file, and no new third party package.
- `RuntimeError::ListenDatagram` is a new variant of a public enum. Nothing outside the crate matches on `RuntimeError`.
- Testing page: `tests/datagrams.rs` binds loopback addresses of its own (`127.80.0.0/16` to `127.85.0.0/16`) and needs no namespace or root.

## [2026-11-10] ingest | ENG-27 Dropped counts of a capture

`fps-capture` counted two different events in `sessions_dropped_queue`: a session that ended while the writer queue was full (`TrySendError::Full`), and a session that ended after the writer had gone, which is every session still open when `Capture::stop` ran (`TrySendError::Disconnected`). AGT-18 showed that the second one made `run_control` flaky.

`CaptureStats` now has `sessions_dropped_overflow` for the first and `sessions_cut_at_stop` for the second. `sessions_dropped_queue` stays, as the sum of the two, because `engine/fps-agent` adds it to `sessions_dropped_oversize` for `StopCaptureResult.dropped` and that crate is outside this package. The writer also counts the sessions that were queued behind the stop job in `sessions_cut_at_stop`, where it dropped them uncounted before. A session that is queued in the instant between that drain and the end of the writer thread is still not counted. `Capture::stop` returns its counters before open sessions end, so a caller reads `Capture::stats` after them to see `sessions_cut_at_stop`.

Tests with literal values: a queue of 2 that nobody reads gives 3 overflow drops of 5 sessions and none cut (unit test), 3 sessions open at the stop give 3 cut and no overflow with the 2 earlier sessions written (component test), and the existing 500 session burst asserts that every session is written or an overflow drop.

### Shared page notes

- Contract follow-up (needs a CON package and the owner): `StopCaptureResult.dropped` (`contracts/proto/fps/agent/v1/agent.proto`, "the number of packets that the capture missed") and `dropped` of `CaptureFile` (OpenAPI) still carry overflow plus oversize plus cut at the stop, and they count sessions, not packets. To expose the split, a contract change would add fields, for example `dropped_overflow` and `cut_at_stop`, or narrow `dropped` to loss of the writer, and a follow-up in `engine/fps-agent/src/control.rs` would then read `sessions_dropped_overflow + sessions_dropped_oversize` and `sessions_cut_at_stop` apart. Until then the agent could stop a capture at rest, as `run_control` does since AGT-18.

## [2026-11-10] ingest | QA-09 Parser findings of the Gate 1 run and the reused 5-tuple rule

The Gate 1 suite now keeps the findings of the parser error check as files in OUT (`parser-findings.json`, `.csv`, and `.pcapng` with the frames of the sessions that carry a finding), plus `tcpdump.log` and `capture_dropped` in `context.json`. `FPS_GATE1_REPEAT=N` runs the suite N times in a row (`OUT/run-N`, stops at the first failure, `repeat.json`). `prove-corruption.sh` runs after `prove-threshold.sh` and shows that a capture with a corrupted chunk size in one HTTP response still fails the gate.

Cause. The artifacts of the two failed runs (MOD-12 push, first attempt of CTL-39) could not be read from the sandbox, so the cause was first inferred and then confirmed by the first CI run of this branch. Both failed runs had fewer `http1` sessions in the capture than the agent attempted (1337 and 1339 of 1340). A session that the capture stop cuts is still a session of the capture, so this is not a boundary cut. Two connections with one 5-tuple form one session of the realism runner, and `http1/single_fetch` lets the server close first, so the server holds the old connection in TIME_WAIT and the client kernel may pick the same source port again. In the last 86 CI runs 16 had merged `http1` sessions, both failures were among them, and none of the 70 others had a finding. Locally tshark 4.2.2 reported nothing in 24 runs with the real agents and in one capture with 259 reused sessions. The first CI run of the branch (42921139910, 1338 of 1340) wrote one finding to `parser-findings.json`: the Zeek weird `premature_connection_reuse` in a session with two connections, which is the finding that failed the earlier runs. The gate does not count that weird in sessions with more than one TCP connection, and every other finding still fails it.

### Shared page notes

- [qa-gate1.yml workflow](https://github.com/alrawi/FixingPointSystem/blob/main/.github/workflows/qa-gate1.yml) (coordinator file): to run the suite 10 times in a row, change the step "Gate 1 suite and negative proof as root" to `sudo env "PATH=/opt/zeek/bin:$PATH" FPS_GATE1_REPEAT=10 make e2e-qa-gate1 QA_GATE1_OUT=gate1-out` (the `gate` job has `timeout-minutes: 45`, and a run takes about 1.5 minutes, so raise it to 60). The upload step already globs `*.json`, `*.csv`, `*.pcapng`, and `*.log` of `gate1-out`, so `parser-findings.*`, `tcpdump.log`, and `repeat.json` are uploaded; with a loop `gate1-out` holds the files of the first failing run.
- [Realism](Realism) and `realism/parsers.py` (RLM): `premature_connection_reuse` is a state weird of Zeek like `active_connection_reuse`. If the owner of the realism runner adds it to `ZEEK_STATE_WEIRDS`, the exclusion rule of the suite (`REUSE_WEIRDS` in `gate1_report.py`) can go.
- [Testing](Testing), [Home](Home), [Implementation Plan](Implementation-Plan): none. [Gates](Gates) is updated.

## [2026-11-10] ingest | CON-24 Capture drop counts in the agent protocol and the REST API

`StopCaptureResult.dropped` and `CaptureFile.dropped` counted sessions while the contract said packets, and each mixed sessions lost to a full writer queue, sessions that did not fit a ring file, and sessions open at the stop. The owner approved an additive change on 2026-11-10. `StopCaptureResult` gains the optional `dropped_overflow` (6), `dropped_oversize` (7), and `cut_at_stop` (8), `CaptureFile` gains the optional integers of the same names, and the text of `dropped` now says sessions and that it stays the sum. The protocol moves from 0.2.3 to 0.2.4 (patch number, because the controller admits agents by major and minor) and the REST API from 0.10.0 to 0.11.0. The entry `contracts/changes/CON-24.md` records the reasons, the compatibility, and the consumers. `validate.py`, `check_plans.py`, and the contract tests pass locally. `buf` and `oasdiff` are not installed in the sandbox, so `buf breaking` and `openapi-breaking` ran only in CI. The proto file compiles with `grpc_tools.protoc`.

### Follow up outside contracts/ (coordinator)

The jobs of these paths stay red until the edits are in.

1. Agent protocol constant, Rust. `engine/fps-agent/src/capabilities.rs` line 31: `ENGINE_API` from `"0.2.3"` to `"0.2.4"`. `engine/fps-agent/tests/detect.rs` line 44: the same string. `engine/fps-agent/tests/contract.rs` reads the header of the proto file and fails on the old constant.
2. Rust proto build. `engine/fps-agent/build.rs` needs no change (protox compiles the proto file, and supports proto3 `optional`). The three fields appear as `Option<u64>` in `pb::StopCaptureResult`, so every struct literal of it needs them: `engine/fps-agent/src/session.rs` (about line 895) and any test helper that builds one.
3. Agent split. `engine/fps-agent/src/control.rs` (about line 604) passes `stats.sessions_dropped_queue + stats.sessions_dropped_oversize` to `assemble`. Change `Done` (about line 199) to carry `dropped_overflow`, `dropped_oversize`, and `cut_at_stop` from `stats.sessions_dropped_overflow`, `stats.sessions_dropped_oversize`, and `stats.sessions_cut_at_stop`, keep `dropped` as their sum, and set `dropped_overflow: Some(d.dropped_overflow)` and the two others in `session.rs`. Update the doc comment of `Done::dropped` (sessions, the sum). Read `Capture::stats` after the stop, as the ENG-27 entry says, so `cut_at_stop` is complete. Add to `tests/contract.rs` the field numbers 6, 7, and 8 and a round trip, and to `tests/run_control.rs` an assertion that `dropped` equals the three parts (a capture at rest reports `cut_at_stop == Some(0)`).
4. Generated Go code, agent protocol. Run the `regen-agentpb` workflow on the branch for `controller/internal/agents/agentpb`. The Go fields are `DroppedOverflow`, `DroppedOversize`, and `CutAtStop`, all `*uint64`.
5. Generated Go code, REST. Run `go generate ./internal/api` for `controller/internal/api/api.gen.go`. `api.CaptureFile` gains `DroppedOverflow`, `DroppedOversize`, and `CutAtStop` (`*int`).
6. REST version. `controller/internal/api/capabilities.go` line 19: `APIVersion` from `"0.10.0"` to `"0.11.0"`. `EngineAPIVersion` (`"0.2.0"`) and `DefaultEngineAPIs` stay, because the controller admits agents by major and minor.
7. Controller pass through. `controller/internal/captures/service.go`: add `DroppedOverflow`, `DroppedOversize`, and `CutAtStop` (`*uint64`) to `AgentFile` (about line 168), and copy them from the result at about line 503, next to `res.GetDropped()`, as `if res.DroppedOverflow != nil { v := *res.DroppedOverflow; f.DroppedOverflow = &v }` and the same for the two others. `controller/internal/captures/rest.go`, `fileToAPI` (about line 141): inside the `f.Started && f.Stopped` branch, set `out.DroppedOverflow`, `out.DroppedOversize`, and `out.CutAtStop` as `*int` conversions (with the same `//nolint:gosec` reason) only when the pointer is not nil, so an agent of 0.2.3 gives absent properties and not zeros. Leave `Dropped` as it is.
8. Controller tests and fake agent. `controller/internal/fakeagent/capture.go` (about line 189): let the fake fill the three fields and `Dropped` as their sum, for example from an option. `controller/internal/captures/stop_test.go` (about line 93): assert the pass through for a fake that sends the fields, and that the properties are absent for one that does not.
9. UI. `ui/src/api/schema.d.ts`: regenerate with `npm run gen:api` in `ui/`. No component reads `dropped` of a capture file.
10. SDK. `sdk/python/fixingpoint/_generated.py`: regenerate with `python3 sdk/python/scripts/generate_client.py`. The `CaptureFile` TypedDict gains the three keys.
11. CLI. No change. `cli/` has no code that reads a capture file.

### Shared page notes

- `docs/wiki/Contracts.md` carries the section "Capture drop counts" and the new versions in its file table (the table named OpenAPI 0.9.0, and now names 0.11.0).
- The `Contract follow-up` note of the ENG-27 entry is closed by this package once items 1 to 3 and 7 are applied.

## [2026-11-10] ingest | MOD-15 HLS video module

MOD-15 added the `hls` module under [`modules/hls`](https://github.com/alrawi/FixingPointSystem/tree/main/modules/hls). The crate `fps-module-hls` has eleven template functions: the master and media playlists (RFC 8216), MPEG-TS segments of the size that the bit rate and the segment duration give, the readers of a player (`playlist_uri`, `playlist_count`, `resolve`, `content_length`), the ladder walk (`rendition`, `next`), and `pace`. The module requires `http1` and takes the HTTP framing from `http1.request` and `http1.response`. The three scenarios are `vod_ladder` (one keepalive connection, port 8090), `vod_segments` (a playlist connection on 8091 that spawns one connection per segment on 8092), and `live_refresh` (port 8093).

Acceptance. The temporal check of the realism runner accepts the segment cadence: the 32 gaps between the segment sessions of `vod_segments` lie between 398.2 and 401.8 ms against a constant 400 ms with a tolerance of 40 ms. The runner compares session starts only, so gaps inside a keepalive connection and bytes need a check of their own, `fixtures/hls_check.py` (the `rtp_check.py` precedent). It reports a mean gap of 400.1 to 400.3 ms in all 7 playbacks and a bit rate within 0.5% of the configured one (375327 against 373333 bit/s for `vod_ladder`, 321440 against 320000 for `live_refresh`). The tests of the check build synthetic captures and need no tshark.

Findings.

- The first tshark run reported "missing TS frames" for the segments, because every segment restarted its continuity counters, and the PAT and the PMT shared one counter. The counters now continue from segment to segment: video and audio take a multiple of 16 packets, so they start at 0 in every segment, and the PAT and the PMT start at the segment number modulo 16. The capture has no parser error.
- The accept timeout of the runtime is 5 s, so a multi flow scenario with spawns waits for the k-th server spawn of the k-th client spawn. A flow has no arithmetic or condition, so a ladder is stages times segments per stage in the scenario variables.
- nDPI 4.2.0 classifies 40 of 40 sessions as HTTP. nDPI 4.14 in CI is not confirmed yet. Zeek did not run locally.
- The agent runs `vod_ladder` and `live_refresh` after the registry entry below. `vod_segments` is a multi flow scenario, which AGT-16 allows for TCP, but this package verified it through the interpreter and `fixture_peer` only, not through the agent.

### Shared page notes

- `mk/mod-hls.mk` (coordinator file), exact content:

```make
# SPDX-License-Identifier: GPL-3.0-only
#
# MOD hls module under modules/hls/. The Rust tests also run in the rust job of
# ci.yml through cargo test --workspace, and lint-rust covers the crate.

# Scratch files go under the Cargo target directory, which Git ignores.
MOD_HLS_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-hls

# validate.py treats each directory under --modules as a module, so the target
# validates the module through a parent directory that holds links to the
# module and to http1, which it requires.
LINT_TARGETS += lint-mod-hls
lint-mod-hls:
	mkdir -p $(MOD_HLS_OUT)/modules
	ln -sfn $(CURDIR)/modules/hls $(MOD_HLS_OUT)/modules/hls
	ln -sfn $(CURDIR)/modules/http1 $(MOD_HLS_OUT)/modules/http1
	$(PYTHON) tools/contracts/validate.py --modules $(MOD_HLS_OUT)/modules --tests --no-openapi

# The crate tests, the tests of the playback check, then the realism score of
# the committed fixture and the playback check, which need ndpiReader and
# tshark.
TEST_TARGETS += test-mod-hls
test-mod-hls:
	$(CARGO) test -p fps-module-hls
	PYTHONDONTWRITEBYTECODE=1 $(PYTHON) -m unittest discover -s modules/hls/fixtures
	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
	  mkdir -p $(MOD_HLS_OUT); \
	  echo "$(PYTHON) -m realism score --pcap modules/hls/fixtures/hls.pcapng --labels modules/hls/fixtures/expected.yaml --parsers tshark"; \
	  $(PYTHON) -m realism score --pcap modules/hls/fixtures/hls.pcapng \
	    --labels modules/hls/fixtures/expected.yaml --parsers tshark \
	    --output $(MOD_HLS_OUT)/fixture.report.json; \
	  echo "modules/hls/fixtures/hls_check.py modules/hls/fixtures/hls.pcapng"; \
	  $(PYTHON) -I modules/hls/fixtures/hls_check.py modules/hls/fixtures/hls.pcapng; \
	else \
	  echo "test-mod-hls skipped the fixture score and the playback check because ndpiReader or tshark is not installed"; \
	fi

# Records a fresh capture in the QA-01 harness, scores it, and runs the session
# count check and the playback check. It needs root, so make test leaves it
# out, and it never overwrites the committed fixture.
E2E_TARGETS += e2e-mod-hls
e2e-mod-hls:
	modules/hls/fixtures/capture.sh $(MOD_HLS_OUT)/capture

.PHONY: lint-mod-hls test-mod-hls e2e-mod-hls
```

- `.github/workflows/mod-hls.yml` (coordinator file), exact content. It installs tools through `realism/ci/install-tools.sh` only. The workflow scores with tshark only, because Zeek did not run on this capture locally; add `,zeek` to `--parsers` once a CI run shows it clean.

```yaml
# SPDX-License-Identifier: GPL-3.0-only
#
# Workflow of the hls module under modules/hls/. The rust job of ci.yml runs the
# Rust tests. The module job validates the manifest and scenarios, scores the
# committed fixture with nDPI and tshark, and runs the playback check, which
# reads the segment cadence inside a connection and the byte share of the
# rungs. The job runs on a GitHub hosted runner, never on a self hosted one.
name: mod-hls

on:
  push:
    branches: [main]
    paths:
      - modules/hls/**
      - modules/http1/**
      - engine/fps-flow/**
      - Cargo.lock
      - realism/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-hls.mk
      - .github/workflows/mod-hls.yml
  pull_request:
    paths:
      - modules/hls/**
      - modules/http1/**
      - engine/fps-flow/**
      - Cargo.lock
      - realism/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-hls.mk
      - .github/workflows/mod-hls.yml

permissions:
  contents: read

env:
  GOWORK: "off"

jobs:
  module:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install nDPI and tshark, which the checks call out of process
        run: realism/ci/install-tools.sh
      - run: python -m pip install -r tools/contracts/requirements.txt
      - run: make lint-mod-hls PYTHON=python
      - name: Unit tests of the playback check
        run: PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s modules/hls/fixtures
      - name: Score the committed fixture
        run: |
          python -m realism score --pcap modules/hls/fixtures/hls.pcapng \
            --labels modules/hls/fixtures/expected.yaml --parsers tshark --output report.json
          python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
      - name: Check the segment cadence and the byte share of the committed fixture
        run: python -I modules/hls/fixtures/hls_check.py modules/hls/fixtures/hls.pcapng
```

- `engine/fps-agent/src/modules.rs` and `engine/fps-agent/Cargo.toml` (AGT follow up): the module has state, so it needs a full registration, like `http2`, after the `Smb2` line, and the dependency `fps-module-hls = { path = "../../modules/hls/native" }` in the dependencies of the agent crate. Add the name `hls` to the list in the registry test of `modules.rs` (the one that lists `"http1", "dns", ...`).

```rust
    // Hls holds the segment counter and the pace of one flow side, so every
    // session side gets its own copy, as with Http2.
    Registration {
        name: fps_module_hls::MODULE_NAME,
        catalog: || catalog_of!(fps_module_hls),
        build: |ctx| {
            if ctx.given.is_some() {
                return Err(BuildError::Settings(
                    "the plan gives settings, but its native functions take none".to_owned(),
                ));
            }
            Ok(Box::new(fps_module_hls::Hls::default()))
        },
    },
```

- `Cargo.lock`: gained the entry of `fps-module-hls` (16 lines), which this package committed, because the workspace glob picks the crate up.
- [Modules](Modules): updated, a table row and a section. [Home](Home), [Testing](Testing), [Realism](Realism), [Implementation Plan](Implementation-Plan): none.
- [Realism](Realism), RLM follow up: the arrival check compares session starts only, so a keepalive connection with paced requests has no property. A per request inter arrival property would replace the part of `hls_check.py` that reads cadence, as for `rtp_check.py`.

## [2026-11-11] plan | Batch 27 merged

The coordinator merged:
- CTL-40 in PR #431 and ENG-26 in PR #437.
- ENG-27 in PR #432 and RLM-14 in PR #436.
- AGT-19 in PR #438, UI-08 in PR #435 and QA-09 in PR #439.
- CTL-41 in PR #433, after merging main and refreshing its embedded copy of the realism report schema to RLM-14's format 0.11.0.
- CON-23 in PR #434. The owner chose catalog metrics per check kind over a separate verdict list on 2026-11-10 and approved the change. On its branch the coordinator also:
  - refreshed the embedded catalog copy;
  - added the seven metrics and the `check` and `parser` labels to the fps-stats tables;
  - moved the version pins in `tools/contracts` and `realism/tests/test_mix.py` to 0.5.0;
  - regenerated `controller/internal/api`, the UI types and the Python SDK.

What the workers found:
- The Gate 1 parser error flake was a reused TCP 5-tuple that the runner joined into one session (QA-09).
- The capture's `dropped` counts sessions, not packets, and mixes three causes. ENG-27 split them inside fps-capture and kept the old sum on the wire (CON-24).
- The runtime keeps one data listener per port serving every instance until each one's own peer arrives, instead of changing the port draw (ENG-26).
- Attached realism reports live in memory, like runs, so a controller restart drops them (CTL-41).
- The CON-23 schema patch was written against report format 0.10.0, before RLM-14 added the messages check (RLM-17).

We applied the shared page notes:
- qa-gate1.yml runs the suite three times in a row on pull requests (`FPS_GATE1_REPEAT`), and the gate job timeout is 60 minutes.
- [Image](../Image.md) says the controller now sends the headers at once.
- [Testing](../Testing.md) names the findings.
- [Home](../Home.md) has the batch 27 status line.

The catalog gains:
- RLM-17: the CON-23 metrics in the realism report.
- CON-24: capture drop counts in the agent protocol and the REST API. It needs owner approval.

### Shared page notes

None.

## [2026-11-11] ingest | AGT-20 SIP with RTP in the agent

The agent runs the call scenarios of the `sip_rtp` module. `assemble::check_flows` no longer refuses a scenario with a UDP flow among several flows, and it keeps refusing a scenario whose entry flow is `spawned`, the one case that the runtime still cannot open. The assembly sends a scenario with several flows to the runtime workers whatever the L4 protocol of its entry flow, because the UDP workers of the agent run one flow per session; only a scenario of one UDP flow stays on them (`assemble::udp_worker`). The registry holds `sip_rtp` with one `SipRtp` per flow side. `SipRtp` is `Clone` and its registry value never renders, so a clone starts without an RTP stream or a pacing clock and no wrapper like `SshSide` is needed.

The evidence is two tests. `tests/first_party.rs` runs `call_pcmu` through `run` on loopback, with the SIP port 18026 and the RTP range 28000 to 28998, and the run passes with at least four succeeded client sessions of the application `sip_rtp`, two per whole call. A unit test in `modules.rs` shows that two sides of the factory and a later value do not share an RTP sequence. `tests/controller_e2e.sh` runs `sip_rtp/call_pcmu` under the real controller on the SIP port 18689 and checks the verdict and the succeeded sessions, then captures the port name `server0` on a second run and counts RTP packets (version 2, payload type 0, 160 bytes of payload) with a reader of its own, at least 20 of them, next to SIP packets of port 18689, with UDP only in the file. The e2e script could not run in the sandbox that built the package, because the controller is a Go binary and Go modules cannot be downloaded there, so the PR's CI is the first run of the new part (see the PR for its result).

### Shared page notes

- Cargo.lock gets one dependency line for `fps-agent` (`fps-module-sip-rtp`), and no third party package.
- Modules page: the `sip_rtp` entry can drop its limit that the agent refuses the four call scenarios. `fps_module_sip_rtp::SipRtp` is `Clone` and is registered as is.
- Testing page: `tests/first_party.rs` has a `sip_rtp` test (SIP port 18026), and `tests/controller_e2e.sh` has a `sip_rtp/call_pcmu` run and capture (SIP port 18689, RTP 28000 to 28998, host pools `127.105.0.0/24` and `127.106.0.0/24`).

## [2026-11-11] ingest | MOD-16 NTP module

We added the `ntp` module under `modules/ntp/` and a section on it in the component page [Modules](Modules), with a row in its module table. The native crate `fps-module-ntp` holds an RFC 5905 codec and the template functions `ntp.query`, `ntp.reply`, and `ntp.field`. The five scenarios are `sntp_query`, `iburst`, `poll_cycle`, `kod_rate`, and `symmetric_peer`. Timestamps come from the `now_ms` argument, which a scenario sets to `now('epoch_ms')` (ENG-25), so tests pin the clock and the golden files record the pinned instant. The fixture holds 30 sessions. nDPI 4.2.0 labels 30 of 30 `NTP`, and tshark 4.2.2 reports no parser error and no malformed packet.

Finding for the coordinator. nDPI 4.2.0 classifies NTP only when one side of the flow uses port 123. We recorded the same scenarios on port 5123 in the harness, and nDPI reported every flow as `Unknown`. The fixture capture therefore uses port 123 on the server, which the harness allows because the server has its own namespace and `capture.sh` runs as root. The tests run over in memory datagrams and need no port. The manifest parameter `server_port` stays for tests and says so.

### Shared page notes

- Workflow `.github/workflows/mod-ntp.yml` (coordinator file). Create it with exactly this content. It installs apt packages only through `tools/ci/apt-install.sh`. The catalog asks for tshark and nDPI and no Zeek check, so the job does not install Zeek, and the `realism` workflow, which installs it through `realism/ci/install-tools.sh`, scores the fresh capture with Zeek too.

```yaml
# SPDX-License-Identifier: GPL-3.0-only
#
# Workflow of the ntp module under modules/ntp/. The rust job of ci.yml runs
# its Rust tests. The module job validates the manifest and scenarios and scores
# the committed fixture with nDPI and tshark. The harness job records a fresh
# capture in the QA-01 namespace harness over UDP sockets and scores it, so
# the fixture stays reproducible.
name: mod-ntp

on:
  push:
    branches: [main]
    paths:
      - modules/ntp/**
      - engine/**
      - realism/**
      - tests/harness/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-ntp.mk
      - .github/workflows/mod-ntp.yml
  pull_request:
    paths:
      - modules/ntp/**
      - engine/**
      - realism/**
      - tests/harness/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-ntp.mk
      - .github/workflows/mod-ntp.yml

permissions:
  contents: read

env:
  GOWORK: "off"

jobs:
  module:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install nDPI and tshark, which the realism runner calls out of process
        run: |
          echo "wireshark-common wireshark-common/install-setuid boolean false" | sudo debconf-set-selections
          tools/ci/apt-install.sh --install-recommends libndpi-bin tshark
      - run: python -m pip install -r tools/contracts/requirements.txt
      - run: make lint-mod-ntp PYTHON=python
      - name: Score the committed fixture
        run: |
          python -m realism score --pcap modules/ntp/fixtures/ntp.pcapng \
            --labels modules/ntp/fixtures/expected.yaml --parsers tshark --output report.json
          python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'

  harness:
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - name: Install the harness and realism tools
        run: |
          echo "wireshark-common wireshark-common/install-setuid boolean false" | sudo debconf-set-selections
          tools/ci/apt-install.sh iproute2 tcpdump ethtool libndpi-bin tshark python3-yaml
      - run: cargo build -p fps-module-ntp --example fixture_peer
      - name: Record and score a fresh capture in the namespace harness
        run: |
          sudo env FPS_FIXTURE_PEER="$PWD/target/debug/examples/fixture_peer" \
            modules/ntp/fixtures/capture.sh "$RUNNER_TEMP/fixture"
          python3 -c 'import json, sys; r = json.load(open(sys.argv[1])); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))' \
            "$RUNNER_TEMP/fixture/ntp.report.json"
```

- File `mk/mod-ntp.mk` (coordinator file). Create it with exactly this content. We ran `make lint-mod-ntp test-mod-ntp` with it, and both passed, and then removed the file from our branch.

```make
# SPDX-License-Identifier: GPL-3.0-only
#
# MOD ntp module under modules/ntp/. The Rust tests also run in the rust
# job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

# Scratch files go under the Cargo target directory, which Git ignores.
MOD_NTP_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-ntp

# validate.py treats each directory under --modules as a module, so the target
# validates the module through a parent directory that holds only a link to it.
LINT_TARGETS += lint-mod-ntp
lint-mod-ntp:
	mkdir -p $(MOD_NTP_OUT)/modules
	ln -sfn $(CURDIR)/modules/ntp $(MOD_NTP_OUT)/modules/ntp
	$(PYTHON) tools/contracts/validate.py --modules $(MOD_NTP_OUT)/modules --tests --no-openapi

# The interpreter, catalog, and golden transcript tests, then the realism
# score of the committed fixture, which needs ndpiReader and tshark.
TEST_TARGETS += test-mod-ntp
test-mod-ntp:
	$(CARGO) test -p fps-module-ntp
	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
	  mkdir -p $(MOD_NTP_OUT); \
	  echo "$(PYTHON) -m realism score --pcap modules/ntp/fixtures/ntp.pcapng --labels modules/ntp/fixtures/expected.yaml --parsers tshark"; \
	  $(PYTHON) -m realism score --pcap modules/ntp/fixtures/ntp.pcapng \
	    --labels modules/ntp/fixtures/expected.yaml --parsers tshark \
	    --output $(MOD_NTP_OUT)/fixture.report.json; \
	else \
	  echo "test-mod-ntp skipped the fixture score because ndpiReader or tshark is not installed"; \
	fi

# Records a fresh capture in the QA-01 harness and scores it. It needs root,
# so make test leaves it out, and it never overwrites the committed fixture.
E2E_TARGETS += e2e-mod-ntp
e2e-mod-ntp:
	modules/ntp/fixtures/capture.sh $(MOD_NTP_OUT)/capture

.PHONY: lint-mod-ntp test-mod-ntp e2e-mod-ntp
```

- Agent registry (AGT follow up). In `engine/fps-agent/src/modules.rs`, add this line to `REGISTRY` after `stateless!(fps_module_smb2, Smb2),`, and in `engine/fps-agent/Cargo.toml`, add the dependency below next to the other `fps-module-*` lines. `Ntp` is a unit struct that implements `Clone`, `Copy`, `Default`, and `TemplateFn`, so the `stateless!` macro fits, and `fps_module_ntp::FUNCTIONS` and `MODULE_NAME` exist for the catalog comparison. The agent tests that require a manifest for every registered module need `modules/ntp/manifest.yaml`, which this package ships.

```rust
    stateless!(fps_module_ntp, Ntp),
```

```toml
fps-module-ntp = { path = "../../modules/ntp/native" }
```

- [Agent](Agent): the sentence that lists the registry (`http1`, `dns`, `content`, `smtp`, `imap`, `pop3`, `ftp`, `smb2`, `http2`, and `ssh`) gains `ntp` when the registry line lands. The sentence about the clock is already true, because `now` reads the clock of the agent that renders the template.
- [Testing](Testing): the target table could gain the rows `lint-mod-ntp`, `test-mod-ntp`, and `e2e-mod-ntp`. The last one needs root.
- [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards), and the sidebar: none.
- `Cargo.lock` (shared): this branch commits the entry for the new crate `fps-module-ntp`, which the workspace glob `modules/*/native` needs. A merge conflict in the lock file resolves by running `cargo metadata` on the merged tree.

## [2026-11-11] ingest | RLM-17 The CON-23 metrics in the realism report

The realism report is at format 0.12.0, and every check of the eight kinds that the metric catalog 0.5.0 names in its label `check` carries `realism.check_failures` and the series of its kind: `realism.conformance_ratio`, `realism.ks_statistic` and `realism.ks_p_value`, `realism.parser_errors` (per application and parser, and with the application `all` per parser), `realism.decrypted_ratio` and `realism.ja4_match_ratio`, `realism.duplicate_ratio`, `realism.structure_failures`, the `mix.*` series with `source` `classifier`, and `realism.transport_deviations`. The schema requires the failures series in each of them (exactly one, with the label of its kind, 0 exactly when `passed` is true), `transport.py` returns its series, the `#89` TODOs are gone, and `realism/series.py` builds the failures series. `premature_connection_reuse` joined `ZEEK_STATE_WEIRDS` in `realism/parsers.py`.

The schema change is `contracts/changes/CON-23-realism-report-schema.patch` applied by hand against the 0.11.0 schema (one hunk did not apply: RLM-14 added the `messages` entry to `$defs.check.allOf`). The two generic rules of the patch (one failures series per check, and its value follows `passed`) are wrapped in an `if` on the eight kinds, so they do not apply to `messages`.

Decision on `messages`: the catalog (0.5.0) has no value `messages` for the label `check`, so `realism.check_failures{check=messages}` would break the catalog. The messages check keeps `metrics` empty (`maxItems: 0` in the schema) and is outside the failures rule. A failing `messages` check shows in the report and the exit code, not in `RunReport.realism`. The follow up is a CON change: add `messages` to the values of the label `check` (catalog 0.6.0, plus the mirror in `engine/fps-stats/src/catalog.rs` `LABEL_VALUES`, the controller copy of the catalog, and `contracts/examples/realism/check-metrics.yaml` with a passing and a failing `messages` case), and say how `realism.check_failures` counts for it (`failures_total`, which is `len(failures)`). Then an RLM change removes `messages` from the exclusion in the schema, emits the series in `realism/messages.py`, and takes it out of `CATALOG_CHECKS` in `realism/series.py`.

Findings: a check that fails without a reason (`mix_accuracy` with no basis to judge) would show 0 failures, so the series is `max(count, 1)` for a failed check, as the schema requires. `premature_connection_reuse` is added to the ignore set unconditionally, not only for sessions with more than one connection: Zeek raises it only for a reused 5-tuple, which is the case of more than one connection in one session, and the parser layer knows no connection counts. The Gate 1 rule of QA-09 (`REUSE_WEIRDS` with `reused_tuple`) is stricter and stays until the owner of the suite drops it. Zeek is not installed in the sandbox, so the weird is tested on a literal `weird.log`.

### Shared page notes

- The controller embeds a byte copy of the report schema (`controller/internal/report/schema/realism-report.schema.json`, checked by a test): the coordinator refreshes it with `cp realism/schema/realism-report.schema.json controller/internal/report/schema/realism-report.schema.json`.
- [Contracts](Contracts) says that the report format moves to 0.11.0 for CON-23. It is 0.12.0, because RLM-14 took 0.11.0.
- [Testing](Testing): the realism runner list gained `realism/tests/test_check_metrics.py`, which needs no tool.
- [Gates](Gates) and `tests/gates/gate1/gate1_report.py`: the weird `premature_connection_reuse` no longer counts in the runner, so the exclusion rule `REUSE_WEIRDS` of the suite can go.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. [Realism](Realism) is updated.

## [2026-11-11] ingest | UI-09 Reservation holders in the agents view

The agents view at `/agents` has a column Held by. It shows `operator`, a link `Run <id>` to `/runs/<id>` for a run, `none`, or `not reported` for a `reserved` agent from a controller older than 0.10.0. The holder shows in every state, because `reserved_by` stays while `busy` or `offline` take precedence in the state. An agent that a run holds shows `Held by a run` and no Release button, because the controller ends any reservation on release and would take the agent from the run. A 409 from `reserveAgent` reads `Agent <id> was not reserved because of a conflict.` followed by the `detail` of the problem (another holder, offline, or busy with a plan), and the list refreshes to the new state and holder. The mock sets and clears `reserved_by` and answers the documented 409 cases in the controller's order; `mock/agents.test.ts` validates the agents and all five conflict cases with Ajv against OpenAPI 0.10.0. `ui/src/pages/Agents.test.tsx` has component tests with literal holders (the operator and runs) and conflicts, and axe scans. No dependency changed, and `schema.d.ts` was already current (`npm run check:api` passes). The section Reservation holders of [Web UI](Web-UI) has the details.

### Shared page notes

- [Web UI](Web-UI): it is the component page of this package and already holds the new section.
- Contract: `releaseAgent` takes no holder and ends a reservation of a run. A later revision could refuse a release of an agent that a run holds, or the UI could offer it after a confirmation. `reserveAgent` names no stable machine readable reason for a 409, so the view shows the `detail` text and does not branch on it.
- [Testing](Testing), [Home](Home), and [Implementation Plan](Implementation-Plan): none.

## [2026-11-11] ingest | MOD-17 LDAP module

We added the `ldap` module under `modules/ldap`. Its crate `fps-module-ldap` implements the LDAPv3 messages for bind, search, and unbind as a native extension (decision D10), with a BER codec written in the crate, the search filters of RFC 4515, an LDIF reader, and a server side that answers binds and searches from a fixture directory. The four scenarios are `bind_search`, `failed_bind`, `directory_browse`, and `rootdse_probe`. The evidence is `docs/handoff/MOD-17.md`. `fixtures/ldap.pcapng` holds 24 sessions that `capture.sh` records in the QA-01 harness with a source port of its own per session (MOD-21). nDPI 4.2.0 and nDPI 4.14.0 in CI classify 24 of 24 as `LDAP` (ratio 1.0) and tshark 4.2.2 reports no parser error. We described the module in [Modules](Modules#the-ldap-module) and in `modules/ldap/README.md`.

The library finding: we wrote the BER codec instead of adding a crate. LDAP needs a few definite length forms, integers, booleans, octet strings, and constructed values, and the crate needs a reader that takes one message at a time when the interpreter asks for it. The crate has no dependency besides `fps-flow` and `rand`, so `cargo deny` has nothing new to check.

### Shared page notes

- nDPI and the first message: nDPI 4.2.0 labels a session MQTT when the first bind request carries a name, with or without a password (bind requests of 20 to 64 octets, measured with synthetic captures), and LDAP when the first message is the 14 octet anonymous bind. A session that continues with named binds after the anonymous bind stays LDAP. Every scenario therefore opens with an anonymous bind, as many clients do to test a connection. The sandbox has nDPI 4.2.0 only, but the `realism` workflow of the pull request recorded a fresh capture with nDPI 4.14.0 (90090b9) and found 24 of 24 sessions `LDAP`.
- Zeek: the catalog entry asks for no Zeek check, and the module has none. Zeek is not installed in the sandbox.
- Cargo.lock: the lock file gains the entry of the new crate `fps-module-ldap`, which depends on workspace crates and on `rand`, `rand_pcg`, `serde_norway`, and `tokio`, all in the lock already. The entry is part of the pull request. `cargo deny` was not run here.
- `mk/mod-ldap.mk` (new file, a coordinator file):

  ```make
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # MOD ldap module under modules/ldap/. The Rust tests also run in the rust
  # job of ci.yml through cargo test --workspace, and lint-rust covers the crate.

  # Scratch files go under the Cargo target directory, which Git ignores.
  MOD_LDAP_OUT := $(or $(CARGO_TARGET_DIR),target)/mod-ldap

  # validate.py treats each directory under --modules as a module, so the target
  # validates the module through a parent directory that holds only a link. The
  # module requires no other module.
  LINT_TARGETS += lint-mod-ldap
  lint-mod-ldap:
  	mkdir -p $(MOD_LDAP_OUT)/modules
  	ln -sfn $(CURDIR)/modules/ldap $(MOD_LDAP_OUT)/modules/ldap
  	$(PYTHON) tools/contracts/validate.py --modules $(MOD_LDAP_OUT)/modules --tests --no-openapi

  # The interpreter, catalog, golden transcript, and tshark tests, then the
  # realism score of the committed fixture, which needs ndpiReader and tshark.
  TEST_TARGETS += test-mod-ldap
  test-mod-ldap:
  	$(CARGO) test -p fps-module-ldap
  	@if command -v ndpiReader >/dev/null 2>&1 && command -v tshark >/dev/null 2>&1; then \
  	  mkdir -p $(MOD_LDAP_OUT); \
  	  echo "$(PYTHON) -m realism score --pcap modules/ldap/fixtures/ldap.pcapng --labels modules/ldap/fixtures/expected.yaml --parsers tshark"; \
  	  $(PYTHON) -m realism score --pcap modules/ldap/fixtures/ldap.pcapng \
  	    --labels modules/ldap/fixtures/expected.yaml --parsers tshark \
  	    --output $(MOD_LDAP_OUT)/fixture.report.json; \
  	else \
  	  echo "test-mod-ldap skipped the fixture score because ndpiReader or tshark is not installed"; \
  	fi

  # Records a fresh capture in the QA-01 harness and scores it. It needs root,
  # so make test leaves it out, and it never overwrites the committed fixture.
  E2E_TARGETS += e2e-mod-ldap
  e2e-mod-ldap:
  	modules/ldap/fixtures/capture.sh $(MOD_LDAP_OUT)/capture

  .PHONY: lint-mod-ldap test-mod-ldap e2e-mod-ldap
  ```

- `.github/workflows/mod-ldap.yml` (new file, a coordinator file):

  ```yaml
  # SPDX-License-Identifier: GPL-3.0-only
  #
  # Workflow of the ldap module under modules/ldap/. The rust job of ci.yml runs
  # the Rust tests of the native crate, but there the tshark test skips itself.
  # The tshark job installs tshark and runs it with FPS_REQUIRE_CAPTURE_TOOLS=1,
  # so tshark must parse every message that the functions encode. The module job
  # validates the manifest and scenarios and scores the committed fixture with
  # nDPI and tshark, so nDPI must classify at least 99% of its sessions as LDAP
  # and no parser reports an error (MOD-17 acceptance). The realism workflow
  # records a fresh capture of the module in the QA-01 namespace harness and
  # checks it the same way.
  name: mod-ldap

  on:
    push:
      branches: [main]
      paths:
        - modules/ldap/**
        - engine/fps-flow/**
        - Cargo.lock
        - realism/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-ldap.mk
        - .github/workflows/mod-ldap.yml
    pull_request:
      paths:
        - modules/ldap/**
        - engine/fps-flow/**
        - Cargo.lock
        - realism/**
        - tools/contracts/**
        - contracts/schemas/**
        - mk/mod-ldap.mk
        - .github/workflows/mod-ldap.yml

  permissions:
    contents: read

  env:
    GOWORK: "off"

  jobs:
    module:
      runs-on: ubuntu-24.04
      timeout-minutes: 25
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: "3.12"
        - name: Install nDPI and tshark, which the checks call out of process
          run: realism/ci/install-tools.sh
        - run: python -m pip install -r tools/contracts/requirements.txt
        - run: make lint-mod-ldap PYTHON=python
        - name: Score the committed fixture
          run: |
            python -m realism score --pcap modules/ldap/fixtures/ldap.pcapng \
              --labels modules/ldap/fixtures/expected.yaml --parsers tshark --output report.json
            python -c 'import json; r = json.load(open("report.json")); print(json.dumps([c.get("applications", c["check"]) for c in r["checks"]], indent=2))'
    tshark:
      runs-on: ubuntu-24.04
      timeout-minutes: 30
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - name: Install tshark
          run: |
            echo "wireshark-common wireshark-common/install-setuid boolean false" | sudo debconf-set-selections
            tools/ci/apt-install.sh tshark
        - name: Parse every encoded message with tshark
          env:
            FPS_REQUIRE_CAPTURE_TOOLS: "1"
          run: cargo test -p fps-module-ldap --test tshark -- --nocapture
  ```

- Agent registry: add `fps-module-ldap = { path = "../../modules/ldap/native" }` to `engine/fps-agent/Cargo.toml`, add the name `"ldap"` to the module list in the test of `engine/fps-agent/src/modules.rs`, and add this entry to the registry after the `ssh` entry (AGT follow-up). `Ldap` holds the message that `recv` decoded and the search that `matches` ran, so it is a value with state, and every session clones its own copy of the fresh value, as it does for `Http2`:

  ```rust
      Registration {
          name: fps_module_ldap::MODULE_NAME,
          catalog: || catalog_of!(fps_module_ldap),
          build: |ctx| {
              if ctx.given.is_some() {
                  return Err(BuildError::Settings(
                      "the plan gives settings, but its native functions take none".to_owned(),
                  ));
              }
              Ok(Box::new(fps_module_ldap::Ldap::default()))
          },
      },
  ```

- The manifest validator limits a function summary to 200 characters, and a `set` value must be a string. A nested call has the type `bytes`, which a `text` parameter does not accept, so the scenarios keep a filter in a variable with a `set` action first.
- Worker brief: the sandbox has tshark 4.2.2, ndpiReader 4.2.0, tcpdump, and root, so the namespace harness and `capture.sh` ran here. Zeek, `cargo deny`, and nDPI 4.14 are not available.

## [2026-11-11] plan | Batch 28 merged

The coordinator merged:
- UI-09 in PR #444, AGT-20 in PR #445 and MOD-16 in PR #447.
- MOD-18 in PR #448, MOD-17 in PR #449 and MOD-15 in PR #455. After each merge the coordinator merged main into the next one: Cargo.lock regenerated with `cargo update -w`, and the module rows of the Modules page kept from both sides. The lock verifies with `--locked`, and each crate builds against main.
- RLM-17 in PR #446. On its branch the coordinator also:
  - merged main;
  - refreshed the controller's copy of the realism report schema (format 0.12.0);
  - added the now required `realism.check_failures` series to the controller's realism fixture, mapped by the generic rule until CTL-42.
- CON-24 in PR #443, which the owner approved on 2026-11-10. On its branch the coordinator also:
  - made the agent report the three drop causes, with `dropped` as their sum (`Done` carries them, and `cut_at_stop` is read from `Capture::stats` after the stop);
  - bumped `ENGINE_API` to 0.2.4 and the REST `APIVersion` to 0.11.0;
  - passed the causes through the controller's capture service and REST view, absent for older agents;
  - regenerated `agentpb`, `internal/api`, the UI types and the Python SDK;
  - added tests on both sides.

What the workers found:
- nDPI classifies NTP only on port 123.
- nDPI 4.2 labels an LDAP session MQTT when its first bind carries a name, so the LDAP scenarios open with an anonymous bind.
- HLS segment continuity counters must continue across segments, or tshark reports missing frames.
- A late datagram of a finished SIP call opens a failing session on the UDP entry port.
- The `messages` check has no catalog `check` value, so it is outside the CON-23 failures rule (CON-25).

We applied the shared page notes:
- The ntp, mqtt, ldap and hls modules get their workflows and mk files.
- [Modules](../Modules.md) drops the sip_rtp agent limit.
- [Contracts](../Contracts.md) says the report format is 0.12.0.
- [Testing](../Testing.md) names the new tests.
- [Home](../Home.md) has the batch 28 status line.

The catalog gains:
- AGT-21: NTP, MQTT, LDAP and HLS in the agent.
- CON-25: the messages check in the metric catalog. It needs owner approval.
- CTL-42: the CON-23 mapping table in the controller.
- QA-10: Gate 1 without its own reuse rule.

RLM-15 also covers the HLS segment cadence inside a keepalive connection.

### Shared page notes

None.

## [2026-11-11] ingest | QA-10 Gate 1 without its own reuse rule

`REUSE_WEIRDS`, `reused_findings`, and the `findings` argument of `evaluate` are gone from `tests/gates/gate1/gate1_report.py`. RLM-17 added `premature_connection_reuse` to `ZEEK_STATE_WEIRDS` in `realism/parsers.py`, so the parser error check of the realism report already leaves that weird out. The suite takes the `passed` flag of that check as it is and fails on every other finding. `parser_findings.py`, its tests, and the files `parser-findings.json`, `.csv`, and `.pcapng` are unchanged and still list `reused_tuple` for each finding. The unit tests drop the reuse cases and assert that a failed parser error check fails the gate. The README of the suite and [Gates](Gates) describe the new rule.

Findings: the old fallback `passed = report passed or (parsers ran and counted == 0)` existed only for the reuse rule and went with it. Zeek is not installed in the sandbox, so the three Gate 1 runs in a row and the corruption proof run in CI only.

### Shared page notes

- [Testing](Testing), line "Findings of batch 27": it says the suite does not count the weird in a session with more than one connection. Since QA-10 the realism runner leaves it out (RLM-17) and the suite has no rule of its own.
- [Home](Home), [Implementation Plan](Implementation-Plan): none. [Gates](Gates) is updated.

## [2026-11-11] ingest | CTL-42 the CON-23 mapping table in the controller

`report.MapRealism` now implements the table of `contracts/changes/CON-23.md`. The metrics `realism.check_failures`, `realism.parser_errors`, `realism.decrypted_ratio`, `realism.ja4_match_ratio`, `realism.duplicate_ratio`, `realism.structure_failures`, `realism.transport_deviations`, and the three `mix.*` series of the classifier get the literal target and the outcome that the table gives. Every other metric, and every metric that finds no entry to take its outcome from, keeps the generic rule of CON-22 (`check passed`). The evidence is `docs/handoff/CTL-42.md`. `realism_con23_test.go` maps the 17 cases of `contracts/examples/realism/check-metrics.yaml` to their literal `target` and `passed`.

### Shared page notes

- Controller: `docs/wiki/Controller.md` carries the new table in its section on the realism report. No shared page needs a change.
- Go could not build in the sandbox (no module proxy), so the unit tests ran in the CI of the pull request only.

## [2026-11-11] ingest | RLM-10 Host identity check

The realism runner has a host identity check (`realism/hosts.py`, report format 0.13.0) that counts the hosts of a capture and reports address conflicts. A host is an IP address per VLAN that is the source or destination of an IP packet or the sender of an ARP packet, and a conflict is an IP address that sends from more than one Ethernet source address in one VLAN, so a capture with two MAC addresses for one IP address fails with `address conflict: 10.0.0.1 sends from 2 MAC addresses (...)`. The check runs when the labels have a `hosts` section (`count` as a number or a range, and `gateway_macs` for routers), or with `--host-identity` or `--host-count N`. It needs no external tool. The evidence is `docs/handoff/RLM-10.md` and `realism/tests/test_hosts.py` (35 tests). We described it in [Realism](Realism#host-identity-check) and in `realism/README.md`.

Decision: the entry leaves `metrics` empty, as the messages check does, because the metric catalog 0.5.0 has no value `host_identity` for the label `check`.

### Shared page notes

- The controller embeds a byte copy of the report schema (`controller/internal/report/schema/realism-report.schema.json`, checked by a test): the coordinator refreshes it with `cp realism/schema/realism-report.schema.json controller/internal/report/schema/realism-report.schema.json`.
- [Contracts](Contracts): a CON follow up should add `host_identity` (and `messages`) to the values of the label `check` of the metric catalog, so that `realism.check_failures` covers them. Then an RLM change removes both from the exclusion in the schema and from the `metrics` exceptions.
- [Testing](Testing): the realism runner list gains `realism/tests/test_hosts.py`, which needs no tool.
- [Gates](Gates): the Gate 3 criterion "host identity check passes for 20,000 hosts on one port" can use `python3 -m realism score --host-count 20000`.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. [Realism](Realism) is updated.

## [2026-11-11] ingest | AGT-15 stabilized the agent enrollment test

AGT-15 fixed the flaky `an_agent_enrolls_with_a_token_registers_and_renews` in `engine/fps-agent/tests/mtls.rs`. The change touches only the test file.

Cause, two races in the fake enrollment endpoint and the test:
- The endpoint answered the enrollment with `renew_at` 1500 ms ahead, and the agent renewed on its own clock. The test waited for a session and then asserted that the endpoint had seen exactly one CSR name. A runner that needed more than 1.5 s to open the session let the renewal push a second name first, so the assertion at line 550 failed. The renewal could also replace the certificate before the test read it as `first`.
- The endpoint reset its delay to one hour after it read it, so the answer to the first renewal still carried the 1500 ms delay and the agent renewed a second time. The wait for `renews == 1` therefore depended on seeing the counter inside a 1.5 s window.

Fix: the endpoint holds `/renew` requests until the test releases them, so the test reads the enrollment state before the renewal, and the answer to a renewal always carries the one hour delay, so the agent renews once. No sleeps were added. With the delay cut to 1 ms the old test fails at line 550 on every run; the fixed test passed 200 runs in a row and 100 more under four busy loops.

Shared page notes: none. Agent.md, the Testing row of the component tests, needs no change beyond the sentence that this package added.

## [2026-11-11] ingest | CON-25 The messages check in the metric catalog

RLM-14 added the `messages` check to the realism report after CON-23 listed the eight check kinds, so the label `check` of the catalog had no value `messages` and a failing messages check never reached `RunReport.realism`. The owner approved the contract change on 2026-11-11 (comment on #458). The catalog moves from 0.5.0 to 0.6.0 and `check` gains the value `messages`, which is the whole change. `realism.check_failures` for the check is its `failures_total`, the check carries no other series, and the generic CON-23 mapping (`== 0`, the `passed` of the check) covers it. `contracts/examples/realism/check-metrics.yaml` gains a passing case (0) and a failing case (2). The entry `contracts/changes/CON-25.md` lists the consumers: the realism runner, the `fps-stats` tables, and the controller catalog copy. `validate.py` passes. `tools/contracts/test_contracts.py` fails on two tests until the coordinator applies the follow up (the version pin and the byte copy), as it did for CON-23.

### Follow up outside contracts/ (coordinator)

1. `cp contracts/metrics/catalog.yaml controller/internal/metrics/catalog.yaml`.
2. `tools/contracts/test_contracts.py`, `test_catalog_is_0_3_0_with_property_both`: `"0.5.0"` becomes `"0.6.0"`.
3. `realism/tests/test_mix.py`, `test_the_series_validate_against_catalog_0_4_0`: `"0.5.0"` becomes `"0.6.0"`.
4. `engine/fps-stats/src/catalog.rs`: append `"messages"` to the values of `check` in `LABEL_VALUES`. No metric id changes.
5. RLM package: `realism/messages.py` emits `realism.check_failures` with `check: messages` and `failures_total`, the schema and the failures rule include the check, the format moves to 0.14.0 (RLM-10 took 0.13.0 first), and `realism/tests/test_check_metrics.py` loads the new example.

### Shared page notes

- `docs/wiki/Realism.md` (lines about the `messages` check carrying no series) is for the RLM package that emits the series.

## [2026-11-11] plan | Batch 29 merged

The coordinator merged:
- AGT-15 in PR #474, CTL-42 in PR #472 and QA-10 in PR #470 (after one rerun of a runtime test flake, ENG-28).
- RLM-10 in PR #473, after one rerun of the http2 module job (MOD-23). On its branch the coordinator also:
  - refreshed the controller's copy of the realism report schema (format 0.13.0);
  - regenerated `ui/src/api/schema.d.ts`, which had gone stale since RLM-17, and added `realism/schema/**` to the paths of ui.yml, because the OpenAPI document references the report schema.
- CON-25 in PR #471, which the owner approved on 2026-11-11. A coordinator helper finished its consumers on the branch:
  - the controller's catalog copy, the catalog pins in the contract and realism tests, and `messages` in the fps-stats label tables;
  - the messages check emits `realism.check_failures`, and the report format moves to 0.14.0;
  - the controller schema copy, the UI types, and the example count of the CON-23 controller test.
- CON-26 in PR #475, written by the coordinator, which the owner approved on 2026-11-11. REST 0.12.0 documents the 409 of a read-scoped capture download (issue #452). The generated controller code did not change; the UI types and the Python SDK are regenerated. The seeder created issue #476, closed with the merge.

Before the batch the coordinator fixed the four issues of the owner's security review: CTL-43 in PR #466 (#450), CAP-06 in PR #467 (#451), CTL-44 in PR #468 (#452) and CTL-45 in PR #469 (#453). An outage of the Ubuntu archive and cloud image hosts on the hosted runners held them for about two hours.

What the workers found:
- The enrollment test flake was two races with the fake endpoint's short renewal delay (AGT-15).
- A document with two checks of one kind, and the property wording of KS metrics, are open points of the CON-23 mapping (CTL-42).
- The Gate 3 criterion of 20,000 hosts can use `python3 -m realism score --host-count 20000` (RLM-10).

We applied the shared page notes:
- [Testing](../Testing.md) corrects the QA-09 sentence and names the batch 29 tests and flakes.
- [Home](../Home.md) has the batch 29 status line.
- The CON-25 change entry and its log note now say format 0.14.0.

The catalog gains:
- CON-27: the host identity check in the metric catalog. It needs owner approval.
- CTL-46: one property wording for realism metrics.
- ENG-28: the runtime instance test flakes of batch 29.
- MOD-23: the http2 module capture that missed one TLS session.

### Shared page notes

None.

## [2026-11-11] ingest | CTL-46 one property wording for KS metrics

`report.MapRealism` now words the property of a KS metric as the examples of CON-23 do: `KS statistic of inter_arrival of http1` and `KS p value of request_bytes of http1`. Before, the controller wrote `inter arrival of http1, KS statistic`, which the run report showed to operators. The value of the label `property` keeps its underscore. The evidence is `docs/handoff/CTL-46.md`. `realism_con23_test.go` compares property for the KS metrics and the conformance ratio, and `TestRendererShowsTheKSWordingOfTheMapping` shows the wording on the HTML page.

### Shared page notes

- Controller: `docs/wiki/Controller.md` carries the new wording in its section on the realism report. No shared page needs a change.
- The examples of CON-23 word the other metrics differently from the controller (`failures of the temporal check` against `realism.check_failures of check temporal`, `parser errors of http1 by tshark` against the generic wording). The example test leaves their property out. A follow up package could align them.
- Go could not build in the sandbox (no module proxy), so the unit tests ran in the CI of the pull request only.

## [2026-11-11] ingest | QA-05 Gate 2 acceptance suite

QA-05 added the Gate 2 suite under `tests/gates/gate2/`, `mk/qa-gate2.mk`, and the workflow `.github/workflows/qa-gate2.yml`. The [Gates](../Gates.md) page has a Gate 2 section.

What the suite does:
- Module stage: records and scores each of the 14 native modules with `realism/ci/module-realism.sh` and its fixture peer. A second table maps the 15 applications of D7 to their evidence (HTTPS is the encryption check of `http1` and `http2`).
- Mix stage: runs a byte weighted mix of 15 entries (weights add up to 100) through the controller and two agent identities in the QA-01 harness, and scores the capture with the realism runner (`mix_accuracy`, conformance, parser errors) against the byte weights with a 2 point tolerance.
- Image stage: IMG-04's `boot-test.sh --role all-in-one --run` builds, boots, and runs a test unattended.
- `gate2_report.py` writes `report.md` and `summary.json` with every measured value. It exits 0, 1, or 2, and a selected stage without files fails.
- `prove-failure.sh` shows that the gate fails on a raised threshold, a broken module report, and a mix scored at 0 points.

Result of the CI run on pull request 487: all five jobs passed with `PASS WITH WAIVERS`. All 14 modules passed at 100% conformance, the mix stayed within 1.37 points of its weights (nDPI, HTTPS row) with 19,606 sessions and none failed, and the image booted on KVM with 51 checks and an unattended run of 557 sessions.

Findings for the coordinator:
- The controller catalog does not pass the manifest `expected_bytes` to the compiler (`controller/internal/wiring/adapters.go` leaves `compiler.Scenario.BytesPerSession` empty, and `registry.Manifest` has no such field). `profile.basis: bytes` and the `throughput_bps` objective therefore fail with `no bytes per session estimate` on any real controller, and the byte weighted mix control of CTL-12 has no estimates either. CTL-34, CTL-21, and CTL-12 are tested only with fake catalogs. The suite works around it with `FPS_GATE2_BASIS=sessions` (a named waiver). A CTL package should read `expected_bytes` into the catalog, and then the line in the workflow goes.
- AGT-21 (#457) is not a dependency of QA-05, but the full 15 application mix needs it. The suite waives `hls`, `ldap`, `mqtt`, and `ntp` while `engine/fps-agent` lacks their crates, and the waiver lapses by itself when AGT-21 merges. Gate 2 does not hold in full before that, so the owner reads the verdict line, `PASS WITH WAIVERS`, before signing it off.
- Most module manifests have no `expected_bytes` (the plan promises one per scenario). The suite stages manifests with the estimates of `mix.yaml`.
- The run report counts the FTP data connection and the SIP media stream as sessions of their own, so the bytes per counted session of `ftp` and `sip_rtp` are half of the bytes per scenario session. This looks intended, but the metric catalog does not say it.
- The `Run.Calibration` property is not in the OpenAPI schema, so the suite cannot read the multipliers of the mix control from the report.
- The nDPI byte share of the HTTPS row exceeds its weight by 1.37 points, against 0.90 points by the run metrics, because TLS records add bytes. A heavier TLS share needs a wider tolerance or the metrics side only.
- Not verified locally: the controller build (no Go module proxy), Zeek, KVM, QEMU, and Packer. CI ran all of them. The local checks were `make lint-qa-gate2 test-qa-gate2` and the first two negative proofs on synthetic reports.

### Shared page notes

- [Testing](../Testing.md): add the suite under the QA rows: `tests/gates/gate2/`, the workflow `qa-gate2.yml`, `make build-qa-gate2`, `sudo make e2e-qa-gate2`, and `make e2e-qa-gate2-image`, with a pointer to the Gate 2 section of [Gates](../Gates.md).
- [Home](../Home.md): QA-05 status line for the batch, with the verdict `PASS WITH WAIVERS` and the two waivers.
- [Controller](../Controller.md): a note that the scenario catalog does not read `expected_bytes` yet (see the first finding), until a CTL package does.
- [Implementation Plan](../Implementation-Plan.md): the Gate 2 criterion holds in full only after AGT-21 merges and the catalog carries `expected_bytes`.

## [2026-11-12] ingest | AGT-21 NTP, MQTT, LDAP, and HLS in the agent

We added the four modules of batch 28 to the registry of `fps-agent`. `ntp` is stateless and uses the `stateless!` form. `mqtt`, `ldap`, and `hls` are values with state, so each has a full registration, like `http2`, and every session side clones its own copy of the fresh value. The four crates are dependencies of `engine/fps-agent/Cargo.toml`, and the registry test lists the names. `engine/fps-agent/tests/controller_e2e.sh` runs ntp/sntp_query, mqtt/publish_qos0, ldap/bind_search, and hls/vod_segments, one run each on unprivileged ports, and checks the verdict and the succeeded sessions of each application. hls/vod_segments spawns one segment flow per segment, so it covers the multi flow TCP path. The evidence is `docs/handoff/AGT-21.md`.

### Shared page notes

- Cargo.lock (shared): the agent crate gains the four dependencies, so the `fps-agent` entry of `Cargo.lock` lists them. A merge conflict resolves by running `cargo metadata` on the merged tree.
- [Modules](Modules) and [Testing](Testing): none.

## [2026-11-12] ingest | CON-27 The host identity check in the metric catalog

RLM-10 added the `host_identity` check after CON-25, so the label `check` of the catalog had no value `host_identity` and a failing check never reached `RunReport.realism`. The owner approved the contract change on 2026-11-11 (comment on #480). The catalog moves from 0.6.0 to 0.7.0 and `check` gains the value `host_identity`. `realism.check_failures` for the check is its `failures_total`, the check carries no other series, and the generic CON-23 mapping covers it. `contracts/examples/realism/check-metrics.yaml` gains a passing case (0) and a failing case (2). The entry `contracts/changes/CON-27.md` also settles the open question of CTL-42: a report holds at most one check of each kind, `passed` of the series is the `passed` of that check, and a document with two checks of one kind is invalid (the controller gives the finding for a repeated metric and labels pair and does not combine outcomes). `validate.py` passes.

The coordinator authorized the consumer follow ups on this branch, so the PR carries them: the controller catalog copy and report schema copy, the version pins, `catalog.rs`, the runner (`hosts.py`, `series.py`, report format 0.15.0 and every test that pins the version), the example counts in `realism_con23_test.go`, the regenerated `ui/src/api/schema.d.ts`, and the passages of [Realism](Realism) and `realism/README.md`.

### Shared page notes

- [Contracts](Contracts) is updated (a section for CON-27).
- [Realism](Realism) is updated (format 0.15.0, the series of `host_identity`, the rule for two checks of one kind).
- [Testing](Testing), [Home](Home), and [Implementation Plan](Implementation-Plan): none.

## [2026-11-12] ingest | MOD-23 found why the http2 capture counted 39 of 40 TLS sessions

MOD-23 looked at the failure of job 130722417029 (run 43077861098, pull request #473), where `realism decrypted` of the `module (http2)` job printed "the capture has 39 TLS sessions, expected 40" and the rerun passed.

What the log shows. The same capture scored 40 of 40 in the conformance check (`TLS: 40`), 40 of 40 sampled sessions decrypted in the encryption check, and 40 with the JA4 of their profile. Every ClientHello was in the capture, and the generator had opened 40 connections to the ports 8443 and 8444. Only the decrypted check counted 39. That check lists the TLS sessions as the streams with a ClientHello that a plain `tshark -Y "tls.handshake.type == 1"` finds, and tshark finds one on a port that is not a TLS port by its heuristic only. The encryption check passes `-d tcp.port==P,tls` and does not depend on it.

What we reproduced. Cutting the first ClientHello of the committed capture after 1 to 4 octets gives the exact message of the failed run (39 TLS sessions, expected 40, with 39 of 39 decrypting), and a cut after 5 octets or more gives 40. Reordering, duplicating, or dropping the SYN, SYN-ACK, ACK, or ClientHello frames of a session leaves the count at 40. A reused client source port, which 2 of 11 captures of 100 sessions per scenario had (6 reused 5-tuples in 2200 TLS connections), does not give 39: tshark keeps two streams, and the realism runner joins the two connections into one session, which would have printed 39 of 39 in the conformance row, and the failed run printed 40 of 40. So the capture of the failed run held 40 distinct connections and a ClientHello that tshark did not take for TLS. We could not read that capture, because the artifact download is refused in the sandbox (the blob host answers 403 to the proxy), so what split or changed that ClientHello is not known. The eleven captures, recorded in the namespace harness with 200 TLS connections each and most of them under two busy loops on two CPUs, never showed a ClientHello that tshark missed.

Fix, inside `modules/http2/`: `fixtures/capture.sh` runs the decrypted check with `--tshark fixtures/tshark-tls-ports.sh`, which adds `-d tcp.port==P,tls` for the https ports when tshark reads the capture and runs tshark unchanged for every other file, because the decrypted view keeps those ports with HTTP/2 in the clear. When the check fails, `capture.sh` prints the SYNs, the distinct 5-tuples, and the ClientHello streams of the https ports. `tests/tshark_wrapper.rs` checks the wrapper with a stand-in tshark and, with real tshark, that a capture with a 1 octet first segment of its first ClientHello lists 40 streams through it (39 without).

Shared page notes:
- Realism.md (RLM): the better fix is in `realism/decrypted.py`. `read_sessions` should pass `-d tcp.port==P,tls` for the server ports that the labels file names (the encryption check already does), or count sessions without the heuristic. Then the http1, smtp, and imap module captures lose the same dependence on the heuristic on 8443 and 8444, and the wrapper of http2 can go. It is outside the paths of MOD-23, so the coordinator decides on an RLM package.
- Testing.md: add to the flake findings of batch 29 that the http2 module capture that recorded 39 of 40 TLS sessions (MOD-23) is the reliance of the decrypted check on the heuristic TLS detection of tshark on the ports 8443 and 8444 (reproduced with a split ClientHello; what split it in the failed run is unproven), and the capture held all 40 connections, so it was not the capture start or a session open at the stop. A reused source port is a separate, real effect of 100 sessions per scenario (6 in 2200 connections here): it makes the view of the decrypted check and the session table of the runner hold fewer sessions than the capture holds connections.

## [2026-11-12] ingest | ENG-28 the runtime instance test flakes of batch 29

ENG-28 looked at the two failures of `engine/fps-runtime/tests/instances.rs` in batch 29. The code change is in the test file only.

Failure 1, `mixed_session_runs_with_one_data_connection_per_transfer` at line 318 (`one SYN per connection`), was a bug in the test. It put the pair (source host, source port) of every client SYN into a set and asserted that each insert was new. The client sockets bind with `IP_BIND_ADDRESS_NO_PORT`, so the kernel picks the source port at connect time and may give one source host the same port for two connections to different destination ports, here the control connection and a data connection of one instance. A local run of the whole binary reproduced the failure once in 120 runs, and a diagnostic run showed `127.61.0.4:40204` as the source of one SYN to the control port and one to data port 52486. The set now holds the four tuple, which still fails on a second SYN of one connection. No change to the runtime was needed.

Failure 2, `concurrent_instances_that_draw_the_same_data_port_all_succeed` at line 713 (client side counted 16 succeeded flow sessions, not 32), has no proven cause. The job took 6.1 s against about 1.3 s in a passing run, which fits one 5 s timeout in the client (`connect_timeout` or an `expect` of 5000 ms), and the log names no reason. It did not recur in about 650 local runs (plain, next to busy loops, and pinned to one core with a busy loop) or in 1200 runs on the hosted runner (600 of the two tests and 600 of the whole binary, 200 per run on each of three runners). Both tests now assert the failed series, with its labels, before they count successes, so a repeat names the flow and the reason.

Shared page notes: none. The Engine page, the row of the instances tests, carries the four tuple note.

## [2026-11-12] ingest | RLM-15 Packet inter arrival times inside a session

The temporal check of the realism runner has a third property, `packet_gap` (`realism/temporal.py`, report format 0.16.0): the gaps between consecutive packets with payload inside one direction of a session, per application, against a target of a new `temporal.packets` labels section. The constant of that section is paced media: `ms` is one packet time or a list (the sip_rtp fixture has calls of 20 ms and 30 ms), `tolerance_ms` is required, and `within` (default 0.9) is the share of the gaps of each stream that must be on time. Each stream with at least `min_samples` gaps is judged alone, so a call with jittered packets fails among good ones, and the reason names the worst stream, for example `packet gaps of application rtp: 2 of 4 streams are not paced at 20 ms, because more than 10.0% of their gaps are further than 5 ms from the packet time; the worst is the udp stream ... (session 2, client side), where 39.4% of 99 gaps are further than 5 ms from 20 ms`. The other distributions run the KS test on the gaps of all streams together. The evidence is `docs/handoff/RLM-15.md` and `realism/tests/test_packet_gaps.py` (36 tests, one of them on the committed sip_rtp fixture, which passes with `ms: [20, 30]`). We described it in [Realism](Realism#temporal-distribution-check) and in `realism/README.md`.

Decision: packet gaps add no `realism.ks_*` series, because the property label of those metrics in the catalog 0.6.0 has no value for them. Only `realism.check_failures` reports them.

### Shared page notes

- The controller embeds a byte copy of the report schema (`controller/internal/report/schema/realism-report.schema.json`, checked by a Go test). This pull request refreshed it with `cp`, and it regenerated `ui/src/api/schema.d.ts` with `node ui/scripts/gen-api.mjs` (openapi-typescript 7.13.0), because the controller test and the ui workflow fail otherwise. Those two files are the only ones outside `realism/` and the wiki that the change touches, and the coordinator may regenerate both after the merge. The fields that 0.15.0 added to the entry (`target.values` and `streams`) are optional in the schema, so the controller still takes reports of older formats.
- Report format: this change took 0.16.0 after CON-27 took 0.15.0 (the version string in `realism/report.py`, the tests that pin it, the README and the Realism page).
- [Contracts](Contracts): a CON follow up can add the property `packet_gap` (and `payload_size` of both directions) to the values of the property label of `realism.ks_statistic` and `realism.ks_p_value`, so that packet gaps reach `RunReport.realism` as series. Then an RLM change emits them.
- [Modules](Modules): the `rtp_check.py` of sip_rtp and the `hls_check.py` of hls can move into `temporal.packets` labels (`ms: [20, 30]` for sip_rtp), as the module realism job runs `python3 -m realism score` already. This package leaves the scripts in place, because the modules are outside its paths.
- [Testing](Testing): the realism runner list gains `realism/tests/test_packet_gaps.py`, which needs no tool.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. [Realism](Realism) is updated.

## [2026-11-12] plan | Batch 30 merged

The coordinator merged:
- ENG-28 in PR #489, MOD-23 in PR #488, AGT-21 in PR #484, QA-05 in PR #487 and CTL-46 in PR #483.
- CON-27 in PR #485, which the owner approved on 2026-11-11. With the coordinator's leave, the worker also updated the consumers on its branch: the catalog copy, the pins, the fps-stats tables, the host_identity series, report format 0.15.0, the controller schema copy, the CON-23 test counts and the UI types. The coordinator merged main into it after CTL-46.
- In this wrap-up, the Gate 2 scripts (`mix.sh`, `run.sh`, `prove-failure.sh`) allow waivers when either waiver holds. They keyed `--allow-waivers` to the mix waiver only, so with the mix waiver gone the session basis waiver failed the gate. The full 15 application mix itself passed (largest difference 1.442 points, conformance 100%, no parser findings).
- RLM-15 in PR #486. CON-27 took format 0.15.0 first, so the worker merged main and moved to 0.16.0. One qa-gate2 run failed twice on 10 parser findings in its mix stage and passed on a full rerun (QA-11).

What the workers found:
- Gate 2 verdict PASS WITH WAIVERS (QA-05):
  - The controller does not read `expected_bytes`, so the byte basis is waived (CTL-47).
  - The mix waived hls, ldap, mqtt and ntp until AGT-21. This wrap-up clears that waiver in qa-gate2.yml, so the suite's own CI run checks the full 15 application mix.
  - The thinnest margin is HTTPS, at 1.37 of 2 points by nDPI.
  - The run report counts the FTP data connection and the SIP media stream as sessions of their own.
  - `Run.Calibration` is not in the OpenAPI schema (CON-29).
- The http2 session count flake was tshark finding TLS on port 8443 or 8444 only by its heuristic, which misses a ClientHello split after its first bytes (MOD-23, runner fix RLM-18).
- The first runtime flake was a test bug: the kernel may give one source host the same port towards two destination ports. The second, 16 of 32 sessions, is not explained, and the tests now name the failed flow (ENG-28).
- Packet gaps have no KS series in the catalog (CON-28). The sip_rtp and hls timing scripts can become `temporal.packets` labels (MOD-24).
- CON-27 settles that a report holds at most one check of each kind, so the AND of `passed` per kind in `MapRealism` is unreachable.

We applied the shared page notes:
- [Testing](../Testing.md) names the Gate 2 suite and the batch 30 tests and flakes.
- [Controller](../Controller.md) notes that the scenario catalog does not read `expected_bytes`.
- [Implementation Plan](../Implementation-Plan.md) names the Gate 2 waiver.
- [Home](../Home.md) has the batch 30 status line.

The catalog gains:
- CON-28: packet gap and payload size series. It needs owner approval.
- CON-29: run calibration in the REST API. It needs owner approval.
- CTL-47: byte estimates in the scenario catalog.
- CTL-48: the CON-23 wording for every realism metric.
- QA-11: the parser findings of the Gate 2 mix stage.
- RLM-18: TLS on non standard ports in the decrypted check.
- MOD-24: packet gap labels in place of the module timing scripts.
- MOD-25: byte estimates in every module manifest.

### Shared page notes

None.

## [2026-11-12] plan | A module development guide for third party authors

The owner asked that every change to module development be documented so that third parties can develop their own modules. The project had no guide for module authors outside the project. [Modules](../Modules.md) catalogs the first party modules, and `modules/_template/` holds a three line README.

We add the following.

- MOD-26 writes [Module Development](../Module-Development.md), a guide for third party authors, and makes `modules/_template/` a complete starting point that validates.
- [Coding Standards](../Coding-Standards.md) gains a rule. A pull request that changes how a module is written updates the guide in the same pull request. A package whose paths do not include the guide puts the text in its Shared page notes, and the coordinator applies it before merge.

### Shared page notes

None.

## [2026-11-12] ingest | CTL-47 byte estimates in the scenario catalog

CTL-47 makes the controller read the manifest field `expected_bytes`. `registry.Manifest` gets `ExpectedBytes` (scenario name to bytes), and `wiring.Catalog.Scenarios` sets `compiler.Scenario.BytesPerSession` of each scenario from it, so `profile.basis: bytes` and the `throughput_bps` objective compile on a real controller. A scenario without an entry keeps 0 and fails with `ErrNoByteEstimate`, as before. The [Controller](../Controller.md) page describes the change and replaces the paragraph that named the gap.

Tests in `controller/internal/wiring/bytes_test.go`:
- `TestCatalogSetsBytesPerSessionFromManifests` compares the catalog values of the five example scenarios with the `expected_bytes` of the example manifests.
- `TestCatalogCompilesBytesBasisAndThroughputFromManifests` compiles `enterprise_mix_10g.yaml` through the real registry and catalog. It checks the session shares of the bytes basis, the 10 Gbit/s of the worker rates, a `sessions` basis variant with `throughput_bps`, and a `sessions_per_second` objective with the bytes basis.
- `TestCatalogWithoutEstimateFailsWithErrNoByteEstimate` installs a copy of `dns` whose manifest lacks `expected_bytes` and expects `ErrNoByteEstimate` naming `dns/lookup` for the three cases that need an estimate, and success for the `sessions` basis with a session rate.

Findings for the coordinator:
- Only 2 of the 15 manifests under `modules/` carry `expected_bytes` (`hls` and `sip_rtp`). The manifests of the first party `dns` and `http1` modules lack it, although the examples of the same names under `contracts/examples/modules/` have it. Until the dependent MOD package adds a measured estimate to every scenario, a test that uses the bytes basis with the other modules fails with `ErrNoByteEstimate` on a real controller, and `FPS_GATE2_BASIS` in `qa-gate2.yml` must stay. The coordinator removes it after that package merges.
- Neither the registry nor `tools/contracts/validate.py` checks that a key of `expected_bytes` names a scenario of the manifest. A misspelled key shows up only as a missing estimate at compile time. A CON or MOD package could add the rule to the validator, and the guide must then say so.
- The QA-05 observation that the run report counts the FTP data connection and the SIP media stream as sessions of their own is not settled by this package. The guide text below says "one session of the scenario" and leaves that case to MOD-26, who owns the module side.
- Not verified locally: `go build` and `go test` (the sandbox has no Go module proxy). `gofmt -l` is clean, and CI runs the tests.

### Shared page notes

- [Module Development](../Module-Development.md), for the coordinator to apply before merge (the page belongs to MOD-26, whose paths include it, and CTL-47 may not edit it). Add the text below to the section on manifest fields, as the entry for `expected_bytes`. If MOD-26 already has a section or table row for the field, merge the two so the page names the field once. Replace nothing else.

  > #### `expected_bytes`: bytes per session of each scenario
  >
  > `expected_bytes` maps the name of each scenario to the estimated application payload bytes that one session of the scenario moves, in both directions together, with the default parameters of the scenario. Each value is an integer of at least 1, and each key follows the identifier pattern of scenario names (`contracts/schemas/module-manifest.schema.json`, key `expected_bytes`). The schema marks the field as optional, but a module that has scenarios needs an entry for each of them.
  >
  > ```yaml
  > scenarios:
  >   - scenarios/web_get.yaml
  >   - scenarios/web_browse.yaml
  > expected_bytes:
  >   web_get: 17244
  >   web_browse: 70279
  > ```
  >
  > **What the controller does with it.** The controller reads the field into the scenario catalog (`controller/internal/wiring/adapters.go`, `registry.Manifest.ExpectedBytes`) and uses it in two places of the compiler (`controller/internal/compiler/`, see the Test compiler section of [Controller](Controller)):
  >
  > - `profile.basis: bytes`. The test configuration gives byte weights, and the compiler turns them into session shares with `share_i = (weight_i / bytes_i) / sum_j (weight_j / bytes_j)`, where `bytes_i` is your estimate. Sessions at these shares then carry the byte weights.
  > - `load.objective.type: throughput_bps`. The session rate is `objective / (8 * mean bytes per session)`, with the mean taken over the mix. A wrong estimate makes the run miss the objective by the same ratio until the calibration of the run loop corrects it.
  >
  > **What happens without it.** A scenario without an entry has no estimate. A test that uses the bytes basis, or the `throughput_bps` objective, and mixes that scenario fails to compile with the error `no bytes per session estimate` (`ErrNoByteEstimate`), and the message names the scenario as `<module>/<scenario>`. The controller never falls back to session shares, because that would run another mix than the one the test asks for. A test with the `sessions` basis and a session rate or concurrency objective does not need the field. Scenarios in `scenarios-pending/` are not in the manifest and need no entry.
  >
  > **The estimate is a starting point.** During a run the controller measures the real bytes per session and replaces the manifest estimate of a scenario after 20 pooled sessions (`controller/internal/runs/calibrate/`, the Throughput rate calibration section of [Controller](Controller)). A good estimate keeps the first seconds of a run on target, so measure it and do not guess it.
  >
  > **How to measure it.**
  >
  > 1. Run one session of the scenario to its end with the default parameters, in a test of your module, as `modules/hls/tests/scenarios.rs` does.
  > 2. Add the payload bytes of every connection that the session opens, client to server and server to client. `modules/hls/tests/scenarios.rs` does this with `c2s().len() + s2c().len()` over `net.conns()`.
  > 3. Write the result into the manifest as an integer. Round to a figure you can reproduce, since the value is an estimate and the calibration corrects the rest.
  > 4. Keep the estimate true. A test like `default_parameters_move_the_expected_bytes` in `modules/hls/tests/scenarios.rs` reads `expected_bytes` from the manifest, runs each scenario, and fails when the measured bytes differ from the estimate by 2 percent or more. Add the same test to your module, so that a change of a template or a fixture that alters the size of a session also changes the manifest.
  >
  > The schema defines the estimate as application payload bytes. It holds for the default parameters, so a test configuration that sets a size parameter such as `body_size` moves more or fewer bytes than the estimate says, and the calibration absorbs the difference.
  >
  > Neither the registry nor `tools/contracts/validate.py` checks that a key names a scenario of the manifest, so a misspelled key surfaces only as the missing estimate of the scenario that you meant. Check the keys against the `scenarios` list yourself.

- [Controller](../Controller.md): applied in this pull request, because the page is the CTL component page. The paragraph that said the catalog does not read `expected_bytes` now describes the change, and the `wiring.Catalog` row of the interface table names `BytesPerSession`. Nothing is left to apply.
- [Contracts](../Contracts.md): the row of `expected_bytes` in the table of additions names CTL-21 as the reader. Add CTL-47, which reads the field into the scenario catalog.
- [Testing](../Testing.md): nothing new. The tests run with `make test-ctl`.
- [Home](../Home.md) and [Implementation Plan](../Implementation-Plan.md): the Gate 2 criterion still holds only with a waiver until the dependent MOD package adds measured estimates to every manifest and the coordinator removes `FPS_GATE2_BASIS` from `qa-gate2.yml`.

## [2026-11-12] ingest | CON-28 Packet gap series in the metric catalog

The metric catalog moves from 0.7.0 to 0.8.0 (`contracts/changes/CON-28.md`, approved by the owner on 2026-11-12). The label `property` of `realism.ks_statistic` and `realism.ks_p_value` gains `packet_gap` (both directions pooled), `request_gap` (client streams), and `response_gap` (server streams), so the packet gaps of RLM-15 reach `RunReport.realism` as series. The same pull request carries the consumers, which the coordinator authorized: the controller catalog copy, the version pins, the label values in `engine/fps-stats/src/catalog.rs`, the realism runner (`realism/temporal.py` emits the series, report format 0.17.0, the report schema, the controller copy of the schema, and `ui/src/api/schema.d.ts`), the mapping of the new values in `controller/internal/report/realism.go`, the example counts of `realism_con23_test.go` (23 cases), and the pages [Contracts](Contracts) and [Realism](Realism) with `realism/README.md`.

Decisions.

- `payload_size` is not a catalog value. The sizes already have `request_bytes`, `response_bytes`, and `both` (CON-22 names the first two as the `payload_size` comparisons by direction), so a second name would duplicate the series. The runner still does not emit `both` for the sizes of both directions, which needs no contract change and stays a later RLM change.
- A paced comparison (the `constant` target of a packet gap) carries no KS series: its statistic is the share of gaps outside the tolerance and its p value is 0 or 1, which are not what the metrics describe. `realism.check_failures` shows its failure.
- The direction is part of the value (`request_gap`, `response_gap`, `packet_gap`), as for the sizes, so the catalog needs no new label and two comparisons of one application never share a series.

### Shared page notes

- [Module Development](Module-Development): none. `temporal.packets` of the labels file is unchanged, so a module author writes no fixture label differently.
- [Testing](Testing): none. The tests are in `realism/tests/test_packet_gaps.py` and `realism/tests/test_check_metrics.py`.
- Report format: this change took 0.17.0 after RLM-15 took 0.16.0. RLM-16 may also bump the format, so the coordinator checks the number at merge.

## [2026-11-12] ingest | CTL-48 The CON-23 property wording for every realism metric

`report.MapRealism` words `property` of every mapped metric as the examples of `contracts/examples/realism/check-metrics.yaml` do (`failures of the temporal check`, `parser errors of http1 by tshark`, `decrypted TLS sessions`, `ttl deviations of client SYN packets`, `mix error of http1 by ndpi`, and the rest), in one function, `metricProperty`, which depends on the metric and its labels and not on the row that gives the target. CTL-46 had done it for the KS metrics and the conformance ratio only. A metric that the examples do not name, and a series without a label that its wording needs, keep the name followed by the labels. `TestMapRealismCON23Examples` no longer leaves `property` out of the comparison, so every case of `check-metrics.yaml` compares it. The wording is in [Controller](Controller#realism-reports-attached-to-a-run).

Decision: the wording no longer depends on whether the entry that gives the outcome was found. A conformance ratio or KS metric that finds no entry, which a conforming document never causes, now reads `conformance of other by stub` and not `realism.conformance_ratio of application other, classifier stub`, and `TestMapRealismFallback` follows.

### Shared page notes

- [Testing](Testing), [Home](Home), [Implementation Plan](Implementation-Plan), [Module Development](Module-Development): none.
- Counts: `realism_con23_test.go` pins 10 check kinds and 21 cases. CON-28 may add cases to `check-metrics.yaml`, so the merge with `origin/main` must update those numbers.

## [2026-11-12] ingest | QA-11 The parser findings of the Gate 2 mix stage

A failed parser error check of Gate 2 now names each finding in the job log. The report of `gate2_report.py` has a `Parser findings` section for the mix (and one for each module with findings), and the mix stage runs the new `mix_findings.py`, which prints a line for each finding with its place in the capture, the facts of its session, and the two causes that a finding without a protocol fault has had so far (a capture boundary, `cut`, and two connections of one 5-tuple, `reused_tuple`). `mix.sh` prints the packet count and the first and last packet time of the capture, and `mix/parser-findings.json` keeps the same facts. `prove-failure.sh` has a fourth proof, and its module proof now checks that the report names the finding. The evidence is `docs/handoff/QA-11.md`, `tests/gates/gate2/test_mix_findings.py`, and `test_gate2_report.py` (63 tests in the suite).

Cause of the findings: the first run of this branch that failed (run 43233842055, attempt 3) had 31 tshark findings and none from Zeek. The log named them: one `pcp` malformed packet in an `http2` session on TCP 44322, and 30 `manolito` malformed packets in an RTP stream (`aux`) on UDP 41170. The kernel picks the client port of a session at random, and tshark 4.2.2 binds 922 TCP and UDP ports to a dissector, among them TCP 44322 (`pmproxy`) and UDP 41170 (`manolito`), so tshark decoded the payload with a dissector that does not fit it. This is the likely cause of the 10 findings of PR 486 too, whose artifacts the sandbox could not read. The named rule is the port collision rule: a tshark finding does not count when the client port of its session is bound to a dissector for the transport and the server port is not bound to the same dissector. It needs a `parser-findings.json` that lists every finding of the realism report, never applies to Zeek, and leaves the finding in the log and the report marked `not counted`. We described it in [Gates](Gates#parser-findings-and-the-port-collision-rule) and in the README of the suite.

Findings:

- The two reports of PR 486 after the first failure were not two failures of the mix. Job logs can be read with `gh api repos/OWNER/REPO/actions/jobs/ID/logs` even where artifacts cannot. Attempt 1 failed the mix job with 10 findings. The mix job of attempt 2 passed with 0 findings (client run `run_fff8389d...`), and the report jobs of attempts 2 and 3 judged the artifact of attempt 1 (client run `run_a48cc9ec...`), because a rerun of failed jobs leaves two artifacts named `gate2-mix` and `actions/download-artifact` takes one of them by an id order that does not follow time (the older artifact had the higher id). Attempt 4 passed because its jobs all ran again and the new artifact was the one that the download took. This is a defect of `.github/workflows/qa-gate2.yml`, outside the paths of QA-11, so the coordinator applies it (see the Shared page notes).
- The port collision rule is in the suite for now, as QA-09 put the reuse rule there before RLM-17 moved it into `ZEEK_STATE_WEIRDS`. The better place is the realism runner: a follow up in the RLM workstream can make `TsharkRunner` or the parser error check leave out the findings of a session whose client port is bound to a dissector, and then the suite drops the rule.
- The module stage has no such rule. Its captures hold 16 to 200 sessions, so a client port that collides is unlikely, and a collision there would still fail the gate and name the finding.
- I did not narrow the port range of the namespace (`net.ipv4.ip_local_port_range`) to ports without a dissector: 39 ports at 32768 or above are bound, the free interval above 60001 holds only 5,534 ports, and the smaller range would raise the reuse of 5-tuples that QA-09 saw.
- Zeek is not installed in the sandbox. The mix stage, `prove-failure.sh --only mix`, and the three runs in a row ran in CI only. The unit tests, `ruff`, `mypy --strict`, `shellcheck`, `prove-failure.sh --only report` on fixture results, and the `mix_findings.py` smoke test on `modules/ftp/fixtures/ftp.pcapng` (with the real `tshark -G decodes`) ran locally.

### Shared page notes

- `.github/workflows/qa-gate2.yml` (coordinator, one line in each of these steps): add `overwrite: true` to the `with:` of every `actions/upload-artifact@v4` step that uploads `gate2-modules`, `gate2-mix`, `gate2-mix-capture`, `gate2-image`, and `gate2-report`, so that a rerun replaces the artifact of the earlier attempt instead of adding a second artifact with the same name. Without it, the report job can judge the files of an earlier attempt after a rerun of failed jobs.
- [Testing](Testing): the line about the Gate 2 suite can add `mix_findings.py` and its test file, and say that a failed parser error check names its findings in the job log.
- [Home](Home), [Implementation Plan](Implementation-Plan), [Module Development](Module-Development): none. [Gates](Gates) is updated.

## [2026-11-12] ingest | RLM-16 Deliver the realism report to the controller

`python3 -m realism score` has an option `--attach-run ID` (`realism/deliver.py`) that PUTs the report it wrote to `PUT /v1/runs/ID/realism` (`attachRealismReport`) and reports the answer: the count of results and whether the report replaced one on 200, and the problem detail with every finding pointer on 409 and 422. The token is read from `--token-file`, `FPS_TOKEN_FILE`, or `FPS_TOKEN`, never from the command line. The evidence is `realism/tests/test_deliver.py` (a fake controller on loopback that records the request, with tests of the token sources and precedence, the redaction, the refused redirect, the refused plain http, the 409 and the 422). We described it in [Realism](Realism#delivery-to-the-controller) and in `realism/README.md`.

Decisions: a report is delivered whether its checks pass or fail, and the exit code is 2 when the controller does not accept it, otherwise the exit code of the checks. `score` now sets `allow_abbrev=False`, because argparse would have read `--token SECRET` as `--token-file SECRET` and printed the secret in an error. The report format stays 0.16.0, so there is nothing to bump against CON-28.

### Shared page notes

- [Testing](Testing): the realism runner list gains `realism/tests/test_deliver.py`, which needs no tool.
- [Controller](Controller): none, the endpoint is as CTL-41 documented it.
- Module Development: not affected. The option is for operators and CI, and a module author scores a fixture with the same command as before.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none.

## [2026-11-12] ingest | MOD-26 module development guide

MOD-26 replaces the placeholder of [Module Development](../Module-Development.md) with a guide for third party module authors. Every statement of the guide names the file or contract that it rests on. The package also makes `modules/_template/` a complete starting point and adds `mk/mod-template.mk` with the target `lint-mod-template`, which validates the template through `tools/contracts/validate.py`.

What the guide records about the gap between the documents and the code, each of which the Gaps section lists.

- The manifest accepts any path for `extension.wasm`, and the agent loads only the file `extension.wasm` at the module root.
- The agent calls only the `render` and `on-close` hooks. There is no guest SDK, example, or build instruction for a WebAssembly component.
- The agent refuses settings for any module without native functions, so a third party module cannot use `settings`.
- Nothing compares `engine_api` with the engine version, and the catalog does not read `expected_bytes` yet (CTL-47).
- There is no signing command, no distribution of module trees to agents, and no registry outside one controller. The Python SDK `install_module` cannot send the signature headers.
- The registry knows five reserved names and `validate.py` knows eight. The validator does not check the license, file name characters, or links, which the registry does.
- Decision D10 still has the status Proposed.

### Shared page notes

The coordinator applies these before merge.

1. Add `.github/workflows/mod-template.yml`, which runs the template lint in CI. The package may not add it. The text follows, modelled on `mod-dns.yml`.

```yaml
# SPDX-License-Identifier: GPL-3.0-only
#
# Workflow of the module template under modules/_template/. It proves that a copy
# of the template validates, so the guide docs/wiki/Module-Development.md never
# starts a reader from a broken module.
name: mod-template

on:
  push:
    branches: [main]
    paths:
      - modules/_template/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-template.mk
      - .github/workflows/mod-template.yml
  pull_request:
    paths:
      - modules/_template/**
      - tools/contracts/**
      - contracts/schemas/**
      - mk/mod-template.mk
      - .github/workflows/mod-template.yml

permissions:
  contents: read

jobs:
  module:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -m pip install -r tools/contracts/requirements.txt
      - run: make lint-mod-template PYTHON=python
```

2. Link [Module Development](../Module-Development.md) from Home and from the sidebar.
3. The heading of `contracts/README.md` reads "Contracts v0.2", although the schemas are manifest v0.4 and scenario v0.6. The CON owner may correct it.
4. The CON owner may decide whether the manifest `extension.wasm` path should be fixed to the file name that the agent loads, or the agent should honor the path.

## [2026-11-12] ingest | CON-30 module manifest rules that match the registry and the agent

CON-30 (module manifest v0.5, `contracts/changes/CON-30.md`) closes the gaps that MOD-26 listed between the module contract and the code. The manifest schema allows only the constant `extension.wasm` for `extension.wasm`, because the agent loads only that file at the module root. `tools/contracts/validate.py` now applies the registry rules for the license, file names, links, and named files, and it checks that a key of `expected_bytes` names a scenario. `contracts/README.md` keeps its heading "Contracts v0.2", which names the engine API generation and not a stale contract version (the controller test `TestCapabilitiesVersions` reads it), says so, and names the version of every contract. The schema description of the reserved module types now says what is true. [Contracts](../Contracts.md) names manifest v0.5.

What the package found, which the coordinator and the owner may want to act on.

- The registry does not refuse an `expected_bytes` key that names no scenario, although the work package listed it with the registry rules. Only the validator checks it. A follow up in `controller/internal/registry/` (`checkTree`) can add the check.
- The registry knows five reserved names and the validator eight. The validator was already a superset, so no module that the registry refuses passes it. The disagreement stays in the other direction: the registry accepts `profiles`, `dist`, and `all`. A follow up in `reservedModuleNames` closes it.
- Constraining the schema breaks `TestParseManifestRenderHook` in `controller/internal/registry/registry_test.go` (it uses `wasm: dns.wasm`) and the generated `ui/src/api/schema.d.ts`, both outside the paths of this package. The change entry names the fixes.
- No reader rejects the reserved module types `tunnel`, `strike`, `evasion`, and `fuzzer`. The package corrected the schema text and added no rejection.

### Shared page notes

The coordinator applies these to `docs/wiki/Module-Development.md` before merge, because the page is not in the paths of this package. Each item gives the exact text to find and the exact text that replaces it. A replacement that is a whole section or list item says so. The package closes gaps 4 (the path part) and 8 of the Gaps section, and the guide must list no gap that it closes.

1. **The contracts at a glance.** In the table row `| Module manifest | v0.4 | ...`, replace `v0.4` with `v0.5`.

2. **Table of manifest fields, row `license`.** Replace the whole row with:

   `| `license` | An SPDX expression, see [Licenses](#licenses). The schema checks the length, and `validate.py` and the registry check the expression. | Schema (length), `validate.py`, registry |`

3. **Table of manifest fields, row `expected_bytes`.** Append to its meaning column, after `see [below](#expected_bytes-bytes-per-session-of-each-scenario).`, the sentence ` `validate.py` rejects a key that names no scenario of `scenarios`.` and replace the consumers column `Controller compiler` with `Controller compiler, `validate.py` (keys)`.

4. **Table of manifest fields, row `extension`.** Replace the whole row with:

   `| `extension` | `wasm`, which must be the text `extension.wasm` because the agent loads only that file at the module root, and `hooks` (a non empty list from `on_open`, `on_data`, `on_timer`, `on_close`, `render`). | Schema, `validate.py`, registry, agent |`

5. **Subsection `expected_bytes`.** After the sentence `Each value is an integer of at least 1, and each key follows the identifier pattern of scenario names (...)` add the sentences: `Each key must also be the name of a scenario that `scenarios` lists, and `validate.py` reports a key that is not (a typo in a key leaves the real scenario without an estimate). The registry does not check the keys yet.` Replace the sentence `Scenarios in `scenarios-pending/` are not in the manifest and need no entry.` with `Scenarios in `scenarios-pending/` are not in the manifest, need no entry, and may not have one.`

6. **Module layout, rule 2** (the numbered rule that starts `Every path that the manifest names is relative`). Replace its last sentence `so a file with a space in its name is refused at install although the validator accepts it.` with `so a file with a space in its name is refused at install, and `validate.py` refuses it as well (CON-30).` Replace rule 3 (`The tree holds no symbolic link...`) with: `3. The tree holds no symbolic link and no special file. The registry, the digest, and the agent refuse one (`registry/digest.go`, `registry/archive.go`, `modules.rs`), and `validate.py` reports one (`tree_problems`). A link as the module directory itself is fine for the validator, which is how the first party targets validate a module.`

7. **Names.** Replace the whole second sentence group from `The registry refuses only` to the end of the paragraph with:

   `The registry refuses only `vars`, `session`, `last`, `true`, and `false` (`controller/internal/registry/manifest.go`, `reservedModuleNames`), so a module named `profiles`, `dist`, or `all` passes the install and fails the validator, which rejects all eight. Treat all eight as reserved.`

8. **Module types.** Replace the paragraph that starts `The schema comment says that v1 agents reject the reserved types` with:

    `The schema description names `tunnel`, `strike`, `evasion`, and `fuzzer` as reserved. The schema accepts them and no reader rejects them, so a manifest of such a type validates and installs, and no engine behavior exists for it. The one rule that depends on the type is the `raw` action, which the validator and the engine allow only for `strike` and `fuzzer` modules (`tools/contracts/validate.py`, `RESERVED_ACTION_TYPES`, and `engine/fps-flow/src/check.rs`). Because no type admits it today, do not write `raw`.`

9. **Licenses.** Replace the last sentence `The validator checks none of this (it reads only the schema's minimum length), so a module with an unlisted license validates and fails at install.` with `The validator applies the same parser and the same lists (`tools/contracts/validate.py`, `license_problem`), and a test compares them with the Go source, so a module with an unlisted license fails the validator and not only the install.`

10. **WebAssembly extensions, table row `File name`.** Replace the whole row with:

    `| File name | The agent compiles the file `extension.wasm` at the root of the module tree. The schema allows no other value for `extension.wasm` in the manifest (CON-30), and a module that ships the file needs no `extension` key for the agent to load it | `engine/fps-runtime/src/extension.rs` (`EXTENSION_FILE`), `modules.rs`, `contracts/schemas/module-manifest.schema.json` |`

11. **Validate, numbered list, item 2.** Replace the whole item with:

    `2. **Module rules.** The directory name equals `name`, the name is not reserved, the license is on the allow list, every file and directory of the tree has a path of letters, digits, `_`, `.`, and `-`, the tree holds no symbolic link, no module requires itself, function and parameter names are unique, parameter defaults match their types, every path that `scenarios`, `assets`, `fixtures`, and `extension.wasm` names is a regular file of the tree, and every key of `expected_bytes` names a scenario of `scenarios`.`

12. **Validate, the paragraph that starts `The validator does not check everything that the controller checks at install.`** Replace the whole paragraph with:

    `The validator applies the rules that the registry applies to a tree: the license, the file names, links, and named files (`tools/contracts/validate.py`, `license_problem`, `tree_problems`, `names_regular_file`). It is stricter than the registry for the reserved names `profiles`, `dist`, and `all` and for the keys of `expected_bytes`. It does not check the `settings` schema or the signature, and it never runs extension code. Check these by hand before you package.`

13. **Upload, the list of registry checks.** Replace item 4 `**Semantic rules.** Function names are unique, `render` is listed when functions and an extension exist, and the name is not reserved.` with the same text and add ` `validate.py` reports each of them.`

14. **Before you publish.** Replace the bullet `- `license` is on the allow list, and `provenance` states the real source.` with `- `license` is on the allow list, which `validate.py` checks, and `provenance` states the real source.` Replace the bullet `- The tree holds no symbolic link and no file name outside the `relpath` characters.` with `- The tree holds no symbolic link and no file name outside the `relpath` characters, which `validate.py` checks.`

15. **Gaps.** Replace gap 4 with:

    `4. **No WebAssembly toolchain for authors.** The host exists, and the repository gives no SDK, example, or instructions. Only `render` and `on-close` run (`engine/fps-runtime/src/extension.rs`).`

    Replace gap 7 with:

    `7. **Declared and not enforced.** `engine_api` is read by nothing that compares it with an engine version, `assets` and `fixtures[].expect` are never read beyond the existence of a file, and `provides` and the version of `requires` document only (`controller/internal/registry/manifest.go`, `tools/contracts/validate.py`). A search of `controller/`, `engine/`, and `realism/` found no other reader. The module types `tunnel`, `strike`, `evasion`, and `fuzzer` are reserved in the schema text and no reader rejects them.`

    Replace gap 8 with:

    `8. **The registry is looser than the validator in two places.** It accepts the names `profiles`, `dist`, and `all`, which the validator rejects, and it does not check that a key of `expected_bytes` names a scenario (`controller/internal/registry/manifest.go`, `reservedModuleNames`, and `registry.go`, `checkTree`). Both are safe for the author, because a module that validates also installs.`

    Gap 9 and gap 10 keep their text and their numbers.

## [2026-11-12] ingest | The raw action in the engine

ENG-29 (issue #523) makes the engine run the `raw` action of scenario contract v0.6. The compiler of `fps-flow` decodes the hex string at load time and emits `Op::Send` of `Template::literal(bytes)`, so the interpreter writes the bytes on the session as it writes any send, and no template parser reads them. `fps-interp` needed no change. The contract check already refused `raw` in a module that is not of type `strike` or `fuzzer`, and a scenario loaded without a module context, with `LoadError::ReservedAction`. The runnable program no longer fails with `Unsupported` for the action.

The tests are the following.
- `engine/fps-runtime/tests/raw.rs` builds a module of type `strike` in the test, with no dependency on `modules/strike/`. A client runtime writes 30 bytes with `raw`, which hold `{{ x }}`, two NULs, `}}`, and 0xff, to a plain `TcpListener`. Five sessions succeed, `bytes_tx` is 150, and the listener reads the exact bytes of every session. The same scenario in a module of type `app`, `tunnel`, `evasion`, `transport`, `host`, or `content` fails to load with `ReservedAction` and the message `flow 'a': client: action 2: 'raw' is reserved for module types ["fuzzer", "strike"]`.
- Unit tests in `program.rs` cover strike and fuzzer modules in the three loader modes, `raw` inside `loop` and `branch`, every other module type in two modes, a load without a module context, and bad hex.
- `engine/fps-flow/tests/fixtures.rs` loads the existing fixtures `st/scenarios/raw_ok.yaml` and `fx/scenarios/raw_reserved.yaml`, and no longer tolerates `Unsupported` for a raw fixture.

What the package does not cover:
- A UDP flow sends the bytes as one datagram through the same send op. The tests cover TCP end to end and UDP only as far as the compiled program.
- Stateless SYN floods and large spoofed source pools need packet level sending that a write on a session socket does not give. MOD-29 writes down what they would need from the engine.
- A run through the agent was not made, because the strike module belongs to the owner (MOD-27 to MOD-29). The agent loads a scenario with `Scenario::parse_instance` and the context of its module (`engine/fps-agent/src/modules.rs`), the same call that the new tests make.

### Shared page notes

[Module Development](../Module-Development.md) must change, because a module author can now write `raw` and have it run. The page belongs to the MOD workstream and not to this package, so the coordinator applies the three edits below before the merge. Each edit shows the exact replacement text.

1. In the table of what works today, replace the row

   `| Use the types `tunnel`, `strike`, `evasion`, and `fuzzer`, or the `raw` action | Not supported. The schema accepts the types, and the specification reserves them. | `docs/spec/specification.md`, `tools/contracts/validate.py` |`

   with the two rows

   `| Use the types `tunnel`, `evasion`, and `fuzzer` | Not supported. The schema accepts the types, and the specification reserves them. | `docs/spec/specification.md`, `tools/contracts/validate.py` |`

   `| Write bytes without templating with the `raw` action | Works in a module of type `strike` or `fuzzer`, see [Module types](#module-types). Any other module type fails to load. | `engine/fps-flow/src/check.rs`, `engine/fps-flow/src/program.rs` |`

2. In the section Module types, replace the paragraph that starts with `The schema description names` with the following text. The table row `| `tunnel`, `strike`, `evasion`, `fuzzer` | Reserved | Not supported. |` stays as it is, except that `strike` and `fuzzer` leave it and get the row below it.

   Table rows:

   `| `tunnel`, `evasion` | Reserved | Not supported. |`

   `| `strike`, `fuzzer` | Reserved | Write scenarios that use the `raw` action. The engine runs no other behavior for these types. |`

   Paragraph:

   `The schema description names `tunnel`, `strike`, `evasion`, and `fuzzer` as reserved. The schema accepts them and no reader rejects them, so a manifest of such a type validates and installs. The one rule that depends on the type is the `raw` action, which the validator and the contract check of the engine admit only in `strike` and `fuzzer` modules (`tools/contracts/validate.py`, `RESERVED_ACTION_TYPES`, and `engine/fps-flow/src/check.rs`). A module of any other type that uses `raw`, in a loop or a branch arm as well, fails to load with the error `ReservedAction`, which names the action and the two types that may use it, for example `flow 'a': client: action 2: 'raw' is reserved for module types ["fuzzer", "strike"]`. In a `strike` or `fuzzer` module the engine runs the action: it decodes `hex` once at load time and writes the bytes on the session exactly as given (`engine/fps-flow/src/program.rs`, ENG-29). The bytes are not a template, so `{{` and `}}` in them stay as written, and the engine draws nothing from the session generator for them. On a TCP flow the bytes join the stream, and on a UDP flow they form one datagram of at most 65,507 bytes, as with `send`. The action writes on the session socket of the flow and nothing more. It does not send stateless packets such as a SYN flood, and it does not forge source addresses, so a scenario that needs either of them cannot be written yet.`

3. In the table of actions, replace the row of `raw` with

   `| `raw` | `hex` | Only in `strike` and `fuzzer` modules. Writes the decoded bytes without templating. `hex` is an even number of hexadecimal digits with no spaces, and at least one byte. Any other module type fails to load with `ReservedAction`. |`

The page [Engine](../Engine.md) is in this package and already describes the action, the error, and the tests. The line `A strike scenario with `raw` therefore validates and installs, and the agent refuses to run it.` of the old paragraph is gone in the replacement above, and no other page says that the engine refuses `raw`. `contracts/README.md` needs no edit, because it states only the rule on the module type.

## [2026-11-12] plan | Batch 31 merged

The owner approved CON-28 and CON-29 on 2026-11-12, and asked that every change to module development be documented so that third parties can develop their own modules.

Before the batch, the coordinator added MOD-26 and a rule in [Coding Standards](../Coding-Standards.md) in PR #501. A pull request that changes how a module is written updates [Module Development](../Module-Development.md) in the same pull request. The worker brief carries the same rule.

The coordinator merged:
- RLM-16 in PR #505, CTL-48 in PR #503 (after it merged main with CON-28), and CON-28 in PR #507 (catalog 0.8.0, report format 0.17.0).
- MOD-26 in PR #508. On its branch the coordinator added the `mod-template` workflow from its shared page notes and linked the guide from Home and the sidebar.
- QA-11 in PR #506. On its branch the coordinator set `overwrite: true` on every artifact upload of qa-gate2.yml, so a rerun never judges an earlier attempt's files.
- CTL-47 in PR #504. On its branch the coordinator applied its shared page notes before merge: the `expected_bytes` subsection of the guide, the removal of the guide's statements that the controller does not read the field, and CTL-47 as a reader in [Contracts](../Contracts.md).

CON-29 was closed without a change. `Run.calibration`, with its multipliers, has been in the REST contract since CON-14. The coordinator had written the package from a QA-05 finding without checking the contract. The real gap is the Gate 2 report (QA-12).

What the workers found:
- The guide lists gaps between the contract and the code that third party authors meet (CON-30). Native crates are first party only under D10, which is still Proposed. The SDK cannot upload a signed module, and settings work only for modules with native functions.
- Only hls and sip_rtp of the 15 manifests carry `expected_bytes`, so the Gate 2 byte basis waits for MOD-25.
- tshark port collisions explain the Gate 2 parser findings that QA-11 could reproduce. The original 10 findings of PR #486 are not proven to be the same.
- The `score` command no longer accepts abbreviated options, so a token can never be read as a token file (RLM-16).

We applied the shared page notes:
- [Testing](../Testing.md) names the batch 31 tests.
- [Home](../Home.md) has the batch 31 status line.

The catalog gains:
- CON-30: module manifest rules that match the registry and the agent. It needs owner approval.
- QA-12: calibration in the Gate 2 report.
- RLM-19: the port collision rule in the realism runner.

### Shared page notes

None.

## [2026-11-12] ingest | MOD-25 byte estimates in every module manifest

MOD-25 gives every scenario of the 12 first party modules that had none an `expected_bytes` entry measured from the module tests, corrects the four hand written `sip_rtp` estimates, and adds a guard test `default_parameters_move_the_expected_bytes` to each of the 14 modules with scenarios (`hls` had one). The guard runs every scenario of the manifest with its default parameters, adds the payload bytes of both directions of every connection, and fails at a difference of 2 percent or more. It also fails for a key of `expected_bytes` that names no scenario, which the validator does not check. The first CI run of this branch removed `FPS_GATE2_BASIS` from `.github/workflows/qa-gate2.yml`, and the mix failed on the bytes basis (see the findings), so the variable stays in the workflow and the waiver continues.

What was measured:
- Scenarios whose sizes come from the session generator vary a lot between sessions (`ftp/retr_epsv` between 46000 and 413000 bytes, the mail scenarios between 36000 and 650000). Their guard averages over `ESTIMATE_SESSIONS` session ids under the seed 42 (100 for `ftp`, `smtp`, `imap`, `pop3`, 40 for `ssh`, 20 for the others, 10 for `smb2`), so the estimate is reproducible. A mean over 20 sessions moved by up to 10 percent against the mean over 100, so the estimate of the random scenarios still has an error of a few percent, and the calibration of the run corrects it.
- TLS scenarios count the plaintext above the TLS layer (`Run::c2s` and `Run::s2c`), and the plaintext before STARTTLS counts. UDP flows count datagram payloads. Spawned flows count through `net.conns()` (the FTP data connection, the RTP media).
- The values are rounded to three significant digits from 1000 bytes up.
- `sip_rtp` had hand written values 12 to 21 percent above the measurement for `call_pcma` (175000, measured 154030), `call_g729` (50000, 41276), `call_opus` (150000, 133646), and `busy` (1800, 1574). `call_pcmu` was right.
- `modules/_template/` has 1280, which is exactly 256 plus 1024. `content` has no scenarios, `tls` has no manifest, and `strike` is MOD-27's.

[Module Development](../Module-Development.md) now says in "How to measure it" that a scenario with drawn sizes needs the mean over many session ids, what counts as payload for TLS, datagrams, and spawned flows, how the first party manifests round, and that the guard also checks the keys. [Modules](../Modules.md) has a section "Byte estimates".

Findings for the coordinator:
- **qa-gate2 on the bytes basis fails, so `FPS_GATE2_BASIS` stays.** Run 43262436363 (commit 51af583) removed the variable. The mix ran with `basis bytes, waived none` and every other row passed (the controller compiled the bytes basis from the staged manifests), but the byte shares missed the 2 point tolerance. Largest differences, run metrics against the weight: `ftp` +7.84 points (18.84% for 11%), `sip_rtp` +4.42, `smtp` -2.29, `pop3` -2.08, `imap` -1.99, `http2` -1.59, `ssh` -1.66, `smb2` -1.41, `http` (http1 and hls) -0.77 (nDPI gives the same picture). The scenario totals show the cause: `ftp/retr_epsv` moved 3880 bytes per counted session against the 7765 of `mix.yaml`, and `sip_rtp/call_pcmu` 18615 against the 37230 of `mix.yaml`, which is half. The run counts the FTP data connection and the RTP media stream as sessions of their own, so the calibration of CTL-12 and CTL-21 measures half the real bytes per scenario session and doubles the session share of these two scenarios. The estimates of the manifests do not decide this, because the stage replaces the manifest value of every mix scenario with the `mix.yaml` value. A fix belongs to the controller or the run report (count a spawned flow with the session that opened it, or count bytes per scenario session), or the `mix.yaml` estimates must become the halves that the calibration measures, which hides the defect. Not forced here, as instructed.
- `tests/gates/gate2/test_mix_config.py::test_the_stage_puts_required_modules_first_and_sets_the_estimates` fails with this package, because it asserts that the staged `ssh` manifest has exactly the one key `remote_command` (`assert ssh["expected_bytes"] == {"remote_command": want}`), which was true while the `ssh` manifest had no estimates. The file belongs to QA-05 and is outside the paths of MOD-25, so I did not edit it. The coordinator applies the one line change `assert ssh["expected_bytes"]["remote_command"] == want` on the branch before merge.
- The Gate 2 suite stages its module trees with the estimates of its own `mix.yaml` for the scenarios of the mix (`mix_config.py`, `stage_modules`), and those estimates assume the mix parameters (for example `body_size` 20000). The manifest values of MOD-25 are the default parameter values, so the two sets differ on purpose. Once the bytes basis passes, the `mix.yaml` column `expected_bytes` and the stage step could be replaced by the manifests, which needs the mix to run on default sizes or a per entry override, and is a QA decision.
- `mix.yaml` says the run report seems to count the FTP data connection and the SIP media stream as sessions of their own. The manifest values count them with their scenario session, as the schema defines. If the controller calibration divides the bytes by those counted sessions, `ftp` and `sip_rtp` estimates there would look about twice too high. Nobody settled this, and the first qa-gate2 run on the bytes basis shows whether it matters.
- qa-gate2 could not run locally (it needs root, namespaces, and Zeek); the CI run above is its only result. The guard tests of the 14 crates ran here with `cargo test --offline -p <crate> --test scenarios default_parameters`. The disk of the sandbox was full, so the build used a tmpfs target directory.

### Shared page notes

- [Gates](../Gates.md): the bullet "Most module manifests have no `expected_bytes`" is obsolete, because every manifest of a module with scenarios carries the estimates (the staging of `mix.yaml` still replaces them for the mix scenarios). The bullet "The byte basis" stays true for the waiver, and it should add the cause above: with the bytes basis the mix misses by up to 7.84 points because the run counts the FTP data connection and the RTP media as sessions.
- `tests/gates/gate2/README.md` (QA-05 paths): the row `FPS_GATE2_BASIS` and the paragraph on the second waiver describe the waiver that the workflow still sets, so they stay correct. The header comment of `tests/gates/gate2/mix.yaml` says that most manifests lack `expected_bytes`, which no longer holds.
- [Implementation Plan](../Implementation-Plan.md): the Gate 2 criterion line "The suite passes with one waiver until the controller reads `expected_bytes` (CTL-47) and the manifests carry it (MOD-25)" stays as it is until the mix passes on the bytes basis.
- [Home](../Home.md): none.
- [Testing](../Testing.md): the section "Testing a new module" may name the guard test as a fifth proof. The text to add: "The estimate of each scenario in `expected_bytes` holds. A test named `default_parameters_move_the_expected_bytes` runs the scenarios at the default parameters and fails at a difference of 2 percent or more (MOD-25, see Module Development)."

## [2026-11-12] ingest | QA-12 calibration in the Gate 2 report

QA-12 makes the Gate 2 mix stage record and show how the throughput calibration moved the client run. `mix.sh` stores `GET /v1/runs/{id}` of the client run as `mix/run.json`, and `gate2_report.py` renders a `Calibration` section beside the byte shares with the last step of `Run.calibration`: step count, time, factor, target, session rate, and per mix entry the bytes per session, the measured flag, and the multiplier. A run with no step, and a last step without multipliers (the session basis waiver), get a sentence that says so. The section is information and does not change the verdict. Six unit tests in `test_gate2_report.py` cover the shown step, no calibration, no multipliers, the fallback, a malformed value, and the unchanged verdict.

Findings.

- `GET /v1/runs/{id}/report` builds its `run` object with the same `runs.ToAPI` (`controller/internal/report/report.go`), so `mix/run-report.json` already carries `run.calibration`. The report reads it from there when `mix/run.json` is absent, as in the output of an earlier run. The separate fetch follows the work package and keeps the file the contract names as the source.
- Not run here: the mix stage itself (it needs root, `ip`, tcpdump and the built controller and agent). The `qa-gate2` workflow is the end to end check.

### Shared page notes

None.

## [2026-11-12] ingest | RLM-18 TLS on non standard ports in the decrypted check

`realism/decrypted.py` listed the TLS sessions of a capture with plain tshark, which reads a port other than 443 as TLS only by its heuristic. MOD-23 reproduced a split ClientHello (first segment of 1 to 4 octets) on port 8443 that the heuristic missed, which gave "39 TLS sessions, expected 40" in the http2 module job. The fix is in the runner: `read_sessions(..., tls_ports)` and `Tshark.run(..., tls_ports)` pass `-d tcp.port==P,tls` for every port (443 excepted) on each tshark run (the ClientHello list, the payload list of `--plaintext upgrade`, and the `follow,tls` run), and `run` takes the ports from the TCP `server_port` of the session rules of the labels (`labelled_tls_ports`). The encryption check already did the same.

Evidence: `realism/tests/test_decrypted.py` has a test of the port list, a test with a stand-in tshark that records the arguments of each run, a test that `--view-port` adds none, and, with real tshark and openssl, a capture of three sessions on port 8443 whose ClientHello is cut after 1 and after 4 octets: `read_sessions` without ports lists none, with the port it lists all three, and the command passes with `--sessions 3`. `realism/tests/tlsgen.py` gained `first_segment` for that. The report format stays 0.17.0, because no field changed.

Decisions: with `--view-port` the labels name the port of the view, not of the capture, so no port is added and the smtp (587, STARTTLS, capture port 5587) and imap (143) captures keep the heuristic. Decoding their STARTTLS ports as TLS from the first byte would also feed the plain start of the dialogue to the TLS dissector. They need an explicit option for the capture ports if they ever show the same miss, and no such option exists yet. The wrapper `modules/http2/fixtures/tshark-tls-ports.sh` stays for MOD-24, and http1 (ports 8443 to 8446) gets the fix without a change in the module.

### Shared page notes

- [Testing](Testing): the realism runner list needs no new file, `realism/tests/test_decrypted.py` has the new tests. The flake finding of MOD-23 (39 of 40 TLS sessions in the http2 module job) is fixed in the runner for ports named by the labels, and a reused source port remains a separate effect.
- Module Development (`docs/wiki/Module-Development.md`, MOD workstream, not in the paths of this package): the page does not mention `python3 -m realism decrypted`. If the coordinator wants the labels rule documented, add to the section "Fixtures and realism" after the table of checks: "For a module whose sessions run inside TLS, `python3 -m realism decrypted` scores the decrypted view with a labels file whose session rules match the server ports of the TLS sessions. Without `--view-port`, tshark decodes each TCP `server_port` that a rule names as TLS, so name the real server port of every TLS session in a rule (`realism/README.md`, Decrypted view)." The behavior of existing labels does not change, so this is optional text.
- [Implementation Plan](Implementation-Plan) and [Home](Home): none.

## [2026-11-12] plan | Packages for the strike module

The owner asked on 2026-11-12 to add the follow up packages of issue #491 to the catalog. The owner implements the strike module by hand, so its three packages carry an owner action and the `needs:owner` label, and workers do not claim them.

The catalog gains the following packages.

- MOD-27: the first slice of the strike module, which is PR #492. It reserves `modules/strike/` in the planner.
- MOD-28: fixtures for the strike module, after MOD-27 and RLM-20.
- MOD-29: raw strikes, after MOD-28 and ENG-29. Stateless floods and spoofed pools need an engine design of their own.
- RLM-20: expected parser findings in the realism labels, which deliberately malformed traffic needs. Workers take it.
- ENG-29: the raw action in the engine. Workers take it.

### Shared page notes

None.

## [2026-11-12] ingest | RLM-19 The port collision rule in the realism runner

The parser error check of the runner (`realism/parser_errors.py`) now applies the port collision rule that QA-11 built into the Gate 2 suite. The kernel picks the client port of a session at random, and tshark binds about 900 TCP and UDP ports to a dissector, so a well formed session whose client port is one of them (UDP 41170 is Manolito, TCP 44322 the Performance Co-Pilot proxy) gets malformed packet findings from a dissector that does not fit its payload. A tshark finding is a port collision when the client port of its session is bound to a dissector for the transport of the session and the server port is not bound to the same dissector. Such a finding no longer counts: it stays out of `errors_total`, `parser_errors`, `malformed_packets`, the metric series, and the verdict, and the entry lists it under `not_counted` with `rule` (`port_collision`) and `dissector`. A finding of Zeek, a finding without a session, and a finding in a session whose client port is free count as before.

How it works: `ParserRunner` has a new method `port_bindings()`. `TsharkRunner` reads `tshark -G decodes` once per run (`parse_decodes`, moved from `mix_findings.py`), `ZeekRunner` returns no table, and `StubParser` takes a table for tests. The check asks each parser for its table and calls `port_collision(session, bindings)` for every finding that has a session. If tshark cannot print its table, the table is empty and every finding counts, so a failure of the rule makes the check stricter and never looser. Report format 0.18.0 (the next number after 0.17.0 of CON-28) adds three optional fields to the `parser_errors` entry: `not_counted` (the first 100 entries), `not_counted_total`, and `port_collision_ports` (the size of the table). The schema moved the finding to `$defs/parser_error`, which `errors` closes with `unevaluatedProperties: false` and `not_counted` closes with the two extra fields. The module job summary (`realism/ci/summary.py`) says `N findings not counted (port collision)` in the row of the parser error check. `realism/README.md` and [Realism](Realism) describe the rule and the format.

Evidence: `realism/tests/test_port_collision.py` (16 tests): a collision passes and is reported as not counted, a real malformed packet next to it still fails and counts 1, a table of five cases (no table, server in the same dissector, server in another, other transport, server only), a finding without a session, Zeek, the cap of 100 with the true total, the report against the schema (and an extra field refused), `parse_decodes`, the table read once, no table when tshark is absent, the command through `main` with a stand-in tshark, and one with the real tshark 4.2.2: a UDP session from client port 41170 to server port 40000 gives 5 `manolito` findings that pass as not counted, the same session from port 41171 gives none, and the same capture with a malformed DNS answer fails with exactly 1 counted finding and the same number not counted. `realism/tests/test_parser_errors.py` has a stand-in tshark that answers `-G decodes`. The whole `realism/tests` run gives 829 passed and 9 skipped , and `ruff`, `mypy`, and the plan checks pass. The report version in the tests moved from 0.17.0 to 0.18.0.

Findings:

- The controller embeds a byte copy of the report schema (`controller/internal/report/schema/realism-report.schema.json`), and its Go test `realism_test.go` fails when the copy differs. Until the copy is refreshed, the controller also refuses a 0.18.0 report that carries `not_counted`, because its old schema closes the entry. The copy and `ui/src/api/schema.d.ts` are outside the paths of this package, so this pull request does not touch them. The coordinator refreshes both as RLM-15 did (see the Shared page notes), and the controller job and the ui job stay red until then.
- The rule hides a real fault when it lies in a session whose client port collides, as it did in QA-11. The finding stays in `not_counted`, and the job summary and the Gate 2 report print the count, so a person sees it. A narrower rule (the layer of the finding must be the dissector of the port) does not work, because the names of `tshark -G decodes` (`pmproxy`) and the protocol of the faulty layer (`pcp`) differ.
- The rule uses the default table of tshark. The decrypted view (`python3 -m realism decrypted`) decodes the server ports of its labels as TLS with `-d`, which the table does not know, so the rule judges a server port there by its default binding. No case where this matters is known.
- The module realism jobs (`realism/ci/module-realism.sh`) apply the rule through the runner and need no change. I could not run them here (no root, no Zeek, no `ndpiReader`).

### Shared page notes

- Gate 2 suite (`tests/gates/gate2/`, outside the paths of this package, coordinator applies it after this pull request merges). The suite keeps its own copy of the rule in `mix_findings.py` and `gate2_report.py`, and both must stop using it, because the runner now leaves the collisions out of `errors_total`, and the old marks would then fail the total check of `collision_marks` and hide the collisions from the report. A tested patch of four files is at `/tmp/claude-0/-home-claude/aaf3499a-4351-5300-9ccb-84f55279a5c5/scratchpad/gate2-RLM-19.patch` (the 62 tests of the suite pass with it; it was 63 before, because the tests of `parse_decodes`, `port_collision`, and `registered_ports` go and one test of the `not_counted` marks comes in). It does the following:
  - `mix_findings.py`: delete `DECODE_TABLES`, `DEFAULT_TSHARK`, `TSHARK_TIMEOUT_S`, `parse_decodes`, `registered_ports`, `port_collision`, the `registered` argument of `build` and `run`, and the imports of `os`, `subprocess`, and `Mapping`. `build` reads the `errors` of the check and then its `not_counted`, and sets `entry["port_collision"] = raw.get("dissector")` for each entry of `not_counted` and `None` for the others. The file `parser-findings.json` gets `errors_total` of the check plus `not_counted_total`, and `registered_ports` from `port_collision_ports`.
  - `gate2_report.py`: delete `collision_marks` and `port_collisions`. `finding_facts(report)` takes no marks, lists the `errors` and then the `not_counted` entries (each `describe_finding` line plus `; port_collision with DISSECTOR, not counted`), and has `total = errors_total + not_counted_total`. The check `Mix parser errors` passes when `parsers.passed is True` and both parsers ran, with the detail `N findings from tshark, zeek, M more not counted (port collisions)` where `M` is `not_counted_total`. The module stage needs no change, because a module report has the same `errors_total`.
  - `test_gate2_report.py` and `test_mix_findings.py`: the collision tests write `not_counted` into the realism report instead of a `parser-findings.json` with marks, and the tests of `parse_decodes`, `port_collision`, and `registered_ports` go.
  - `tests/gates/gate2/README.md` (the paragraph "The port collision rule") and [Gates](Gates#parser-findings-and-the-port-collision-rule) say that the rule lives in the realism runner (`realism/parser_errors.py`, [Realism](Realism)), that the report lists the findings under `not_counted`, and that `mix_findings.py` marks them from there. Both pages still describe `mix_findings.py` as the owner of the rule until then.
- Controller and UI copies of the report schema (coordinator, after the merge, or before it to turn the controller and ui jobs green): `cp realism/schema/realism-report.schema.json controller/internal/report/schema/realism-report.schema.json` (the `go:generate` line of `controller/internal/report/realism.go`), and then `node ui/scripts/gen-api.mjs` for `ui/src/api/schema.d.ts`. The three new fields and `$defs/parser_error` are optional additions, so reports of 0.17.0 and older still validate.
- [Testing](Testing): the realism runner list can add `realism/tests/test_port_collision.py` (the port collision rule, one test with the real tshark that skips without it).
- [Module Development](Module-Development), section "Fixtures and realism" (a module author sees findings reported as not counted in a fixture score, so the page needs the rule; MOD workstream, not in the paths of this package). Add this paragraph after the paragraph that starts "You score a capture that you recorded yourself" and its command block, before "What the repository does for first party modules goes further":

  > A fixture score can list a parser finding as not counted. The operating system picks the client port of each session at random, and tshark decodes the traffic of about 900 TCP and UDP ports with the dissector that is bound to the port (UDP 41170 is Manolito, and TCP 44322 is the Performance Co-Pilot proxy). When a session of your module uses such a port as its client port, tshark reports malformed packets for payload that is well formed. The runner leaves a tshark finding out of the count when the client port of its session is bound to a dissector for the transport and the server port is not bound to the same dissector. The `parser_errors` entry of the report lists it under `not_counted` with the rule `port_collision` and the dissector, and the job summary of a module says `N findings not counted (port collision)`. A finding that is not counted does not change `errors_total` or the verdict. You do not change your traffic or your labels for it, and a recording that you make again draws another client port. Findings of Zeek, findings in a session whose client port is free, and findings that belong to no session always count, so a malformed message of your module still fails the check. A runner older than report format 0.18.0 counts these findings, so score with the runner of the checkout that you build against (`realism/README.md`, Parser errors).

- [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards): none. [Realism](Realism) is updated.

## [2026-11-12] plan | Batch 32 merged

The owner approved CON-30 on 2026-11-12 and asked for the follow up packages of issue #491. MOD-27, MOD-28 and MOD-29 carry an owner action and are assigned to the owner, and RLM-20 and ENG-29 are swarm work (PR #514).

The coordinator merged the following, and on each branch applied the shared page notes before merge, as the module documentation rule asks.
- QA-12 in PR #515, with no change.
- CON-30 in PR #517, manifest contract v0.5. On its branch the coordinator changed the render hook test to `extension.wasm`, regenerated the UI types, and applied the 15 edits of the guide. The edit on the `raw` action is corrected: the contract check of the engine admits it for strike and fuzzer modules, and the interpreter does not run it until ENG-29.
- RLM-18 in PR #516, with its paragraph on the decrypted view in the guide.
- MOD-25 in PR #518. On its branch the coordinator fixed the Gate 2 staging test and applied its notes to Gates, Testing and Implementation Plan.
- RLM-19 in PR #519, report format 0.18.0. On its branch the coordinator applied the tested Gate 2 patch of the worker, so the suite takes the runner's verdict and has no copy of the rule of its own. The coordinator also refreshed the controller schema copy and the UI types, fixed a type annotation of the patch, and added the paragraph on findings that do not count to the guide.

What the workers found:
- With every estimate in place, the bytes basis of Gate 2 misses by 7.84 points, because the run counts the FTP data connection and the RTP media stream as sessions (CTL-49).
- The registry is looser than the validator for three reserved names and the keys of `expected_bytes` (CTL-50).
- smtp and imap still rely on the TLS heuristic of tshark in their decrypted view (RLM-21).
- The coordinator removed the worktrees of merged packages, because the sandbox disk had filled and workers met ENOSPC.

We applied the shared page notes:
- [Testing](../Testing.md) names the batch 32 tests.
- [Home](../Home.md) has the batch 32 status line.

The catalog gains:
- CTL-49: a spawned flow counts with the session that opened it.
- CTL-50: registry rules as strict as the validator.
- RLM-21: STARTTLS ports in the decrypted view.

### Shared page notes

None.

## [2026-11-12] ingest | CTL-50 Registry rules as strict as the validator

CON-30 made `tools/contracts/validate.py` check every rule that the registry enforces, and found the registry looser in two places (`contracts/changes/CON-30.md`). Both are closed in `controller/internal/registry/`.

- `reservedModuleNames` (`manifest.go`) holds all eight reserved names: `vars`, `session`, `last`, `true`, `false`, `profiles`, `dist`, and `all`. An install of a module with one of them fails with the finding `/name`, and the message now says the name is reserved by the template grammar or the metric catalog.
- `checkTree` (`registry.go`) refuses a key of `expected_bytes` that names no scenario of the manifest. Each such key is one finding with the path `/expected_bytes/<key>` (JSON Pointer escaping), in sorted order. The check runs only when every scenario file gave a name, because the name of a failed file is unknown and its own finding already fails the install. The scenarios of `scenarios-pending/` do not count, since the manifest does not list them.

Evidence: `TestInstallRejects` has the cases "module named dist" (finding `/name`) and "misspelled expected_bytes key" (`web_gte` in the `http1` example, finding `/expected_bytes/web_gte`), `TestParseManifestFindings` has `profiles`, `dist`, and `all`, and `TestUnknownEstimateKeys` checks the order and the empty case. The example modules `http1` and `dns` still install, because their keys name their scenarios. Go cannot build in this sandbox, so CI is the test loop. `gofmt -l` is clean.

Findings:

- **The contract test fails until a CON change lands.** `test_reserved_names_equal_the_registry_list` in `tools/contracts/test_contracts.py` compares the names of the Go map with `REGISTRY_RESERVED_NAMES` in `tools/contracts/validate.py`, which holds the five old names, and asserts that they are a subset of `RESERVED_ROOTS`, which lacks `all`. With eight names in the Go map the test fails, and no change inside `controller/internal/registry/` can make it pass without hiding a name from its regular expression. Both files are in CON paths, so this package does not edit them. The change is small: in `validate.py` set `REGISTRY_RESERVED_NAMES = RESERVED_ROOTS | {ALL_APPLICATIONS}` and update the comment above it (the validator and the registry now agree, so the sentence that says the validator is stricter goes), and in the test replace `assert v.REGISTRY_RESERVED_NAMES <= v.RESERVED_ROOTS` with `assert v.REGISTRY_RESERVED_NAMES == v.RESERVED_ROOTS | {v.ALL_APPLICATIONS}` and delete `test_validator_also_rejects_the_names_the_registry_lacks`, whose three names the first parametrized test now covers. The coordinator applies it on the branch of this package or in a CON follow up.
- The registry now refuses what the validator refused, so a module that validates and one that installs differ in no name or key rule. The registry can still be stricter than the validator elsewhere, which this package did not check.
- A manifest that lists no scenario but has `expected_bytes` keys now fails every key, which is right, since no key can name a scenario.

### Shared page notes

[Module Development](../Module-Development.md) is in the paths of the MOD workstream, so the coordinator applies these edits before the merge. After them the registry and the validator agree on both rules, and the guide must not say otherwise. Replace the text between the quotation marks, which are not part of it.

1. Names section (line 159). Replace the paragraph that starts "A module name must not collide" with:

   "A module name must not collide with a template root. The grammar reserves `vars`, `session`, `last`, `profiles`, `dist`, `true`, and `false`, and the metric catalog reserves `all` as the label value that totals every application (`contracts/README.md`, `tools/contracts/validate.py`, `RESERVED_ROOTS` and `ALL_APPLICATIONS`). Both the registry (`controller/internal/registry/manifest.go`, `reservedModuleNames`) and the validator refuse all eight, so a module with one of these names fails at install with the finding `/name` and fails the validator."

2. Gaps section. Delete item 8 ("The registry is looser than the validator in two places...") and renumber item 9 to 8 and item 10 to 9. Nothing else in the guide refers to the item numbers.

3. `expected_bytes` row of the manifest table (line 109). Replace "`validate.py` rejects a key that names no scenario of `scenarios`." with "The registry and `validate.py` reject a key that names no scenario of `scenarios`." and the last cell "Controller compiler, `validate.py` (keys)" with "Controller compiler, registry (keys), `validate.py` (keys)".

4. The paragraph of the `expected_bytes` subsection (line 126). Replace "and `validate.py` reports a key that is not (a typo in a key leaves the real scenario without an estimate). The registry does not check the keys yet." with "and both the registry and `validate.py` report a key that is not, with the finding `/expected_bytes/<key>` at install (a typo in a key would otherwise leave the real scenario without an estimate)."

5. Step 4 of the measurement list (line 151 area). Replace the paragraph "Neither the registry nor `tools/contracts/validate.py` checks that a key names a scenario of the manifest, so a misspelled key surfaces only as the missing estimate of the scenario that you meant. Check the keys against the `scenarios` list yourself." with "The registry refuses an install, and `tools/contracts/validate.py` reports an error, when a key names no scenario of the manifest, so a misspelled key cannot reach a controller. A key must name a scenario that `scenarios` lists, and the files of `scenarios-pending/` do not count." (This sentence was already out of date after CON-30, which gave the validator the check.)

6. The paragraph below the validator rules (line 364). Replace "It is stricter than the registry for the reserved names `profiles`, `dist`, and `all` and for the keys of `expected_bytes`. It does not check" with "It applies the same rules for the reserved names and for the keys of `expected_bytes`, and it does not check".

7. The sentence on semantic rules (line 437) needs no change.

8. Sources table. No change.

## [2026-11-12] ingest | MOD-24 Packet gap labels in place of the module timing scripts

The sip_rtp fixture now checks its RTP packet interval through the `temporal.packets` labels of RLM-15, and `modules/sip_rtp/fixtures/rtp_check.py` with its tests is gone. `expected.yaml` has `rtp: {dist: constant, ms: [20, 30], tolerance_ms: 8, within: 0.9}`, and the existing `python -m realism score` of the module job and of `capture.sh` judges it, so the workflow lost its separate step and `mk/mod-sip.mk` its call. `fixtures/test_packet_labels.py` (4 tests, pure Python, no tshark) shows that the committed capture passes (24 streams judged, none failed) and that the same capture fails with `not paced at` when the packets of its busiest media flow are shifted by up to 14 ms, and passes with 1 ms. The http2 wrapper `fixtures/tshark-tls-ports.sh`, its Rust test `tests/tshark_wrapper.rs` (and the `[[test]]` entry), and `tests/split_client_hello.py` are gone, because RLM-18 decodes the labelled TLS ports in the runner: `python3 -m realism decrypted` lists 40 of 40 TLS sessions of the committed capture without the wrapper (run here with tshark 4.2.2), and `realism/tests/test_decrypted.py` keeps the split ClientHello case.

Decision: hls keeps `hls_check.py`, and gets no packet gap labels. We tried `temporal.packets` with `direction: client` on `hls_vod` and `hls_live` (constant 400 ms, tolerance 40 ms): the client stream of a keepalive connection alternates playlist requests and segment requests, so 33% (vod_ladder, 12 gaps) to 56% (live_refresh, 16 gaps) of the gaps are 0.2 to 0.4 ms and the check fails, and a playback has 8 to 16 gaps against the 30 that a stream needs, so the `min_samples` of the whole temporal section would have to drop to 8. The labels also read no bytes, and `hls_check.py` carries the byte share and bit rate acceptance of MOD-15 (5%). The segment cadence of `vod_segments` is already an `arrivals` label. Removing the script would drop these checks, so the pull request leaves it and the coordinator decides.

Module-Development.md gained a paragraph in Fixtures and realism that tells authors to write pacing as a `temporal.packets` target, with the sip_rtp example, the `min_samples` limit, what the labels cannot see, and the advice to test the labels with a jittered capture. The `temporal` row of its table now says "targets", because a constant is not a KS test. Modules.md and the READMEs of sip_rtp and http2 follow.

Looser than the script: the labels list the packet times (a scenario with another `ptime_ms` needs an entry in `ms`), and they test no mean gap, so a stream that drifts by a constant 1.5 ms passes with `tolerance_ms: 8`. The exact pacing stays with the paused clock tests of `tests/scenarios.rs`.

### Shared page notes

- [Testing](Testing), the paragraph "Since batch 30": the sentence on the http2 module reading its capture through `modules/http2/fixtures/tshark-tls-ports.sh` is out of date. Replace it with "The http2 module reads its capture with plain tshark, because the runner decodes the labelled TLS ports (MOD-23, RLM-18, MOD-24 removed the wrapper)." The sip_rtp module has no `rtp_check.py` any more, and its unit tests are `modules/sip_rtp/fixtures/test_packet_labels.py` and `test_zeek_check.py`.
- [Realism](Realism): the temporal section says that before RLM-15 only `rtp_check.py` and `hls_check.py` measured packet pacing, and that the paced constant takes `within` as "the share of `rtp_check.py`". `rtp_check.py` is gone (the sip_rtp labels are the example now), `hls_check.py` stays for the keepalive cadence and the bytes. The paragraph "TLS ports of the decrypted check (RLM-18)" ends with "The wrapper ... stays until MOD-24 removes it": it is removed.
- [Modules](Modules) is updated by this package.
- Findings: a packet gap target cannot express a cadence of requests of one kind inside a stream that mixes kinds (HLS playlist and segment requests). A later RLM package could filter the stream by HTTP request path or take a `min_samples` per target, and then MOD could move `hls_check.py` into labels. Bytes need their own check (a `content` or `mix` property per rung).
- [Home](Home) and [Implementation Plan](Implementation-Plan): none.

## [2026-11-12] ingest | RLM-20 Expected parser findings in the realism labels

The labels of the realism runner can now say that a parser finding is expected (issue #491). A session rule takes `expect_findings`, a mapping from `tshark` or `zeek` to a list of items. A Zeek item is a weird name (`bad_HTTP_request`). A tshark item is the protocol of the frame with the expert item (`http`), optionally followed by a colon, a space, and a part of the expert message (`http: Illegal characters`). The parser error check (`realism/parser_errors.py`) treats a finding that a rule of its session declares as expected: it stays out of `errors_total`, `parser_errors`, `malformed_packets`, the metric series, and the verdict, and the entry lists it under `expected_findings` (first 100, with `session_rule`) and `expected_total`, next to `not_counted` of RLM-19. Two things fail the check and the report lists both: a declared item that no session of its rule produced (`missing_findings`, one `realism.check_failures` each), and a finding that no rule declares (`errors`, as before). A declared item of a parser that did not run goes to `unchecked_expectations` and does not fail. Expected findings come before the port collision rule. Report format 0.19.0.

Design choices: declarations per rule and per item, and no tolerated count, so that a malformed scenario cannot hide a second fault and a scenario that stops being malformed fails. The first matching rule applies, as for the application. A Zeek finding merges the weirds of one connection and packet time, and it is expected only when every weird is declared. An item is met by one finding in any session of its rule. tshark keeps one finding per frame with the message of its first error item, so the message part is matched against that one.

Evidence: `realism/tests/test_expected_findings.py` (23 tests): a declared finding passes and is reported, a missing one fails, an undeclared one next to a declared one fails, another rule's declaration does not cover a session, the message part and the protocol of a tshark item, partial Zeek coverage, per parser checks, unchecked items, precedence over the port collision rule, the cap of 100, the schema closing the new entries, refused declarations, the labels schema agreeing with the parser, and one test with the real tshark on a malformed DNS answer (declared passes, undeclared fails, wrong item fails, clean capture with a declaration fails). The 0.19.0 version assertions of the other tests follow the bump.

Findings:

- The strike module (issue #491, MOD-28) can now declare `bad_request_line` and `te_cl_conflict` per rule. The Zeek names and the tshark protocol and message of each must be taken from a real capture of the harness, because this package ran no Zeek (not installed here) and only a synthetic malformed DNS answer with tshark 4.2.2.
- An item is met by one finding in any session of its rule. A rule over many sessions therefore does not prove that every one of them is malformed. A per session count would be a later extension.
- The controller schema copy and `ui/src/api/schema.d.ts` are refreshed in this pull request (coordinator authorized). Reports of 0.18.0 and older still validate, because the four fields are optional.

Shared page notes:

- [Module Development](Module-Development), section "Fixtures and realism" (the labels of a fixture are the interface of a module author; MOD workstream, not in the paths of this package). Add this paragraph directly after the paragraph that starts "A fixture score can list a parser finding as not counted" and before the paragraph that starts "What the repository does for first party modules goes further":

  > A module whose traffic is malformed on purpose, such as a scenario that sends an invalid request line, produces parser findings that you want, and the check must not count them as faults. Declare them in the label rule of the session. A rule takes `expect_findings`, which lists per parser the items that its sessions must produce.
  >
  > ```yaml
  > sessions:
  >   - application: http1
  >     match: {transport: tcp, server_port: 8080}
  >     expect_findings:
  >       zeek: [bad_HTTP_request]
  >       tshark: ["http: Illegal characters"]
  > ```
  >
  > A Zeek item is the name of a weird, as `weird.log` prints it in its `name` column. A tshark item is the protocol of the frame with the expert item, which is the last name in the `frame.protocols` field of that frame (`http`, `dns`, `tcp`), and optionally a colon, a space, and a part of the expert message, which the first expert item of error severity of the frame must contain. List exactly what a recording of your scenario shows: take the items from the `errors` of the `parser_errors` entry of a first score that has no declaration, and check each against the traffic that you meant to send. A declared finding does not count, and the entry lists it under `expected_findings`. A declared item that no session of the rule produced fails the check and is listed under `missing_findings`, so a scenario that stops being malformed fails, and a finding that no rule declares fails as before, so a second fault in the same scenario does not hide behind the first. The first rule that matches a session applies, so declare the items on the rule that the sessions of the malformed scenario match first, and keep well formed scenarios on their own rules. One finding of any session of the rule meets an item. When a parser is not installed, its items are listed under `unchecked_expectations` and do not fail the check, so score with `--parsers tshark,zeek` to require both (`realism/README.md`, Parser errors).

- [Testing](Testing): the realism runner list can add `realism/tests/test_expected_findings.py` (the expected findings of the labels, one test with the real tshark that skips without it).
- [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards): none. [Realism](Realism) is updated.

## [2026-11-13] plan | Batch 33 merged

The owner gave the go for batch 33 on 2026-11-12. CON-30 had already merged in batch 32.

The `rust` job of CI had failed `cargo fmt --check` on main and on every pull request, because the stable toolchain it installs brought a rustfmt that formats the arguments of the `spec!` macros of `modules/ldap/native/src/catalog.rs` one per line. The job stopped at that step, so clippy and the workspace tests did not run in CI. The coordinator reformatted the file in PR #533, which the older rustfmt 1.9.0 also accepts, and the job passed its format, clippy, and test steps.

The coordinator merged the following. On each branch it first merged main and applied the shared page notes, as the module documentation rule asks.
- RLM-20 in PR #531, report format 0.19.0, with its paragraph on expected findings in [Module Development](../Module-Development.md) and its test in [Testing](../Testing.md).
- ENG-29 in PR #532, with its three edits of the guide on the `raw` action.
- CTL-50 in PR #529. On its branch the coordinator also set `REGISTRY_RESERVED_NAMES` of `validate.py` to the eight names and updated its test, which changes no verdict of the validator, and applied its six edits of the guide.
- MOD-24 in PR #530, with its notes for Testing and [Realism](../Realism.md).

CTL-49 did not start. The worker found that the engine makes a spawned flow a session of its own (`engine/fps-runtime/src/instance.rs`, `worker.rs`), as `contracts/README.md` states. The controller cannot fix the count without guessing, so the fix is a change of contract (CON-31, needs owner approval) and of the engine (ENG-30). CTL-49 stays blocked until ENG-30 merges.

What the workers found:
- `raw` writes on the session socket only. It does not send stateless packets or forge source addresses, which MOD-29 needs for floods and spoofed pools.
- A declared parser finding is met by one finding of any session of its rule, so a rule over many sessions does not prove that every session is malformed (RLM-20).
- The labels cannot express the request cadence of HLS, so `hls_check.py` stays (RLM-22). The sip_rtp labels test no mean gap, so a slow drift inside the tolerance passes.

We applied the shared page notes:
- [Testing](../Testing.md) names the batch 33 tests and the time without clippy and tests in CI.
- [Home](../Home.md) has the batch 33 status line.

The catalog gains:
- CON-31: a session is a scenario session, and its spawned flows add bytes. It needs owner approval.
- ENG-30: the engine counts a scenario session once, after CON-31.
- RLM-22: request cadence and bytes for HLS in the realism labels.

### Shared page notes

None.

## [2026-11-13] ingest | CON-31 A session is a scenario session, and its other flows add bytes

A session is now one run of the entry flow of a scenario instance (`contracts/changes/CON-31.md`, approved by the owner on 2026-11-12). Every other flow of the instance, whether a `spawn` starts it or `after` orders it, adds its bytes to that session, and its failure fails the session once. No other flow counts as a session of its own. The change edits `contracts/README.md` (the new section Sessions and flows, and the words of the action table and datagram rules that meant a connection), the descriptions of `sessions.established`, `sessions.succeeded`, `sessions.duration`, `bytes.tx`, `bytes.rx`, and the label `reason` in the metric catalog, the controller copy of the catalog (which the coordinator authorized), and [Contracts](Contracts). The engine counts the new meaning with ENG-30, and CTL-49 resumes after it.

Decisions.

- No contract version moves. The catalog stays at 0.8.0 and the scenario contract at v0.6, because only text changes and no document shape, name, unit, label, or verdict does (the precedent is CON-16 and CON-23). The follow ups of CON-27 that a version bump needs, the pins in `tools/contracts/test_contracts.py` and `realism/tests/test_mix.py`, are therefore not needed, and `ui/src/api/schema.d.ts` embeds no catalog description.
- The descriptions of `sessions.attempted`, `sessions.concurrent`, `sessions.failed`, and `sessions.failed_ratio` keep their words, which fit the rule. The controller prints them as `# HELP` lines of `controller/internal/metrics/testdata/prometheus.txt`, which no authorized follow up names, so rewording them would have turned the controller tests red. A comment above `sessions.attempted` states the rule for the group instead. Rewording them later takes the golden file with it.
- A session spans its whole instance: it ends with the last flow, so `sessions.concurrent` stays up while an `after` flow runs and `sessions.duration` runs to the last action of any flow. The owner's decision named bytes and failure only, and this follows from "one session for each run of a scenario instance".
- A session fails once, with the reason of the first flow that failed. The flows that the failure aborts add no `aborted` count, so one failed data flow no longer shows as a failed data session plus an `aborted` control session.
- The session carries the labels of the entry flow. No first party scenario has flows of two modules, so the choice changes no series today.
- `session.id` is described as the number of one flow run (both sides share it, every flow and every run of a spawned flow has its own). That is what the engine does, and the draws do not change. The old row said "session sequence number", which the new definition would have made false.
- The two descriptions of `scenario.schema.json` that say session for a connection stay, because the controller embeds a byte copy of the schema. The next scenario contract change rewords them.

ENG-30 has its list in the change entry: the engine counters of `instance.rs` and `worker.rs`, the tests of `engine/fps-runtime/tests/{instances,datagrams,tls_sessions}.rs`, `engine/fps-agent/tests/first_party.rs`, and `engine/fps-agent/tests/controller_e2e.sh` with the numbers that they count today and after the change, and `Engine.md`. CTL-49 has `.github/workflows/qa-gate2.yml`, the header of `tests/gates/gate2/mix.yaml`, and the Gates page.

### Shared page notes

- [Module Development](Module-Development), the module documentation rule. This change tells a module author what a session holds, so the coordinator applies three edits. The contract holds as of this package, and the engine counts it with ENG-30. Edit 3 states what a run reports, which is true only once ENG-30 has merged, so apply edit 3 with ENG-30 or word it as the contract.

  Edit 1, section Flows (replaces the first paragraph):

  > Each flow has a client side and a server side that each run their action list in order. A flow fails when an action fails or times out (`contracts/README.md`, Flow program semantics). A session is one run of the first flow of the scenario, which is the entry flow, and every other flow of the scenario instance belongs to that session (see [Spawned flows, profiles, and TLS](#spawned-flows-profiles-and-tls)).

  Edit 1b, the row `session.id`, `session.flow` of the table of template names:

  > | `session.id`, `session.flow` | int, text | The number of the run of the flow that renders the template, shared by both sides and different for every flow and every run of a spawned flow, and the flow id |

  Edit 2, section Spawned flows, profiles, and TLS (add after the first paragraph):

  > **How spawned flows count.** A session is one run of the entry flow of a scenario instance. A flow that the entry flow spawns, and a flow that `after` orders, belongs to that session and is never a session of its own. It adds its payload bytes to the bytes of the session, every time it runs, and its failure fails the session. An `ftp` scenario with three transfers is one session that holds one control connection and three data connections, and a `sip_rtp` call is one session that holds the SIP dialog and the RTP media stream. A capture still shows every flow as its own connection. The session ends when its last flow ends, and a session fails with the reason of the first flow that failed.

  Edit 3, section `expected_bytes`, in four places.

  The first paragraph, after "with the default parameters of the scenario", add: "A session is one run of the entry flow, and every other flow of the instance, spawned or ordered with `after`, belongs to it, so the estimate counts the bytes of all of them (see [Spawned flows, profiles, and TLS](#spawned-flows-profiles-and-tls))."

  Step 2 of How to measure it, replace the first two sentences with: "Add the payload bytes of every connection that the session opens, client to server and server to client, for every flow of the instance. That sum includes the connections of the flows that the entry flow spawns, once for every run of a spawned flow (the three data connections of an FTP session with three transfers, the RTP media of `sip_rtp`), and the connections of the flows that `after` orders. `modules/hls/tests/scenarios.rs` does this with `c2s().len() + s2c().len()` over `net.conns()`."

  After the paragraph "The estimate is a starting point", add: "**What the run counts.** The run metrics count one session for each start of the entry flow, and `bytes.tx` and `bytes.rx` hold the bytes of all its flows under the labels of the entry flow. The controller therefore measures bytes per session in the same unit as your estimate, and the calibration moves the rate by the real figure. A scenario whose spawned flows once counted as sessions of their own needs no new estimate, because `expected_bytes` always meant the bytes of the whole session."

  The last paragraph of the section stays as it is.

- [Engine](Engine): ENG-30 rewrites the Series row of the table of Multi flow scenario instances, the paragraph after it, and the row `tests/instances.rs` same data port (32 succeeded sessions becomes 8). It is in the package of ENG-30, not here.
- [Gates](Gates): CTL-49 rewrites the paragraph on the byte basis and the paragraph on the earlier estimates, which say the run counts the data connection and the media stream as sessions, when `FPS_GATE2_BASIS` goes.
- [Testing](Testing): none. This package adds no test, and the tests of the consumers change with ENG-30.
- Catalog version: it stays at 0.8.0, so [Home](Home) and the Contracts overview keep their numbers.

## [2026-11-13] ingest | RLM-21 STARTTLS ports in the decrypted view

`python3 -m realism decrypted` gained `--starttls-port PORT:PROTOCOL` (`smtp`, `imap`, or `pop`, repeatable). Each tshark run of the command (ClientHello list, payload list of `--plaintext upgrade`, `follow,tls`) passes `-d tcp.port==P,PROTOCOL` for it, and tshark's SMTP, IMAP, and POP3 dissectors then switch the session to TLS after the STARTTLS reply. `Tshark.run`, `read_sessions`, and `decrypted.run` take `starttls_ports`. RLM-18 could not do this from the labels, because with `--view-port` they name the port of the view (587, 143) and not of the capture (5587, 1143), and decoding a STARTTLS port as TLS from byte 0 feeds the plain greeting to the TLS dissector. A port in both the option and the labels is decoded as the protocol.

Evidence: with real tshark 4.2.2, three STARTTLS sessions on 5587 (smtp) and on 1143 (imap), with the ClientHello whole, cut after 1 octet, and cut after 4: plain tshark and `-d ...,tls` list 0 to 2 of 3, `-d ...,smtp` or `,imap` lists 3. `realism/tests/test_decrypted.py` asserts this for all six cases, checks the arguments of each run with a stand-in tshark, the option parser, the refusal of a malformed option, and runs the command on the split smtp capture (fails without the option, passes with it and shows the upgrade view). `realism/tests/tlsgen.py` `first_segment` now cuts the ClientHello and no longer the first client flight, so it works for STARTTLS dialogues. The smtp and imap module workflows (`mod-smtp.yml`, `mod-imap.yml`) and `test_decrypted_fixtures.py` pass `--starttls-port 5587:smtp` and `--starttls-port 1143:imap`. The report format stays 0.17.0: no field changed, so the controller schema copy and `ui/src/api/schema.d.ts` are untouched.

Not changed (outside the paths): `modules/smtp/fixtures/capture.sh`, `modules/imap/fixtures/capture.sh`, and `modules/smtp/tests/fixture.rs`, `modules/imap/tests/fixture.rs` call `decrypted` without the option and keep the heuristic. They still work; a MOD follow up can add the flag.

### Shared page notes

- Module Development (`docs/wiki/Module-Development.md`, MOD workstream, not in the paths of this package): add to "Fixtures and realism", after the paragraph on the decrypted view (RLM-18): "A STARTTLS session starts in clear text, so do not name its port as a TLS port. Name the capture port of every STARTTLS session with `--starttls-port PORT:PROTOCOL` (`smtp`, `imap`, or `pop`), for example `--starttls-port 5587:smtp`, in the workflow and in the capture script that run `python3 -m realism decrypted`. tshark then decodes the port as that protocol and starts TLS after the STARTTLS reply, so a ClientHello split after its first bytes still counts. This is needed when the labels use `--view-port` (the labels then name the port of the view, not of the capture) or when the capture port is not the standard one of the protocol (`realism/README.md`, Decrypted view, STARTTLS ports, RLM-21)."
- [Testing](Testing): none, `realism/tests/test_decrypted.py` has the new tests.
- [Implementation Plan](Implementation-Plan) and [Home](Home): none.

## [2026-11-13] ingest | ENG-30 Count a scenario session once, with the bytes of its spawned flows

The engine now counts the meaning of CON-31. A scenario instance is one session of its entry flow (`flows[0]`), in the series that carry the labels of the entry flow. Every other flow side of the instance, spawned or ordered by `after`, adds its bytes to that session and fails it once, with the reason of the first side that failed.

Changes in `engine/fps-runtime`.

- `src/instance.rs`: only the entry flow calls `started`. `finish` takes the outcome of `ScenarioInstance::run` (the reason of the first failure), sums the bytes of every `SideRecord`, takes `established` from the entry flow, and records one `ended_with` for the instance. The duration runs from the start of the entry flow to the drop of the opener of the last side. A side that left no record fails the session with `internal`, as before. The sides that a failure aborts add no `aborted` count.
- `src/worker.rs`: the per flow series (`flow_metrics`, `metrics_of`) are gone. A worker registers one `SessionMetrics` with the module of the entry flow, and `Worker::metrics` returns it. `is_instance` reads a flag that is true when the scenario has more than one flow. A scenario with one flow runs the code that it ran before.
- Tests that counted flows as sessions now count sessions: `tests/instances.rs` (all six tests that read `sessions.*`), `tests/datagrams.rs`, `tests/tls_sessions.rs`, `engine/fps-agent/tests/first_party.rs` (ftp `ok >= 1`, sip_rtp `ok >= 2`), and `engine/fps-agent/tests/controller_e2e.sh` (ftp `> 0` and `-ge 1`, sip_rtp `> 1` and `-ge 2`, hls `vod_segments` at least 1). `instances.rs` and `datagrams.rs` hold two constants (`INSTANCES` or `calls` for the engine counters, `FLOW_CONNECTIONS` for the capture, which still counts a connection for each flow). The `after` test now gives its second flow a 200 ms delay and checks that the client holds two duration samples, one for each instance, and that none is shorter than that (the old code held four samples, two of them short). The failing flow test checks that no `aborted` count appears and that the client and the server fail once. The ftp test checks that the bytes of the data flows sit under `application=ftp`.
- `docs/wiki/Engine.md`: the Series row of Multi flow scenario instances, the paragraph on failures and `sessions.concurrent`, and the test rows that named 32 sessions, eight sessions, or two sessions per instance.

Decisions.

- The duration of the session ends at the drop of the last opener, as the duration of a side did before, which is the end of the last action of any flow.
- `Worker::new` no longer registers a series for the modules of the other flows. They counted nothing under the new rule and would have shown as empty series.
- The reason of a failed session comes from the result of `ScenarioInstance::run`, which holds the first failure, and not from the first failed record. They are the same failure except for the guard in `ScenarioInstance::spawn` (an invalid spawn), which fails the instance with no record.

Evidence: `cargo test --workspace` (1487 passed, 0 failed), `cargo clippy --workspace --all-targets -- -D warnings`, and `cargo fmt --all -- --check` pass locally. The controller script `controller_e2e.sh` needs the controller and root namespaces, so only CI runs it.

### Shared page notes

- [Module Development](Module-Development), section `expected_bytes`, paragraph "**What the run counts.**": the engine now counts this way, so the two interim sentences go ("The engine counts this way from ENG-30. Until then it reports every spawned or `after` flow as a session of its own, which halves the measured bytes per session of a scenario like `ftp/retr_epsv`."). The exact replacement for the whole paragraph is:

  > **What the run counts.** The contract defines one session for each start of the entry flow, with `bytes.tx` and `bytes.rx` holding the bytes of all its flows under the labels of the entry flow, so the controller measures bytes per session in the same unit as your estimate. A scenario whose flows counted as sessions of their own needs no new estimate, because `expected_bytes` always meant the bytes of the whole session.

  The other three edits of the CON-31 entry (Flows, the row `session.id`, Spawned flows) are unaffected by this package.
- [Testing](Testing): none. The counts of the tests of `engine/fps-runtime` and `engine/fps-agent` changed with the engine, and no test was added or removed.
- [Gates](Gates): none for this package. CTL-49 changes the paragraphs on the byte basis after this merges.
- [Implementation Plan](Implementation-Plan) and [Home](Home): none.

## [2026-11-13] ingest | RLM-22 Request cadence and bytes for HLS in the realism labels

The `temporal` labels can now say what `modules/hls/fixtures/hls_check.py` checks, which MOD-24 could not move into them (see the MOD-24 log entry of 2026-11-12, "Packet gap labels in place of the module timing scripts"). Three additions, all optional, so a labels file without them behaves as before:

- A `temporal.packets` target of the client direction takes `path`, a regular expression on the HTTP request target. The stream of a session then holds only the matching requests, and a gap is the time between two of them, so the segment cadence of a keepalive connection no longer mixes with the playlist refreshes. `join_ms` joins the matching requests of the sessions of an application that follow each other into one stream (the `vod_segments` scenario, one connection per segment). The sessions are read by the new `realism/exchanges.py`, which follows HTTP/1.1 `GET` requests with a `Content-Length` response and fails a target for a session that it cannot follow, as `hls_check.py` did.
- Every target takes `min_samples`, which replaces the value of the section and of `--ks-min-samples` for that target. A paced constant takes `mean_tolerance_ms`, the distance of the mean gap of each stream from its packet time. A stream that fails only in its mean is named in the reason.
- A new `temporal.rungs` section reads the response sizes per rung (`realism/rungs.py`): the request path of a segment with the rung as its first group, `duration_ms`, and `bits_per_second` per rung. A stream with at least `min_samples` requests needs every body within `body_tolerance_bytes` (188) of `rate * duration / 8`, the byte share of each rung (response head and body) within `share_tolerance` (5%, relative), the bit rate of the stream within `rate_tolerance` (5%), and with `walk: up` rungs that rise through the whole ladder. `streams` is the number of judged streams that the capture must hold, a number or a range.

The report format is 0.20.0: the comparisons of the `temporal` entry gained `path` and `min_samples`, and the entry gained `rungs`. All three are optional in the schema, so a 0.19.0 report validates. The controller copy `controller/internal/report/schema/realism-report.schema.json` and `ui/src/api/schema.d.ts` (`node ui/scripts/gen-api.mjs --check` passes) carry the change. The labels schema `realism/schema/labels.schema.json` has the new fields. A comparison with a `path` and the `rungs` add no `realism.*` series (the catalog has none for bytes, and two paths of one application would give two series with equal labels), so a failure shows in `failures` and in `realism.check_failures`.

Evidence is `realism/tests/test_http_rungs.py` (47 tests, pure Python, no tshark and no nDPI). It reads the committed hls fixture and changes nothing under `modules/hls/`. With the labels below the capture passes, and the bit rate and rung shares of its 7 playbacks equal the numbers of `hls.playbacks.json` (375327 against 373333 bit/s for each ladder playback). The same capture with the time inside every playback stretched by 1.15 or 0.8 fails for all three kinds of playback, a stretch of 1.06 (every gap inside 40 ms, the mean 24 ms off) fails only because of `mean_tolerance_ms`, and a ladder whose top rung is 700 kbit/s fails on the committed bytes. Synthetic keepalive playbacks with a playlist request 20 ms before each segment fail for a top rung that is 20% short, a padded response head that moves the share with exact bodies, a bit rate 5% off on the wire, rungs out of order or with a rung skipped, a rung outside the ladder, too few requests, the wrong number of streams, and a session that is not HTTP/1.1. The plain packet gap target fails on the same playlist-and-segment keepalive that the path target passes.

```yaml
temporal:
  alpha: 0.01
  min_samples: 30
  arrivals:
    applications:
      hls_segment: {dist: constant, ms: 400, tolerance_ms: 40}
  packets:
    applications:
      hls_vod:     {direction: client, path: '/v\d+/seg\d+\.ts$', dist: constant, ms: 400, tolerance_ms: 40, within: 0.9, mean_tolerance_ms: 20, min_samples: 3}
      hls_live:    {direction: client, path: '/v\d+/seg\d+\.ts$', dist: constant, ms: 400, tolerance_ms: 40, within: 0.9, mean_tolerance_ms: 20, min_samples: 3}
      hls_segment: {direction: client, path: '/v\d+/seg\d+\.ts$', dist: constant, ms: 400, tolerance_ms: 40, within: 0.9, mean_tolerance_ms: 20, min_samples: 3, join_ms: 800}
  rungs:
    applications:
      hls_vod:     {path: '/v(\d+)/seg\d+\.ts$', duration_ms: 400, bits_per_second: [160000, 320000, 640000], walk: up, streams: 3, min_samples: 4}
      hls_segment: {path: '/v(\d+)/seg\d+\.ts$', duration_ms: 400, bits_per_second: [160000, 320000, 640000], walk: up, streams: 1, min_samples: 4, join_ms: 800}
      hls_live:    {path: '/v(\d+)/seg\d+\.ts$', duration_ms: 400, bits_per_second: [160000, 320000, 640000], streams: 3, min_samples: 4}
```

Not verified here: the Go controller tests (Go modules cannot be downloaded in this sandbox, so only `cmp` of the schema copy was run), and `ndpiReader`, `tshark`, and Zeek runs of the hls job (the new tests need none of them).

### Shared page notes

- [Module Development](Module-Development), section "Fixtures and realism", needs two edits (MOD paths, so the coordinator applies them before merge).

  1. In the table of sections, the `temporal` row ends with "Arrival times, sizes, and packet gaps agree with their targets, with a KS test for a distribution and a tolerance for a constant". Replace that cell with "Arrival times, sizes, packet gaps, and the bytes per rung of a playback agree with their targets, with a KS test for a distribution and a tolerance for a constant".

  2. Replace the paragraph that starts "A stream needs at least `min_samples` gaps (30 by default) to be judged" (it ends with "so that you know they can fail.") with the text between the lines below, including its code block:

  ---
  A stream needs at least `min_samples` gaps (30 by default) to be judged, so record enough packets per stream, or give the target its own `min_samples` when a stream is short. A target of the client direction of an HTTP application can select the requests of one kind with `path`, a regular expression on the request target, so that a keepalive connection that alternates playlist and segment requests keeps the cadence of its segments apart from its playlist refreshes. `join_ms` makes the matching requests of the sessions that follow each other one stream, for a playback whose segments each use a connection, and `mean_tolerance_ms` also bounds the mean gap, so a cadence that drifts inside `tolerance_ms` fails. The bytes of an adaptive bit rate playback go in a `temporal.rungs` entry of the application. It gives the request path of a segment (its first group is the rung number), `duration_ms` of media per response, and `bits_per_second` of each rung. Every stream of requests with at least `min_samples` requests then needs the body of each response within `body_tolerance_bytes` of `rate * duration / 8` (188 by default), the share of each rung in the bytes within `share_tolerance` (5% by default), and the bit rate of the stream within `rate_tolerance` (5%). `walk: up` asks for rungs that rise through the whole ladder, and `streams` for the number of playbacks that the capture must hold (`realism/README.md`, Temporal distribution check, RLM-22). The labels read HTTP/1.1 `GET` requests whose responses have a `Content-Length`, and fail a session that they cannot follow, so a module that answers with chunked bodies cannot use `path` or `rungs`.

  ```yaml
  temporal:
    packets:
      applications:
        hls_vod: {direction: client, path: '/v\d+/seg\d+\.ts$', dist: constant, ms: 400, tolerance_ms: 40, within: 0.9, mean_tolerance_ms: 20, min_samples: 3}
    rungs:
      applications:
        hls_vod: {path: '/v(\d+)/seg\d+\.ts$', duration_ms: 400, bits_per_second: [160000, 320000, 640000], walk: up, streams: 3, min_samples: 4}
  ```

  A property that no label expresses still needs a small check script next to the fixture. Test the labels with a capture that you change on purpose, as `modules/sip_rtp/fixtures/test_packet_labels.py` does, so that you know they can fail.
  ---

- [Realism](Realism) is updated by this package (the temporal section, the report format 0.20.0, the metrics paragraph, the evidence). It still says in the MOD-24 notes that `hls_check.py` stays: that stays true until the MOD follow up below merges.
- [Modules](Modules): none. The README of the hls module describes `hls_check.py`, and the MOD follow up rewrites it.
- [Testing](Testing): the realism runner has one more test file, `realism/tests/test_http_rungs.py`, which reads the hls fixture and needs no external tool.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none. The report format number appears only in the Realism page.
- Findings, for the MOD package that follows (it moves `hls_check.py` into labels and does the rest):
  - Add the `temporal` section above to `modules/hls/fixtures/expected.yaml` (it keeps its `arrivals` label for `hls_segment`), then delete `hls_check.py`, `test_hls_check.py`, `hls.playbacks.json`, and the `hls_check` calls in `capture.sh`, `mk/mod-hls.mk`, and the workflow, as MOD-24 did for rtp. Put `test_packet_labels.py`-style tests (the capture passes, a retimed copy fails) in its place. `realism/tests/test_http_rungs.py` has `retime` and a synthetic keepalive writer that it can reuse.
  - The ladder (`160000,320000,640000`), the segment duration (400 ms), and the session counts move from `params.json` into the labels, so they must match the scenario and `capture.sh` by hand. Keep a test that reads `params.json` (or the scenario) next to the labels if they must not drift apart.
  - Differences from the script: a stream with fewer than `min_samples` requests is counted as too short and not failed (the `streams` count catches a missing playback), the labels judge the playback count per application rather than for the whole capture, and a run of segment sessions joins at gaps of `join_ms` (800 ms is the two segment durations of the script).
  - The metric catalog has no series for the rung bytes. A CON package could add one (for example the largest relative share error per application) if the run report should carry it, which needs owner approval.

## [2026-11-13] ingest | CTL-49 A spawned flow counts with the session that opened it

The controller needed no counting change. CON-31 made a session one run of the entry flow, and ENG-30 made the engine report it that way, with the bytes of the spawned and `after` flows under the labels of the entry flow. `clientTotals` in `controller/internal/runs/calibration.go` sums `sessions.succeeded` and the client side bytes of a scenario, and the run report reads the same series, so both now see one session with the bytes of both flows for `ftp/retr_epsv` and `sip_rtp/call_pcmu`. The earlier worker found the split in the engine and blocked the package until CON-31 and ENG-30 merged.

Changes.

- `.github/workflows/qa-gate2.yml`: `FPS_GATE2_BASIS` and its comment are gone, and the two mix steps no longer pass it. `mix.sh` and `prove-failure.sh` default to the bytes basis, so the suite runs on it with no waiver.
- `tests/gates/gate2/mix.yaml`: the header comment no longer says the run report counts the FTP data connection and the media stream as sessions.
- `docs/wiki/Gates.md`: the byte basis waiver paragraph, the paragraph on the earlier estimates, and the sentence before the waiver list say the waiver ended.
- `docs/wiki/Implementation-Plan.md`: the Gate 2 line no longer names CTL-49 as the remaining waiver.

Gate 2 on the bytes basis (qa-gate2 run 43379299570, mix job, commit fbbc8c0): verdict PASS, basis bytes, waived none. The largest difference between a byte share and its weight was 1.354 points by the run metrics (http) and 1.284 points by nDPI (http), against 2 points. `ftp/retr_epsv` reported 1,900 sessions with 7,658 bytes each (mix.yaml 7,765), and `sip_rtp/call_pcmu` 254 sessions with 37,230 bytes each (mix.yaml 37,230). Conformance was 100%, and the parsers reported nothing.

### Shared page notes

- [Gates](Gates): the sentence in Limits ("it runs on the session basis until the controller catalog carries `expected_bytes`. Gate 2 does not hold in full before both waivers end") is stale, because neither waiver is set. It was outside the authorized lines.
- [Testing](Testing), [Home](Home): none.
- `tests/gates/gate2/README.md` (QA-05 paths): the row `FPS_GATE2_BASIS` and the paragraph on the second waiver describe a waiver that the workflow no longer sets. The variable still works for a local run.

## [2026-11-13] plan | Batch 34 merged

The owner approved batch 34 and CON-31 on 2026-11-12, and decided that flows ordered with `after` also belong to the scenario session.

The coordinator merged the following. On each branch it first applied the package's text to [Module Development](../Module-Development.md), as the module documentation rule asks.
- RLM-21 in PR #539: STARTTLS ports in the decrypted view.
- CON-31 in PR #540: a session is one run of the entry flow, and every spawned or `after` flow belongs to it. The guide said that the engine counts this way only from ENG-30. GitHub missed the coordinator's first push to the branch, and an empty commit made it run CI.
- ENG-30 in PR #542: the engine records one session per instance with the bytes of all its flows. The guide's interim sentence went with it.
- RLM-22 in PR #541: the request cadence and the bytes per rung of HLS in the labels, report format 0.20.0.
- CTL-49 in PR #543. The controller needed no change once ENG-30 had merged. qa-gate2 passes on the bytes basis with all 15 applications and no waiver: the largest mix difference is 1.347 points by the run metrics and 1.274 points by nDPI, against 2 points. The coordinator relabelled the issue from blocked to ready, because `fps_swarm.py takeover` refuses a blocked item (OPS-07), and corrected the waiver text of Gates and the suite README before merge.

Gate 2 now holds in full in CI and waits for the owner's sign-off.

What the workers found:
- `smtp` and `imap` capture scripts still rely on the TLS heuristic (MOD-30).
- `hls_check.py` can now move into labels (MOD-31).
- The catalog has no series for the bytes per rung. A CON package could add one if the run report should carry it.
- A Zeek resource weird at the end of a large capture failed one Gate 2 run (QA-13).

We applied the shared page notes:
- [Testing](../Testing.md) names the batch 34 tests and the flake.
- [Home](../Home.md) has the batch 34 status line.

The catalog gains MOD-30, MOD-31, OPS-07 and QA-13.

### Shared page notes

None.

## [2026-11-13] plan | Watch out for, in the module guide

The owner asked on 2026-11-13 that every problem the project resolved while it built modules be documented for future module authors, starting with the listener race of the strike module.

[Module Development](../Module-Development.md) gains a section "Watch out for" with 31 entries in seven groups:
- listeners, ports, and spawned flows;
- timing and pacing;
- classifiers and parsers;
- TLS;
- captures and the harness;
- byte estimates and sessions;
- native code.

Each entry gives what you see, why it happens, and what to do, and names the package whose log entry or handoff holds the evidence. The sources are the batch findings of [Testing](../Testing.md) and the log entries of the MOD, ENG, TRN, AGT, and RLM packages. The checklist of "Before you publish" points at the section.

[Coding Standards](../Coding-Standards.md) extends the module documentation rule. A package that resolves a problem that a module author could meet adds an entry to the section in the same pull request. The worker brief carries the same rule.

### Shared page notes

None.

## [2026-11-13] plan | RLM-23, expected findings per session

Issue #513 asked that a strike scenario declare the parser findings its malformed traffic should produce. RLM-20 (#531) merged four hours after the issue was filed and covers most of it: `expect_findings` on a session rule, missing items failing, undeclared findings failing, and an `expected_findings` section in the report.

The owner agreed on 2026-11-13 to the remaining plan:
- RLM-23 adds an optional rule setting under which every session of the rule must show every declared item. RLM-20 is met by any one session.
- Matching on payload content, such as the request method, stays out. The session table holds no payload, and a separate server port per malformed scenario selects the sessions.
- A finding without a session cannot be declared. It is scoped only if a strike fixture shows one.

[Module Development](../Module-Development.md) gains two entries in Watch out for: malformed scenarios that share a server port share one rule, and a declared item is met by one session.

### Shared page notes

None.

## [2026-11-13] ingest | MOD-30 STARTTLS ports in the smtp and imap capture scripts

Issue #546. RLM-21 added `--starttls-port PORT:PROTOCOL` to `python3 -m realism decrypted` and set it in `mod-smtp.yml` and `mod-imap.yml`. The capture scripts and fixture tests of the two modules still called the command without it and relied on the TLS heuristic of tshark. They now pass `--starttls-port 5587:smtp` (`modules/smtp/fixtures/capture.sh`, `modules/smtp/tests/fixture.rs`) and `--starttls-port 1143:imap` (`modules/imap/fixtures/capture.sh`, `modules/imap/tests/fixture.rs`). The scripts build the argument from their `starttls_port` variable, so a changed fixture port changes both the scenario port and the option. The labels keep naming the view ports 587 and 143.

Evidence, local, with tshark 4.2.2 and nDPI 4.2.0 (no Zeek): `capture.sh` of both modules ran in the namespace harness with 4 sessions per scenario and scored the decrypted view with the option (smtp: 4 of 4 TLS sessions decrypt, parsers 0 errors, passed; imap: the same). `python3 -m realism decrypted --starttls-port ...` on the committed captures gives 8 of 8 and passed for both. `cargo test -p fps-module-smtp --test fixture` and `-p fps-module-imap --test fixture` pass with `FPS_REQUIRE_CAPTURE_TOOLS=1`. The Zeek parts of the scripts did not run, because Zeek is not installed here.

The module READMEs and the "Watch out for" entry on STARTTLS ports in `docs/wiki/Module-Development.md` name the option in the first party scripts. The text on the option itself was already in the guide (coordinator, from the RLM-21 notes).

### Shared page notes

- Module Development: done in this PR (MOD workstream), nothing to apply.
- [Testing](Testing), [Implementation Plan](Implementation-Plan), [Home](Home): none.

## [2026-11-13] ingest | MOD-31 HLS timing and bytes as labels

The hls fixture now checks its segment cadence and its bytes through the `temporal` labels of `modules/hls/fixtures/expected.yaml`, which RLM-22 made possible, and `hls_check.py`, `test_hls_check.py`, and `hls.playbacks.json` are gone, as `rtp_check.py` went in MOD-24. The `capture.sh` script, `mk/mod-hls.mk`, and `.github/workflows/mod-hls.yml` no longer call the script. The labels are the block that the RLM-22 log entry gave, and they keep the `arrivals` label of `hls_segment`:

- `temporal.packets` for `hls_vod`, `hls_live`, and `hls_segment`: client direction, `path: '/v\d+/seg\d+\.ts$'`, a constant 400 ms with `tolerance_ms: 40`, `within: 0.9`, `mean_tolerance_ms: 20`, and `min_samples: 3`. `hls_segment` has `join_ms: 800`, which makes the segment connections of `vod_segments` one playback.
- `temporal.rungs` for the same three applications: the ladder `160000, 320000, 640000` bit/s, 400 ms per segment, `min_samples: 4`, `walk: up` for the two vod applications, and `streams` of 3, 1, and 3. The tolerances are the defaults of the labels (188 octets for a body, 5% for the byte share and the bit rate).

The strength is that of the script. A mean gap within 5% of the segment duration is `mean_tolerance_ms: 20`, 90% of the gaps within 10% is `tolerance_ms: 40` with `within: 0.9`, a body within one transport stream packet is `body_tolerance_bytes`, and the byte share per rung and the bit rate within 5% are `share_tolerance` and `rate_tolerance`. The vod playbacks walk up the whole ladder and the live playbacks do not have to, as before. Three differences from the script remain, and the first two were the findings of RLM-22: a playback with fewer than `min_samples` requests is counted as too short and not failed, so the `streams` count is what catches a missing playback; the playbacks are counted per application (3, 1, 3) and not as one number for the capture (7); and the labels join segment connections that are less than `join_ms` (two segment durations) apart, as the script did with its own constant.

Evidence is `modules/hls/fixtures/test_temporal_labels.py` (23 tests, `python3 -m unittest discover -s modules/hls/fixtures`, pure Python, no tshark and no nDPI, which the mod-hls workflow already runs):

- The committed capture passes with the labels of the file. Its 7 playbacks are judged (3, 3, and 1 per application, 32 gaps in the one playback of segment connections), and the bit rate of each is within 1% of the ladder (375327 against 373333 bit/s for each ladder playback, 0.5%).
- The same capture with the time inside every playback stretched by 1.15 or 0.8 fails for all three applications. A stretch of 1.06 (every gap inside 40 ms, the mean 24 ms off) fails only through `mean_tolerance_ms`, and it passes when that label is taken out. `python3 -m realism score` with nDPI 4.2 and tshark 4.2.2 exits 1 for the 1.15 and the 1.06 copies and 0 for the committed capture (the `hls.report.json` is scored again, report format 0.20.0, `temporal` passes).
- Synthetic playbacks fail for the wrong bit rate: a ladder whose top rung is 20% short (a body of 25568 octets against 32000), a live rung 25% long, and a segment connection whose rung 0 is twice as large. They also fail for a drifting cadence (432 ms, inside the tolerance, caught by the mean), a burst, a missing playback (2 of the 3 vod playbacks), and a vod playback that stays on rung 0. The same writer with the right bytes and the right cadence passes.
- `LabelsMatchParamsTest` reads `params.json` and compares it with the labels: the ladder, the segment duration (also the packet time and the arrival time), `join_ms` as two segment durations, the playback counts, the walk for the vod scenarios only, the number of stages with the number of rungs, the minimum sample counts against the length of each playback, the application of each port, and the rung path with the segment path.

The report `modules/hls/fixtures/hls.report.json` was scored again (it was at format 0.11.0), so that it holds the packet gap and rung comparisons. The README of the module and the module and Modules pages describe the labels in place of the script.

Not verified here: the CI run of the mod-hls job, which installs the pinned nDPI 4.14 and tshark (this sandbox has nDPI 4.2.0 and tshark 4.2.2), and `capture.sh`, which needs root and the namespace harness (`bash -n` passes). Zeek is not part of the hls job.

### Shared page notes

- [Module Development](Module-Development) is updated by this package (MOD workstream): the `hls` module is named in the labels paragraph, the test that compares labels with `params.json` is described, `streams` is explained as what catches a missing playback, and the "Watch out for" section has a new entry, "Numbers that the labels and the capture parameters both hold drift apart".
- [Modules](Modules) is updated by this package (the hls row and the hls acceptance paragraph).
- [Realism](Realism): the temporal section still says, in the line on `packet_gap` and in the paragraph "Requests of one kind and bytes per rung", that the `hls_check.py` of the hls module stays until a MOD package moves its checks. Replace "and the `hls_check.py` of the hls module stays until a MOD package moves its checks into labels" with "and since MOD-31 the hls module states its segment cadence and bytes as labels", and in the paragraph "Requests of one kind and bytes per rung" say that MOD-31 did the move, that `hls_check.py` and `hls.playbacks.json` are deleted, and that the evidence for the committed capture is now `modules/hls/fixtures/test_temporal_labels.py`. The Evidence paragraph names `hls.playbacks.json` as the record of the bit rates of the 7 playbacks, which no longer exists: `realism/tests/test_http_rungs.py` reads it too (`test_the_byte_numbers_equal_those_of_hls_check`), so that test fails once this package merges and needs a follow up in the RLM workstream (see the findings).
- [Testing](Testing): the hls module has `test_temporal_labels.py` in place of `test_hls_check.py`, if that page lists it.
- [Home](Home) and [Implementation Plan](Implementation-Plan): none.
- Findings:
  - `realism/tests/test_http_rungs.py` reads `modules/hls/fixtures/hls.playbacks.json` and the old `expected.yaml` (`hls_labels` replaces the temporal section of the file with its own, which still works). Deleting `hls.playbacks.json` makes `test_the_byte_numbers_equal_those_of_hls_check` fail, and the realism job with it. This package is limited to `modules/hls/`, so it could not change that test. The coordinator should either apply the one test change before merge (replace the comparison with `hls.playbacks.json` by the committed numbers, or delete the test, because `test_temporal_labels.py` now holds the equivalent assertion that the bit rate of each playback is within 1% of the ladder) or merge them together. The failing test is a fact about the order of merges and not about the labels.
  - The metric catalog has no series for the rung bytes (the finding of RLM-22 stands).

## [2026-11-13] ingest | OPS-07 take over a blocked item

`fps_swarm.py takeover` refused an issue that carried `status:blocked`, although the [Swarm Protocol](../Swarm-Protocol.md#takeover) defines a takeover as the claim of an item whose newest card is expired, released, or blocked. The coordinator had to relabel an item by hand (CTL-49, batch 34; PR or issue #527 on 2026-11-13). The tool now accepts `status:blocked` and keeps every other check of the claim steps. The promotion sweep also reports each blocked item whose blocking comment names no blocking issue, or that has no blocking comment, with a `blocked:` line on stderr. The [Operations](../Operations.md#swarm-helper-blocked-items) page describes both changes. The protocol text already matched the new behavior, and a test reads it to keep the two in agreement.

### Shared page notes

- [Swarm Protocol](../Swarm-Protocol.md), section Takeover: add "It also accepts an item that carries `status:blocked`, and it still refuses an item that carries `needs:split` or `type:followup`, because those need a planner first." after the sentence about `status:in-progress`.
- [Swarm Protocol](../Swarm-Protocol.md), section Block: after "A marker without issues means that only the owner can unblock the item, so the sweep leaves it alone." add "The sweep prints a `blocked:` line on stderr for such an item, and for a blocked item without any marker, so the coordinator sees which items wait for a person."
- [Swarm Protocol](../Swarm-Protocol.md), helper table: no change is needed; the `takeover` row already says "or was blocked".
- Workflow: no change to `.github/workflows/swarm-scan.yml`. The new line goes to stderr, so the scanner's stdout rows keep their format.

## [2026-11-13] ingest | QA-13, the Zeek event queue weird at the end of the Gate 2 mix

Issue #548. One qa-gate2 mix run of CTL-49 failed its parser error check on the Zeek weird `event_queue_overflow_drain` at +141.023 s of a capture of 141.023 s, with no session, and passed on rerun.

**Cause.** Zeek's `src/Event.cc` raises the weird in `EventMgr::OverflowDrain` when the event queue holds more than `max_event_queue_size` events (`const max_event_queue_size: count` in `src/const.bif`; 0 disables the limit). It builds the `net_weird` event by hand, so the weird has no connection and the weird log gives it no endpoints. The parser error check counts a weird without endpoints as unattributed. The mix capture ends many connections at once, so the queue can overflow while Zeek reads the last packets. This is read from the Zeek source and from the first failure; no worker had Zeek installed, so the new CI runs are the first test of the setting.

**Fix.** `tests/gates/gate2/zeek-gate2.sh` starts the real Zeek with `max_event_queue_size=0` when it reads a capture, and `mix.sh` sets `FPS_ZEEK` to it for the realism runner of the mix stage. No rule leaves a weird out, so every weird of a session still fails. `test_zeek_gate2.py` runs the wrapper against a stand in for Zeek and shows through the realism Zeek runner that the weird of a session stays a finding and the queue weird is gone.

### Shared page notes

- Module Development, Watch out for: not needed. The setting applies to the mix capture only and no module author meets it.
- Realism page and `realism/parser_errors.py` (RLM-23 holds these files in this batch, so QA-13 does not edit them): if the owner wants a second line of defense, add a named rule to the parser error check that does not count a Zeek weird of `event_queue_overflow_drain` that has no session (a finding with no complete 5-tuple), and list it under `not_counted` with the rule name, as the port collision rule does. A weird of a session with the same name would still count. The rule is not needed while `zeek-gate2.sh` is in place, and the suite has no copy of it.
- Testing page: nothing.

## [2026-11-13] ingest | RLM-23 Expected parser findings in every session of a rule

A session rule of the labels can now hold each of its sessions to its `expect_findings` (issue #551, the remainder of #513). The rule takes the optional boolean `expect_every_session`. Without it, or when false, RLM-20 applies unchanged: one finding in any session of the rule meets a declared item. With `expect_every_session: true`, every session that the rule matches first must show every declared item of a parser that ran. The parser error check (`realism/parser_errors.py`) adds one entry to `missing_findings` for each session that lacks an item. The entry has the RLM-20 fields (`session_rule`, `application`, `parser`, `item`) and `session`, `transport`, `client`, and `server`, and each entry adds 1 to `realism.check_failures`. The report format is 0.21.0, and the four fields are optional in the schema, so reports of 0.20.0 and older still validate. The labels schema has the new property, and the labels file stays at `version: 1`.

Design choices:

- A rule level boolean, not a count (`max_count` of the #513 sketch) and not a per item flag. The question that a strike module asks is "is each session of this scenario malformed", and a boolean answers it without a number that drifts when the scenario sends more requests.
- The setting needs `expect_findings` in the same rule and is refused otherwise, so a typo cannot silently do nothing.
- Only the entries of a rule with the setting carry the session fields, so a rule without it reports exactly what RLM-20 reported. A rule with the setting that matches no session gives one entry per item without a session, as RLM-20 does, so an empty rule still fails.
- Expected findings, undeclared findings, the port collision rule, and unchecked items of a parser that did not run work as in RLM-20. A finding of one session never meets the item of another.
- Matching on payload content stays out, as the plan decided: the session table holds no payload, and a separate server port per scenario selects the sessions.

Evidence: `realism/tests/test_expected_findings.py` has 14 new test cases. A capture with three malformed DNS sessions and findings for two of them fails under the setting and names the third by session id and endpoints, and the same capture passes without the setting and with `expect_every_session: false`. Further tests cover a passing capture, several lacking sessions, items and parsers, a finding that stays in its own session, another rule without the setting next to one with it, a rule that matches no session, an item of a parser that did not run, the report schema with and without the session fields (and a session entry without its client failing), the refused values, and the labels schema agreeing with the parser. One test runs the real tshark on two malformed DNS answers and one clean lookup: with the setting the clean session is named, without it the capture passes. The 0.20.0 version assertions of the other realism tests follow the bump. `make lint-rlm test-rlm` passes (ruff, mypy, and 935 passed with 9 skipped). Every committed labels file loads, and the dns, http1, ftp, and hls fixtures still score with exit 0 under tshark.

Findings:

- The controller schema copy (`controller/internal/report/schema/realism-report.schema.json`, `go generate` target, equality tested by `realism_test.go`) and `ui/src/api/schema.d.ts` (regenerated with openapi-typescript 7.13.0, the pinned version, and only the expected lines changed) are refreshed in this pull request, as RLM-20 and RLM-22 did. They lie outside `realism/`, and the Go test and `npm run check:api` need them. No Go code could be built here, and the copy was made with `cp`.
- No committed labels file declares `expect_findings` yet, so no fixture changed. The strike module (MOD-28) can set `expect_every_session: true` on each malformed scenario's rule once that scenario has its own `server_port`.
- Zeek was not installed here. The Zeek side of the per session check is covered with stub parsers only.

Shared page notes:

- [Module Development](Module-Development), section "Fixtures and realism" (the labels of a fixture are the interface of a module author; MOD workstream, not in the paths of this package). In the paragraph that starts "A module whose traffic is malformed on purpose", replace the sentence "One finding of any session of the rule meets an item." with this one:

  > Unless the rule sets `expect_every_session`, one finding of any session of the rule meets an item.

  Then add this paragraph directly after that paragraph and before the paragraph that starts "What the repository does for first party modules goes further":

  > When every session of a scenario must be malformed, set `expect_every_session: true` on its rule. Every session that the rule matches first must then show every declared item of a parser that ran, and the entry of `missing_findings` for a session that lacks one names the session (`session`, `transport`, `client`, `server`), so a scenario that comes out malformed in only some of its sessions fails and you can find the session in the capture. The setting needs `expect_findings` in the same rule. A finding of one session never meets the item of another, so declare only items that every session of the rule produces. The rule selects sessions by transport, addresses, and ports only, so give each malformed scenario its own server port and its own rule, as above, and do not set `expect_every_session` on a rule that also matches a well formed scenario, because its sessions would lack the items.
  >
  > ```yaml
  > sessions:
  >   - application: http1
  >     match: {transport: tcp, server_port: 8080}
  >     expect_findings:
  >       tshark: ["http: Illegal characters"]
  >     expect_every_session: true
  > ```

- [Module Development](Module-Development), section "Watch out for". Replace the entry "A declared item is met by one session." with this entry (the entry that stays above it, "Malformed scenarios that share a server port share one rule", is unchanged):

  > **A declared item is met by one session.** An item of `expect_findings` counts as present when any one session of its rule shows it, so a scenario that comes out malformed in only some of its sessions still passes. Set `expect_every_session: true` on the rule of a scenario whose sessions must all be malformed: every session of the rule must then show every declared item, and `missing_findings` names each session that lacks one. The setting cannot tell scenarios apart that share a server port, so give each malformed scenario its own port and rule first (RLM-20, RLM-23).

- [Testing](Testing): the realism entry for `realism/tests/test_expected_findings.py` can add the per session setting (`expect_every_session`, one test with the real tshark that skips without it).
- [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards): none. [Realism](Realism) is updated.

## [2026-11-13] plan | Batch 35 merged, Gate 2 signed off

The owner signed off Gate 2 on 2026-11-13 and approved batch 35 the same day, with RLM-23 added to it. [Gates](../Gates.md) and [Home](../Home.md) record the sign-off.

The coordinator merged the following.
- OPS-07 in PR #552: `fps_swarm.py takeover` accepts a blocked item, and the sweep names blocked items that wait for a person. [Swarm Protocol](../Swarm-Protocol.md) gained both sentences of its notes.
- QA-13 in PR #556: Zeek raises `event_queue_overflow_drain` when its event queue overflows at the end of the mix capture, and the suite now runs Zeek without the queue limit. The "Watch out for" entry of [Module Development](../Module-Development.md) now gives the cause and the setting.
- RLM-23 in PR #554: `expect_every_session` on a session rule, report format 0.21.0. Before merge the coordinator applied its text to Module Development, and reran a `ui` job that failed on an unrelated timing test.
- MOD-30 in PR #553: the smtp and imap capture scripts name their STARTTLS port. The coordinator merged main into the branch so that its Gate 2 mix ran with the QA-13 fix.
- MOD-31 in PR #555: the hls segment cadence and bytes are labels, and `hls_check.py` is gone. Before merge the coordinator changed `realism/tests/test_http_rungs.py` to keep the recorded bit rates, applied the [Realism](../Realism.md) notes, and merged main for RLM-23.

What the batch found:
- The strike fixture of MOD-28 failed its session structure check twice: the last `conn_churn` instance had 25 of its 32 churn connections, and its keeper connection ended at 0.134 s. The capture appears to stop before the spawned flows of the last instance finish. The strike module belongs to the owner.
- The http2 decrypted view counted twice the expected messages in one session, in the `harness` job and in the qa-gate2 `modules` job.
- A UI test of the run view and a kernel backend port range test each failed once.
- QA-13 offers a named rule in the parser error check for the queue weird without a session. It is not needed while the wrapper is in place.

### Shared page notes

None.

## [2026-11-16] decision | D13, autonomous coordination, and the Phase 3 plan

On 2026-11-16 the owner asked the coordinator to run on its own until the project is complete, approving its own batches and delegating the owner's decisions to a vetting agent. [D13](../../decisions/0013-autonomous-coordination.md) records that delegation and its limits. The coordinator put five questions to the vetting agent, and all five answers below are vetted by Fable 5.2.

The questions and answers:

1. **The D13 draft.** Approved with changes. The vetting agent replaced "any decision the protocol gives to the owner" with a closed list, required a separate read only vetting session that may defer to the owner, kept the Jev key out of the repository, CI, and fat-nuc, and lowered the Jev stop to 0.2 for the secret, self hosted runner, and protected host rules. It also widened what stays with the owner: D13 itself, the specification and gate criteria, the Gate 3 sign-off, breaking contract changes, `deny.toml`, the hard rules, every change to fat-nuc, fork approvals, and spending. The same pull request amends `AGENTS.md`, `CONTRIBUTING.md`, the [Swarm Protocol](../Swarm-Protocol.md), and the [Implementation Plan](../Implementation-Plan.md).
2. **Host tests on fat-nuc through a self hosted workflow.** The vetting agent approved a dispatch only workflow without sudo. The owner then chose a relay instead, a Claude Code session on the owner's laptop that runs jobs on fat-nuc over SSH with passwordless sudo, and the owner's choice stands. [Operations](../Operations.md#owner-host) describes the relay and keeps the vetting agent's rules for any workflow that names the runner. OPS-08 keeps the CI check that the vetting agent asked for, so a self hosted label can never meet an untrusted trigger.
3. **Phase 3 readiness.** Approved with changes before seeding:
   - TRN-10 becomes size S, writes decision record 0014 (0012 is D12), and depends on two new measurement packages, TRN-17 for smoltcp and TRN-18 for an own stack.
   - TRN-11 no longer depends on TRN-10 and tests AF_XDP on a veth pair in CI. Its rate test moves to TRN-19 with a 20% tolerance, the noise S3 recorded.
   - DHCP moves from HST-03 to HST-04, which waits for a schema field.
   - TRN-13 waits for an SR-IOV or bare metal host.
   - AGT-22 wires TRN-14 into the agent.
   - QA-06 is scoped to KVM.
   - QA-07 waits for the owner to name the reference KVM host.

   fat-nuc has 8 vCPUs, so it cannot host the 16 vCPU guest of tier T1, and that blocker goes to the owner.
4. **Open issues.**
   - #482 becomes CON-33, a fix inside the examples with no schema change.
   - #89 closes, because CON-23 already added `realism.parser_errors`.
   - #74 becomes CON-32 in part (kernel release, selected backend, XDP driver mode), and the NUMA fields stay open.
5. **Limits and risks.**
   - The pull requests are authored and merged under the owner's account and `main` has no branch protection, so the log is the audit trail.
   - A pushed workflow that names the runner on `push` would run before review.
   - Fork runs are never approved.
   - The coordinator stops on a red `main` twice in a row, a confirmed security flag, a deferral, or any need to change fat-nuc.

The coordinator also added RLM-24 (a reused TCP client port starts a new session), the cause of the doubled HTTP/2 message counts of batch 35.

### Shared page notes

None.

## [2026-11-16] ingest | OPS-08 CI check that keeps self hosted runners off untrusted triggers

`tools/swarm/check_self_hosted.py` reads every file of `.github/workflows/` and fails a job that names a self hosted runner unless the workflow starts only on `workflow_dispatch` and `schedule`, the job (or else the workflow) has `permissions` with `contents: read` and no write value, every `actions/checkout` step of the job sets `persist-credentials: false` (and the job has one), and the job sets `timeout-minutes` to a positive whole number (issue #579). A job is self hosted unless every `runs-on` label is `ubuntu-*`, `windows-*`, or `macos-*`, so `self-hosted`, `fps-bench`, any other name, a runner group, and an unresolved expression all count. The command exits with 0, 1 for a broken rule, and 2 for a file that cannot be parsed. [Operations](Operations) has the new section "Self hosted runner check".

Design choices:

- **A job level `if:` is not accepted in place of the trigger rule.** Rule 1 of "Owner host" says the workflow has no pull request, push, comment, `workflow_run`, or `workflow_call` trigger, and D13 says the same. A guard lives in the file that a branch can change, and one wrong clause sends code of a fork to fat-nuc, while the trigger list is a set that the check reads exactly. The guard stays useful as a second layer, so the check warns on stderr, without failing, when a self hosted job has no `if:` that names `github.ref == 'refs/heads/main'`, because `workflow_dispatch` starts the file on any branch.
- **Fail closed.** Anything that is not a hosted label counts as self hosted, including a matrix reference with a non hosted value and an expression that cannot be resolved.
- **Only self hosted jobs are held to rules 2 to 4.** The hosted jobs of the same workflow are not checked, and a job that calls a reusable workflow has no runner of its own (the callee must have `workflow_call`, so it fails on the trigger rule if it names a self hosted label).
- **Not checked:** the ban on a secret in rule 2 and rules 3 to 5 (inputs through `env`, no sudo, no host changes), which need a reading of the steps and stay with the reviewer.

Evidence: `tools/swarm/test_check_self_hosted.py` has 76 test cases. They fail a self hosted workflow with each of `push`, `pull_request`, `pull_request_target`, `issue_comment`, `workflow_run`, `workflow_call` and four more events, in the mapping, list, and single name forms of `on:`, and with the YAML 1.1 reading of `on` as `True`. They also cover every non hosted label form, hosted and mixed matrices, the permission, checkout, and timeout variants, the guard that does not excuse a `push`, and the exit codes. `ruff` and `mypy --strict` pass on both files, and `python3 -m pytest -q tools/swarm` passes (152 tests).

Findings:

- **The check fails on `main` today, for one reason.** `.github/workflows/qa-bench.yml` has the triggers `push`, `pull_request`, `schedule`, and `workflow_dispatch`, and its job `nightly` runs on `[self-hosted, linux, fps-bench]`. The output is `qa-bench.yml: trigger: names a self hosted runner in job(s) nightly but is also started by: pull_request, push`. The job passes every other rule already (workflow level `contents: read`, `persist-credentials: false`, `timeout-minutes: 45`, and a guard that names `refs/heads/main`). All 43 other workflows have only hosted jobs. The job `if:` that guards `nightly` skips it for a pull request, which is why it is safe in practice, but rule 1 says the workflow has no such trigger, so the file must change.
- **What the coordinator must change** (workflows are shared files, so this package did not edit them). Move the job `nightly` into a new file `.github/workflows/qa-bench-nightly.yml` with `name: qa-bench-nightly`, `on:` holding only `schedule` (cron `"17 2 * * *"`) and `workflow_dispatch` (with the `baseline` input), `permissions: contents: read`, and the unchanged job, keeping its `if:` (the repository and `refs/heads/main` guard), `timeout-minutes: 45`, `concurrency`, `env`, and steps. In `qa-bench.yml`, delete the job `nightly`, the `schedule` trigger, the `baseline` input (keep `workflow_dispatch` only if wanted for the `test` job), and the `if: github.event_name != 'schedule'` line of `test`, and update the header comment. A test in the suite (`test_qa_bench_nightly_job_alone_would_pass_in_a_workflow_of_its_own`) builds exactly that split from the real file and shows that both halves pass. It keeps passing after the real split. References to update: `bench/README.md` (lines 30 and 77, the workflow name and file), `docs/wiki/Testing.md` line 18 (`nightly` job of `qa-bench.yml`).
- **Order matters.** Add the CI step below only in the same pull request as the split, or after it. With the step in place and `qa-bench.yml` unchanged, the job `ops` fails on every push to `main` that touches `.github/**`, and D13 stops the coordinator after `main` is red twice.
- The check does not stop a pull request from editing the check itself or removing its step. The reviewer still reads any diff of `tools/swarm/check_self_hosted.py` and of the `ops` workflow, as D13 already asks for the self hosted runner rule of the Jev gate.

Shared page notes:

- **`.github/workflows/ops.yml`** (shared file, coordinator only). In the job `ops`, add this step after `- run: make lint-ops test-ops` (the step before it installs PyYAML through `tools/contracts/requirements.txt`, and the workflow already runs for any change under `.github/**` and `tools/swarm/**`):

  ```yaml
      - name: Keep self hosted runners off untrusted triggers
        run: python3 -I tools/swarm/check_self_hosted.py
  ```

  `tools/swarm/test_check_self_hosted.py` already runs in `ci.yml` (`python -m pytest -q tools/contracts tools/plan tools/swarm spikes/s4-trex-astf`), so the tests need no further step. Optionally, `mk/ops.mk` (a shared file) can run the same command from `lint-ops` with the line `$(PYTHON) tools/swarm/check_self_hosted.py`, so an agent runs it locally with `make lint`.
- **[Testing](Testing), line 18** (Performance row): after the split, change "through the `nightly` job of `qa-bench.yml`" to "through the workflow `qa-bench-nightly.yml`".
- **`bench/README.md`** (outside this package's paths): in the paragraph that starts "Decision D12 item 6", change "the `nightly` job of `.github/workflows/qa-bench.yml`" to "the job of `.github/workflows/qa-bench-nightly.yml`", and in step 6 of "Registering the owner host" change "Run the workflow `qa-bench`" to "Run the workflow `qa-bench-nightly`".
- **[Module Development](Module-Development):** no change, because this package changes nothing that a module author writes or meets.

## [2026-11-16] ingest | TRN-17 TCP stack bench harness with a kernel reference stack

`engine/fps-tcp` is a new crate with a `TcpStack` trait, three workloads, and the kernel loopback TCP as its reference stack. The workloads touch sessions only through `SessionIo`, so a measurement includes the adapter. `session_rate` reports completed sessions per second with p50 and p99 times, `throughput` reports delivered Gbit per second and checks every byte, and `socket_scaling` grows the held sockets in steps and reports the setup rate, the memory per socket, the cost of one poll with idle sockets, and the session rate that a probe sees. The command `cargo run --release -p fps-tcp --example tcp_bench -- ARGS` takes plain arguments and writes an `fps-bench/v1` document of the suite `tcp-stack`. The component page [Transport](Transport#tcp-stack-bench-harness) describes it.

The package was re-scoped under D13 on 2026-11-16, because `cargo deny` rejects `smoltcp 0.14.0` and `managed 0.8.0` (license 0BSD, which `deny.toml` does not list), and loosening `deny.toml` stays with the owner. The first worker had built a complete smoltcp adapter, and it is preserved on the branch `wp/TRN-20` with no pull request. TRN-17 now has no smoltcp and no `managed` in any `Cargo.toml` or in `Cargo.lock`, and `cargo deny check` passes. `deny.toml` uses `all-features = true`, so an optional dependency or a feature flag would not have helped. The seam (`TcpStack`), `SessionIo`, the workloads, the clock, and the host facts stayed. The smoltcp adapter and its in memory link moved to TRN-20.

The sandbox runs of the reference stack (2 vCPU, 8 GiB, shared with other workers, an open files limit of 20,000, not the GitHub runner and not fat-nuc) give 14,000 to 35,000 sessions per second at 32 concurrent sessions, about 20 Gbit/s over four uploads on one core, and 0.35 to 0.5 KB of user space memory per socket. The scaling run ended at 19,815 sockets, where the open files limit refused the next socket. The results are committed in `engine/fps-tcp/results/sandbox-2vcpu/` and labelled as results of the reference stack.

Finding, a kernel stack scales by descriptors. Every socket is a file descriptor, so a scaling run ends at the open files limit of the process, and the report lists `open_files_soft_limit`. The workload now treats a refused socket as the end of the run with the steps measured so far, in place of an error that loses them. A host that should reach 1,000,000 sockets needs a limit above 1,000,100. The kernel also keeps socket memory outside the resident set, so `bytes_per_socket` shows only the user space cost of a socket, and the idle poll of a kernel run is zero by construction.

Finding, the draft numbers of smoltcp, which live on `wp/TRN-20`. The draft reached 1,000,584 sockets at 1.59 KB per socket in 64 shards within 35 s, and the poll with idle sockets grew from 15 ns per socket at 16,016 sockets in one shard to 52 ns per socket at 1,000,584 sockets. The scaling is linear in the sockets of a set, so a smoltcp based backend needs many small shards or a flow table of its own.

Finding, two behaviors of the kernel on loopback. A reset reaches the peer after the bytes that arrived before it, so a reader sees the data and then `ConnectionReset`, where an in memory stack discards the data first. The test `abort_resets_the_peer_and_ends_later_operations` reads until the error. The source ports of a client are about 28,000 per server address and port, so the scale workload now puts at most 20,000 sessions on one server port.

### Shared page notes

- [Testing](Testing): `test-eng` and the `rust` job of `ci.yml` already run the tests of `engine/fps-tcp`, which are the unit tests, `tests/kernel.rs` (the reference stack through `SessionIo`), and `tests/workloads.rs`. One sentence after the `test-eng` row is enough, for example "`fps-tcp` also has the bench command `tcp_bench`, see [Transport](Transport#tcp-stack-bench-harness)". A make target for the small profile would belong in `mk/trn.mk`, which is outside the paths of this package.
- CI runner results (coordinator): this package committed results from the agent sandbox and not from a hosted runner, because a workflow file is outside its paths. A workflow that produces them can be `.github/workflows/trn-tcp-bench.yml` with the trigger `workflow_dispatch`, `runs-on: ubuntu-24.04`, `timeout-minutes: 30`, `permissions: contents: read`, the steps `actions/checkout@v4`, `dtolnay/rust-toolchain@stable`, `Swatinem/rust-cache@v2`, and `cargo run --release -p fps-tcp --example tcp_bench -- --profile small --label "github hosted ubuntu-24.04" --out tcp-bench-small.json`, and an `actions/upload-artifact@v4` step for the file. The coordinator can commit the artifact to `engine/fps-tcp/results/github-hosted/`. It must not name a self hosted runner.
- TRN-20 (owner): the smoltcp adapter waits for the owner to allow `0BSD` in `deny.toml`, or to allow `smoltcp` and `managed` by exception. The branch `wp/TRN-20` holds the working adapter on top of this harness, so TRN-20 rebases it onto the merged TRN-17, restores `SmolStack`, `src/link.rs`, `tests/smol.rs`, the smoltcp flags of `tcp_bench`, and the dependency, and measures it on the same hosts.
- [Module Development](Module-Development): none, because the package changes nothing about how a module is written. [Home](Home) and [Implementation Plan](Implementation-Plan): none.
- `Cargo.lock` gains the crate `fps-tcp` with `fps-io`, `thiserror`, and `tokio`, which the workspace already locks. The lock file has no entry for `smoltcp`, `managed`, `heapless`, `hash32`, `bitflags 1.3.2`, or the `defmt` family, which only the smoltcp adapter needed.

## [2026-11-16] ingest | TRN-11 AF_XDP packet input and output

TRN-11 (issue #562, batch 36) added the crate `engine/fps-backend-afxdp`, which gives a user space transport whole Ethernet frames in batches on one queue of a network device. `FrameIo` is the published frame trait, with `recv_batch` and `send_batch_with` that lend frame memory and never block, the copying `send_batch`, `flush`, `wait_readable`, and counters. `open_port` opens one AF_XDP socket per queue, each with its own UMEM and the fill, completion, receive, and transmit rings, attaches a six instruction XDP program through a BPF link, and returns an `AfXdpQueue` per queue. A queue binds with the kernel's choice of zero copy or copy mode, and the mode that the socket reports through `XDP_OPTIONS` is the one that the crate returns. `Workers` runs one thread per queue, pinned if asked. The defaults of `QueueConfig` come from spike S3. The [Transport](../Transport.md#af_xdp-backend) page describes the design, the defaults, and the limits.

The acceptance test `engine/fps-backend-afxdp/tests/veth.rs` runs on the QA-01 harness. It passes frames of 60 to 1,514 bytes both ways over a veth pair on one queue, and over a veth pair with two queues with one worker per queue on both ends, and each frame comes back intact on the queue that sent it. A request for zero copy fails with `EOPNOTSUPP` on the veth pair, `Auto` falls back to copy mode, and the socket confirms the mode. The test starts itself again through `sudo -n` when it is not root, so the existing `rust` job of `ci.yml` runs it, and it fails instead of skipping when `CI=true`.

The first version of the receive path stalled after exactly `ring_size` frames, because it pushed recycled frames to the fill ring without refreshing the cached consumer index. The veth test found it, and `recv_batch` now refreshes the index before it pushes. The kernel also releases the queue of a closed socket in a work queue, so a bind right after a close can fail with `EBUSY` for a few milliseconds, which the Transport page lists as a limit.

The zero copy bind succeeds nowhere in this package, because veth pairs have no zero copy driver. TRN-19 binds in zero copy mode on virtio-net guests.

### Shared page notes

- [Testing](../Testing.md), table of make targets, row `test-eng`: append "; it includes `fps-backend-afxdp`, whose test `tests/veth.rs` runs AF_XDP queues over veth pairs in the namespace harness. The test needs root, so it starts itself again through `sudo -n` as a normal user, skips with a message where neither works, and fails instead of skipping when `CI=true` or `FPS_REQUIRE_AFXDP=1`".
- [Implementation Plan](../Implementation-Plan.md), table of seams: add the row `| Ethernet frame I/O in batches | `FrameIo` in `engine/fps-backend-afxdp` (TRN-11) | TRN | TRN-12, HST-03, TRN-19 |`.
- Workflow, optional and not needed for the acceptance, because the `rust` job of `ci.yml` already runs the test through `cargo test --workspace`. A dedicated job in `.github/workflows/trn.yml` makes a skip impossible and keeps the captured output. Add `engine/fps-backend-afxdp/**` to both `paths` lists of the file, and add this job.

  ```yaml
    afxdp:
      runs-on: ubuntu-24.04
      timeout-minutes: 15
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - name: AF_XDP veth test
          run: cargo test -p fps-backend-afxdp -- --nocapture
          env:
            FPS_REQUIRE_AFXDP: "1"
  ```

- Module Development: no change, because the package changes nothing about how a module is written.
- `Cargo.lock` gains one entry for the new crate, which depends on `libc` and `thiserror` 2, both already in the lock file.

## [2026-11-16] ingest | CON-33 Example tests pair with the example modules

Issue #482 found that `contracts/examples/tests/http_smoke.yaml` names `http1/web_get`, a scenario of the example http1 module, and not one of the first party http1 module. The fix stays inside the examples (`contracts/changes/CON-33.md`, approved by the vetting agent under D13 on 2026-11-16, with no schema or version change). `http_smoke.yaml` keeps its name and gets a first line that says it pairs with the example modules, `contracts/README.md` says that an example test pairs with the example modules unless it names a first party scenario, and the new `contracts/examples/tests/http1_first_party.yaml` runs `http1/single_fetch`. `tools/contracts/validate.py` validates it against `modules/http1` through `FIRST_PARTY_TESTS`, as it does `dns_zone.yaml`. [Contracts](Contracts) has a row for it.

Decisions.

- `http1/web_get` is not renamed. The validator, the plan example, the UI mock, the CLI end to end test, and spike S4 rely on it.
- The tests in `tools/contracts/test_contracts.py` show that the new test passes against the first party module and that a scenario no first party manifest defines (`http1/web_get`) fails with an unknown scenario error.

Findings.

- Two readers of the whole `examples/tests/` directory sit outside the paths of CON-33 and need an edit with the new file: the controller store tests (`exampleModuleScenarios` in `controller/internal/store/helpers_test.go` maps `dns/lookup_a` to `dns/resolve` and needs `http1/single_fetch` to `http1/web_get`) and the UI test `ConfigEditor.test.tsx` (the stored configuration count goes from 6 to 7). The change entry lists them.

### Shared page notes

None.

## [2026-11-16] ingest | CTL-16 multi agent runs

CTL-16 adds `controller/internal/multiagent/`. A `Coordinator` checks the clock offset of every agent against a limit of 10 ms before it sends any command, splits the test into one plan per agent, prepares all agents, and starts them at one instant that it converts to the clock of each agent. A `Collector` sums the counter snapshots of the agents exactly in unsigned 64 bit integers. [Controller](../Controller.md) describes the package.

What the package found:
- The agent manager ignores `Heartbeat.agent_time`, so the controller cannot measure a clock offset today. `ClockSource` is an interface with no production implementation. A follow up in the owner of `internal/agents` (CTL-06) should record the offset per agent, and wire it into `multiagent.Config.Clocks` and the controller. The contract needs no change.
- `fakeagent` sends `timestamppb.Now()` as `agent_time` and has no option to skew it, so a test of the real heartbeat path with a skewed agent needs a change in `internal/fakeagent`.
- The estimate `agent_time` minus the receive time includes the one way heartbeat delay. A tighter bound would need `HeartbeatAck` to echo `agent_time`, which is a contract change for the owner to weigh.

### Shared page notes

None.

## [2026-11-16] ingest | UI-07 web UI end to end suite

UI-07 adds a Playwright suite that runs the built UI in Chromium against the real `fps-controller` and the fake agents of `fps-fakeagent`, where the earlier browser tests ran against the mock server. The suite is in `ui/e2e-controller/` and runs with `npm run e2e:controller` after `npm run build`. A global setup builds or finds the Go binaries, starts the controller on free ports with a temporary data directory and three tokens, enrolls the agents `local` and `spare`, installs the example modules `http1` and `dns`, starts the fake agents with `-finish-after 10s`, and serves the build with `vite preview`, which forwards `/v1` to the controller. Four specs cover the configuration flow (create, validate on the controller, save, list, reopen, a controller finding on a field), the run flow (start from the form, live counters, completion, a stop, a run opened in the middle, a missing run), the report flow (a passing and a failing run, the links between list, live view, and report, and the comparison), and the agents view (the registered agents and ports, reserve and release with a reload). Every page runs axe-core with the color contrast rule. The [Web UI](../Web-UI.md#end-to-end-suite-ui-07) page describes the stack, the specs, and the differences from the mock.

The worker sandbox cannot download Go modules, so the controller and the fake agent never built there. The setup and the specs ran locally against a stand-in that only logs the two start records and accepts the setup calls, which proved the process handling, the module archives, the preview proxy, and the browser launch. The first run against the real controller is the CI job below.

### Shared page notes

- Workflow `.github/workflows/ui.yml` (coordinator file, hosted runner only, no self hosted runner): add `controller/**` to the `paths` of both `push` and `pull_request`, so a controller change runs the suite, and add this job after `browser`. The workflow already sets `permissions: contents: read` for every job, and the new job needs nothing more.

  ```yaml
    controller-browser:
      runs-on: ubuntu-24.04
      timeout-minutes: 30
      env:
        GOWORK: "off"
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-node@v4
          with:
            node-version: "22"
            cache: npm
            cache-dependency-path: ui/package-lock.json
        - uses: actions/setup-go@v5
          with:
            go-version-file: controller/go.mod
            cache-dependency-path: controller/go.sum
        - run: make ui-deps
        - name: Install the Playwright browser
          working-directory: ui
          run: npx playwright install --with-deps chromium-headless-shell
        - name: Build the UI
          working-directory: ui
          run: npm run build
        - name: Run the browser tests against a real controller
          working-directory: ui
          run: npm run e2e:controller
        - name: Keep the Playwright report and the logs of the stack
          if: failure()
          uses: actions/upload-artifact@v4
          with:
            name: ui-controller-playwright
            path: |
              ui/playwright-report
              ui/test-results
            if-no-files-found: ignore
  ```

  The browser step uses `--with-deps` exactly as the existing `browser` job does, so it adds no bare `apt-get` line of its own. The job takes the Go binaries from `go build` inside the setup, so it needs no extra build step. The header comment of `ui.yml` should add one sentence: "The controller-browser job runs the Playwright suite of UI-07 against a real controller with fake agents."
- Makefile area `mk/ui.mk` (shared): add a target that mirrors the job, outside `make e2e` and `make test` because it needs a browser and the Go module proxy:

  ```make
  # Browser suite against a real controller with fake agents (UI-07). It needs a
  # Playwright browser and Go modules, so ui.yml runs it.
  .PHONY: e2e-ui-controller
  e2e-ui-controller: ui-deps
  	cd $(UI_DIR) && $(NPM) run --silent build && $(NPM) run --silent e2e:controller
  ```

- [Testing](../Testing.md), table row `e2e-ui`: append "; `e2e-ui-controller` runs the same browser tests against a real controller with fake agents (UI-07), in the job `controller-browser` of the workflow `ui`".
- [Testing](../Testing.md), required levels: no change. The UI row already lists the browser level.
- [Module Development](../Module-Development.md), Watch out for: no entry. The package changed nothing that a module author meets.

## [2026-11-16] plan | Batch 36, the first batch under D13

Batch 36 is the first batch that the coordinator ran under [D13](../../decisions/0013-autonomous-coordination.md). The vetting agent recommended the batch, and the owner's standing instruction to fix found bugs added RLM-24. The coordinator merged five pull requests, each after green CI and the Jev gate:

- OPS-08 in PR #580: `tools/swarm/check_self_hosted.py`.
  - The check finds one workflow on `main`. `qa-bench.yml` holds the self hosted nightly job and also starts on push and pull request.
  - The split it asks for touches a file that the owner asked on 2026-11-10 to keep untouched, so it waits for the owner. [Operations](../Operations.md#self-hosted-runner-check) says so.
- CON-33 in PR #581 fixes bug #482. Before merge the coordinator updated two test counts outside the package paths, because the store and UI tests count every example test.
- RLM-24 in PR #583: a reused TCP client port starts a new session. Before merge the coordinator applied its two "Watch out for" entries to [Module Development](../Module-Development.md).
- CTL-16 in PR #582: multi agent runs. It found that the controller has no production source of clock offsets, so the coordinator added CTL-51.
- TRN-11 in PR #585: AF_XDP packet input and output. The coordinator added the `afxdp` job to `trn.yml`, with `FPS_REQUIRE_AFXDP=1`, and the [Testing](../Testing.md) and [Implementation Plan](../Implementation-Plan.md) rows from its notes.

Jev scored every merged diff below 0.2 on the secret, self hosted runner, and protected host rules, and below 0.5 on the others.

Two packages are still open:

- UI-07 in PR #584.
  - The coordinator added the `controller-browser` job to `ui.yml`. Its first run passed 10 of 14 browser tests against the real controller, and a worker is fixing the other four.
  - Jev scored the diff 0.47 on the secret rule, for the fixed tokens of the test controller, so under D13 the vetting agent reviews it before merge.
- TRN-17 in PR #586 waits for the owner. `cargo deny` rejects `smoltcp` and `managed`, which are both licensed `0BSD`, and D13 keeps any loosening of `deny.toml` with the owner. Its measurements are useful already: smoltcp reaches 1,000,584 sockets at 1.59 KB each, and its idle poll costs from 15 ns per socket at 16,016 sockets to 52 ns at 1,000,584.

The owner's relay ran its first jobs on fat-nuc on 2026-11-16:

- It rejected an inline `python3 -c` job, as it should.
- It passed a checkout with `tools/plan/plan.py check`.
- It found that its SSH account has no passwordless sudo and no `cargo` on the non interactive `PATH`, so host tests that build Rust or need root wait for the owner.

### Shared page notes

None.

## [2026-11-17] ingest | RLM-24 A reused TCP client port starts a new session

The session table of the realism runner no longer merges two TCP connections that reuse a client port (issue #578). `realism/capture.py` started a session for each 5-tuple and so kept the second connection in the first one. It now starts a new session on a SYN without ACK when the connection of the key has seen a FIN or an RST in either direction, and keeps a SYN that repeats on a connection that has not closed in its session, as tshark does for `tcp.stream`. The decrypted view of `realism/decrypted.py` gives session number n the initial sequence numbers of `initial_sequence_numbers(n)`, where it gave every session 1000 and 5000, so a dissector reads a second connection and not a retransmitted SYN. The batch 35 http2 view of the harness and Gate 2 modules jobs counted 14 HTTP/2 messages in a session that held 7 for this reason.

Design choices:

- The rule reads the packets of a key and not the sequence numbers, so it stays the same for the raw capture and the view, and for the synthetic captures of the tests, which give every session the initial sequence numbers 1000 and 5000. tshark also compares sequence numbers, so a capture that reuses the key and the number is two sessions here and one stream in tshark. No capture of the repository does.
- `Session.connection` (0 for the first session of a key) and a new `SessionResolver` carry the rule to the readers that walk the frames again after `summarize`: `content.read_flows`, `exchanges.read_exchanges`, `structure.connections`, and `temporal._read_streams`. They looked a session up by its key, which is no longer unique, so the packets of both connections would have gone to the last one. The resolver replays the rule and returns None for a connection that is not among the sessions it was given, so `read_exchanges` still works on a subset of sessions.
- UDP is unchanged, because it has no FIN, RST, or SYN.
- The initial sequence numbers step by odd constants (0x9E3779B1 and 0x85EBCA6B), so no two views indexes up to 2**32 share one, and `_frame` wraps the sequence numbers at 2**32.

Evidence: `realism/tests/test_capture.py` and `realism/tests/test_decrypted.py` have new cases on synthetic captures. Two connections on one client port give two sessions (ids 1 and 2, `connection` 0 and 1, 10 packets each), a SYN after an RST gives two, a retransmitted SYN and SYN-ACK stay one session, traffic after a FIN without a new SYN stays one, and UDP on a reused port stays one. The resolver gives the packets of each connection to its session, also when only the second session is given, `read_exchanges` returns `/first` for session 1 and `/second` for session 2, and `connections` gives each its own start. The view of two sessions on one client port summarizes as two sessions with different SYN sequence numbers, and tshark numbers two `tcp.stream` values in it (the test skips without tshark). The initial sequence numbers of 400 view positions are distinct. Every committed capture (15 module fixtures and `realism/tests/fixtures/mix/mix.pcapng`) has the same session table before and after the change: same ids, endpoints, packet counts, and bytes, so no fixture changed its result. `make lint-rlm test-rlm` passes.

Findings:

- Results keyed by the 5-tuple still apply to every session of the key: the nDPI verdict, the tshark findings of the parser error check, the tshark message counts and the TLS hello and Finished records. nDPI itself keeps one flow per 5-tuple. A capture with a reused port therefore counts the session twice in the table and attributes a parser finding to the last session of the key. This is not a regression, since both sessions were one before, and per connection attribution of tshark output would need `tcp.stream` in every field list.
- No fixture reuses a client port, so no committed fixture shows the fix. The proof is the synthetic captures and the view test with tshark.

Shared page notes:

- [Module Development](Module-Development), section "Watch out for", subsection "Listeners, ports, and spawned flows". Replace the last sentence of the entry "The kernel reuses a client source port." (the one that starts "Give every session of a fixture peer its own source port") with the sentence below, which keeps the advice and adds what the realism runner does now:

  > Give every session of a fixture peer its own source port, make `capture.sh` fail with the cause when the capture holds fewer sessions than ran, and key connections in tests by the four tuple, never by source host and port alone (ENG-28). The realism runner splits a reused port the way tshark does: a SYN without ACK on a four tuple whose connection has seen a FIN or an RST starts a new session, and a repeated SYN of an open connection stays in its session, so a fixture that reuses a port still counts every connection (RLM-24). The tshark findings and the nDPI verdict of such a four tuple are one result for both sessions, so a parser error or a mislabel cannot be tied to one of them, and the way to a clean per session result is still a source port of its own.

- [Module Development](Module-Development), section "Watch out for", add this entry after the one above:

  > **The decrypted view of two sessions on one client port counts the messages twice.** You see a message count of 14 in a session that should hold 7 in the `messages` check of a decrypted view, while the capture has two connections. The view keeps the client port of every session, and a view that gives every session the same initial sequence numbers is one connection with a SYN that repeated, so a dissector joins the sessions. `python3 -m realism decrypted` now gives each session of the view its own initial sequence numbers (`realism.decrypted.initial_sequence_numbers`), and the session table starts a new session on a SYN after a FIN or an RST. If you write a view or a capture by hand, give each connection its own initial sequence number, and close a connection with a FIN or an RST before the next one starts on the same ports (RLM-24, issue #578).

- [Testing](Testing): the `test-rlm` entry (if one lists the realism test files) can name `test_capture.py` for the reused client port cases. [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards): none. [Realism](Realism) is updated.

## [2026-11-17] ingest | bug-588 A worker takes one turn before it honors stop

We fixed bug #588, the intermittent failure of `worker::tests::an_error_from_a_loop_ends_only_that_worker` in `engine/fps-backend-afxdp`. The cause was in the worker code: `run` checked the stop flag before the first turn, so a stop that came before the thread was first scheduled ended the worker with no turn and no error, and a queue that was broken from the start was reported as stopped. `run` now takes at least one turn before it honors stop. The new test `a_loop_takes_one_turn_even_when_the_stop_came_first` runs `run` with the flag already set and fails on the old code every time, and the 20 ms sleep of `spinning_workers_stop_promptly_and_count_idle_turns` is gone. Before the fix the test failed 69 of 2000 runs, after it 0 of 2000 in plain, pinned, and loaded runs. The evidence is `docs/handoff/bug-588.md` on the branch `bug/588`. The fix changes no contract and adds no dependency.

### Shared page notes

[Transport](../Transport.md), section Workers, after "A loop that returns an error ends only its own worker.": add "Every worker takes at least one turn, even when `stop` comes before its thread starts, so the error of a broken queue is always reported."

Module-Development "Watch out for": none, the change is not visible to module authors.

## [2026-11-17] ingest | bug-618 The message count check attributes messages per connection

The `messages` check of the realism runner no longer adds the messages of two connections that reuse a client port (issue #618). `realism/messages.py` took the tshark counts per four tuple and looked them up by `session.key`, which two connections on a reused client port share, so each session got the sum (14 HTTP/2 requests for two sessions of 7). The view of `realism/decrypted.py` was already right since RLM-24. `TsharkMessageProbe` now asks tshark for `frame.number` and reports the messages of each frame (`MessageObservation.frames`), and `messages.counts_by_session` replays the session rule of `SessionResolver` over the frames of the capture to give each frame to its connection. A probe that reports no frames, such as the stub, still looks up the four tuple.

Evidence: `test_the_messages_of_sessions_on_a_reused_client_port_count_per_session` in `realism/tests/test_decrypted.py` writes a view of two sessions on one client port with 7 HTTP/2 requests each and runs the check with tshark. Before the change it failed with `surplus http2 request: found 14, expected 7`, after it each session reports 7. `test_parse_frame_fields_keeps_the_frame_of_every_count` covers the new parser. `python3 -m pytest realism` passes.

Findings:

- The tshark findings of the parser error check, the nDPI verdict and the TLS hello records are still keyed by four tuple (see the RLM-24 entry). Only the message count is per connection now.

Shared page notes:

- [Module Development](Module-Development), section "Watch out for", entry "The decrypted view of two sessions on one client port counts the messages twice.": replace its text with the following. The old text says the view fix alone cured the symptom, but the count check still merged the two connections until bug 618.

  > **Two sessions on one client port counted their messages twice.** You saw a message count of 14 in a session that should hold 7 in the `messages` check, while the capture has two connections on one client port, so the `module (http2)` job failed on a correct capture whenever the kernel reused an ephemeral port. Two things joined the sessions: a view that gave every session the same initial sequence numbers (a repeated SYN to a dissector), and a count that tshark reported per four tuple and the check looked up by four tuple. The realism runner now gives every session of a decrypted view its own initial sequence numbers (`realism.decrypted.initial_sequence_numbers`, RLM-24), starts a new session on a SYN after a FIN or an RST, and counts messages per frame and attributes each frame to its connection (bug 618). A capture that reuses a client port therefore passes with the right count per session; if you write a view or a capture by hand, give each connection its own initial sequence number and close a connection with a FIN or an RST before the next one starts on the same ports.

- [Testing](Testing), [Home](Home), [Implementation Plan](Implementation-Plan), [Swarm Protocol](Swarm-Protocol), [Coding Standards](Coding-Standards): none.

## [2026-11-17] ingest | CON-32 Kernel release, selected backend, and XDP mode in the agent capabilities

CON-32 (issue #576, issue #74 in part) adds `Capabilities.kernel_release` (9), `Capabilities.selected_backend` (10), `PortInfo.xdp_driver_mode` (6), and the enum `XdpMode` to the agent protocol, which moves from 0.2.4 to 0.2.5, and mirrors them in the REST `Agent` as `kernel_release` and `ports[].xdp_driver_mode`, which moves OpenAPI from 0.12.0 to 0.13.0. It is an additive change that the vetting agent approved under D13 on 2026-11-16 (vetted by Fable 5.2). `contracts/changes/CON-32.md` holds the reasons, the compatibility, and a Consumers table with AGT-22 first, then the regeneration by the coordinator, then CTL-53. [Contracts](Contracts) has a section for it.

Decisions.

- `XdpMode` maps the bind modes of TRN-11: the generic hook is `GENERIC`, the driver hook with copy mode sockets is `NATIVE`, and the driver hook with zero copy sockets is `ZERO_COPY`. The enum documents the value as a driver table hint: no command, plan, or verdict depends on it.
- The REST `ports[].xdp_driver_mode` is a lowercase enum (`generic`, `native`, `zero_copy`) and is absent when the agent sent `XDP_MODE_UNSPECIFIED`. `Agent.backend` stays an enum of `kernel`, `af_xdp`, `dpdk`.
- The NUMA fields of issue #74 stay open.

Findings.

- The edits outside `contracts/` that this change needs are in the Consumers table of the change entry: the version constants `APIVersion` in `controller/internal/api/capabilities.go` and `ENGINE_API` in `engine/fps-agent/src/capabilities.rs` (with `engine/fps-agent/tests/detect.rs`), and the regenerated bindings. `capabilities_test.go` and `engine/fps-agent/tests/contract.rs` fail on a stale constant until then.
- `plan/work-packages.yaml` names no package CTL-53 yet. The coordinator adds it, with the REST mirror in `controller/internal/agents/rest.go`.

### Shared page notes

None.

## [2026-11-17] ingest | HST-03 ARP and ND for user space backends

HST-03 adds `MacAllocator`, `NeighborTable`, `Responder`, and `NeighborService` to `engine/fps-hosts/`. The allocator keeps the contract rule `mac_base + i` and refuses overlap, multicast, zero, and 48 bit overflow. The responder answers ARP requests and IPv6 neighbor solicitations for the hosts of a port, including ARP probes and duplicate address detection, and hands every other frame back. The service runs it on a `FrameIo` queue. [Hosts](../Hosts.md) describes the package.

Evidence: 20,000 hosts on one port pass the realism host identity check over the in memory frame pair, for IPv4, IPv6, and two pools with an allocated base. A capture with two responders for one address fails the check with the expected conflicts.

What the package found:
- `fps-hosts` now depends on `fps-backend-afxdp` for `FrameIo`, so `Cargo.lock` changes by one line.
- A pool whose first host address equals the router address makes the router's own request an announcement that gets no answer. A pool that shares a link with its router must name the router as `gateway`.
- The HST-02 test `kernel_port.rs` compared the DHCP lease lifetimes (`valid_lft`) of the runner interface in its before and after snapshots, so it failed whenever a second passed between them. The snapshot now ignores the lifetimes.
- The AF_XDP backend crate was not touched (bug #588 is fixed there by another worker).

### Shared page notes

None.

## [2026-11-17] ingest | CTL-51 Clock offsets of agents from heartbeats

CTL-51 (issue #595) gives the multi agent clock check of CTL-16 a production source. `agents.Manager` keeps `agent_time` minus the receive time of each heartbeat per open session and exposes it as `Agent.ClockOffset` and `Agent.HasClockOffset`. `multiagent.HeartbeatClocks` adapts it to `ClockSource`, and fails closed with `ErrNoClockOffset` for an offline, unknown, or silent agent. `fakeagent.Options` gains `ClockSkew` and `Clock`, both neutral by default.

Decisions.

- The adapter sits in `multiagent` because that package imports `agents`.
- The estimate includes the one way heartbeat delay. It is documented on `HeartbeatClocks` and in [Controller](Controller).
- The offset resets at session open, so a reconnection never reuses an old value.

Findings.

- CTL-52 must pass `HeartbeatClocks{Agents: mgr}` as `Config.Clocks`.
- The Go code could not be built locally. CI is the first build.

### Shared page notes

None.

## [2026-11-17] plan | Batch 38 vetted, and the CON-34 specification

The coordinator put three questions to the vetting agent under [D13](../../decisions/0013-autonomous-coordination.md). All three answers are vetted by Fable 5.2.

1. **CON-34.** Specified as an additive change.
   - The test configuration schema goes from v0.3 to v0.4. A client host pool gains an optional `dhcp4` object, with no ipv4, ipv6, or gateway alongside it.
   - The agent protocol goes from 0.2.5 to 0.2.6, with `message Dhcp4` as field 13 of `HostPoolSlice` and plan rule 5 for DHCP hosts.
   - The package adds an example and negative cases.
   - It also fixes the validator, which checks a gateway against both address families, so every dual stack pool with a gateway failed.
   - The catalog paths gain `tools/contracts/`, because the plan checker demands a prefix.
   - The coordinator lands the consumers in the same pull request, as for CON-32.
2. **TRN-14's rule.** Approved: generic only XDP never wins on its own. The text now states it as policy, since spike S3 measured only native copy and zero copy.
3. **Batch 38.** Approved, in this order:
   - CON-34 first, because its consumer commit touches the paths of AGT-22 and CTL-53.
   - Then AGT-22 after TRN-14, CTL-52 after CTL-51, and CTL-53 after AGT-22.
   - TRN-19 is blocked until the owner's relay can build Rust on fat-nuc.

### Shared page notes

None.

## [2026-11-17] ingest | TRN-18 A minimal own TCP stack on the bench harness

`engine/fps-tcp` gained `OwnStack`, a minimal TCP stack of our own behind the `TcpStack` seam of TRN-17, and `tcp_bench --stack own` runs the three workloads on it. The stack is two TCP hosts that exchange IPv4 frames over a pair of `FrameIo` queues of `fps-backend-afxdp` (the in memory pair by default, so no root, and AF_XDP queues through `OwnStack::with_links` in TRN-12). It does connection setup with SYN, SYN-ACK, and ACK and an RFC 6528 style initial sequence number, data transfer with sequence and acknowledgment numbers and a receive window with window updates, FIN and RST teardown with the full state set including TIME-WAIT and half close, and IPv4 and TCP checksums. Retransmission is minimal and documented as such: one timer per connection, a fixed timeout that doubles, go back N, a reset after 8 timeouts. There is no congestion control, no window scaling, no fast retransmit, and no out of order queue. The component page [Transport](Transport#the-own-tcp-stack) lists what it does and leaves out. The only new dependency is the path crate `fps-backend-afxdp`, and `cargo deny check` passes with no new license.

The sandbox results (2 vcpu, shared host, not the GitHub runner and not fat-nuc) are committed in `engine/fps-tcp/results/sandbox-2vcpu-trn18/`, with the kernel reference run again in the same session because the sandbox booted differently since TRN-17. Sessions per second at 32 concurrent sessions are 32,000 to 36,000 for the own stack and 14,000 to 49,000 for the kernel across six runs, so they are the same within noise. Throughput over four uploads is 14.8 Gbit/s for the own stack and 19.0 Gbit/s for the kernel in one run. The own stack reached 1,000,629 sockets in 64 shards in 0.76 s for the last step at 228 B of resident growth per socket, where the kernel run stopped at 19,815 sockets at the open files limit of 20,000. The idle poll is flat at 0.4 us for one shard from 1,000 to 16,000 sockets, and 23 to 38 us for a pass over 64 shards up to 1,000,629 sockets, because the timers sit in a heap with one entry per connection and nothing walks the sockets.

Finding, the own stack scales by state and not by descriptors. A connection is about 200 bytes with empty buffers, and a poll with idle sockets costs the same for ten sockets and for a million. The cost of that choice is the code that the stack leaves out, which a production stack must still write: a round trip estimate, fast retransmit, selective acknowledgment, congestion control, window scaling, an out of order queue, and the corner cases of the state machine. The tests exercise loss, corruption, and delay on a link that is built for the purpose, but the throughput and rate numbers come from a lossless link, so they show the cost of the state machine, the checksums, and the frame copies, and nothing about loss recovery.

Finding, the numbers of the two stacks do not measure the same memory. The kernel stack's `bytes_per_socket` leaves out the kernel memory of a socket, and the own stack's figure is the whole cost of a socket. TRN-10 should not read 228 B against 0.3 to 0.5 KB as a win of the own stack by a factor of two.

Finding, a user space stack holds its closed tuples. The client side of every finished session stays in TIME-WAIT for the hold (one second by default, `--own-time-wait-ms`), so `sockets_open` at the end of a rate run is the listener plus the sessions of the last second, where the kernel stack reports 1. The test of the rate workload for the own stack allows this. TRN-20 will meet the same behavior in smoltcp.

Finding, the rate workload is latency bound for a user space stack. One session costs several driver passes and task switches, so the own stack does 32,000 to 36,000 sessions per second at 32 and at 256 concurrent sessions, and its p50 grows from 0.85 ms to 6.3 to 7.1 ms. A multi core rate needs `--threads`, and TRN-12 will decide how the engine shards its sessions.

Finding, a bug that the tests caught. Entering TIME-WAIT dropped the receive buffer, which discarded data that an application had not read yet after a half close. The buffer now stays until the session reads it or is dropped, and the test `shutdown_sends_a_fin_after_the_data_and_the_peer_reads_to_the_end` covers it.

### Shared page notes

- [Testing](Testing): nothing new for the table, because `test-eng` and the `rust` job of `ci.yml` already run the tests of `engine/fps-tcp`, which now include `tests/own.rs` (the own stack over a lossy link and the three workloads). The tests need no root and take about 3 s in the debug profile.
- TRN-10 (decision record 0014, vetting agent): the measured inputs for the own stack are on [Transport](Transport#results-of-the-own-stack-next-to-the-kernel-reference) and in `engine/fps-tcp/results/sandbox-2vcpu-trn18/`. The fat-nuc run of the same host test belongs to the handoff `docs/handoff/TRN-18.md` ("Host test"), and the decision should compare only runs of one host. The decision record is not part of this package.
- [Module Development](Module-Development): none, because the package changes nothing about how a module is written. [Home](Home) and [Implementation Plan](Implementation-Plan): none.
- `Cargo.lock` gains the dependency `fps-backend-afxdp` on the entry `fps-tcp`, and `tokio` gets the feature `sync` in `engine/fps-tcp/Cargo.toml`. No new crate enters the lock file.

## [2026-11-17] ingest | TRN-14 Backend selection at boot

TRN-14 (issue #566) adds `select_backend` to `fps-backend-afxdp`: a function over its own input type, `SelectionInput`, that picks the kernel or the AF_XDP backend from detected facts, with a forced override and a typed error for a forced backend that cannot run. `HostCapabilities` lives in `fps-agent`, which depends on the backends, so the input is a type of the backend crate and AGT-22 builds it from the detection. [Transport](Transport#backend-selection) has the rules.

Decisions.

- The default stays the kernel backend. AF_XDP wins only with kernel support, a transport that carries TCP over AF_XDP, and a driver that runs XDP natively (copy mode or zero copy). Generic XDP is the slowest mode and never wins by itself, but an operator can force it.
- Each backend crate has a `TRANSPORT_AVAILABLE` constant. The kernel one is true. The AF_XDP one is false until TRN-12, because nothing carries TCP over AF_XDP before it. The result today is the kernel backend on every host, and a forced AF_XDP run fails with `Unavailable::NoTransport`.
- A forced backend never falls back to another one, so a benchmark never measures the wrong backend.
- `XdpSupport` (`None`, `Generic`, `Native`, `ZeroCopy`) mirrors the contract `XdpMode` that CON-32 added. The selection result carries the expected mode, and AGT-22 must still report the mode that the socket reads back at run time in `PortInfo.xdp_driver_mode`.

Findings.

- The selection puts an operator's `forced` value and a measured `driver` mode in one input. The contract says a reader of `XdpMode` must not select a backend from it, which holds: the agent that measured the mode is the one that selects, and the controller does not.
- virtio-net offers native XDP with copy mode sockets on current guest kernels and zero copy only on kernels that support it (TRN-19 measures it on KVM), so the test inputs for a virtio-net guest use `Native` for "without zero copy support" and `ZeroCopy` for "with".

### Shared page notes

AGT-22 (the agent wiring): build `SelectionInput` from `HostCapabilities` (`af_xdp.kernel_support` from the AF_XDP detection, `driver` from the port probe, the weakest port deciding), take the transport facts from `AfXdpFacts::default()` and `KernelFacts::default()`, map `BackendKind` to `Backend` for `Capabilities.selected_backend`, and fail the boot on `SelectError` when a backend is forced. TRN-12 must set `fps_backend_afxdp::TRANSPORT_AVAILABLE` to `true` in the same change that lets a TCP stack run over `FrameIo`, and then change the test `the_transport_constant_decides_whether_a_capable_host_selects_af_xdp` only if its meaning changed.

## [2026-11-17] ingest | bug-592 The run feed fills every gap and the reconnect test waits for it

We fixed bug #592, the intermittent failure of the UI test "reconnects with Last-Event-ID after a dropped stream and fills the gap". The UI never reconnected twice or duplicated an event. Three things left a tick out of the table under load. The mock stream sent only the newest tick at each timer fire, so a late timer skipped ticks, and it now sends every tick since the last one. The run view read the gap only after a reconnect, although a tick can pass between the history read and the first event of the first connection, and the first event of every connection now reads the gap. The test asserted the table before the gap read had answered, and it now waits for the ticks of that read and then asserts, unchanged, that no tick is missing. Two new tests with an injected clock fail on the old code. Under three busy loops the test failed 30 of 30 runs before and passed 100 of 100 after, and 100 of 100 plain. The evidence is `docs/handoff/bug-592.md` on the branch `bug/592`. The fix changes no contract and adds no dependency.

### Shared page notes

Module-Development "Watch out for": none, the change is not visible to module authors.

Testing: add "A test that draws a stream and a history read must wait for the read to answer before it asserts that no tick is missing, and a mock stream must send every tick even when its timer fires late (bug-592)."

## [2026-11-17] ingest | CON-34 DHCP configuration of a host pool

CON-34 (issue #598) moves the test configuration from v0.3 to v0.4 and the agent protocol from 0.2.5 to 0.2.6. The vetting agent (Fable 5.2, under D13) specified the change on 2026-11-17. `$defs.host_pool` gains the optional object `dhcp4` (no property yet), allowed only on a client pool without `ipv4`, `ipv6`, and `gateway`. `HostPoolSlice` gains `Dhcp4 dhcp4 = 13`, and plan rule 5 says that host i keeps the MAC address `mac_base` plus i and takes its address from its lease. The example `dhcp_clients.yaml`, negative cases, and the plan checker follow. [Contracts](Contracts#dhcp-for-a-host-pool) has the rules, and `contracts/changes/CON-34.md` lists the consumers, HST-04 first.

Decisions.

- `if` and `then` carry the rule that a DHCP pool is a client pool without static addresses, with `false` property schemas, so a validator error names the property that conflicts. The `anyOf` gains a branch, so a pool still needs an address source.
- The plan checker also rejects a `dhcp4` slice that is not a client slice, which the specification of the vetting agent did not name. It mirrors the schema rule, so a plan that no configuration could compile fails early.
- A gateway of a family for which the pool has no prefix is an error that names the family, where it was an "outside" error before.

Findings.

- The validator checked the `gateway` of a pool against both address families, so every dual stack pool with a gateway failed. It now checks the gateway against its own family, as `fps-hosts` matches it. The two new tests fail on the old validator.
- `engine/fps-agent/src/convert.rs` builds `pb::HostPoolSlice` without `..Default::default()`, so adding field 13 stops the whole crate from compiling until the agent consumer lands. `contracts/changes/CON-34.md` lists this and the other failing tests (store example tests, one UI message test, one UI row count, the embedded schema copy test).

### Shared page notes

- Implementation Plan and Work Packages: HST-04 can start once this package merges. The coordinator lands the consumer commit in the pull request (schema copy, `regen-agentpb`, compiler, agent mirrors, UI) as for CON-32.
- Module Development: no change, because no module field, scenario action, or template function changed.

## [2026-11-17] ingest | CTL-52 Multi agent runs through the run orchestrator

CTL-52 (issue #596) sends every run on two or more agents through `multiagent.Coordinator` with the clock source of CTL-51. `runs.Config` gains `Clocks`, `MaxClockOffset`, and `StartLead`, and the controller wiring sets `Clocks` to `multiagent.HeartbeatClocks{Agents: mgr}`. `Create` checks the clocks before it creates the run, and a refusal answers 409. The run starts through the coordinator, stops through `Run.Stop`, and takes its series and totals from the coordinator collector.

Decisions.

- A clock refusal maps to 409, next to the agent offline, reserved, and busy conflicts. No contract change is needed, because `startRun` answers problems through `default`.
- Runs on one agent, and an orchestrator without `Config.Clocks`, keep the old path exactly, as the vetting agent asked.
- The coordinator receives the plans that `Create` compiled, through a `CompilerFunc`, so the plan ids that the orchestrator watches stay valid.
- The orchestrator keeps its per agent snapshots for the calibration and for the crash accounting of failed agents, and the coordinator collector supplies the sums. Totals are not added to those of `internal/metrics`.
- The sum is exact in unsigned 64 bit integers and becomes a float once, because `Run.Totals` is a float map. Beyond 2^53 a total therefore rounds, as it did before this package.

Findings.

- `controller/internal/multiagent/doc.go` still says that `ClockSource` has no implementation. The coordinator should fix that sentence, because the package is outside the paths of CTL-52.
- The run enters `running` when the start commands were accepted, which is up to `StartLead` before the agents begin to send traffic, so `started_at` of a multi agent run precedes the start instant by that lead.
- The Go code could not be built locally. CI is the first build.

### Shared page notes

None.

## [2026-11-17] plan | Batch 37 merged, and the first merges of batch 38

The coordinator merged these pull requests after the batch 36 wrap-up in PR #587. Each passed all of CI, and Jev scored each diff below 0.5 on every rule and below 0.2 on the secret, self hosted runner, and protected host rules, except where noted:

- UI-07 in PR #584: the web UI end to end suite, with the `controller-browser` job against a real controller. Jev scored 0.47 on the secret rule for the fixed tokens of the test controller, and the vetting agent approved the merge.
- CON-32 in PR #590: kernel release, selected backend, and XDP driver mode in the agent capabilities, with its consumers in the same pull request.
- Bug #588 in PR #589: a transport worker takes one turn before it honors `stop`.
- TRN-17 in PR #586: the TCP stack bench harness with a kernel reference stack. The smoltcp adapter moved to TRN-20, because `cargo deny` rejects its `0BSD` license and D13 keeps `deny.toml` with the owner.
- HST-03 in PR #591: ARP and ND for user space backends.
- CTL-51 in PR #599: clock offsets of agents from their heartbeats.
- TRN-14 in PR #593: backend selection at boot. Generic only XDP never wins on its own, which is policy and not a measurement.
- TRN-18 in PR #601: a minimal own TCP stack on the bench harness. Jev scored 0.20 on the secret rule for the field `isn_secret`, a non cryptographic seed of the initial sequence numbers. Vetted by Fable 5.2: approved without change. Renaming it to `isn_seed` is optional and can come with TRN-12.
- CTL-52 in PR #602: runs on two or more agents check the clocks, start at one instant through the coordinator, and report exact totals. A clock refusal answers 409. The coordinator also corrected the doc comment of `internal/multiagent`, which still said that `ClockSource` had no implementation.
- Bug #592 in PR #604: the run feed reads the gap on the first event of every connection, the mock stream sends every tick, and the reconnect test waits for the gap read. The coordinator added the [Testing](../Testing.md) paragraph on streams and history reads.

Open points from these packages:

- A multi agent run turns `running` when the agents accept the start, up to `StartLead` before traffic starts, so its `started_at` precedes the start instant (CTL-52).
- `runs.Run.Totals` is still a map of floats, so a total above 2^53 rounds, as before (CTL-52).
- The TRN-18 host test on fat-nuc waits for the relay account to build Rust, which is an owner action.

CON-34 in PR #603 is open. The coordinator landed the schema copy, the UI types, and the regenerated `agentpb`, and a worker is landing the compiler, store, agent, and UI changes. AGT-22, CTL-53, and HST-04 follow it.

### Shared page notes

Applied by the coordinator in the same pull request:

- [Testing](../Testing.md): the paragraph "Since batch 36".
- [Module Development](../Module-Development.md), "Watch out for", "Native code": the entry "clippy follows the stable toolchain too".

## [2026-11-17] plan | CON-34 merged, and HST-04 is ready

CON-34 merged in PR #603 with its consumers: the store copy of the schema, the UI types, the regenerated `agentpb`, the compiler, store fixtures, the agent, and the UI. The vetting agent accepted it as an additive contract change under [D13](../../decisions/0013-autonomous-coordination.md). Jev scored 0.98 on the contract rule, as every contract change does, and 0.21 on the weakened test rule for `engine/fps-hosts/tests/contract_examples.rs`, which now skips a pool with `dhcp4` because such a pool has no prefix to map. Vetted by Fable 5.2: approve, since every static pool is still checked.

The vetting agent added one condition. Until HST-04 lands, the agent refuses a DHCP pool at Prepare, so the capture filter of a DHCP port, which keeps every session, cannot be reached. HST-04 should give the agent the leased addresses so that the filter can use them. The coordinator therefore:

- removed the owner action of HST-04, which waited for CON-34,
- added that condition to the acceptance of HST-04,
- and returned TRN-10 (#561) to the backlog, because the promotion sweep read a stale list of dependencies in its issue that lacked TRN-20.

The `contracts/README.md` table still names OpenAPI 0.12.0, while the controller reports 0.13.0 since CON-32. The next contract package corrects it.

### Shared page notes

None.

## [2026-11-17] ingest | AGT-22 The agent selects and reports its backend

AGT-22 (issue #575) wires `select_backend` of TRN-14 into `fps-agent` and fills the capability fields of CON-32. The new module `fps_agent::select` builds the `SelectionInput` from `HostCapabilities` (`af_xdp.kernel_support` from the AF_XDP detection, `driver` from the weakest port, the transport facts from `AfXdpFacts::default()` and `KernelFacts::default()`), and maps `BackendKind` and `XdpSupport` to the proto `Backend` and `XdpMode`. `fps-agent connect` selects after the kernel check and before the first dial, and the registration carries `kernel_release`, `selected_backend`, and `xdp_driver_mode`. [Agent](Agent#backend-selection) has the rules.

Decisions.

- The operator forces a backend with `--backend kernel|af_xdp` on `connect`. A forced backend that cannot run ends the boot with exit code 2 and the `SelectError` message, before the agent dials, and never falls back. `fps-agent run` takes no flag, because its plan names the backend.
- `xdp_driver_mode` follows the contract text of CON-32: unspecified unless the selected backend is AF_XDP. Then every port reports its own driver table mode (`ZeroCopy`, `Native`, `Generic` for a named driver outside the native table, unspecified for a port without a driver name), while the selection uses the weakest port. The mode that a bound socket reads back is for the queue that binds it (TRN-12).
- A kernel whose AF_XDP support is `Unknown` does not offer AF_XDP to the selection, as `backends` already did not.
- The selection reads only detected facts: no AF_XDP socket opens and no device is probed.
- `fps-agent` now depends on `fps-backend-afxdp` (the lock file gains that edge, no package).
- `fps-agent capabilities` prints `kernel_release`, `selected_backend`, and `selection_reason`.

Findings.

- `assemble` checks `plan.backend`, not the selection. Today AF_XDP is never selected (`TRANSPORT_AVAILABLE` is false), so the two agree. TRN-12 must make the assembly follow the selection in the change that sets the constant, or an agent would report `BACKEND_AF_XDP` and run kernel sockets.
- A bridge or any port without a driver name makes the weakest port `None`, so a host with one keeps AF_XDP out of the default choice. This is deliberate: a port that no table knows cannot be offered an AF_XDP queue. An operator can still force the backend.
- Tests that depend on `TRANSPORT_AVAILABLE` follow the constant (a branch on it), except those on a host without kernel AF_XDP support, which hold either way. The new fixture `testdata/virtio-guest-no-xdp` is a 6.8 guest without `CONFIG_XDP_SOCKETS`, so the boot failure test passes the kernel check.

### Shared page notes

- Testing: add `engine/fps-agent/tests/select.rs` to the agent test list: backend selection on fake system roots and the binary's boot failure for a forced, unsupported backend. No root, no network card, no AF_XDP socket.
- Implementation Plan: AGT-22 is complete; CTL-53 (#597) can read `selected_backend` and `xdp_driver_mode` from the registration of an agent of this version.
- Module Development: no change, because no module field, scenario action, or template function changed, and there is no "Watch out for" entry.
- TRN-12 (note for its handoff): set `fps_backend_afxdp::TRANSPORT_AVAILABLE` and make `fps_agent::assemble` start the selected backend, so the report and the run agree; then report the bound mode in `PortInfo.xdp_driver_mode`.
- Cargo.lock: the only shared file that changed, by the new path dependency of `fps-agent` on `fps-backend-afxdp`.

## [2026-11-17] ingest | HST-04 DHCP for user space backends

HST-04 (issue #574) adds a DHCPv4 client per host to `fps-hosts`, so the hosts of a pool whose slice has `dhcp4` (CON-34) obtain and renew their addresses on a user space backend. The new module `dhcp` has a message codec, Ethernet, IPv4, and UDP framing, the state machine of one client (discover, request, bound, renew at T1, rebind at T2, start over), `LeaseTable` (the leased addresses of a slice), and `DhcpHosts`, which runs the clients of a slice on one `FrameIo` queue. `HostPool::dhcp(name, count, mac_base)` is the constructor for a pool without a prefix, `NeighborTable::add_leased` teaches the ARP responder the leased addresses, and `PortSpec::new` refuses a DHCP pool with an error that names `dhcp4`. [Hosts](Hosts#dhcp-leases) describes the design, the choices where RFC 2131 leaves room, and the tests.

Acceptance, "hosts of a pool configured for DHCP obtain and renew addresses in the namespace harness". `tests/dhcp_harness.rs` brings up the QA-01 harness with a DHCP server in the router namespace and eight hosts on the client arm through AF_XDP. All eight lease `10.201.0.100` to `10.201.0.107`, renew by unicast at T1 of a 6 second lease with the same addresses, and release them. The router resolves each leased address to the MAC address of its host. The same test runs in the `rust` job of `ci.yml` through `sudo -n`, and fails instead of skipping when `CI` is `true`.

Decisions.

- A DHCP pool is a `HostPool` with a flag and no prefix, built by `HostPool::dhcp`, and not a second type. `MacAllocator::claim`, `NeighborTable`, and the agent code that holds a `HostPool` keep their signatures, and every static address call answers "no address" for it.
- The lease table is plain data that the thread of the queue owns and clones for its consumers, with a generation number that moves when the set of addresses changes. The `Responder` stays immutable, because the workers of all queues share one, so a loop builds a new table and responder from a snapshot when the generation moves.
- The client takes the first offer, sets the broadcast flag before it has an address, and renews by unicast to the MAC address of the last reply. Where the server cannot be reached that way, the broadcast rebinding at T2 recovers the lease. The client does not probe with ARP and never declines.
- Time and randomness are inputs. The state machine reads no clock, and the seed derives the transaction identifiers and the jitter, so a run repeats (Coding Standards, rule 5).
- No new dependency. The codec is written for this crate, and the dev dependency `socket2` gains the feature `all` for `bind_device` in the test server.

Findings.

- A frame that a kernel sender puts on a veth pair carries only the partial UDP checksum of the pseudo header (checksum offload), and an AF_XDP receiver sees that value. The first version of the parser checked the UDP checksum, dropped every reply of the test server, and the clients discovered forever. The parser now checks only the IPv4 header checksum.
- The unicast renewal makes the test server answer to the leased address, so the router resolves that address by ARP. The test therefore proves in the harness that the responder answers from the lease table, and the neighbor table of the router shows the MAC address of each host.
- `PortSpec::new` accepted a pool without a prefix and set up a port with no local route. It now refuses a DHCP pool, because the kernel backend has no DHCP client and needs the addresses at setup.

### Shared page notes

- Work Packages and Implementation Plan: no change beyond the catalog text of plan pull request #606, which removes the `owner_action` of HST-04.
- Testing: add the new test files and the variable to the Testing page. `engine/fps-hosts/tests/dhcp_port.rs` runs the DHCP clients over the in memory frame pair with no root. `engine/fps-hosts/tests/dhcp_harness.rs` runs them in the QA-01 harness, needs root or `sudo -n`, and honors `FPS_REQUIRE_DHCP=1` (and `CI=true`) to fail instead of skip. It runs in the `rust` job of `ci.yml` and needs no new workflow and no package.
- Testing, pitfalls: a user space receiver in the harness must not verify the UDP checksum of frames that the kernel sends over a veth pair, because the harness leaves transmit checksum offload on, and the field holds the partial checksum of the pseudo header.
- Module Development: no change, because no manifest field, scenario action, template function, or module rule changed.
- Agent follow-up (needs a dispatch, paths `engine/fps-agent/`, depends on HST-04 and on the user space transport that opens the port queues). The agent refuses `dhcp4` at Prepare today, and the capture filter of a DHCP port keeps every session. The exact changes follow.
  1. `src/assemble.rs`, `pool_of`. Replace the refusal with `HostPool::dhcp(&slice.name, slice.pool_count, opt(&slice.mac_base))`, mapped to `RunError::rule(format!("host pool {}: {e}", slice.name))`. The slice has no prefix and no gateway, so nothing else of `HostPool::parse` applies. `HostPool::is_dhcp()` tells the later code which pools lease.
  2. Prepare, for a port that carries a DHCP slice. A kernel backend fails Prepare with an error that names `dhcp4` (`PortSpec::new` already returns one, `port {port}: invalid specification: host pool {pool} leases its addresses (dhcp4)`, so the agent can pass it through). A user space backend claims one `MacBlock` per worker range with `MacAllocator::claim(&pool, range)`, makes one `DhcpHosts::new(&pool, &block, &DhcpConfig { seed: plan seed, vlans: the port VLAN ids, ..Default::default() }, now)` per worker queue, and runs the loop `NeighborService::poll` then `DhcpHosts::handle_frame` for each passed frame, then `DhcpHosts::send_due`, until every `leases().is_complete()` or a timeout (60 seconds is a safe start, because the clients of 20,000 hosts start over one second of random delay and send at most 256 new messages per call). On a timeout Prepare fails with an error that names `dhcp4`, the pool, and `leases().bound()` out of the count.
  3. `Pools::addresses(pool, range)`. For a DHCP pool read `LeaseTable::addr_of(i)` from the table of the slice instead of `ipv4_addr(i)`, which returns `None`. Keep one `LeaseTable::new(slice_range)` per pool and call `merge(&worker_table)` for each worker table, as the table of the slice is what `NeighborTable::add_leased(&pool, &macs_of_slice, &table)` and the filter need. `router_of(i)` is the gateway of host `i`.
  4. `src/portfilter.rs`, `port_nets`. A DHCP pool adds the leased addresses of the slice, and its port is no longer `leased` once the table is complete. The cheapest form is a new `Kind::Leased(LeaseTable)` (or `HashSet<Ipv4Addr>`) variant that keeps a session when `table.index_of(client_ip)` or `index_of(server_ip)` is `Some`, which costs one hash lookup per frame. `LeaseTable::host_prefixes()` (prefixes of length 32 in address order) and `subnets()` fit the existing `Net::V4(Ipv4Prefix)` list, but a scan over 20,000 prefixes per frame is too slow, so use `subnets()` there if the lookup form is not wanted.
  5. After Prepare. The lease table can change (a NAK, a lease that ends). Compare `leases().generation()` on each turn, rebuild the `NeighborTable` and `Responder` when it moved, and decide with the coordinator whether a lost address of a running host is a run error or whether the host drops out of selection. A renewal for the same address leaves the generation alone, so the common case costs nothing.
  6. `src/capabilities.rs`. No change. The version of the agent protocol is unchanged, because CON-34 already added `Dhcp4` to `HostPoolSlice`. The agent tests of CON-34 (`a_dhcp_pool_fails_with_an_error_that_names_dhcp4`, `a_plan_with_a_dhcp_pool_fails_before_any_pool_is_used`, and the `portfilter` test that expects a leased port to keep everything) change with the follow up.
  7. Server hosts stay static. Clients still compute the addresses of the servers from the prefix of the server pool.

## [2026-11-17] ingest | CTL-53 The controller reports kernel release, selected backend, and XDP mode

CTL-53 (issue #597) fills the REST fields of CON-32 in `controller/internal/agents/rest.go`. `Agent.backend` is the backend that the agent selected. An agent that sends `BACKEND_UNSPECIFIED` (agent protocol 0.2.4 or earlier, or no backend that can run) gets the first known entry of `backends`. `Agent.kernel_release` and `Agent.ports[].xdp_driver_mode` are absent when the agent sent an empty string or `XDP_MODE_UNSPECIFIED`. [Controller](Controller#agent-view-of-the-host-ctl-53) has the rules.

Decisions.

- The fallback keys on the value, not on the version, because a new agent still reports engine_api 0.2.6 and the controller cannot tell old from new.
- The XDP mode is a driver table hint. The controller copies it and never selects or refuses on it.
- A new agent that lists no backend and selects none has no `backend` property.

Findings.

- `wiring.Inventory` (`controller/internal/wiring`, outside this package) still takes the first known backend of `backends` for the orchestrator, so the compiler does not see the selected backend. This is only a problem once an agent can select a backend other than the first (TRN-12 sets `TRANSPORT_AVAILABLE`). A follow-up in the wiring paths should read the same selected backend.
- No UI or SDK change is needed: `ui/src/api/schema.d.ts` was regenerated by CON-32 and no page reads the new properties yet (UI-06 may show them).

### Shared page notes

- Implementation Plan: CTL-53 is complete once merged. Testing: add `controller/internal/agents/rest_report_test.go` (`TestRESTAgentCapabilitiesReport`) to the controller test list.
- Module Development: no change, and no "Watch out for" entry.

## [2026-11-17] plan | AGT-22 and HST-04 merged, AGT-23 added

The owner paused development for the night on 2026-11-16 and resumed it on 2026-11-17. The coordinator merged two pull requests of batch 38, each after all of CI passed and Jev scored every rule below 0.2:

- AGT-22 in PR #607: the agent builds the selection input of TRN-14 from its host capabilities, where the weakest port decides. It reports `kernel_release`, `selected_backend`, and `xdp_driver_mode`, and a forced backend that the host cannot run stops boot with exit 2. CTL-53 (#597) now runs.
- HST-04 in PR #608: a DHCPv4 client per host for user space backends, with a lease table that the agent can read. The harness test ran as root in CI.

The coordinator applied the notes of both packages to the [Testing](../Testing.md) page and added two items to the plan:

- AGT-23: the agent leases the addresses of a DHCP pool. It follows the steps that the HST-04 log entry lists, and meets the condition the vetting agent set on CON-34: a DHCP port is filtered by its leased addresses. It depends on HST-04 and on TRN-12, which opens the port queues.
- A deliverable of TRN-12, from AGT-22: the change that makes the AF_XDP transport available also makes `assemble` start the selected backend and report the bound XDP mode, so that the report and the run agree.

From this day the coordinator paces its work by usage, at the owner's request, so that no Claude Code instance runs out of usage in the middle of a task. Before it launches an agent it checks a usage ledger. After a usage limit it waits until the reset time and then resumes the stopped agents, whose work is saved. The ledger and its rules live in the coordinator session and not in the repository.

### Shared page notes

Applied by the coordinator in the same pull request: [Testing](../Testing.md), and the catalog entries AGT-23 and TRN-12.

## [2026-11-17] plan | CTL-53 merged, and Phase 3 waits for the owner

CTL-53 merged in PR #610, after all 22 checks of CI passed and Jev scored every rule below 0.1. The controller reports the selected backend of each agent, its kernel release, and the XDP mode of each port, and an older agent falls back to its first backend. The coordinator added the test file to [Testing](../Testing.md).

The CTL-53 worker found that `controller/internal/wiring` still builds the orchestrator inventory from the first backend of each agent. That matters only once an agent can select a backend other than its first, which needs TRN-12. The coordinator merged this finding with the AGT-22 finding into one child package of TRN-12, with the paths `engine/fps-agent/` and `controller/internal/wiring/`.

Batch 38 is complete. Every package of the plan that can start now waits for an owner action:

- the license `0BSD` of smoltcp and `managed` in `deny.toml`, for TRN-20, which leads to TRN-10, TRN-12, and AGT-23,
- a KVM host with 16 vCPUs, for TRN-19, QA-06, and QA-07,
- an SR-IOV or bare metal host, for TRN-13,
- and the strike module of the owner, MOD-27 and MOD-29.

To save usage, the coordinator launches no work until the owner decides.

### Shared page notes

Applied by the coordinator in the same pull request: [Testing](../Testing.md), and the catalog entry TRN-12.

## [2026-11-17] decision | The owner allows the license 0BSD for Rust dependencies

On 2026-11-17 the owner approved the license `0BSD` for Rust dependencies. D13 keeps every change to `deny.toml` with the owner. `0BSD` is a permissive license with no conditions and is compatible with GPL-3.0. The license policy for modules and Go dependencies in [Module Development](../Module-Development.md) and [Controller](../Controller.md) already lists it, and `deny.toml` now lists it too.

This unblocks TRN-20, the smoltcp adapter on the TCP stack bench harness. Its working adapter waits on the branch `wp/TRN-20`. TRN-20 leads to the stack decision TRN-10, and then to TRN-12 and AGT-23.

In the same message the owner named fat-nuc as the 16 vCPU host for Gate 3, and asked for the specification of the strike module as an open issue for the owner's developer. The log entries that follow record what the coordinator did with those.

### Shared page notes

None.

## [2026-11-17] plan | Owner decisions on Gate 3, TRN-13, and the strike module

The owner decided four open points on 2026-11-17:

- **0BSD.** Allowed. `deny.toml` lists it since PR #612, and TRN-20 (smoltcp) is running. Its fat-nuc results follow once the relay account on fat-nuc has a Rust toolchain, which is still an owner action.
- **The Gate 3 host.** The owner first named fat-nuc. fat-nuc has 8 vCPUs (4 cores, 8 threads), so a guest of 16 vCPUs would share cores, and its throughput would not measure what tier T1 means. Asked about this, the owner kept tier T1 at 16 vCPUs and will find a larger host later. QA-07 keeps its owner action, and TRN-19 waits for the same host.
- **TRN-13.** Parked. The DPDK spike needs an SR-IOV network card or a spare network card that DPDK supports, and AF_XDP stays the fast path.
- **The strike module.** The owner's developer implements the rest by hand from a specification in an open issue, and the coordinator reviews each pull request against it and merges it. The specification is #613. It covers four parts:
  - MOD-32, to finish PR #558;
  - the rest of MOD-27: the byte estimates, the Modules page, and the strike type in Module Development;
  - MOD-29a, three raw strikes over a session;
  - MOD-29b, a written account of floods and spoofed source pools.

  PR #492 holds an older copy of the module that #538 replaced, so it can close without a merge.

### Shared page notes

None.

## [2026-11-17] ingest | TRN-20 smoltcp on the TCP stack bench harness

`engine/fps-tcp` now has three stacks behind the `TcpStack` seam: the kernel loopback reference (TRN-17), the own minimal stack (TRN-18), and `SmolStack` (TRN-20), which adapts smoltcp 0.14 to `SessionIo`. `tcp_bench --stack smoltcp` runs the same three workloads and reports the same three measures, and the flags `--smol-mtu`, `--smol-checksums`, `--smol-buffer-kib`, `--smol-time-wait`, and `--smol-idle-poll-ms` change it. The adapter is the draft of the first TRN-17 worker, preserved on `wp/TRN-20`. TRN-20 merged `origin/main` into that branch with an additive merge commit (no force push), restored `src/smol.rs`, `src/link.rs`, `tests/smol.rs`, and the dependency, and added `TcpStack::notes` to the adapter. The owner allowed 0BSD on 2026-11-17, so `cargo deny check` accepts `smoltcp 0.14.0` and `managed 0.8.0`.

The results are in `engine/fps-tcp/results/sandbox-2vcpu-trn20/`, from the 2 vCPU agent sandbox with the three stacks run in one session. The fat-nuc run is not done: the relay account on fat-nuc has no Rust toolchain, and the host test with its argv is in `docs/handoff/TRN-20.md`.

Finding, the measures of smoltcp next to the own stack and the kernel. Sessions per second at 32 concurrent: smoltcp 59,000 to 66,000, kernel 42,000 to 45,000, own 35,000 to 36,000. Throughput of four uploads: smoltcp 28.1 Gbit/s, kernel 22.5, own 13.4. Sockets: smoltcp reached 1,000,584 in 64 shards at 1.59 KB per socket (with 512 B receive and transmit buffers), the own stack 228 B per socket, the kernel 0.44 to 0.49 KB until its descriptor limit at about 20,000 sockets.

Finding, the cost of smoltcp grows with the sockets of a set. One poll with idle sockets takes 24 ns per socket in one set of 16,016 sockets and 54 ns per socket over 1,000,584 sockets in 64 sets (54 ms for the pass). The probe session rate with sockets held falls from 4,800 per second at 1,016 sockets to 118 at 16,016 and 60 at 1,000,584, where the own stack stays at 33,000 to 68,000 because its timers sit in a heap. A million sockets on smoltcp need many small sets and a flow table of our own in front of them.

Finding, caveats of the smoltcp numbers. The rate uses TIME-WAIT skip, so a closed tuple is reused at once, and `--smol-time-wait keep` shows the other case. The buffers are fixed per socket and part of the 1.59 KB. Checksums are computed in software.

### Shared page notes

- [Testing](Testing): none beyond the sentence of TRN-17, because `test-eng` and the `rust` job run the tests of `fps-tcp`, which now include `tests/smol.rs` and the smoltcp tests of `cli.rs`.
- Plan (coordinator): the entry TRN-20 of `plan/work-packages.yaml` still has the `owner_action` about 0BSD, which the coordinator removes in a plan pull request. The summary there mentions PR #586 and the draft numbers, which the results of this package replace.
- TRN-10 (decision record 0014): the stack decision needs, from these results, the three measures per stack from one session, the finding that smoltcp costs grow with the sockets of a set while the own stack does not, the memory per socket with and without buffers, and the fat-nuc run once the relay account has a Rust toolchain. The owner action for that is a stable Rust toolchain on the relay account of fat-nuc.
- [Module Development](Module-Development): none, because the package changes nothing about how a module is written. [Home](Home) and [Implementation Plan](Implementation-Plan): none.
- `Cargo.lock` gains `smoltcp 0.14.0`, `managed 0.8.0`, `heapless 0.9.3`, `hash32 0.3.1`, `bitflags 1.3.2`, and the `defmt` family, which only the smoltcp adapter needs.

## [2026-11-17] ingest | TRN-10 User space TCP stack decision

TRN-10 proposes decision record 0014 (`docs/decisions/0014-user-space-tcp-stack.md`, status Proposed) for the TCP stack of the AF_XDP backend. It compares smoltcp, the own stack of TRN-18, and F-Stack (paper only, because the owner parked TRN-13), with a license review of all three. It changes neither D1 nor a tier target, and the two places where the evidence touches them are open questions for the owner.

The measurements come from a new run in `engine/fps-tcp/results/sandbox-2vcpu-trn10/`, where the kernel, the own stack, and smoltcp ran in one session on one 2 vCPU sandbox with the existing `tcp_bench` and no engine change. It repeats the million socket step of the own stack, which TRN-20 had taken from the TRN-18 run. One row is not measured: the kernel at a million sockets, because the sandbox allows 20,000 open files and the hard limit cannot be raised, so the kernel stops at 19,815 sockets as in TRN-17 and TRN-18.

Finding, the three stacks in one session. Sessions per second at 32 concurrent: smoltcp 55,651 to 58,148, own 34,573 to 35,518, kernel 14,404 to 44,203. Throughput of four uploads: smoltcp 27.0 Gbit/s, kernel 19.8, own 16.7. At 1,000,000 sockets in 64 shards: own 229 B per socket, a 0.72 s setup, a 36 us idle poll, and 55,819 probe sessions per second; smoltcp 1,591 B per socket, a 13.1 s setup, a 54 ms idle poll, and 55 probe sessions per second.

Finding, the recommendation. The own stack is the base of TRN-12, extended with a round trip estimator, fast retransmit, an out of order queue, window scaling, selective acknowledgment, and congestion control, with smoltcp kept as the reference and the test oracle. smoltcp behind a flow table and a timer wheel of our own is the fallback, started by a spike if the recovery work misses its acceptance. F-Stack stays a tier T2 candidate for TRN-13.

Finding, what is unmeasured. Neither user space stack ran with loss, delay, or reordering, and smoltcp's congestion control features (`socket-tcp-reno`, `socket-tcp-cubic`) are off in the harness. The first follow-up package is a loss model for the harness. The F-Stack license (expected BSD-2-Clause) and its maintenance state were not confirmed in this session, because the fetch of its repository files was not permitted, and TRN-13 must confirm them.

The fat-nuc numbers are pending, because the relay account has no Rust toolchain. Record 0014 lists when to revisit the decision once they arrive.

### Shared page notes

- Plan (coordinator): TRN-12 can be split into the children that record 0014 lists under Consequences once the vetting agent accepts the record. The accepted record should change the status line from Proposed to "Accepted (vetting agent under D13, <date>)", and the index line in `docs/decisions/README.md` the same way. The `owner_action` of TRN-10 is done by that acceptance.
- Plan (coordinator): the open question about tier T2 and F-Stack is for the owner. If the owner agrees that the own stack may serve T2 through a DPDK frame source, TRN-13 would change, so it stays parked.
- [Transport](Transport): the section "Decision record 0014 and the one session run" is added in this package.
- [Testing](Testing), [Module Development](Module-Development), [Home](Home), [Implementation Plan](Implementation-Plan): none.

## [2026-11-18] plan | TRN-12 split after decision record 0014

Decision record [0014](../../decisions/0014-user-space-tcp-stack.md) chose the own stack of TRN-18 for the AF_XDP backend. The vetting agent accepted it under [D13](../../decisions/0013-autonomous-coordination.md) on 2026-11-17, after three edits. It also asked for six adjustments to the split of TRN-12 that the record proposed, and the coordinator applied them:

- A new first child, TRN-21, moves the own stack into `engine/fps-tcp-own/`, a crate without smoltcp. An agent that uses the own stack then does not link smoltcp, and the stack and the harness get separate paths.
- TRN-23 (loss recovery), TRN-24 (TCP options), and TRN-25 (congestion control) edit one state machine, so they run in sequence. Each has a numeric acceptance against the kernel stack over the same lossy link of TRN-22.
- TRN-27 runs the own stack on AF_XDP queues early, as the first real evidence for tier T1.
- TRN-31, which sets `TRANSPORT_AVAILABLE`, goes last and depends on TRN-23 to TRN-27. The flip makes AF_XDP automatic on every host with native XDP, and a stack without congestion control must not become the default. Because a package stays inside one workstream, the agent and controller changes became AGT-24 and CTL-54, which land first behind the flag.
- TRN-29 adds UDP over `FrameIo` and TRN-30 adds IPv6, because the own stack is IPv4 TCP only and no Phase 3 package covered either. Dropping them from v1 is a scope decision for the owner.
- TRN-22 reports a missing `sch_netem` on the hosted runner instead of installing packages, and TRN-25 records the smoltcp version and source file of any ported code.

Two further changes:

- SPK-05 runs the fallback spike of 0014 early.
- TRN-12 becomes the closing end to end package: http1 passes realism CI on the AF_XDP backend.

The TRN workstream gains the paths `engine/fps-tcp-own/` and `engine/fps-udp-own/`.

The owner keeps two questions from 0014. The first is whether tier T2 still needs F-Stack. The second is whether the T1 target of 2,000,000 sessions per agent holds: that is 4,000,000 sockets and about 0.9 GB of connection state with both ends on one agent.

The vetting agent reviewed the first draft of the split and asked for nine changes, which this pull request applies:

- TRN-31 flips last, after TRN-12 and TRN-28 to TRN-30. QA-06, QA-07, and AGT-23 depend on TRN-31.
- Before the flip, every job that tests the kernel backend passes `--backend kernel`, because veth and virtio_net count as native XDP.
- TRN-27 becomes the user space datapath in a new crate, `engine/fps-datapath`. It holds the loop per queue that splits ARP, ND, DHCP, TCP, and UDP. It cannot live in `fps-backend-afxdp`, because `fps-hosts` and the stacks depend on that crate for `FrameIo`. TRN-27 also lets a forced `--backend af_xdp` run work before the flip.
- A new child, TRN-32, adds host pools, a 4-tuple table, Ethernet and VLAN framing, and neighbors to the own stack.
- TRN-22 adds a rate limit with a bounded queue.
- TRN-23 includes NewReno, and TRN-25 keeps CUBIC.
- TRN-26 depends on TRN-27.
- TRN-23 to TRN-25 may also edit `engine/fps-tcp/`.

A second review asked for five more changes, and the vetting agent approved the split with them applied (vetted by Fable 5.2):

- TRN-12 depends on AGT-24 and CTL-54, and may edit `engine/fps-datapath/`.
- AGT-24, not TRN-27, makes a forced AF_XDP run work before the flip. The tests that pin today's refusal are in `engine/fps-agent/`. AGT-24 tests the bound mode on a veth pair in the namespace harness.
- TRN-29 depends on TRN-27, and TRN-29 and TRN-30 may edit `engine/fps-datapath/` to wire UDP and IPv6 into the loop per queue.
- TRN-32 may edit `engine/fps-tcp/` and runs before TRN-22.

### Shared page notes

None.

## [2026-11-18] ingest | CTL-54 The orchestrator inventory uses the selected backend

CTL-54 (issue #634) changes `wiring.Inventory.AvailableAgents` in `controller/internal/wiring/adapters.go`. The backend that the orchestrator compiles for an agent is now the backend that the agent selected (`selected_backend`). An agent that sends `BACKEND_UNSPECIFIED` gets the first known entry of `backends`, as before. Both are the kernel backend for every current agent, so nothing changes today. [Controller](Controller) has the table row.

Decisions.

- The inventory calls the exported `agents.ToAPI(ag).Backend` instead of a second copy of the rule, so the REST view and the compiler cannot drift apart. `agents.ToAPI` is read only here, and no change in `controller/internal/agents` was needed.
- `AgentCapabilities` keeps listing every backend of the latest registration, because it answers what an agent can run, not what it runs.

Findings.

- The fallback and the selection are covered by `TestInventoryUsesSelectedBackend`: a selected AF_XDP agent whose first backend is kernel, an old agent that falls back to its first known backend, an old agent whose first entry is `BACKEND_UNSPECIFIED`, a selected kernel agent, an agent with no backends, and an agent without capabilities.

### Shared page notes

- Implementation Plan: CTL-54 is complete once merged, which unblocks the CTL-54 dependency of TRN-31 and TRN-12 follow-ups.
- Testing: add `controller/internal/wiring/wiring_test.go` (`TestInventoryUsesSelectedBackend`) to the controller test list.
- Module Development: no change, and no "Watch out for" entry.

## [2026-11-18] ingest | TRN-21 the own TCP stack in a crate of its own

TRN-21 moved the own stack of TRN-18 out of `fps-tcp` into the new crate `engine/fps-tcp-own` (decision record 0014, item 2).

- `fps-tcp-own` holds `host.rs`, `wire.rs`, the stack and its sessions (`lib.rs`), the clocks (`clock.rs`), and the component tests of the stack (`tests/own.rs`). `cargo tree -p fps-tcp-own` lists no smoltcp. The dependencies are `fps-backend-afxdp`, `fps-io`, `thiserror`, and `tokio`.
- `OwnStack` now has the methods `listen`, `connect`, `accept`, `drive`, and `stats` of its own (with the type `OwnStats`), next to `pump`, `counters`, and `with_links`. TRN-27 and TRN-32 can use the stack without the harness.
- `fps-tcp` keeps the harness, the `TcpStack` adapter of the own stack (`src/own.rs`), and the kernel and smoltcp adapters, and depends on `fps-tcp-own`. The paths `fps_tcp::own::{host, wire}`, `fps_tcp::clock`, and the types `OwnStack`, `OwnConfig`, `OwnCounters`, and `OwnSession` stay.
- The stack code did not change. The workload test of the own stack stays in `fps-tcp/tests/own_workloads.rs`.
- The tcp_bench run of the own stack after the move is in `engine/fps-tcp/results/sandbox-2vcpu-trn21/`, next to the earlier results.

The wiki page `Transport.md` names the new crate.

### Shared page notes

- Root `Cargo.toml`: no edit was needed. The workspace members glob `engine/*` already covers `engine/fps-tcp-own`. `Cargo.lock` changed (the new package, and `fps-tcp` depends on it instead of `fps-backend-afxdp`), so the pull request carries that file.
- Testing page: `cargo test -p fps-tcp-own` runs the component tests of the own stack, and `cargo test -p fps-tcp` the harness tests.
- CODEOWNERS and the Makefile name no path of `engine/fps-tcp`, so neither needs an entry for the new crate. If the coordinator keeps a list of the TRN crates anywhere, `fps-tcp-own` belongs on it.

## [2026-11-18] ingest | TRN-32 host pools and Ethernet in the own stack

TRN-32 gave the own stack of `fps-tcp-own` the pieces that a test configuration with host pools needs.

- The connection table is keyed by the 4-tuple (`host::Tuple`). The hasher of the table now mixes every field. A connection stores both addresses.
- `net.rs` holds Ethernet and 802.1Q encode and decode and the `Station`, the link layer of one side. Host `i` of a pool has the MAC address `mac_base + i` (plan rule 5). The station reads neighbors from the `NeighborTable` of `fps-hosts` (read only) and answers ARP with its `Responder`. A frame with another VLAN, a tag on an untagged port, or a stacked tag is counted in `link_dropped`, and a frame with no MAC address for its source or destination in `unresolved`.
- `pools.rs` builds the two stations from `Pools`, claiming the MAC addresses of both sides from one ledger. `OwnStack::with_pools`, `with_links_and_pools`, and `connect_hosts` are new. `OwnConfig::mtu` is now the IP MTU, and the link carries 14 (18 tagged) bytes more.
- `fps-tcp`: the adapter re-exports `net`, `Pools`, and `PoolError`. `tcp_bench` has `--own-pool`, `--own-server-hosts`, and `--own-vlan`.
- Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn32/`. The 1,000,000 socket row holds 1,001,129 sockets at 253 B (228 B before, explained in host.txt) and 46,500 to 48,600 probe sessions per second with a pool of 20,000, equal to the unchanged base binary in the same session (47,200 to 49,100). The acceptance of 50,000 per second is not reached in this slower sandbox session and needs a rerun on a quiet host.

Tests: unit tests of the table, Ethernet and VLAN, and neighbor lookup (`host.rs`, `net_tests.rs`), and component tests of a tagged pool link in `tests/own.rs`.

### Shared page notes

- Testing page: `cargo test -p fps-tcp-own` also runs the unit tests of `net.rs` and the pool tests of `tests/own.rs`.
- `Cargo.lock` changed: `fps-tcp-own` depends on `fps-hosts`. No root `Cargo.toml` edit was needed.
- Rerun `tcp_bench --stack own --profile full --workload scale --shards 64 --own-pool 20000` on fat-nuc or the hosted runner to read the 50,000 per second acceptance.

## [2026-11-18] ingest | TRN-22 a lossy link and loss workloads for the TCP harness

TRN-22 gave the harness a link with random loss, delay, reordering, and a rate limit with a bounded queue, a netem counterpart for the kernel stack, and a loss workload in `tcp_bench`.

- `impair.rs`: the model of one direction (bottleneck with tail drop, random loss, delay with a share of frames that skip it), seeded and repeatable, with the retransmission counter at the link and the `tc` commands (`tbf` root, `netem` child) for the kernel.
- The own stack lives in `fps-tcp-own`, which this package may not edit, so `lossy.rs` wraps its frame queues (`LossyOwn` over `FrameIo`), with a ticker that pumps the stack when a held frame falls due. smoltcp takes the model in its pair driver (`SmolConfig::impair`). `QueueDevice` gained `take_tx` and `push_rx`, and `StackStats` gained `retransmits`, `link_lost`, and `link_queue_dropped`.
- `netns.rs`: the kernel stack in a client, a router, and a server namespace, with the qdiscs on the router so the kernel sees drops in the middle of a network and not in its own qdisc (where `RetransSegs` counted 7,900 to 14,200 refused retransmissions per MiB). The server and the client are this binary again (`--netns-peer`, started with `ip netns exec`), so no `setns` and no unsafe code.
- `tcp_bench --workload loss` reports goodput, retransmissions, completion, and the time to complete per transfer, for loss levels (default 0, 0.1, 1 percent) with a delay of 20 ms per direction. The kernel run goes through `sudo -n` and exits with 3 (1 with `CI=true` or `FPS_REQUIRE_NETEM=1`) when it cannot run or the kernel has no `sch_netem`.
- Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn22/`, with `host.txt`. The own stack completes 3 of 3 at 0 and 0.1 percent (12.2 and 8.0 Mbit/s) and 2 of 3 at 1 percent (one timeout at 60 s); smoltcp completes 3 of 3 at all three levels. The kernel rows at loss and delay were not measured, because the sandbox kernel has no `sch_netem`. The rate limit rows (8 Mbit/s, 64 KiB queue) ran on all three stacks.

Tests: model unit tests (loss rate and repeatability, reordering, rate and queue, retransmission counting with wrap, Ethernet framing, `tc` argument lists), report and command line tests, `tests/lossy.rs` (both stacks over delay, loss, rate, queue overflow, and a transfer that cannot finish), and `tests/netns.rs` (root, skips without root, sudo, or a qdisc).

### Shared page notes

- Testing page: `cargo test -p fps-tcp --test netns` runs the kernel namespace scenarios. It has no default harness, runs itself again through `sudo -n` as a normal user, skips with a message without root, sudo, `ip`, or a qdisc, and fails instead of skipping when `CI=true` (root, sudo, `ip`) or `FPS_REQUIRE_NETEM=1` (also a missing `sch_netem` or `sch_tbf`). A missing qdisc is a property of the runner image, so `CI=true` alone does not fail on it.
- `sch_netem` is missing on the agent sandbox kernel (`CONFIG_NET_SCH_NETEM` is not set; `tbf` is built in). I could not check the GitHub hosted runner. If `tc qdisc add ... netem` fails there, the hosted runner needs the extra kernel modules package of its kernel, installed through `tools/ci/apt-install.sh` (a coordinator file; this package installs nothing), and `sudo modprobe sch_netem`. Until then the delay and loss scenarios of `tests/netns.rs` skip, and the kernel rows of the acceptance are not measurable on it.
- Workflow `tcp-bench.yml` (coordinator file): to measure the acceptance rows on a hosted runner, add a job that runs, as one session, `tcp_bench --stack kernel --workload loss`, `--stack own --workload loss`, and `--stack smoltcp --workload loss` with `--out`, after the module step above. The command runs itself through `sudo -n`. Set `FPS_REQUIRE_NETEM=1` in that job.
- `Cargo.lock` changed: `fps-tcp` depends on `fps-backend-afxdp` (already in the workspace) for `FrameIo`. No root `Cargo.toml` edit was needed.
- Transport page: this package added the section "The impaired link and the loss workload (TRN-22)" to `docs/wiki/Transport.md`, the component page of the workstream.
- Module development: nothing changes for module authors.

## [2026-11-18] ingest | TRN-23 loss recovery and NewReno in the own stack

TRN-23 gave the own stack an RTT estimator with the RFC 6298 timeout, fast retransmit, an out of order receive queue, and NewReno, without a per socket cost for idle connections.

- `fps-tcp-own/src/recovery.rs` holds the pure parts with unit tests: `RttEstimator` (SRTT, RTTVAR, RTO between a minimum of 200 ms and 2 s, backoff), `is_dupack`, `NewReno` (slow start by acknowledged bytes, congestion avoidance, fast retransmit on the third duplicate with the `recover` guard of RFC 6582, inflation, partial and full acknowledgments, Limited Transmit, timeout), `OooQueue` (non overlapping runs inside the window, merge, drain, a held FIN), and `Recovery`, the state of one connection (Karn's probe, `snd_max`, the retransmit flag).
- `host.rs` uses them. A connection holds `Option<Box<Recovery>>`, made when data is sent or held behind a hole and dropped when nothing is in flight, nothing waits to be sent, and nothing is held (8 bytes idle). The sender keeps `snd_nxt` going back after a timeout (go back N) with `snd_max` in the box, so a cumulative acknowledgment that jumps over the data the receiver held out of order is accepted. The receiver sends an ACK at once for every out of order segment. The receiver sends a window update when a read opened the window by a segment or half the buffer since the last advertised window (`adv_wnd`, 2 bytes), which the congestion window made necessary: the old rule fired only on a nearly closed window and halved the 0 percent goodput.
- `OwnConfig` has `min_rto_us` (200 ms) and `initial_cwnd_segments` (10). `HostCounters` has `timeouts`, `fast_retransmits`, and `ooo_segments`; `retransmits` counts every segment sent again.
- Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn23/` with `host.txt`. The own stack at 20 ms per direction: 12.0 Mbit/s at 0 percent, 7.5 at 0.1 percent (3 of 3), and 3.12 at 1 percent (3 of 3; it was 12.2, 8.0, and 1.8 with one transfer unfinished). At 8 Mbit/s with a 64 KiB queue: 7.69 Mbit/s with 1 retransmission per transfer (was 1.32 with 706). The 1,000,000 socket row: 261 and 262 B per socket against 253 and 255 for main in the same session (+8 B, the `None` of the box), and a probe rate within 4 percent of main (47.8k and 48.8k per second against 49.9k and 48.9k). The kernel row at loss and delay is not measured in the sandbox (no `sch_netem`), so the 50 percent acceptance is checked by the coordinator on the hosted runner against the kernel's 4.2 Mbit/s (threshold 2.1).

Tests: 30 unit tests of the mechanisms in `recovery.rs` (RTO computation, Karn, the duplicate rule, NewReno transitions, the queue including the sequence wrap), 14 host level tests in `host/recovery_tests.rs` (two hosts driven by hand with a set clock: fast retransmit without the timer, window halving, a partial acknowledgment, a lost tail and the timeout, Karn with exact timeouts, a FIN behind a hole, state only in flight, the window bound of the queue, the size of a connection), and two in `tests/lossy.rs` (1 percent loss with 20 ms, reordering).

### Shared page notes

- Decision record 0014 (owner or vetting agent only, not edited here): follow-up item 2 (RFC 6298 timers, fast retransmit, an out of order queue) and the New Reno part of item 4 are done; the own stack now passes the loss workload at 1 percent. Selective acknowledgment, window scaling, and timestamps (TRN-24) and CUBIC (TRN-25) remain, and 64 KiB of window still caps the 0.1 percent row near 7.5 Mbit/s.
- Testing page: `cargo test -p fps-tcp-own` now has the recovery tests (about 70 unit tests); `cargo test -p fps-tcp --test lossy` has the 1 percent transfer and the reordering transfer, which run in real time and take 4 to 5 s each.
- Workflow `tcp-bench.yml` (coordinator file): the acceptance reads `tcp_bench --stack kernel --workload loss` and `--stack own --workload loss` in one session on the hosted runner (job=loss) on branch `wp/TRN-23`. The own row is expected near 3 Mbit/s at 1 percent against 2.1 needed.
- Transport page: this package added "Loss recovery in the own stack (TRN-23)" and updated the own stack table, the leaves out sentence, and the limits row. The component page for `fps-tcp-own` is the same page.
- Module development: nothing changes for module authors.

## [2026-11-18] ingest | TRN-24 TCP options for long fat paths in the own stack

TRN-24 gave the own stack window scaling and timestamps (RFC 7323, with PAWS), selective acknowledgment (RFC 2018 receiver blocks, RFC 6675 sender recovery beside NewReno), and a delayed acknowledgment, each negotiated in the handshake with a clean fallback and none with a cost for an idle socket.

- `wire.rs` has the option codec in the kernel's order; `sack.rs` has the scoreboard (SACKed and resent ranges, `IsLost`, `pipe`, `NextSeg`); `recovery.rs` has the receiver blocks and the SACK entry into NewReno; `host.rs` does the negotiation, scaled windows, the timestamp RTT sample, PAWS, the delayed ACK on the one timer of the connection, and a restart of the timeout when the oldest segment is sent again.
- `Conn` stays at 176 bytes (6 bytes of option state paid for by a `u32` timeout and one flag moved into the option bits). The scoreboard lives in the `Recovery` box. At 1,001,129 sockets: 262 and 263 bytes per socket with the options, 262 and 262 on main, alternating runs in one session.
- `tcp_bench` has `--loss-profile fat` (0.1 percent loss, 50 ms of delay in each direction so the round trip is 100 ms, 50 Mbit/s, queue 1 MiB, 8 MiB per transfer, timeout 180 s) and `--own-wscale`, `--own-timestamps`, `--own-sack`, `--own-delayed-ack` (on or off). The default loss run is unchanged.
- Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn24/` with `host.txt`. Fat path, mean of 6: own 13.40 Mbit/s, own on main 3.51, smoltcp 4.92 (capped at 64 KiB), own with only window scaling 14.07. The kernel row cannot run in the sandbox (no `sch_netem`), so the 80 percent acceptance is not verified here. Default loss run, own: 52.8, 13.8 and 3.2 Mbit/s at 0, 0.1 and 1 percent.

Tests: wire (option layout, caps, malformed), `sack.rs` (11 scoreboard tests), recovery (8 SACK tests), about 30 host level tests in `host/recovery_tests.rs` (negotiation and fallback, window scaling, timestamps, PAWS, SACK repair, delayed ACK timing, the timeout restart), 2 `cli.rs` tests, and a scaled window transfer in `tests/lossy.rs`.

### Shared page notes

- Decision record 0014 (owner or vetting agent only, not edited here): follow-up item 3 (window scaling, timestamps, SACK, delayed ACK) is done in the own stack.
- Testing page: `cargo test -p fps-tcp-own` now has about 126 unit tests; `cargo test -p fps-tcp --test lossy` has one more transfer (scaled window).
- Workflow `tcp-bench.yml` (coordinator file): the loss job runs without arguments. For the acceptance row run `tcp_bench --stack kernel --workload loss --loss-profile fat`, and the same for `own` and `smoltcp`, with `--loss-transfers 6` for steadier means. Equivalent explicit args: `--workload loss --loss-levels 0.1 --link-delay-ms 50 --link-rate-mbit 50 --link-queue-kib 1024 --loss-kib 8192 --loss-timeout-secs 180`. The kernel needs root and netem as in the existing job. The 50 ms is per direction. Add an args pass through or a step with these args.
- Transport page: this package added "Options for long fat paths in the own stack (TRN-24)" and updated the own stack table, the leaves out sentence, and the limits row. The component page for `fps-tcp-own` is the same page.
- Follow-up of the coordinator (kernel 24.09 against own 13.17 on the hosted runner): `tcp_bench --kernel-cc NAME` sets `TCP_CONGESTION` on the kernel row's sockets (client and server peers in the namespaces). For the like for like row run `--stack kernel --workload loss --loss-profile fat --loss-transfers 6 --kernel-cc reno` beside the default kernel row. The own stack's remaining gap is CUBIC (TRN-25), not an option.
- Module development: nothing changes for module authors.

## [2026-11-18] plan | TRN-24 merged, and its acceptance compares like with like

TRN-24 merged in PR #646. It added window scaling, timestamps with PAWS, selective acknowledgment, and delayed acknowledgment to the own stack. The coordinator read its acceptance row on a hosted runner with the tcp-bench workflow, on the fat path: 50 Mbit/s, 50 ms per direction, and 0.1 percent loss, with 6 transfers of 8 MiB. Every transfer completed.

| Kernel congestion control | Kernel | Own stack | Ratio |
|---|---|---|---|
| Default (CUBIC) | 24.09 Mbit/s | 13.17 Mbit/s | 55 percent |
| Reno (`--kernel-cc reno`) | 11.39 Mbit/s | 13.38 Mbit/s | 117 percent |

smoltcp reached 4.92 Mbit/s in both runs, limited by its 64 KiB window.

The acceptance as first written did not name the congestion control of the kernel, so it mixed the options of TRN-24 with the CUBIC of TRN-25. Against the default kernel the own stack missed 80 percent. The TRN-24 worker found no timeouts and 4 to 5 SACK recoveries per transfer, which puts the own stack at the Reno loss bound. Against kernel Reno it reaches 117 percent.

The vetting agent accepted TRN-24 like for like (vetted by Fable 5.2) under four conditions:

- The TRN-24 acceptance names `--kernel-cc reno`.
- This log states the 55 percent miss against the default kernel.
- TRN-25 gains a single flow on the same fat path at 80 percent or more of the default kernel. TRN-31 depends on TRN-25, so the bar is deferred, not dropped.
- `--kernel-cc` sets `TCP_CONGESTION` on each socket and never host wide. The coordinator confirmed this: `fps_tcp::kernel` uses `set_tcp_congestion` on the socket, and the only `sysctl` in the namespace setup turns on forwarding inside the router namespace.

The scale row did not regress. The branch reached 68,152 to 68,458 probe sessions per second, against 63,018 to 63,125 for main on the same runner, at 256 B per socket for both.

### Shared page notes

None.

## [2026-11-18] ingest | TRN-25 CUBIC in the own stack

TRN-25 gave the own stack CUBIC (RFC 9438) beside the NewReno of TRN-23, as the default of `OwnConfig::congestion_control` (`tcp_bench --own-cc newreno|cubic`). The loss recovery (duplicate acknowledgments, `recover`, the SACK scoreboard, partial acknowledgments, the timeout) is shared; only the reduction at an event and the growth in congestion avoidance differ.

- `cubic.rs` is a port of parts of smoltcp 0.14.0 (0BSD), `src/socket/tcp/congestion/cubic.rs` (constants, `cube_root`, window function, reno friendly estimate, 1.5 clamp, idle absorption, event rules); its header comment lists every ported part and the differences. `recovery.rs` calls it from `NewReno`, `host.rs` passes time, smoothed RTT and flight per acknowledgment.
- The state (72 bytes) lives in the in-flight `Recovery` box. Scale row of the full profile: 263 bytes per socket at 1,001,129 sockets (262 and 263 in TRN-24). `Conn` is unchanged.
- CUBIC is the default because the Linux kernel, the reference of every row, runs it. No HyStart and no PRR: slow start leaves on a loss, and a recovery sets the window to the threshold at once.
- `tcp_bench` has `--own-cc`, `--own-sndbuf-kib`, and a fairness variant of the loss workload: `--loss-flows N`, `--loss-warmup-secs`, `--loss-window-secs`, `--loss-profile bottleneck` (4 flows, 1000 Mbit/s, 20 ms in each direction, 4 MiB queue, 4 MiB own windows). Every flow sends without end, the server counts per flow in a window, the report has the sum and the Jain index. The kernel runs the flows as one client and one server peer process in the namespaces.
- Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn25/` with `host.txt`. Fat path, mean of 6: own CUBIC 20.00 Mbit/s, own NewReno 14.18, smoltcp 4.91 (mean of 24, seed 7: 19.58 and 13.54); 19.3 is the bar of the acceptance (80 percent of the 24.09 of the hosted runner), so the margin is thin and the spread per transfer is 6 to 32 Mbit/s. Four flows: 891 Mbit/s of payload for both controls (the link), Jain index mean 0.941 for CUBIC (lowest run 0.776) and 0.962 for NewReno, smoltcp 51 Mbit/s and 1.000. The kernel rows cannot run in the sandbox (no `sch_netem`).

Tests: `cubic.rs` (13), CUBIC cases in `recovery.rs` (9) and `host/recovery_tests.rs` (5), `jain` and a two flow transfer over a rate limited link, 2 `cli.rs` tests, a `report.rs` test, and the fairness result line in `netns.rs`.

### Shared page notes

- Workflow `tcp-bench.yml` needs no change: the loss job passes `loss_args` to every stack. Acceptance row 2 (one flow, fat path): `--loss-profile fat --loss-transfers 6` (kernel, own with CUBIC, smoltcp), and for the like for like Reno row `--loss-profile fat --loss-transfers 6 --kernel-cc reno --own-cc newreno`. Acceptance row 1 (four flows): `--loss-profile bottleneck --loss-transfers 3`; each transfer takes about 16 s per stack. Equivalent explicit args for the bottleneck: `--workload loss --loss-levels 0 --loss-flows 4 --link-delay-ms 20 --link-rate-mbit 1000 --link-queue-kib 4096 --own-window-kib 4096 --own-sndbuf-kib 4096`.
- Decision record 0014 (owner or vetting agent only, not edited here): the follow-up item for CUBIC is done in the own stack.
- Testing page: `cargo test -p fps-tcp-own` now has about 150 unit tests including `cubic.rs`, and `cargo test -p fps-tcp --test lossy` has one more test (two flows over a rate limited link).
- Transport page: this package added "CUBIC in the own stack (TRN-25)", a row in the own stack table, and updated the limits row and the leaves out sentence. The component page for `fps-tcp-own` is the same page.
- Module development: nothing changes for module authors.

## [2026-11-18] ingest | TRN-27 the user space datapath on AF_XDP queues

TRN-27 added `engine/fps-datapath`, the loop per queue that runs the own stack on AF_XDP queues. It does not set `TRANSPORT_AVAILABLE`, does not change the backend selection, and does not edit `fps-agent`, `fps-backend-kernel`, `fps-tcp-own`, or `fps-hosts`.

- A `Lane` is one thread: the queue of the client arm, the queue of the server arm, and the host pools they serve. `OwnStack` owns both links of its pair, so this is the shape the stack has. `split_pools` cuts the pools into lanes.
- The `Splitter` wraps a queue's `FrameIo` and is a `FrameIo`, so the stack sees IPv4 TCP only. ARP goes to the `Responder` of `fps-hosts` (reply from the same MAC addresses that the stack uses, sent on the queue that took the request). ND, DHCP, and UDP go to a `FrameHook` that answers `Unsupported` until TRN-29, TRN-30, and the DHCP wiring plug in, and each is counted. Wrong VLAN tags, short frames, and other protocols are counted and dropped.
- The calls mirror `fps-backend-kernel`: `Datapath::connector()` gives a `Clone` `Connector` with `connect(source, destination)`, `Datapath::listen(port)` gives a `Listener` with `accept`, and the session is the `OwnSession` (`SessionIo`). IPv6 and UDP calls return `DatapathError::Unsupported` with the package that adds them.
- One thread per lane polls `OwnStack::pump`. `OwnStack::drive` sleeps until a timer or a notification, and nothing notifies it when a frame arrives from the wire.
- The acceptance test is `engine/fps-backend-afxdp/tests/datapath_veth.rs`: a namespace with a veth pair, an AF_XDP queue on each end as the two arms of one lane, 2,000 sessions held and 10,000 short sessions from 64 tasks, every byte checked. It lives in `fps-backend-afxdp` with `fps-datapath` as a dev-dependency (Cargo allows the cycle), so the `afxdp` job of `trn.yml` runs it with `FPS_REQUIRE_AFXDP=1`, and the `rust` job runs it where `sudo -n` works.

Result on the hosted runner (the `afxdp` job, debug build, PR 650): 10,000 short sessions with 2,000 held took 1.45 s, which is 6,908 sessions per second, with 4,001 sockets held, no failure, and no wrong byte, on two AF_XDP queues in copy mode. The sandbox (2 vCPU) gives 3,100 to 3,200 in a debug build and 16,000 to 17,000 in a release build.

Results are in `engine/fps-datapath/results/`: `ci-ubuntu-24.04-trn27/` from the hosted runner (debug build, as `cargo test` builds), `sandbox-2vcpu-trn27/` (debug) and `sandbox-2vcpu-trn27-release/` (release, 50,000 short sessions) from the 2 vCPU sandbox. The rate is bounded by the polling thread (it sleeps 30 microseconds when idle) and by the veth copy mode path of the kernel; the table in `Transport.md` has the numbers and the reading.

Tests: `engine/fps-datapath/tests/memory.rs` (7 tests, no root), the unit tests of `classify.rs` (4), and the veth test.

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): no new job is needed. The `afxdp` job runs `cargo test -p fps-backend-afxdp -- --nocapture` with `FPS_REQUIRE_AFXDP=1`, which includes `datapath_veth`. To keep the numbers as an artifact, change its step to:

  ```yaml
  - name: AF_XDP veth test
    run: cargo test -p fps-backend-afxdp -- --nocapture
    env:
      FPS_REQUIRE_AFXDP: "1"
      FPS_DATAPATH_RESULTS: ${{ runner.temp }}/datapath
  - uses: actions/upload-artifact@v4
    if: always()
    with:
      name: datapath-veth-results
      path: ${{ runner.temp }}/datapath
      if-no-files-found: ignore
  ```

  If the coordinator prefers a job of its own, the line is `cargo test -p fps-backend-afxdp --test datapath_veth -- --nocapture` with `FPS_REQUIRE_AFXDP: "1"`. The trn.yml path filters list `engine/fps-backend-afxdp/**` but not `engine/fps-datapath/**`, so a change that touches only the datapath does not start the `afxdp` job: add `engine/fps-datapath/**` to both filters (`push` and `pull_request`), and `engine/fps-tcp-own/**` too, because the veth test runs that stack.
- Testing page: `cargo test -p fps-datapath` runs the in memory tests and needs no root. `cargo test -p fps-backend-afxdp` also runs `datapath_veth` (root through `sudo -n`; `FPS_DP_SESSIONS`, `FPS_DP_HOLD`, `FPS_DP_CONCURRENCY`, `FPS_DATAPATH_RESULTS`).
- `Cargo.lock` changed: the new crate, and the dev-dependencies of `fps-backend-afxdp` on `fps-datapath`, `fps-tcp-own`, and `tokio`. No root `Cargo.toml` edit was needed (the glob `engine/*` picks the crate up).
- `fps-tcp-own` API that the datapath needs and does not have (exact changes, for TRN-12 or a package that owns `engine/fps-tcp-own/`):
  1. `OwnSession::local_addr(&self) -> Option<SocketAddr>` and `peer_addr`, so `Listener::accept` can return `(session, peer)` as `KernelListener::accept` does. The host knows the tuple of each connection (`host::Tuple`), so the accessor reads it under the lock.
  2. `OwnStack::unlisten(&self, port: u16)`, so a listener that is dropped frees its port. Today `listen` on a port fails for the life of the stack.
  3. `Pools::tables(&self) -> Result<(NeighborTable, NeighborTable), PoolError>` (or `Built` carrying them). `Pools::stations` builds the two `NeighborTable`s and keeps them inside the `Station`s, so `fps-datapath::responders` repeats the ledger claims (client block first, then server) to get the same MAC addresses for its ARP `Responder`. A test pins the two against each other, but one source would remove the duplicate.
  4. A way to take frames for one side from outside, for example `OwnStack::input(side, frame)` and `OwnStack::take_tx(side)`, would let a datapath run one stack per arm without the `FrameIo` wrapper and without a second thread per lane. The wrapper is enough for TRN-27.
- Module development: not affected.
- Watch out for (Module-Development.md "Watch out for"): not applicable, this package changes no module interface.
- Implementation Plan / sidebar: nothing. TRN-12 may edit `engine/fps-datapath/` and needs the points above, and TRN-29 and TRN-30 plug into `FrameHook` and `Lane`.

## [2026-11-18] ingest | TRN-26 interop of the own stack with smoltcp and the kernel

TRN-26 tests the own stack against smoltcp over the lossy link in memory and against the kernel over AF_XDP and a veth pair with netem, in both directions, with a byte checked loss workload and with checks of the TCP options on the wire. It edits only `engine/fps-tcp/`, its handoff, this entry, and `Transport.md`.

- `wiretap.rs`: a tap that reads frames with the smoltcp parser (independent of both stacks) and summarizes MSS, window scale, SACK permitted, timestamps, their use, window sizes, SACK blocks, and checksums. `violations()` compares a summary with what the RFCs ask.
- `interop.rs` and `SmolStack::bridged`: one own endpoint and one smoltcp endpoint over the TRN-22 impairment model with Ethernet framing between them (the MAC addresses come from the station tables, so no ARP). `tests/interop_smol.rs` has 8 tests, no root.
- `interop_kernel.rs` and `tests/interop_kernel.rs` (`harness = false`): the own stack in a helper process over an AF_XDP queue on `vc` or `vs` of the TRN-22 namespace link, the kernel as a socket peer at the other end, 10 scenarios (clean link, tail drop bottleneck, 1 percent loss with 20 ms, kernel options off, own options off; both directions each).
- `LossConfig::verify`: a position dependent pattern that the receiver checks byte by byte. The kernel peers take `--verify`.

Findings:

- Frames from a kernel socket reach an AF_XDP queue with a partial TCP checksum (the veth keeps `CHECKSUM_PARTIAL`), so the own stack drops them and the handshake never completes. The harness turns the transmit offload off on every interface, with `ethtool` or, because the hosted runner has none, with the ethtool ioctl in the test binary. Any package that runs a kernel peer against an AF_XDP veth end (TRN-12, TRN-28) meets this.
- The own stack has no ARP requests, so the router interface that faces it gets the MAC address that the own stack uses for the next hop.
- smoltcp 0.14 offers MSS, window scale, and SACK and never timestamps, so timestamps are not agreed with it, and the own stack falls back cleanly.
- The own stack with all options completes the bottleneck row against the kernel more slowly than with options off in one direction (11.7 against 19.4 Mbit/s, own client, sandbox, debug build). Not investigated; a question for TRN-12.

Results are in `engine/fps-tcp/results/sandbox-2vcpu-trn26/` (sandbox: no netem, so the two 1 percent rows ran in CI only: 5.15 Mbit/s with 20 retransmissions own client to kernel, 4.50 with 11 kernel client to own server). The own client reached 3.6 Mbit/s with 517 retransmissions on the bottleneck row on the hosted runner (11.7 and 41 in the sandbox); a question for TRN-12.

### Shared page notes

- Testing page: `cargo test -p fps-tcp --test interop_smol` needs no root. `cargo test -p fps-tcp --test interop_kernel` needs root (re-runs through `sudo -n`), AF_XDP, `ip`, `tc`, and for the 1 percent rows `sch_netem`. `CI=true` turns every skip into a failure, `FPS_REQUIRE_AFXDP=1` and `FPS_REQUIRE_NETEM=1` do too. `FPS_INTEROP_RESULTS=<dir>` writes `interop-kernel.txt`.
- Workflow (coordinator files): no change is needed for the acceptance. The `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`) ran all 10 kernel scenarios, the two 1 percent loss rows with netem included, and the 8 smoltcp tests on the hosted runner (PR 651, job 134684988626); a missing `sch_netem` would have failed it. Optional, to keep the numbers as an artifact and to start the test when only `engine/fps-tcp/**` changes (the `trn.yml` path filters do not list it), add this job to `trn.yml` and `engine/fps-tcp/**` to both path filters:

  ```yaml
    interop:
      runs-on: ubuntu-24.04
      timeout-minutes: 20
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - name: Install iproute2 and the netem module
          run: |
            set -euo pipefail
            tools/ci/apt-install.sh iproute2
            if ! sudo modprobe sch_netem; then
              tools/ci/apt-install.sh "linux-modules-extra-$(uname -r)"
              sudo modprobe sch_netem
            fi
        - name: Own stack against smoltcp and the kernel
          run: cargo test -p fps-tcp --test interop_smol --test interop_kernel -- --nocapture
          env:
            FPS_REQUIRE_AFXDP: "1"
            FPS_REQUIRE_NETEM: "1"
            FPS_INTEROP_RESULTS: ${{ runner.temp }}/interop
        - uses: actions/upload-artifact@v4
          if: always()
          with:
            name: interop-results
            path: ${{ runner.temp }}/interop
            if-no-files-found: ignore
  ```

  Through `tcp-bench.yml` it is easier: in the `loss` job, after the step `Install netem and namespace tools`, add the step below, then dispatch with `job: loss`.

  ```yaml
        - name: Interop of the own stack with the kernel
          run: cargo test -p fps-tcp --test interop_kernel -- --nocapture
          env:
            FPS_REQUIRE_AFXDP: "1"
            FPS_REQUIRE_NETEM: "1"
  ```
- `Cargo.lock` changed: `libc` is a dev-dependency of `fps-tcp` (the ethtool ioctl in the test binary). No root `Cargo.toml` edit.
- Transport page: this package added "Interop of the own stack with smoltcp and the kernel (TRN-26)" with the matrix.
- Module development: nothing changes for module authors.

## [2026-11-18] ingest | TRN-29 UDP over FrameIo

TRN-29 adds `engine/fps-udp-own`, a user space UDP layer behind `fps_io::DatagramIo` over Ethernet and IPv4 frames, and plugs it into `engine/fps-datapath` in place of the UDP `Unsupported` hook. The dns scenarios complete over it on an AF_XDP veth pair. It edits only `engine/fps-udp-own/`, `engine/fps-datapath/`, its handoff, this entry, and `Transport.md`; `Cargo.lock` changed for the new crate and the dev-dependencies of `fps-datapath`.

- `fps_udp_own::UdpArm` is the layer of one queue. It serves the hosts of a `fps_tcp_own::net::Station` (the host pools, their MAC addresses, the neighbors, the VLAN) and has no thread and no kernel socket. The loop calls `receive(frame)` for each IPv4 UDP frame and `drain_tx(max, sink)` for the frames that sessions queued. Tasks call `connect(source, destination)` (ephemeral port per client host, from 32768 to 60999 as Linux, a 4 tuple table) and `UdpListener` (`bind`, or `new` and `attach` for several arms, `accept` gives the session and the peer address). `UdpSession` is `DatagramIo`: connected, as `KernelDatagram` is, with a receive queue of 64 datagrams, truncation with the full length returned, `NotConnected` after `close`, and a bounded send queue that makes `poll_send` wait (`tx_blocked`).
- `wire.rs`: IPv4 header and UDP checksums computed on send and verified on receive (a received UDP checksum of zero means none, a computed zero goes out as `0xFFFF`), Ethernet padding to 60 bytes, IPv4 fragmentation on send for datagrams above the MTU (8 byte multiples, one identification, the UDP checksum over the whole datagram). Received fragments are not reassembled: they are dropped and counted (`rx_fragments`). Documented in the crate docs; no module sends datagrams above 1,472 bytes. No ICMP in either direction, no ARP of its own (the neighbor table gives the MAC address, and a server session answers a peer that the table lacks at the source MAC of its first frame), IPv4 only, and ports 67 and 68 are DHCP and never reach the layer.
- `fps-datapath`: `FrameHook::poll_tx` is a new method with a default that sends nothing, and the splitter calls it on every pass of its queue, so a hook can send frames that no received frame caused (the datagrams of tasks). `Replies::room` and `Replies::push_vec` are new. `Datapath::start` builds one `UdpArm` per arm from `Pools::stations()` (the same MAC addresses as the stack and the ARP responder), lowers its MTU to what the queue carries, and puts it behind the UDP hook. `Connector::connect_udp(source, destination)` (sync now, it returns a `DatapathDatagram`) and `Datapath::listen_udp(port)` (returns a `UdpListener`) replace the stubs; `DatapathConfig::udp` sets the layer, and `None` turns it off (the calls say `Feature::Udp`, and the UDP hook of `DatapathConfig::hooks` takes the frames). `LaneStats` has `udp_client` and `udp_server`. ND and DHCP hooks are unchanged.

Tests: `engine/fps-udp-own` has 8 unit tests of the wire format (the RFC 1071 example, a flipped bit in every byte caught by a checksum, zero checksums, fragments) and 17 tests of the layer between two arms in memory (request and response, MACs and padding, VLAN tags, ephemeral ports per host with wrap and exhaustion, connect errors, close and reopen, truncation, fragments and MTU, corrupted frames by cause, no listener, full queues, a blocked sender, one listener on two arms, a peer outside the neighbor table). `engine/fps-datapath/tests/udp_memory.rs` has 6 tests (two lanes with 40 echo sessions of every size up to one frame, UDP and TCP on the same port, fragments, an MTU lowered by the queue, ports freed by drop, settings). `engine/fps-datapath/tests/dns_scenarios.rs` has the acceptance tests:

- `dns_scenarios_complete_over_the_datapath_in_memory` (no root): every flow of the seven dns scenarios, both sides through the datapath, UDP flows over the UDP layer and the TCP flow of `tcp_fallback` over the own stack, three rounds, with the messages parsed and compared with the table of `modules/dns/tests/scenarios.rs` (question, rcode, answer types, truncation, `server_ip`) and the bytes of both sides compared.
- `dns_scenarios_complete_over_af_xdp_on_a_veth_pair` (root through `sudo -n`, skips without, fails with `CI=true` or `FPS_REQUIRE_AFXDP=1`): the same run with an AF_XDP queue on each end of a veth pair as the two arms of one lane.
- `dns_client_over_af_xdp_completes_against_a_kernel_server` (same rules): the client side of every flow over AF_XDP on `dnsa`, the server side of every flow over kernel sockets (`fps-backend-kernel`) bound to the first server host on `dnsb`. The kernel checks the checksums and the framing that the layers send, resolves the client hosts with ARP (the splitter answers), and its own transmit checksum offload is off through the ethtool ioctl (the finding of TRN-26).

Result (2 vCPU sandbox, debug build, 20 rounds): 140 UDP flows and 20 TCP flows with 0 failures in 0.52 s over two AF_XDP queues (copy mode) and in 0.54 s against the kernel server; 0 bad checksums, 0 malformed frames, 0 drops. Files in `engine/fps-datapath/results/sandbox-2vcpu-trn29/`. The CI numbers come from the pull request.

Findings:

- The kernel server needs the MAC address of the first server host on its interface (`ip link set dnsb address`) and a route to the client prefix; ARP for the client hosts is answered by the splitter, so no static neighbor entry is needed.
- `OwnStack::connect_hosts` works with a lane whose server arm is an unused in memory queue, so a client only run against a kernel peer needs no stack with one side.
- The `Endpoint::receive` loop of `fps-tcp-own` runs `recv_batch` until it returns 0, so the splitter counts the frames that hooks queued in the count that it returns (documented on `FrameIo::recv_batch` of the splitter): without it a lane that only sends datagrams would sleep as if idle.

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): the `afxdp` job runs `cargo test -p fps-backend-afxdp`, which does not run the tests of `fps-datapath`. Add a step to the `afxdp` job, and add the paths below to both path filters (`push` and `pull_request`): `engine/fps-udp-own/**` and `modules/dns/**` (the dns test loads the manifest and the scenarios of the module). `engine/fps-datapath/**` and `engine/fps-tcp-own/**` are there already.

  ```yaml
      - name: dns scenarios over the user space datapath
        run: cargo test -p fps-datapath --test dns_scenarios -- --nocapture
        env:
          FPS_REQUIRE_AFXDP: "1"
          FPS_DNS_RESULTS: ${{ runner.temp }}/dns
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: dns-datapath-results
          path: ${{ runner.temp }}/dns
          if-no-files-found: ignore
  ```

  The `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`) runs the three tests too, because `CI=true` makes them fail instead of skip, so the acceptance is covered without the step; the step keeps the numbers as an artifact and starts the test when only the UDP crate changes. The tests need `ip` and `sudo -n` (the hosted runner has both) and no `ethtool` (the ioctl is in the test).
- Testing page: `cargo test -p fps-udp-own` and `cargo test -p fps-datapath --test udp_memory` need no root. `cargo test -p fps-datapath --test dns_scenarios` runs the in memory test everywhere and the two veth tests as root (`sudo -n` otherwise); `FPS_DNS_REPS` (5) sets the rounds and `FPS_DNS_RESULTS` a directory for `dns-veth.txt` and `dns-veth-kernel.txt`.
- Module development (`Module-Development.md`, "Watch out for"): add this entry. **A UDP flow that sends more than 1,472 bytes in one datagram is not heard on the AF_XDP backend.** The user space UDP layer (TRN-29) fragments large datagrams on send and does not reassemble received fragments, so a peer that fragments is dropped and counted (`rx_fragments`). Keep datagrams of a module at or below 1,472 bytes of payload (an MTU of 1,500), as the dns module does with its 512 byte limit and the TCP fallback. UDP on ports 67 and 68 is DHCP and does not reach the module on this backend either. Package: TRN-29.
- `Cargo.lock` changed (the new crate, and the dev-dependencies `fps-backend-kernel`, `fps-flow`, `fps-interp`, `fps-io`, `fps-module-dns`, and `libc` of `fps-datapath`). No root `Cargo.toml` edit was needed (the glob `engine/*` picks the crate up).
- API gaps, not worked around (these belong to packages that own the paths):
  1. `fps-tcp-own`: `Station` is built from `Pools::stations()` for each arm in the UDP layer, and `fps-datapath::responders` builds the same tables a second time (TRN-27 note 3). One `Pools::tables()` would remove both copies.
  2. `fps-agent` and the modules: the agent opens UDP sessions through `DatagramOpener` with the kernel backend. A datapath opener needs `Connector::connect_udp(source, destination)` and `UdpListener::accept`, which the test shows (`UdpClient` and `UdpServer` in `dns_scenarios.rs`): the interpreter side needs no change. The choice of the source and server host for a `connect` without a host (what the test does with a round robin over the pools) is an agent wiring decision (TRN-12 or AGT-24).
  3. `fps-hosts`: DHCP on UDP 67 and 68 is classified before the UDP hook, so HST-04 `DhcpHosts` plugs into `Hooks::dhcp`; nothing changed there.
  4. ICMP: the layer sends no port unreachable and reads no ICMP, because the classifier drops ICMP. A module that waits for `ConnectionRefused` on UDP (the kernel backend reports it) will time out instead on this backend. Add an ICMP hook to `Hooks` when a module needs it.
- Implementation Plan / sidebar: nothing. TRN-30 (IPv6 in both layers) plugs into `UdpArm::connect` (it returns `Unsupported` for IPv6 today) and the `wire` module.

## [2026-11-18] ingest | 652 own sender collapses into a short tail-drop queue with options on

Bug 652 (found by TRN-26): the own client with window scale, SACK, timestamps, and CUBIC reached 3.61 Mbit/s with 517 retransmissions through a 20 Mbit/s bottleneck with a 32 KiB tail-drop queue, against 19.4 Mbit/s with the options off. It edits only `engine/fps-tcp-own/`, `engine/fps-tcp/tests/`, its handoff, this entry, and `Transport.md`.

- Regression test `engine/fps-tcp/tests/bottleneck.rs` (in memory, no root): own to own on that link, best of three runs each, options on at least 80 percent of options off, retransmissions within twice those of the run without options plus 40, at most one timeout. Before the fix: 5.31 against 18.75 Mbit/s, 746 retransmissions, 7 timeouts (the test fails). After: 18.75 against 18.63, 48 against 37, 0 timeouts.
- Cause 1, `sack.rs` and `host.rs`: a retransmission that the full queue dropped again was counted in the pipe until the timer fired, while the recovery kept sending new data, so the flight grew to the receive window. The scoreboard now finds a lost copy when data sent more than two segments after it was selectively acknowledged (`mark_rexmit_at`, `detect_lost_rexmit`, counter `sack_lost_rexmits`).
- Cause 2, `cubic.rs` and `recovery.rs`: the reduction used the flight, which a SACK recovery grows beyond the window. It now uses `min(cwnd, flight)`, and a timeout in a recovery never raises the threshold of that recovery.
- Unit tests: two in `sack.rs` (a lost copy, a copy counted once) and one in `cubic.rs` (the reduction from the window).
- Kernel row (sandbox, root, no netem), own client to kernel server, bottleneck: 19.2 Mbit/s with 43 to 67 retransmissions after, 7.4 Mbit/s with 192 to 254 before.
- TRN-23/24/25 rows, A/B in one sandbox session (own stack, release build, main against the fix, means): default loss row 0 / 0.1 / 1 percent 52.79 / 19.68 / 2.85 against 53.01 / 19.63 / 2.83 Mbit/s; `--loss-profile fat --loss-transfers 6` 19.80 against 19.75 Mbit/s; `--loss-profile bottleneck` goodput 891.0 for both, Jain index 0.978, 0.933, 0.957 on main against 0.910, 0.964, 0.979 with the fix (run to run spread). No regression. The kernel rows need netem and the hosted runner.

Findings:

- The own sender with options on still stalls twice against smoltcp 0.14 on this link: the assembler of smoltcp keeps four out of order ranges, drops the rest without a SACK block, and that tail stays in the pipe until the timer fires. Time based loss detection (RACK, RFC 8985) would end it. Not in this bug.
- The own stack sends 40 to 70 segments again on this link where the kernel sends 9: no pacing, no HyStart, no tail loss probe. The expected value of the issue (at most twice the kernel's) is therefore not met in count; the goodput and the collapse are.

### Shared page notes

- Module development, "Watch out for": nothing for module authors.
- Testing page: `cargo test -p fps-tcp --test bottleneck` runs in memory in about 6 s and needs no root.

## [2026-11-18] ingest | AGT-24 the agent starts the selected backend

AGT-24 makes a run start the backend that the agent selected, lets a forced `--backend af_xdp` run work while `TRANSPORT_AVAILABLE` is false, and reads the bound mode of an AF_XDP port from its sockets. It edits only `engine/fps-agent/`, its handoff, this entry, and `Agent.md`. It does not set `TRANSPORT_AVAILABLE`, and without a forced backend the selection stays the kernel backend until TRN-31.

- `select::selection_input` sets `af_xdp.transport_available` when the operator forces AF_XDP. Kernel support and the driver still decide, so a forced run on a host without AF_XDP sockets or without a driver that takes XDP fails with the cause and never falls back. The tests that pinned the refusal with `NoTransport` changed with it (`src/select.rs`, `tests/select.rs`), and the unforced selection is still tested to be the kernel backend.
- `fps_agent::backend` (new). `resolve(plan.backend, selected)` returns the backend that the run starts: the selection when there is one (a plan that names another backend is refused with `ERROR_CODE_FAILED_PRECONDITION`, and one that names none is accepted), the plan in the standalone mode. `assemble` takes the resolved `BackendKind` and no longer reads `plan.backend`. `Config::backend` carries the selection from `fps-agent connect`, `run::prepare_on` is `prepare_with` plus the selection.
- `start_af_xdp` opens one AF_XDP queue per lane on the interface of the client pool and on the interface of the server pool, hands each pair to a lane of `fps_datapath::Datapath` (TRN-27), and starts it. `BoundPort` holds the attach mode and the bind mode of every queue as the sockets report them and maps them to the contract enum: generic attach is `XDP_MODE_GENERIC`, driver attach with all queues in zero copy is `XDP_MODE_ZERO_COPY`, else `XDP_MODE_NATIVE`. `StartedBackend::report` writes the mode into `PortInfo.xdp_driver_mode`, and `Prepared::start_backend` logs one line per port.
- A plan that the AF_XDP backend serves is refused at `prepare`, before a queue binds, when it needs more: a topology other than `TOPOLOGY_APP_SIM`, one side only, more than one client or server pool in the mix, both pools on one interface, IPv6, DHCP, different VLANs, or a UDP flow. The messages name TRN-29 and TRN-30.
- The standalone `run` and `connect` use `start_backend`, then `start_on`. For AF_XDP `start_on` stops the datapath again and returns `Unimplemented`, see the finding below.

Evidence: `engine/fps-agent/tests/afxdp_veth.rs` is the acceptance test. It makes a namespace with a veth pair, `dpa` and `dpb`, and runs a helper process inside it. The helper prepares the example plan with `BACKEND_AF_XDP` and its two ports on the pair, starts the backend, and reads `XDP_MODE_NATIVE` for both ports (native attach, copy mode, from `XDP_OPTIONS` of the sockets). It reports the mode through `PortInfo`, sends a 4096 byte TCP session between a client host and a server host through the two queues and checks every byte (17 TCP frames went through the splitters), runs the standalone `run`, which logs `backend af_xdp bound port client0 interface dpa attach native queues copy xdp_driver_mode XDP_MODE_NATIVE` and then ends with `Unimplemented`, and starts the backend a second time to show that the queues were released. Sandbox run (root, kernel 6.18, debug build): 0.5 s. The own stack sends no ARP requests, and the station tables of the pools hold every host MAC address, so the harness seeds no neighbors. No kernel socket is a peer, so the transmit checksum offload of the veth pair does not matter here (TRN-26 found that a kernel peer needs it off).

Other tests: 7 unit tests in `src/backend.rs` (the resolution, the shapes that are refused, the mode mapping, the report), 2 new and 2 changed unit tests in `src/select.rs`, 2 in `tests/select.rs` (forced AF_XDP selects and dials before the flip, with the report), and `tests/session.rs` (`a_plan_for_another_backend_than_the_selected_one_fails_prepare`).

Findings:

- **No worker can run on the datapath yet, and TRN-12 cannot add that.** The TCP workers of `fps-runtime` open sessions through `fps_backend_kernel::Connector` and `KernelListener` and nothing else (`worker.rs`, `opener.rs`, `data_ports.rs`, `instance.rs`). The datapath has the same calls (`Datapath::connector().connect`, `Datapath::listen`, a session that implements `SessionIo`), but no trait joins the two. So a forced AF_XDP run binds the queues, starts the datapath, reports the mode, and then ends with `Unimplemented` that names `fps-runtime`. TRN-12 (paths `engine/fps-backend-afxdp/`, `engine/fps-datapath/`) cannot close the gap, because it needs a change in `engine/fps-runtime/` (an ENG package) and the wiring in `engine/fps-agent/` (`Prepared::start_on`, which is the one place to call `Datapath::connector` and `Datapath::listen`). Suggested shape: a `Transport` trait in `fps-runtime` with `connect(source, destination)` and `listen(address)` returning boxed `SessionIo`, an implementation for the kernel backend, and `WorkerConfig` carrying an `Arc<dyn Transport>`. The agent then passes `Datapath::connector()` and `Datapath::listen()` for AF_XDP and removes the `Unimplemented` of `start_on`. The datapath serves one `listen(port)` for all server hosts and a worker listens per address, so the server workers need one listener per port.
- **The bound mode cannot reach the controller yet.** `Register` comes before any plan, so its `PortInfo.xdp_driver_mode` stays the driver table hint. The contract has no message that sends the mode of a bound port later (a field on `Heartbeat` or on the `StartResult` would do), and a change to `contracts/` is a CON package. Until then the mode is in the agent log and in the return value of `start_backend`.
- The datapath serves one lane per queue pair and the agent starts one lane (queue 0 of each port). More lanes are a setting of `AfXdpSettings`, and the plan has no field for the queue count of a port.
- The plan field `PortBinding.mtu` is not applied by either backend.

### Shared page notes

- Transport page, section "Backend selection", the paragraph that starts "Nothing carries TCP over AF_XDP before TRN-12": replace it with the text below. It says the old thing that is no longer true (a forced AF_XDP run is refused with `NoTransport`).

  > Every host selects the kernel backend until TRN-31 sets `TRANSPORT_AVAILABLE`, so AF_XDP is never the default today. An operator who forces AF_XDP gets it on a host whose kernel and driver can run it (AGT-24): the agent sets `transport_available` for a forced run, because the datapath of TRN-27 is a transport, and the constant only keeps AF_XDP from becoming the default before the own stack has loss recovery and congestion control. A forced run on a host without AF_XDP sockets or without a driver that takes XDP is still refused with the cause. The tests in `tests/select.rs` cover a virtio-net guest with and without zero copy, an old kernel, a generic only driver, a driver without XDP, and forced backends. The expected bind mode is a plan, not a measurement: a run that starts the AF_XDP backend reads the mode that each socket really runs in (`BoundPort`, [Agent](Agent#starting-the-selected-backend)).

- Testing page: `cargo test -p fps-agent --test afxdp_veth` needs root (it re-runs through `sudo -n`), AF_XDP, and `ip`. `CI=true` or `FPS_REQUIRE_AFXDP=1` turns every skip into a failure. It runs in the `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`) on the hosted runner, where `sudo -n` works.
- Workflow (coordinator files): no change is needed for the acceptance. Optional, to start the test when only the agent, the datapath, or the own stack changes, add a step to the `afxdp` job of `trn.yml` and `engine/fps-agent/**`, `engine/fps-datapath/**`, and `engine/fps-tcp-own/**` to both path filters (`push` and `pull_request`):

  ```yaml
  - name: AF_XDP backend of the agent
    run: cargo test -p fps-agent --test afxdp_veth -- --nocapture
    env:
      FPS_REQUIRE_AFXDP: "1"
  ```

- `Cargo.lock` changed: `fps-agent` depends on `fps-datapath` and `fps-tcp-own`. No root `Cargo.toml` edit.
- Controller (CTL workstream): a plan for another backend than the agent selected now fails `prepare` with `ERROR_CODE_FAILED_PRECONDITION` and the message `the plan asks for backend X, and this agent runs Y`. CTL-54 puts the selected backend into the inventory, so the orchestrator should name that backend in the plan, or leave it unspecified.
- Module development: nothing changes for module authors.
- Implementation Plan / sidebar: nothing. TRN-12 and TRN-31 need the runtime seam above, which is not in any package yet (ENG for `fps-runtime`, then AGT for the wiring): the coordinator should add them before TRN-12 starts.

## [2026-11-18] ingest | TRN-28 OS profiles in the own stack

TRN-28 maps the OS profiles of the Transport page (windows11, linux6, macos14) onto the SYN and the SYN-ACK of the own stack: the IP TTL, the MSS, the window field, the window scale, which of window scaling, timestamps, and SACK a side offers, and the option order. The kernel backend cannot write the option order of windows11 and macos14; the own stack writes every row of the table.

- `profile.rs` has `OsProfile` (`builtin`, `validate`, `style`, `option_names`) and the constants `WINDOWS11`, `LINUX6`, `MACOS14` as static data, so the crate has no new dependency. `wire.rs` has `Style` (TTL and SYN option order), `SynOption`, `encode_styled`, and `options_len_styled`; `encode` and `options_len` keep their signatures and the old bytes. `host.rs` has `Host::with_profile`, and `OwnConfig` has `client_os_profile` and `server_os_profile` (both `None` by default, so a side without a profile is unchanged).
- A profile wins over `OwnConfig::window_scale`, `timestamps`, and `sack`. The MSS only lowers to the link, as `TCP_MAXSEG` does. The SYN window is lowered to the receive buffer. A SYN-ACK has the order of the profile and leaves out what the peer did not offer, with the NOPs that belong to it. Linux 6 keeps the kernel order writer that the stack had.
- The example `os_profile_capture OUTDIR [PROFILE...]` writes one pcapng per profile. In strict mode (`python3 -m realism score --os-profile NAME --client-hops 0 --server-hops 0 --transport-strict`) the `transport_behavior` entry passed with no failure and no deviation for all three profiles, and each capture scored as the next profile failed it. `handshakes.py` agrees on every value except the SYN-ACK TTL, which it expects one lower (the routing hop of the namespace test).

Tests: `tests/profile_table.rs` (3, reads the table of Transport.md), `host/profile_tests.rs` (13, the bytes of each SYN and SYN-ACK written out by hand, TTL of the ACK and of a reset, MSS at three MTUs, precedence over the option fields, shifts), `wire.rs` (5, the ordered writer), `profile.rs` (3), and one `tests/own.rs` test that runs each profile through `SessionIo` with a transfer in both directions and reads the frames. `cargo test -p fps-tcp-own`: 177 unit tests, 25 in `tests/own.rs`, 3 in `tests/profile_table.rs`.

### Shared page notes

- Workflow `trn.yml` (coordinator file): the existing OS profile capture test can also score the own stack, without root, in the non root `test` job (the paths filter already has `engine/fps-tcp-own/**`). Add these steps after the `make lint-trn test-trn` step, with the labels file that `profiles.sh` writes (`{"labels": "fps-realism-labels", "version": 1, "default": "probe"}`) and `OUT=$RUNNER_TEMP/own-profiles`:
  1. `cargo run -p fps-tcp-own --example os_profile_capture -- "$OUT"`
  2. for each of `windows11 linux6 macos14`: `python3 -m realism score --pcap "$OUT/NAME.pcapng" --labels "$OUT/labels.json" --parsers none --os-profile NAME --client-hops 0 --server-hops 0 --transport-strict --output "$OUT/NAME.json"`. The exit code is 1 because the conformance check fails on the protocol that nDPI does not know, as in `profiles.sh`, and 2 means a runner error. The verdict is the `transport_behavior` entry of the report: `passed` must be true, and `deviations` is empty. `realism_score`, `transport_verdict`, and `must_fail` in `engine/fps-backend-kernel/tests/netns/profiles.sh` do this for the kernel arm and could move to a sourced helper.
  3. Optional, the negative control of `profiles.sh`: score `windows11.pcapng` as `linux6`, `linux6.pcapng` as `macos14`, and `macos14.pcapng` as `windows11` with the same flags; each report must give a failed `transport_behavior` entry.
  Needs `ndpiReader` and PyYAML as the existing job does. `handshakes.py` would need an option for the SYN-ACK TTL (it hard codes one hop lower) to read these captures; the realism runner needs no change.
- Testing page: `cargo test -p fps-tcp-own` now has 177 unit tests, 25 component tests in `tests/own.rs`, and 3 in `tests/profile_table.rs`, which reads `docs/wiki/Transport.md`.
- Decision record 0014 (owner or vetting agent only, not edited here): follow-up item 7 (OS profile options) is done for TTL, MSS, SYN window, window scale, offered options, and option order. The table has no initial window; `OwnConfig::initial_cwnd_segments` exists and no profile sets it.
- Transport page: this package added "OS profiles in the own stack (TRN-28)", a row in the own stack table, and a note in the limits of the operating system profiles. The component page for `fps-tcp-own` is the same page.
- Work for later packages: TRN-12 and the agent need to turn the `os_profile` name of a host pool into `OsProfile::builtin(name)` for `client_os_profile` and `server_os_profile`; the stack has one profile per side and no per host profile inside a pool.
- Module development: nothing changes for module authors.

## [2026-11-18] plan | Batch 39 wrap-up: the own stack packages merged, four follow-ups added

Since the TRN-24 entry the coordinator merged, each after all of CI passed and Jev scored every rule below 0.2:

- TRN-25 in PR #649: CUBIC as the default congestion control of the own stack. On the hosted runner the fat path reached 21.06 Mbit/s against 20.46 for the kernel with CUBIC, and four flows shared the link with a Jain index of 0.919 to 0.975.
- TRN-27 in PR #650: `engine/fps-datapath`, the per queue loop of the AF_XDP backend. A veth pair carried 6,908 sessions/s.
- TRN-26 in PR #651: the interop matrix of the own stack with smoltcp and the kernel.
- Bug #652 in PR #654: the own sender in a short bottleneck queue went from 3.6 Mbit/s with 517 retransmissions to 19.2 Mbit/s with 46.
- TRN-29 in PR #653: user space UDP for the AF_XDP backend. The dns module completes its scenarios over it on a veth pair.

AGT-24 (PR #655) is in review: a forced AF_XDP run starts the datapath and reports the mode each socket bound in.

The coordinator added six packages to the plan from what these packages found:

- TRN-33: the fps-tcp-own API that TRN-27 and TRN-29 worked around (`OwnSession::local_addr` and `peer_addr`, `OwnStack::unlisten`, `Pools::tables`, and optionally an input and take_tx seam per side). TRN-12 and TRN-31 depend on it.
- TRN-34: pacing, HyStart, TLP and RACK in the own stack, because after bug #652 the own sender still retransmits 40 to 70 segments where the kernel retransmits 9. It does not block the flip of TRN-31; the vetting of TRN-31 decides whether it should.
- TRN-35: ARP requests and neighbor solicitations from the user space stacks, because TRN-26 found that the own stack sends none, so a peer behind a router needs the next hop MAC address by hand. TRN-31 depends on it.
- ENG-31: a Transport trait in `fps-runtime`, because the workers open sessions only through the kernel backend, so a forced AF_XDP run binds its queues and then stops with `Unimplemented` (AGT-24 finding).
- AGT-25: the agent runs its TCP and UDP workers on the datapath through that trait (AGT-24 and TRN-29 findings). TRN-12 and TRN-31 depend on it.
- CON-35: a contract field for the XDP mode that each port really bound in, which today reaches only the agent log because Register comes before any plan (AGT-24 finding). It does not block TRN-31.

The UDP layer reads no ICMP, so a module that waits for a refused UDP port times out on the AF_XDP backend; Module Development says so, and an ICMP hook waits until a module needs it.

The coordinator also added the `interop` job and the dns step to `trn.yml`, and the AF_XDP test of the agent to its `afxdp` job, so they keep their numbers as artifacts and run when only `engine/fps-tcp` or `engine/fps-agent` changes.

TRN-13 stays parked by the owner. The promotion sweep marked it ready three times, because `needs:owner` does not stop promotion (it only means the owner must act before a package can finish). The coordinator added the label `parked`, which the sweep skips, with a test, documented it on the Swarm Protocol page, and put it on TRN-13.

### Shared page notes

Applied by the coordinator in the same pull request: [Swarm Protocol](../Swarm-Protocol.md) (the `parked` label), [Testing](../Testing.md) ("Since batch 39"), `.github/workflows/trn.yml`, and the catalog entries TRN-33, TRN-34, TRN-35, ENG-31, AGT-25, CON-35, TRN-12 and TRN-31. The Transport page change of AGT-24 went into PR #655.

## [2026-11-18] ingest | TRN-30 IPv6 in the own stack

TRN-30 makes the own TCP stack (`engine/fps-tcp-own`), the user space UDP layer (`engine/fps-udp-own`), and the datapath (`engine/fps-datapath`) speak IPv6 next to IPv4. The splitter of the datapath answers neighbor discovery for the host pools, so a peer reaches the own stack over IPv6. The dns scenarios (TRN-29) and the loss workload (TRN-22) complete over IPv6 on an AF_XDP veth pair. It edits only those three crates, its handoff, this entry, and `Transport.md`; `Cargo.lock` changed for the dev-dependencies.

- `fps-tcp-own`: `wire` builds and parses the 40 byte IPv6 header (no extension headers, no header checksum) and the TCP pseudo header of RFC 8200 section 8.1; `parse_frame` takes both Ethernet types. `Tuple` and `Conn` hold `IpAddr`, and `Station` keeps its caches by `IpAddr`, so one station serves both families with one MAC address per host, as `fps-hosts` does. The MSS is the MTU minus 40 for IPv6 and minus 20 for IPv4, minus the 20 byte TCP header (1,440 at an MTU of 1,500), and an IPv6 peer that sends no MSS gets 1,220 (the 1,280 byte minimum MTU). `Station::receive` hands ICMPv6 neighbor solicitations to the `Responder`. `HostSlice::address6`, `ip`, and `index_of`, `Pools::pair_v6` and `Pools::sized_v6` are new; `OwnStack::connect_addrs(local, remote, port)` opens a session of either family, and `connect` and `connect_hosts` keep IPv4 for a pool that has both. A connection with mixed families is `InvalidInput`.
- `fps-udp-own`: the same for UDP. The UDP checksum is required over IPv6 (a zero checksum counts as a bad UDP checksum), the traffic class and flow label are ignored, an IPv6 datagram above the MTU leaves as fragments with a fragment header (next header 44), and received IPv6 fragments are dropped and counted (`rx_fragments`) as for IPv4. `UdpArm::connect(source, destination)` takes the family from the addresses and returns `InvalidInput` for a mix (it returned `Unsupported` for IPv6 before).
- `fps-datapath`: `classify` has `Class::Ipv6Tcp`, `Ipv6Udp`, and `Ipv6Other` (another ICMPv6 type, another next header, and any extension header); ICMPv6 types 133 to 137 stay `Nd`. The splitter gives an `Nd` frame to the `Responder` first: a solicitation for a host of the lane is answered on the queue that took it (`nd_replied`), a solicitation for another address is `nd_ignored`, a malformed one is `malformed`, and everything else (router advertisements, say) goes to the ND hook as `nd_unsupported`. `Connector::connect` and `connect_udp` find the lane by the address family of the hosts, and `Feature::Ipv6` and `Feature::Nd` are gone (a public enum variant, nothing in the workspace used them).

Tests: 163 unit and 30 integration tests of `fps-tcp-own` (6 new IPv6 integration tests: bulk both ways, MTU 1,280, loss, corruption, dual stack, tagged many hosts), 22 layer and 15 wire tests of `fps-udp-own` (12 new), and in `fps-datapath` 4 classifier tests, 11 `memory.rs` tests (3 new: ND answers and the MAC of the stack, IPv6 TCP and UDP sessions on two lanes, the classes), and `dns_scenarios.rs`, which now runs every test over both families:

- `dns_scenarios_complete_over_ipv6_in_memory` and `dns_scenarios_complete_over_ipv6_on_a_veth_pair`: every flow of the seven dns scenarios with IPv6 pools (`fd00:1::/64` clients, `fd00:2::/64` servers).
- `dns_client_over_af_xdp_completes_against_a_kernel_server_over_ipv6`: the client side over AF_XDP, the server side over kernel sockets bound to `fd00:2::1` on the other end of the veth. The kernel verifies the IPv6 checksums, and it resolves the client hosts with neighbor solicitations that the splitter answers (the test requires `client_nd_replied > 0`). The sandbox kernel has no IPv6, so this one ran only in CI.
- `loss_workload_completes_over_ipv6_in_memory`, `..._over_ipv4_in_memory`, `..._over_ipv6_on_a_veth_pair`, `..._over_ipv4_on_a_veth_pair`: `fps_tcp::workload::loss_transfer` (TRN-22) runs unchanged on the datapath, which `DatapathStack` in the test makes a `TcpStack`. A veth end that an AF_XDP socket owns sends around the queueing disciplines, so `netem` cannot impair it (TRN-26): each arm is wrapped in a `LossyQueue` that drops 2 percent of the received frames from a seeded generator. The run must confirm every byte, the drops must be counted, and the stacks must receive more frames than the data needs, which means they sent segments again.

Findings:

- A connection grows by 24 bytes and a connection table entry by 28, because `Tuple` and `Conn` hold two `IpAddr` of 17 bytes where they held two `u32`. The memory budget test of `Conn` went from 176 to 200 bytes. Per socket this is below the noise of the buffers, but the million socket rows of TRN-20 will read slightly higher. An IPv4 only build could keep the old size with a compact key; not done.
- An IPv6 frame from the kernel carries a traffic class that no checksum covers, so a bit flip test must skip those bits.
- The own stack still sends no neighbor solicitation and no ARP request: neighbors come from the pools, so the tests seed them through `Pools` and the kernel resolves the stack, not the reverse. Next hop resolution for a peer outside the pools is TRN-35.
- Over IPv6 the UDP layer does not reassemble, and the stack does not read ICMPv6 (no packet too big, no destination unreachable, no echo). Extension headers are not parsed: a frame with one is `Ipv6Other` and dropped.
- The splitter had to claim ND solicitations before the hook, because the `Responder` already answers them with the MAC address of the stack; a test compares the advertisement with the source MAC of a SYN.

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): the `afxdp` job runs `cargo test -p fps-backend-afxdp` only. Add a step for the datapath tests (the TRN-29 note added the dns step; this extends it with the loss tests and IPv6) and add `engine/fps-udp-own/**` to both path filters if it is not there yet. The step runs the whole file, so it covers the dns and loss tests over both families:

  ```yaml
      - name: dns scenarios and loss workload over the user space datapath
        run: cargo test -p fps-datapath --test dns_scenarios -- --nocapture
        env:
          FPS_REQUIRE_AFXDP: "1"
          FPS_DNS_RESULTS: ${{ runner.temp }}/dns
  ```

  The hosted runner needs IPv6 in a new namespace for the kernel server test (`ip -n NS addr add fd00:2::1/64 dev dnsb nodad`); Ubuntu runners have it. The `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`) runs the veth tests too, because `CI=true` turns a skip into a failure, so the acceptance is covered without the step.
- Testing page: `cargo test -p fps-datapath --test dns_scenarios` now runs the dns scenarios and the loss workload over IPv4 and IPv6, in memory and on the veth pair as root (`sudo -n` otherwise). `FPS_LOSS_PPM` (20,000, frames lost per million) and `FPS_LOSS_KIB` (512) set the loss run, and `FPS_DNS_RESULTS` receives `loss-veth.txt` and `loss-veth6.txt` next to the dns files. A kernel without IPv6 (some sandboxes) cannot run the kernel server test over IPv6, and it fails there under `CI=true`.
- Module development (`Module-Development.md`, "Watch out for"): replace the TRN-29 entry about large UDP datagrams with this wording. **A UDP flow that sends more than 1,472 bytes (IPv4) or 1,452 bytes (IPv6) in one datagram is not heard on the AF_XDP backend.** The user space UDP layer fragments large datagrams on send and does not reassemble received fragments, so a peer that fragments is dropped and counted (`rx_fragments`); keep the datagrams of a module at or below the MTU minus the IP and UDP headers. Package: TRN-29, TRN-30.
- `Cargo.lock` changed: `fps-hosts` is a dev-dependency of `fps-udp-own` and `fps-tcp` of `fps-datapath` (the loss workload of the harness runs on the datapath). No root `Cargo.toml` edit was needed.
- API gaps, not worked around (these belong to packages that own the paths):
  1. `fps-tcp`: `LossyOwn` and the pair of `OwnStack` use IPv4 pools only (`Pools::pair`). A flag for IPv6 pools in `OwnConfig` or the CLI (`--own-pool` takes an IPv4 prefix) belongs to the harness owner, and the loss workload of the CLI does not run over IPv6 until it exists. The test of `fps-datapath` shows what the adapter needs.
  2. `fps-agent`: the agent wiring of AGT-24 passes `HostPoolSlice` values with IPv4 prefixes to the datapath; an IPv6 pool of the test configuration reaches `Pools` through `HostSlice` unchanged, but `slice_of` and the host selection need a run with IPv6 pools to confirm (not done here, outside the paths).
  3. `fps-tcp-own`: `OwnSession` has no `local_addr` and `peer_addr` (TRN-27 note), so an accepted IPv6 session does not tell the client host either.
  4. `fps-hosts`: the neighbor table for the next hop of a peer outside the pools, and sending neighbor solicitations and router solicitations, are TRN-35.
- Implementation Plan / sidebar: nothing.

## [2026-11-18] plan | TRN-28 merged, its captures scored in CI

The coordinator merged TRN-28 in PR #657 after all of CI passed and Jev scored every rule below 0.1: the own stack writes the SYN and SYN-ACK of the Windows 11, Linux 6 and macOS 14 profiles of [Transport](../Transport.md), with their TTL, MSS, SYN window, window scale, offered options, and option order. Follow-up item 7 of decision record [0014](../../decisions/0014-user-space-tcp-stack.md) is done for those fields; the profile table has no initial window, so no profile sets one.

From the Shared page notes of TRN-28, the coordinator added the `own-profiles` job to `trn.yml` with the script `tools/ci/own-profiles.sh`. It writes one capture per profile and scores each with the realism runner as its own profile, which must pass the transport behavior check, and as the next profile, which must fail. All six verdicts came out as expected in the coordinator sandbox. AGT-25 now also maps the `os_profile` of each host pool to the profile of the own stack for each side.

### Shared page notes

Applied by the coordinator in the same pull request: [Testing](../Testing.md), `.github/workflows/trn.yml`, `tools/ci/own-profiles.sh`, and the catalog entry AGT-25.

## [2026-11-18] ingest | ENG-31 a transport seam in the runtime

ENG-31 puts a `Transport` trait between the workers of `fps-runtime` and the network, so a run can open its sessions on something other than kernel sockets. It edits only `engine/fps-runtime/`, its handoff, this entry, `Engine.md`, and the mechanical `transport: None` line of the `WorkerConfig` literals in `engine/fps-agent/src/assemble.rs` and `engine/fps-agent/src/udp.rs`. It does not wire the datapath into the agent (AGT-25).

- `fps_runtime::transport` (new, public) holds the trait `Transport` with `connect`, `listen`, `connect_datagram`, and `listen_datagram`, the accept side `StreamListener` and `DatagramListener`, and the session types `StreamSession` and `DatagramSession`. A session boxes a `SessionIo` or a `DatagramIo` and carries its two addresses, which the capture tap and the instances read. The trait is not at the root of the crate, where `fps_runtime::Transport` already is the TCP or UDP enum of the extension host.
- `fps_runtime::KernelTransport` (new, `kernel.rs`) is the kernel implementation. TCP goes through `Connector` and `KernelListener`, client UDP through `Connector::connect_datagram`, and the UDP listener is the port reader that `datagram.rs` held before (one socket, one session per peer, replies from the shared socket), moved behind the trait without a change of behavior.
- `WorkerConfig::transport` is an `Option<Arc<dyn Transport>>`. `None` builds the kernel transport from `ClientConfig::connect` or `ServerConfig::config`, so the kernel path is as before. The workers, the data ports, the datagram ports, the instances, and `ClientOpener` no longer name a kernel type.
- A server worker listens once for each port with all its addresses of that port, and once for each address of port 0. `listen_addrs` keeps the order of the configuration.
- `RuntimeError::Listen` now holds an `io::Error` in place of a `BackendError`; the kernel keeps its `BackendError` as the cause, so the message chain is unchanged. `ClientOpener::new` takes `&dyn Transport` in place of `&Connector`. Nothing outside the crate used either.

Evidence: `tests/transport.rs` runs a client and a server worker over `FakeNet`, a transport in memory that opens no socket: one listen call for two hosts of one port, `listen_addrs` in configuration order with the port that the fake chose for port 0, 20 `web_get` sessions from hosts that no interface has with equal client and server byte counts, and a refused listen that fails the start with the error of the transport. The existing runtime and agent tests pass over the kernel transport. They changed only by one `transport: None` line in each `WorkerConfig` literal and by the constructor argument of the unit tests of `DataPorts`, `DatagramPorts`, and `ClientOpener`.

Findings:

- **The datapath cannot serve two server workers of one port through `Transport::listen` alone.** `Datapath::listen(port)` serves a port once for the life of the datapath, and the agent starts one server worker per plan worker, each with its slice of the server hosts on the same port (`assemble.rs`). AGT-25 therefore needs a `Transport` of its own for the datapath that listens once for each port, shares the `Listener` among the workers (or hands each accepted session to the worker whose host range holds `session.local_addr()`), and keeps a port that a data port listened on before. The data ports of the instances (`data_ports.rs`) bind a port when a waiter comes and release it when the last waiter leaves, and a second bind of the port fails on the datapath, so the datapath transport has to keep such a listener open for the life of the run, or AGT-25 leaves non entry TCP flows to the kernel.
- **UDP servers listen one address per call.** `KernelTransport::listen_datagram` takes exactly one address, and the runtime calls it so. The datapath serves `listen_udp(port)` for all server hosts, so its transport also has to sort sessions by `local_addr()` to the address that a worker or a flow accepts on. `DatagramPorts` keys its ports by address, so a session of another host of the port would not meet its waiter until that is done.
- `Transport::connect_datagram` is synchronous and `connect` is a boxed future, as `Connector::connect_udp` and `Connector::connect` are.

### Shared page notes

- Transport page, section "Backend selection": no change. The note of the AGT-24 entry about the paragraph "Nothing carries TCP over AF_XDP before TRN-12" stands; after AGT-25 it should say that the agent passes the datapath through `fps_runtime::transport::Transport`.
- Implementation Plan and sidebar: nothing.
- Testing page: nothing new. `tests/transport.rs` runs in the `rust` job with the other runtime tests and needs no root and no network.
- Module development: nothing changes for module authors.
- `Cargo.lock` does not change. No root `Cargo.toml` edit.

## [2026-11-18] ingest | TRN-33 the own stack API that the datapath needs

TRN-33 closes the `fps-tcp-own` gaps that TRN-27, TRN-29, and TRN-30 worked around, and moves the datapath onto the new calls. It edits `engine/fps-tcp-own/`, `engine/fps-udp-own/` (nothing to change there, see below), `engine/fps-datapath/`, its handoff, this entry, and `Transport.md`. It also changes one line in each of two test files outside its paths, which call `Listener::accept` (see the first shared page note).

- `fps-tcp-own`: `OwnSession::local_addr()` and `peer_addr()` return `io::Result<SocketAddr>` as `KernelStream` does (`NotConnected` after `abort`). `OwnStack::unlisten(port)` frees a port as closing a listening socket does: connections in the backlog (handshaking, or established and not accepted) are reset, a task in `accept` fails with `InvalidInput`, accepted sessions keep running, and the port can be listened on again. `Pools::tables()` returns `Tables { client, server }`, the neighbor table of each side from one ledger, and `Pools::stations()` is built from it. `Host::unlisten` and `Host::addrs` carry the two calls.
- `fps-datapath`: `Listener::accept` returns `(DatapathSession, SocketAddr)` like `KernelListener::accept`. Dropping a `Listener` calls `unlisten` on every lane. `Datapath::listen` undoes the lanes that already listen when a later lane fails. `responders` builds its ARP and ND responders from `Pools::tables`, so the MAC addresses of the replies and of the frames of the stack have one source. The UDP arms take their stations from `Pools::stations`, which is built from the same tables, so `fps-udp-own` needed no change.
- The optional fourth item (`OwnStack::input(side, frame)` and `take_tx(side)`) is not done. It changes how the stack is driven and is not small.

Tests: `fps-tcp-own` `tests/api.rs` (6 tests: addresses over IPv4, IPv6, and several hosts, distinct peers, `unlisten` and listening again, a refused connect after `unlisten`, queued connections reset and a waiting accept failed with accepted sessions kept), `tests/own.rs` `unlisten_resets_a_handshake_that_is_not_finished`, and three unit tests in `pools.rs` (distinct MACs, stations equal tables for IPv4, IPv6, and a tagged link, repeatable). `fps-datapath` `tests/listener.rs` (3 tests: the peer and both ends of a session, a port free again after the listener is dropped for three rounds on two lanes, a second listener fails without taking the port). The test that pinned the ARP reply against the MAC of a SYN (`arp_replies_carry_the_mac_that_the_stack_uses`) is replaced by `arp_replies_carry_the_mac_of_the_neighbor_table`, and the neighbor discovery test reads the expected MAC from `Pools::tables` the same way, so no test compares two tables that were built twice.

Findings:

- A listener that is dropped while connections wait in its backlog must reset them. Without the reset a connection that finished its handshake after the listener left is established and never accepted, and its slot is never freed (`passive_open` stops adding to a missing listener, but the ACK still completes the handshake). `Host::unlisten` finds them by the `O_BACKLOG` flag, which is set from the SYN until the accept, and aborts each one. It walks the connection table once, so `unlisten` costs a pass over the sockets of the host; a datapath that listens and unlistens often at a million sockets would want an index of the backlog per port.
- `Listener::accept` changed its type, so any caller outside the crate has to change one line. The callers in this repository are in `engine/fps-agent/tests/afxdp_veth.rs` and `engine/fps-backend-afxdp/tests/datapath_veth.rs`, and both got the mechanical edit `let (mut session, _peer) = ...` to keep the workspace building.

### Shared page notes

- Paths outside the package: two one line edits (the tuple pattern at the call of `Listener::accept`) in `engine/fps-agent/tests/afxdp_veth.rs` and `engine/fps-backend-afxdp/tests/datapath_veth.rs`. A branch that changes either file (AGT-25 touches the agent) may meet a trivial conflict there; the resolution is the same pattern. AGT-25 can use the peer from `Listener::accept` and `OwnSession::local_addr` directly.
- Workflow (coordinator file `.github/workflows/trn.yml`): nothing new. `fps-datapath` and `fps-tcp-own` tests need no root for the new tests, and the `rust` job runs them.
- Testing page: `cargo test -p fps-tcp-own --test api` and `cargo test -p fps-datapath --test listener` need no root.
- Module development (`Module-Development.md`, "Watch out for"): not affected, this package changes no module interface.
- `Cargo.lock`: unchanged.
- Implementation Plan / sidebar: nothing.
- API gaps, not worked around: `OwnStack::input` and `take_tx` per side (item 4 of the TRN-27 notes). The `fps-tcp` harness (`engine/fps-tcp`, owner TRN-34 and the harness package) still builds its own pair from `Pools::pair`; it needs no change for this package.

## [2026-11-18] ingest | AGT-25 the agent runs its workers on the datapath

AGT-25 runs the TCP and UDP workers of a forced AF_XDP run on the datapath of TRN-27 through the `Transport` of ENG-31, and removes the `Unimplemented` that AGT-24 left in `Prepared::start_on`. It edits only `engine/fps-agent/`, its handoff, this entry, and `Agent.md`. It changes no other crate and no workflow.

- `fps_agent::transport::DatapathTransport` (new) implements `fps_runtime::transport::Transport` over `Datapath::connector` (`connect`, `connect_udp`) and `Datapath::listen` and `listen_udp`. The datapath serves a port once for all server hosts, and the agent starts one server worker per plan worker and mix entry on the same port, so the transport listens once for each port and routes each accepted session to the `listen` call whose addresses hold `session.local_addr()`. A session for a host that no call holds, or whose queue is full (1024), is reset (TCP) or dropped (UDP). Two calls for one host of one port fail with `AddrInUse`.
- The transport owns a Tokio runtime on a thread of its own (the hub), because `Datapath::listen` spawns its accept tasks on the runtime of its caller and a worker runtime ends with its worker. The hub keeps one datapath listener for each port for the whole run: a port that a worker asked for by number stays open until the run ends, so the data ports of the instances (which bind when a waiter comes and release when the last one leaves) bind again at once, and a connection that arrives while nobody listens is reset by the hub. Nothing is left to the kernel. A listen on port 0 takes a port of the transport's choice (32768 to 60767) that closes with its call, so a long run with media ports does not collect listeners.
- `Prepared::start_on` sets the transport on every TCP and UDP worker of an AF_XDP run. `Active` owns the started backend and `Active::finish` stops it after the workers ended, so `Finished::lanes` and `RunSummary::lanes` carry the report of each lane, and the standalone mode logs `fps-agent: datapath lane N tcp frames .. udp datagrams sent .. delivered .. accepted ..`. A start that fails stops the backend before it returns.
- The UDP workers of `src/udp.rs` open their sessions through the transport when their `WorkerConfig::transport` is set (a client `connect_datagram`, a server `listen_datagram` for each address of its host range) and keep their kernel sockets and kernel listeners otherwise, so the kernel path is unchanged. The source host and the server host of a UDP connect without host come from the pools as before (`udp::source_addr`, the server pool slice of the worker).
- The `os_profile` of the client pool and of the server pool become `OwnConfig::client_os_profile` and `server_os_profile` through `OsProfile::builtin` (TRN-28), one profile for each side. An empty name leaves the side without a profile, and an unknown name is a plan error at `prepare` (`check_af_xdp`), before a queue binds.
- `assemble` no longer refuses a plan with a UDP flow on AF_XDP. IPv6 and DHCP are still refused with the package that adds them.
- `backend::start_on_queues` starts the same datapath on queues that the caller opened (`start_af_xdp` and it share `launch`), so the wiring is tested on in memory links without root. `AfXdpBackend` holds the datapath in an `Arc` and has `transport()`.

Evidence. `tests/afxdp_veth.rs` is the acceptance test. The helper keeps both mix entries of the example plan on two plan workers (a client slice and a server host each, so two server workers listen on 8080 and two on 53), gives the pools the profiles `windows11` and `linux6`, and runs the standalone `run` for 3 seconds on the veth pair. Sandbox run (root, kernel 6.18, debug build, 4 s): 87 client and 87 server sessions attempted, succeeded, none failed (http1 63, dns 24), verdict pass, and the lane report shows 1900 TCP frames and 48 UDP datagrams sent, 48 delivered, 24 accepted through the AF_XDP queues. The test asserts the counts of both modules on both sides and the lane counters. New tests without root: `tests/datapath_transport.rs` (8 tests on the datapath over `frame_pair`: routing by `local_addr` for TCP and UDP, one listener for two workers, a host listened on twice, the port that stays open, port 0, the reset of a session for an unheld host, shutdown), `tests/datapath_run.rs` (3 tests: the example plan through the agent over in memory links with every session passing and the lane counters checked, an unknown profile refused at `prepare`, `Active::abort` closing the transport), 5 unit tests in `src/transport.rs` for the routing without a datapath, and 3 in `src/backend.rs` (the profile of each side, the unknown profile, `start_on_queues`). `cargo clippy -p fps-agent --all-targets -- -D warnings` is clean.

Findings:

- A connection that the hub resets can fail the `connect` of the client with `ConnectionReset` or its first read, depending on which frame the client stack handles first. Both are failed sessions with a reset reason, as on the kernel when a listener closes right after `accept`.
- `OwnStats::sockets_open` is not zero when a run ends (48 in the in memory test), most likely because sockets in TIME_WAIT stay in the table of the stack, so a test cannot use it to check that every session closed.
- The agent still starts one lane (queue 0 of each port), and the plan has no field for the queue count of a port. With several lanes a client host and its server host must sit in one lane (`Connector` answers `UnknownDestination` otherwise), and the host ranges of the plan workers do not follow lanes, so the package that adds lanes has to check that.
- A UDP listen on port 0 and the data ports of a scenario instance over the datapath (the `sip_rtp` call scenarios) are covered by the transport tests only. No plan runs them on AF_XDP yet. The coordinator may want a realism or smoke run of `sip_rtp` on the datapath before TRN-31.

### Shared page notes

- Transport page, section "Backend selection", the paragraph that starts "Nothing carries TCP over AF_XDP before TRN-12" (AGT-24 gave the text): the agent now passes the datapath to the workers through `fps_runtime::transport::Transport`. Add this sentence at its end: "A forced AF_XDP run runs the http1 and dns modules on the datapath through the agent (AGT-25): the agent gives every worker `fps_agent::transport::DatapathTransport`, which listens once for each port on the datapath and routes the accepted sessions by their local address to the server worker that holds the host, and it maps the `os_profile` of each host pool to the OS profile of its side in the own stack."
- Testing page: `cargo test -p fps-agent --test datapath_transport --test datapath_run` need no root and run in the `rust` job. `afxdp_veth` already runs in the `afxdp` job of `trn.yml` and in the `rust` job, and it now runs the http1 and dns modules through the agent for 3 seconds.
- Workflow: no change. `trn.yml` already lists `engine/fps-agent/**` in both path filters and runs `afxdp_veth` in the `afxdp` job.
- `Cargo.lock`: unchanged. No root `Cargo.toml` edit.
- Module development: nothing changes for module authors.
- Implementation Plan / sidebar: nothing. TRN-12 and TRN-31 can now run the http1 module through the agent on AF_XDP.

## [2026-11-18] ingest | TRN-35 the own stacks resolve their next hop

TRN-35 gives the user space datapath a neighbor cache: it sends ARP requests (IPv4) and neighbor solicitations (IPv6) for the next hop of the frames of the stack, holds the frames while it waits, repeats the request, ages the entries, and counts what it does. A peer behind a router is reached with no neighbor entry configured. It edits `engine/fps-datapath/`, `engine/fps-tcp-own/` (a marker MAC address and one setting; `engine/fps-udp-own/` needed no change), its handoff, this entry, and `Transport.md`.

- `fps-tcp-own`: `NEXT_HOP_MAC` (a locally administered address that no pool hands out), `Station::defer_peers()`, and `OwnConfig::resolve_next_hop`. A station with deferred peers answers the marker for every peer, in the table or not, so a connect or an incoming SYN no longer needs a neighbor entry, and the frames leave with the marker as their Ethernet destination. Off by default, so every existing user of the stack is unchanged.
- `fps-datapath`: `neighbor.rs` with `NeighborConfig`, `Route`, and the cache; `Splitter::with_next_hop`; `DatapathConfig::neighbors` (`None` by default). The splitter replaces the marker on every frame that leaves, TCP and UDP alike. A frame to a known next hop goes at once, an unknown one is held and a request goes out from the host that sends (with the VLAN tag of the port), the request is repeated every second, 3 requests in all, and then the held frames are dropped and the next hop is left alone for 3 seconds. The answers that the cache reads are ARP replies and requests from the next hop and neighbor advertisements with hop limit 255 and a good checksum; entries are created only for frames of the stack, and an entry lives 60 seconds and is then asked for again. The hold is bounded per next hop (32), in all (1,024), and the table (65,536). `Connector::connect` takes a destination that no pool serves when the datapath resolves, because the peer is behind a router.
- Where the gateway comes from: `HostPool::gateway()` of the pool of each arm (`Route::of`), which the plan gives for each host pool. A pool without a gateway asks for the destination itself. Nothing is invented: a DHCP pool has no prefix and no gateway, and the lease router of HST-04 is not read because the datapath runs no DHCP yet (see the gaps).
- Counters in `FrameCounters`: `neighbor_requests`, `neighbor_answers`, `neighbor_resolved`, `neighbor_failed`, `neighbor_refreshed`, `neighbor_expired`, `neighbor_held`, `neighbor_released`, `neighbor_dropped`, `neighbor_table_full`, and the gauge `neighbor_entries`.

Tests: 11 unit tests in `neighbor.rs`, 9 in `tests/next_hop.rs` (no root: the splitter against a hand played neighbor, and a whole datapath with a router thread between the arms, TCP echo over IPv4, IPv6, and a VLAN, and a gateway that never answers), 1 in `net_tests.rs`, and the acceptance test `tests/router.rs` with four scenarios on veth pairs in three namespaces (own stack as client and as server, IPv4 and IPv6, 256 KiB echo checked byte by byte, kernel router with forwarding, kernel socket peer, no neighbor entry anywhere). The IPv4 scenarios ran in the sandbox with one request, one resolution, no failure, and one held frame released. The sandbox kernel has no IPv6, so the two IPv6 scenarios could not run there; they run in CI, and `CI=true` turns a skip into a failure.

Findings:

- A kernel router learns the own host from the ARP request or the neighbor solicitation of the own stack (the kernel creates a neighbor entry for a sender that asks for one of its addresses), so with the own stack as client the splitter answers nothing from the router. With the own stack as server the router asks and the splitter answers (`arp_replied` and `nd_replied`).
- The splitter must not hold a frame that follows frames that the queue refused: the stack offers the refused ones again, and a frame held at the first offer would be held twice. `send_batch` sends the frames in runs and lets the cache decide about a frame only after the frames in front of it are on the queue (a test pins this with a queue of depth 2).
- A held frame counts as taken: `send_batch` returns it in the count, and the stack drops it from its queue. Its fate (released, dropped when the hold overflows, dropped when the resolution fails) is in `neighbor_released` and `neighbor_dropped`. TCP sends it again when it is lost, as it does for any other loss.
- In this mode the UDP layer sends its replies to the next hop and not to the source MAC of the frame that it answers, as it did when the neighbor came from a table. A peer behind a router gets its answer through the router, which is what an IP host does.
- A helper that writes its answer and then stops the datapath cuts the transfer short, because `write_all` and `shutdown` return when the data is in the send buffer. The first CI run of the router test failed once for this (own server over IPv4: the kernel client timed out waiting for the echo). The own server now reads to the end of the stream, which returns when the kernel client has read everything and closed. Any test that stops a datapath right after a write has the same trap.
- The cost per frame in this mode is one parse of the addresses and one hash lookup of the next hop. It is off by default and has not been measured on the veth benchmark of TRN-27.

Gaps, not worked around:

1. `fps-agent` (`backend.rs`, AGT-25) builds its `DatapathConfig` from the own stack settings and leaves `neighbors` at `None`, so an agent run keeps reading peers from the pools. A follow up sets `neighbors: Some(NeighborConfig::default())` when the plan's host pools carry a gateway.
2. DHCP pools: the lease router (`LeaseTable::router_of`) is the gateway of a leased host. It becomes available when the DHCP hook is wired into the datapath; then `Route` can be built from the lease and not from the pool.
3. No reachability probing and no ICMP redirects: an entry is trusted for its lifetime. A gateway that changes its MAC address inside it is found when it sends a request of its own or when the entry ages out.

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): the router test runs in the `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`, root), so the acceptance is covered without a change. To run it in the `afxdp` job too and to start that job when only the datapath changes, add this step after the datapath steps, and add `engine/fps-datapath/**`, `engine/fps-tcp-own/**`, and `engine/fps-udp-own/**` to both path filters if they are not there yet:

  ```yaml
      - name: next hop resolution behind a namespace router
        run: cargo test -p fps-datapath --test router -- --nocapture
        env:
          FPS_REQUIRE_AFXDP: "1"
          FPS_ROUTER_RESULTS: ${{ runner.temp }}/router
  ```

  The test needs `ip` and `sysctl` (both are on the hosted Ubuntu runner) and IPv6 in new namespaces (the runner has it). No apt package is installed.
- Testing page: `cargo test -p fps-datapath --test next_hop` needs no root. `cargo test -p fps-datapath --test router` needs root (it re-runs through `sudo -n`), `ip`, `sysctl`, and AF_XDP; `FPS_REQUIRE_AFXDP=1` or `CI=true` turns every skip into a failure, `FPS_ROUTER_KIB` (256) sets the echo size, and `FPS_ROUTER_RESULTS` receives `router-<scenario>.txt`. A kernel without IPv6 skips the two IPv6 scenarios outside CI.
- Module development (`Module-Development.md`, "Watch out for"): not affected. A module sees no new field; a host pool gateway already exists in the plan.
- `Cargo.lock`: unchanged. No new dependency, and no root `Cargo.toml` edit.
- Implementation Plan / sidebar: nothing.
- Transport page: this package added "Next hop resolution in the datapath (TRN-35)" and changed two statements of the TRN-30 section that said the stack sends no neighbor solicitation.

## [2026-11-18] ingest | AGT-26 the agent resolves next hops on the datapath

AGT-26 turns the neighbor resolution of the datapath (TRN-35) on in the agent. It edits only `engine/fps-agent/`, its handoff, this entry, and `Agent.md`. It changes no other crate, no workflow, and not `Cargo.lock`.

- `backend::datapath_config` (new) builds the `DatapathConfig` of a lane. When the host pool of either arm carries a gateway (`HostPool::gateway()` of the parsed pool), `neighbors` is `Some(NeighborConfig::default())` and `OwnConfig::resolve_next_hop` is true. Otherwise both stay off and the stack reads its peers from the pools as before. The datapath sets `resolve_next_hop` itself when `neighbors` is set, so the agent only states it for the same sides. The switch is one for both arms; the datapath picks the gateway of each arm from the pool of that arm and asks for the destination itself on an arm whose pool has no gateway.
- DHCP pools: the gap is recorded, not built. `fps-datapath` classifies DHCP frames (`Class::Dhcp`) and answers `Unsupported` for them, and nothing plugs a DHCP hook in, so the agent keeps refusing a DHCP pool on AF_XDP (`layout`). `LeaseTable::router_of` is therefore not read. Once the hook is wired, the next hop of a leased host comes from the lease and the agent has to build the `Route` of that arm from it (a follow up of HST-04 on the datapath).

Evidence. Unit tests on fake hosts (`backend::tests`, no root): the switch for no gateway, one on either pool, and both; and a datapath on in memory links whose client pool has a gateway, where a connect to an address that no pool serves makes the client arm send an ARP request (`neighbor_requests >= 1`, none on the server arm). The acceptance test is `tests/afxdp_router.rs` (root): the agent runs the http1 and dns entries of the example plan for 3 seconds with the client pool on 10.0.0.0/24 (gateway 10.0.0.1) and the server pool on 10.0.1.0/24 (gateway 10.0.1.1), the arms on veth ends `oa` and `ob` in one namespace and a kernel router with forwarding and an empty neighbor table on the other ends. Sandbox run (root, kernel 6.18, debug build, 3.8 s): http1 63 and dns 24 sessions, all passed on both sides, none failed; each arm sent 1 request, got its answer, resolved once, held and released 1 frame, dropped none, failed none, and held only the gateway as an entry; the router held the hosts of both pools afterwards.

Findings:

- The peer of a plan run is always an own stack host: a worker connects to a host of the server pool, and the module on the far side is the one of the plan. A kernel socket as the peer therefore cannot be a plan peer, and the acceptance is shown with the own stack on both arms and the kernel as the router. The kernel socket peer is the router test of TRN-35 (`fps-datapath/tests/router.rs`), which drives the same cache.
- Without the change, the same plan most likely passes too (not run): the pools hold the MAC address of every host, so the frames go straight to the other arm's host and never touch the router. The test therefore asserts the neighbor counters (a request, an answer, a resolution on each arm) and that the router learned the hosts, which only happens when the frames pass through it. A test of a gateway layout that checks the sessions only proves nothing.
- No transmit checksum offload change was needed here: every TCP endpoint is the own stack, which writes complete checksums, and the router only forwards. (A kernel TCP peer needs the offload off on its veth end, see TRN-26 and TRN-35.)

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): the new test runs in the `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`, root). To run it in the `afxdp` job too, add this step after the `AF_XDP backend of the agent` step (the path filters already hold `engine/fps-agent/**`):

  ```yaml
      - name: agent next hop resolution behind a namespace router
        run: cargo test -p fps-agent --test afxdp_router -- --nocapture
        env:
          FPS_REQUIRE_AFXDP: "1"
          FPS_ROUTER_RESULTS: ${{ runner.temp }}/agent-router
  ```

  It needs `ip` and `sysctl` (both on the hosted runner) and no apt package.
- Testing page: `cargo test -p fps-agent --lib backend::` needs no root. `cargo test -p fps-agent --test afxdp_router` needs root (it re-runs through `sudo -n`), `ip`, `sysctl`, and AF_XDP; `FPS_REQUIRE_AFXDP=1` or `CI=true` turns every skip into a failure, and `FPS_ROUTER_RESULTS` receives `agent-router.txt`.
- Transport page, section "Backend selection": after the sentence about the `os_profile` of each host pool, add: "When a host pool of the plan carries a gateway, the agent turns on the neighbor resolution of the datapath, so the peers behind that gateway need no neighbor entry (AGT-26)."
- `Cargo.lock`: unchanged. Module development: nothing changes for module authors. Implementation Plan and sidebar: nothing.

## [2026-11-18] ingest | TRN-12 user space TCP over AF_XDP, end to end

TRN-12 runs the http1 module through the agent on the AF_XDP backend and scores the capture with the realism runner. It edits only `engine/fps-datapath/realism/` (new), `engine/fps-datapath/results/sandbox-2vcpu-trn12/` (new), `docs/handoff/TRN-12.md`, this entry, and the Transport page. It changes no Rust code: the end to end run found nothing to fix in `engine/fps-backend-afxdp/` or `engine/fps-datapath/`, and one gap in the agent (the TLS key log of a standalone run), which lies outside the paths and is described below with its exact change.

- `engine/fps-datapath/realism/http1-afxdp.sh AGENT_BINARY OUTPUT_DIR` (root) is the run. `make_plan.py` turns the ten scenarios of `modules/http1` into one plan with the backend `BACKEND_AF_XDP` and ten mix entries (the plain scenarios on the ports 8080 to 8085, because two mix entries cannot listen on one port of one server host, and the https scenarios on 8443 to 8446 as their manifests say), stages the module tree that the plan digests, and writes the labels from `modules/http1/fixtures/expected.yaml` with the plain ports. The script builds a wire for the capture, runs `fps-agent run` in it, converts the capture to pcapng, and scores it with `realism score` and `realism decrypted`.
- The wire: the agent needs both arms of the datapath in one process, so the agent namespace holds the veth ends `dpc` and `dps`, and their peers `wc` and `ws` sit in a second namespace behind a bridge. AF_XDP takes the frames of `dpc` and `dps` before any tap (a capture on either end sees nothing), so `tcpdump` on `wc` records both directions, as the capture on the router's client arm does in the kernel run. The `client` and `server` namespaces of `tests/harness/netns.sh` cannot carry this run: the agent starts AF_XDP only with `--side both`, and a run through the harness router needs next hop resolution in the agent (TRN-35 and AGT-26).
- The score is the score of the kernel run: conformance (nDPI, at least 99 percent), parser errors (tshark; Zeek in CI), and encryption (decryption of every sampled https session and the JA4 of the four browser profiles), then the HTTP inside TLS on the decrypted view. Without the TLS secrets the capture cannot be decrypted, so the script leaves the `tls` section out of the labels when the agent has no `run --keylog`, and prints a notice.
- `test_make_plan.py` (4 tests, no root) checks the plan, the digest of the staged tree, and the labels.

Evidence (sandbox, 2 vCPU, root, kernel 6.18, debug build, `engine/fps-datapath/results/sandbox-2vcpu-trn12/`):

- With the stock agent: 199 client and 199 server sessions attempted and succeeded, none failed, about 3,300 frames through the lane, both ports `XDP_MODE_NATIVE` in copy mode. Conformance and parser errors pass; the encryption check fails with "the capture holds no embedded keys" while JA4 matches 68 of 68 sessions. A run with `FPS_AFXDP_SESSIONS=100` (1,027 sessions, 24 seconds) passed the same checks.
- With the agent change below (built in a scratch copy outside the repository): conformance, parser errors, and encryption pass, 68 of 68 TLS sessions decrypt with matching JA4, and `realism decrypted` classifies the view as HTTP 68 of 68 with no parser error. The result files are from this run.
- Not verified here: the Zeek parser (not installed in the sandbox) and the hosted runner. The coordinator's job runs both.

Findings:

- A standalone `fps-agent run` never exports the TLS secrets of its run: `KeyTap` keeps lines only while a capture that the controller started asks for them. A realism run of a module with https scenarios through a standalone agent on any backend therefore cannot decrypt. The change below adds `run --keylog FILE`.
- The own stack numbers its client ports upward from 10000, so every 5-tuple of the capture is unique and the capture has no reused port for Zeek to report (the kernel fixture peer needs its own port allocation for that, MOD-21).
- The ten mix entries share one server host and listen at once, which the hub of AGT-25 serves (one datapath listener for each port, sessions routed by local address).

### Shared page notes

**Agent change (outside the paths of TRN-12; an AGT package or the coordinator applies it).** `fps-agent run --keylog FILE` writes the TLS secrets of the run in the NSS key log format. The diff applies to `engine/fps-agent/` at `origin/main` (1e724cb) and was built and run in a scratch copy. It needs a test (`tests/standalone.rs` can run an https scenario with `keylog` set and check that the file holds `CLIENT_TRAFFIC_SECRET_0` lines) and a line in `docs/wiki/Agent.md` for the `run` command. The script starts using the flag by itself, because it looks for `--keylog` in the output of `run --help`.

```diff
--- engine/fps-agent/src/run.rs
+++ engine/fps-agent/src/run.rs
@@ -66,6 +66,10 @@
     /// What the agent requires of the module signatures. The default asks for
     /// none.
     pub policy: ModulePolicy,
+    /// A file that receives the TLS secrets of the run in the NSS key log
+    /// format, so that a capture of the run can be decrypted. The default is
+    /// none, and the secrets then stay in memory.
+    pub keylog: Option<PathBuf>,
 }
 
 impl RunOptions {
@@ -79,6 +83,7 @@
             interval: Duration::from_secs(1),
             linger: Duration::from_secs(5),
             policy: ModulePolicy::default(),
+            keylog: None,
         }
     }
 }
@@ -750,7 +755,11 @@
     log: &mut dyn Write,
 ) -> Result<RunSummary, RunError> {
     let plan = Plan::load(&opts.plan)?;
-    let prepared = prepare(plan, &opts.modules, opts.sides, &opts.policy)?;
+    let keys = KeyTap::new();
+    if opts.keylog.is_some() {
+        keys.begin();
+    }
+    let prepared = prepare_with(plan, &opts.modules, opts.sides, &opts.policy, &keys)?;
     for warning in prepared.warnings() {
         writeln!(log, "fps-agent: warning: {warning}")?;
     }
@@ -795,6 +804,17 @@
     }
     let phase_end = active.phase_at(active.elapsed());
     let finished = active.finish(SERVER_RAMP_DOWN)?;
+    if let Some(path) = &opts.keylog {
+        let lines = keys.end();
+        std::fs::write(path, &lines.text)?;
+        writeln!(
+            log,
+            "fps-agent: wrote {} bytes of TLS secrets to {}{}",
+            lines.text.len(),
+            path.display(),
+            if lines.truncated { " (truncated)" } else { "" }
+        )?;
+    }
     printer.line(&finished.shown, phase_end, true)?;
     let lines = printer.sequence;
 
--- engine/fps-agent/src/main.rs
+++ engine/fps-agent/src/main.rs
@@ -41,7 +41,7 @@
 use fps_backend_afxdp::BackendKind;
 
 const USAGE: &str = "usage: fps-agent capabilities [--root DIR]
-       fps-agent run --plan FILE --modules DIR [--side both|client|server] [--linger SECONDS] [--module-trust-store FILE] [--dev-modules]
+       fps-agent run --plan FILE --modules DIR [--side both|client|server] [--linger SECONDS] [--keylog FILE] [--module-trust-store FILE] [--dev-modules]
        fps-agent connect --controller URI --agent-id ID --modules DIR [--root DIR] [--side both|client|server] [--backend kernel|af_xdp] [--label KEY=VALUE]... [--redial-limit SECONDS] [--capture-dir DIR] [--capture-retention SECONDS]
                           [--module-trust-store FILE] [--dev-modules]
                           [--cert-dir DIR [--tls-ca FILE] [--tls-ca-sha256 HEX] [--enroll-address HOST:PORT]
@@ -419,6 +419,7 @@
 fn parse_run_args(args: &[String]) -> Result<RunOptions, String> {
     let (mut plan, mut modules, mut sides, mut linger) = (None, None, Sides::Both, None);
     let mut signing = SigningFlags::default();
+    let mut keylog = None;
     let mut it = args.iter();
     while let Some(flag) = it.next() {
         if flag == "--dev-modules" {
@@ -430,6 +431,7 @@
             "--module-trust-store" => signing.store = Some(PathBuf::from(value)),
             "--plan" => plan = Some(PathBuf::from(value)),
             "--modules" => modules = Some(PathBuf::from(value)),
+            "--keylog" => keylog = Some(PathBuf::from(value)),
             "--side" => {
                 sides = Sides::parse(value).ok_or_else(|| format!("unknown side {value:?}"))?;
             }
@@ -450,6 +452,7 @@
     );
     opts.sides = sides;
     opts.policy = signing.policy()?;
+    opts.keylog = keylog;
     if let Some(l) = linger {
         opts.linger = l;
     }
```

**CI job.** Add this job to `.github/workflows/mod-http1.yml` (its path filters already hold `engine/**`, `realism/**`, and `modules/http1/**`). It runs on the hosted runner, uses root through `sudo`, and installs tools only through `realism/ci/install-tools.sh`; the agent is built as the runner user and run as root. Before the agent change merges, the script prints a notice and scores conformance and parser errors only; after it, the encryption check and the decrypted view are scored too, and the job needs no edit.

```yaml
  afxdp:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - name: Install the harness and realism tools
        run: realism/ci/install-tools.sh
      - run: cargo build -p fps-agent
      - name: Record the http1 module on the AF_XDP backend and score it
        run: |
          sudo env "PATH=/opt/zeek/bin:$PATH" FPS_AFXDP_PARSERS=tshark,zeek \
            engine/fps-datapath/realism/http1-afxdp.sh "$PWD/target/debug/fps-agent" "$RUNNER_TEMP/http1-afxdp"
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: http1-afxdp
          path: ${{ runner.temp }}/http1-afxdp
          if-no-files-found: ignore
```

The same run fits the `modules` job of `qa-gate2.yml` as a second pass for http1, once the job above is green: `sudo env "PATH=/opt/zeek/bin:$PATH" FPS_AFXDP_PARSERS=tshark,zeek engine/fps-datapath/realism/http1-afxdp.sh target/debug/fps-agent gate2-out/http1-afxdp`. The path filter of `trn.yml` already holds `engine/fps-datapath/**`.

- `mk/trn.mk` (lint and test targets, optional): `shellcheck engine/fps-datapath/realism/*.sh`, `ruff format --check`, `ruff check`, and `mypy --strict` on `engine/fps-datapath/realism/*.py`, and `$(PYTHON) -m pytest -q engine/fps-datapath/realism` under `test-trn`. The tests need PyYAML and add the repository root to the import path themselves.
- Testing page: the realism run of http1 on AF_XDP is `sudo engine/fps-datapath/realism/http1-afxdp.sh target/debug/fps-agent OUT`. It needs ip, ethtool, tcpdump, editcap, ndpiReader, tshark, and PyYAML (Zeek for the Zeek parser), and takes about 15 seconds.
- Transport page: done in this package (section "The http1 module on AF_XDP, end to end (TRN-12)"). After the agent change merges, replace its sentence about the missing key log flag with "`fps-agent run --keylog FILE` writes the secrets, and the script injects them into the capture".
- Module development, "Watch out for" (exact entry): "**Two mix entries cannot share one server port.** A plan listens once for each port of each server host, so two scenarios of one module that both listen on 8080 fail with an address in use error when a plan runs them as two mix entries, although a fixture peer that runs the scenarios one after another meets no clash. Give each mix entry its own `server_port` parameter, as `http1-afxdp.sh` does for the plain http1 scenarios (TRN-12)."
- TRN-31: nothing in this script changes with the flip, because the plan names the backend.
- `Cargo.lock`, `Cargo.toml`, workflows, `mk/`: unchanged.

## [2026-11-18] ingest | AGT-27 the standalone agent writes a TLS key log

AGT-27 adds `fps-agent run --keylog FILE`, which writes the TLS secrets of a standalone run in the NSS key log format. It edits only `engine/fps-agent/` (`src/run.rs`, `src/main.rs`, `tests/standalone.rs`), `docs/handoff/AGT-27.md`, this entry, and the Agent page (section "Standalone mode").

- The change is the diff that TRN-12 built in a scratch copy, applied to `origin/main` at 8d4ddac (AGT-26, PR 673, had not merged, so nothing moved). `RunOptions` gets `keylog: Option<PathBuf>` (default none). `run` starts the `KeyTap` before `prepare_with` when the option is set, and writes the lines when the load ends.
- Two changes to the TRN-12 diff. The file is created before the run starts, with mode 0600 (set on a file that exists, too), because it holds the secrets of every session, and a path that cannot be written ends the command with exit code 2 before any load. The agent writes the lines into that open file when the run ends and logs the byte count, with "(truncated)" when the 32 MiB limit of the tap cut them.
- `tests/standalone.rs` has two tests. One runs the `https_fetch` scenario of http1 with `keylog` set, finds `CLIENT_TRAFFIC_SECRET_0` lines in the NSS format (label, 64 hex digits, secret), checks that old content of a file with mode 0644 is replaced, and checks mode 0600. The other checks that an unwritable path ends the run with an output error before the run writes any line.

Evidence (sandbox, root, kernel 6.18, debug build, nothing changed in `http1-afxdp.sh` or the workflow): `engine/fps-datapath/realism/http1-afxdp.sh target/debug/fps-agent OUT` found `--keylog` in `run --help` and wrote 70,892 bytes of secrets. The report has `passed: true` with conformance, parser errors (tshark), and encryption. `realism decrypted`: 68 of 68 TLS sessions decrypt and ndpi classifies the view as HTTP (`https_decrypted` 68/68), 0 parser errors. Not verified here: the Zeek parser (not installed) and the hosted runner.

### Shared page notes

- Transport page (not an AGT page, the coordinator applies it): in the section "The http1 module on AF_XDP, end to end (TRN-12)", replace the sentence about the missing key log flag with "`fps-agent run --keylog FILE` writes the secrets, and the script injects them into the capture".
- Testing page, optional: `fps-agent run --keylog FILE` is how any realism run through a standalone agent gets decryptable captures.
- Module development: no change. The flag changes no module interface.
- `Cargo.lock`, `Cargo.toml`, workflows, `mk/`: unchanged.

## [2026-11-18] ingest | AGT-28 the agent runs IPv6 host pools on the datapath

AGT-28 lets the agent start the AF_XDP datapath for a plan whose host pools have an IPv6 prefix and no IPv4 prefix. It edits only `engine/fps-agent/`, its handoff, this entry, and `Agent.md`. It changes no other crate, no workflow, and not `Cargo.lock`.

- `backend::layout` no longer refuses a pool without an IPv4 prefix ("IPv6 is TRN-30"). It reads the family of each pool (`family_of`): IPv4 when the pool has an IPv4 prefix, because `assemble` picks the host addresses that way (`Pools::addresses`, `source_addr`), and otherwise IPv6. A pool with neither prefix is a plan error, and a client pool and a server pool in different families are a plan error as well (`host pool clients runs over IPv6 and host pool servers over IPv4, and a lane carries one family`), because the datapath finds the lane of a session by the family of its hosts and such a plan could not open one session. A pool with both prefixes runs over IPv4, as before.
- The pools reach the stack unchanged. `slice_of` already built `HostSlice` values from the parsed `HostPool`, which holds the IPv6 prefix, so `Pools::pair_v6` and `Pools::sized_v6` (test constructors of `fps-tcp-own`) are not needed in the agent: the agent builds the `Pools` struct itself from the plan. The gateway wiring of AGT-26 (`datapath_config`) reads `HostPool::gateway()`, which holds an IPv6 gateway as well, and `Route::of` of the datapath serves it per family, so an IPv6 gateway turns the neighbor resolution on and the datapath asks for it with neighbor solicitations (TRN-35). No other code of the agent changed: the workers (`assemble`, `udp`) and the transport already carried `IpAddr`.

Evidence. Unit tests on fake hosts (`backend::tests`, no root): an IPv6 only plan passes the check and the stack sees `fd00:1::1` and `fd00:2::2` as hosts 0 and 1 with no IPv4 address; mixed families, and a client pool with both prefixes against an IPv6 only server pool, are refused; an IPv6 gateway turns the neighbor resolution on and no gateway leaves it off; a TCP session between two IPv6 hosts of the plan pools runs through `start_on_queues` on in memory links and the server sees the client host; and a connect to an address behind an IPv6 gateway makes the client arm send a neighbor solicitation (`neighbor_requests >= 1`, none on the server arm). The acceptance test is `tests/afxdp_veth.rs` (root), which now holds the same forced AF_XDP run twice: `a_forced_af_xdp_run_starts_the_datapath_on_a_veth_pair` (IPv4) and `a_forced_af_xdp_run_over_ipv6_pools_starts_the_datapath_on_a_veth_pair`, where both pools carry only an IPv6 prefix (`fd00:1::/64`, `fd00:2::/64`). The helper in the namespace checks that the plan pools have the family, runs a 4096 byte session between two hosts of the pools and checks the peer address, and runs the standalone `run` on the plan: the http1 and dns entries complete with client and server counts equal, no failed session, verdict pass, and the lane report shows TCP frames and UDP datagrams. The two tests use their own namespace and plan directory, because they run in one process. Sandbox run (root, kernel 6.18 without IPv6, debug build, 4.2 s for both): over IPv6 http1 63 and dns 24 sessions, all passed on both sides, none failed, 1,807 TCP frames and 48 UDP datagrams through the lane; over IPv4 the same counts with 1,791 TCP frames.

Findings:

- The kernel does not need IPv6 for this test. The AF_XDP socket takes the frames of the pair before the IP layer, and no kernel socket is a peer, so only the veth pair is needed. A kernel without IPv6 therefore runs it (the kernel server test of TRN-30 is the one that needs it).
- The test does not pin `other_dropped` over IPv6: a kernel with IPv6 sends multicast listener reports and router solicitations on a new veth end, and the splitter counts them as other protocols or as unsupported ND.
- A plan with a pool of each family cannot run on a lane, and the agent names it at `prepare`. Dual stack lanes (one pool with both prefixes on one side and a pool with both on the other) run over IPv4 only, as `connect` and the worker addresses choose IPv4 first. An IPv6 run of a dual stack pool needs a plan field that names the family; none exists, and it is a contract change, so it is not added here.

### Shared page notes

- Workflow (coordinator file `.github/workflows/trn.yml`): both tests of `tests/afxdp_veth.rs` run in the `rust` job of `ci.yml` (`cargo test --workspace`, `CI=true`, root), so the acceptance is covered there without a change. The `afxdp` job of `trn.yml` already has the step `AF_XDP backend of the agent` (`cargo test -p fps-agent --test afxdp_veth -- --nocapture`, `FPS_REQUIRE_AFXDP=1`), which runs every test of the file and so picks up the IPv6 test with no workflow change. The step needs `ip` (on the hosted runner) and no apt package.
- Testing page: `cargo test -p fps-agent --test afxdp_veth` now runs two tests, IPv4 and IPv6 pools, as root (it re-runs through `sudo -n` otherwise). `cargo test -p fps-agent --test afxdp_veth a_forced_af_xdp_run_over_ipv6_pools` runs the IPv6 one. `cargo test -p fps-agent --lib backend::` needs no root.
- Transport page, section "Backend selection": the sentence that the datapath needs IPv4 pools, if there is one, becomes "IPv4 or IPv6 pools, one family for both (AGT-28)".
- Module development: nothing changes for module authors. `Cargo.lock`, Implementation Plan, and sidebar: nothing.

## [2026-11-18] decision | The AF_XDP default waits for a kernel fallback, module coverage, and a KVM measurement

AGT-28 merged, and TRN-31, the flip that makes AF_XDP with the own stack the default on every host with native XDP, had no open dependency left. Under D13 the coordinator asked the vetting agent whether to dispatch it. The vetting agent decided not to dispatch it yet. TRN-34 must land first, but it is not the main blocker: after the flip every agent on virtio_net or veth would select AF_XDP, and `check_af_xdp` in `engine/fps-agent/src/backend.rs` refuses every plan outside one shape (app_sim only, both sides in one process, one client and one server pool on two interfaces, one family, one VLAN, no DHCP, and OS profiles the own stack knows). `http_smoke.yaml` and `enterprise_mix_10g.yaml` would fail on every KVM guest, and only http1 has an AF_XDP realism job.

The coordinator changed the plan as the vetting agent asked:

- AGT-29: an unforced agent runs a plan that the datapath refuses on the kernel backend and reports that; a forced agent refuses as today. A pool with both prefixes falls back too.
- CON-35 now carries the backend that ran as well as the bound mode, and CTL-55 stores and shows them, so a benchmark never measures the wrong backend unseen.
- TRN-36: an AF_XDP realism job for every first party module, sip_rtp included, or a written exclusion with its reason.
- AGT-30: datapath lanes that follow the workers of the plan, instead of one lane on queue 0.
- QA-06 measures both backends, each forced, on a KVM guest, and no longer depends on TRN-31. The host is an owner action, and the default switch waits for it.
- AGT-23 (DHCP leases) depends on AGT-26 instead of TRN-31, because a forced AF_XDP run already works; DHCP need not come before the flip, because the kernel backend refuses it too.
- TRN-31 depends on all of the above and on TRN-34, adds a test for each refused shape, and adds the acceptance that every file in `contracts/examples/tests/` runs on an unforced agent on a veth pair after the flip.

The vetting agent approved the plan pull request after three edits: AGT-29 depends on TRN-36 and enforces its exclusion list in `check_af_xdp`, and fills the bound mode as well as the backend that ran; TRN-31 carries the condition that the vetting agent reads the QA-06 results before dispatch, and the flip proceeds only if the forced AF_XDP backend is not behind the forced kernel backend on the tier T1 measures, with a mixed result going to the owner; and QA-06 reports the bound XDP mode of each port. The CON-35 contract pull request goes to the vetting agent like every contract change.

### Shared page notes

Applied by the coordinator in the same pull request: the catalog entries TRN-31, QA-06, AGT-23, CON-35, AGT-29, AGT-30, CTL-55, and TRN-36.

## [2026-11-18] ingest | TRN-34 pacing and faster loss detection in the own stack

TRN-34 gives the own TCP stack HyStart for CUBIC, RACK with a reorder timer, tail loss probes, and sender pacing, each behind a switch of `OwnConfig` (`hystart`, `rack`, `tlp`, `pacing`) and a `tcp_bench` flag (`--own-hystart`, `--own-rack`, `--own-tlp`, `--own-pacing`, each `on` or `off`). It edits `engine/fps-tcp-own/` (new `rack.rs`; `cubic.rs`, `recovery.rs`, `sack.rs`, `host.rs`, `lib.rs`), `engine/fps-tcp/` (`cli.rs`, `interop_kernel.rs`, `tests/bottleneck.rs`, `tests/interop_kernel.rs`, `results/sandbox-2vcpu-trn34/`), `docs/handoff/TRN-34.md`, this entry, and the Transport page (section "Pacing, HyStart, RACK and tail loss probes in the own stack (TRN-34)" and one row of its Limits table).

- Defaults: RACK on, tail loss probes on, HyStart off, pacing off. HyStart gives the whole drop in retransmissions in the short queue (60 to 8 to 15 per 2 MiB, the kernel sends 8 to 9) but lowers the fairness of four flows (TRN-25 row) from a Jain index of 0.97 to 0.90 to 0.91, on the bar, so it is a switch for the owner after the hosted run. Pacing does not reduce retransmissions and costs a little on the fat row.
- Without HyStart the own stack does not meet "at most twice the kernel's retransmissions" in the bottleneck test; with `hystart: true` it does (5 against 51 in memory, best of three). The test `the_loss_switches_keep_the_retransmissions_near_the_kernels` sets the switches itself.
- RACK and tail loss probes end the stalls of the own sender against smoltcp (11.4 Mbit/s with two timeouts in 4 of 6 runs, 19.0 Mbit/s every time with them). The probe and the reorder timer use the one per connection timer (`TimerKind`), the send log and the RACK state live in the recovery box, and `Conn` stays 176 bytes (bit 15 of `opts` is the pacing flag).
- Memory per socket, main against this branch in one session: 349 and 361 bytes at 100,000 and 500,000 sockets on both (0 to 1 byte). The idle poll rose from 19 to 20 us to 23 to 26 us (one more heap in `next_deadline`).

Evidence (sandbox, 2 vCPU, root, release build, `engine/fps-tcp/results/sandbox-2vcpu-trn34/`): `cargo test -p fps-tcp-own -p fps-tcp` passes (220 lib tests of the own stack, with new ones for the log, RACK, probes, pacing and the switches off; the bottleneck test, the kernel interop test with two new rows per pairing, and the cli test), clippy with `-D warnings` is clean. The default loss row reads 52.6, 25.9, 3.12 Mbit/s with the defaults against 52.7, 25.8, 3.11 with all four off (0, 0.1, 1 percent at 20 ms each way). The fat row (x24) reads 18.3 to 19.0 with the defaults against 18.1 to 19.1 for the unchanged stack, which is the run to run spread. The four flow bottleneck row reads 891 Mbit/s with Jain 0.97 with the defaults (HyStart off) and 0.91, 0.90 and 0.91 with HyStart on.

Not verified here: every kernel row at loss and delay (the sandbox kernel has no `sch_netem`, and its default congestion control is BBR, so the kernel rows used `--kernel-cc cubic` or are marked), the hosted runner, and the 80 percent of the kernel on the fat row of TRN-24 and TRN-25.

### Shared page notes

**Dispatches wanted from the coordinator** (workflow `tcp-bench`, `job: loss`, `ref: wp/TRN-34`; each is one dispatch, `loss_args` as given):

1. Default loss row: `--stack own` default flags (the workflow's own defaults) and the kernel row.
2. Fat row, defaults: `--loss-profile fat --loss-transfers 6`, and the same with `--own-hystart on`, to compare with 24.09 Mbit/s of the kernel.
3. Fairness row: `--loss-profile bottleneck --loss-transfers 6`, defaults and `--own-hystart on`. If the Jain index with HyStart stays at or above 0.9 and the kernel ratio holds, the owner may set `hystart: true` in `OwnConfig::default`.
4. Short queue: `--link-rate-mbit 20 --link-queue-kib 32 --link-delay-ms 0 --loss-levels 0 --loss-kib 2048 --loss-transfers 12` with `--own-hystart on --own-rack on --own-tlp on`, with `--kernel-cc cubic` for the kernel row.

**Transport page.** The section "A short tail-drop queue under SACK and CUBIC (bug 652)" still lists pacing, HyStart and RACK as open; the new TRN-34 section answers both findings, and the section of bug 652 was left as written (it is an earlier ingest).

## [2026-11-18] ingest | TRN-36 an AF_XDP realism job for every first party module

TRN-36 runs every first party module that has scenarios through the agent forced onto AF_XDP and scores the capture like its kernel run. It edits only `engine/fps-datapath/realism/` (the generic script, `make_plan.py`, `finalize.py`, `profiles.yaml`, and their tests), `engine/fps-datapath/results/sandbox-2vcpu-trn36/` (new), `docs/handoff/TRN-36.md`, this entry, and the Transport page (a new section, "Every first party module on AF_XDP (TRN-36)"). It changes no Rust code, workflow, `mk/` file, or `Cargo.lock`.

- `module-afxdp.sh MODULE AGENT_BINARY OUTPUT_DIR` (root) is the TRN-12 script for any module. `http1-afxdp.sh` is now a call of it, with the same arguments, so the job of the TRN-12 entry keeps working.
- `make_plan.py` builds one plan for each round. A plan listens once for each port of a server host, and most modules run all scenarios on one port, so a round holds scenarios until two would listen on one transport and port, and the script runs the agent once for each round into one capture. The labels of the kernel run keep their ports (TRN-12 had moved the plain http1 scenarios to other ports). Each round has its own client prefix, MAC base, and seed, so no two sessions of the capture share a 5-tuple.
- `profiles.yaml` holds what each `capture.sh` sets: sessions, variables, moved ports, skipped scenarios, the decrypted check, the checks that the kernel run makes next to the score, and the exclusion list. `finalize.py` puts the sessions that the agent started into the labels that name a count (the Poisson arrivals of the agent do not give the counts of the kernel run), and runs those checks (`structure_check.py` of ftp and the `zeek_check.py` of ftp, smtp, ssh, and sip_rtp, with the counts that follow from the started sessions).
- `content` and `tls` have no scenarios and no run: `content` is a function library that the mail, ftp, and hls scenarios call, and `tls` is the TLS library that the https scenarios exercise.

Evidence (sandbox, 2 vCPU, root, kernel 6.18, debug build, `engine/fps-datapath/results/sandbox-2vcpu-trn36/`). I built nDPI 4.14 with `realism/ci/build-ndpi.sh` and installed Zeek 9.0.1 from the repository that `install-tools.sh` uses, so the runs score with the tools of CI (tshark 4.2.2, Zeek 9.0.1, nDPI 4.14). All 15 modules pass: every session that the agent started succeeded, and conformance, parser errors (tshark and Zeek), and every check of the kernel run pass. Run times are 8 to 32 seconds each.

| Module | Rounds | Scenarios | Sessions | Checks scored |
|---|---|---|---|---|
| dns | 6 | 6 | 116 | conformance, parser errors |
| ftp | 5 | 5 | 36 | conformance, parser errors, structure_check.py, zeek_check.py |
| hls | 1 | 2 | 6 | conformance, parser errors, temporal |
| http1 | 6 | 10 | 196 | conformance, parser errors, encryption, decrypted view |
| http2 | 1 | 4 | 87 | conformance, parser errors, encryption, decrypted view |
| imap | 5 | 6 | 46 | conformance, parser errors, encryption, decrypted view |
| ldap | 4 | 4 | 27 | conformance, parser errors |
| mqtt | 5 | 5 | 21 | conformance, parser errors |
| ntp | 5 | 5 | 30 | conformance, parser errors |
| pop3 | 5 | 5 | 36 | conformance, parser errors |
| sip_rtp | 5 | 5 | 18 calls | conformance, parser errors, temporal, zeek_check.py |
| smb2 | 3 | 3 | 22 | conformance, parser errors |
| smtp | 3 | 7 | 57 | conformance, parser errors, encryption, decrypted view, zeek_check.py (plain, and the decrypted view) |
| ssh | 4 | 4 | 19 | conformance, parser errors, zeek_check.py |
| strike | 1 | 1 | 23 | conformance, parser errors, structure |

### The exclusion list

Three scenarios cannot pass on AF_XDP yet. They are left out of the run (the key `excluded` in `profiles.yaml`, which is the machine readable list that AGT-29 reads in `check_af_xdp`), and the kernel fallback of AGT-29 covers them: an unforced agent runs a plan with one of these mix entries on the kernel backend and reports it, a forced agent refuses it with the cause. No module needs ICMP, UDP datagrams above the MTU, several pools on a side, VLANs, or DHCP. Every other scenario of these modules, and every other module, is not excluded.

| Mix entry | Cause (evidence: `engine/fps-datapath/results/sandbox-2vcpu-trn36/excluded/<module>/`, a run with `FPS_AFXDP_EXCLUDED=run`: the report and `agent-N.log`) | Fix, outside my paths |
|---|---|---|
| `dns/tcp_fallback` | The TCP leg of the scenario (`after: udp`) binds TCP 53 on the server only when the UDP leg ends, and the client dials right after the answer. After the first bind the hub of AGT-25 keeps the datapath listener of the port open without a subscriber, so the next SYN gets a SYN-ACK and the first data segment gets `RST`. The client retries a refused connect and not a reset, so the session fails with `unexpected_reset` (about 1 session of 24 in an earlier run, intermittent: the evidence run passed 24 of 24; a kernel answers that SYN with an RST at once, and the client retries) | `engine/fps-agent/src/transport.rs`, `Port::route`: do not hand back a session at once when no call holds its host. Keep it for `PENDING_GRACE` (2 s, `engine/fps-runtime/src/rendezvous.rs`) and give it to the next call that subscribes the host, and reset it when the grace ends. Module-Development already tells authors to hold such a connection for that long |
| `hls/vod_segments` | Each playback spawns 33 segment flows on TCP 8092, and the server side of each binds after the client dialed, so the same reset fails the playback (0 of 1 playbacks in the evidence run, `unexpected_reset`, and the temporal check fails), and the temporal checks then see a segment session without a request | The same change |
| `strike/conn_churn` | The client connects and sends an `RST`, and the server accepts and sends an `RST`. The own stack drops a connection that was reset before `accept`, so the accept times out (`connect_timeout`; 1 of 24 sessions passed in the evidence run, and the structure check fails); a kernel keeps the connection in the accept queue and `accept` returns it | `engine/fps-tcp-own`: deliver such a connection to the listener, and let its first read report the reset |

Removing an entry from `excluded` puts the scenario back in the run (and `drop_rules`, `drop_applications` hold the labels that went with it).

Findings:

- **The first UDP datagrams are lost without a pause.** With the agent started at once after the bridge came up, the first round lost its first datagrams (dns `lookup_a`, ntp `sntp_query`: 3 to 4 sessions failed with `expect_timeout`, and a UDP session does not retransmit). The script waits a second (`FPS_AFXDP_SETTLE`). Every later round was clean. A production agent on a freshly attached port may meet the same loss; I did not find the cause beyond the timing.
- **The profiles are the capture scripts.** The variables that matter are easy to miss: ntp needs `--poll-ms 1000` of its peer (`poll_interval_ms` 1000 and `poll_interval_long_ms` 2000, else `poll_cycle` waits 64 and 128 seconds), ftp and sip_rtp need the host addresses in their payload (`server_ip`, `client_ip`), which the script sets to the first hosts of the pools of the round (sip_rtp uses one client host so that the SDP names the sender), and the TLS scenarios of http2 need the small bodies.
- **Seeded arrivals.** The same seed gives the same sessions for each scenario, so a run repeats its counts (two consecutive runs passed the same rows). The counts are not the kernel counts, and a scenario with a count of 2 or 3 (ssh `scp_download`, mqtt `subscribe`, sip_rtp `call_opus`) has few sessions. Use `FPS_AFXDP_SESSIONS` for more.
- **Two more sweeps.** The whole set passed in two further consecutive sweeps. One ldap run of the second sweep failed because I edited the script while it ran, and the rerun passed.
- **Not verified here:** the hosted runner. The sandbox kernel has no IPv6, and the runs use IPv4 pools, as the agent's veth test does. The coordinator's job runs everything on the hosted runner.

### Shared page notes

**CI job (coordinator, new file `.github/workflows/trn-afxdp-modules.yml`).** One matrix job for the 15 modules that pass, behind a job that builds the agent once. It uses hosted `ubuntu-24.04`, `sudo`, and `realism/ci/install-tools.sh` (which builds nDPI 4.14 and installs Zeek), with a timeout of 30 minutes for each module (a run takes under a minute, and the install takes the rest). It keeps no secret and passes the module through `env`. `modules/**` is in the path filters because the profiles read the modules. Add `afxdp-modules` to the required checks only after it is green once. Once it is, the `afxdp` job of `mod-http1.yml` (TRN-12) is a duplicate for http1 and can go.

```yaml
# SPDX-License-Identifier: GPL-3.0-only
#
# The AF_XDP realism run of every first party module (TRN-36). The agent job builds
# fps-agent once. The modules job runs one job per module on a GitHub hosted runner,
# as root through passwordless sudo: it runs the scenarios of the module through the
# agent forced onto AF_XDP between two veth pairs and scores the capture like the
# kernel run of the module (engine/fps-datapath/realism/module-afxdp.sh). The
# scenarios on the exclusion list of TRN-36 are not run (profiles.yaml, key
# `excluded`). The jobs use no secret, and no event text reaches a script.
name: trn-afxdp-modules

on:
  push:
    branches: [main]
    paths:
      - engine/**
      - modules/**
      - realism/**
      - tests/harness/pcapng.py
      - tools/ci/apt-install.sh
      - Cargo.toml
      - Cargo.lock
      - .github/workflows/trn-afxdp-modules.yml
  pull_request:
    paths:
      - engine/**
      - modules/**
      - realism/**
      - tests/harness/pcapng.py
      - tools/ci/apt-install.sh
      - Cargo.toml
      - Cargo.lock
      - .github/workflows/trn-afxdp-modules.yml

permissions:
  contents: read

concurrency:
  group: trn-afxdp-modules-${{ github.ref }}
  cancel-in-progress: true

jobs:
  agent:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo build -p fps-agent
      - uses: actions/upload-artifact@v4
        with:
          name: fps-agent
          path: target/debug/fps-agent
          retention-days: 1
          if-no-files-found: error

  modules:
    needs: agent
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    strategy:
      fail-fast: false
      matrix:
        module:
          - dns
          - ftp
          - hls
          - http1
          - http2
          - imap
          - ldap
          - mqtt
          - ntp
          - pop3
          - sip_rtp
          - smb2
          - smtp
          - ssh
          - strike
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - name: Install the harness and realism tools
        run: realism/ci/install-tools.sh
      - uses: actions/download-artifact@v4
        with:
          name: fps-agent
          path: agent
      - run: chmod +x agent/fps-agent
      - name: Record the module on the AF_XDP backend and score it
        env:
          MODULE: ${{ matrix.module }}
        run: |
          sudo env "PATH=/opt/zeek/bin:$PATH" FPS_AFXDP_PARSERS=tshark,zeek \
            engine/fps-datapath/realism/module-afxdp.sh "$MODULE" "$PWD/agent/fps-agent" "$RUNNER_TEMP/afxdp-$MODULE"
      - name: Keep the result files
        if: always()
        env:
          MODULE: ${{ matrix.module }}
        run: |
          sudo chown -R "$(id -u):$(id -g)" "$RUNNER_TEMP/afxdp-$MODULE" 2>/dev/null || true
          rm -rf "$RUNNER_TEMP/afxdp-$MODULE/modules"
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: afxdp-${{ matrix.module }}
          path: ${{ runner.temp }}/afxdp-${{ matrix.module }}
          if-no-files-found: ignore
          retention-days: 7
```

A per module job in `qa-gate2.yml` works as well, with the same step (the matrix above is the simpler choice, because a failure names its module).

**Agent and stack fixes (outside the paths of TRN-36; an AGT and a TRN package apply them).**

1. (bug #688) `engine/fps-agent/src/transport.rs`, `Port::route` and the hub task that resets a session without a call: keep an unrouted session for `PENDING_GRACE` and give it to the next call that subscribes its host (the table of the exclusion list above). It lets `dns/tcp_fallback` and `hls/vod_segments` back into the run. Test: a plan of dns `tcp_fallback` with 100 sessions on a veth pair runs with no failed session, as the kernel run of the module does (`unexpected_reset` appeared in 1 of 24 sessions of this scenario and in the first playback of `hls/vod_segments`). Then remove both entries from `excluded` in `profiles.yaml` and the labels they dropped come back with them.
2. (bug #689) `engine/fps-tcp-own`: a connection that was reset before `accept` goes to the listener (the cause of `strike/conn_churn`). Test: `conn_churn` on AF_XDP with 100 sessions and no failed session. Then remove `conn_churn` from `excluded`.
3. AGT-29: `check_af_xdp` refuses these mix entries by `module/scenario`: `dns/tcp_fallback`, `hls/vod_segments`, and `strike/conn_churn`. The list is the key `excluded` of `engine/fps-datapath/realism/profiles.yaml` (YAML, one reason for each). Do not copy it by hand: read it or keep a test that compares the two.

**Module development, "Watch out for" (exact entry; the Module development page is not in my paths).** Place it under "Listeners, ports, and spawned flows".

> **A TCP flow that follows another on the same port is reset on AF_XDP.** You see a session fail with `unexpected_reset`, and a capture with SYN, SYN-ACK, ACK, the first data segment, and an `RST` from the server, in about 1 session of 24 of a scenario like `dns/tcp_fallback` (a UDP leg, then a TCP leg on the same port with `after`) or in a long playback of `hls/vod_segments` (33 spawned flows on one port). The datapath listener of a port stays open after the first flow bound it, and the hub resets a connection that arrives while no flow waits, after the handshake, which the client does not retry as it retries a refused connect. A kernel answers that SYN with an RST, and the client retries. Until the hub holds such a connection for the grace period, these scenarios are on the exclusion list of the AF_XDP realism run and run on the kernel backend (TRN-36).

**Module development, "What you can do today" or the section on first party modules (exact text).** "A first party module needs an entry in `engine/fps-datapath/realism/profiles.yaml` with the sessions, variables, and ports of its `fixtures/capture.sh`. `test_every_first_party_module_has_a_profile` fails without it, and the AF_XDP realism job (`engine/fps-datapath/realism/module-afxdp.sh MODULE AGENT OUT`) runs the module from it. A scenario that the agent cannot run on AF_XDP yet goes under `excluded` with its reason (TRN-36)." This changes no manifest field or scenario action, so third party authors are not affected.

**Testing page (exact text).** "`sudo engine/fps-datapath/realism/module-afxdp.sh MODULE target/debug/fps-agent OUT` records a module through the agent on AF_XDP and scores it like the kernel run of the module (every first party module with scenarios). It needs ip, ethtool, tcpdump, editcap, ndpiReader (4.14 for http2), tshark, PyYAML, and Zeek for the Zeek checks, and takes 8 to 32 seconds for a module. The unit tests are `python3 -m pytest -q engine/fps-datapath/realism`."

**`mk/trn.mk` (shared file, optional).** `mypy --strict` in `lint-trn` should name `$(TRN_AFXDP_REALISM_DIR)/finalize.py` next to `make_plan.py`. `shellcheck`, `ruff format --check`, and `ruff check` already cover the new files, and `test-trn` already runs the new tests. The tests need PyYAML and read `modules/`.

**`.github/workflows/trn.yml` (coordinator).** Add `modules/**` to the path filters of both triggers, because the tests of `profiles.yaml` read every module.

**Plan catalog.** TRN-36 changes nothing in the catalog. AGT-29 already depends on TRN-36 and reads the exclusion list above.

- `Cargo.lock`, `Cargo.toml`, Implementation Plan, sidebar, and the other wiki pages: unchanged.

## [2026-11-18] ingest | CON-35 The agent reports the backend that ran and the bound XDP mode

CON-35 (issue #663) adds `Heartbeat.run_backend` (7), `Heartbeat.run_ports` (8), and the message `RunPort` to the agent protocol, which moves from 0.2.6 to 0.2.7, and mirrors them in the REST `Run` as `agents` (schema `AgentRun`), which moves the controller API from 0.13.0 to 0.14.0. After the flip of TRN-31 an unforced agent may run a plan on the kernel backend (AGT-29), and `Register` comes before any plan, so neither `Capabilities.selected_backend` nor `PortInfo.xdp_driver_mode` says what measured a run. The fields carry the backend that ran the plan and the bound XDP mode of each port, so a benchmark never measures the wrong backend unseen. AGT-29 fills them and CTL-55 stores and shows them.

Decisions.

- The fields ride on the heartbeat and not on `StartResult`. The start result is sent once, so a controller that lost the stream during a run and resumed it from the reported state would never learn them. The heartbeat repeats on every session, carries the other per run state, and is sent at once after every state change.
- `RunPort.xdp_mode` reuses `XdpMode` and the slowest queue rule of CON-32. It means the mode that the sockets really bound in, where `PortInfo.xdp_driver_mode` stays a driver table hint. `RunPort` names the port by `PortBinding.name` and by the interface, so a reader joins it to the plan and to `PortInfo.name`.
- `AgentRun.selected_backend` is the backend that the inventory listed when the run started, so a report shows the mismatch that CTL-55 marks without a second request.
- No reason for a fallback travels in the protocol. The agent log (AGT-29) says why a plan ran on the kernel backend.

Findings.

- Any field added to `Heartbeat` stops `engine/fps-agent` from compiling, because `fn heartbeat` in `src/session.rs` builds `pb::Heartbeat` with the six old fields and no `..Default::default()`. `StartResult` would have stopped it at three more places. The compile fix and the `ENGINE_API` bump to 0.2.7 are listed in the Consumers table of `contracts/changes/CON-35.md`, and this package did not make them, because it changes no agent code.
- The Go bindings (`regen-agentpb`), `api.gen.go`, and `APIVersion` need the coordinator, because Go modules cannot be downloaded in the sandbox. The SDK and the UI types were regenerated here.

### Shared page notes

- Implementation Plan and Work Packages: AGT-29 and CTL-55 can start once this package merges. The coordinator lands the consumer commit in the pull request (`regen-agentpb`, `go generate ./internal/api`, `APIVersion` 0.14.0, the `pb::Heartbeat` literal and `ENGINE_API` of the agent) as for CON-32 and CON-34.
- Agent page (AGT workstream): after AGT-29, say that the heartbeat carries `run_backend` and `run_ports` from the start until the plan is released.
- Module Development: no change, because no module field, scenario action, or template function changed.

## [2026-11-18] ingest | AGT-29 An unforced agent falls back to the kernel backend

AGT-29 (issue #679) makes an agent that nobody forced to AF_XDP run a plan that its datapath refuses on the kernel backend, and fills the fields that CON-35 added to the heartbeat. It edits only `engine/fps-agent/` (the backend, run, select, session, and convert modules, `Cargo.toml`, and the tests), `Cargo.lock` (one dependency edge, `serde_norway`, which the module crates already use), `docs/handoff/AGT-29.md`, this entry, and the Agent page (the new section "A plan that the datapath refuses").

- `fps-agent connect` sets `Config::fall_back` when the selection chose AF_XDP by its rules (its reason is not `Forced`). `run::prepare_selected` hands it to `backend::resolve_with_fallback`: an unforced agent runs a plan that `check_af_xdp` refuses on the kernel backend and keeps the cause in `Prepared::fallback` (the same text that a forced agent gets as its error), and `prepare` logs it. A forced agent, the standalone mode, and `prepare_on` refuse as before.
- A pool with both an IPv4 and an IPv6 prefix is refused by the datapath (`BackendError::Unsupported`, "the run would use IPv4 alone"). It passed before and ran over IPv4 alone. The kernel backend serves it, so an unforced agent falls back.
- `check_af_xdp` refuses a mix entry whose scenario is on the exclusion list of TRN-36. The agent includes `engine/fps-datapath/realism/profiles.yaml` with `include_str!`, reads the `excluded` mapping of each module with `serde_norway`, and refuses every plan for AF_XDP when the list does not parse. A unit test pins the three entries, compares the built in list with the file on disk, counts the modules with an `excluded` key in the raw text, and checks that every entry names a scenario file of its module.
- `fn heartbeat` names `run_backend` and `run_ports` and no longer uses `..Default::default()`. The run driver sets them after `Prepared::start_backend` returns (`select::backend_of` of the started backend, and `StartedBackend::run_ports`: every `PortBinding` of the plan in plan order with the mode of its bound sockets, `XDP_MODE_UNSPECIFIED` under the kernel backend) and sends a heartbeat at once. They stay in STOPPED and FAILED and clear on the next `Prepare` or the release of the plan.
- `select::select_with_transport` and `select::selection_input_with` take the transport fact as an argument. They exist so that a test can ask for the selection after the flip of TRN-31 without changing `TRANSPORT_AVAILABLE`, which stays `false`.

Decisions.

- The unforced test is the reason of the selection and not a new flag of the command line, because the selection already says whether the operator forced the backend.
- The fallback hides nothing: the report names the backend that ran, and the log names the cause. No cause travels in the protocol, as CON-35 decided.
- A plan that names `BACKEND_AF_XDP` explicitly and reaches an unforced agent that selected AF_XDP falls back like any other. A plan for the kernel backend that reaches an agent that selected AF_XDP is still refused with `ERROR_CODE_FAILED_PRECONDITION` (AGT-24). The controller sets `plan.backend` from the inventory (CTL-54), so the two agree in practice.

Findings.

- **`enterprise_mix_10g.yaml` cannot run through an agent on any backend today, and the datapath has nothing to refuse in it.** The acceptance of the package expects the datapath to refuse it and an unforced agent to run it on the kernel backend. The network of the example is in the shape that the datapath serves: two interfaces (`eth1`, `eth2`), one client pool, one server pool, one family, no VLAN, known OS profiles, and no excluded scenario. `check_af_xdp` accepts the plan, and an unforced agent keeps AF_XDP (`tests/fallback.rs`, `the_enterprise_mix_with_two_ports_is_a_plan_that_the_datapath_serves`). The agent refuses the plan for another reason, on both backends: `assemble` says `mix entries web_browse and web_get both listen on tcp 172.16.0.2:8080`, because the example http1 scenarios `web_browse` and `web_get` both accept on `server_port: 8080` and the controller assigns no ports (its golden plan `controller/internal/compiler/testdata/enterprise_mix_10g/agent-a.json` has the same two entries). `tests/fallback.rs` pins that refusal for a forced and an unforced agent (`the_enterprise_mix_is_refused_by_the_agent_on_both_backends_before_any_fallback_matters`). The vetting agent needs to pick one: a CON change that gives one of the two entries a `params: {server_port: ...}` in the example (the datapath then serves it, so it still does not exercise the fallback), or a different example for the fallback acceptance, or a new refusal of the datapath that the own stack really needs. I added no refusal that has no reason.
- `http_smoke.yaml` meets the acceptance: both ports are `local/lo`, the datapath refuses the plan ("same interface lo"), an unforced agent runs it on the kernel backend (session test with loopback pools, which reports `BACKEND_KERNEL` in the heartbeats of RUNNING and STOPPED and clears it on the next prepare), and a forced agent refuses it with the same text.
- A DHCP pool still ends at `prepare` on an unforced agent: the fallback chooses the kernel backend, and `assemble` refuses `dhcp4` for both backends until HST-04.

### Shared page notes

- Agent page: done in this package (the new section and the intro sentence). The line that CON-35 asked for ("the heartbeat carries `run_backend` and `run_ports` from the start until the plan is released") is in the subsection "What the heartbeat reports".
- Transport page (TRN workstream, not in my paths): the exclusion list of TRN-36 is now read by `check_af_xdp`. Say that removing an entry from `excluded` in `profiles.yaml` also lets the agent run that scenario on AF_XDP, and that the unit test `the_exclusion_list_is_the_file_that_the_realism_run_reads` in `engine/fps-agent/src/backend.rs` pins the three names, so the package that fixes one entry updates that list in the same pull request.
- Work Packages and Implementation Plan: TRN-31 may take the flip once the vetting agent has settled the `enterprise_mix_10g.yaml` finding above, because the acceptance of AGT-29 names that file. The agent still reports ENGINE_API 0.2.7.
- Module Development: no change. No manifest field, scenario action, template function, validation rule, or fixture label changed. A module author whose scenario lands on the exclusion list runs on the kernel backend of an unforced agent and is refused by a forced one, which the Transport page already says for TRN-36.
- `Cargo.lock` gained the edge `fps-agent -> serde_norway`. The package is in the lock already (MIT or Apache-2.0, the maintained fork of `serde_yaml` that the module crates use), so no `deny.toml` change is needed.

## [2026-11-27] ingest | bug #694: wasmtime 48.0.9 clears new RustSec advisories

- `cargo deny check advisories` (CI job `licenses`) started failing on every pull request: RUSTSEC-2026-0566 through RUSTSEC-2026-0573 were published against wasmtime 48.0.8.
- `Cargo.lock` now pins wasmtime 48.0.9 and its matching cranelift, pulley and wasmtime-internal crates (`cargo update -p wasmtime --precise 48.0.9`). No manifest change: `engine/fps-wasm` keeps `wasmtime = "48"`.
- Module authors: no change to the module interface or to how modules are written.

### Shared page notes

None.

## [2026-11-27] ingest | AGT-30 Datapath lanes follow the workers of the plan

AGT-30 (issue #680) starts one datapath lane per plan worker, up to the queue count of each port, where the agent started one lane on queue 0 whatever the plan asked for. A forced AF_XDP run with four workers on a four queue port now uses four cores. The Agent page describes the rule in the section Lanes.

Decisions.

- `AfXdpSettings::lanes` is the most lanes, and 0 (the default) lets the plan decide. The queue count comes from `/sys/class/net/<interface>/queues`, the smaller of rx and tx, and the smaller of the two ports.
- A lane takes the smallest range of each pool that holds the ranges of its workers. Workers are grouped in the order of their ids. A plan that does not divide cleanly (a worker with a rate and no server range, a lane without hosts in a pool, overlapping ranges) runs on one lane over the whole pools, as before.
- The lane layout is logged and available from `AfXdpBackend::lane_layout`. No protocol field carries it, so no contract changed.

Findings.

- A veth pair made with `numrxqueues 4 numtxqueues 4` binds four native copy mode AF_XDP queues on each end, and a frame sent from queue `k` arrives on queue `k` of the peer, so a lane keeps its sessions.
- The workers of a plan with fewer server hosts than workers cannot get a lane each, because a lane needs a server host.

### Shared page notes

- Agent page: done in this package (section Lanes).
- Implementation Plan and Testing: the veth test `four_workers_on_a_veth_pair_with_four_queues_run_on_four_lanes` needs root and `ip`, as the other AF_XDP tests of `engine/fps-agent`.
- Module Development: no change.

## [2026-11-27] ingest | bug 687 The reorder timer of the own stack no longer livelocks

Issue #687: the row "own client to kernel server, bottleneck with tail drop, loss switches on" of `interop_kernel` failed with "the peer did not report in time", first once on PR #683 and then often (PR #691). The own client was not slow and not stalled on a timer: it spun in `Host::expire`. The reorder timer of RACK set itself for the reading of the clock at which it fired, `expire` ran it again at that reading without end, and `OwnStack::pump` held the lock of the stack, so the client could not report its own timeout of 90 s. The parent gave up after 120 s plus 2 s. The suspects of the issue (a probe or reorder timer that is not rearmed, a timeout that is too tight) were half right: it was the reorder timer, but it was rearmed too eagerly, and no timeout is widened.

Cause. After a SACK that covered only the FIN above a one segment hole, with the delivered segment ending at `snd_una` and sent at the same microsecond as the flight above it, `rack_detect` passed `None` as the end of the lost range to `reorder_deadline`. The call looked at the first flight of the log, which is not older than the delivered segment and so cannot wait for a window, and returned a deadline that was already past.

Fix. `Recovery::rack_detect` passes `snd_una` when RACK calls nothing lost above it. `Host::on_probe_timer` keeps the reorder timer at least 1 us ahead of the clock, so a wrong deadline can never hold the lock again.

Evidence. A trace at the timer showed `now`, `snd_una`, the log, the RACK state and the scoreboard of the hang. The unit test `a_flight_of_the_delivered_segments_reading_sets_no_reordering_timer` builds that state and fails without the fix ("due at Some(873259), now is 873259"). The row ran 5 times out of about 80 with the hang in the sandbox before the fix (veth and tbf namespaces, the `ip` package installed) and 200 times out of 200 without it.

Two follow-ups on PR #698 (the `interop` job of the first fix failed the goodput check: 15.63 against 19.23 Mbit/s with 6 retransmissions). Not HyStart and not the timer change: the same tail event that used to hang now ended at the retransmission timeout of 200 ms, in two forms that the counters showed (`timeouts=1`, `tlp=0`). (1) A SACKed FIN has no entry in the send log, so RACK never saw the delivery and the last segment before the FIN waited for the timeout; `Recovery::rack_on_sack` now uses the time of the last flight. (2) A retransmission lost at the tail needed more than two later segments SACKed to be found; `Scoreboard::detect_lost_rexmit` now takes `snd_max` and asks for no margin when everything that was sent is acknowledged. 500 of 500 runs passed with no timeout, the slowest at 19.08 Mbit/s, and the 90 percent threshold is unchanged.

### Shared page notes

- Module Development, "Watch out for": nothing for module authors. The lesson for anyone who writes a timer loop: a timer that can re-arm itself for `now` must not run in a loop that holds a lock at one reading of the clock.
- Testing: `tests/interop_kernel.rs` waits `timeout + 30 s` for a peer that holds a lock it needs for its own timeout. The wait is right, and a hang shows as 122 s, which is the signature of this bug.

## [2026-11-27] ingest | bug #696: apt-install.sh sets aside third party sources in its fallback

- From about 22:40 UTC on 2026-11-27 the hosted runner image's `packages.microsoft.com` apt source answered 403, so `apt-get update` failed all three attempts in every job that installs packages (seen on `module (ntp)` and `module (ldap)`).
- `tools/ci/apt-install.sh` now also renames every other `.list` and `.sources` file in the sources directory to `NAME.fps-ci-disabled` when its fallback runs. apt ignores that extension. CI installs only Ubuntu packages, and a successful first update still leaves every source alone.
- `tools/ci/test_apt_install.sh` checks both cases.

### Shared page notes

None.

## [2026-11-27] ingest | bug #688: the datapath hub keeps a TCP session that arrives before its call

- `Port::route` in `engine/fps-agent/src/transport.rs` used to hand back a TCP session whose host no call held, and the hub reset it after the handshake. A client that dialed a moment before the server side bound (`dns/tcp_fallback`, the segment flows of `hls/vod_segments`) failed with `unexpected_reset`.
- The port now parks such a session for `PENDING_GRACE` (2 s, the `OPEN_GRACE` of `fps-runtime`; at most 256 per port) and `subscribe` gives it to the call that holds its host. The hub resets the sessions whose grace is over. UDP ports keep dropping at once.
- `dns/tcp_fallback` and `hls/vod_segments` left the `excluded` lists of `profiles.yaml` and the pinned list in `engine/fps-agent/src/backend.rs`. `strike/conn_churn` (bug #689) stays.

### Shared page notes

- `docs/wiki/Transport.md`, section on the TRN-36 exclusion list: the table has two rows fewer (`dns/tcp_fallback`, `hls/vod_segments`) and "Three scenarios" becomes "One scenario"; the fix of both rows is bug #688 (`PENDING_GRACE` in `engine/fps-agent/src/transport.rs`).
- `docs/wiki/Module-Development.md`, Watch out for, "A TCP flow that follows another on the same port is reset on AF_XDP": replace the last sentence with "The hub of the agent now holds such a connection for 2 s (`PENDING_GRACE`, bug #688) and gives it to the flow that binds the port, so these scenarios run on AF_XDP. A server side that binds later than 2 s after its client dialed still sees the reset; bind the port earlier or start the client later with `after`."

## [2026-11-27] ingest | CTL-55: the controller shows the backend that ran

- The agent manager stores `run_backend` and `run_ports` of each heartbeat and emits an event when they change. Each run keeps, per agent, the selected backend of the inventory at the start of the run and the backend and bound XDP mode that the heartbeats of its plan reported.
- `Run.agents` of the REST contract (0.14.0) is filled in `getRun`, `listRuns`, and the run report. The CSV and HTML reports mark a run whose backend differs from the listed one. An unspecified backend is unknown and never the kernel backend.

### Shared page notes

None. `docs/wiki/Controller.md` carries the description. The pull request needs no regeneration: `agent.pb.go` and `api.gen.go` already hold the fields of CON-35.

## [2026-11-27] ingest | Bug 692: two mix entries of an example shared one server port

- `enterprise_mix_10g.yaml` and `port_locations.yaml` ran `web_browse` and `web_get` on one server pool, both on tcp 8080, and an agent refuses such a plan. `web_browse` now takes `server_port: 8081` in both examples and in the golden plan of the controller (option A of the issue, no contract change).
- `tools/contracts/validate.py` reports two mix entries that accept on the same transport and port of one server pool, when the scenario accepts on `{{ vars.server_port }}`.

### Shared page notes

For `docs/wiki/Module-Development.md`, "Two mix entries cannot share one server port": append "`tools/contracts/validate.py` reports the clash for a test configuration whose scenarios accept on `{{ vars.server_port }}` (bug 692)."

## [2026-11-28] ingest | bug #689: the own stack keeps a connection that was reset before accept

- In `engine/fps-tcp-own`, a client that connects and resets at once sends `RST|ACK` before its plain ACK of the SYN-ACK. The server still held the connection in SYN-RECEIVED and closed it without queueing it, so `accept` timed out (`strike/conn_churn`: 18 of 24 sessions failed on AF_XDP).
- `on_segment` in `host.rs` now completes the handshake when a reset acknowledges our SYN-ACK: the connection joins the accept queue of its listener, `accept` returns it, and the first read fails with `ConnectionReset`, as on a kernel. A reset without a valid ACK still drops a half open connection.
- The first CI run of `modules (strike)` still failed 6 of 24 sessions (`unexpected_reset` on the client side, `connect_timeout` on the server side). Cause: `connected` returned the reset as the error of `connect` when the server accepted and reset before the connecting task looked at its socket; a kernel's `connect` has succeeded at the SYN-ACK. A new `handshook` flag of the connection (set when the SYN-ACK arrives) makes `connect` succeed, and the first read or write fails with the reset. The datapath test `strike_conn_churn_runs_through_the_agent_on_the_datapath_without_a_failed_session` (`engine/fps-agent/tests/datapath_run.rs`, in memory, no root) runs the scenario through the agent: 16 of 47 sessions failed before the second fix, none after, and it fails 21 of 41 sessions on `main`.
- `strike/conn_churn` left the `excluded` list of `profiles.yaml` (the `excluded` key and the `drop_rules` of strike are gone, so its labels are scored again) and the pinned list in `engine/fps-agent/src/backend.rs`, which is now empty. Regression tests: four in `engine/fps-tcp-own/tests/own.rs` (one connection, one whose plain ACK is lost, 100 of them, and a connect that is reset before the task looks) and the agent test below.
- The structure check of the first CI run (`session_structure`, 3 of 25 conn_churn instances) failed because the first instance dialed its churned children on 8082 before any spawned server flow listened there, the own stack answered RST, and the runtime's retry of a refused connect made a 33rd churn connection. The agent now listens on the constant accept ports of the spawned TCP flows when the AF_XDP transport starts (`Assembly::spawned_tcp_ports` in `assemble.rs`, `DatapathTransport::prelisten_tcp` in `transport.rs`, called from `Prepared::start_on`); the hub parks an early session for `PENDING_GRACE` (bug #688) until the flow subscribes. Pinned by `a_port_that_is_listened_on_ahead_accepts_a_dial_that_comes_before_any_call` in `engine/fps-agent/tests/datapath_transport.rs` (the connect is refused before `prelisten_tcp`, and completes after). A spawned flow whose port is drawn at run time (the ftp data ports) is not pre-listened and keeps the lazy bind.
- `profiles.yaml`: the leftover `drop_rules` of dns (tcp 53, only `tcp_fallback` is TCP) and `drop_applications` of hls (`hls_playlist`, `hls_segment` on 8091 and 8092, only `vod_segments` uses them) are gone, so those labels are scored again. `test_finalize.py` follows.

### Shared page notes

- `docs/wiki/Transport.md`, "The exclusion list" (after the heading `#### The exclusion list`): replace the first paragraph and the table with: "The exclusion list is empty. `dns/tcp_fallback` and `hls/vod_segments` left it with bug #688 (a session that no call claims now waits for a subscriber of its host for 2 s, `PENDING_GRACE` in `engine/fps-agent/src/transport.rs`), and `strike/conn_churn` left it with bug #689 (the own stack keeps a connection that the peer reset after the handshake and before `accept` in the accept queue of its listener, `accept` returns it, and its first read reports the reset, as a kernel does; `on_segment` in `engine/fps-tcp-own/src/host.rs`). Every first party module with scenarios runs all of them on AF_XDP, and the kernel fallback of AGT-29 now serves only the plan shapes that the backend refuses (families, VLANs, pools), not scenarios." Delete the table. In the next paragraph, change "removing an entry puts the scenario back in the run" to "adding an entry under `excluded` takes a scenario out of the run" and "the unit test ... pins the names, and the package that fixes an entry updates it in the same pull request" to "pins the names (the list is empty today), and a package that adds or removes an entry updates it in the same pull request". In the strike row of the results table the sessions are now 20 for slowloris plus 20 for conn_churn; set it to: rounds 1, scenarios run 2, sessions started and succeeded 47 of 47 (24 conn_churn, 23 slowloris), sessions in the capture 815, checks scored conformance, parser errors, structure (47 instances, none failed). Source: artifact `afxdp-strike` of the `modules (strike)` job of `trn-afxdp-modules` on PR #703 (the older row said 1 scenario and 23 of 23).
- `docs/wiki/Agent.md`, the paragraph on the datapath transport (hub): add "When the run starts, the transport listens on the constant accept ports of the spawned TCP flows of the plan (`prelisten_tcp`, bug #689), so a child that dials before its server flow binds reaches a listener and waits for its call for `PENDING_GRACE`; a port that a scenario draws at run time keeps the lazy bind."
- `docs/wiki/Agent.md`, the `check_af_xdp` paragraph (line starting "`check_af_xdp` also refuses a mix entry"): replace "`strike/conn_churn` is on it today (`dns/tcp_fallback` and `hls/vod_segments` left it with bug #688), and the cause names the entry and the reason." with "The list is empty today (`dns/tcp_fallback` and `hls/vod_segments` left it with bug #688, `strike/conn_churn` with bug #689); when an entry exists, the cause names the entry and the reason." Replace "Delete an entry from the file when its fix lands, and the test in `src/backend.rs` that pins the names." with "Delete an entry from the file when its fix lands, and from the test in `src/backend.rs` that pins the names (`check_against` takes a list, so a unit test still covers the refusal)."
- `docs/wiki/Testing.md`, the sentence "The `trn-afxdp-modules` workflow runs it for every module that passes, one job per module (TRN-36); the scenarios on its exclusion list run on the kernel backend.": replace its end with "(TRN-36); no scenario is excluded since bug #689."
- `docs/wiki/Module-Development.md`: no "Watch out for" entry and no other change. Module authors need nothing new: a flow that resets right after connecting, matched by a server flow that accepts and resets, now runs on AF_XDP as on the kernel. In the paragraph that mentions `excluded` ("A scenario that the agent cannot run on AF_XDP yet goes under `excluded` with its reason (TRN-36)") add "The list is empty today."

## [2026-11-28] ingest | bug #707: an agent test prepares every file of contracts/examples/tests/

- New test `every_example_test_prepares_on_the_kernel_and_the_unforced_selection` in `engine/fps-agent/tests/fallback.rs`. It iterates `contracts/examples/tests/`, turns each file into a plan (`plan_in` and `modules_of` in `tests/common/mod.rs`, which now read dhcp4 pools, a missing seed, per mix entry pools, module settings, and the first party module tree for `dns/lookup_a` and `http1/single_fetch`), and prepares it on the kernel selection and on the unforced AF_XDP selection of the fake `virtio-guest` host. A file that is not in the `EXPECTED` table must prepare on the kernel and end on AF_XDP without a fallback, so a new example is covered with no change to the test.
- Results: `enterprise_mix_10g` ends on AF_XDP. Five `local/lo` files and `port_locations` run on the kernel fallback with their cause. `dhcp_clients.yaml` is refused on both selections (HST-04 text of `assemble.rs`): TRN-31 blocker, bug #708. No behaviour and no contract changed.

### Shared page notes

- `plan/work-packages.yaml`, TRN-31 (`depends_on`): add AGT-23, and see bug #708 for the decision on `dhcp_clients.yaml`.

## [2026-11-28] ingest | bug #710: apt-install.sh sets aside only the sources that failed

- The fallback of bug #696 renamed every non-Ubuntu source file after a failed `apt-get update`, including the zeek repository that the module and realism jobs add, so `zeek-core` could not install when the image's `packages.microsoft.com` source answered 403.
- `tools/ci/apt-install.sh` now keeps the output of each update and sets aside only the `.list`/`.sources` files that name a host from its `Failed to fetch` or `Err:` lines. A failure that names no host keeps every third party source. `tools/ci/test_apt_install.sh` covers both (17 checks).

### Shared page notes

None.

## [2026-11-28] ingest | bug #706: the agent's port clash message names the remedy

- `assemble` now says `mix entries X and Y both listen on tcp A:P; give one entry its own `server_port` in its params or its own `server_pool``. `engine/fps-agent/tests/fallback.rs` pins the remedy text; it was the only test that pinned the message.

### Shared page notes

None. Module Development ("Two mix entries cannot share one server port") does not quote the agent's message, so no text there changes.

## [2026-11-28] ingest | bug #705: validate.py port clash check covers every constant accept port

- `_check_server_ports` now reads the first flow's accept port when it is a literal or a single `{{ vars.<name> }}` (the entry's param of that name, else the scenario var default). Tests cover `sip_port`, a literal, an expression, and client_sim. The first-party modules and `contracts/examples/tests/` raise no new finding.

### Shared page notes

Module Development, "Watch out for", entry "Two mix entries cannot share one server port": replace the last sentence with: "`tools/contracts/validate.py` reports the clash for a test configuration whose scenarios accept on a literal port or a single `{{ vars.<name> }}`, such as `server_port` or `sip_port` (bugs 692 and 705)."

`docs/wiki/Contracts.md` was updated in this PR with the same scope change.

## [2026-11-28] ingest | bug #712: encryption check no longer loses a session to a protocol registered on its client port

- The encryption check ran tshark with `-d tcp.port==<server port>,tls`. A STARTTLS session starts in clear text, TLS rejected it, and tshark gave it to the dissector of the client port. Port 40000 is SAP NI in Wireshark, so a sampled session on that port had no ClientHello (7 of 8 decrypted on PR #709). `TsharkTlsProbe.observe` now also decodes the client ports of the sampled sessions as TLS. A test moves a fixture session to port 40000.

### Shared page notes

Module Development, "Watch out for", add: "**A capture check loses a session on one client port in a run.** tshark decodes a port with `-d` and offers a segment that the first dissector rejects to the dissector of the other port of the pair, and Wireshark registers protocols on ephemeral ports (40000 is SAP NI). A STARTTLS session, whose clear text start TLS rejects, then showed no ClientHello and the encryption check decrypted 7 of 8 sessions only in runs that used that port. The check now decodes the client ports of the sampled sessions as TLS as well. If you write a tshark based check, bind both ports of a session or list the registered ports with `tshark -G decodes` (bug 712)."

## [2026-11-28] ingest | bug #716: the other tshark -d bindings of realism are not exposed to a registered client port

- After #712, every `tshark -d` use under `realism/` was checked with Wireshark 4.2.2 by moving a session of the smtp, imap, http1 and http2 fixtures to client port 40000 (SAP NI). `decrypted.py` decodes TLS ports as TLS, which accepts any ClientHello, and STARTTLS ports as smtp or imap, which accept the clear text start and upgrade, so nothing reaches the client port. `messages.py` decodes the server port as the protocol of a plain text view, and the counts stay the same. No code changed; `test_a_client_port_that_wireshark_registers_loses_no_starttls_session` guards the choice. `classifier.py` `-d` is an ndpiReader flag, not tshark.

### Shared page notes

none

## [2026-11-28] decision | bug #708: the DHCP example, TRN-31, and two new packages

- The vetting agent decided under D13 (read at main 060ecc5): `contracts/examples/tests/dhcp_clients.yaml` gets fixed, not exempted. New CON-36 gives each arm its own interface and the server pool a gateway. New TRN-37 adds DHCP leases on the datapath (fps-datapath answered DHCP frames with `Unsupported`, and the own stacks read addresses from the pool prefix, a gap no package owned). AGT-23 is rewritten for the datapath and depends on both. DHCP stays a user space feature in v1, and the kernel backend keeps refusing it.
- TRN-31 depends on AGT-23 now. Its acceptance says that an unforced agent runs every example and refuses none. A file whose shape the datapath serves runs on AF_XDP; any other runs on the kernel fallback with the backend and cause reported (CON-35), which counts as run. That covers the five `local/lo` examples and `port_locations.yaml`.
- Paths outside a package's workstream (the `fps-agent` tests that pin `TRANSPORT_AVAILABLE` for TRN-31, the compiler golden for CON-36) are made by the coordinator in the same pull request, like the workflow changes of TRN-31.
- For the owner, not a blocker: after the flip every plan with more than one client or server pool runs on the kernel backend, because the datapath serves one pool per side. Lifting that is a separate, undecided package.
- Contingency: if QA-06 and every other TRN-31 dependency are done while TRN-37 or AGT-23 is still open, the coordinator returns to the vetting agent, and a named exception for dhcp_clients.yaml is then acceptable.

### Shared page notes

None.

## [2026-11-28] ingest | bug #704: controller refuses two mix entries on one server port

- `compiler.Compile` and the configuration validator now apply the rule of `tools/contracts/validate.py` `_check_server_ports`: first flow only, accept port a literal or a single `{{ vars.<name> }}` (entry param, else scenario var default), key of transport, server pool (empty means the first server pool) and port, app_sim and server_sim only. A clash is an error at `/profile/mix/<i>` that names both entries and says to give one its own `server_port` param or `server_pool`.
- The compiler test configurations `pinned_port.yaml` and `uneven_pool.yaml` gave web_get and web_browse one port, and now give web_browse `server_port: 8081`. Their golden plans changed by that param only.

### Shared page notes

Module Development, "Watch out for", entry "Two mix entries cannot share one server port": append "The controller refuses such a configuration too, at compile time and in configuration validation, with an error at `/profile/mix/<i>` (bug 704)."

## [2026-11-28] decision | AGT-23: a virtual source pool mapped on the live lease boards

- The vetting agent accepted under D13 the AGT-23 design that its worker proposed. The leases exist only after the datapath starts, so `assemble` gives a client pool that leases a virtual static pool in 240.0.0.0/4, which only encodes the host index the selector picked. `DatapathTransport::connect` and `connect_datagram` map it, by the pool and never by the address range, to the address the host holds on the live lease board at each connect.
- 240.0.0.0/4 (class E), not 100.64.0.0/10: a CGN lab leases from 100.64.0.0/10, so a missed mapping there would connect from another host's real lease silently, while class E is never leased and fails closed.
- A host without a lease fails its session naming dhcp4, the pool and the host index, with no frame sent, and the virtual address reaches no frame, capture, report, label or error text. The DHCP seed is the run's effective seed.
- AGT-23 waits for bug #724 (`LeaseMonitor::boards` in fps-datapath). The deliverable "Pools::addresses reads the lease table" is replaced, and the neighbor table deliverable is obsolete since TRN-37.
- Known debt: the virtual pool encodes a host index as an address because `SourceHosts` and the transport trait live in `engine/fps-runtime/`.

### Shared page notes

None.

## [2026-11-28] ingest | CON-36 The DHCP example names a port for each arm

CON-36 (issue #721, bug #708) changes `contracts/examples/tests/dhcp_clients.yaml`: `client0` is `local/eth1`, `server0` is `local/eth2`, the `servers` pool has the gateway `48.0.0.254`, and the header comment says what the network must provide (a DHCP server on the segment of `client0`, a route from the leased subnet to the servers) and that the file needs a user space backend. The vetting agent approved it under D13. No schema, proto, OpenAPI, or version moves. `tools/contracts/test_contracts.py` pins the ports, the gateway, and the header, `contracts/README.md` names the change, and `contracts/changes/CON-36.md` lists the consumers with AGT-23 first.

Decisions.

- The gateway `48.0.0.254` is the last address of the pool prefix, so it cannot collide with the one server, which takes the first address.
- The `EXPECTED` row of `dhcp_clients.yaml` in `engine/fps-agent/tests/fallback.rs` should hold as `Refused`: `pool_of` refuses a DHCP slice before any backend or interface check, so both selections still end on the `dhcp4` cause. AGT-23 changes the row.

### Shared page notes

- Controller golden (outside CON, the coordinator applies it in this pull request): `controller/internal/compiler/compile_test.go`, case `dhcp_clients`, `Interfaces: []string{"lo"}` becomes `Interfaces: []string{"eth1", "eth2"}`. In `testdata/dhcp_clients/local.json`, port `client0` `"interfaceName": "lo"` becomes `"eth1"`, port `server0` `"interfaceName": "lo"` becomes `"eth2"`, and the `servers` host pool gets `"gateway": "48.0.0.254",` between `"count": 1,` and `"macBase": "02:00:01:00:00:00"`.

## [2026-11-28] ingest | bug 727 The opener may report holes when the link drops frames

Issue #727: the row "kernel client to own server, 1% loss and 20 ms, loss switches on" of `interop_kernel` failed once with "the opener has no holes to report".

Cause. The own acceptor answers with 8 bytes and a FIN, and the FIN always leaves in a segment of its own, so two segments take up sequence space. At 1 percent loss the answer can be lost while the FIN arrives (a hole) or arrive twice after a retransmission (a duplicate report), and the kernel opener then sends SACK blocks. The own server sent nothing it should not. Shown from the code and the send path; the sandbox has no netem, so there is no capture.

Fix. `wiretap::violations` keeps `opener.sack_segments == 0` on a link without loss and, with loss, bounds it by the acceptor's data segments plus two. The check is not dropped.

Evidence. The unit test of the bound. The 50 run loop could not run in the sandbox (`tc qdisc add ... netem`: unknown qdisc kind); the PR's CI runs the row.

### Shared page notes

- Testing: none. Module Development: none.

## [2026-11-28] ingest | TRN-37 DHCP leases on the datapath

TRN-37 (issue #720, bug #708) runs the DHCP clients of HST-04 on the datapath. `DatapathConfig::dhcp` turns them on for the arms whose pool leases (`HostPool::dhcp`), each arm gets `DhcpHosts` as its DHCP hook, and `Datapath::wait_leases` (or `leases().wait_async()`) is the lease phase: it ends when every lease is bound or at the timeout with `LeaseTimeout`, an error that names dhcp4 and the bound count of each pool. A new `LeaseBoard` in `fps-tcp-own` carries the lease table with its generation. The stations of the own TCP stack and of the UDP layer, the ARP responder of the splitter, the connector, and the route of the arm read the board and follow the generation, so the route takes its subnet and router from the lease. [Transport](../Transport.md) has the design under "DHCP leases on the datapath (TRN-37)".

Acceptance. In the QA-01 harness with a DHCP server in the router namespace, `engine/fps-datapath/tests/dhcp_harness.rs` binds eight client leases and runs eight own stack sessions of 64 KiB from the leased addresses to the static server pool through the kernel router, none failed. `tests/dhcp_memory.rs` covers the same on in memory links with no root, and the timeout error ("dhcp4: 0 of 3 leases bound after 400 ms").

Decisions.

- `HostSlice`, `Pools`, and `Lane` keep their fields, because `fps-agent` builds them with struct literals and AGT-23 owns that crate. The lease table travels as `Leases` (`Pools::leases()`) beside them, `OwnStack::with_links_pools_and_leases` takes it, and `HostSlice::address_leased` reads a `LeaseTable`. Adding a field to any of them would break the build of `fps-agent`.
- The board publishes one table clone per pass of the queue and builds its `Responder` snapshot lazily once per generation, so the hook does not rebuild a table per lease.
- The route of an arm follows the first lease with a mask and the first with a router. Per host routes are not built.
- `PoolError::Board`, `DatapathError::{DhcpOff, DhcpSetup, LeaseTimeout}` are new. `Pools::tables()` now accepts a DHCP pool (empty leased table) where it returned an error before, which is why `DhcpOff` exists: a leasing pool with no settings would otherwise run with no hosts.

Findings.

- The harness has the two arms in two namespaces, and one process cannot open AF_XDP on both. The test moves the server arm interface (`eth0` of the server namespace) into the client namespace as `eth1`, which leaves the router side as the harness made it. No change to `tests/harness/` was needed.
- `fps-hosts` needed no change.

### Shared page notes

- Testing: add `cargo test -p fps-datapath --test dhcp_memory` (no root) and `--test dhcp_harness` (root or `sudo -n`, `ip`, AF_XDP; honors `CI=true` and `FPS_REQUIRE_AFXDP=1`) to the transport tests line, with one sentence each as in Transport "DHCP leases on the datapath (TRN-37)". Both run in the `rust` job of `ci.yml` with no workflow change.
- Agent (AGT-23): use `DatapathConfig::dhcp`, `Datapath::wait_leases` or `leases().wait_async()`, and read `Datapath::leases().report()` for the error text. The route and the neighbor table follow the leases inside the datapath, so the agent builds no `Route` and no `NeighborTable` for a DHCP arm. `Pools::leases()` gives the boards if the agent needs the addresses (`LeaseBoard::addr_of`, `snapshot().leases()`) for the capture filter.
- Module Development: no change.
- Work Packages and Implementation Plan: no change.

## [2026-11-28] ingest | bug-724 LeaseMonitor::boards

Added `ArmBoard` and `LeaseMonitor::boards()` to fps-datapath (#724) and named the accessor in the TRN-37 section of Transport.

### Shared page notes

None.

## [2026-11-28] ingest | AGT-23 The agent leases the addresses of a DHCP pool

AGT-23 (issue #635, bug #708) lets the agent run a client host pool with `dhcp4` on the AF_XDP backend. `backend::datapath_config` sets `DatapathConfig::dhcp` with the seed of the run, `launch` waits for `Datapath::wait_leases` before any worker starts (a timeout fails the start with the `LeaseTimeout` text of the datapath, which names dhcp4, the pool, and the bound count), `layout` accepts a leasing client pool and refuses a leasing server pool, and the kernel backend refuses the plan at `prepare` with an error that names dhcp4 and, for an unforced agent that fell back from AF_XDP, the cause of the fallback (`backend::check_kernel_dhcp`). [Agent](../Agent.md#dhcp-client-pool) has the design.

Acceptance. `engine/fps-agent/tests/afxdp_dhcp.rs` runs `contracts/examples/tests/dhcp_clients.yaml` (phases shortened to 4 s, objective lowered to 20 sessions per second) through a forced AF_XDP agent in two namespaces with a DHCP server in the router namespace. All 200 clients lease, the last first ACK precedes the first SYN at the server arm, 84 of 84 sessions pass on both sides, every client address that a packet socket on the server arm saw is a leased one, and none lies in 240.0.0.0/4. The `EXPECTED` row of `tests/fallback.rs` for dhcp_clients.yaml now asserts AF_XDP with no fallback on the unforced selection and the dhcp4 refusal on the kernel selection, and the `Refused` outcome is gone from the table.

Decisions.

- The leases exist only after the datapath starts, so a leasing client pool gets a virtual static pool in 240.0.0.0/4 in `assemble` (vetting agent, 2026-11-28T0730). `DatapathTransport` holds a `LeaseMap` exactly when the client pool leases, and maps the encoded host index to `LeaseBoard::addr_of(index)` (the absolute index) of the live boards (`LeaseMonitor::boards`, bug #724) at each connect. A host with no lease fails with dhcp4, the pool, and the host index and sends no frame. The deliverable "Pools::addresses reads the lease table" and the neighbor table rebuild are replaced by this and by the datapath, which follows the generation.
- A leasing pool turns `DatapathConfig::neighbors` on, because the router of a lease is a next hop that the datapath resolves.
- The capture filter reads the live boards through `portfilter::LeaseCell`, which the session fills after `start_backend`. It keeps none before.
- `socket2` (with `all`) is a dev dependency of `fps-agent` for the DHCP server and the packet socket of the test, so `Cargo.lock` gains one edge and no package.

Known debt: the virtual pool encodes a host index as an address because `SourceHosts` and the transport trait live in `engine/fps-runtime/`.

Findings.

- The unit test that the mapping reads the board at each connect uses a fake `LeaseLookup`, because a `LeaseTable` can be filled only inside `fps-hosts` (`set` is crate private). The real boards are exercised by the harness test.
- `family_of` had to treat a pool with `dhcp4` and no prefix as IPv4, or `layout` refused it as having no prefix.
- The disk of the worker machine filled while the test binaries of `fps-agent` linked (about 700 MB each); building one test target at a time and deleting the binaries fixed it.

### Shared page notes

- Testing: add `cargo test -p fps-agent --test afxdp_dhcp` (root or `sudo -n`, `ip`, AF_XDP; honors `CI=true` and `FPS_REQUIRE_AFXDP=1`) to the agent test list: dhcp_clients.yaml through a forced AF_XDP agent with a DHCP server in the router namespace. It runs in the `rust` job of `ci.yml` with no workflow change.
- Transport: no change. The DHCP section already says what the datapath does.
- TRN-31 and Implementation Plan: AGT-23 is complete, so the DHCP dependency of TRN-31 holds and bug #708 closes. The coordinator makes the `fps-agent` test changes of TRN-31 (`TRANSPORT_AVAILABLE` pins) in its pull request; `EXPECTED` in `tests/fallback.rs` no longer has a row that every backend refuses.
- Module Development: no change.
- Cargo.lock: the only shared file that changed, by the dev dependency edge of `fps-agent` on `socket2`.

## [2026-11-28] ingest | bug 699 The own server acknowledges every second segment on arrival

Issue #699: the rows "kernel client to own server, kernel options off, bottleneck" and "own options off, bottleneck" of `interop_kernel` sometimes ran at 0.6 Mbit/s (25 s instead of 1 s) and passed, because they had no goodput floor. In the sandbox (`ip` and `tc` installed, veth and tbf) the rows were slow in 18 of 40 runs.

Cause. The server did not stall: no zero window (the field read 65535 all the time, the buffer is 1 MiB), no persist state, no delayed ACK timer (`delayed_acks` 0), and it answered every segment. The ACK cadence was wrong. `Host` acknowledged in order data once per flush, and the flush runs once per batch of frames that a pump pass takes from the link, so one ACK covered 4 to 8 segments, and after a hole 20 to 38. A stretch ACK opens the window of a sender (44 segments without window scaling) at once, the sender sends the burst back to back, and the 32 KiB tail drop queue drops it (205 of 955 segments in one run, read at the router). A kernel sender without SACK then repairs one hole per round trip, loses a retransmission into the full queue (`ss -ti`: `retrans:0/4 lost:1 sacked:22`, then silence), and waits for the retransmission timeout, which doubles (200 ms, 400, 800, up to 6.9 s in all). In the slow run the own server held 160 to 270 segments out of order, in a fast run 0 to 60.

Fix. `Host::handle` sends the ACK at once for a segment that arrives while an ACK is owed (`O_UNACKED` or `ack_pending`), so at least every second full sized segment gets its ACK (RFC 5681 section 4.2) inside one batch too. The unit test `a_batch_of_segments_gets_an_acknowledgment_for_every_second_one` feeds five segments before the flush and fails without the fix (no ACK before the flush). Kernel client rows without SACK, sandbox, before and after: 18 of 40 rows below 6 Mbit/s, and 8 of 60.

What is left is the kernel sender. Kernel to kernel with the options off on the same link (no own stack) ran at 1 Mbit/s in 30 of 100 runs, because the sandbox kernel sends with BBR. With CUBIC the rows ran at 19.4 Mbit/s in 40 of 40 runs even before the fix, and 43 of 43 after it. The rows without SACK therefore pin the kernel peer to CUBIC (`KernelInteropConfig::kernel_cc`, `--cc` of the peer), as the TRN-34 results already do, and the rows of the own server without SACK have a goodput floor of 9 Mbit/s (they run at 13 to 19.5). The test also removes stale `fpsix*` namespaces at its start.

Evidence: 100 runs of the whole binary in the sandbox with BBR as the host default: see the pull request. The two own server rows ran at 19.3 to 19.5 Mbit/s in every run, and the run took 9.0 s (minimum 8.9, maximum 9.1).

Not fixed, found on the way: the own sender without SACK ("own client to kernel server, own options off, bottleneck") ran at 4.56 Mbit/s once in about 100 runs (858 data segments for 720). It has no floor, and the floor above is only for the own server.

### Shared page notes

- Testing: `interop_kernel` rows without SACK pin the kernel peer to CUBIC and the rows of the own server without SACK need 9 Mbit/s; the test removes stale `fpsix*` namespaces at its start, so two instances must not run at once.
- Module Development, "Watch out for": nothing for module authors.

## [2026-11-28] ingest | bug 637 A refused certificate does not always end the agent

Issue #637: `a_certificate_that_the_controller_refuses_is_a_permanent_failure` (mtls.rs) timed out once in CI.

Cause. A real agent bug. `session` bounded the dial but not the `Register` call or the opening of the session stream. In about 1 run in 400 the connection closed during the setup and `Register` never completed with an error (debug prints: stuck in `Register`; `ss`: no established connection, both sides gone). No session ended, so `RedialPolicy` never ran and the redial limit never applied: the agent waited forever.

Fix. Both calls run under `CALL_TIMEOUT` (5 s). A timeout is the transient `Lost::Unanswered`, so the redial policy bounds it, and the next dial sees the close and ends permanently as before. The test is unchanged.

Evidence: 6 failures in 2500 runs before, 0 in 3000 runs under CPU load after.

### Shared page notes

- Module Development, "Watch out for": nothing for module authors.
- Agent page (if it lists session timeouts): `Register` and the session open are bounded at 5 s; a timeout is a transient failure that counts against the redial limit.

## [2026-11-28] ingest | bug 669 Flaky port range test in the kernel backend

Issue #669: `port_range_limits_sessions_per_destination_and_shares_ports_across_destinations` (fps-backend-kernel, loopback.rs) failed once in CI with EADDRNOTAVAIL on local port 41003.

Cause. A test bug. The test needs four exact local ports and used 41000 to 41003, which lie inside the kernel ephemeral range (32768 to 60999). Any other socket on the machine (a parallel test thread, another test binary, an outgoing connection) can hold one of those ports, and then `connect` from that port fails with EADDRNOTAVAIL. Reproduced deterministically by holding a wildcard listener on 41003: the test fails the same way.

Fix. The kernel ignores an `IP_LOCAL_PORT_RANGE` outside `ip_local_port_range`, so the block must stay inside the ephemeral range (a first attempt below it failed 92 of 92 runs). The test now reads the range at run time, picks a time-based block away from its edges, and uses the first block whose four ports all bind (`free_port_block`). A port can still be taken between the probe and the connect, so the scenario reruns with a new block (up to 5 attempts) when a connect that must succeed gets EADDRNOTAVAIL; all assertions must hold in the final run. The assertions are unchanged.

Not changed: `loopback.rs` still has two ranges inside the ephemeral range (40000-44999 and 42000-42099). They are wide and only need some free ports, so they do not fail on a single taken port; a successor can move them if they ever flake.

### Shared page notes

- Module Development, "Watch out for": a test that needs exact local ports in a `IP_LOCAL_PORT_RANGE` must pick a free block inside `ip_local_port_range` at run time (the kernel ignores a range outside it); a fixed block can be held by any socket and gives EADDRNOTAVAIL (bug 669).
- Testing page: same advice for test authors.

## [2026-11-28] ingest | bug 732 The own stack reads the clock before every step of a pump pass

Issue #732: the TRN-34 bound (own retransmissions <= 2 x kernel + 8) failed on the short queue under CUBIC.

Where. Rows on tbf, no netem (sandbox). Own client with the TRN-34 switches against the kernel server, baseline: kernel client to own server, bottleneck with tail drop. Kernel CUBIC: 7 to 13 segments sent again (median 8, 3 percent of runs 24 to 38). Own before the fix: median 6, but 5 of 60 runs at 31 to 51 (bound about 22). Under BBR (sandbox default) the kernel sends 100 to 140 again and the bound means nothing, so the baseline row now pins CUBIC.

Not spurious. In a bad run the router's tbf dropped 41 packets and the own sender sent 43 again. The bad runs overshoot the queue (flight of 40 segments into a queue of 22).

Cause. `Inner::pump` read the clock once and ran passes until nothing moved. A pass runs for milliseconds in the unoptimized test build (65 us per segment), and the ACKs of a burst arrive during it. Segment and ACK got one instant, so round trip samples read 1 us (`max(1)`), and the smallest round trip of HyStart became 1 us, which made the delay rule useless. The ACK train rule also broke when two ACK batches were more than 2 ms apart. The exit then came at a window of 40 segments instead of 17.

Fix. `Inner::pump` takes the clock and reads it before each of the four steps. The test `a_pump_pass_reads_the_clock_before_each_of_its_steps` fails without it (1 read, not 4).

After the fix (CUBIC, rows only): own median 5, 9 at the 99th percentile; 2 outliers in about 485 runs (131; 27, where a 2.6 ms gap between ACK batches ended the ACK train late). Whole binary, sandbox with BBR host default: 2 failures in 105 runs, one the bound (own 92, kernel 25) and one the existing floor of the own server without SACK (3.09 Mbit/s, bug #699 again, not touched here). The bound is not changed. If the vetting agent wants it tighter in practice, the evidence supports comparing with the larger of two kernel runs, because the kernel baseline has the same heavy tail.

### Shared page notes

- Testing: the TRN-34 baseline row (kernel client to own server, bottleneck with tail drop) pins the kernel to CUBIC.
- Module Development, "Watch out for": nothing for module authors.

## [2026-11-28] ingest | bug 735: the AF_XDP realism capture no longer drops frames from its tcpdump ring

Issue #735: http1 on AF_XDP decrypted 79 of 80 TLS sessions (run 46153734448, PR #734).

Where. Session 79 of the report, 10.1.0.4:10078 to 10.2.0.1:8445 (TLS 1.2). The capture holds its SYN exchange, ClientHello and the server flight, then nothing: tshark read 0 of 2 Finished messages. It is the only one of 196 TCP streams without a FIN or RST. The key log had all 80 sessions and the session sits at 3.1 s of 24.4 s, so neither the key log nor the capture boundary. The agent counters say the session completed (client tx equals server rx for all 26 TLS 1.2 sessions), so the frames were on the wire and tcpdump on wc missed them: a hole of about 2 ms.

Cause. `tcpdump -s 0 --immediate-mode` with the default 2 MB buffer has about 30 ring slots (buffer divided by the 262144 byte snaplen). A tcpdump that is not scheduled for a few milliseconds while the agent polls loses the rest of a burst. A stopped tcpdump with these options dropped 28 of 60 frames in a test; with `-s 9216 -B 65536` none.

Fix. `module-afxdp.sh` runs tcpdump with `-s 9216 -B 65536`, prints its log, and fails with the drop count if tcpdump dropped any packet or did not report one. The encryption threshold is unchanged. Test: `engine/fps-datapath/realism/test_capture_ring.py`. The kernel run's `capture.sh` uses its own tcpdump options (not checked here).

### Shared page notes

Module Development, "Watch out for", add: "**A capture check reports a session cut in the middle when tcpdump drops frames.** tcpdump in immediate mode holds buffer / snaplen frames in its ring, so `-s 0` with the default 2 MB leaves about 30 slots, and a tcpdump that is not scheduled for a few milliseconds drops a burst. One TLS session then lacked its Finished messages and the encryption check decrypted 79 of 80 sessions. Use a snaplen near the frame size and `-B` of tens of MB, and fail the run when tcpdump reports dropped packets (bug 735)."
