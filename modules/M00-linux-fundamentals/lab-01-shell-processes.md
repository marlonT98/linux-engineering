# Lab 01 - Shell and Processes

## Objective

Understand the difference between the configured
shell and the currently running shell.

Identify processes and understand the relationship
between parent and child processes.

## Commands

### Configured shell

```bash
echo $SHELL
```

Displays the configured shell.

### Current shell process

```bash
ps -p $$ -o pid,ppid,comm
```

Displays information about the current shell process.

### Locate commands

```bash
command -v bash
command -v zsh
command -v ls
command -v alacritty
```

Shows how the shell resolves each command.

### Start a Bash session

```bash
bash
```

Starts a new Bash shell.

### Inspect the new shell

```bash
echo $SHELL
ps -p $$ -o pid,ppid,comm
```

Displays the configured shell and the current process.

### Exit Bash

```bash
exit
```

Terminates the Bash session and returns to Zsh.

## Results

| Component | Result |
|---|---|
| Configured shell | /usr/bin/zsh |
| Initial shell | Zsh |

## Conclusions

A terminal emulator and a shell are different components.

Linux manages running programs as processes.

A process can create child processes.

The SHELL environment variable does not necessarily
identify the currently running shell.

This laboratory helped me understand process
relationships and shell environments in Linux.