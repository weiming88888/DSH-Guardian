# DSH Guardian - technical README

Automatic rollback for **DeepSeek Harness Desktop** (the Windows Electron app):
if a newly installed plugin makes DSH fail to start, the config plane is restored
to the last known-good version, dependencies are reconciled, and DSH is
relaunched.

**Scope:** the `desktop` profile only (`%USERPROFILE%\.dsh\profiles\desktop`),
on Windows. This is not a general-purpose DSH tool. Dependency reconciliation
deliberately bypasses the DSH CLI, which rejects any profile the desktop app
manages:

```
dsh plugin --profile desktop install   ->  rejected ("managed exclusively by
                                           the Electron application")
```

so the app's own bundled pnpm (`resources\runtime\pnpm\dist\pnpm.mjs` with the
runtime's `node.exe`) is invoked inside the profile directory instead. That path
exists only in a desktop installation.

This file is the **technical** reference. The user-facing guide (Chinese) is
`GUIDE-zh.md` in the same folder; the other documents here are `GUI.md` (window
and dialog layout), `LOG.md` (log and event formats) and `ASSETS.md` (screenshots
and their render sources).

Version at the time of writing: **1.2.2** (`AssemblyVersion` in both `.cs` files
and `version` in `Guardian.manifest` are kept in step).

---

## Nothing runs on its own

This is a hard requirement, not a nicety:

| | |
|---|---|
| Scheduled task | **none** (removed; a per-minute task contradicts zero idle cost) |
| Autostart / Run key | **none** |
| Resident process when idle | **none** |
| Started by | the desktop shortcut or `app\dsh-guardian.exe`, and only when you click 开关监视 |
| Stopped by | closing that window (the watcher is bound to it) |

Two resident implementations exist, and both are bound to the process that asked for
them, so neither can outlive the window:

| Started from | Resident process | Stops when |
|---|---|---|
| the window (开关监视) | `dsh-guardian-console.exe watch-loop` — C#, one short PowerShell per round | the window closes (`-ParentPid` + `-ParentStartTicks`) |
| `dsh-guardian.exe arm` | `dsh-watchdog.ps1 -Resident -ParentPid <own pid>` | that process exits |

The watchdog refuses `-Resident` without `-ParentPid`: an unbound resident would keep
probing for up to `-MaxResidentMinutes` after the window that started it was gone.
`-ParentStartTicks` is what makes the binding survive PID reuse.

---

## Files

Paths are relative to the folder the ZIP extracted to. Nothing below depends on
where that folder is, or on the drive letter.

```
<install folder>\
  app\                          program (all file names ASCII)
    dsh-guardian.exe               GUI build: main window; forwards CLI verbs (winexe)
    dsh-guardian-console.exe       console build: every CLI verb lives here
    Guardian.Win.cs                C# source of dsh-guardian.exe
    Guardian.exe.cs                C# source of dsh-guardian-console.exe
    dsh-watchdog.ps1               watcher: probe, decide, roll back
    dsh-snapshot.ps1               snapshots, restore, mark-baseline
    make-shortcut.ps1              writes the desktop shortcut (UTF-8 BOM, see below)
    collect-diagnostics.ps1        diagnostic collector (ASCII, hex-encoded Chinese)
    launch-diagnostics.cmd         diagnostic launcher (ASCII + CRLF); the desktop
                                   shortcut now runs dsh-guardian.exe diagnostics instead
    Guardian.manifest              DPI awareness + asInvoker, embedded at build time
    dsh-guardian-app.ico           7-size icon: 16/24/32 as DIB, 48/64/128/256 as PNG
    build.ps1                      rebuild BOTH exes with the .NET Framework csc
  data\                          all runtime state (created on first run)
    mode.json / state.json / last-tick.json / last-known-good.json / runtime.pid
    watchdog.log / events.jsonl / exe-trace.log / gui-clicks.log / gui-window.json
    console\                       captured stdout+stderr from DSH launches
    诊断报告\                       diagnostic reports (one per run, timestamped)
    snapshots\                     snap-<stamp>-<label>\ and pre-restore-<stamp>\
  docs\
    GUIDE-zh.md                    user guide (Chinese)
    GUI.md                         window / dialog reference
    LOG.md                         log and event reference
    TECHNICAL.md                   this file
    ASSETS.md                      screenshots and render sources
    *.png, *.html                  repository-page images and their HTML sources
  README.md, README.zh-CN.md       repository page (English / Chinese)
  LICENSE
```

---

## Hard constraints when editing

Encoding traps have caused real breakage more than once. They are properties of
Windows, not of this project.

### 1. `.ps1` and `.md` with non-ASCII text need a UTF-8 BOM

Windows PowerShell 5.1 reads a BOM-less `.ps1` using the **system ANSI code page**
(GBK on Simplified Chinese Windows). A non-ASCII literal in the source is then
decoded wrongly.

Two real cases:

| File | Without BOM | With BOM |
|---|---|---|
| `dsh-watchdog.ps1` (2019-era `.cmd`/`.vbs` era) | a Chinese path became `?` and the generated wrapper pointed at a directory that did not exist | n/a - the generator is gone |
| `make-shortcut.ps1` | `强制标签` read back as `寮哄埗鏍囩`, so the localized integrity label never matched | matches |

Verify every script either is pure ASCII or carries a BOM:

```powershell
Get-ChildItem app\*.ps1 | ForEach-Object {
  $b = [IO.File]::ReadAllBytes($_.FullName)
  [pscustomobject]@{
    File = $_.Name
    HighBytes = @($b | Where-Object { $_ -gt 127 }).Count
    Bom = ($b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF)
  }
}
# every row must satisfy: HighBytes -eq 0 OR Bom -eq $true
```

The same rule was applied to the markdown files, so `README.zh-CN.md` and the
`docs\*.md` files are readable under any tool that assumes the ANSI code page.
`.cs` files are compiled by csc as UTF-8 and need no BOM.

When Chinese output is needed from a script that must stay ASCII,
`collect-diagnostics.ps1` stores it as UTF-8 hex in the `$ZH` table and decodes it
at runtime with `T`. Keep that pattern.

### 2. Never generate source code of another language

Earlier versions wrote `.cmd` and `.vbs` wrappers from strings assembled at
runtime. That is forbidden here, for a measured reason: under a Chinese directory
name (`<install folder>\data\`) `-Encoding ascii` turned every non-ASCII byte into
`?`, so `cmd.exe` followed `D:\DS\????\data\console\...` and `wscript.exe`
reported "The system cannot find the path specified." Nothing failed loudly,
because the misdirected log wrote fine - `data\console\` simply stayed empty and
the stderr evidence was never captured.

The wrappers are **gone**. stdout and stderr are captured by
`Start-Process -RedirectStandardOutput/-RedirectStandardError`, so no file in
another language is ever written and no code page can corrupt a path:

| File | Consumer | Written as |
|---|---|---|
| `data\console\console-<stamp>.out` / `.err` | the watcher, then merged | whatever the child writes (byte copy) |
| `data\console\console-<stamp>.log` | the watcher, the GUI, `Get-CrashEvidence` | UTF-8 without BOM |
| `mode.json`, `state.json`, `*.jsonl`, reports | PowerShell / the exe | UTF-8 |
| `runtime.pid` | PowerShell | ASCII (digits only) |
| `data\console\install-<stamp>-<pid>.log` | the watcher | UTF-8 without BOM |

Launch arguments are passed as an argument list, never re-parsed from a generated
file. One consequence worth knowing when editing `Start-Captured`: on Windows
PowerShell 5.1 an **empty** array is treated as "not bound", so
`Start-Process -ArgumentList @()` fails parameter validation before the process
starts. A desktop shortcut whose target is a bare exe with no arguments hits that
path, which is why the call site splats and omits `-ArgumentList` when there is
nothing to pass.

Verify a real capture, end to end (not by inspection):

```powershell
# 1. The launch produced a console log with content:
Get-ChildItem '<install folder>\data\console' | Sort-Object LastWriteTime -Descending | Select-Object -First 3
# 2. No generated .cmd/.vbs exists any more (must print 0):
(Get-ChildItem '<install folder>\data' -Filter 'launch-captured-*' -ErrorAction SilentlyContinue).Count
# 3. CRLF only in the launcher (bare LF must be 0):
$b=[IO.File]::ReadAllBytes('<install folder>\app\launch-diagnostics.cmd')
[regex]::Matches([Text.Encoding]::ASCII.GetString($b),"(?<!`r)`n").Count
```

### 3. Chinese names live in shortcuts and in `data\`, never in `app\`

Every program file name stays ASCII so scripts and paths survive any code page. The
Chinese the user sees is in the desktop shortcuts' display names, in the GUI, and in
the runtime folders under `data\` (`诊断报告\`), whose names are decoded from `$ZH`
hex by the scripts rather than typed into the source.

---

## How a round works

1. **Probe** - one TCP connect to `127.0.0.1:<Port>`, where `<Port>` is resolved
   every round (`Resolve-DshPort`): explicit `-Port` wins, else the live listening
   port of a running DSH, else `data\port.txt`, else 3080. See below.
   The live port is chosen from the DSH process's own listeners: process **name**
   matches first (a command line is text any tool on the box can contain), then among
   the candidates the one that answers `GET /` with a status other than 404 -- DSH's
   internal API answers 404 there, its web UI answers 401/200. Port numbers themselves
   carry no meaning: on this machine the IPC port (9230) is lower than the web UI
   (56167), so "lowest wins" pointed the probe at the wrong socket.
2. **Healthy** - record the tick, clear failure state, done. Nothing else is
   touched: no process scan, no config fingerprint, no log reads.
3. **Unhealthy** - fingerprint the config plane, then decide:
   - inside the boot window of a launch we made -> report "starting" and do not
     relaunch (this is what prevents duplicate instances)
   - otherwise count the failure; a crash loop is proven when either
     `-CrashLoopThreshold` launches died within `-StartGraceSeconds`, or the
     relaunch budget `-BootRetryBudget` was exhausted.
4. **Rollback** (only with `-AutoRollback`, and only when the config plane has
   moved since the last rollback): capture evidence, preserve the broken config
   to `pre-restore-<stamp>`, restore the snapshot, reconcile `node_modules`,
   relaunch.

### Guards that stop it making things worse

| Guard | Effect |
|---|---|
| no `last-known-good.json` | refuses to roll back, logs `ROLLBACK-IMPOSSIBLE` |
| config unchanged since last rollback | **never rolls back the same configuration twice** |
| rollback did not help | `relaunchStopped` - stops relaunching, says so once |
| `-MaxAutoRollbacks` (default 2) | hard cap per episode |

Log noise is deduplicated by signature, so a long-running watcher does not fill
the log with the same message every round.

A damaged `state.json` is a special case: it is not JSON, so it is treated as "no
state yet". The file is renamed to `state.json.corrupt-<stamp>` and an
`STATE-CORRUPT` event is recorded before a fresh state is written, so the rollback
history is not lost silently.

---

## Dependency reconciliation

`dsh plugin --profile desktop install` is **not usable**: the CLI refuses that
profile ("managed exclusively by the Electron application"). The app's own
bundled pnpm is invoked directly instead:

```
<app>\resources\runtime\primary-runtime\dependencies\node\bin\node.exe
<app>\resources\runtime\pnpm\dist\pnpm.mjs  install --no-frozen-lockfile
```

run in the profile directory. Measured at ~0.7 s and a no-op when the lockfile is
already satisfied. `--no-frozen-lockfile` is deliberate: it repairs drift instead
of failing on it.

---

## CLI

```
dsh-guardian.exe            open the main window (no arguments)
dsh-guardian.exe logs       show the error log
dsh-guardian.exe baseline   mark the current state as the good baseline
dsh-guardian.exe rollback   pick a version, then roll back / set target
dsh-guardian.exe preview    show the rollback plan, writes nothing
dsh-guardian.exe arm        start watching (runs with this window)
dsh-guardian.exe disarm     stop watching
dsh-guardian.exe on         same as arm
dsh-guardian.exe off        same as disarm
dsh-guardian.exe shortcut   create both desktop shortcuts (manual only)
dsh-guardian.exe diagnostics  collect a diagnostic report (as the shortcut does)
dsh-guardian.exe probe      write a one-line probe record and exit
dsh-guardian.exe watch-loop  run the restart loop in the foreground (console window)
dsh-guardian.exe help       the same text
```

Both builds accept these verbs: the GUI build forwards any recognised verb to
`dsh-guardian-console.exe` next to it, so `dsh-guardian.exe shortcut` works as
documented and there is only one implementation of each verb.

`dsh-snapshot.ps1` accepts
`-Action Create|List|Verify|Restore|Mark-Good|Promote|Delete`, plus `-DryRun` and
`-Force`. `Delete` takes either `-Snapshot <name[,name]>` or `-All` (every
`snap-*` directory), and honours `-DryRun`.

Path parameters, for running any of this against a throwaway directory instead of
the real profile. `-DataDir` alone is **not** enough - `-DshHome` must be passed
too, or the profile defaults to the real one:

```
dsh-watchdog.ps1   -DataDir <dir> -DshHome <dir> -ProfileName <name>
                   -LaunchCommand <cmd> -ProcessMatch <pattern> -Port <n>
dsh-snapshot.ps1   -DataDir <dir> -DshHome <dir> -ProfileName <name>
                   [-SnapshotRoot <dir>]
```

---

## Rebuilding

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "app\build.ps1"
```

`build.ps1` produces **two** executables: `Guardian.Win.cs` -> `dsh-guardian.exe`
and `Guardian.exe.cs` -> `dsh-guardian-console.exe`, both with the manifest and
the icon embedded. It needs nothing but the .NET Framework compiler that ships
with Windows: no NuGet, no network, no admin rights.

`/target:winexe` is intentional. `/target:exe` produces a console (CUI) program,
and anything that launches a CUI program - Task Scheduler, a parent process -
allocates a **visible console window**. That was the intermittent terminal popup.

Rebuild after touching the icon, the manifest or either `.cs` file: the icon and
the manifest are embedded into the exe at compile time, so a stale exe keeps the
old bytes.

---

## Diagnostics

Double-click the "DSH Guardian 诊断" shortcut (it runs `dsh-guardian.exe diagnostics`),
or run `launch-diagnostics.cmd` directly.
It writes a Chinese report into **`data\诊断报告\诊断报告-<stamp>.txt`** - inside
the tool folder, never onto the desktop - and opens both the report and its
folder. Contents: program type (PE subsystem), script ASCII purity, mode, watcher
liveness, scheduled-task and autostart presence, DSH profile state, port probes,
all logs, crash evidence and the snapshot list. Read-only apart from that report.

Note that the report folder name and file name are Chinese, built at runtime by
decoding `$ZH` entries - the script itself stays ASCII, as required above.

---

## Known limits

- Granularity is "is the port answering", not in-process transient errors.
- **The port is detected, not configured** (`Resolve-DshPort`). Order: explicit
  `-Port`, then the live listening port of a DSH process, then `data\port.txt`,
  then 3080. Detection needs the process to exist; when DSH is down the cached
  file is what keeps the watcher pointed at the right port, so deleting
  `data\port.txt` while DSH is already dead falls back to 3080 and can cause one
  round of false crash detection. `-Port` remains the way to pin it.
- **A running DSH process is never "fixed" by starting a second one, and its
  configuration is never rolled back on a hunch.** When the probe fails but a DSH
  process is alive, the round logs `Not launching: N DSH process(es) are already
  running while port P does not answer` and counts the failure instead of relaunching.
  If that reaches the crash-loop verdict, rollback is withheld as well
  (`ROLLBACK-WITHHELD`) and the log says it looks like a port problem. Nothing is
  changed while a DSH process is alive: the rescue path (rollback + relaunch) runs when
  the process is gone -- which is what a real startup crash loop looks like -- or when
  process information is unavailable (degraded mode).
- The launcher merges the child's captured stdout/stderr into
  `console-<stamp>.log` immediately after starting it, while the child is usually
  still running, so that first merge cannot see output that has not been written
  yet. The `.out`/`.err` files are left in place and `Get-CrashEvidence` merges
  them again when a crash is actually investigated; a short-lived child that exits
  between two rounds can still leave the merged log thin.
- The watcher only runs while its window is open. That is the price of "nothing
  runs unless I open it"; the two cannot both be satisfied.
- Snapshot names are long; the version-selection dialog trims the `snap-` prefix
  when displaying.
