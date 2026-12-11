# Wildfire Simulation
**C · Cellular simulation · Terminal visualization**

A grid-based fire-spread simulation rendered in the terminal. Configure tree density, initial burning trees, ignition probability, and neighborhood influence; inspect successive states in print mode or watch the default overlay display.

## Build and run

Requires a C compiler and Make on a POSIX-style system.

```bash
make -B wildfire
./wildfire -s10 -p5
```

The forced rebuild avoids using the precompiled objects included in the repository. Print mode is useful for inspection and logs:

```bash
./wildfire -s10 -d70 -b10 -c30 -n25 -p5 > simulation.txt
./wildfire -H
```

## Controls

| Flag | Meaning | Accepted range |
| --- | --- | --- |
| `-sN` | Square grid size | 5–40 |
| `-dN` | Tree density, percent | 1–100 |
| `-bN` | Initially burning proportion, percent | 1–100 |
| `-cN` | Catch-fire probability, percent | 1–100 |
| `-nN` | Neighbor influence, percent | 0–100 |
| `-pN` | Print-mode step limit | 0–10000 |
| `-H` | Help and exit | — |

Without `-p`, the program uses terminal overlay mode. Output includes grid states, configuration values, cycle number, and change counts. The source seeds the C random-number generator with `41`; exact sequences can differ across C runtimes.

## Source guide

- [wildfire.c](wildfire.c) — argument parsing, grid initialization, spread rules, and simulation loop.
- [display.c](display.c) / [display.h](display.h) — terminal display helpers.
- [report.txt](report.txt) — original observations.
- [revisions.txt](revisions.txt) — development record.
- [getopt_demo.c](getopt_demo.c) — separate command-line parsing example.

## Scope and verification

This is a coursework simulation, not a geographic wildfire forecasting model. It has no web UI, wind/humidity controls, GIS inputs, or GeoJSON export.

A clean rebuild and a bounded `-s5 -p2` smoke run completed on macOS; compiler warnings remain in the original source. The model and coursework behavior are unchanged.
