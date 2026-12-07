---
layout: page
title: Projects
permalink: /projects/
---

A selection of software and hardware projects. Source code is on
[GitHub](https://github.com/gareths1).

## Software

### The Daily Waddle
A public REST API serving penguin species data, paired with an automated bot
that posts a daily penguin.

- Endpoints for all species, lookup by species, a random penguin, and a
  "penguin of the day" that is the same for everyone on a given date
- Posts the daily penguin to Discord

**Tech:** Python, FastAPI, SQLite · [Source]((https://github.com/gareths1/daily-waddle))

### Browser History Simulator
A browser history simulator built on custom stack and queue implementations
instead of standard library containers.

- Dynamically allocated linked lists with leak-free memory management
- Unit tests to verify reliability in a Linux environment

**Tech:** C++, Linux

### Library Database
A searchable book database that handles hundreds of books.

- Skew trees and dynamic memory allocation for efficient storage
- Search by title and by content

**Tech:** C++, data structures (skew tree)

### C Shell
A simple command-line shell built in C with custom command parsing and built-in commands.

- Command history and /proc file reading
- Environment variable expansion and quoted arguments
- Process creation using fork() and execvp()

Tech: C, Linux


## Hardware

### Raspberry Pi Stoplight Simulator
A stoplight simulator running on a Raspberry Pi.

- Controlled through GPIO under embedded Linux
- Cycles through red, yellow, and green on set timings, and responds to pedestrian and crosswalk buttons that interrupt the cycle so people can cross. The hardest part was wiring the LEDs and buttons to the GPIO pins and learning the GPIO libraries to control them.

**Tech:** Raspberry Pi, Python, GPIO

### Pipelined UMBC Power Processor
A pipelined general-purpose processor designed in MATLAB Simulink.

- Built the ALU, register file, 8-bit register, and decoder
- Connected the data path and control logic so the processor correctly runs
  instructions and moves data efficiently

**Tech:** MATLAB Simulink, digital circuit design
