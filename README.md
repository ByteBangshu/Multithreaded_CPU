# MultiThreaded RISC-V CPU

Starter layout for a dual-threaded RISC-V CPU project. RTL, testbenches,
assembly programs, and helper scripts are organized by purpose; implementations
and build instructions can be added as the project develops.

## Project layout

- `rtl/` — SystemVerilog processor components
- `testbench/` — unit and core-level testbenches
- `programs/` — example RISC-V assembly programs
- `scripts/` — memory-image conversion and test/result utilities
- `reference/` — reference materials
- `arch_tests/` — architectural test assets
- `vivado/` — Vivado build script and constraints
- `esp32_emulator/` — ESP32 emulator assets
- `reports/` — generated reports