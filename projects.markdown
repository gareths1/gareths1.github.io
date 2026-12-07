---
layout: page
title: Projects
permalink: /projects/
---

A selection of my software and hardware projects. Course projects show the
design and results only, not solution code. Personal project code is on
[GitHub](https://github.com/gareths1).

## Software

### ER Shift: Multithreaded Emergency Room Scheduler
*UMBC CMSC 421 (Operating Systems) · November 2026*

A simulation of an emergency room shift: admission desks check patients in,
and doctors treat them in order of urgency. Many threads share one waiting room
at the same time, so the hard part is keeping them coordinated without
corrupting data or freezing.

- Built a thread-safe "monitor" in C that lets up to 16 desk threads and 16
  doctor threads share a bounded waiting room, using POSIX threads, a mutex,
  and two condition variables
- Used 4 custom Linux kernel system calls to queue patients in 5 priority
  levels (ESI 1 to 5), on a custom kernel running in a Debian virtual machine
  under QEMU
- Fixed early deadlocks by rechecking each condition in a loop after every
  wake-up and making sure every state change signaled the waiting threads
- Added a re-triage step that bumps long-waiting patients up one priority
  level. In 300-patient shifts, it cut the lowest-priority patients' average
  wait from 81.0 to 40.4 admissions and their longest wait from 113 to 50,
  while the most urgent patients were barely affected

![A short shift: two doctors treat 20 patients, and re-triaged patients show both their arrival and final priority](/assets/images/er-shift-run.png)

![Two 300-patient shifts, without re-triage (top) and with it (bottom)](/assets/images/er-shift-retriage.png)

**Tech:** C, POSIX threads, Linux kernel, QEMU, Debian · **Role:** Individual course project

### The Daily Waddle
*Personal project · October 2026*

A public, read-only REST API serving data on 18 penguin species, plus a Discord
bot that posts a "Penguin of the Day." [See the live demo](/waddle/) or read
the [project write-up](/daily-waddle/).

- Endpoints for all species, lookup by species, a random penguin, and a
  penguin of the day that is the same for everyone on a given date
- The Discord bot posts the daily penguin on a schedule and answers the
  `!waddle` and `!waddle random` commands
- The demo page on this site uses a static export of the API's data, so it
  works without a running server

**Tech:** Python, FastAPI, SQLAlchemy, SQLite, discord.py, VS Code ·
**Role:** Solo developer · [Source on GitHub](https://github.com/gareths1/daily-waddle)

### Browser History Simulator
*UMBC CMSC 202 · November 2024*

A simulator of a web browser's back and forward history, built on my own stack
and queue classes instead of standard library containers.

- Implemented the stack and queue on dynamically allocated linked lists
- Verified the program with 300+ unit tests on Linux and confirmed it was
  free of memory leaks with Valgrind

**Tech:** C++, Linux, Valgrind · **Role:** Individual course project

### Library Database
*UMBC CMSC 341 · November 2025*

A searchable database of over 300 books.

- Stores books in skew trees using dynamic memory allocation
- Searches by title and by content

**Tech:** C++, skew trees · **Role:** Individual course project

### Simple Shell
*UMBC CMSC 421 (Operating Systems) · September 2026*

A command-line shell, like a small version of bash, written in C. It reads
commands, runs each program in its own process, and adds a few commands of
its own.

- Accepts input of any length by reading it into memory that grows as needed
- Runs programs by name, absolute path, or relative path, creating a new
  process for each with `fork()`, an `exec` call, and `waitpid()`
- Built-in commands: `exit`, `history` (the last 10 commands, saved to a
  `.421history` file), and `procread`, which reads system information from
  the Linux `/proc` file system
- Expands environment variables such as `$USER` in arguments
- Handles bad input without crashing: unknown commands, quoted command names,
  wrong argument counts, and invalid `procread` paths each print a clear error

![Simple Shell running system commands and built-ins](/assets/images/shell-demo.png)

![Error handling for bad commands and procread arguments](/assets/images/shell-errors.png)

![Valgrind leak check after a full session](/assets/images/shell-valgrind.png)

**Tech:** C, Linux, POSIX processes, Valgrind · **Role:** Individual course project

## Hardware

### Raspberry Pi Traffic Light Simulator
*Personal project · September 2026*

A traffic light simulator running on a Raspberry Pi, written as a state
machine that cycles through red, yellow, and green on set timings.

- Programmed the state machine with timed cycles in C and Python on embedded
  Linux
- Wired LEDs, a crosswalk button and alert, and a car-detection sensor to the
  Raspberry Pi's GPIO pins, so a button press or a detected car changes the
  cycle on demand
- The hardest part was the wiring and learning the GPIO libraries to control
  each part

**Tech:** Raspberry Pi, C, Python, GPIO, embedded Linux · **Role:** Solo developer

### Pipelined Processor
*UMBC CMSC 411 (Computer Architecture) · January 2026 to May 2026*

A pipelined processor designed at the circuit level, which overlaps the stages
of several instructions to run them faster.

- Designed the ALU, register file, registers, and instruction decoder
- Supports 16 instructions
- Connected the datapath and control logic, then verified the processor with
  a test program that computes x = x + x²

**Tech:** Logisim, digital circuit design · **Role:** Individual course project
