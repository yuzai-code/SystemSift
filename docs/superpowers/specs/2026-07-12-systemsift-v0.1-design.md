# SystemSift v0.1 Design

Date: 2026-07-12
Status: Approved
License: GPL-3.0-only
Repository: `yuzai-code/SystemSift`

## 1. Product Definition

SystemSift is a safety-first Windows cleanup application inspired by the command vocabulary and workflow of the open-source Mole project. It provides a native-feeling graphical interface and a companion CLI backed by the same Rust safety engine.

The long-term product covers cleanup, disk analysis, application uninstall, project artifact cleanup, installer cleanup, system maintenance, and live system status. Version 0.1 deliberately implements only the cleanup safety foundation and a narrow set of rebuildable user-cache rules.

SystemSift is a new project with its own name, interface, artwork, package identity, and implementation. It does not use the Mole name or logo and does not claim endorsement by Mole.

## 2. Goals

Version 0.1 must:

- Provide a Tauri 2 desktop application with a React and TypeScript interface.
- Provide a Rust CLI using the same scan, policy, execution, and audit code.
- Scan a conservative set of user-scoped caches without administrator rights.
- Produce an immutable cleanup plan before any destructive operation.
- Explain why every candidate is safe to remove and assign a risk level.
- Require explicit user selection and a short-lived consent token before execution.
- Revalidate every selected item immediately before execution.
- Move supported items to the Windows Recycle Bin through `IFileOperation`.
- Fail closed when a path, file identity, process state, or rule changes.
- Record an append-only operation journal and a queryable local history.
- Support cancellation, partial failure, and crash recovery without automatic deletion retries.
- Ship an initial scan-only preview before enabling Recycle Bin execution.

## 3. Non-Goals For v0.1

Version 0.1 will not:

- Request administrator rights.
- Delete permanently through the normal GUI or CLI.
- Clear the Recycle Bin. Its size may be reported read-only.
- Modify the registry, services, scheduled tasks, startup entries, Windows Update, search indexes, or network configuration.
- Uninstall applications.
- Kill applications automatically to unlock files.
- Follow directory junctions, symbolic links, mount points, or other reparse points.
- Scan UNC paths, removable drives, network drives, or arbitrary user-selected roots.
- Download cleanup rules or execute remote scripts.
- Include telemetry, advertising, accounts, cloud sync, background services, or automatic updates.

### Threat Model

Version 0.1 protects against accidental deletion, malformed rules, compromised presentation code, path traversal, unexpected reparse points, stale plans, and ordinary filesystem races. It assumes the Windows user account and SystemSift binary are trusted.

It does not claim to defend against a malicious process running continuously with the same or greater Windows token and deliberately replacing filesystem objects during the final Shell operation. SystemSift narrows that race with handle-based identity checks immediately before execution, conservative roots, process guards, and post-operation verification. This residual limitation must be documented in security guidance and reviewed before the stable release.

## 4. Reference And Licensing Boundaries

The local reference checkouts are outside the SystemSift repository:

- Mole `main`: GPL-3.0 reference for product behavior and safety concepts.
- Mole `windows`: MIT reference for Windows-specific experiments.

SystemSift is GPL-3.0-only. Any code adapted from Mole must retain applicable copyright and license notices. The repository will contain `ATTRIBUTION.md` describing Mole as a functional inspiration and listing any adapted code by source file and commit.

Mole branding, proprietary Mole for Mac assets, screenshots, UI code, copy, and icons will not be copied. SystemSift will use an original visual identity.

## 5. Technology Stack

- Rust stable, pinned by `rust-toolchain.toml` and committed lockfiles.
- Tauri 2 for the Windows desktop shell and typed Rust command boundary.
- React with TypeScript for the GUI.
- Vite for the frontend build.
- SQLite for queryable operation history.
- Append-only JSON Lines for operation evidence and crash recovery.
- Win32 and COM through maintained Rust Windows bindings.
- PowerShell only for user-scoped installation, compatibility checks, and diagnostics.
- GitHub Actions on Windows for continuous integration and release builds.

The implementation will prefer standard library and Windows APIs over shelling out to PowerShell or command-line utilities.

## 6. Repository Structure

```text
SystemSift/
  apps/
    desktop/                 Tauri shell and React UI
    cli/                     Rust CLI binary
  crates/
    systemsift-core/         Domain types, rules, planner, policy, executor ports
    systemsift-windows/      Win32 filesystem, COM Recycle Bin, disk adapters
    systemsift-audit/        SQLite history and JSONL operation journal
  rules/
    builtin/                 Versioned embedded cleanup rule manifests
  installer/
    install.ps1              User-scoped installer
    diagnostics.ps1          Compatibility diagnostics
  docs/
    architecture/
    security/
    superpowers/specs/
  tests/
    fixtures/                Synthetic filesystem trees only
    windows-integration/     Disposable-volume and COM tests
```

`systemsift-core` cannot depend on Tauri, React, PowerShell, or concrete Win32 calls. GUI and CLI are consumers of the same application services.

## 7. Component Boundaries

### 7.1 Presentation

The desktop app displays scan configuration, progress, cleanup plans, candidate details, execution progress, and history. It cannot submit arbitrary filesystem paths for deletion.

The CLI exposes equivalent operations:

```text
systemsift scan [--json]
systemsift clean [--dry-run]
systemsift history [--json] [--limit N]
systemsift rules
systemsift doctor
```

In v0.1, `clean` performs a fresh scan and interactive selection in the same process. JSON scan output is informational and cannot be imported as an executable plan.

`clean` requires an interactive terminal. If standard input is not a terminal, it refuses to execute and directs automation users to the read-only `scan --json` command. Version 0.1 has no `--yes`, plan-import, or unattended deletion mode.

### 7.2 Application Services

The task coordinator owns cancellation, progress events, concurrency limits, and task state. The consent service issues a one-time token bound to a plan hash and selected candidate IDs. The token expires after five minutes and after one execution attempt.

The Tauri boundary accepts only typed commands. Execution accepts:

- Plan ID.
- Selected candidate IDs.
- One-time consent token.

It does not accept a path list.

### 7.3 Rust Safety Core

The core contains:

- Rule parser and rule-version fingerprinting.
- Scanner orchestration ports.
- Immutable scan plan builder.
- Path and file-identity policy engine.
- Risk classifier and human-readable safety reasons.
- Consent validation.
- Execution coordinator.
- Audit events and failure taxonomy.

### 7.4 Windows Adapters

The Windows crate provides:

- Filesystem enumeration using Win32 handles.
- Final-path resolution and file identity lookup.
- Reparse-point inspection.
- Volume identity and filesystem capability checks.
- Process guards for browsers and developer tools.
- A dedicated single-threaded COM worker for `IFileOperation`.
- Disk free-space reporting.

### 7.5 Audit Storage

History is stored under:

```text
%LOCALAPPDATA%\SystemSift\data\systemsift.db
%LOCALAPPDATA%\SystemSift\logs\operations.jsonl
```

SQLite is the user-facing index. JSONL is the append-only source of operation evidence. The database can be rebuilt from JSONL. Logs stay local and are never transmitted.

## 8. Cleanup Rule Model

Built-in rules are versioned manifests embedded in the application binary. No downloaded rules are supported in v0.1.

Each rule declares:

- Stable rule ID and category.
- Allowed root templates derived from trusted environment APIs.
- Candidate type and maximum traversal depth.
- Minimum age where applicable.
- Required absent processes.
- Reparse-point policy.
- Default selection state.
- Risk level.
- Recycle support requirement.
- Human-readable safety basis and rebuild impact.

Rules may narrow an allowed root but cannot broaden the global path policy.

Initial rules cover:

- User temporary-directory children older than 24 hours.
- Windows Error Reporting crash dumps older than seven days.
- Direct3D shader cache entries older than seven days.
- Chrome, Edge, and Firefox cache directories when the matching browser is closed.
- npm, pip, Cargo registry cache, and supported editor caches when process guards pass.
- Read-only reporting of Recycle Bin size.

Locked items are skipped. SystemSift does not terminate applications.

## 9. Scan Plan

A `ScanPlan` contains:

- Random plan ID.
- Creation and expiry timestamps.
- Application and rule-set versions.
- Scan-root identities.
- Plan hash.
- Ordered candidate list.
- Total bytes and category summaries.
- Warnings and blocked categories.

Each candidate contains:

- Stable candidate ID.
- Rule ID.
- Display path and canonical final path.
- Parent allowed-root identity.
- Volume serial and file ID where available.
- File type, size, timestamps, and attributes.
- Reparse tag or explicit absence.
- Risk level and safety explanation.
- Planned action.
- Default selection state.

If Windows cannot provide a stable volume and file identity for a candidate, the candidate is report-only and cannot be selected for execution.

Plans live in memory only and expire after ten minutes. Restarting the app requires a new scan.

## 10. Path Safety Policy

All paths are opened and resolved by handle. String normalization alone is insufficient.

The policy must:

- Convert accepted paths to extended-length canonical form.
- Reject empty, relative, device-namespace, malformed, and control-character paths.
- Reject `..` path components and alternate data stream syntax.
- Reject volume roots and protected Windows directories.
- Reject user-profile, AppData, browser-profile, and tool-cache parent directories themselves; only rule-defined descendants are candidates.
- Inspect every traversed directory for reparse points.
- Never recurse through a reparse point in v0.1.
- Record and compare volume serial and file ID at scan and execution time.
- Require the final resolved path to remain under the exact allowed root.
- Reject candidates whose identity, type, root, rule version, or process guard changed.

Protected roots include the system drive root, Windows, Program Files, Program Files (x86), ProgramData, recovery partitions, application installation directories, and SystemSift's own data.

## 11. Execution Flow

The destructive flow is fixed:

```text
scan request
  -> immutable plan
  -> policy validation
  -> user review and selection
  -> consent token
  -> per-item identity revalidation
  -> IFileOperation Recycle Bin action
  -> per-item audit result
  -> final summary
```

Execution rules:

- The default and only v0.1 action is move to Recycle Bin.
- Failure to obtain confirmed Recycle Bin semantics is a hard failure. There is no permanent-delete fallback.
- Each item is journaled before and after the COM operation.
- Directory candidates receive a complete immediate preflight that rejects any descendant reparse point before the directory is submitted to the COM worker.
- The COM result is followed by an identity and existence check; unexpected results are recorded as an engine fault and stop the plan.
- A failed item does not abort unrelated validated items unless the failure indicates a policy or engine fault.
- Policy faults stop the entire plan.
- Cancellation stops scheduling new items and waits for the current COM operation to return.
- Incomplete operations after a crash are marked unknown and are never retried automatically.

## 12. Privilege Model

The desktop app and CLI run unelevated. Version 0.1 contains no elevated helper and no system-scoped cleanup rule.

A future elevated helper must be a separately signed binary. It will communicate over an authenticated named pipe and accept capability-scoped typed requests, not command lines or path lists. That helper is outside the v0.1 implementation plan.

## 13. Desktop Experience

The application opens directly into the cleanup workspace, not a landing or marketing page.

The layout uses:

- A restrained left navigation rail.
- A central scan and result workspace.
- An on-demand details pane for safety evidence.
- A stable bottom action area showing selected count, expected bytes, and Recycle Bin behavior.

Version 0.1 navigation contains only implemented destinations: Safe Cleanup, History, and Settings. Future modules are not displayed as disabled placeholders.

The cleanup workspace states are:

- Idle.
- Scanning.
- Review.
- Executing.
- Completed.
- Completed with skipped or failed items.
- Cancelled.
- Engine fault.

The UI defaults to Simplified Chinese when Windows uses a Chinese locale and otherwise defaults to English. Both languages ship in v0.1. All visible strings come from localization resources.

The visual system is quiet and operational: neutral surfaces, compact typography, semantic risk colors, familiar Windows spacing, Lucide icons, square or lightly rounded controls, and no decorative gradients or marketing composition.

## 14. Error Handling

Errors are structured, localized, and assigned one of these classes:

- `blocked_by_policy`
- `identity_changed`
- `reparse_point`
- `process_running`
- `file_locked`
- `access_denied`
- `recycle_unavailable`
- `io_error`
- `cancelled`
- `engine_fault`

Expected per-item failures appear in the result list with a reason and do not become generic dialogs. Engine faults stop the task and create a diagnostic bundle containing versions, rule IDs, error codes, and redacted internal state. Diagnostic export requires an explicit user action and never uploads automatically.

## 15. Data Retention And Privacy

- No telemetry or network requests are made by the application.
- Full paths remain local because they are needed for useful history and recovery.
- JSONL rotates at 50 MB and retains at most five files.
- SQLite retains 90 days of operation history by default.
- Users can clear history from Settings. The database and rotated logs are removed, then a new journal is created with a single `history_cleared` event so the action remains auditable.
- Diagnostic export redacts the user-profile prefix unless the user explicitly opts to include full paths.

## 16. Testing Strategy

### 16.1 Unit And Property Tests

Tests cover rule parsing, path normalization, protected roots, allowlists, plan hashing, expiry, consent binding, state transitions, and error classification.

Property and fuzz tests cover:

- Case-insensitive paths.
- UNC and device namespaces.
- Extended-length paths.
- Reserved device names.
- Alternate data streams.
- Dot and dot-dot components.
- Control characters.
- Junctions, symlinks, mount points, and unknown reparse tags.
- Race conditions between scan and execution.

### 16.2 Integration Tests

Real filesystem tests run only under disposable temporary trees, virtual disks, Windows Sandbox, or dedicated CI fixtures. Tests create locked files, denied ACLs, reparse points, identity swaps, and cancellation races. Test code refuses roots outside its generated fixture directory.

The COM executor has an in-memory test adapter and Windows-only integration tests. Real tests verify that a fixture can be moved to and restored from the Recycle Bin without touching unrelated files.

### 16.3 UI And Boundary Tests

React tests cover selection, risk display, progress, cancellation, partial failures, history, and localization. Tauri command tests prove that presentation code cannot pass a raw deletion path.

## 17. Continuous Integration And Release Gates

Every pull request must pass:

- Rust formatting and Clippy with warnings denied.
- Rust unit, property, and integration tests.
- Frontend formatting, lint, type checking, and tests.
- Dependency vulnerability audit.
- License-policy validation.
- Tauri and CLI release builds on Windows.
- SBOM generation.
- SHA-256 artifact checksums.

Release sequence:

1. `v0.1.0-alpha.1`: scan-only preview. Execution code is disabled at compile time.
2. `v0.1.0-alpha.2`: Recycle Bin execution for test fixtures and opt-in development builds.
3. `v0.1.0-beta.1`: Recycle Bin execution enabled for built-in low-risk rules after security tests pass.
4. `v0.1.0`: first supported safety-cleanup release.

Unsigned builds are labeled development previews. SystemSift does not instruct users to bypass Windows security warnings. Initial distribution is a portable ZIP plus a user-scoped PowerShell installer. MSI or MSIX distribution waits for a sustainable code-signing process.

## 18. Roadmap

- v0.1: safety core, conservative cleanup, history, GUI, and CLI.
- v0.2: disk analyzer, installer-file cleanup, and project artifact purge.
- v0.3: application inventory and uninstall with registry, service, task, and leftover handling.
- v0.4: system maintenance and live system status.
- v1.0: hardened elevated helper where necessary, signed installers, stable updater, external audit, and full documentation.

Each roadmap stage receives its own design and implementation plan. Later stages cannot bypass or fork the v0.1 safety engine.

## 19. Security Invariants

The project is not releasable if any invariant is false:

1. Presentation code cannot request deletion of an arbitrary path.
2. Every destructive operation originates from an unexpired immutable plan.
3. Every candidate is revalidated by handle immediately before execution.
4. Reparse points are never traversed in v0.1.
5. Administrator rights are never requested in v0.1.
6. Recycle Bin failure never falls back to permanent deletion.
7. Cancellation and crash recovery never retry deletion automatically.
8. All destructive attempts produce audit evidence.
9. CLI and GUI use the same planner, policy, and executor.
10. Cleanup rules cannot broaden global protected-path policy.

## 20. Success Criteria

SystemSift v0.1 is successful when a user can install it without administrator rights, scan supported caches, understand every proposed action in Chinese or English, safely move selected low-risk items to the Recycle Bin, cancel work, review complete history, and receive clear explanations for every skipped or failed item.

No v0.1 release may claim broad system optimization or complete cleanup parity with Mole. The release must accurately describe its narrow safety-first scope.
