# RV64 Single-Cycle Processor

A 64-bit RISC-V processor datapath in SystemVerilog, built from small modules. Every instruction finishes in one clock cycle: fetch, decode, execute, memory access and register write all happen between two clock edges.

Single-cycle designs are slow, because the clock can only run as fast as the slowest instruction. They're also the clearest way to see how a processor works; there's no pipeline to hide behind.

## How it works

```
        +--------------------------- next PC ----------------------------+
        |                                                                |
        v                                                                |
       PC --> instruction --> control ----> register --> ALU --> data ---+--> write back
              memory          + immediate   file                memory        to register
```

1. **Fetch.** The program counter addresses instruction memory.
2. **Decode.** The control unit reads the opcode and sets the control signals; the immediate generator sign-extends any constant to 64 bits.
3. **Execute.** The ALU works on two registers, or on a register and an immediate.
4. **Memory.** Loads read data memory; stores write it.
5. **Write back.** The ALU result or the loaded value goes to the destination register.

The next PC is either `PC + 4` or the branch target, chosen by the branch signal ANDed with the ALU's zero flag.

## Supported instructions

| Type | Instructions |
|---|---|
| Register arithmetic | `add`, `sub`, `and`, `or` |
| Immediate arithmetic | `addi` |
| Memory | `ld`, `sd` (64-bit, aligned) |
| Branch | `beq` |

The ALU also has compare and shift operations, and the immediate generator already handles the `lui`, `auipc`, `jal` and `jalr` formats, but the control logic doesn't drive them yet.

## Files

| File | Module | Role |
|---|---|---|
| `processor.sv` | `rv64_processor` | Top level; wires everything together |
| `pc.sv` | `program_counter` | Holds the current PC |
| `add.sv`, `add_4.sv` | `adder`, `increment_by_4` | Branch target and `PC + 4` |
| `instruction_mem.sv` | `instruction_memory` | 1,024 instructions (4 KB) |
| `control.sv` | `control` | Opcode to control signals |
| `imm_gen.sv` | `immediate_gen` | Builds and sign-extends immediates |
| `R_file.sv` | `registers` | 32 registers of 64 bits; `x0` is always zero |
| `alu_control.sv` | `alu_control` | Picks the ALU operation |
| `alu.sv` | `alu` | Arithmetic and logic |
| `data_mem.sv` | `data_memory` | 1 KB, byte-addressed, little-endian |
| `mux.sv` | `mux_2_to_1` | 64-bit 2-to-1 multiplexer |
| `fetch.sv` | `fetch` | Standalone fetch wrapper; not used by the top level |

The top module takes two inputs: `clk` and `resetn` (synchronous, active low).

## Current limitations

- `alu.sv` contains two definitions of the `alu` module. Delete one before compiling.
- There is no testbench yet, and no program loader: reset clears instruction memory to zeros. To run a program, write it into `im1.memory` from a testbench after reset, or add a `$readmemh` call.
- Other instructions that share a supported opcode are not rejected; they run as something else. For example, every immediate instruction behaves as `addi`, and every branch as `beq`.

## Next steps

A self-checking testbench, a program loader, then the rest of the RV64I base instructions.
