# Technical Audit & Architectural Specification: 5-Stage RV32I Processor with L1 D-Cache & AXI4-Lite

**Repository:** `rv32i-5stage-core`  
**Standard:** SystemVerilog IEEE 1800-2012 / 1800-2017 | RISC-V RV32I Base Integer ISA | AMBA AXI4-Lite Protocol  
**Target Applications:** Embedded RISC-V Compute & SoC Processing Subsystems  

---

## 1. Processor Pipeline & Subsystem Architecture

The core implements a 5-stage RISC pipeline (`IF`, `ID`, `EX`, `MEM`, `WB`) integrated with a 4 KB 2-way set-associative write-back L1 data cache, a 64-entry 2-bit branch predictor (BHT + BTB), full EX/MEM forwarding, precise architectural bus-fault trapping, and an AMBA AXI4-Lite master interface.

```text
+===================================================================================================================+
|                                    5-STAGE RV32I CPU PIPELINE MICROARCHITECTURE                                   |
+===================================================================================================================+
|                                                                                                                   |
|   +-------------------+    +-------------------+    +-------------------+    +--------------+    +------------+   |
|   |   STAGE 1: IF     |    |   STAGE 2: ID     |    |   STAGE 3: EX     |    | STAGE 4: MEM |    | STAGE 5: WB|   |
|   |                   |    |                   |    |                   |    |              |    |            |   |
|   | [PC Gen & Fetch]  |    | [Decode & Regs]   |    | [ALU & Branch]    |    | [L1 D-Cache] |    | [Regfile   |   |
|   | - Dynamic 2-bit   |--->| - 32x32 Regfile   |--->| - 32-bit ALU      |--->| - 4KB 2-Way  |--->|  Writeback]|   |
|   |   BTB Predictor   |    | - Imm Generator   |    | - Branch Compare  |    | - Write-Back |    |            |   |
|   | - Trap Vector Mux |    | - Hazard Detect   |    | - Forwarding Mux  |    | - AXI4-Lite  |    |            |   |
|   +-------------------+    +-------------------+    +-------------------+    +--------------+    +------------+   |
|             ^                                                 |                     |                   |         |
|             |               Branch Mispredict / Trap Flushes  |                     |                   |         |
|             +=================================================+=====================+                   |         |
|             |                                                                                           |         |
|             +======================= Forwarding Paths (EX->EX, MEM->EX) ================================+         |
|                                                                                                                   |
+===================================================================================================================+
```

### Module Responsibilities

1. **`stage_if.sv` & `pipe_reg_if_id.sv`**: Program counter generation with BTB/BHT target selection, EX-stage mispredict/jump redirect, and trap vector multiplexing (`RESET_VECTOR = 0x00000000`, `TRAP_VECTOR = 0x000001E0`). Supports pipeline stall and synchronous flush.
2. **`branch_predictor.sv`**: 64-entry 2-bit saturating counter Branch History Table (BHT) paired with a Branch Target Buffer (BTB) for single-cycle speculative IF target prediction, resolved in EX.
3. **`stage_id.sv` & `pipe_reg_id_ex.sv`**: Decodes 37 RV32I base integer instructions (R, I, S, B, U, J formats), houses the $32 \times 32$-bit dual-read/single-write register file (`x0` hardwired to 0), and generates sign-extended immediates.
4. **`stage_ex.sv` & `pipe_reg_ex_mem.sv`**: 32-bit ALU (`ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND`, `PASS_B`), branch condition evaluator (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`), jump target calculation, and 3-to-1 forwarding muxes for `rs1` and `rs2`.
5. **`stage_mem.sv` & `pipe_reg_mem_wb.sv`**: Byte/halfword/word formatter (`LB`, `LH`, `LW`, `LBU`, `LHU`, `SB`, `SH`, `SW`) generating 4-bit write strobes (`wstrb`) and load sign/zero extension. Suppresses writeback on bus faults (`mem_out_reg_write = mem_reg_write && !dcache_error`).
6. **`hazard_unit.sv`**: Resolves ALU-to-ALU RAW hazards via EX-to-EX and MEM-to-EX forwarding (`0` stall cycles), stalls 1 cycle on Load-Use hazards, and flushes `IF/ID`, `ID/EX`, and `EX/MEM` on branch mispredicts or architectural traps.
7. **`l1_dcache.sv`**: **4 KB (4,096-byte)** 2-way set-associative Write-Back / Write-Allocate cache ($64\text{ sets} \times 2\text{ ways} \times 8\text{ words/line} = 32\text{-byte lines}$), pseudo-LRU bit per set, and stateful FSM (`S_IDLE`, `S_CHECK`, `S_EVICT`, `S_REFILL`, `S_UPDATE`, `S_RESP`, `S_EVICT_ERR`, `S_REFILL_ERR`).
8. **`axi4_lite_master.sv`**: Decoupled `AW`/`W`/`B` and `AR`/`R` AMBA AXI4-Lite master bridge sequencing 8 single-beat transactions per 32-byte cache line refill or eviction and decoding `OKAY`, `SLVERR`, and `DECERR`.

---

## 2. ISA Coverage, Traps & Microarchitectural Tradeoffs

### Instruction Set Coverage (37 Base RV32I Instructions)
- **Computational (R-type):** `add`, `sub`, `sll`, `slt`, `sltu`, `xor`, `srl`, `sra`, `or`, `and`
- **Computational Immediate (I-type):** `addi`, `slli`, `slti`, `sltiu`, `xori`, `srli`, `srai`, `ori`, `andi`
- **Upper Immediate (U-type):** `lui`, `auipc`
- **Control Transfer (B-type & J-type):** `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`, `jal`, `jalr`
- **Memory Access (I-type & S-type):** `lb`, `lh`, `lw`, `lbu`, `lhu`, `sb`, `sh`, `sw`

### Key Design Decisions & Tradeoffs
- **Write-Back vs. Write-Through L1 D-Cache:** Write-back with allocate-on-write-miss keeps repeated stores local to cache hits rather than issuing an external AXI4-Lite transaction per store, reducing interconnect traffic in exchange for dirty-eviction state management.
- **Full Forwarding vs. Stalling:** EX-to-EX and MEM-to-EX bypass paths resolve ALU RAW hazards with 0 stall cycles, reserving hardware stalls for the unavoidable 1-cycle Load-Use dependency.
- **AXI4-Lite Line Sequencing:** Because AXI4-Lite restricts bursts to length 1, a 3-bit word counter in `l1_dcache` sequences 8 single-word handshakes (`cmd_valid && cmd_ready` + `rsp_valid`) per 32-byte refill or dirty eviction.
- **Architectural Fault Protection & Dirty Preservation:**
  - `Load Access Fault (trap_cause = 5)` on refill `SLVERR`/`DECERR` transitions through `S_REFILL_ERR`, keeping the corrupted line invalid (`valid_array = 0`), suppressing `rd` writeback, and redirecting to `TRAP_VECTOR` (`0x000001E0`).
  - `Store Access Fault (trap_cause = 7)` on eviction `SLVERR`/`DECERR` transitions through `S_EVICT_ERR`, preserving the dirty bit and victim line contents (`data_array`) to avoid silent data loss while trapping to `TRAP_VECTOR`.

---

## 3. Verification Strategy & Test Matrix

The self-checking testbench (`tb/tb_rv32i_top.sv`) executes three verification suites over **1,125 total clock cycles**:

| Suite | Description | Observed Evidence | Result |
| :--- | :--- | :--- | :--- |
| **Suite 1: ISA, Hazards & Evictions** | `test_hazards.hex` execution: ALU forwarding, 1-cycle Load-Use stall, JAL/branch redirects, conflict-miss dirty evictions | 385 cycles, 256 retired insts, 1 Load-Use stall; `RAM[0x1000/4]=30`, `RAM[0x2000/4]=40` | **PASSED** |
| **Suite 2: AXI4-Lite Handshake Ordering** | Directed `AW-first` (Test 2A), `W-first` (Test 2B), and 4-cycle delayed read latency (Test 2C) | Evictions & delayed refills completed cleanly (`RAM[0x4000/4]=0x77`, `RAM[0x5000/4]=0x77`, `x28=0x77`) | **PASSED** |
| **Suite 3: Fault Injection & Traps** | Directed `SLVERR` on refill word 3 (Test 3A) and dirty eviction word 7 (Test 3B) | `trap_cause=5` (`epc=0x138`, `val=0x8000`, `x30` protected, line invalid); `trap_cause=7` (`epc=0x15c`, `val=0xb000`, `0xDEADBEEF` dirty line preserved) | **PASSED** |

---

## 4. Synthesis & Cell Area Audit (Yosys)

Synthesized using Yosys 0.70+post (`sim/synth.ys`) targeting generic standard-cell primitives:

```text
=== rv32i_core (Design Hierarchy Summary) ===

   Wires:              358,089
   Wire bits:          903,367
   Public wires:         2,259
   Public wire bits:    46,674
   Ports:                  320
   Port bits:            3,362

   Cell Count (including submodules): 831,905
     l1_dcache (4KB 2-Way Cache):    805,637
     branch_predictor (64-entry):     15,107
     stage_id (Decode & RegFile):      5,807
     stage_ex (ALU & Compare):         2,799
     pipe_reg_id_ex:                     587
     stage_mem (Aligner):                546
     pipe_reg_ex_mem:                    326
     pipe_reg_if_id:                     293
     axi4_lite_master:                   243
     pipe_reg_mem_wb:                    215
     stage_if:                           211
     hazard_unit:                         94
     stage_wb:                            32
     rv32i_core (top glue):                8

   Primitive Cell Breakdown:
     $_AND_         230,055
     $_DFFE_PN0N_        30
     $_DFFE_PN0P_     8,876
     $_DFFE_PN1P_        67
     $_DFFE_PP_      32,768   (4 KB cache data array flip-flops)
     $_MUX_         365,341
     $_NOT_           4,434
     $_OR_          189,839
     $_XOR_             495

   Inferred Latches:      0   (100% synchronous latch-free design)
```
