# Investigating Abnormal CPU Utilization in an Idle Python Interpreter on Windows

## A Root Cause Analysis of pyreadline3 and Interactive Console Input Handling

**Date:** December 5, 2026  
**Classification:** Technical case study  
**Investigation type:** Software performance and root cause analysis  
**Status:** Responsible component identified and temporary resolution verified

---

## 1. Introduction

Software performance problems are not always associated with computationally intensive workloads. In some cases, an application that appears to be completely idle may consume significant processing resources because of inefficient polling, background threads, automatic initialization, or third-party dependencies.

This investigation began with an observation made during ordinary computer usage: leaving an interactive Python interpreter running inside a PowerShell terminal appeared to increase the CPU temperature. Closing the interpreter resulted in a noticeable temperature reduction.

No computational workloads, scripts, or intentional background tasks were being executed inside the interactive session.

This raised several questions:

- Why was an apparently idle interpreter consuming processing resources?
- Was Python itself responsible?
- Could another Python-based application be contributing to the problem?
- Was the problem related to PowerShell or Windows console handling?
- Could an installed dependency be executing automatically?
- Could the behavior indicate unwanted code execution?

The investigation followed an evidence-driven methodology, gradually reducing the number of possible causes until a specific third-party module was experimentally isolated.

## 2. Environment and Initial Conditions

### 2.1 System environment

| Component | Configuration |
|---|---|
| Operating system | Microsoft Windows |
| Architecture | AMD64 / x86-64 |
| Shell | PowerShell 7.6.10 |
| Python implementation | CPython |
| Python version | 3.10.2 |
| Python release date | January 17, 2022 |
| Python executable | `C:\Python3\python.exe` |
| User packages | `%APPDATA%\Python\Python310\site-packages` |
| Affected application mode | Interactive Python interpreter |

The precise processor model, Windows build, thermal readings, and power consumption were not recorded as part of the investigation.

### 2.2 Reproduction of the initial condition

The affected application was launched using a standard PowerShell command:

```powershell
python
```

The interpreter displayed its standard interactive prompt:

```text
Python 3.10.2 (tags/v3.10.2:a58ebcc, Jan 17 2022, 14:12:15)
[MSC v.1929 64 bit (AMD64)] on win32

Type "help", "copyright", "credits" or "license" for more information.

>>>
```

The interpreter was then left waiting for input.

No loops, calculations, or user-defined background tasks were running.

### 2.3 Expected behavior

An idle interactive interpreter should normally consume negligible processing resources.

When waiting for keyboard input, an efficient implementation delegates the waiting operation to the operating system. The associated thread remains blocked until an input event becomes available.

Under these conditions, there should be no sustained computational workload attributable to the interpreter.

## 3. Technical Background

### 3.1 Process CPU time versus CPU utilization

Windows tracks the processing time consumed by individual processes.

PowerShell exposes this information through the `CPU` property of objects returned by `Get-Process`.

The property represents cumulative CPU time in seconds, including user-mode and kernel-mode execution time. It is not an instantaneous utilization percentage.

For example:

```powershell
Get-Process python
```

A reported CPU value of `4.42` means that the process has accumulated approximately 4.42 seconds of processor execution time since it started.

It does not mean that the process is currently consuming 4.42% CPU.

To calculate utilization, two measurements must be collected at different times.

The calculation is:

```text
CPU time delta = CPU time at T2 - CPU time at T1

Core-equivalent utilization (%) =
    (CPU time delta / elapsed wall-clock time) × 100
```

For a five-second interval:

```text
CPU time consumed = 2.296875 seconds

Utilization = (2.296875 / 5) × 100

Utilization = 45.9375%
```

This represents approximately 46% of one logical processor's available execution time.

On a system with eight logical processors, the equivalent total CPU utilization would be approximately:

```text
45.9375 / 8 = 5.742%
```

The eight-processor example is illustrative; the actual logical processor count was not established during the investigation.

A multithreaded process can exceed 100% core-equivalent utilization because its threads may execute on multiple logical processors.

### 3.2 CPU utilization and thermal behavior

Processor activity is associated with electrical power consumption and heat generation.

```mermaid
flowchart LR
    A[Unexpected software workload] --> B[Increased processor activity]
    B --> C[Reduced idle-state residency]
    B --> D[Possible higher clock frequency]
    C --> E[Increased power consumption]
    D --> E
    E --> F[Additional heat generation]
    F --> G[Higher CPU temperature]
    G --> H[Possible increased fan speed]
```

Modern processors dynamically manage voltage, operating frequency, and idle power states.

A continuously active thread may prevent the processor from spending as much time in low-power states, even when the total CPU utilization displayed by Task Manager appears relatively low.

Consequently, a seemingly minor background workload can have a disproportionate effect on:

- Processor temperature.
- Cooling fan activity.
- Laptop battery consumption.
- Overall system energy efficiency.

The investigation established a plausible explanation for the observed temperature change, but it did not quantify the thermal or electrical impact.

### 3.3 Blocking input versus polling

An interactive terminal needs to wait for keyboard events.

There are multiple ways to implement this behavior.

#### Blocking input

With blocking input, a thread requests input from the operating system and waits until data becomes available.

```mermaid
sequenceDiagram
    participant P as Python Interpreter
    participant O as Operating System
    participant U as User

    P->>O: Request keyboard input
    Note over P,O: Thread blocks while waiting
    U->>O: Keyboard event
    O-->>P: Input available
    P->>P: Process input
    P->>O: Request next input
```

During the waiting period, the thread does not continuously execute instructions.

#### Polling-based input

A polling implementation repeatedly checks whether input is available.

```mermaid
sequenceDiagram
    participant P as Input Handler
    participant O as Operating System

    loop Until input becomes available
        P->>O: Check keyboard state
        O-->>P: No input available
        P->>P: Continue loop
    end

    P->>O: Check keyboard state
    O-->>P: Input available
    P->>P: Process input
```

Polling is not inherently defective. Some applications legitimately require polling to support timeouts, responsiveness, or asynchronous processing.

However, polling too frequently, or polling without adequate blocking or sleep intervals, can generate unnecessary processing activity.

This distinction became important during the root cause analysis.

## 4. Investigation Methodology

The investigation used progressive hypothesis elimination.

Rather than immediately reinstalling Python, terminating unrelated processes, or removing installed packages, the objective was to isolate the responsible component while preserving the existing environment.

```mermaid
flowchart TD
    A[Observe abnormal behavior] --> B[Form initial hypotheses]
    B --> C[Collect baseline measurements]
    C --> D[Validate measurement method]
    D --> E[Identify responsible process]
    E --> F[Change one diagnostic variable]
    F --> G[Measure resulting behavior]
    G --> H{Hypothesis supported?}
    H -->|No| I[Revise hypothesis]
    I --> F
    H -->|Yes| J[Narrow investigation scope]
    J --> K{Specific component isolated?}
    K -->|No| F
    K -->|Yes| L[Perform reversible exclusion test]
    L --> M[Confirm responsible component]
    M --> N[Evaluate remediation]
```

### 4.1 Initial hypotheses

| ID | Hypothesis |
|---|---|
| H1 | The interactive interpreter was executing an unnoticed workload. |
| H2 | Another Python process was responsible for the CPU activity. |
| H3 | PowerShell or Windows console behavior was causing the problem. |
| H4 | Python's startup configuration was executing unexpected code. |
| H5 | A third-party package was automatically loaded by the interpreter. |
| H6 | The Python installation or runtime was defective. |
| H7 | Unwanted or malicious code was executing. |

These hypotheses were not equally probable, but each represented a possible explanation requiring evidence before acceptance or rejection.

## 5. Phase I — Initial CPU Measurements

### 5.1 Enumerating Python processes

The first diagnostic command enumerated Python processes:

```powershell
Get-Process python* |
    Select-Object Id, ProcessName, CPU, WorkingSet64
```

The recorded result was:

```text
   Id ProcessName  CPU WorkingSet64
   -- -----------  --- ------------
15028 python      4.42     22306816
25368 python      1.02     76709888
34456 python      0.47     49926144
```

Three Python processes were running.

| PID | Cumulative CPU time | Working set |
|---|---:|---:|
| 15028 | 4.42 seconds | 21.27 MiB |
| 25368 | 1.02 seconds | 73.15 MiB |
| 34456 | 0.47 seconds | 47.61 MiB |

At this stage, the presence of multiple processes prevented reliable attribution of the CPU consumption to the interactive interpreter.

The process with the largest cumulative CPU time was not necessarily the process currently consuming the most resources.

### 5.2 Aggregate CPU measurement

An initial five-second measurement was performed:

```powershell
$p = Get-Process python -ErrorAction SilentlyContinue

if ($p) {
    $before = ($p | Measure-Object CPU -Sum).Sum

    Start-Sleep -Seconds 5

    $after = (
        Get-Process python -ErrorAction SilentlyContinue |
        Measure-Object CPU -Sum
    ).Sum

    "CPU seconds consumed in 5 seconds: $($after - $before)"
}
```

The test was repeated twice.

| Test | Reported CPU seconds | Nominal core-equivalent utilization |
|---|---:|---:|
| Run 1 | 2.296875 | 45.94% |
| Run 2 | 2.296875 | 45.94% |

These measurements suggested sustained activity.

However, this script had limitations: it aggregated multiple processes and reused process objects, while the process population was not independently shown to remain unchanged.

The aggregate readings were therefore treated as preliminary evidence rather than definitive measurements of the interactive interpreter.

## 6. Phase II — Process Identification

### 6.1 Identifying the interactive interpreter

Inside Python, the following commands were executed:

```python
import os
import sys

print("PID:", os.getpid())
print("Executable:", sys.executable)
print("Version:", sys.version)
```

Recorded output:

```text
PID: 15028

Executable: C:\Python3\python.exe

Version: 3.10.2
(tags/v3.10.2:a58ebcc, Jan 17 2022, 14:12:15)
[MSC v.1929 64 bit (AMD64)]
```

The interactive interpreter was positively identified as PID `15028`.

### 6.2 Examining process command lines

The Windows Management Instrumentation interface was accessed through CIM:

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'python.exe'" |
    Select-Object ProcessId,
                  ParentProcessId,
                  ExecutablePath,
                  CommandLine |
    Format-List
```

Two processes remained visible:

```text
ProcessId       : 15028
ParentProcessId : 13696
ExecutablePath  : C:\Python3\python.exe
CommandLine     : "C:\Python3\python.exe"

ProcessId       : 25368
ParentProcessId : 17580
ExecutablePath  : C:\Python3\python.exe
CommandLine     : "C:\Python3\python.exe"
                  "<USER_PROFILE>\AppData\Roaming\Python\
                   Python310\Scripts\headroom.exe" mcp serve
```

The third process, PID `34456`, was no longer visible.

### 6.3 Interpretation

```mermaid
flowchart TD
    A[Python processes] --> B[PID 15028]
    A --> C[PID 25368]
    A --> D[PID 34456]

    B --> E[Interactive interpreter]
    C --> F[Headroom MCP server]
    D --> G[Exited before identification]

    E --> H[Primary investigation target]
    F --> I[Possible competing workload]
    G --> J[Identity not established]
```

The Headroom MCP process was initially considered a possible source of background CPU consumption.

Later measurements demonstrated that the interactive interpreter independently exhibited the abnormal activity. Headroom was therefore not required to explain the measured CPU consumption.

The investigation did not establish which application originally installed the problematic dependency.

## 7. Phase III — Correcting the Measurement Method

### 7.1 An unsuccessful measurement

A process-specific script initially retained the PowerShell process objects themselves:

```powershell
$before = Get-Process python

Start-Sleep -Seconds 5

$after = Get-Process python

foreach ($p in $after) {
    $old = $before | Where-Object Id -eq $p.Id

    if ($old) {
        $delta = $p.CPU - $old.CPU
        $delta
    }
}
```

This approach reported:

```text
  PID CPUSeconds CoreUsage TotalUsage RAM_MB
  --- ---------- --------- ---------- ------
15028       0.00      0.00       0.00  21.39
```

The result appeared to contradict the earlier measurements.

The measurement design itself was then examined.

Storing a process object is not equivalent to capturing an immutable snapshot of all its properties. Depending on when its properties are evaluated and how the underlying process information is refreshed or cached, subsequently accessed values may not represent the intended sampling time.

The zero readings were therefore considered unreliable until confirmed using scalar CPU values.

The exact caching or refresh behavior responsible for this discrepancy was not independently investigated.

### 7.2 Corrected measurement

The revised method captured numerical CPU values immediately:

```powershell
$targetPid = 15028

while ($true) {
    $before = (Get-Process -Id $targetPid).CPU

    Start-Sleep -Seconds 5

    $after = (Get-Process -Id $targetPid).CPU

    $delta = $after - $before

    Write-Host (
        "{0} | CPU seconds: {1:N4} | Core usage: {2:N2}%" -f
        (Get-Date -Format "HH:mm:ss"),
        $delta,
        ($delta / 5 * 100)
    )
}
```

This eliminated ambiguity associated with retaining process objects.

The script used a nominal five-second interval. Minor timing overhead was not explicitly measured, so its utilization percentages should be interpreted as approximate.

A more rigorous version using actual elapsed time is provided in the reproduction guide.

### 7.3 Recorded measurements

| Time | CPU seconds | Core-equivalent utilization |
|---|---:|---:|
| 17:31:50 | 2.5938 | 51.88% |
| 17:31:55 | 2.4844 | 49.69% |
| 17:32:00 | 2.4375 | 48.75% |
| 17:32:05 | 2.0938 | 41.88% |
| 17:32:10 | 2.4375 | 48.75% |
| 17:32:15 | 2.5938 | 51.88% |
| 17:32:20 | 2.5625 | 51.25% |
| 17:32:25 | 2.0781 | 41.56% |
| 17:32:30 | 2.0312 | 40.62% |
| 17:32:35 | 2.5469 | 50.94% |
| 17:32:40 | 2.7188 | 54.37% |
| 17:32:45 | 2.9062 | 58.13% |
| 17:32:50 | 2.7344 | 54.69% |
| 17:32:55 | 2.5156 | 50.31% |
| 17:33:00 | 2.4375 | 48.75% |
| 17:33:05 | 2.1250 | 42.50% |
| 17:33:10 | 2.3594 | 47.19% |
| 17:33:15 | 2.0469 | 40.94% |

### 7.4 Measurement summary

| Metric | Value |
|---|---:|
| Number of samples | 18 |
| Nominal observation duration | 90 seconds |
| Mean utilization | Approximately 49% |
| Minimum utilization | 40.62% |
| Maximum utilization | 58.13% |

```mermaid
xychart-beta
    title "Idle Python CPU Utilization — 18 Samples"
    x-axis [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    y-axis "Logical Core Equivalent (%)" 0 --> 100
    line [51.88, 49.69, 48.75, 41.88, 48.75, 51.88, 51.25, 41.56, 40.62, 50.94, 54.37, 58.13, 54.69, 50.31, 48.75, 42.50, 47.19, 40.94]
```

### 7.5 Conclusion

The corrected measurements established that the interactive interpreter consistently consumed approximately half of one logical processor while waiting for input.

The behavior was not an isolated startup spike.

This was the first definitive confirmation of the abnormal workload.

## 8. Phase IV — Interpreter Isolation

The next investigation phase focused on determining whether the problem originated from the Python runtime or its initialization environment.

### 8.1 Python initialization

Python performs several initialization operations before presenting the interactive prompt.

These can include:

- Constructing the module search path.
- Importing the `site` module.
- Processing site-package directories.
- Evaluating executable statements in `.pth` files.
- Loading customization modules.
- Configuring interactive input functionality.
- Loading optional interactive startup configuration.

These mechanisms allow installed software to influence interpreter behavior without explicit imports entered by the user.

Relevant behavior is documented in Python's official `site` and command-line documentation [1, 2].

### 8.2 Experiment A — Fully isolated interpreter

The interpreter was launched with:

```powershell
C:\Python3\python.exe -I -S
```

The `-I` option enables isolated mode, while `-S` suppresses normal automatic `site` initialization.

Recorded measurements:

```text
17:36:29 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:34 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:39 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:44 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:49 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:54 | CPU seconds: 0.0000 | Core usage: 0.00%
17:36:59 | CPU seconds: 0.0000 | Core usage: 0.00%
```

All seven measurements reported zero CPU time accumulation.

```mermaid
xychart-beta
    title "Normal vs. Isolated Python"
    x-axis ["Normal Python", "Isolated Python"]
    y-axis "Mean Core Utilization (%)" 0 --> 60
    bar [49, 0]
```

### 8.3 Interpretation

The same executable, running on the same machine inside the same shell, was capable of waiting for input without measurable CPU consumption.

This substantially weakened the hypotheses involving an inherently defective Python executable or PowerShell itself.

It shifted the investigation toward interpreter initialization and installed packages.

It did not establish that every possible interaction between Python and the console environment was fault-free.

### 8.4 Proposed but unnecessary experiments

Two additional experiments were considered:

1. Launch Python inside Command Prompt instead of PowerShell.
2. Launch noninteractive Python and place it into a prolonged sleep.

These experiments were not performed because the isolated interpreter had already demonstrated normal idle behavior without changing the shell.

Avoiding unnecessary experiments reduced investigation time and preserved focus.

## 9. Phase V — Differential Startup Testing

A combined isolation test disables several mechanisms simultaneously.

To narrow the investigation further, individual startup flags were tested.

### 9.1 Diagnostic flags

| Flag | Relevant effect |
|---|---|
| `-s` | Prevents automatic addition of the user site-packages directory. |
| `-S` | Suppresses automatic `site` initialization. |
| `-E` | Ignores Python-specific environment configuration variables. |
| `-I` | Enables isolated mode, incorporating `-E` and `-s` and further restricting import paths. |

### 9.2 Experiment D1 — Disable user site-packages

```powershell
python -s
```

Recorded results:

```text
18:02:35 | CPU seconds: 0.0000 | Core usage: 0.00%
18:02:40 | CPU seconds: 0.0000 | Core usage: 0.00%
18:02:45 | CPU seconds: 0.0000 | Core usage: 0.00%
```

Disabling the user package directory eliminated the problem.

This was a critical finding because it achieved the same result as full isolation while changing fewer aspects of interpreter startup.

### 9.3 Experiment D2 — Disable automatic site initialization

```powershell
python -S
```

Recorded results:

```text
18:05:29 | CPU seconds: 0.0000 | Core usage: 0.00%
18:05:34 | CPU seconds: 0.0000 | Core usage: 0.00%
18:05:39 | CPU seconds: 0.0000 | Core usage: 0.00%
```

This result was consistent with the problem depending on normal site initialization.

### 9.4 Experiment D3 — Ignore Python environment variables

```powershell
python -E
```

Recorded results:

```text
18:07:20 | CPU seconds: 2.3594 | Core usage: 47.19%
18:07:25 | CPU seconds: 2.5938 | Core usage: 51.88%
18:07:30 | CPU seconds: 2.0469 | Core usage: 40.94%
```

Mean utilization was approximately 46.67%.

Ignoring Python-specific environment variables did not resolve the problem.

This weakened the hypothesis that a Python-specific environment variable was necessary to trigger the behavior.

It did not rule out every environmental influence or third-party environment variable.

### 9.5 Experiment D4 — Isolated mode

```powershell
python -I
```

Recorded results:

```text
18:09:29 | CPU seconds: 0.0000 | Core usage: 0.00%
18:09:34 | CPU seconds: 0.0000 | Core usage: 0.00%
18:09:39 | CPU seconds: 0.0000 | Core usage: 0.00%
```

### 9.6 Combined results

| Launch configuration | Mean core utilization | Outcome |
|---|---:|---|
| `python` | Approximately 49% | Abnormal |
| `python -s` | 0.00% | Normal |
| `python -S` | 0.00% | Normal |
| `python -E` | 46.67% | Abnormal |
| `python -I` | 0.00% | Normal |
| `python -I -S` | 0.00% | Normal |

```mermaid
xychart-beta
    title "Differential Python Startup Experiments"
    x-axis ["Normal", "-s", "-S", "-E", "-I", "-I -S"]
    y-axis "Mean Core Utilization (%)" 0 --> 60
    bar [49, 0, 0, 46.67, 0, 0]
```

### 9.7 Diagnostic inference

The strongest evidence was the successful `-s` experiment.

```mermaid
flowchart TD
    A[Normal Python: high CPU] --> B{Disable environment variables}
    B -->|-E| C[High CPU remains]
    A --> D{Disable user site-packages}
    D -->|-s| E[CPU returns to zero]
    A --> F{Disable site initialization}
    F -->|-S| G[CPU returns to zero]

    C --> H[Python environment variables insufficient]
    E --> I[User package availability implicated]
    G --> I

    I --> J[Inspect user site-packages]
```

The investigation was now focused on a specific package directory rather than the entire operating system or interpreter installation.

## 10. Phase VI — Startup Hook Inspection

### 10.1 Locating the user package directory

Instead of assuming the package location, Python was asked to report its configured user site-packages directory:

```powershell
$site = & C:\Python3\python.exe -S -c `
    "import site; print(site.getusersitepackages())"

Write-Host "User site-packages: $site"
```

Result:

```text
<USER_PROFILE>\AppData\Roaming\Python\Python310\site-packages
```

The `-S` flag allowed the path to be obtained without normal automatic site initialization.

### 10.2 Enumerating startup files

```powershell
Get-ChildItem -LiteralPath $site -Force |
    Where-Object {
        $_.Extension -eq ".pth" -or
        $_.Name -in @(
            "sitecustomize.py",
            "usercustomize.py"
        )
    } |
    ForEach-Object {
        Write-Host "`nFILE: $($_.FullName)"
        Get-Content $_.FullName
    }
```

This identified one path configuration file:

```text
coloredlogs.pth
```

Its contents were:

```python
import os; exec('try: __import__("coloredlogs").auto_install() if os.environ.get("COLOREDLOGS_AUTO_INSTALL") else None\nexcept ImportError: pass')
```

### 10.3 Understanding `.pth` files

Path configuration files are normally used to extend Python's import search path. They can also contain executable import statements.

This makes them relevant to both performance troubleshooting and security investigations.

The discovered file conditionally initialized the `coloredlogs` package when the `COLOREDLOGS_AUTO_INSTALL` environment variable had a nonempty value.

The existence of executable startup code did not establish that it was malicious or responsible for the CPU consumption.

### 10.4 Initial interpretation

`coloredlogs.pth` became a potential suspect because it was the only directly discovered startup file in the inspected directory.

However, the inspection did not cover every possible location on `sys.path`, nor did it establish the value of its controlling environment variable.

Further evidence was required.

## 11. Phase VII — Differential Module Analysis

### 11.1 Comparing imported modules

The next test compared the modules loaded during normal Python execution with those loaded when user site-packages were disabled.

```powershell
$normal = python -c `
    "import sys; print('\n'.join(sorted(sys.modules)))"

$clean = python -s -c `
    "import sys; print('\n'.join(sorted(sys.modules)))"

Compare-Object `
    -ReferenceObject $clean `
    -DifferenceObject $normal |
    Where-Object SideIndicator -eq "=>" |
    Select-Object -ExpandProperty InputObject
```

### 11.2 Result

The command returned no additional module names.

Initially, this appeared inconsistent with the earlier finding that disabling user packages eliminated the abnormal CPU consumption.

### 11.3 Identifying a methodological limitation

Both commands used the `-c` option.

This executes a supplied command without entering the normal interactive console.

The original problem occurred while Python was operating interactively.

The differential test therefore compared the wrong execution mode for detecting interactive-only initialization.

```mermaid
flowchart TD
    A[Python startup] --> B{Execution mode}
    B -->|python -c| C[Execute command]
    C --> D[Exit interpreter]

    B -->|python| E[Interactive initialization]
    E --> F[Initialize available console input support]
    F --> G[Display interactive prompt]
    G --> H[Wait for keyboard input]
```

This explained why a normal versus isolated noninteractive module comparison might return no differences while interactive behavior remained substantially different.

The unsuccessful experiment was nevertheless useful because it redirected the investigation toward components loaded only when entering interactive mode.

## 12. Phase VIII — Identifying the Interactive Input Library

### 12.1 Hypothesis refinement

Python 3.10's normal interactive initialization can configure readline-based editing when compatible functionality is available.

On Windows, third-party packages can provide an importable module named `readline`.

The working hypothesis was that an installed readline implementation was being initialized automatically when the interpreter entered interactive mode.

### 12.2 Inspecting installed packages

```powershell
python -m pip show pyreadline pyreadline3 readline coloredlogs
```

Relevant output:

```text
WARNING: Package(s) not found: pyreadline, readline

Name: pyreadline3
Version: 3.5.6
Summary: A python implementation of GNU readline.
Home-page: https://github.com/pyreadline3/pyreadline3
License: BSD
Location: <USER_PROFILE>\AppData\Roaming\Python\
          Python310\site-packages
Requires:
Required-by: humanfriendly

---

Name: coloredlogs
Version: 15.0.1
Summary: Colored terminal output for Python's logging module
Home-page: https://coloredlogs.readthedocs.io
License: MIT
Location: <USER_PROFILE>\AppData\Roaming\Python\
          Python310\site-packages
Requires: humanfriendly
Required-by: onnxruntime
```

The suspected package was present.

Its installation location matched the directory implicated by the `-s` experiment.

The absence of a distribution named `readline` did not contradict the presence of an importable `readline` module: distribution names and Python import names do not necessarily match.

### 12.3 Dependency analysis

The package metadata established the following dependency relationships:

```mermaid
flowchart TD
    A[onnxruntime] -->|Requires| B[coloredlogs 15.0.1]
    B -->|Requires| C[humanfriendly]
    C -->|Requires| D[pyreadline3 3.5.6]

    E[Python interactive interpreter] -->|Automatically imports| F[readline.py]
    F -->|Provided by| D

    D --> G[Interactive console functionality]
```

These relationships explained how an application dependency could introduce console functionality into the wider Python environment.

The dependency graph did not establish which application originally caused these packages to be installed.

In particular, although Headroom MCP was present on the system, its relationship to the dependency chain was not independently confirmed.

### 12.4 Inspecting modules loaded in interactive mode

Normal Python was launched again.

Inside the interactive interpreter:

```python
import sys

for name in sorted(sys.modules):
    if any(
        term in name.lower()
        for term in ("readline", "console", "coloredlogs")
    ):
        print(name)
```

The recorded result included:

```text
pyreadline3
pyreadline3.clipboard
pyreadline3.clipboard.api
pyreadline3.clipboard.get_clipboard_text_and_convert
pyreadline3.clipboard.win32_clipboard
pyreadline3.console
pyreadline3.console.ansi
pyreadline3.console.event
pyreadline3.error
pyreadline3.keysyms
pyreadline3.keysyms.api
pyreadline3.keysyms.constant_values
pyreadline3.keysyms.key_press
pyreadline3.keysyms.keysyms
pyreadline3.keysyms.make_key_press_from_key_description
pyreadline3.keysyms.win32_constants
pyreadline3.lineeditor
pyreadline3.lineeditor.history
pyreadline3.lineeditor.lineobj
pyreadline3.lineeditor.wordmatcher
pyreadline3.logger
pyreadline3.logger.control
pyreadline3.logger.log
pyreadline3.logger.logger
pyreadline3.logger.null_handler
pyreadline3.logger.socket_stream
pyreadline3.modes
pyreadline3.modes.basemode
pyreadline3.modes.emacs
pyreadline3.modes.notemacs
pyreadline3.modes.vi
pyreadline3.py3k_compat
pyreadline3.rlmain
pyreadline3.unicode_helper
readline
```

This confirmed that `pyreadline3` and numerous supporting modules were already imported inside the interactive interpreter.

The user had not explicitly imported them.

### 12.5 Identifying the module origin

```python
print(
    getattr(
        sys.modules.get("readline"),
        "__file__",
        None
    )
)
```

Recorded output:

```text
<USER_PROFILE>\AppData\Roaming\Python\
Python310\site-packages\readline.py
```

This provided direct evidence that the interactive interpreter was using a third-party readline module from the user site-packages directory.

### 12.6 Updated working hypothesis

```mermaid
flowchart TD
    A[Launch python.exe] --> B[Normal site initialization]
    B --> C[User site-packages becomes available]
    C --> D[Interactive initialization]
    D --> E[Import readline.py]
    E --> F[Load pyreadline3]
    F --> G[Console input handling]
    G --> H[Suspected excessive polling]
    H --> I[Sustained CPU activity]
```

The hypothesis now matched all major observations:

- The problem occurred in interactive mode.
- It disappeared with `-s`.
- It disappeared with `-S`.
- It persisted with `-E`.
- The package was installed in the implicated directory.
- The package was automatically imported during interactive execution.

However, presence and correlation were not yet sufficient to establish causality.

## 13. Phase IX — Unsuccessful Interactive Hook Override

An attempt was made to disable Python's interactive hook before entering the prompt:

```powershell
python -i -c "import sys; sys.__interactivehook__ = lambda: None"
```

Recorded results:

```text
18:30:22 | CPU seconds: 2.2500 | Core usage: 45.00%
18:30:27 | CPU seconds: 2.1719 | Core usage: 43.44%
18:30:32 | CPU seconds: 2.4375 | Core usage: 48.75%
```

Mean core-equivalent utilization remained approximately 45.73%.

The attempted workaround did not resolve the problem.

The interactive input handler might already have been imported or registered before the replacement of `sys.__interactivehook__`.

Replacing the hook does not necessarily undo side effects caused by earlier initialization.

The exact initialization sequence responsible for this unsuccessful test was not independently traced.

The result was recorded as a failed workaround rather than used to reject the package hypothesis.

## 14. Phase X — Reviewing Upstream Evidence

Public issue reports were examined to determine whether the observed behavior corresponded to a previously documented problem.

Two particularly relevant reports were identified:

- `pyreadline3` issue #47, concerning high CPU activity during input handling [3].
- Buku issue #896, concerning Windows interactive CPU consumption associated with pyreadline3 polling [4].

The latter documents a similar performance symptom involving the same readline implementation.

The published reports provide supporting context for the excessive-polling hypothesis.

However, an upstream report describing a similar defect does not independently establish the exact call stack or execution path on the affected machine.

Local experimental confirmation was still necessary.

## 15. Phase XI — Reversible Component Exclusion

### 15.1 Objective

The final experiment was designed to prevent the interpreter from importing the suspected readline entry point while preserving:

- The Python executable.
- The normal PowerShell environment.
- Other user site-packages.
- The installed package dependency metadata.
- The ability to reverse the modification.

Uninstalling `pyreadline3` was avoided because another installed package declared it as a dependency.

### 15.2 Experiment procedure

All relevant interactive Python sessions were closed.

The readline entry-point module was temporarily renamed:

```powershell
$site = "$env:APPDATA\Python\Python310\site-packages"

Rename-Item `
    -LiteralPath "$site\readline.py" `
    -NewName "readline.py.disabled"
```

Python was then launched normally:

```powershell
python
```

The CPU measurement was repeated.

### 15.3 Result

The experiment succeeded.

Temporarily excluding `readline.py` eliminated the abnormal CPU consumption.

The exact numerical sample output from this final test was not retained in the investigation record, so the result is documented as a qualitative confirmation rather than an additional numerical dataset.

### 15.4 Experimental interpretation

```mermaid
flowchart TD
    A[Original environment] --> B[Normal Python startup]
    B --> C[readline.py available]
    C --> D[pyreadline3 initialized]
    D --> E[Approximately 49 percent of one core]

    F[Modified environment] --> G[Normal Python startup]
    G --> H[readline.py temporarily excluded]
    H --> I[Problematic input initialization avoided]
    I --> J[Abnormal CPU activity eliminated]
```

This was the decisive experiment.

Unlike the `-s` and `-S` tests, it did not broadly disable the package environment.

The intervention targeted the specific module associated with the suspected package.

Removing its availability removed the observed problem.

### 15.5 Rollback

The modification could be reversed by restoring the original filename:

```powershell
Rename-Item `
    -LiteralPath "$site\readline.py.disabled" `
    -NewName "readline.py"
```

Restoration was recommended before package maintenance or interpreter migration.

Whether the restoration was subsequently performed was not documented.

## 16. Root Cause Analysis

### 16.1 Confirmed responsible component

| Property | Finding |
|---|---|
| Package | pyreadline3 |
| Installed version | 3.5.6 |
| Import entry point | readline.py |
| Location | User site-packages |
| Trigger | Normal interactive Python initialization |
| Observed impact | Approximately 49% of one logical processor |
| Confirmatory intervention | Temporary exclusion of readline.py |
| Intervention result | Abnormal CPU activity eliminated |

### 16.2 Probable internal mechanism

The most plausible explanation is inefficient console input polling within the pyreadline3 implementation.

Instead of remaining blocked while waiting for keyboard events, the input implementation appears to perform repeated processing operations.

This would account for:

- Sustained CPU consumption while no user input was present.
- The continued activity across multiple observation intervals.
- The absence of the problem when the package was unavailable.
- Similar publicly documented behavior involving the same implementation.

The precise internal loop, native API call, or execution path was not independently profiled on the local machine.

Therefore, the package-level root cause is experimentally established, while the function-level mechanism remains a strongly supported hypothesis.

### 16.3 Causal chain

```mermaid
flowchart TD
    A[Third-party package installed]
    A --> B[readline.py available in user site-packages]
    B --> C[Normal interactive Python startup]
    C --> D[Automatic readline initialization]
    D --> E[pyreadline3 input handler]
    E --> F[Probable inefficient polling]
    F --> G[Persistent CPU execution]
    G --> H[Reduced processor idle residency]
    H --> I[Increased electrical power consumption]
    I --> J[Observed increased CPU temperature]
```

### 16.4 Confidence assessment

| Finding | Confidence |
|---|---|
| Interactive Python exhibited abnormal CPU activity | Confirmed by direct measurement |
| PID 15028 was the affected interpreter | Confirmed |
| User site-packages availability was implicated | Confirmed |
| pyreadline3 was automatically imported | Confirmed |
| Excluding readline.py eliminated abnormal activity | Confirmed |
| pyreadline3's console implementation caused the observed behavior | Strong causal evidence |
| Excessive polling was the exact internal mechanism | Strongly supported, not locally profiled |
| Headroom originally installed the dependency | Not established |
| Behavior involved malicious code | No supporting evidence |
| Hardware malfunction caused the observed problem | Not supported by experiments |

## 17. Remediation Options

### 17.1 Verified temporary workaround

The simplest verified workaround was:

```powershell
python -s
```

This eliminated the abnormal CPU utilization while retaining access to system-wide packages.

Its disadvantage is that automatically discovered user site-packages are unavailable.

It is useful as a temporary diagnostic or operational workaround but may prevent legitimate user-installed tools from importing their dependencies.

### 17.2 Targeted module exclusion

Temporarily renaming `readline.py` was effective and reversible.

However, leaving package-managed files renamed is not recommended as a long-term solution because:

- Other applications may require readline functionality.
- Package updates may restore the original file.
- The modification creates a discrepancy between installed package metadata and actual files.
- Dependency checks may not detect the missing module.

The rename experiment was intended primarily as causal confirmation.

### 17.3 Startup customization

A possible targeted workaround was considered using a `PYTHONSTARTUP` script to modify `sys.__interactivehook__`.

Python supports interactive startup customization [1, 2].

However, the earlier command-line hook override failed, and the proposed startup-file variation was not experimentally validated.

It must therefore remain classified as an unverified workaround.

### 17.4 Package removal or downgrade

Removing or downgrading pyreadline3 may eliminate the problematic behavior, but neither option was tested.

Removal could violate the declared dependency relationship with humanfriendly.

A downgrade could introduce different compatibility or performance problems.

Neither approach should be applied without verifying dependent applications.

### 17.5 Interpreter modernization

The investigation also revealed that the system was using CPython 3.10.2, an early maintenance release from January 2022.

Python 3.10 reached the end of its support lifecycle in October 2026 [6].

A supported newer Python release should therefore be considered independently of the readline problem.

The recommended migration strategy is:

1. Preserve the existing environment temporarily.
2. Export the installed package inventory.
3. Install a supported Python version alongside the existing installation.
4. Establish a clean CPU utilization baseline.
5. Migrate required applications individually.
6. Use dedicated virtual environments.
7. Verify application compatibility and resource consumption.
8. Retire Python 3.10 after dependent tools have been migrated.

Installing a newer Python version is not itself a confirmed fix for the affected package. A clean installation may avoid the problem because the problematic dependency is absent or the interactive initialization implementation differs.

The issue could potentially recur if an equivalent problematic input handler is introduced into the new environment.

### 17.6 Recommended architecture

```mermaid
flowchart TD
    A[Supported Python installation] --> B[Clean interactive interpreter]
    A --> C[Development virtual environment]
    A --> D[Application virtual environment]
    A --> E[Security tooling virtual environment]

    C --> F[Project-specific dependencies]
    D --> G[Application-specific dependencies]
    E --> H[Security tool dependencies]

    I[Legacy Python 3.10] --> J[Temporary compatibility environment]
    J --> K[Retire after successful migration]
```

Dependency isolation reduces the likelihood that a package installed for one application will change the behavior of unrelated Python sessions.

## 18. Security and Digital Forensics Perspective

### 18.1 Unexpected execution is not necessarily malicious

The investigation initially raised the possibility of unwanted code execution.

Python's startup mechanisms can execute code automatically, making them relevant to digital forensics and security analysis.

Examples include:

- Executable statements inside `.pth` files.
- `sitecustomize.py`.
- `usercustomize.py`.
- Interactive startup scripts.
- Third-party modules automatically imported during initialization.
- Manipulation of Python import paths.

These mechanisms have legitimate purposes.

Their existence should not automatically be interpreted as malicious persistence.

In this case, the observed behavior was explained by a legitimate third-party input library and a reproducible performance problem.

No malware indicators were established.

### 18.2 Forensic techniques demonstrated

Although the incident was a performance problem rather than a confirmed security incident, the methodology resembled several digital forensic practices.

| Technique | Application in this investigation |
|---|---|
| Process enumeration | Identified all visible Python processes. |
| Process attribution | Associated a specific PID with the interactive interpreter. |
| Command-line inspection | Distinguished the interpreter from the MCP server. |
| Baseline measurement | Established normal and abnormal execution behavior. |
| Differential analysis | Compared multiple startup configurations. |
| Module enumeration | Identified automatically imported third-party code. |
| Dependency analysis | Established package relationships. |
| Controlled exclusion | Isolated the responsible module. |
| Reversible intervention | Preserved the ability to restore the environment. |
| Evidence correlation | Compared local observations with upstream issue reports. |

The same general methodology can be applied to other unexpected software behavior.

## 19. Limitations

The investigation was intentionally scoped to diagnosing and resolving the observed issue.

The following measurements or experiments were not completed:

- Exact processor temperature logging.
- Electrical power consumption measurements.
- Processor frequency monitoring.
- Hardware idle-state residency measurements.
- Per-thread CPU profiling.
- Native call-stack collection.
- Independent source-level tracing of the suspected polling loop.
- Reproduction on a second machine.
- Testing different versions of pyreadline3.
- Testing a newer Python installation.
- Verification of the proposed persistent startup workaround.
- A complete restore-and-rechallenge experiment following the successful module exclusion.

These limitations do not invalidate the package-level causal evidence.

They do limit conclusions about the exact internal implementation defect, hardware impact, and general reproducibility across systems.

The final exclusion test established a successful practical resolution, not a complete upstream software fix.

## 20. Lessons Learned

### 20.1 Begin with observable behavior

The investigation started with a physical symptom rather than a software error message.

Temperature, fan activity, and battery consumption can reveal inefficiencies that might otherwise remain unnoticed.

### 20.2 Validate the diagnostic instrument

The initial zero-utilization result was misleading because the measurement method did not reliably preserve independent CPU snapshots.

Diagnostic tools and scripts should themselves be treated as potential sources of error.

### 20.3 Attribute before remediating

Multiple Python processes were present.

Without process-specific measurement, terminating or modifying the wrong application would have been possible.

### 20.4 Test one variable at a time

Individual interpreter flags provided more actionable evidence than full isolation alone.

The successful `-s` experiment narrowed the problem to user-installed package availability.

### 20.5 Match the diagnostic execution mode

The noninteractive module comparison missed the relevant interactive-only imports.

Tests must reproduce the actual operating conditions under which the defect appears.

### 20.6 Installed does not mean inactive

A dependency may influence software behavior even when it is never explicitly imported by application code.

Interpreter startup mechanisms and automatic module discovery make this particularly relevant to Python.

### 20.7 Prefer reversible experiments

Temporarily excluding the readline entry point provided useful causal evidence without uninstalling packages or rebuilding the environment.

### 20.8 Separate confirmation from explanation

The responsible component was experimentally isolated.

The precise polling mechanism remained a hypothesis supported by public reports rather than a locally profiled fact.

Maintaining this distinction improves technical credibility.

### 20.9 Isolate application dependencies

Shared package environments create unnecessary coupling between applications.

Virtual environments reduce this coupling and simplify troubleshooting.

## 21. Conclusion

An idle Python interpreter on Windows consistently consumed approximately half of one logical processor, producing an unnecessary computational workload and a noticeable thermal impact.

The investigation initially considered multiple competing explanations, including other Python processes, interpreter startup behavior, the shell environment, and third-party packages.

Process-specific CPU measurement confirmed that the interactive interpreter was responsible.

Differential startup experiments demonstrated that the problem disappeared when user site-packages were disabled.

Further analysis identified pyreadline3 version 3.5.6 as an automatically loaded interactive input dependency.

The final reversible exclusion experiment prevented Python from importing its `readline.py` entry point and eliminated the abnormal CPU activity.

The observed behavior is consistent with a previously reported console-input polling problem.

The investigation demonstrates the practical value of systematic troubleshooting, controlled experimentation, measurement validation, and dependency isolation.

The case also illustrates a broader software engineering principle:

> An application that is waiting from the user's perspective is not necessarily waiting efficiently from the processor's perspective.

## 22. References

1. Python Software Foundation. [Python 3.10 — site: Site-specific configuration hook](https://docs.python.org/3.10/library/site.html).

2. Python Software Foundation. [Python 3.10 — Command line and environment](https://docs.python.org/3.10/using/cmdline.html).

3. pyreadline3 Project. [GitHub Issue #47 — High CPU usage when invoking input()](https://github.com/pyreadline3/pyreadline3/issues/47).

4. Buku Project. [GitHub Issue #896 — High CPU usage in Buku interactive mode on Windows due to pyreadline3 polling](https://github.com/jarun/buku/issues/896).

5. Python Package Index. [pyreadline3 version 3.5.6](https://pypi.org/project/pyreadline3/3.5.6/).

6. Python Developer's Guide. [Status of Python versions](https://devguide.python.org/versions/).

7. Microsoft. [PowerShell — Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process).

8. Microsoft Sysinternals. [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer).

## Appendix A — Investigation Timeline

| Local time | Event |
|---|---|
| 15:33 | Initial report of CPU temperature reduction after closing Python. |
| 17:09 | Initial process enumeration and aggregate CPU measurements reported. |
| Before 17:31 | Interactive interpreter PID identified; competing Python processes investigated. |
| 17:31–17:33 | Corrected individual CPU measurements confirmed sustained abnormal activity. |
| 17:36–17:37 | Fully isolated interpreter reported zero CPU consumption. |
| 18:02 | `python -s` eliminated abnormal activity. |
| 18:05 | `python -S` eliminated abnormal activity. |
| 18:07 | `python -E` failed to eliminate abnormal activity. |
| 18:09 | `python -I` eliminated abnormal activity. |
| After 18:10 | Startup files and module initialization investigated. |
| Before 18:30 | pyreadline3 installation and interactive imports confirmed. |
| 18:30 | Command-line interactive hook override failed. |
| After 18:30 | Temporary readline module exclusion succeeded. |
| End of investigation | Responsible component confirmed; upgrade and migration strategy recommended. |

Times are local to the investigation and are based on the original conversation and recorded PowerShell output. Some activities did not have exact recorded timestamps.

## Appendix B — Final Hypothesis Assessment

| Hypothesis | Assessment |
|---|---|
| Unnoticed user-entered workload | Not supported |
| Another Python process was the necessary cause | Eliminated for the individually measured interpreter |
| PowerShell independently caused the problem | Weakened; isolated Python operated normally in the same shell |
| Python startup configuration contributed | Confirmed |
| A third-party dependency contributed | Confirmed |
| Python executable was inherently defective | Not supported by isolation experiments |
| pyreadline3 console input handling was responsible | Strong causal evidence |
| Malware was responsible | No supporting evidence |

## Appendix C — Investigation Outcome

```mermaid
flowchart LR
    A[Physical symptom] --> B[Software measurement]
    B --> C[Process attribution]
    C --> D[Startup isolation]
    D --> E[Dependency identification]
    E --> F[Component exclusion]
    F --> G[Confirmed practical resolution]
```

**Final classification:** Third-party dependency-related performance defect affecting interactive Python console behavior on Windows.