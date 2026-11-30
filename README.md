# mysh – A Simple Unix Shell in C

A minimal command-line shell for Linux, built from scratch in C to learn
how operating systems create processes, run programs, and manage input/output.

## Features

- Interactive prompt that reads and runs commands
- Runs any program on the system (`ls`, `grep`, `sort`, ...) as a child process
- Built-in commands:
  - `cd [folder]` – change the current folder (no folder = home)
  - `help` – list the built-in commands
  - `exit` – leave the shell (Ctrl+D also works)
- I/O redirection:
  - `<` – read input from a file
  - `>` – write output to a file (overwrite)
  - `>>` – append output to a file
- Pipelines with any number of commands: `ls -la | grep txt | sort -r`
- Pipes and redirection combined: `cat < in.txt | grep word | wc -l > count.txt`
- Clear error messages for unknown commands, missing files, and syntax errors
- Background jobs: `sleep 10 &` runs without blocking the prompt; finished jobs are reported as `[done] <pid>`
- Background jobs: `sleep 10 &` runs without blocking the prompt; finished jobs are collected immediately and reported as `[done] <pid>`

## Example

```
mysh> ls -la | grep mysh | sort -r
-rwxr-xr-x 1 user user 17216 Nov 25 14:14 mysh
-rw-r--r-- 1 user user  9263 Nov 25 14:11 mysh.c
mysh> cat < mysh.c | grep #include | wc -l
7
mysh> sleep 3 | echo done
done
mysh> ls |
mysh: syntax error near '|'
mysh> exit
```

## How it works

### Running programs: fork / exec / wait
For every external command, the shell uses three Linux system calls:

1. **`fork()`** – creates a child process (a copy of the shell)
2. **`execvp()`** – the child replaces itself with the requested program
3. **`waitpid()`** – the shell waits for the child to finish

Running programs in a child keeps the shell safe: if a program fails,
only the child is affected.

### Built-in commands
`cd` and `exit` change the shell itself, so they cannot run in a child
process. The shell handles them directly, without forking.

### I/O redirection: file descriptors
Every process has numbered file descriptors: `0` = input, `1` = output,
`2` = errors. Before running a program, the child rewires them with
`open()` and `dup2()`. The program reads and writes as usual, unaware
that its input or output is now a file.

### Pipelines
The line is split into sections at each `|`. Each section runs in its own
child, and all children run **at the same time**:

- `pipe()` creates a one-way channel with a read end and a write end
- Each child copies the pipe ends it needs onto fd 0 / fd 1 with `dup2()`
- Pipes are created one at a time: the shell only carries the read end
  of the previous pipe forward to the next child
- Every process closes the pipe ends it does not use. Otherwise the
  reader never receives end-of-file, and the pipeline hangs
- After starting all children, the shell waits for every one of them

File redirections are applied after the pipes, so `>` overrides a pipe,
as in bash.

### Signals: Ctrl+C and Ctrl+\
Pressing Ctrl+C makes the kernel send `SIGINT` to every process in the
foreground, including the shell itself. By default, that would kill the shell.

- The shell installs a **signal handler** for `SIGINT` and `SIGQUIT` (Ctrl+\).
  At the prompt, Ctrl+C prints a fresh prompt; at any other time, the
  shell simply survives.
- A global flag (`volatile sig_atomic_t at_prompt`) tells the handler
  whether the shell is waiting for input. This type is safe to share
  between normal code and a signal handler.
- Inside the handler, only `write()` is used, because `printf()` is not
  safe to call from a signal handler.
- Each child resets both signals to their default behavior before
  `execvp()`, so Ctrl+C stops the running program as expected.
- When a child is killed by Ctrl+C, the shell detects it with
  `WIFSIGNALED()` / `WTERMSIG()` and moves the prompt to a new line.

### Background jobs
A trailing `&` starts the command without waiting for it. Each background
child moves into its own process group with `setpgid()`, so Ctrl+C in the
terminal does not reach it, and reads from `/dev/null` instead of the keyboard.

Finished children are collected immediately by a `SIGCHLD` handler, so no
zombies are left behind. The handler only calls `waitpid(-1, NULL, WNOHANG)`
and records the PIDs, since printing from a handler is unsafe.
`report_done_jobs()` prints them just before the next prompt.

While a foreground job runs, `SIGCHLD` is blocked with `sigprocmask()`, so the
handler cannot collect a foreground child before the shell's own `waitpid()`.
Signal handlers are installed with `sigaction()` and `SA_RESTART`, so a
finishing job does not interrupt the user's typing.

## Code structure

| Function | Purpose |
|---|---|
| `shell_loop()` | Main loop: prompt → read → run → repeat |
| `parse_line()` | Splits the input line into words |
| `find_builtin()` | Identifies built-in commands |
| `builtin_cd()`, `builtin_help()` | Built-in command implementations |
| `split_pipeline()` | Splits the words into sections at each `\|` |
| `run_command()` | Creates the pipes and children for each section, then waits |
| `apply_redirections()` | Runs in each child: handles `<`, `>`, `>>` |
| `handle_signal()` | Signal handler: fresh prompt on Ctrl+C, ignores Ctrl+\ in the shell |
| `reap_background()` | Collects finished background jobs before each prompt |
| `handle_sigchld()` | SIGCHLD handler: collects finished children instantly |
| `report_done_jobs()` | Prints finished background jobs before each prompt |

## Build and run

Requires Linux (or WSL on Windows) and `gcc`.

```bash
gcc -Wall -o mysh mysh.c
./mysh
```

## Roadmap

- [x] Read, parse, and run commands (fork / exec / wait)
- [x] Built-in commands: `cd`, `help`, `exit`
- [x] I/O redirection: `<`, `>`, `>>`
- [x] Pipelines with any number of commands
- [x] Signal handling (Ctrl+C)
- [x] background jobs (`&`)
- [x] Reap background jobs immediately with a `SIGCHLD` handler
- [ ] Command history

## Known limitations

- `|`, `<`, `>`, `>>` must be separated by spaces (`ls | wc`, not `ls|wc`)
- Built-in commands do not work inside pipelines or with redirection
- No quoting support yet (`echo "hello world"` is split into two words)
- Arrow keys and command history are not supported yet
- Finished background jobs are collected only before the next prompt, so they can briefly appear as zombies; a `SIGCHLD` handler is planned

## What I learned

- How the Linux kernel starts programs using `fork` and `exec`, and why the parent must `wait`
- Why commands like `cd` must be built into the shell itself
- How file descriptors work, and how shells redirect I/O with `open` and `dup2`
- How pipes connect processes, and why every unused pipe end must be closed
- Running several processes at the same time and waiting for all of them
- Safe string handling in C: buffer limits, `strtok`, and NULL-terminated lists
- Structuring C code into small, single-purpose functions
- How signals work, how to write a safe signal handler, and how children reset signals before `exec`
- Blocking signals with `sigprocmask()` to avoid race conditions between a handler and the main code