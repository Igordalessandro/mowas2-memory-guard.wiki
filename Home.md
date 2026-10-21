# Men of War: Assault Squad 2 Memory Guard — technical wiki

This page is the maintainer and AI-agent handoff for
[`Igordalessandro/mowas2-memory-guard`](https://github.com/Igordalessandro/mowas2-memory-guard).
Read it together with the repository README, the active experimental release
notes, and the source before changing the DLL.

The project is an experimental 32-bit `dbghelp.dll` proxy for the Steam build
of *Men of War: Assault Squad 2*. It mitigates specific allocator failures,
preserves crash diagnostics, adds narrowly scoped compatibility fixes, and
refuses VAC-secured hosting and joining while the custom DLL is loaded.

> **Account-risk disclosure:** process modification may be incompatible with
> anti-cheat systems. The guards refuse secure sessions; they do not disable
> VAC or guarantee that an account cannot be penalized. Users and contributors
> assume that risk.

## Current release state

| Track | Version | Purpose |
| --- | --- | --- |
| Stable GitHub “Latest” | `v2.4.2` | Rollback build with the unsafe Steam matchmaking interception removed |
| Experimental branch | `experimental/allocator-diagnostics-v2.5` | Development and field diagnostics |
| Current prerelease | `v2.5.0-experimental.10` | Exact release attribution, fresh failure snapshots, separate large history and aligned hole counts |
| Experimental.10 source commit | `6ea7f0968c37198587cf718cddccbe729ed65210` | Tag and release asset source |
| Experimental.10 DLL SHA-256 | `4b142c4ca7cf42dab7f5d91c0776585951d9b1cb28899e686d015f69cd26583e` | Verify the published `dbghelp.dll` |

Do not make a prerelease the stable “Latest” release accidentally. The stable
track remains `v2.4.2` until a maintainer deliberately promotes a newer build.

## Supported target

- Game executable: `mowas_2.exe`
- Steam game version: `3.262.1`, October 2019
- Process architecture: PE32/x86
- Preferred image base: `0x00400000`
- DLL architecture: PE32/x86, even on x64 Windows or Proton WoW64
- Injection/loading mechanism: place the proxy beside the executable as
  `dbghelp.dll`

The two mandatory engine hook offsets are relative virtual addresses:

```text
engineAlloc      0x00809041
engineAllocCore  0x0010E4F0
```

They are validated against expected instruction bytes before MinHook changes
code. A different, repacked, or modified executable must not be treated as
compatible merely because it has the same filename.

“64-bit diagnostic counters” means only that allocation totals use 64-bit
integers so they do not wrap during long sessions. It does **not** mean the
game, DLL, pointers, address space, or multiplayer protocol became 64-bit.

## Runtime architecture

Startup is intentionally layered and fail-closed:

1. Windows or Proton loads the local `dbghelp.dll` proxy.
2. `DllMain` checks for `mowas_2.exe`. Editors and utilities remain in
   proxy-only mode.
3. A worker initializes logging and crash capture outside the loader lock.
4. The VAC host guard installs first. Failure closes the game.
5. The memory guard reserves emergency virtual-address ranges.
6. After the startup delay, the VAC join guard installs. Failure closes the
   game.
7. The engine allocation hooks install after signature validation.
8. Registry modules install in priority order:
   - `long_path_guard`, priority 90;
   - `allocator_profiler`, priority 100.

The DLL exports the two functions the game expects from real `dbghelp.dll`:

```text
ImageNtHeader
MiniDumpWriteDump
```

The proxy copies the real system DLL to `%TEMP%`, loads that copy, and forwards
those functions. This avoids Windows module-name deduplication returning the
proxy itself.

### Editor and Workshop isolation

Since experimental.5, game-only initialization requires that
`GetModuleHandleW(L"mowas_2.exe")` succeeds. These programs receive only the
transparent dbghelp forwarding layer:

- `mowas_2_ed.exe`
- `mowas_2_workshop.exe`
- unrelated executables that happen to load the DLL

Do not remove this gate. Earlier game-specific initialization prevented the
editor from launching and could overwrite the game’s compact report.

## Memory mitigation

### Known corrupt lobby request

The original [`Lukas-Ldc/mowas2-perf`](https://github.com/Lukas-Ldc/mowas2-perf)
project identified a lobby/skirmish failure requesting `2,147,483,552` bytes
(`0x7fffffa0`). This project preserves that insight but replaces **only** that
exact sentinel request with 4 MiB. Do not revive the old broad rule that
shrinks every request over 1 GiB; that could silently under-allocate a valid
request.

### Emergency address-space reserves

Experimental.8 reserves, but does not commit, four virtual-address ranges:

| Stage | Size | Current role |
| --- | ---: | --- |
| Primary | 8 MiB | First pressure relief; can be re-armed after sustained recovery |
| Critical | 8 MiB | Lower-threshold pressure relief |
| Final | 48 MiB contiguous | Held for a known large request or an observed allocation failure |
| Recovery | 32 MiB contiguous | Failure-only second chance; never released by large-request preflight |

Experimental.6 changed the final policy after a native-Windows RobZ report.
That report had 37 MiB total VA free, a largest hole below 1 MiB, and a maximum
request near 33 MiB. Releasing the final block merely because general pressure
was high let small allocations fragment it before the large request arrived.
The final 48 MiB block is therefore protected from ordinary small-allocation
churn.

Experimental.8 follows a later report from the same heavy-mod scenario. The
final reserve had already been released for a large request. A later
16,777,235-byte `HeapAlloc` backing request then failed with 55 MiB total VA
free but a largest hole of only 4 MiB. Committed, reserved, and free regions
accounted for about 4,094 MiB, confirming genuine x86 address-space exhaustion
and fragmentation rather than a shortage of physical RAM.

The recovery stage exists to preserve one more contiguous opportunity after
the large-request stage is consumed. Failure handling releases at most one
stage and retries the identical allocation before advancing. If releasing the
recovery stage makes the retry succeed, the same thread authorizes an attempt
to reserve a new 8–32 MiB recovery block from the largest remaining hole while
leaving at least 8 MiB unreserved. A failed retry does not authorize re-arming.
The owner-thread/state gate prevents the monitor or another allocator thread
from reserving the newly freed space before the original retry outcome is
known.

The guard can recover a request only if releasing reserve space produces a
large-enough contiguous region. It cannot increase the x86 address space,
reclaim live engine objects, or guarantee that a very large mod battle fits.
The supported executable is already Large Address Aware.

### Allocator observation

The profiler patches only the game executable’s imports for:

- `HeapAlloc`
- `HeapReAlloc`
- `HeapFree`
- `VirtualAlloc`
- `VirtualFree`

It retains the original allocators. On failure, it releases one eligible
reserve stage and retries the identical request, advancing to another stage
only if that retry also fails. Reports record released MiB, retry count, and
whether recovery succeeded or no retry was possible. Sampling tables,
per-heap records, call-site records, and the 256-entry flight recorder use
fixed static storage so diagnostics do not begin allocating heavily while the
game is under pressure.

Important field finding: one three-hour session recorded roughly 1.487 billion
allocation calls. That was why diagnostic totals moved to aligned 64-bit
atomic counters. It was a diagnostics-overflow risk, not proof that the game
retained 1.487 billion live allocations.

### Experimental.9 review repairs

The full evidence and implementation record is
[`docs/REVIEW-2026-10-20.md`](https://github.com/Igordalessandro/mowas2-memory-guard/blob/v2.5.0-experimental.9/docs/REVIEW-2026-10-20.md).

Experimental.9 preserves the 8/8/48/32 MiB policy while serializing recovery
release, retry ownership and rearm publication. A competing release cannot
lose its retry metadata when another thread finishes publishing a replacement
reserve. The production portable state helper has a coordinated concurrency
regression; Windows uses an SRW lock for the same transitions.

The allocator observer no longer spends VA reserves on invalid parameters or
operations that cannot benefit from a new address range. Resource-exhaustion
errors are still recorded even when a reserve retry is inapplicable. Wrappers
preserve native error codes. Sample records are detached before native
free/realloc allows address reuse and restored if the operation fails. Global
sampled-live totals remain active after site registration fills; a per-thread
cache and at-most-16-slot saturated lookups keep existing hot sites current.
Rankings remain partial sampling evidence, not proof of ownership or a leak.

File wrappers now also handle short relative inputs in long working directories
and preserve UNC share roots. They retain native error codes after path
cleanup, including successful `CreateFile` status. Repeated failed long-path
probes have bounded logging instead of writing every event to disk.

The worker preloads real dbghelp forwarding targets while memory is healthy.
If a temporary system copy is already mapped by another process, its complete
contents must match the current system DLL before it can be reused.

### Experimental.10 diagnostic experiment

The [diagnostic guide](https://github.com/Igordalessandro/mowas2-memory-guard/blob/v2.5.0-experimental.10/docs/EXPERIMENTAL-10-Diagnostics.md)
documents the new fields, tests and limitations. Allocation policy remains
experimental.9's. This build adds evidence rather than new claims about
reclaiming engine memory or lifting the x86 address limit.

The full experimental.6/PID 105424 log shows final reserve release about
3 minutes 19 seconds before failure. A 64 MiB free region near the old reserve
address persisted for over a minute after release. A successful 10.3 MiB
allocation was recorded on the same thread 78 tick milliseconds before the
16 MiB failure. This refines the earlier theory: the maximum 33 MiB request
was not proven to have immediately consumed the reserve.

- `MEM GUARD PREFLIGHT` records the exact triggering engine request, caller,
  thread/tick, stage and before/after VA measurements for every actual
  preflight release, including a rearmed primary stage.
- `MEM FAILURE SNAPSHOT` walks process VA before reserve release/retry and
  after actual retry results, with `phase=initial/retry_ok/retry_failed`.
  `complete=0` marks an incomplete walk; concurrent threads can change memory
  during any scan, so these are not atomic map transactions.
- `MEM HOLES` and failure snapshots count aligned regions fitting one
  4/8/16/32 MiB reservation. Counts overlap; a 32 MiB hole contributes to all
  four. They neither add together nor guarantee an allocation will succeed.
- `ALLOC LARGE HISTORY` retains 32 requests of at least 1 MiB and dumps the
  newest 16 at detailed summaries/failures. Tiny pressure events cannot evict
  this ring. Native and enclosing-engine records can represent the same
  logical operation; do not sum them as independent ownership. Recording
  happens after completion/retries, not at request start.

The large history uses fixed storage and copies a bounded snapshot under a
short lock before logging outside it. No per-large-request disk output or new
small-request VA scan is added. Failure-time measurements are pinned in the
compact `mem_fail` field; later periodic measurements remain in the full log.
No reports are uploaded automatically.

## Long-path compatibility (since experimental.7)

### Reported symptom

A network game could not be created when the path to game or mod resources
exceeded roughly 255 characters. The UI reported a resource modification or
desynchronization error, while single-player still loaded the content.

The supported executable imports both ANSI and Unicode Win32 file APIs. The
multiplayer resource checker plausibly performs an enumeration/hash pass that
single-player does not perform. Windows historically applies a `MAX_PATH`
boundary unless callers use extended-length paths or the modern opt-in.

Microsoft documents the extended `\\?\` path form here:

<https://learn.microsoft.com/windows/win32/fileio/maximum-file-path-limitation>

### What the compatibility layer does

For paths of 248 characters or more, `long_path_guard`:

1. normalizes slash direction;
2. makes relative or root-relative paths absolute;
3. collapses `.` and `..` components before using extended syntax;
4. converts drive paths to `\\?\C:\...`;
5. converts UNC paths to `\\?\UNC\server\share\...`;
6. calls the original Windows API; and
7. restores the exact Windows error code on failure.

It patches only these imports in `mowas_2.exe`:

- `CreateFileA`
- `CreateFileW`
- `FindFirstFileW`
- `FindFirstFileExA`
- `FindFirstFileExW`
- `GetFileAttributesW`
- `GetFileAttributesExW`

`FindNextFileA/W` do not accept a path and therefore do not need rewriting.
`GetFullPathNameA/W` are deliberately not made to return more data than the
game’s caller-provided buffer can hold.

ANSI APIs remain ANSI APIs. Their path is converted to Unicode for preparation
and converted back before the original ANSI function is called, preserving
the expected output structures and enumeration-handle behavior.

The compatibility layer does **not** alter:

- file or archive bytes;
- resource hashes;
- mod identifiers;
- multiplayer packets;
- Steam matchmaking;
- Steam persona or friend interfaces.

### Validation and remaining uncertainty

The experimental.7 helper succeeded in reading a real 306-character test path
after producing an extended path. The final DLL was also verified as x86 and
checked for the expected exports and target imports.

That smoke test validates the Win32 mechanism, not the exact multiplayer UI
reproduction. If the engine first truncates a path into an internal 255-byte
buffer, an API hook cannot reconstruct the lost suffix. Use the evidence split:

- `LONG PATH ... rewritten=yes result=ok`: the Win32 boundary was crossed and
  successfully handled; investigate later resource identity/hash logic if the
  UI still rejects the session.
- `LONG PATH ... rewritten=yes result=failed error=N`: decode the Win32 error
  and inspect which API failed.
- No `LONG PATH` lines during a reliable reproduction: the path was probably
  truncated or rejected before reaching the imported file APIs. Reverse
  engineer the internal multiplayer resource-check path next.

Useful strings present in the game/localization data include:

```text
mp/sync/txt_resourcedesync
mp/sync/txt_resourcedesyncfor
mp/sync/txt_rescheckingfailed
mp_resource {path} - display mp resources
mp_resource_details
mp_resource_sync
```

These are investigation anchors, not verified patch addresses.

## VAC safety invariants

Every release and experimental build must retain all of these rules:

1. Secure `SteamGameServer_Init` modes are rejected.
2. `SteamUser018::InitiateGameConnection` is rejected when `bSecure` is true.
3. Failure to install either guard closes the game.
4. Insecure hosting and joining call the original Steam APIs.
5. SteamMatchmaking and persona/friend interfaces are not modified.

The visible **VAC Secured** checkbox remains checked by default because the DLL
does not patch UI state. If the user forgets to uncheck it, the host guard
blocks secure initialization and shows a warning. The join guard independently
blocks creation of the authentication blob for a secure server.

The join guard detours the implementation already referenced by the
SteamUser018 vtable. It must **not** overwrite the Proton-owned vtable. An older
approach that modified Steam interface dispatch data was implicated in lobby
friend/persona names changing and a Proton Steam IPC-thread crash.

These guards are refusal boundaries, not an anti-cheat bypass. Do not describe
them as disabling VAC, making a secure server insecure, or guaranteeing account
safety.

## Diagnostics

### Detailed session logs

The game directory retains the newest ten timestamped files:

```text
mowas2-memory-guard-YYYY-MM-DD-HHMMSS-mmm-pPID.log
```

They include hook installation, memory maps, allocator totals, sampled
call-site rankings, heap compatibility, the allocation flight recorder,
reserve transitions, allocation failures, crash capture, and long-path events.

Long-path events intentionally record only API name, character count, rewrite
status, result, and Windows error. Do not add full user paths to public reports.

### Steam-comment report

`DLL Crash Report.txt` is continuously rewritten, ASCII-only, and capped at
900 bytes so it can fit in one Steam comment. It contains bounded fields for:

- session and architecture;
- reserve configuration;
- crash or still-running state;
- sticky latest allocation failure;
- latest important event;
- memory snapshot;
- allocator totals; and
- hottest sampled request/retained sites.

The exact last allocation failure is intentionally separate from general
events so a later reserve transition cannot erase it. When requesting a field
report, also ask for active mods, map and unit settings, last action, and
whether the game showed a dialog or silently returned to the desktop.

Since experimental.9, startup first preserves `DLL Crash Report.txt` as
`DLL Crash Report.previous.txt`. The formatter keeps whole ASCII lines,
prioritizing session, crash, allocation failure and memory data. Optional fields
can be omitted with `omitted=optional_fields`; use the detailed log for the
rest.

The exception filter writes a minimal `DLL Emergency Crash.txt` before normal
formatting. If another thread holds the logger lock, the handler skips regular
logging and still chains the game's previous exception filter. This file also
has one `.previous.txt` backup. If a backup fails, the original is not
truncated. Engine-handled termination may never reach this exception filter.

### Reading memory reports

- High physical RAM does not imply free x86 virtual address space.
- `free` is total free process VA; `largest` is the largest contiguous hole.
- A request can fail when `free` is numerically sufficient but `largest` is
  smaller than the request.
- `requested` or `total` is cumulative allocation traffic, not live memory.
- `sampled_live_est` is a sampling estimate and can be noisy.
- `sites_saturated=1` means detailed call-site registration stopped at its
  fixed capacity; global and sampled diagnostics continue.

## Building reproducibly

Clone submodules before building; MinHook is pinned under `thirdparty/`.

### Windows

Use an x86 Visual Studio C++ toolchain:

```bat
build.bat
```

### Linux

Use the official llvm-mingw archive and point the script at its extracted root:

```sh
LLVM_MINGW_ROOT=/path/to/llvm-mingw ./build-linux.sh
```

Experimental.10 was built with the official `20261006` UCRT Ubuntu 22.04 x86_64
archive from `mstorsjo/llvm-mingw`. Archive SHA-256:

```text
5f9c6ed95b2d4bdb2869a488c5fd5857fbdabcf288a0aa3eb1da43f6a08d8ab4
```

The build script recursively compiles every `src/**/*.cpp`, links a 32-bit
DLL, strips it, prints its export table, and writes `dist/dbghelp.dll`.

Set `MOWAS2_BUILD_DIR` and `MOWAS2_DIST_DIR` for separate development outputs.
Run `bash tests/run-native.sh` on Linux; set `MOWAS2_TEST_SANITIZERS=1` for
ASan/UBSan. `tests/run-windows.ps1` runs 13 i686 regression executables with
the pinned llvm-mingw Windows toolchain. The GitHub regression workflow runs
both platforms. Five portable suites cover recovery state, reports, retry
policy, aligned fit counts and large-history concurrency. These tests use controlled
delegates, without game injection or Steam authentication. They do not replace
a real RobZ/Steam/Proton compatibility session.

For experimental.10, the [regression run](https://github.com/Igordalessandro/mowas2-memory-guard/actions/runs/39527019786)
passed all five portable Linux sanitizer suites and all 13 Windows x86 regression
executables successfully. Only documentation changed after that tested source
commit; the tagged release includes the recorded validation result.

### Minimum validation before publishing

1. Confirm a clean or fully understood Git worktree.
2. Update `MEMORY_GUARD_VERSION` in `src/app/config.h`.
3. Build without warnings in the changed translation units.
4. Verify `file dist/dbghelp.dll` reports PE32/i386.
5. Verify exports contain only the expected proxy functions.
6. Verify the supported executable imports every API an IAT module requires.
7. Search the binary for the new version and guard-identification strings.
8. Run a narrowly isolated smoke test relevant to the change.
9. Confirm the editor remains proxy-only and the game installs both VAC guards
   before calling the build tested. Do this only when no unrelated Proton game
   is running.
10. Generate and publish a SHA-256 file.
11. Commit, push the experimental branch, create an annotated version tag, and
    publish a GitHub **prerelease**.
12. Verify the release asset digest and confirm `v2.4.2` is still “Latest”.

Always pass `--repo Igordalessandro/mowas2-memory-guard` to `gh release`
commands. The checkout also has an upstream remote, and relying on inferred
repository selection can query the wrong project.

## Safe testing and operational hygiene

- Never scan an entire home directory or Steam library when a known exact path
  or targeted `rg` query is sufficient.
- Do not leave recursive `find`, `rg`, compiler, Wine, or SSH processes running.
- Never kill `wine`, `wineserver`, Proton, or similarly named processes by a
  broad pattern. Multiple games and prefixes may coexist. Record exact PIDs and
  ownership before terminating anything.
- For standalone Wine tests, create an isolated temporary `WINEPREFIX`; do not
  reuse the default prefix or a running Steam/Proton prefix.
- Do not replace a DLL while the game or editor has it mapped.
- Do not deploy to another computer without explicit authorization for that
  machine in the current request.
- Remote deployment should be silent and narrowly scoped, but only after
  confirming the remote game and editor are closed and preserving a rollback
  copy.
- Never delete saves, mods, logs, executables, or old releases as “cleanup”.

## Release and rollback rules

- Stable and experimental are separate tracks.
- Never overwrite an existing GitHub release asset under the same tag. Publish
  a new experimental number.
- Keep release notes candid about what was reproduced versus inferred.
- Do not claim that an x86 memory ceiling has been removed.
- Preserve a known-good DLL before local deployment.
- Uninstall by removing the local `dbghelp.dll`; on Proton also remove the
  `WINEDLLOVERRIDES`/Protontricks override.
- The DLL does not intentionally modify saves or permanently patch
  `mowas_2.exe`.

## Recommended investigation order

### Long-path report persists

1. Reproduce with the current experimental build and collect the matching
   detailed log.
2. Classify it using the three `LONG PATH` cases above.
3. If Windows calls succeed, compare the exact active-mod list and resource
   ordering on every peer.
4. If no long-path event occurs, trace callers around the multiplayer resource
   strings and the `mp_resource` console commands.
5. Locate the internal buffer and its ownership before changing a size or
   structure layout. A field-width change may affect serialization and peer
   compatibility.
6. Do not patch a guessed 255-byte constant globally.

### Heavy-mod allocation crash persists

1. Collect the 900-byte report and newest detailed log.
2. Compare the failed request with `largest`, not only total `free` VA.
3. Determine which reserve stages were held and which stage each retry
   released. Experimental.8 reports released MiB and retry count.
4. If recovery was used, determine whether it re-armed and at what size.
5. Use flight-recorder and engine-sample RVAs to identify the ownership path.
6. Separate a leak, long-lived content, and fragmentation hypotheses.
7. Treat allocator replacement, address-window schemes, or a true x64 port as
   separate research projects; none can make existing 32-bit pointers address
   arbitrary 64-bit memory without extensive engine changes.

## Source map

| Area | Important files |
| --- | --- |
| Version and constants | `src/app/config.h` |
| Loader and executable gate | `src/app/dllmain.cpp` |
| Real dbghelp forwarding | `src/app/dbghelp_proxy.cpp` |
| Mandatory engine hooks and module startup | `src/orchestration/hooks.cpp` |
| Emergency reserves | `src/orchestration/memory_guard.cpp` |
| Engine allocation wrappers | `src/orchestration/engine_alloc.cpp` |
| Allocator telemetry | `src/diagnostics/allocator_profiler.cpp` |
| Aligned free-hole counts | `src/diagnostics/address_space_stats.h` |
| Separate large-allocation history | `src/diagnostics/large_allocation_history.h` |
| Experimental.10 fields and test guide | `docs/EXPERIMENTAL-10-Diagnostics.md` |
| Crash capture | `src/diagnostics/crash_report.cpp` |
| Long-path compatibility | `src/compat/long_path_guard.cpp` |
| VAC host refusal | `src/safety/vac_host_guard.cpp` |
| VAC join refusal | `src/safety/vac_join_guard.cpp` |
| Fixed module registry | `src/shared/core/registry.cpp` |
| Logs and compact report | `src/shared/logging/logger.cpp` |

## Historical lessons

- Narrow exact fixes are safer than broad “large allocation” heuristics.
- Total free memory is not equivalent to a large contiguous allocation.
- A reserve released too early can be consumed and fragmented before the
  request it was meant to rescue.
- Diagnostics must remain bounded and cheap under pressure.
- Steam/Proton interface tables may be shared or bridge-owned; avoid mutating
  them.
- Editor compatibility must be tested because the editor loads the same proxy.
- Successful single-player loading does not prove the multiplayer resource
  verification path can enumerate and identify the same content.
- A compatibility shim should preserve observable API semantics and log enough
  evidence to falsify its own hypothesis.

When changing this project, preserve the evidence trail: record the input
report, the hypothesis, the exact boundary patched, validation performed,
remaining uncertainty, version, commit, and published artifact hash.
