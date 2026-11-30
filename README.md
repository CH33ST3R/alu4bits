![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# 4-bit ALU for Tiny Tapeout

A 4-bit Arithmetic Logic Unit (ALU) designed in Verilog for Tiny Tapeout on the GlobalFoundries GF180 process. It performs 9 operations on two 4-bit operands: addition, subtraction, multiplication, division, AND, OR, XOR, NOT and a simple XOR-based encryption. It also reports carry and overflow flags.

**Authors:** Adán Cruz Peña, Dr. Aldo Eleazar Pérez Ramos and the TecNM-ITO team (Tecnológico Nacional de México, Instituto Tecnológico de Oaxaca).

- Full datasheet: [docs/info.md](docs/info.md)
- Top module: `tt_um_ALU4b` (`src/project.v`), 1x1 tile.

![Block diagram](docs/alu4b_block_diagram.png)

## Pinout

| Pin | Signal | | Pin | Signal |
|---|---|---|---|---|
| `ui[3:0]` | B (operand) | | `uo[7:0]` | Result |
| `ui[7:4]` | A (operand) | | `uio[6]` | Carry (output) |
| `uio[3:0]` | Opcode (input) | | `uio[7]` | Overflow (output) |

## Operations

| Opcode | Operation | | Opcode | Operation |
|---|---|---|---|---|
| `0000` | ADD (A + B) | | `0101` | OR |
| `0001` | SUB (A − B) | | `0110` | XOR |
| `0010` | MUL (A × B) | | `0111` | NOT A |
| `0011` | DIV (quotient and remainder) | | `1000` | ENC ({A, B} XOR 0xAB) |
| `0100` | AND | | other | Outputs cleared to 0 |

The result is registered: it appears on `uo_out` one clock cycle after the inputs change. See [docs/info.md](docs/info.md) for the exact output format of each operation, the flag rules and worked examples.

## Quick example

With A = 7 and B = 5 (`ui_in = 0111 0101`):

- Opcode `0000` (ADD): `uo_out = 0000 1100` = 12
- Opcode `0110` (XOR): `uo_out = 0000 0010` = 2

## Repository structure

| Path | Contents |
|---|---|
| `src/project.v` | ALU source code (Verilog) |
| `src/config.json` | Settings for the hardening flow (unchanged from the template) |
| `info.yaml` | Project metadata, source list and pinout |
| `docs/info.md` | Datasheet text used by Tiny Tapeout |
| `test/` | cocotb testbench (`tb.v`, `test.py`, `Makefile`) |

## Simulation

The testbench uses [cocotb](https://www.cocotb.org/) and Icarus Verilog:

```sh
cd test
make -B            # RTL simulation
```

The GitHub Actions of this repository also run the hardening flow (GDS), the precheck and a gate-level simulation on every commit.

## About Tiny Tapeout

[Tiny Tapeout](https://tinytapeout.com) is an educational project that makes it easier and cheaper to get digital and analog designs manufactured on a real chip. This design was prepared for the IEEE Open Silicon Initiative.
