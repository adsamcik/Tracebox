# Reviewing Tracebox diagnostic changes

Use this guide with the [repository rules](../../AGENTS.md). Record which
contract changes, which failure boundaries the change touches, and what was
actually verified. Keep version-specific results with their provenance in
[`evidence/`](../../evidence), the [traceability index](../traceability/README.md),
or the relevant consumer report.

## Where to make and verify changes

| Contract | Owning code and verification |
| --- | --- |
| Recording and interoperability | [`schema/`](../../schema), [`tooling/schema-compiler/`](../../tooling/schema-compiler), [`tracebox-api`](../../android/tracebox-api), and [`tracebox-lint`](../../android/tracebox-lint) own the typed contracts, generated artifacts, and static-template enforcement. [ADR-0011](../adr/0011-runtime-logging-privacy-and-optional-ui.md) defines ordinary logging alongside generated records. |
| Runtime and recovery | [`tracebox`](../../android/tracebox) orchestrates installation, policy, and history. [`tracebox-core`](../../android/tracebox-core), [`tracebox-storage`](../../android/tracebox-storage), [`tracebox-directboot`](../../android/tracebox-directboot), and [`tracebox-anr-exit`](../../android/tracebox-anr-exit) own coordination, durable storage, locked-boot admission, and ANR/exit evidence. Use their host cases and the [scenario manifest](../../tooling/fixtures/personal-release-scenarios.json) to choose relevant fault and restart checks. |
| Native and Rust | [`tracebox-native`](../../android/tracebox-native), [`native/`](../../native), and [`third_party/crashpad/`](../../third_party/crashpad) own Android integration, the capture-only handler, and pinned inputs. [`tracebox-sys`](../../rust/tracebox-sys), [`tracebox`](../../rust/tracebox), [`tracebox-android-bridge`](../../rust/tracebox-android-bridge), and [`tracebox-identity`](../../rust/tracebox-identity) cover Rust FFI, panic capture, the Android bridge, and identity. Consult [Crashpad privacy](../adr/0002-crashpad-source-and-privacy-profile.md) and [handler coexistence](../adr/0003-handler-topology-abi-and-coexistence.md). |
| Package, disclosure, and UI | [`tracebox-export`](../../android/tracebox-export) materializes the package. [`tracebox-export-ui`](../../android/tracebox-export-ui) verifies disclosure and owns approval and transfer primitives. [`tracebox-ui-compose`](../../android/tracebox-ui-compose) adds optional presentation. [`tbdiag-format`](../../rust/tbdiag-format) and [`tbdiag-cli`](../../rust/tbdiag-cli) validate and read evidence offline. Keep the [golden package and malformed corpus](../../tooling/fixtures) useful across implementations. |
| Release and integration | [`integration/consumer-smoke`](../../integration/consumer-smoke) resolves release metadata and all ten AARs and verifies published bytes when given the verified build outputs. [Tracker](../integration/tracker-android.md) is the reference consumer. The [Starlit Coffee review](../reviews/2026-11-28-tracebox-export-ux.md) covers embedded export and native readiness on its tested build. Keep clean-consumer resolution, downstream build/tests, and downstream runtime exercise distinct. |

## Review scenarios

### Add a diagnostic event

Begin with the diagnostic decision the event enables. A bounded host outcome or
duration may fit the existing classified logger. Add a generated event when
machine-readable consumers need stable semantics. Declare the smallest useful
set of fields and reject proposals to log an actual route, URL, sensitive path,
document, or exception message. For example, record a bounded failure reason and
elapsed duration for an import. Use a monotonic duration and document each
field's source and meaning.

For a schema change, append a fresh event ID, run the compiler, and check its
compatibility baseline and generated outputs. Exercise disabled and redacted
paths before Logcat and storage. Verify relevant record, history-filter,
disclosure, and offline decode behavior with a known record. Test Direct Boot
only for explicit schema-eligible C0 input. Check event rate and measured cost
if the proposed event touches a hot path.

### Support another native capture path

Identify a diagnostic gap and the source's failure and privacy model first. Keep
the base AAR and handler startup unchanged unless the contract requires a change.
Define opt-in, source identity, clocks, capture-time policy, coexistence with
prior handlers, memory and time bounds, and failure behavior before adding an
adapter. Use the existing emergency and handoff contracts where applicable.
Keep a new raw format behind its own bounded validator, C2 ownership, and
admission policy. Preserve the original crash outcome if capture fails.

Test ABI and FFI validation, bounded capture with handler death or timeout,
recursive failure and resource pressure where applicable, restart/import, and
epoch and deletion races. Verify seeded privacy evidence against actual output.
For native input changes, run the separate locked native rebuild and packaged
artifact checks, and exercise affected capture on the representative Android
lane before claiming runtime success. A handler reaching `Ready` establishes
startup for that run. Fatal capture and restart require their own evidence.

### Redesign export review

Keep the consent sequence intact. Prepare once, show a plain-language account of
the exact package, obtain a fresh affirmative gesture through Tracebox, and use
the approved bytes for the chosen action. Give inclusion, material omissions or
transformations, and destination implications enough prominence for an informed
choice. Keep digest, entries, and other technical facts available. Honor the
host theme and use Expressive motion to communicate changes in state. Verify
the available APIs against the pinned Material lockfile and use public spring
primitives at that baseline. [Android Material 3](https://developer.android.com/develop/ui/compose/designsystems/material3) · [MotionScheme](https://developer.android.com/reference/kotlin/androidx/compose/material3/MotionScheme)

Exercise the rendered flow at realistic sizes with large text, light and dark
themes, TalkBack, reduced motion, and ordinary back/cancel behavior. Cover rotation
and same-process recreation, process loss, expiry, policy change/deletion, and
duplicate actions. Check saved and separately received bytes against the exact
approved digest, validate them with `tbdiag`, and verify recipient filename/size
and staging cleanup. Include malformed-package rejection and partial SAF copy
feedback. Report a chooser handoff and actual recipient reads as distinct results.

### Handle corrupted storage

Identify the authoritative bytes, replay marker, ownership, and current epoch
and deletion fence. For a torn segment, recover only complete validated frames.
Keep the immutable seal contract and repair or isolate the affected data through
the existing ownership checks. Rebuild derived indexes from authoritative state.
When state cannot be trusted, expose degraded or unavailable results as the
contract specifies. Keep healthy evidence and retryable journal state whenever
the owning recovery protocol allows it.

Inject truncation, bad lengths or checksums, resource exhaustion, and interruption
at write, sync, append, journal, and cleanup boundaries relevant to the change.
Restart and verify idempotent replay, quota/reserve behavior, valid-prefix
readability, and preservation of the last recoverable source. Race recovery
against tightening, deletion, and late participant registration. Verify that
history and export cannot resurrect deleted, corrupt, or older-epoch data and
that incomplete deletion remains denied and retryable.

## Qualification and evidence

- Apply [ADR-0008](../adr/0008-engineering-feasibility-prerequisite-supersession.md),
  [ADR-0009](../adr/0009-api-23-single-emulator-qualification.md), and
  [ADR-0010](../adr/0010-personal-project-release-scope.md) to the historical
  implementation plan. `ENGINEERING_FEASIBILITY_PASS` was never reached.
  Personal-release scope preserves correctness, privacy, hard bounds,
  deterministic schema/package output, and the final review. It requires the
  manifest's representative smoke on the configured rootable API 36 `x86_64`,
  4 KiB emulator. Physical-device/OEM and broader API/ABI/page-size work,
  extended battery/percentile campaigns, and independent full-APK byte
  reproducibility remain advisory. Preserve failures and unavailable results.
- Use the [Linux readiness workflow](../../.github/workflows/ci.yml) for the
  exact required source/build lane and [local host readiness](../../tools/verify/Invoke-Phase5HostReadiness.ps1)
  where appropriate. Review the [toolchain lock](../../gradle/toolchains.lock.toml),
  [Crashpad rebuild instructions](../../third_party/crashpad/README.md), and
  [packaged static offline checks](../../tools/verify/Verify-Phase5NoNetworkStatic.ps1)
  for native or artifact changes. Use the [rootable runner](../../tools/verify/Invoke-PersonalReleaseEmulator.ps1)
  for representative capture and blocked-egress evidence with a functioning
  host-network control. A source/manifest scan, packaged-binary check, and
  observed blocked-egress test each establish a different fact.
- Use the [benchmark fixture](../../benchmarks/phase0-benchmark) for its narrow
  initialization measurement and the [measurement protocol](../../specs/phase0-measurement-protocol.md)
  for broader regression investigation. Attribute measurements to the tested
  build, ABI, endpoint, workload, metric, and sample size. Report hard-bound
  enforcement separately from observed latency, CPU, memory, or wakeups.
- Record the exact source commit or patch digest, release tag/version where
  applicable, artifact hashes, host variant, toolchain, API/ABI/page size when
  known, scenarios, and outcomes. Preserve unknown values as unknown. For a
  release, verify the clean consumer against the published bytes and record
  downstream evidence for its own immutable dependency pin.

## Evidence recovered for this guide

| Evidence | Supported conclusion and remaining boundary |
| --- | --- |
| [Historical Phase 0 status](phase0-feasibility-status.md) | The full historical campaign remained incomplete. It retains failed API 30 measurements, an API 37 environment failure, an unavailable external arm64 lane, and targeted API 36 regression evidence. These records cannot be promoted to a matrix pass. |
| [Standalone alpha.4 emulator smoke](../../evidence/personal-release/API36-x86_64-4096-alpha4.json) and [Tracker alpha.5](../../evidence/personal-release/tracker-alpha5-integration.json) | The standalone result covers the 13 required scenarios on API 36 `x86_64`, 4 KiB. The separate Tracker report covers its pinned consumer build and explicitly cites that earlier standalone run. The [Tracker integration guide](../integration/tracker-android.md) also describes the alpha.6 candidate and alpha.7 contract. |
| [Published alpha.9](https://github.com/adsamcik/Tracebox/releases/tag/v0.1.0-alpha.9) and [Starlit Coffee results](../reviews/2026-11-28-tracebox-export-ux/starlit-tracebox-alpha9-results.json) | The report records exact-commit Linux readiness, ten matching release and registry AARs, and Starlit Coffee 1.6.1 debug on API 36.1 `x86_64`. It establishes native readiness on the long-path app, exact SHA-256 for a separate receiver, and exact-byte SAF save after same-process recreation. It does not establish a new standalone fatal-capture or blocked-egress qualification for alpha.9. |
| [Export UX review](../reviews/2026-11-28-tracebox-export-ux.md) | The review records fixed paths and identifies further work on Expressive presentation, repeatable recipient testing, and lease/expiry behavior. Treat those as open or requiring their own evidence. This guide does not change runtime behavior or establish new qualification. |

Keep Phase 6 extensions and recipient encryption gated by their own design and
evidence requirements. Record release-relevant gaps explicitly and use the
[implementation ledger](implementation-ledger.md) and [release checklist](../traceability/personal-release-checklist.csv)
for status changes backed by evidence.
