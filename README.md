# Operating Systems Term Project — Distributed Job Runner

**Course:** Operating Systems  
**Institution:** Inha University in Tashkent  
**Semester:** Fall 2026  
**Project phase covered by this package:** Details 1 / Phase 1 foundation

## Student information supplied for this project

- **Name:** Usmanov Abdurakhmon
- **Student ID:** U2110282

> Keep the repository private unless your team/instructor approves publishing student information. Remove the student ID from this file before making a public repository.

## Team information — complete before the first team commit

- **Team number:** `TODO`
- **Team leader:** `TODO`
- **Protocol and client owner:** `TODO`
- **Scheduler and policy owner:** `TODO`
- **Worker and limits owner:** `TODO`
- **Durability and recovery owner:** `TODO`
- **Operations and report owner:** `TODO`
- **Testing and load owner (six-person teams):** `TODO`

The server reads the team number from the `TEAM_NUMBER` environment variable. It defaults to `00` until the official team number is known. Example: `TEAM_NUMBER=12 ./server 5000` produces IDs such as `T12-1`.

## Project overview

The system is a small distributed job runner made of three C programs:

- `client`: submits jobs and requests status, cancellation, or captured output.
- `server`: accepts clients and workers, stores job records, queues work, and schedules it.
- `worker`: receives jobs over TCP and executes each command through `/bin/sh -c` as a child process.

The first implementation uses a **priority-with-aging** scheduling policy: higher submitted priority runs first; each five seconds of waiting adds one effective priority point, capped at 9; equal effective priorities are FIFO. The priority field is 0–9 and defaults to 0. FIFO remains the baseline behavior when all priorities and effective priorities are equal.

## Requirements / environment

- Ubuntu 22.04 or 24.04
- `build-essential` (GCC, make, libc development headers)
- POSIX threads from the system C library
- TCP networking between server/client and server/worker

No third-party libraries are used.

## Build

From the repository root:

```bash
make
make clean
```

This creates exactly three executables in the repository root: `server`, `worker`, and `client`.

## Run locally

Terminal 1:

```bash
TEAM_NUMBER=12 ./server 5000
```

Terminal 2:

```bash
./worker 127.0.0.1 5000 1
```

Terminal 3:

```bash
./client 127.0.0.1 5000 submit "echo hello" 10
# Copy the returned job ID, for example T12-1
./client 127.0.0.1 5000 status T12-1
./client 127.0.0.1 5000 fetch T12-1
```

For a worker with capacity three:

```bash
./worker 127.0.0.1 5000 3
```

Stop server and worker with `kill -TERM <pid>` or Ctrl-C. On the fair, the server and at least one worker must run on **different physical laptops**. A one-laptop demonstration does not satisfy the project terms.

## Client command contract

```bash
./client <server-host> <server-port> submit "<command>" <timeout-seconds> [priority-0-to-9]
./client <server-host> <server-port> status <job-id>
./client <server-host> <server-port> cancel <job-id>
./client <server-host> <server-port> fetch <job-id>
```

`submit` prints only the new job ID. `status` prints one state line. `cancel` prints either `ID CANCELLED` or `ID ALREADY FINISHED`. `fetch` prints captured stdout/stderr bytes without an added label. An unfinished fetch writes `ID NOT FINISHED` to standard error. An unknown ID prints `ID UNKNOWN` and exits 2. A client connection failure prints `client: cannot connect to HOST:PORT` to standard error and exits 3.

## Repository layout

```text
team-project/
├── Makefile
├── README.md
├── src/
│   ├── common.c
│   ├── common.h
│   ├── server.c
│   ├── worker.c
│   └── client.c
├── docs/
│   ├── protocol.md
│   ├── design.md
│   └── phase1-limitations.md
└── tests/
    ├── smoke.sh
    └── manual-acceptance.md
```

## Tests

Build and run the basic local test:

```bash
make
bash tests/smoke.sh
```

The instructor's twelve acceptance cases are tracked in `tests/manual-acceptance.md`. Run them on Ubuntu before uploading. The local script is a smoke test, not a substitute for the complete fair demonstration or the instructor's script.

## Important project notes

1. All server job-state changes should go through the centralized `set_job_state()` function.
2. Worker execution is centralized in `run_job()`; this is the only worker function that calls `fork()`.
3. Commands execute as `/bin/sh -c <command>`.
4. The worker captures stdout and stderr through one pipe and retains at most the first 64 KiB. The worker drains further data and sets the truncation flag.
5. The worker creates a process group for each job; timeout/cancel/shutdown signals target the whole group.
6. The first-phase server stores jobs in memory. Persistent recovery/restart semantics and additional Details 2 requirements are not implemented until those requirements are provided.
7. The implementation and documents must be reviewed by the declared component owners. Each owner is responsible for being able to explain and modify their component live.

## Submission reminder

The supplied Details 1 says: one team upload on eClass, including the repository URL and a ZIP of the same commit. `report.pdf` must be at the repository root, no more than four pages, and follow the template from Details 2. The exact due date and Details 2 requirements are not included yet; add them before treating this package as submission-ready.
