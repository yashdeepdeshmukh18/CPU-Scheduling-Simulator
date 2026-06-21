# CPU Scheduling Simulator
CPU Scheduling Simulator is a C++-based Operating System project that simulates and analyzes multiple CPU scheduling algorithms, including FCFS, Round Robin (RR), SPN, SRT, HRRN, Feedback Queue (FB-1, FB-2i), and Aging. The simulator executes processes based on user-defined scheduling policies, generates execution timelines, and calculates performance metrics such as waiting time, turnaround time, finish time, and normalized turnaround time. It supports both preemptive and non-preemptive scheduling techniques, enabling users to compare algorithm behavior and performance.


## Features

- Implementation of 8 CPU Scheduling Algorithms:
  - First Come First Serve (FCFS)
  - Round Robin (RR)
  - Shortest Process Next (SPN)
  - Shortest Remaining Time (SRT)
  - Highest Response Ratio Next (HRRN)
  - Feedback Queue (FB-1)
  - Feedback Queue with Exponential Quantum (FB-2i)
  - Aging

- Supports both Preemptive and Non-Preemptive Scheduling

- Generates execution timelines (text-based Gantt chart representation)

- Computes scheduling metrics:
  - Finish Time
  - Turnaround Time
  - Normalized Turnaround Time

- Supports execution of multiple scheduling algorithms in a single run

- Provides Trace Mode for timeline visualization

- Provides Statistics Mode for performance analysis

- Built using C++ and STL data structures such as Queues, Priority Queues, Vectors, Tuples, and Hash Maps

## Technologies Used

- C++
- Standard Template Library (STL)
  - Vector
  - Queue
  - Priority Queue
  - Tuple
  - Unordered Map
- GNU GCC/G++ Compiler
- Makefile
- MSYS2 (Windows Build Environment)
- Operating System Scheduling Concepts

## Algorithms Implemented

- **FCFS (First Come First Serve)**  
  Executes processes in the order of their arrival.

- **Round Robin (RR)**  
  Allocates CPU time to processes using a fixed time quantum.

- **SPN (Shortest Process Next)**  
  Selects the process with the shortest service time among the available processes.

- **SRT (Shortest Remaining Time)**  
  Preemptive version of SPN that always executes the process with the shortest remaining execution time.

- **HRRN (Highest Response Ratio Next)**  
  Schedules the process with the highest response ratio to balance waiting time and service time.

- **FB-1 (Feedback Queue)**  
  Uses multiple priority levels with a time quantum of 1 unit.

- **FB-2i (Feedback Queue with Exponential Quantum)**  
  Dynamically increases the time quantum based on the process priority level.

- **Aging**  
  Gradually increases the priority of waiting processes to prevent starvation.


## Installation

### Linux (Ubuntu/Debian)

1. Clone the repository

```bash
git clone <repository-url>
cd CPU-Scheduling-Algorithms
```

2. Install dependencies

```bash
sudo apt-get update
sudo apt-get install g++ make
```

3. Compile the project

```bash
make
```

4. Run the executable
```bash
./lab4
```

### Windows (MSYS2)

1. Download or clone the repository

2. Install GCC and Make using MSYS2 UCRT64

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
pacman -S mingw-w64-ucrt-x86_64-make
```

3. Navigate to the project directory

```bash
cd /c/path/to/CPU-Scheduling-Algorithms
```

4. Compile the project

```bash
mingw32-make
```

5. Run the executable

```bash
./lab4.exe
```

## Project Structure

```text
CPU-Scheduling-Simulator/
├── main.cpp          # Scheduling algorithms and output generation
├── parser.h          # Input parsing and global data structures
├── makefile          # Build automation script
├── README.md         # Project documentation
└── testcases/        # Sample input test cases
```

 
## Input Format
- Line 1: "trace" or "stats"
- Line 2: a comma-separated list telling which CPU scheduling policies to be analyzed/visualized along with
their parameters, if applicable. Each algorithm is represented by a number as listed in the
introduction section and as shown in the attached testcases.
Round Robin and Aging have a parameter specifying the quantum q to be used. Therefore, a policy
entered as 2-4 means Round Robin with q=4. Also, policy 8-1 means Aging with q=1.
 1. FCFS (First Come First Serve)
 2. RR (Round Robin)
 3. SPN (Shortest Process Next)
 4. SRT (Shortest Remaining Time)
 5. HRRN (Highest Response Ratio Next)
 6. FB-1, (Feedback where all queues have q=1)
 7. FB-2i, (Feedback where q= 2i)
 8. Aging
- Line 3: An integer specifying the last instant to be used in your simulation and to be shown on the timeline.
- Line 4: An integer specifying the number of processes to be simulated.
- Line 5: Start of description of processes. Each process is to be described on a separate line. For algorithms 1 through 7, each process is described using a comma-separated list specifying:

    1- String specifying a process name\
    2- Arrival Time\
    3- Service Time

- **Note:** For Aging algorithm (algorithm 8), each process is described using a comma-separated list specifying:

    1- String specifying a process name\
    2- Arrival Time\
    3- Priority
- Processes are assumed to be sorted based on the arrival time. If two processes have the same arrival time, then the one with the lower priority is assumed to arrive first.
> Check the attached [testcases](https://github.com/yousefkotp/CPU-Scheduling-Algorithms/tree/main/testcases) for more details.

## Input Format

### Line 1

Operation mode:

```text
trace
```

or

```text
stats
```

### Line 2

Comma-separated list of scheduling algorithms and their parameters (if required).

| ID | Algorithm                          |
| -- | ---------------------------------- |
| 1  | FCFS (First Come First Serve)      |
| 2  | RR (Round Robin)                   |
| 3  | SPN (Shortest Process Next)        |
| 4  | SRT (Shortest Remaining Time)      |
| 5  | HRRN (Highest Response Ratio Next) |
| 6  | FB-1 (Feedback Queue, q = 1)       |
| 7  | FB-2i (Feedback Queue, q = 2ⁱ)     |
| 8  | Aging                              |

**Examples:**

```text
1,2-4,5
```

* `1` → FCFS
* `2-4` → Round Robin with quantum = 4
* `5` → HRRN
* `8-1` → Aging with quantum = 1

### Line 3

Integer specifying the last instant of the simulation timeline.

### Line 4

Integer specifying the number of processes.

### Line 5 onwards

Each process is described on a separate line:

```text
ProcessName,ArrivalTime,ServiceTime
```

Example:

```text
P1,0,5
P2,2,3
P3,4,6
```

### Notes

* Processes must be sorted by arrival time.
* If two processes have the same arrival time, the process with the lower priority is assumed to arrive first.
* Refer to the `testcases/` directory for sample inputs and outputs.

## Sample Output

### Trace Mode

![trace ss](<Screenshot 2026-06-20 155825.png>)

### Statistics Mode

![stats ss](<Screenshot 2026-06-20 160254.png>)

## Acknowledgements

This project is based on an open-source CPU Scheduling implementation. The codebase has been modified and maintained for learning and educational purposes.
