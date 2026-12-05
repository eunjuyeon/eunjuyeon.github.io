---
layout: page
title: CPU Scheduling Simulator
description: Comparing seven CPU scheduling algorithms with I/O bursts in C
importance: 8
category: development
permalink: /projects/cpu-scheduling/
---

**Operating Systems (COSE341), Korea University · Spring 2025 · term project · individual**

### Overview

A C simulator that compares CPU scheduling algorithms on randomly generated processes with I/O bursts,
and prints a Gantt chart and performance metrics for each.

- **Algorithms**: FCFS · SJF · Preemptive SJF (SRTF) · Priority · Preemptive Priority · Round Robin · Lottery
- **Process model**: PCB with arrival time, CPU burst, priority, lottery tickets, and up to three I/O requests per process
- **Queues**: job, ready, and waiting queues (circular queue), with processes moving through NEW → READY → RUNNING → WAITING → TERMINATED
- **Fair comparison**: the same process set is replayed for every algorithm
- **Output**: per-tick event log, Gantt chart, and average waiting and turnaround time

### My role

- Designed and implemented the whole simulator on my own

### Tech

C

### Links

- Code: [github.com/eunjuyeon/cpu-scheduler-simulator](https://github.com/eunjuyeon/cpu-scheduler-simulator)
