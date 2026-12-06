# Investigating Abnormal CPU Utilization in an Idle Python Interpreter on Windows

## A Technical Case Study in Performance Analysis, Dependency Isolation, and Root Cause Investigation

**Investigation date:** December 5, 2026  
**Platform:** Microsoft Windows  
**Investigation category:** Software performance, system diagnostics, dependency analysis  
**Status:** Root cause confirmed experimentally  
**Affected component:** pyreadline3 v3.5.6

## Abstract

This case study documents the investigation of unexpected CPU utilization and increased processor temperature associated with an apparently idle Python interactive interpreter on Windows.

The investigation began with a simple observation: leaving an interactive Python session open increased processor temperature, while closing it resulted in a noticeable temperature reduction.

Initial measurements revealed that Python processes were consuming approximately 46% of one logical processor. Subsequent process-specific measurements confirmed that the interactive interpreter itself consistently consumed approximately half of one logical processor despite waiting for user input.

Through controlled experimentation, interpreter isolation flags, process enumeration, differential module analysis, package dependency inspection, and reversible module exclusion, the problem was isolated to the third-party `pyreadline3` package, version 3.5.6.

Temporarily preventing Python from importing the package's `readline.py` entry point eliminated the abnormal CPU utilization.

The investigation demonstrates how an indirectly installed dependency can affect interpreter behavior without being explicitly imported by the user.

## Key Findings

| Property | Finding |
|---|---|
| Python version | CPython 3.10.2, 64-bit |
| Shell | PowerShell 7.6.10 |
| Affected package | pyreadline3 3.5.6 |
| Observed idle CPU utilization | Approximately 49% of one logical core |
| Minimum recorded utilization | 40.62% |
| Maximum recorded utilization | 58.13% |
| Utilization in isolated mode | 0.00% |
| Confirmed workaround | Disable user site-packages with `python -s` |
| Causal confirmation | Temporarily exclude `readline.py` |
| Suspected internal mechanism | Excessive console input polling |

## Investigation Methodology

```mermaid
flowchart TD
    A[Unexpected CPU temperature] --> B[Measure CPU utilization]
    B --> C[Enumerate Python processes]
    C --> D[Identify interactive interpreter PID]
    D --> E[Measure individual process CPU time]
    E --> F[Test Python isolation flags]
    F --> G[Isolate user site-packages]
    G --> H[Inspect startup hooks]
    H --> I[Compare loaded modules]
    I --> J[Identify pyreadline3]
    J --> K[Temporarily exclude readline.py]
    K --> L[Abnormal CPU consumption eliminated]
    L --> M[Root cause confirmed]
```

## Repository Contents

- [Full Technical Case Study](CASE_STUDY.md)
- [Reproduction and Troubleshooting Guide](REPRODUCTION_GUIDE.md)

## Intended Audience

- Software developers
- System administrators
- Cybersecurity practitioners
- Digital forensics practitioners
- Performance engineers
- Python developers
- Technical support engineers

## Principal Lesson

A software process that appears idle from the user's perspective is not necessarily idle from the operating system's perspective.

Installed dependencies, interpreter startup behavior, and console input implementations can introduce unexpected workloads without explicit user interaction.

## Scope and Limitations

The responsible package was isolated through controlled exclusion testing. The precise internal function responsible for CPU consumption was not independently profiled on the affected machine.

The temperature reduction was observed qualitatively. Exact temperature, power consumption, battery drain, and processor frequency measurements were not recorded.

The investigation does not establish that every installation of pyreadline3 3.5.6 exhibits this behavior.

No evidence obtained during the investigation establishes malicious activity or hardware failure.