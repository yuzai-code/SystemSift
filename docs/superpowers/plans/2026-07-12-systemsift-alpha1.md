# SystemSift v0.1.0-alpha.1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a public, scan-only SystemSift preview with a shared Rust safety core, Windows cache discovery, JSONL/SQLite scan history, a Rust CLI, and a Chinese/English Tauri desktop workspace.

**Architecture:** A Rust workspace owns rules, planning, Windows filesystem adapters, and audit storage. The CLI and Tauri shell call the same `ScanService`; React receives typed snapshots and cannot submit filesystem paths. Destructive execution is excluded from the workspace through the `scan-only` feature set and every candidate is marked non-executable.

**Tech Stack:** Rust stable, Cargo workspace, Tauri 2, React, TypeScript, Vite, pnpm, SQLite via `rusqlite`, Serde, Clap, Windows bindings, GitHub Actions.

## Global Constraints

- License the repository as `GPL-3.0-only` and preserve Mole attribution without using Mole branding or proprietary assets.
- Support Windows 10 and 11 x64; all v0.1 processes run without administrator rights.
- PowerShell is limited to installation and diagnostics; scanning logic stays in Rust.
- `v0.1.0-alpha.1` is scan-only: no Recycle Bin, permanent delete, registry modification, service, task, or process termination code.
- GUI and CLI must call the same `systemsift-core::ScanService` interface.
- Built-in rules are embedded, versioned, and cannot broaden protected-path policy.
- All visible UI strings ship in Simplified Chinese and English localization files.
- No telemetry, accounts, remote rules, automatic updates, background service, or network request.
- Use TDD for domain logic and adapters; commit after every task.

---

## File Map

```text
Cargo.toml                              Rust workspace definition
rust-toolchain.toml                     Pinned stable Rust channel and components
deny.toml                               Dependency and license policy
LICENSE                                 GPL-3.0-only text
README.md                               Product scope and preview warning
ATTRIBUTION.md                          Mole reference and third-party attribution
.gitignore                              Rust, Node, Tauri, IDE, and local design ignores
crates/systemsift-core/                 Domain, rules, policy, and scan orchestration
crates/systemsift-windows/              Windows known folders and filesystem scanner
crates/systemsift-audit/                JSONL and SQLite scan history
crates/systemsift-runtime/              Application composition shared by CLI and Tauri
apps/cli/                               Rust command-line application
apps/desktop/src-tauri/                 Tauri command bridge
apps/desktop/ui/                        React desktop interface
rules/builtin/v1.toml                   Embedded scan rules
installer/install.ps1                   User-scoped portable installer
installer/diagnostics.ps1               Read-only compatibility report
.github/workflows/ci.yml                Pull-request checks
.github/workflows/release-preview.yml   Scan-only preview artifacts
```

## Task 1: Repository Foundation And License

**Files:**
- Create: `Cargo.toml`
- Create: `rust-toolchain.toml`
- Create: `rustfmt.toml`
- Create: `deny.toml`
- Modify: `.gitignore`
- Create: `LICENSE`
- Create: `README.md`
- Create: `ATTRIBUTION.md`
- Create: `crates/systemsift-core/Cargo.toml`
- Create: `crates/systemsift-core/src/lib.rs`

**Interfaces:**
- Produces: workspace package names and a compilable `systemsift-core` crate used by every later task.

- [ ] **Step 1: Verify the empty repository does not yet contain a workspace**

Run: `cargo metadata --no-deps --format-version 1`

Expected: FAIL because the repository has no `Cargo.toml`.

- [ ] **Step 2: Create the workspace and minimal core crate**

Create `Cargo.toml`:

```toml
[workspace]
members = [
  "crates/systemsift-core",
]
resolver = "2"

[workspace.package]
version = "0.1.0-alpha.1"
edition = "2024"
license = "GPL-3.0-only"
repository = "https://github.com/yuzai-code/SystemSift"
rust-version = "1.85"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
thiserror = "2"
```

Create `crates/systemsift-core/Cargo.toml`:

```toml
[package]
name = "systemsift-core"
version.workspace = true
edition.workspace = true
license.workspace = true
repository.workspace = true
rust-version.workspace = true

[dependencies]
serde.workspace = true
thiserror.workspace = true
```

Create `crates/systemsift-core/src/lib.rs`:

```rust
#![forbid(unsafe_code)]

pub const APP_NAME: &str = "SystemSift";
pub const APP_VERSION: &str = env!("CARGO_PKG_VERSION");
```

Create `rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.85.1"
components = ["clippy", "rustfmt"]
profile = "minimal"
```

Create `rustfmt.toml`:

```toml
edition = "2024"
newline_style = "Unix"
use_field_init_shorthand = true
```

Create `deny.toml`:

```toml
[advisories]
unmaintained = "workspace"

[licenses]
confidence-threshold = 0.93
allow = [
  "Apache-2.0",
  "BSD-2-Clause",
  "BSD-3-Clause",
  "GPL-3.0-only",
  "ISC",
  "MIT",
  "Unicode-3.0",
  "Zlib",
]

[bans]
multiple-versions = "warn"
wildcards = "deny"
```

Create `.gitignore` with these exact entries:

```gitignore
/.worktrees/
/target/
/apps/desktop/ui/node_modules/
/apps/desktop/ui/dist/
/apps/desktop/src-tauri/gen/
/artifacts/
/.idea/
/.vscode/
/.superpowers/
*.pdb
*.log
*.db
```

Add the complete GNU GPL version 3 text to `LICENSE`. Write `README.md` with the scan-only warning, supported Windows versions, no-admin promise, build prerequisites, and links to the design. Write `ATTRIBUTION.md` naming `tw93/Mole`, its repository URL, the inspected main and Windows commit hashes, and a statement that no Mole branding or proprietary assets are included.

- [ ] **Step 3: Verify formatting and workspace metadata**

Run: `cargo fmt --all --check; cargo metadata --no-deps --format-version 1 | Out-Null; cargo test --workspace`

Expected: all commands exit 0 and `systemsift-core` reports zero tests.

- [ ] **Step 4: Commit the foundation**

```powershell
git add Cargo.toml rust-toolchain.toml rustfmt.toml deny.toml .gitignore LICENSE README.md ATTRIBUTION.md crates/systemsift-core
git commit -m "chore: initialize SystemSift workspace"
```

## Task 2: Domain Types And Immutable Plan Hashing

**Files:**
- Create: `crates/systemsift-core/src/domain.rs`
- Create: `crates/systemsift-core/src/plan.rs`
- Create: `crates/systemsift-core/tests/plan_hash.rs`
- Modify: `crates/systemsift-core/src/lib.rs`
- Modify: `crates/systemsift-core/Cargo.toml`

**Interfaces:**
- Produces: `PlanId`, `CandidateId`, `RuleId`, `RiskLevel`, `FileIdentity`, `ScanCandidate`, `ScanPlan`, and `ScanPlanBuilder::build`.
- `ScanPlan::hash_hex(&self) -> &str` is consumed by the Tauri bridge and audit crate.

- [ ] **Step 1: Write failing deterministic-hash tests**

Create `crates/systemsift-core/tests/plan_hash.rs` with fixtures that build the same two candidates in opposite input order and assert identical `hash_hex()`, sorted candidates, total bytes, and `selectable == false` when identity is missing.

The test imports:

```rust
use systemsift_core::{
    CandidateId, FileIdentity, PlanId, RiskLevel, RuleId, ScanCandidate,
    ScanPlanBuilder,
};
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `cargo test -p systemsift-core --test plan_hash`

Expected: FAIL with unresolved imports from `systemsift_core`.

- [ ] **Step 3: Implement domain types and canonical hashing**

Use newtype structs around UUIDs and strings. `ScanCandidate` must contain candidate ID, rule ID, display and canonical `PathBuf`, optional `FileIdentity { volume_serial: u64, file_id: u128 }`, byte size, modified Unix timestamp, risk, safety-reason key, and `selectable`.

`ScanPlanBuilder::build` must sort candidates by canonical path using a lowercase Windows comparison key, calculate checked byte totals, serialize a private canonical representation with `serde_json`, and hash it with BLAKE3. The hash input must exclude the random plan ID while including the rule-set fingerprint and every candidate field.

Add exact dependencies:

```toml
blake3 = "1"
serde_json = "1"
uuid = { version = "1", features = ["v4", "serde"] }
```

Re-export the public types from `lib.rs`. Keep unsafe code forbidden.

- [ ] **Step 4: Run domain tests**

Run: `cargo test -p systemsift-core --test plan_hash; cargo clippy -p systemsift-core --all-targets -- -D warnings`

Expected: all tests pass and Clippy exits 0.

- [ ] **Step 5: Commit the domain model**

```powershell
git add crates/systemsift-core
git commit -m "feat(core): add immutable scan plan model"
```

## Task 3: Rule Manifests And Lexical Policy

**Files:**
- Create: `crates/systemsift-core/src/rules.rs`
- Create: `crates/systemsift-core/src/policy.rs`
- Create: `crates/systemsift-core/src/source.rs`
- Create: `crates/systemsift-core/src/cancel.rs`
- Create: `crates/systemsift-core/tests/rules.rs`
- Create: `crates/systemsift-core/tests/path_policy.rs`
- Create: `rules/builtin/v1.toml`
- Modify: `crates/systemsift-core/src/lib.rs`
- Modify: `crates/systemsift-core/Cargo.toml`

**Interfaces:**
- Produces: `RuleSet::from_toml`, `RuleSet::fingerprint`, `KnownFolder`, `ScanRule`, `PathPolicy`, `PolicyDecision`, and `BlockReason`.
- Produces the adapter contract `EntrySource::scan_rule(&self, rule: &ScanRule, cancel: &CancellationFlag) -> Result<ScanBatch, ScanError>`.
- Produces `ObservedEntry`, `ScanBatch`, `ScanWarning`, and lock-free `CancellationFlag` types used by Tasks 4 and 5.
- Consumes: `RiskLevel` from Task 2.

- [ ] **Step 1: Write failing manifest and malicious-path tests**

Test parsing rejects duplicate IDs, absolute rule-relative paths, `..`, empty segments, unknown risk strings, depth above 8, and a rule that names a protected root. Test `PathPolicy::check_lexical` blocks empty paths, device namespaces, UNC roots, alternate data streams, control characters, Windows, Program Files, ProgramData, the user profile root, and SystemSift's own data root.

- [ ] **Step 2: Verify the tests fail**

Run: `cargo test -p systemsift-core --test rules --test path_policy`

Expected: FAIL with missing `rules` and `policy` modules.

- [ ] **Step 3: Implement versioned rule parsing**

Define `KnownFolder::{Profile, LocalAppData, RoamingAppData}` and a rule root as a known folder plus validated relative path segments. Define optional profile wildcard segments that match one directory level only. Use `toml` parsing with `serde(deny_unknown_fields)` on every manifest struct.

Create `rules/builtin/v1.toml` with rules for:

- `user.temp` at LocalAppData `Temp`, minimum age 24 hours, max depth 1.
- `windows.crash_dumps` at LocalAppData `CrashDumps`, minimum age 168 hours, max depth 1.
- `windows.d3d_cache` at LocalAppData `D3DSCache`, minimum age 168 hours, max depth 1.
- Chrome and Edge profile cache roots with browser process guards.
- Firefox profile cache roots with a Firefox process guard.
- npm, pip, Cargo registry cache, and VS Code cache roots with applicable process guards.

Every rule is `report_only = true` for alpha.1 and includes Chinese and English safety-reason keys.

- [ ] **Step 4: Implement lexical policy**

`PathPolicy` receives explicit canonical protected roots at construction. It rejects paths before any filesystem call and returns a typed `PolicyDecision::Blocked(BlockReason)` rather than booleans. It never performs string-prefix containment; containment is a separate handle-based adapter responsibility.

Define `EntrySource: Send + Sync`, with no presentation, audit, or Windows-specific types in its signature. `ScanBatch` contains owned `ObservedEntry` and `ScanWarning` vectors. `CancellationFlag` wraps `Arc<AtomicBool>` and exposes only `cancel()` and `is_cancelled()`.

- [ ] **Step 5: Run rule and policy tests**

Run: `cargo test -p systemsift-core --test rules --test path_policy; cargo clippy -p systemsift-core --all-targets -- -D warnings`

Expected: all tests pass.

- [ ] **Step 6: Commit rules and policy**

```powershell
git add crates/systemsift-core rules/builtin/v1.toml
git commit -m "feat(core): add embedded cleanup rules and path policy"
```

## Task 4: Windows Known Folders And Scan Adapter

**Files:**
- Create: `crates/systemsift-windows/Cargo.toml`
- Create: `crates/systemsift-windows/src/lib.rs`
- Create: `crates/systemsift-windows/src/known_folders.rs`
- Create: `crates/systemsift-windows/src/scanner.rs`
- Create: `crates/systemsift-windows/tests/fixture_scan.rs`
- Modify: `Cargo.toml`

**Interfaces:**
- Produces: `WindowsKnownFolders::resolve(KnownFolder) -> Result<PathBuf, WindowsError>`.
- Implements: `EntrySource for WindowsScanner` using the exact core trait signature from Task 3.
- Produces: `ObservedEntry` with canonical path, size, modified timestamp, file attributes, reparse flag, and optional stable identity.

- [ ] **Step 1: Write a failing disposable-tree scan test**

Create a temporary root with an old file, a fresh file, a nested directory beyond max depth, and a directory junction when the test token permits it. Assert the old file is returned, the fresh file is age-filtered, max depth is honored, and the junction is reported as blocked rather than traversed.

- [ ] **Step 2: Verify the adapter test fails**

Run: `cargo test -p systemsift-windows --test fixture_scan`

Expected: FAIL because the crate does not exist.

- [ ] **Step 3: Implement trusted known-folder resolution**

Use `SHGetKnownFolderPath` for profile, local AppData, and roaming AppData. Convert the returned UTF-16 buffer to `PathBuf` and free it with `CoTaskMemFree`. Keep the unsafe calls inside small documented functions in `known_folders.rs`; the crate root uses `#![deny(unsafe_op_in_unsafe_fn)]`.

- [ ] **Step 4: Implement non-following scan traversal**

Use `walkdir` with `follow_links(false)` and `same_file_system(true)`. Read `FILE_ATTRIBUTE_REPARSE_POINT` from Windows metadata and reject the entry before descending. Apply age, depth, path policy, and cancellation checks before emitting `ObservedEntry`. Catch access-denied and locked entries as typed warnings instead of aborting the entire category.

Add exact dependencies for Windows Shell known folders, filesystem metadata, `walkdir`, `tempfile`, and `junction` test support. Gate the crate with `cfg(windows)` and provide a compile error on non-Windows targets.

- [ ] **Step 5: Run the Windows adapter tests**

Run: `cargo test -p systemsift-windows; cargo clippy -p systemsift-windows --all-targets -- -D warnings`

Expected: all tests pass; junction creation may report a test skip only when Windows denies link creation.

- [ ] **Step 6: Commit the Windows scan adapter**

```powershell
git add Cargo.toml Cargo.lock crates/systemsift-windows
git commit -m "feat(windows): add safe cache scan adapter"
```

## Task 5: Scan Service, Progress, And Cancellation

**Files:**
- Create: `crates/systemsift-core/src/scan.rs`
- Create: `crates/systemsift-core/tests/scan_service.rs`
- Modify: `crates/systemsift-core/src/lib.rs`

**Interfaces:**
- Consumes: `RuleSet`, `PathPolicy`, `ScanPlanBuilder`, `CancellationFlag`, and an `EntrySource` adapter.
- Produces: `ScanService<S: EntrySource>::scan(&self, request: ScanRequest, cancel: CancellationFlag, progress: &dyn ProgressSink) -> Result<ScanOutcome, ScanError>`.
- Produces: `ProgressSink: Send + Sync` with `fn emit(&self, event: ScanEvent)`.
- Produces: `ScanEvent::{Started, CategoryStarted, CandidateFound, Warning, Completed, Cancelled}`.

- [ ] **Step 1: Write failing fake-adapter service tests**

Tests must prove deterministic plan ordering, cancellation between categories, warning preservation, byte totals, report-only candidates, and progress-event order. A fake adapter returns controlled entries and never touches disk.

- [ ] **Step 2: Verify service tests fail**

Run: `cargo test -p systemsift-core --test scan_service`

Expected: FAIL with missing `ScanService`.

- [ ] **Step 3: Implement synchronous core orchestration**

Use the object-safe `EntrySource` and lock-free `CancellationFlag` from Task 3. The service processes rules sequentially for deterministic event order in alpha.1. It converts each observed entry into a `ScanCandidate`, sets `selectable = false`, and builds one immutable plan.

Progress sinks receive owned events and cannot mutate the plan. A cancelled scan returns `ScanOutcome::Cancelled` with no executable or persisted partial plan.

- [ ] **Step 4: Run core and workspace tests**

Run: `cargo test -p systemsift-core; cargo test --workspace`

Expected: all tests pass.

- [ ] **Step 5: Commit scan orchestration**

```powershell
git add crates/systemsift-core
git commit -m "feat(core): add cancellable scan service"
```

## Task 6: Append-Only Journal And SQLite Scan History

**Files:**
- Create: `crates/systemsift-audit/Cargo.toml`
- Create: `crates/systemsift-audit/src/lib.rs`
- Create: `crates/systemsift-audit/src/journal.rs`
- Create: `crates/systemsift-audit/src/history.rs`
- Create: `crates/systemsift-audit/tests/rebuild.rs`
- Modify: `Cargo.toml`

**Interfaces:**
- Produces: `AuditStore::open(data_dir: impl AsRef<Path>) -> Result<AuditStore, AuditError>`.
- Produces: `record_scan(&self, summary: &ScanSummary)`, `list_scans(&self, limit: u16) -> Result<Vec<ScanSummary>, AuditError>`, `prune_index(&self, cutoff: OffsetDateTime)`, `clear_history(&self, at: OffsetDateTime)`, and `rebuild_index(&self) -> Result<RebuildReport, AuditError>`.
- Consumes: plan ID, plan hash, timestamps, category counts, candidate count, total bytes, warnings, and final scan state.

- [ ] **Step 1: Write a failing journal-rebuild test**

Record two completed scans and one cancelled scan to a temporary directory, delete SQLite, rebuild it from JSONL, and assert ordering, counts, hashes, and states match. Append a deliberately truncated final JSON line and assert rebuild ignores only that incomplete tail. Add a record older than 90 days and assert `prune_index` removes it from SQLite without rewriting JSONL. Call `clear_history` and assert rotated logs and database rows are removed before a fresh journal receives exactly one `history_cleared` event.

- [ ] **Step 2: Verify the test fails**

Run: `cargo test -p systemsift-audit --test rebuild`

Expected: FAIL because the crate does not exist.

- [ ] **Step 3: Implement durable append and SQLite indexing**

Use one JSON object per line with schema version 1. Append, flush, and call `sync_data` before updating SQLite. Use `rusqlite` with the bundled SQLite feature. Store full paths nowhere in alpha.1 scan summaries; candidate paths remain in the in-memory plan only.

Create SQLite migrations in Rust constants. Use a transaction per scan summary. Rotation starts before an append when the active journal exceeds 50 MB and retains five files. `AuditStore::open` prunes SQLite rows older than 90 days. `clear_history` creates a new journal only after old rows and log files are removed, then synchronously appends `history_cleared`.

- [ ] **Step 4: Run audit tests**

Run: `cargo test -p systemsift-audit; cargo clippy -p systemsift-audit --all-targets -- -D warnings`

Expected: all tests pass.

- [ ] **Step 5: Commit audit storage**

```powershell
git add Cargo.toml Cargo.lock crates/systemsift-audit
git commit -m "feat(audit): add durable scan history"
```

## Task 7: Shared Scan Runtime And CLI

**Files:**
- Create: `crates/systemsift-runtime/Cargo.toml`
- Create: `crates/systemsift-runtime/src/lib.rs`
- Create: `crates/systemsift-runtime/tests/runtime.rs`
- Create: `apps/cli/Cargo.toml`
- Create: `apps/cli/src/main.rs`
- Create: `apps/cli/tests/cli.rs`
- Modify: `Cargo.toml`

**Interfaces:**
- Produces: `systemsift_runtime::ScanRuntime::open(data_dir: impl AsRef<Path>) -> Result<ScanRuntime, RuntimeError>`.
- Produces: `ScanRuntime::scan(&self, cancel: CancellationFlag, progress: &dyn ProgressSink) -> Result<ScanOutcome, RuntimeError>`, `ScanRuntime::history(limit: u16)`, and `ScanRuntime::clear_history()`.
- CLI commands: `scan`, `clean`, `history`, `rules`, and `doctor`.
- `clean` always exits with code 3 and localized scan-only-preview guidance in alpha.1.

- [ ] **Step 1: Write failing CLI contract tests**

Use `assert_cmd` to verify `--version`, `scan --json`, `rules --json`, `doctor --json`, and `clean`. Assert all JSON has `schema_version: 1`, `clean` exits 3, and invalid commands exit 2 without a panic.

- [ ] **Step 2: Verify tests fail**

Run: `cargo test -p systemsift-cli --test cli`

Expected: FAIL because the CLI crate does not exist.

- [ ] **Step 3: Implement the shared runtime and Clap CLI**

The runtime crate depends on core, Windows, and audit crates. It loads embedded `rules/builtin/v1.toml`, resolves protected and allowed known folders, constructs the Windows scanner, scan service, and audit store, and exposes typed methods. The CLI writes progress to stderr and result JSON to stdout. Ctrl+C sets the shared cancellation flag.

`doctor` reports Windows version, architecture, data-directory writability, known-folder resolution, SQLite availability, and rule fingerprint. It performs no cleanup.

- [ ] **Step 4: Run CLI and workspace tests**

Run: `cargo test -p systemsift-cli; cargo run -p systemsift-cli -- scan --json | ConvertFrom-Json | Select-Object schema_version,state,total_bytes`

Expected: tests pass and the manual command returns valid JSON with `state` equal to `completed` or `cancelled`.

- [ ] **Step 5: Commit CLI runtime**

```powershell
git add Cargo.toml Cargo.lock crates/systemsift-runtime apps/cli
git commit -m "feat(cli): add scan-only command interface"
```

## Task 8: Tauri Desktop Shell And Typed Commands

**Files:**
- Create: `apps/desktop/src-tauri/Cargo.toml`
- Create: `apps/desktop/src-tauri/build.rs`
- Create: `apps/desktop/src-tauri/tauri.conf.json`
- Create: `apps/desktop/src-tauri/capabilities/default.json`
- Create: `apps/desktop/src-tauri/src/main.rs`
- Create: `apps/desktop/src-tauri/src/commands.rs`
- Create: `apps/desktop/src-tauri/src/state.rs`
- Create: `apps/desktop/src-tauri/tests/command_contract.rs`
- Modify: `Cargo.toml`

**Interfaces:**
- Commands: `start_scan(state: State<AppState>, app: AppHandle) -> Result<ScanTaskDto, CommandError>`.
- Commands: `cancel_scan(task_id: Uuid, state: State<AppState>)`, `get_scan(task_id: Uuid, state: State<AppState>) -> Result<ScanSnapshotDto, CommandError>`, `list_history(limit: u16, state: State<AppState>)`, `clear_history(state: State<AppState>)`, `get_settings(state: State<AppState>)`, and `set_language(language: LanguageCode, state: State<AppState>)`.
- Events: `scan://progress` carrying `ScanEventDto`.
- No command accepts `PathBuf`, a raw path string, or candidate deletion request.

- [ ] **Step 1: Write a failing command-surface test**

Parse `commands.rs` with `syn` and assert the exported Tauri command names match the allowlist and no exported command parameter type contains `Path`, `String` named `path`, `Vec<String>` named `paths`, or delete/remove verbs.

- [ ] **Step 2: Verify the contract test fails**

Run: `cargo test -p systemsift-desktop --test command_contract`

Expected: FAIL because the desktop crate does not exist.

- [ ] **Step 3: Scaffold Tauri without broad capabilities**

Configure one main window, no shell plugin, no updater, no HTTP capability, no filesystem plugin, and a minimal generated capability containing only core window/event permissions. The Tauri process owns a `TaskRegistry` mapping UUID task IDs to immutable snapshots and cancellation flags.

- [ ] **Step 4: Implement typed scan commands**

Run blocking scans with `tauri::async_runtime::spawn_blocking`. Emit typed progress events, persist only final scan summaries, and remove completed task plans from memory after 10 minutes. Return localized error keys and structured fields rather than prose from Rust.

- [ ] **Step 5: Run desktop Rust tests**

Run: `cargo test -p systemsift-desktop; cargo clippy -p systemsift-desktop --all-targets -- -D warnings`

Expected: command contract and state tests pass.

- [ ] **Step 6: Commit the Tauri shell**

```powershell
git add Cargo.toml Cargo.lock apps/desktop/src-tauri
git commit -m "feat(desktop): add restricted Tauri scan bridge"
```

## Task 9: React Cleanup Workspace, History, And Localization

**Files:**
- Create: `apps/desktop/ui/package.json`
- Create: `apps/desktop/ui/pnpm-lock.yaml`
- Create: `apps/desktop/ui/index.html`
- Create: `apps/desktop/ui/src/main.tsx`
- Create: `apps/desktop/ui/src/app/App.tsx`
- Create: `apps/desktop/ui/src/app/app.css`
- Create: `apps/desktop/ui/src/features/scan/scanReducer.ts`
- Create: `apps/desktop/ui/src/features/scan/CleanupWorkspace.tsx`
- Create: `apps/desktop/ui/src/features/history/HistoryView.tsx`
- Create: `apps/desktop/ui/src/features/settings/SettingsView.tsx`
- Create: `apps/desktop/ui/src/platform/tauri.ts`
- Create: `apps/desktop/ui/src/i18n/zh-CN.ts`
- Create: `apps/desktop/ui/src/i18n/en-US.ts`
- Create: `apps/desktop/ui/src/app/App.test.tsx`
- Create: `apps/desktop/ui/src/features/scan/scanReducer.test.ts`
- Create: `apps/desktop/ui/src/features/scan/CleanupWorkspace.test.tsx`
- Create: `apps/desktop/ui/src/i18n/i18n.test.ts`

**Interfaces:**
- Consumes only the typed commands and events from Task 8.
- Produces UI routes `cleanup`, `history`, and `settings` using internal state rather than URL routing.

- [ ] **Step 1: Write failing reducer and component tests**

Test every state: idle, scanning, review, cancelled, completed, partial warning, and engine fault. Assert the scan-only review has no destructive button, displays `Preview only`, lists candidate path, size, risk, and safety reason, and exposes Cancel only while scanning. Test that clearing history requires a confirmation dialog, invokes only `clear_history`, and leaves a visible localized `history_cleared` row.

Test Chinese and English renderings with the same keys. Test keyboard navigation, accessible labels, and that no future navigation destination is rendered.

- [ ] **Step 2: Verify frontend tests fail**

Run: `pnpm --dir apps/desktop/ui test --run`

Expected: FAIL because the frontend does not exist.

- [ ] **Step 3: Create the Vite React application**

Use React, TypeScript, Vitest, Testing Library, and Lucide React. Do not add a component framework or global state library. Implement a typed `invoke` and event-listen wrapper in `platform/tauri.ts`; tests inject a fake platform.

- [ ] **Step 4: Implement the Mole-inspired Windows workspace**

Use a left navigation rail, central task workspace, on-demand details pane, and stable lower summary area. Open directly to Safe Cleanup. Use compact tables, native checkboxes for selection preview, semantic risk labels, and icon buttons only where the symbol is familiar. Do not create a landing page, marketing hero, decorative gradients, nested cards, or disabled future modules.

During alpha.1 every candidate checkbox is disabled with a visible preview badge. The details pane explains rule ID, canonicalized display path, age, size, safety basis, and why execution is unavailable.

- [ ] **Step 5: Run frontend quality checks**

Run: `pnpm --dir apps/desktop/ui format:check; pnpm --dir apps/desktop/ui lint; pnpm --dir apps/desktop/ui typecheck; pnpm --dir apps/desktop/ui test --run; pnpm --dir apps/desktop/ui build`

Expected: all commands exit 0.

- [ ] **Step 6: Run the desktop app and verify visually**

Run: `pnpm --dir apps/desktop/ui tauri dev`

Verify at 1280x800 and 800x600 that text does not overlap, the result table remains stable, Chinese strings fit, scan progress updates, cancellation works, and no blank screen appears. Capture screenshots under `artifacts/ui-checks/` and keep that directory untracked.

- [ ] **Step 7: Commit the desktop UI**

```powershell
git add apps/desktop/ui apps/desktop/src-tauri/tauri.conf.json
git commit -m "feat(ui): add bilingual scan workspace"
```

## Task 10: Installer, CI, And Scan-Only Preview Release

**Files:**
- Create: `installer/install.ps1`
- Create: `installer/diagnostics.ps1`
- Create: `installer/tests/Installer.Tests.ps1`
- Create: `.github/workflows/ci.yml`
- Create: `.github/workflows/release-preview.yml`
- Create: `SECURITY.md`
- Create: `docs/building.md`
- Modify: `README.md`

**Interfaces:**
- Installer parameters: `-InstallDir`, `-AddToPath`, `-CreateShortcut`, `-Uninstall`, and `-WhatIf`.
- Release artifacts: portable ZIP, SHA-256 checksum file, CycloneDX SBOM, and source archive.

- [ ] **Step 1: Write failing Pester installer tests**

Tests install a synthetic payload into `TestDrive:`, verify PATH and shortcut operations are represented in `-WhatIf`, perform a real test install only inside `TestDrive:`, and uninstall it. Assert the script refuses Windows, Program Files, ProgramData, the user-profile root, and an empty install path.

- [ ] **Step 2: Verify installer tests fail**

Run: `Invoke-Pester installer/tests/Installer.Tests.ps1 -Output Detailed`

Expected: FAIL because installer scripts do not exist.

- [ ] **Step 3: Implement user-scoped installation and diagnostics**

Default installation is `%LOCALAPPDATA%\Programs\SystemSift`. The installer never self-elevates. `-WhatIf` performs no writes. Diagnostics print JSON when `-Json` is supplied and check Windows version, WebView2, application directory, writable data directory, and installed executable hashes.

- [ ] **Step 4: Add CI and preview release workflows**

CI runs Rust format, Clippy, tests, frontend checks, Pester, `cargo deny check`, `cargo audit`, and Tauri/CLI builds on `windows-latest`. Cache only dependency downloads, not build outputs across trust boundaries.

The release workflow triggers only on `v*-alpha.*` tags, builds with the scan-only feature, generates an SBOM and checksums, verifies no delete/recycle symbols appear in the CLI command list, and publishes a GitHub prerelease with the unsigned-development warning.

- [ ] **Step 5: Run the complete local release gate**

Run:

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
pnpm --dir apps/desktop/ui format:check
pnpm --dir apps/desktop/ui lint
pnpm --dir apps/desktop/ui typecheck
pnpm --dir apps/desktop/ui test --run
pnpm --dir apps/desktop/ui build
Invoke-Pester installer/tests/Installer.Tests.ps1 -Output Detailed
cargo deny check
cargo audit
```

Expected: every command exits 0 with no ignored test failure.

- [ ] **Step 6: Commit release infrastructure**

```powershell
git add installer .github SECURITY.md docs/building.md README.md
git commit -m "ci: add scan-only preview release pipeline"
```

## Task 11: Final Alpha.1 Acceptance

**Files:**
- Modify: `README.md`
- Create: `docs/alpha1-acceptance.md`

**Interfaces:**
- Produces: a reproducible acceptance record for the first public preview.

- [ ] **Step 1: Exercise the original disk-cleanup scenario in scan-only mode**

Run the CLI and desktop app against the current Windows user profile. Confirm the scan reports supported temporary, browser, crash, graphics, and developer caches without changing free space or file counts.

- [ ] **Step 2: Verify no destructive capability is reachable**

Search Rust, TypeScript, and PowerShell command surfaces for delete, remove, recycle, registry, service, and task actions. Review each match. Only installer uninstall inside its configured installation root is allowed.

Run: `rg -n "Remove-Item|remove_file|remove_dir|IFileOperation|RegDelete|DeleteService|schtasks.*Delete" apps crates installer`

Expected: no cleanup-path implementation match; installer uninstall matches are constrained and covered by Pester.

- [ ] **Step 3: Record acceptance evidence**

Create `docs/alpha1-acceptance.md` with exact tool versions, commands, test counts, screenshots, CLI JSON schema sample, scan category totals, and the destructive-surface review result. Do not include personal full paths or usernames.

- [ ] **Step 4: Run final verification and commit**

Run the complete release gate from Task 10, then:

```powershell
git add README.md docs/alpha1-acceptance.md
git commit -m "docs: record alpha1 acceptance"
git status --short --branch
```

Expected: all checks pass and the working tree is clean.
