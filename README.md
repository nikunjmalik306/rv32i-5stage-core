# 5-Stage Pipelined RV32I Processor with L1 Cache & AMBA AXI4-Lite

[![CI Regression & Synthesis](https://github.com/nikunjmalik306/rv32i-5stage-core/actions/workflows/ci.yml/badge.svg)](https://github.com/nikunjmalik306/rv32i-5stage-core/actions/workflows/ci.yml)
[![Language](https://img.shields.io/badge/Language-SystemVerilog-blue.svg)](https://en.wikipedia.org/wiki/SystemVerilog)
[![ISA](https://img.shields.io/badge/ISA-RISC--V%20RV32I-orange.svg)](https://riscv.org/)

A synthesizable 5-stage pipelined RISC-V RV32I processor core in SystemVerilog (IEEE 1800-2012/2017) with a 4 KB 2-way set-associative Write-Back/Write-Allocate L1 Data Cache, 64-entry branch predictor, precise bus-fault exception trapping, and an AMBA AXI4-Lite master interface.

---

## At-a-Glance Specifications & Results

| Subsystem / Metric | Specification / Measured Result | Verification / Artifact |
| :--- | :--- | :--- |
| **Pipeline & ISA** | 5-stage (`IF`, `ID`, `EX`, `MEM`, `WB`); 37 RV32I integer instructions | Suite 1 (`test_hazards.hex` + 385 cycles, 256 retired) |
| **Hazard & Branch Control** | EX/MEM & MEM/WB forwarding, 1-cycle Load-Use stall, 64-entry 2-bit BHT + BTB | Load-Use stall & EX redirect verified in Suite 1 |
| **L1 Data Cache** | 4 KB, 2-way set-associative (64 sets $\times$ 2 ways $\times$ 32 B lines), pseudo-LRU, WB/WA | Conflict-miss dirty evictions verified in Suites 1–3 |
| **System Bus Interface** | AMBA AXI4-Lite master with decoupled `AW` / `W` channels | Verified `AW-first`, `W-first`, & 4-cycle read latency (Suite 2) |
| **Fault & Trap Recovery** | Precise `trap_cause=5` (Load) & `7` (Store), `trap_epc`, `trap_val`, dirty preservation | `SLVERR` word-level injection tests (`S_REFILL_ERR`, `S_EVICT_ERR`) |
| **Yosys Gate Synthesis** | **831,905** generic cells (41,741 FFs incl. 32,768 cache bits), **0** latches | [`sim/yosys_synth.log`](sim/yosys_synth.log) (`make synth`) |

---

## Architecture Overview

```text
+===================================================================================================================+
|                                  5-STAGE PIPELINED RV32I CORE ARCHITECTURE                                        |
+===================================================================================================================+
|  [IF Stage]         [ID Stage]             [EX Stage]               [MEM Stage]              [WB Stage]           |
|  +------------+     +----------------+     +------------------+     +------------------+     +-----------------+  |
|  | PC & Next  |     | RV32I Decoder  |     | Forwarding Muxes |     | L1 Data Cache    |     | Writeback Mux   |  |
|  |   PC Mux   |==>==| RegFile (x0-31)|==>==| 32-bit ALU       |==>==| (4KB 2-way WB/WA)|==>==| (ALU vs MemData)|  |
|  | BHT + BTB  |     | Imm Generator  |     | Branch Comparator|     | AXI4-Lite Master |     +--------+--------+  |
|  +------------+     +----------------+     +------------------+     +--------+---------+              |           |
|        ^                     ^                      |                        |                        |           |
|        |                     |                      |                        | (AXI Bus Miss Refill)  |           |
|        |                     +----------------------|------------------------|------------------------+           |
|        |                                            | (Register Writeback & Internal Bypass)                      |
|        +--------------------------------------------+                                                             |
|                   (EX Branch Mispredict / Jump Redirect)                                                          |
|                                                                                                                   |
|  +-------------------------------------------------------------------------------------------------------------+  |
|  | HAZARD UNIT: RAW Forwarding (EX->EX, MEM->EX) | Load-Use Stall (1 cycle) | D-Cache Pipeline Freeze          |  |
|  +-------------------------------------------------------------------------------------------------------------+  |
+===================================================================================================================+
```

### Key Hardware Features
1. **Precise Architectural Exception Handling:** Captures `trap_taken`, `trap_cause` (`5` = Load Access Fault, `7` = Store Access Fault), `trap_epc`, and `trap_val` (`dcache_addr`); suppresses register writeback (`mem_out_reg_write = mem_reg_write && !dcache_error`), flushes speculative stages, and vectors to `TRAP_VECTOR` (`0x000001E0`).
2. **Dirty-Data Preservation on Eviction Failure (`S_EVICT_ERR`):** If an AXI4-Lite dirty writeback returns `SLVERR`/`DECERR`, the victim line stays valid and dirty with modified data intact to prevent silent data loss.
3. **Refill Fault Containment (`S_REFILL_ERR`):** If a refill encounters a bus error, the line remains invalid (`valid_array = 0`) so corrupt data is never served.
4. **Decoupled AXI4-Lite `AW` & `W` Channels:** Independent `aw_done` / `w_done` handshake tracking interoperates with `AW-first`, `W-first`, and simultaneous slave handshake orderings.
5. **Tightly Coupled Cache/Bridge Handshake:** Cache burst word counters advance strictly on `cmd_valid && cmd_ready` followed by `rsp_valid`.

---

## Directory Structure

```text
rv32i-5stage-core/
├── docs/
│   └── technical_audit.md          # Architecture, tradeoffs, trap semantics & Yosys synthesis audit
├── rtl/
│   ├── core/
│   │   ├── rv32i_types_pkg.sv      # Opcodes, ALU ops, pipeline types & constants
│   │   ├── branch_predictor.sv     # 64-entry 2-bit saturating BHT + BTB
│   │   ├── stage_if.sv             # Instruction Fetch stage + PC muxing
│   │   ├── pipe_reg_if_id.sv       # IF/ID pipeline register (stall & flush)
│   │   ├── stage_id.sv             # Instruction decode + 32x32 RegFile + ImmGen
│   │   ├── pipe_reg_id_ex.sv       # ID/EX pipeline register with bubble injection
│   │   ├── stage_ex.sv             # 32-bit ALU, forwarding muxes & branch comparator
│   │   ├── hazard_unit.sv          # Forwarding & Load-Use stall/flush control
│   │   ├── pipe_reg_ex_mem.sv      # EX/MEM pipeline register
│   │   ├── stage_mem.sv            # Load/store byte-strobe & alignment stage
│   │   ├── pipe_reg_mem_wb.sv      # MEM/WB pipeline register
│   │   ├── stage_wb.sv             # Writeback multiplexer
│   │   └── rv32i_core.sv           # Top-level core integrating pipeline, cache & bus
│   ├── cache/
│   │   └── l1_dcache.sv            # 4 KB 2-way L1 D-Cache with S_EVICT_ERR / S_REFILL_ERR
│   └── bus/
│       └── axi4_lite_master.sv     # AMBA AXI4-Lite Master Bridge (decoupled AW/W)
├── tb/
│   ├── tb_rv32i_top.sv             # Multi-suite self-checking testbench
│   └── programs/
│       └── test_hazards.hex        # Machine-code test program (hazards & dirty evictions)
└── sim/
    ├── Makefile                    # Icarus Verilog, Yosys & GTKWave build automation
    ├── run_sim.sh                  # Automated execution script
    ├── synth.ys                    # Yosys synthesis script
    └── yosys_synth.log             # Checked-in Yosys gate-level synthesis log
```

See [Technical Audit & Architectural Specification](docs/technical_audit.md) for detailed module contracts, design tradeoffs, and trap invariants.

---

## Verification & Synthesis Results

<details>
<summary><b>Simulation Output (Icarus Verilog — Suites 1, 2 & 3 Passed, 1,125 Cycles)</b></summary>

```text
==================================================================
 RV32I 5-STAGE PROCESSOR & L1 CACHE VERIFICATION SUITE
 Suites: Architecture, Decoupled AW/W Handshakes, Fault Recovery
==================================================================
...
==================================================================
 [SUITE 1 AUDIT] ARCHITECTURAL REGISTERS & MEMORY VERIFICATION
==================================================================
  Total Cycles Elapsed:        385
  Instructions Retired:        256
  Load-Use Stalls Occurred:    1
  Final x1  (JAL Link x1):     84 (Expected: 84)
  Final x2  (ADDI x2, 20):     20 (Expected: 20)
  Final x3  (ADD x3, x1, x2):  30 (Expected: 30)
  Final x4  (SUB x4, x3, x1):  20 (Expected: 20)
  Final x5  (OR  x5, x4, x3):  30 (Expected: 30)
  Final x7  (LW  x7, 0(x12)):  30 (Expected: 30 - Eviction Refill)
  Final x8  (ADDI x8, x7, 12): 42 (Expected: 42 - Load-Use Stall)
  Final x9  (ADDI x9, 1):      1 (Expected: 1)
  Final x10 (Return Code):     42 (Expected: 42)
  Final x11 (LW  x11, 0(x13)): 40 (Expected: 40 - Eviction Refill)
  External RAM[0x1000/4]:      30 (Expected: 30 - Evicted Way 0)
  External RAM[0x2000/4]:      40 (Expected: 40 - Evicted Way 1)
==================================================================
>>> [PASSED] SUITE 1: Full RISC-V ISA & Dirty Evictions Verified!

==================================================================
 [SUITE 2] DIRECTED AXI4-LITE HANDSHAKE PROTOCOL TESTS
==================================================================
>>> [TEST 2A] Executing Real Eviction under AW-First Handshake...
    [PASSED] Master safely executed AW-First write handshake; RAM[0x4000/4] = 0x77.
>>> [TEST 2B] Executing Real Eviction under W-First Handshake...
    [PASSED] Master safely executed W-First write handshake; RAM[0x5000/4] = 0x77.
>>> [TEST 2C] Executing Real Refill with 4-Cycle Read Latency...
    [PASSED] Master maintained RREADY=1 across variable memory delays; x28 = 0x77.

==================================================================
 [SUITE 3] DIRECTED BUS FAULT INJECTION & RECOVERY TESTS
==================================================================
>>> [TEST 3A] Injecting SLVERR during Cache Refill at Burst Word 3...
    [PASSED] Architectural exception raised: trap_taken=1, trap_cause=5 (LOAD_ACCESS_FAULT).
    [PASSED] Exception PC: 0x00000138 | Faulting Address: 0x00008000
    [PASSED] D-Cache asserted cpu_error (dcache_error = 1); fault propagated to CPU.
    [PASSED] Corrupted line remains INVALID (no corruption in cache array).
    [PASSED] Speculative instruction flushed; destination register x30 protected (no data corruption).
    [PASSED] CPU redirected to TRAP_VECTOR (0x1E0) and safely resumed execution at Suite 3B.
>>> [TEST 3B] Injecting SLVERR during Dirty Writeback at Burst Word 7...
    [PASSED] Store access fault architectural trap raised: trap_taken=1, trap_cause=7 (STORE_ACCESS_FAULT).
    [PASSED] Faulting instruction PC: 0x0000015c | Faulting store address: 0x0000b000
    [PASSED] D-Cache asserted cpu_error (dcache_error = 1); fault propagated to CPU.
    [PASSED] Cache entered S_EVICT_ERR; DIRTY line and data PRESERVED in cache!
    [PASSED] Zero data loss on failed eviction writeback (cache_data = 0xDEADBEEF).

##################################################################
###                 ALL 3 TEST SUITES PASSED!                  ###
###  Processor, Cache & AXI4-Lite Protocol Verified 100%       ###
##################################################################
```

</details>

<details>
<summary><b>Gate-Level Synthesis Breakdown (Yosys 0.70+post — 831,905 cells, 0 latches)</b></summary>

```text
=== rv32i_core (design hierarchy) ===

   Module Hierarchy:
     rv32i_core (Top glue)                :       8 cells
       ├── l1_dcache (4KB 2-Way Cache)    : 805,637 cells
       ├── branch_predictor (64-entry)    :  15,107 cells
       ├── stage_id (Decode & RegFile)    :   5,807 cells
       ├── stage_ex (ALU & Comparator)    :   2,799 cells
       ├── stage_mem (Aligner)            :     546 cells
       ├── axi4_lite_master (Bus Bridge)  :     243 cells
       ├── stage_if (PC & Fetch)          :     211 cells
       ├── hazard_unit                    :      94 cells
       ├── stage_wb                       :      32 cells
       └── Pipeline Registers (IF..WB)    :   1,421 cells

   Primitive Cell Breakdown:
     $_AND_         : 230,055
     $_OR_          : 189,839
     $_MUX_         : 365,341
     $_NOT_         :   4,434
     $_XOR_         :     495
     $_DFFE_PP_     :  32,768 (4 KB Cache Data Array Flip-Flops)
     $_DFFE_PN0P_   :   8,876 (Pipeline, Predictor & Tag Flip-Flops)
     $_DFFE_PN1P_   :      67
     $_DFFE_PN0N_   :      30

   Total Cell Count:  831,905
   Inferred Latches:  0
```

</details>

---

## Quick Start

```bash
cd sim
make sim       # Compiles and runs all 3 self-checking test suites (Icarus Verilog)
make synth     # Runs Yosys synthesis and writes sim/yosys_synth.log
make wave      # Opens rv32i_trace.vcd in GTKWave
```

---

## Limitations & Future Work

- **Base Integer Subset Only:** Implements the 37 computational, branch/jump, and load/store instructions of RV32I; `FENCE`, `ECALL`, `EBREAK`, `Zicsr` (`mstatus`, `mepc`, `mtvec`, `MRET`), and `M`/`A`/`C` extensions are not implemented. Trap vectors redirect to `TRAP_VECTOR` via `trap_*` sideband outputs rather than architectural CSR state.
- **Unmapped Behavioral Instruction Fetch:** Instruction fetch (`imem_addr` / `imem_rdata`) connects to a zero-wait-state testbench ROM rather than an L1 I-Cache sharing the external AXI4-Lite bus.
- **Flip-Flop Cache Array in Generic Synthesis:** `sim/synth.ys` synthesizes the 4 KB `l1_dcache` data array (`data_array`) into 32,768 discrete `$_DFFE_PP_` flip-flops (`805,637` total cells in `l1_dcache`), rather than mapping to foundry SRAM macros; no post-PnR timing or power signoff is included.
- **Directed Verification Scope:** Verified with directed ISA/hazard/handshake/fault test suites (Suites 1–3); formal equivalence/property checking and full RISC-V compliance (`riscv-arch-test`) are not yet integrated.
- **Future Work:** Replace `data_array` flip-flops with compiled SRAM macro wrappers, add an L1 I-Cache + shared AXI4 arbiter, implement `Zicsr` privilege registers (`mepc`, `mcause`, `mtval`, `mret`), add the `M` extension, and integrate `riscv-arch-test`.
