# Tracebox repository guidance

## Purpose and scope

Tracebox is offline Android diagnostic infrastructure. Keep integration small,
defaults dependable, and recovery predictable. Most people should encounter
Tracebox only when they need to understand a failure or choose what to share.
Protect host startup, responsiveness, process lifetime, privacy, and data first.
Tracebox owns no analytics, remote monitoring, remote configuration, networking,
or upload implementation. Bound every queue, retry, allocation, parser, archive,
and storage class. Keep ordinary disk I/O off the main thread. Avoid wakelocks,
handler polling, and idle maintenance loops.

Read the [architecture](docs/architecture/tracebox-design.md),
[foundation contracts](specs/foundation-contracts.md),
[implementation plan](docs/implementation-plan.md), and applicable ADRs before
changing a subsystem. Apply explicit ADR supersessions and check the current
implementation, tests, and artifact provenance before describing what ships.
Use the [change review guide](docs/project/diagnostic-change-review.md) to find
the relevant owners, tests, and limits of existing evidence.

## Collection, storage, and history

- Use generated structural records for machine-readable events. Author them in
  `schema/events.json` and regenerate Kotlin, C, Rust, wire, and disclosure
  consumers with the [schema compiler](schema/README.md). Declare stable IDs,
  semantics, privacy class, encoded limits, retention, transformation, package
  visibility, and Direct Boot eligibility. Preserve released v1 contracts and
  reserved IDs. Append new events with fresh IDs. Review schema changes with an
  old-data and decoder compatibility plan.
- For ordinary logging, use bounded, developer-authored compile-time
  `LogTemplate` constants plus privacy-classified `LogArgument`s. Preserve
  embedded lint, runtime gating before rendering, and fail-closed classification
  of unknown strings and objects. Apply privacy before rendering untrusted
  values, mirroring to Logcat, or writing durable data. Credentials, precise
  locations, arbitrary tracked content, URLs, and sensitive paths have no place
  in ordinary collection. Redaction and a `public` wrapper do not authorize
  collecting them. Exclude throwable messages and arbitrary object dumps. Use
  bounded structural evidence for exceptions and low-volume performance facts.
- Keep raw artifacts in bounded, app-private C2 quarantine. Structural summaries
  use approved fields. Strip private IDs or replace them with deterministic
  package-local references. Preserve capture-time raw eligibility and known-ID
  encoding scans at raw export boundaries. The current public `STANDARD` package
  excludes raw artifacts. An architecture option does not establish a supported
  collection or export path.
- Enforce persisted policy, process acknowledgements, and deletion fences across
  admission, import, reads, export, and cleanup. Tightening takes effect before
  success. Loosening cannot make an earlier ineligible OS artifact eligible.
  Keep owned CE/DE roots, ownership markers, symlink guards, role/UID quotas, and
  recovery reserves. Disabled whole-store deletion keeps the deny state and
  pending journal on failure. Report completion only after in-scope owned
  diagnostic data is inaccessible and deletion has completed.
- Keep locked-boot capture opt-in, generated C0 only, and bounded in DE storage.
  Preserve unlock import, idempotent replay, and restart recovery. Validate
  lengths, schema, and checksums before trusting bytes. Recover the complete valid
  prefix, isolate corrupt data, and rebuild derived state from authoritative
  records. Retire source evidence only after the validated destination is
  durably recoverable.
- Run `recentDiagnostics` on an IO dispatcher from the storage-coordinating
  runtime. Return only ordinary, privacy-transformed evidence for the current
  epoch and deletion fence, including earlier queued local writes when available.
  Keep raw artifacts and private storage identities out of results. Apply event
  and observation-time filters before bounded selection. Preserve the 2,000-record
  cap, oldest-first order, and explicit `Unavailable` for inaccessible storage.
  Observation time is the segment's durable timestamp. Browsing grants no export
  authority.

## Capture and evidence integrity

- Keep JVM uncaught and handled exceptions, live ANR observations, OS exit
  reconciliation, Crashpad, and Rust panics as distinct sources with bounded
  collection and explicit availability. Preserve source, capture or observation
  time, process role, and build identity. Use monotonic clocks for durations.
  Keep observations, inferred causes, and missing evidence distinguishable.
  A watchdog stall is a candidate or recovered stall. Only OS
  `ApplicationExitInfo.REASON_ANR` confirms ANR on API 30 and newer. Keep missing
  stacks, unsupported sources, mismatched symbols, and failed capture explicit.
- Keep Crashpad capture-only, with one non-exported `:tracebox_handler` and
  bounded private same-UID IPC. Preserve handler coexistence, death detection,
  bounded restart/cancellation, and degraded emergency fallback. Keep host
  initialization and dependency injection out of the handler. Preserve stream
  allowlists, raw quarantine, and journaled handoff. Keep fatal signal work
  async-signal-safe, using the [fixed emergency slot](specs/emergency-record-v1.md),
  preopened descriptor, alternate stack where registered, recursion guard, and
  exactly-once prior-action chaining or Android re-raise. No allocation, locks,
  unwinding, complex JNI, or general-purpose persistence in a signal handler.
- Preserve size/version-prefixed append-only native structs, `_v1` symbols,
  checked pointer/length pairs, and typed status results. Keep unsafe Rust at
  reviewed FFI boundaries. Preserve bounded panic metadata and existing panic
  behavior without formatting messages or unwinding across C/JNI. Production
  Rust release uses abort behavior. Keep destructive probe behavior in fixtures.
  Require exact build identity for offline retracing and symbolication.

## Package approval and optional UI

- Finalize the deterministic `.tbdiag` before review. Preserve the v1 `STORED`
  ZIP profile, canonical CBOR manifest, generated schema fingerprint, and bounded
  parser rejection rules. Decode disclosure from those exact bytes and bind
  fresh, explicit user approval to the digest, request, current policy, and
  applicable protection and recipient. Only Tracebox issues the production
  approval capability. Save, share, and host transfer use only the exact
  approved bytes and reject stale or mismatched approval.
- Keep one live created package per runtime and the 64 MiB approved-package cap.
  Preserve format and parser bounds, scoped read access, explicit `close()`, owned
  byte disposal, and bounded staging with expiry and cleanup. Replacement, policy
  changes, deletion, runtime shutdown, and final UI disposal retire applicable
  capabilities. Preserve a valid pending save across same-process recreation and
  require fresh review if it is lost or invalidated. Keep SAF partial-copy and
  cancel outcomes truthful. Use a narrow read grant for Sharesheet handoff and
  expose accurate attachment metadata. A chooser handoff does not prove delivery.
  Files already handed to external destinations are outside Tracebox deletion.
- The host may supply `TraceboxDiagnosticUploader` for a user-initiated transfer
  after approval through scoped access. Endpoints, authentication, and delivery
  belong to the host. Tracebox adds no `INTERNET` permission, network dependency,
  delivery scheduler, client, or background retry. State what the external
  provider or recipient may do with the bytes.
- Use Material 3 Expressive for Tracebox-owned Compose surfaces. Honor the host's
  semantic theme and use restrained, interruptible, physics-based transitions
  with stable actions and a reduced-motion path. Use public spring primitives
  where the pinned Material baseline lacks a public Expressive API. Verify API
  availability before proposing dependency changes. Keep the existing non-Compose
  review path available to managed-only consumers.
- Make browsing, approval, save/share, deletion, and recovery understandable and
  accessible. Explain what is included, material omissions or transformations,
  sensitive content, and destination implications before confirmation. Keep the
  exact technical facts reachable. Preserve localization, focus, accessible
  controls, large text, insets, and recovery from unavailable, stale, cancelled,
  partial, or failed states. UI defaults never overwrite persisted policy.

## Integration and qualification

- Keep the base managed AAR independent of Compose and native capture. Preserve
  optional artifacts, the explicit native install opt-in, API 23+ with the
  documented NIO desugaring, published ABIs, and consumer R8/lint behavior. Prefer
  small APIs and existing types. Verify managed-only dependency closure and test
  enabled optional modules through the relevant consumer path.
- Use the Gradle wrapper and locked Gradle, Android, Rust, and Crashpad inputs.
  Keep the single required Linux readiness job and separate manual native rebuild,
  packaged no-network, and rootable emulator qualification paths. Preserve
  dependency verification, native input hashes, notices, and privacy lint.
  Follow [releasing](docs/releasing.md) for immutable annotated alpha tags, the
  changelog, ten verified AARs, checksums, and clean Maven consumer resolution.
- Match tests to the risk. Cover affected failure boundaries with fault injection,
  resource pressure, process restart, policy/deletion races, malformed packages,
  exact-byte disclosure, and consumer tests as applicable. Measure overhead when
  making performance claims. Preserve hard bounds even where numerical targets
  are advisory. Keep the required scenario manifest and final release review.
- Attribute each result to the tested source, artifact, toolchain, and endpoint.
  Distinguish static, host, emulator, native build/packaging, and physical-device
  results. `PERSONAL_RELEASE_READY` requires the established host/static gates
  and representative rootable API 36 `x86_64`, 4 KiB smoke under ADR-0009/0010.
  Preserve other lanes as advisory and historical failures as recorded. Never
  infer runtime or certification claims from compilation or a downstream smoke.
