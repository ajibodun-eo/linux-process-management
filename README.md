# Linux Process Management and Monitoring

## Overview

This project covers Linux process management, monitoring, job control, process termination, and process priorities.

## Objectives

- Understand Linux processes and process IDs.
- Inspect running processes.
- View process hierarchy.
- Monitor system processes.
- Manage foreground and background jobs.
- Terminate processes using signals.
- Manage process scheduling priorities.

## Commands Practised

| Command | Purpose |
|---|---|
| ps | Display running processes |
| pstree | Display process hierarchy |
| pgrep | Search for processes |
| top | Monitor running processes |
| jobs | List background and stopped jobs |
| bg | Resume a job in the background |
| fg | Bring a job to the foreground |
| kill | Send signals to processes |
| nice | Start a process with a selected nice value |
| renice | Change the nice value of a running process |

## Key Concepts

- PID: Process ID.
- PPID: Parent Process ID.
- SIGTERM: Requests graceful process termination.
- SIGKILL: Forces process termination.
- Nice value: Influences CPU scheduling priority.
- Background jobs: Processes running without occupying the terminal.

## Practical Exercises

- Inspected running processes and their parent processes.
- Explored process relationships using pstree.
- Monitored processes using top.
- Started and managed background processes.
- Suspended and resumed jobs.
- Tested SIGTERM and SIGKILL.
- Started processes with nice.
- Changed process priorities using renice.

## Key Learning

Gained practical experience managing Linux processes, controlling jobs, sending signals, and adjusting process scheduling priorities.

## Environment

- Ubuntu 26.04.1 LTS
- WSL2
- Bash
