# Troubleshooting Unexpected CPU Consumption in an Idle Python Interpreter

## A Reusable Diagnostic and Reproduction Guide for Windows

This guide accompanies the case study **Investigating Abnormal CPU Utilization in an Idle Python Interpreter on Windows**.

It provides a systematic procedure for identifying unexpected resource consumption associated with Python interpreters, automatically loaded modules, and third-party dependencies.

The procedure prioritizes measurement, isolation, and reversible experimentation over reinstalling software or modifying system configuration.

## 1. Prerequisites

Required:

- Windows.
- PowerShell.
- Python.
- Permission to inspect the affected processes.

Optional:

- Microsoft Sysinternals Process Explorer.
- Hardware temperature monitoring software.
- Git for recording investigation artifacts.

Administrator privileges are not normally required to inspect processes belonging to the current user.

## 2. Establish the Investigation Environment

Record the interpreter version and executable location.

```powershell
python --version

Get-Command python -All

where.exe python
```

If the Python launcher is available:

```powershell
py -0p
```

Record the PowerShell version:

```powershell
$PSVersionTable
```

Record processor information:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name,
                  NumberOfCores,
                  NumberOfLogicalProcessors
```

Record operating system information:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,
                  Version,
                  BuildNumber,
                  OSArchitecture
```

Export the installed package inventory:

```powershell
python -m pip freeze |
    Set-Content python-packages.txt
```

These details improve reproducibility and allow investigators to compare different environments.

## 3. Establish the Baseline

### Terminal A

Launch Python:

```powershell
python
```

Identify the process:

```python
import os
import sys

print("PID:", os.getpid())
print("Executable:", sys.executable)
print("Version:", sys.version)
```

Leave the interpreter idle at the interactive prompt.

### Terminal B

Enumerate Python processes:

```powershell
Get-Process python* |
    Select-Object Id,
                  ProcessName,
                  CPU,
                  WorkingSet64
```

Inspect command lines and parent processes:

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'python.exe'" |
    Select-Object ProcessId,
                  ParentProcessId,
                  ExecutablePath,
                  CommandLine |
    Format-List
```

The interpreter's PID should be used to ensure subsequent measurements target the correct process.

Do not assume that all Python processes belong to the same application.

## 4. Reliable CPU Monitoring

The following reusable script improves the measurement method used during the original investigation.

Unlike the original script, it measures actual elapsed wall-clock time rather than assuming that every sampling interval lasts exactly five seconds.

It also exports the results to a CSV file for later analysis.

Save as `Measure-ProcessCPU.ps1`.

```powershell
param(
    [Parameter(Mandatory = $true)]
    [int]$TargetPid,

    [ValidateRange(1, 3600)]
    [int]$Interval = 5,

    [ValidateRange(1, 10000)]
    [int]$Samples = 12,

    [string]$OutputFile = "cpu-measurements.csv"
)

$logicalProcessors = [Environment]::ProcessorCount

$results = @()

for ($i = 0; $i -lt $Samples; $i++) {

    $process = Get-Process `
        -Id $TargetPid `
        -ErrorAction SilentlyContinue

    if (-not $process) {
        Write-Warning "Target process no longer exists."
        break
    }

    $initialStartTime = $process.StartTime
    $cpuBefore = $process.TotalProcessorTime.TotalSeconds

    $timer = [System.Diagnostics.Stopwatch]::StartNew()

    Start-Sleep -Seconds $Interval

    $process = Get-Process `
        -Id $TargetPid `
        -ErrorAction SilentlyContinue

    if (-not $process) {
        Write-Warning "Target process exited."
        break
    }

    if ($process.StartTime -ne $initialStartTime) {
        Write-Warning "Process identity changed."
        break
    }

    $cpuAfter = $process.TotalProcessorTime.TotalSeconds

    $timer.Stop()

    $elapsed = $timer.Elapsed.TotalSeconds

    $cpuDelta = $cpuAfter - $cpuBefore

    $coreUsage = ($cpuDelta / $elapsed) * 100

    $totalUsage = $coreUsage / $logicalProcessors

    $result = [PSCustomObject]@{
        Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        PID = $TargetPid
        Process = $process.ProcessName
        ElapsedSeconds = [math]::Round($elapsed, 4)
        CPUSeconds = [math]::Round($cpuDelta, 4)
        CoreUsagePercent = [math]::Round($coreUsage, 2)
        TotalUsagePercent = [math]::Round($totalUsage, 2)
        WorkingSetMiB = [math]::Round(
            $process.WorkingSet64 / 1MB,
            2
        )
    }

    $results += $result

    Write-Host (
        "{0} | PID: {1} | CPU seconds: {2:N4} | " +
        "Core usage: {3:N2}% | Total CPU: {4:N2}%"
        -f $result.Timestamp,
           $result.PID,
           $result.CPUSeconds,
           $result.CoreUsagePercent,
           $result.TotalUsagePercent
    )
}

if ($results.Count -gt 0) {

    $results |
        Export-Csv `
            -Path $OutputFile `
            -NoTypeInformation

    Write-Host "`nMeasurement summary:"

    $results |
        Measure-Object `
            -Property CoreUsagePercent `
            -Average `
            -Minimum `
            -Maximum

    Write-Host "`nResults exported to: $OutputFile"
}
```

Example execution:

```powershell
.\Measure-ProcessCPU.ps1 `
    -TargetPid 15028 `
    -Interval 5 `
    -Samples 18 `
    -OutputFile baseline.csv
```

Replace `15028` with the actual interpreter PID.

This enhanced script was prepared after the original investigation. It should be independently tested before being adopted as a production monitoring tool.

### Interpreting the results

| Core-equivalent utilization | General interpretation |
|---:|---|
| Approximately 0% | Process is effectively idle. |
| Below 1% | Minor intermittent activity may be present. |
| 1–10% | Noticeable background activity; context required. |
| 10–50% | Significant sustained workload for an apparently idle process. |
| 50–100% | Substantial utilization of one logical processor. |
| Above 100% | Work is being distributed across multiple logical processors. |

These are diagnostic heuristics rather than universal performance thresholds.

## 5. Differential Interpreter Testing

Perform each test separately.

Close the previous interpreter, launch the new configuration, obtain its PID, and collect a new CPU measurement.

| Test | Command | Output file |
|---|---|---|
| Baseline | `python` | `baseline.csv` |
| Disable user packages | `python -s` | `no-user-site.csv` |
| Disable site initialization | `python -S` | `no-site.csv` |
| Ignore Python environment variables | `python -E` | `ignore-environment.csv` |
| Isolated mode | `python -I` | `isolated.csv` |
| Combined isolation | `python -I -S` | `fully-isolated.csv` |

### Investigation decision tree

```mermaid
flowchart TD
    A[Unexpected Python CPU consumption] --> B[Identify correct PID]
    B --> C[Confirm sustained CPU activity]
    C --> D[Test python -I -S]
    D --> E{CPU returns to normal?}

    E -->|No| F[Investigate console, runtime and native threads]
    E -->|Yes| G[Test python -s]

    G --> H{CPU returns to normal?}
    H -->|Yes| I[Investigate user site-packages]
    H -->|No| J[Test python -S and python -E]

    J --> K[Investigate startup configuration]
    I --> L[Inspect imported modules and package metadata]
    K --> L

    L --> M[Identify suspected component]
    M --> N[Perform reversible exclusion]
    N --> O{Problem eliminated?}
    O -->|Yes| P[Evaluate remediation]
    O -->|No| Q[Revise hypothesis]
    Q --> L
```

## 6. Inspect Python Startup Configuration

### 6.1 Examine environment variables

```powershell
Get-ChildItem Env:PYTHON*
```

Pay particular attention to:

```text
PYTHONSTARTUP
PYTHONPATH
PYTHONHOME
PYTHONNOUSERSITE
```

Inspect referenced startup files without executing them when their origin is unknown.

### 6.2 Locate site-package directories

```powershell
python -S -c "import site; print(site.getusersitepackages())"
```

System-wide package locations:

```powershell
python -S -c "import site; print('\n'.join(site.getsitepackages()))"
```

### 6.3 Inspect startup configuration files

```powershell
$paths = @(
    (& python -S -c "import site; print(site.getusersitepackages())")
)

$paths += & python -S -c `
    "import site; print('\n'.join(site.getsitepackages()))"

foreach ($path in $paths) {

    Write-Host "`nInspecting: $path"

    Get-ChildItem `
        -LiteralPath $path `
        -Force `
        -File `
        -ErrorAction SilentlyContinue |

        Where-Object {
            $_.Extension -eq ".pth" -or
            $_.Name -in @(
                "sitecustomize.py",
                "usercustomize.py"
            )
        } |

        ForEach-Object {
            Write-Host "`nFILE: $($_.FullName)"
            Get-Content -LiteralPath $_.FullName
        }
}
```

This inspection is read-only.

It is not an exhaustive search of every possible import path, but it covers the primary site-package locations.

Do not remove unfamiliar startup files simply because they contain executable Python code. First establish their origin, purpose, and relationship to the observed behavior.

## 7. Compare Interactive and Noninteractive Imports

### 7.1 Noninteractive module snapshot

```powershell
python -c "import sys; print('\n'.join(sorted(sys.modules)))" |
    Set-Content modules-noninteractive.txt
```

### 7.2 Interactive module snapshot

Launch normal Python:

```powershell
python
```

Inside the interactive session:

```python
import sys

from pathlib import Path

Path("modules-interactive.txt").write_text(
    "\n".join(sorted(sys.modules)),
    encoding="utf-8"
)
```

Close the interpreter.

Compare the snapshots:

```powershell
Compare-Object `
    -ReferenceObject (
        Get-Content modules-noninteractive.txt
    ) `
    -DifferenceObject (
        Get-Content modules-interactive.txt
    )
```

Some differences are expected because the interactive collection procedure imports `pathlib` and its dependencies.

For a more controlled comparison, use the same collection code in both execution modes.

### 7.3 Inspect console-related imports

Inside interactive Python:

```python
import sys

for name in sorted(sys.modules):
    if any(
        term in name.lower()
        for term in (
            "readline",
            "console",
            "terminal"
        )
    ):
        print(name)
```

Locate the readline module:

```python
module = sys.modules.get("readline")

if module:
    print(module.__file__)
else:
    print("readline has not been imported")
```

## 8. Inspect Package Dependencies

List relevant distributions:

```powershell
python -m pip show `
    pyreadline3 `
    humanfriendly `
    coloredlogs `
    onnxruntime
```

Inspect files owned by a package:

```powershell
python -m pip show -f pyreadline3
```

Check declared dependency consistency:

```powershell
python -m pip check
```

Export detailed package metadata, if supported by the installed pip version:

```powershell
python -m pip inspect |
    Set-Content pip-environment.json
```

Package ownership and dependency information should be collected before making modifications.

The `Requires` and `Required-by` fields are particularly useful when deciding whether removing a package could affect other applications.

## 9. Perform a Reversible Component Exclusion Test

This procedure is specific to the readline-related defect investigated in the accompanying case study.

Only use it after confirming that the affected interpreter is importing the corresponding `readline.py` file.

Close applications using the affected Python environment before modifying a package-managed module.

Determine the user package directory:

```powershell
$site = & python -S -c `
    "import site; print(site.getusersitepackages())"
```

Check the file:

```powershell
$module = Join-Path $site "readline.py"

Get-Item -LiteralPath $module
```

Optionally record its hash:

```powershell
Get-FileHash `
    -LiteralPath $module `
    -Algorithm SHA256
```

Temporarily disable it:

```powershell
Rename-Item `
    -LiteralPath $module `
    -NewName "readline.py.disabled"
```

Launch normal Python:

```powershell
python
```

Repeat the CPU monitoring procedure.

After testing, exit Python and restore the file:

```powershell
Rename-Item `
    -LiteralPath (
        Join-Path $site "readline.py.disabled"
    ) `
    -NewName "readline.py"
```

For stronger causal confirmation, repeat the original baseline measurement after restoration.

A result in which the problem disappears during exclusion and returns after restoration provides stronger evidence than a single exclusion test.

### Expected outcome for this case

| Condition | Observed or expected behavior |
|---|---|
| Original environment | Approximately 49% core-equivalent utilization |
| readline module excluded | Abnormal consumption eliminated |
| Original filename restored | Recurrence expected, but must be measured |

The original investigation confirmed successful exclusion but did not document a subsequent restore-and-rechallenge measurement.

## 10. Advanced Investigation Using Process Explorer

If startup isolation and component exclusion fail to identify a cause, proceed to thread-level analysis.

Download the official Microsoft Sysinternals tool:

https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer

Procedure:

1. Locate the affected `python.exe` process.
2. Open its process properties.
3. Select the Threads tab.
4. Sort threads by CPU consumption.
5. Identify the thread responsible for sustained activity.
6. Inspect its call stack.
7. Record the associated modules and functions.
8. Configure debugging symbols if more detailed stack information is needed.

### Analysis considerations

| Observed module | Possible area of investigation |
|---|---|
| `python310.dll` | Interpreter or Python runtime execution |
| `ucrtbase.dll` | C runtime operations |
| `KernelBase.dll` | Windows API interaction |
| `ntdll.dll` | Lower-level Windows operations |
| Third-party DLL | External native code or instrumentation |

A module name alone does not establish a root cause.

The complete call stack, thread state, and repeated samples are needed to determine whether a thread is actively polling, performing computations, waiting inefficiently, or executing another workload.

This advanced profiling stage was not required to isolate the responsible package in the original investigation.

## 11. Recommended Remediation and Migration

### Short-term operation

The verified temporary workaround is:

```powershell
python -s
```

Avoid applying this globally if other Python applications depend on user-installed packages.

### Preserve the legacy environment

```powershell
C:\Python3\python.exe -m pip freeze |
    Set-Content python310-packages.txt
```

Verify the exported inventory before making changes.

### Install a supported Python release

Obtain Python from the official distribution channel:

https://www.python.org/downloads/windows/

Choose a supported version based on compatibility with required applications.

Install it alongside the legacy interpreter rather than immediately removing the existing installation.

Establish a fresh idle CPU baseline before installing third-party packages.

### Create isolated environments

Example using Python 3.14:

```powershell
py -3.14 -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Confirm interpreter location:

```powershell
python -c "import sys; print(sys.executable)"
```

Install only the dependencies required by the application or project:

```powershell
python -m pip install -r requirements.txt
```

Check dependency consistency:

```powershell
python -m pip check
```

Deactivate when finished:

```powershell
deactivate
```

Application compatibility with Python 3.14 must be verified individually.

Do not copy the existing `site-packages` directory into the new installation.

### Migration acceptance criteria

The migration should be considered successful when:

- The new interpreter reports negligible CPU utilization while idle.
- Required applications execute correctly.
- Declared dependencies are satisfied.
- Each major application uses an appropriately isolated environment.
- Legacy tools no longer depend on the old interpreter.
- Removal of the legacy environment does not disrupt required functionality.

## 12. Minimal Reproduction in an Isolated Environment

The following procedure may be used by developers who want to investigate the defect independently without contaminating an existing Python installation.

It is a proposed reproduction procedure, not an independently completed reproduction from the original case.

Using an available Python 3.10 interpreter:

```powershell
py -3.10 -m venv pyreadline-reproduction

.\pyreadline-reproduction\Scripts\Activate.ps1
```

First establish a baseline:

```powershell
python
```

Measure the idle interpreter.

Exit Python and install the affected package version:

```powershell
python -m pip install pyreadline3==3.5.6
```

Launch Python again:

```powershell
python
```

Check whether the module is loaded:

```python
import sys

print(sys.modules.get("readline"))
```

Repeat CPU monitoring.

Compare the clean baseline with the package-installed condition.

Because packages installed into a virtual environment are not equivalent to user site-packages, `python -s` may not disable the package in this reproduction environment. A `-S` test or a targeted package exclusion test may be more appropriate.

Expected result, if the defect reproduces:

```mermaid
flowchart LR
    A[Clean virtual environment] --> B[Measure idle CPU]
    B --> C[Install pyreadline3 3.5.6]
    C --> D[Measure idle CPU again]
    D --> E{Abnormal utilization?}
    E -->|Yes| F[Defect reproduced]
    E -->|No| G[Investigate environment-specific factors]
```

Different Windows console implementations, package configurations, and Python releases may produce different results.

## 13. Evidence Collection Template

For reproducible technical investigations, record measurements consistently.

```text
Investigation ID:
Investigator:
Date:
Operating system:
Windows build:
Processor:
Logical processor count:
Shell:
Python version:
Python executable:
Affected PID:
Installed package versions:

Initial symptom:

Expected behavior:

Observed behavior:

Baseline measurements:

Hypothesis:

Experimental variable:

Experiment command:

Results:

Interpretation:

Limitations:

Rollback procedure:

Next experiment:

Final conclusion:
```

Recommended evidence directory:

```text
investigation/
├── README.md
├── environment/
│   ├── system-information.txt
│   ├── python-version.txt
│   ├── python-packages.txt
│   └── pip-environment.json
├── measurements/
│   ├── baseline.csv
│   ├── no-user-site.csv
│   ├── no-site.csv
│   ├── ignore-environment.csv
│   ├── isolated.csv
│   └── exclusion-test.csv
├── evidence/
│   ├── process-list.txt
│   ├── process-command-lines.txt
│   ├── startup-files.txt
│   ├── modules-interactive.txt
│   └── modules-noninteractive.txt
└── scripts/
    └── Measure-ProcessCPU.ps1
```

This is a suggested evidence structure for future investigations, not a claim that every listed file was collected during the original case.

## 14. Troubleshooting Checklist

- [ ] Establish the expected application behavior.
- [ ] Confirm abnormal CPU consumption.
- [ ] Identify the exact process.
- [ ] Capture numeric CPU values at independent sampling times.
- [ ] Inspect competing processes and command lines.
- [ ] Establish a clean interpreter baseline.
- [ ] Test individual initialization flags.
- [ ] Inspect startup configuration.
- [ ] Compare interactive and noninteractive execution.
- [ ] Enumerate automatically imported modules.
- [ ] Establish package ownership and dependencies.
- [ ] Review relevant upstream reports.
- [ ] Perform a reversible component-specific test.
- [ ] Verify the result.
- [ ] Restore temporary modifications.
- [ ] Select an appropriate remediation.
- [ ] Verify dependent applications.
- [ ] Document unresolved questions and limitations.

## 15. Final Principle

Avoid treating a performance symptom as evidence of a particular cause before completing process attribution and controlled testing.

Effective troubleshooting consists of progressively reducing uncertainty:

```mermaid
flowchart LR
    A[Observation] --> B[Measurement]
    B --> C[Attribution]
    C --> D[Isolation]
    D --> E[Confirmation]
    E --> F[Remediation]
    F --> G[Verification]
```

Each stage should be supported by evidence, and each conclusion should remain within the limits of that evidence.