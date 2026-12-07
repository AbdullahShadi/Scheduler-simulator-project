# CPU Scheduling Simulator

A console program that simulates one CPU and a ready queue. It runs the same set of
processes under four scheduling policies and prints a Gantt chart and a results table
for each one.

## Policies implemented

| Policy | Type | Selection rule |

| FCFS | Nonpreemptive | Earliest arrival time |
| SJF | Nonpreemptive | Shortest CPU burst among arrived processes |
| Priority | Nonpreemptive | Smallest priority number (lower number = higher priority) |
| Round Robin | Preemptive | Circular queue with a fixed time quantum (default 4) |

## Prerequisites

- Python 3.6 or newer
- No external libraries (uses only `sys` and `collections` from the standard library)

## How to run

,,,
python scheduler.py <workload_file> [quantum]
,,,

- `<workload_file>`: path to the input file (required)
- `[quantum]`: Round Robin time quantum, a positive integer (optional, default 4)

Examples:

```
python scheduler.py workload1.txt
python scheduler.py workload1.txt 3
```

The program runs all four policies, one after another, on the same input.

## Input file format

One process per line:

```
ID arrival burst [priority]
```

- `ID`: process name (text, e.g. `P1`)
- `arrival`: arrival time (integer, >= 0)
- `burst`: CPU burst length (integer, > 0)
- `priority`: optional integer; lower number means higher priority (defaults to 0)
- Fields can be separated by spaces or commas
- Text after `#` is a comment; blank lines are ignored

Example (`workload1.txt`):

```
# ID arrival burst priority
P1 0 8 3
P2 1 4 1
P3 2 9 4
P4 3 5 2
```

## Example run

```
python scheduler.py workload1.txt 4
```

For each policy the program prints:

1. The Gantt chart, listing the order in which processes ran
2. A table with each process's arrival, burst, start, finish, waiting time,
   and turnaround time
3. The average waiting time and average turnaround time

Definitions used:

- Turnaround time = finish time - arrival time
- Waiting time = turnaround time - burst time

## How ties are resolved

- **FCFS, SJF, Priority:** if two ready processes have equal keys, the one that appears
  first in the input file is chosen.
- **Round Robin:** processes that arrive at the same time enter the queue in input order.
  If a process arrives at the same moment another process's quantum ends, the new arrival
  is placed in the queue before the preempted process.

## Notes and assumptions

- Each process has exactly one CPU burst, and all times are integers.
- Priority scheduling here is **nonpreemptive**: a running process is never interrupted,
  even if a higher-priority process arrives.
- Priority scheduling can cause starvation: a low-priority process may wait a very long
  time if higher-priority processes keep arriving.

## Project files

```
scheduler.py      the simulator
README.md         this file
workload1.txt     example input
```
