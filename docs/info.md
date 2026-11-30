<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a **4-bit Arithmetic Logic Unit (ALU)**. It takes two 4-bit operands, A and B, and a 4-bit operation code (opcode), and produces an 8-bit result plus two status flags: carry and overflow.

![Block diagram of the 4-bit ALU](alu4b_block_diagram.png)

### Pin usage

| Pins | Signal | Direction |
|------|--------|-----------|
| `ui[7:4]` | A, first operand (4 bits) | Input |
| `ui[3:0]` | B, second operand (4 bits) | Input |
| `uio[3:0]` | Opcode, selects the operation | Input |
| `uo[7:0]` | Result (8 bits) | Output |
| `uio[6]` | Carry flag | Output |
| `uio[7]` | Overflow flag | Output |
| `uio[5:4]` | Not used | — |

`uio_oe` is fixed at `11000000`: only `uio[7]` and `uio[6]` are outputs.

### Operations

| Opcode | Operation | Result on `uo_out` |
|--------|-----------|--------------------|
| `0000` | ADD | A + B in `uo[3:0]`; updates carry and overflow |
| `0001` | SUB | A − B in `uo[3:0]` (4-bit two's complement); updates carry and overflow |
| `0010` | MUL | A × B in `uo[7:0]` |
| `0011` | DIV | Quotient A / B in `uo[3:0]`, remainder A mod B in `uo[7:4]`; both are 0 when B = 0 |
| `0100` | AND | A AND B in `uo[3:0]` |
| `0101` | OR | A OR B in `uo[3:0]` |
| `0110` | XOR | A XOR B in `uo[3:0]` |
| `0111` | NOT | NOT A in `uo[3:0]` (B is ignored) |
| `1000` | ENC | Simple encryption: `{A, B}` XOR `0xAB` in `uo[7:0]` |
| `1001`–`1111` | — | Result, carry and overflow are cleared to 0 |

For the 4-bit operations (ADD, SUB, AND, OR, XOR, NOT), `uo[7:4]` is always 0.

### Flags

- **Carry (`uio[6]`)**
  - ADD: the unsigned carry out of bit 3, so it is 1 when A + B > 15.
  - SUB: it is "no borrow", so it is 1 when A ≥ B and 0 when A < B.
- **Overflow (`uio[7]`)**: the signed overflow, treating A, B and the result as 4-bit two's-complement numbers (−8 to +7).
- Only ADD and SUB update the flags. MUL, DIV, AND, OR, XOR, NOT and ENC keep the previous values, and an unused opcode clears them.

### Timing

The result and the flags are stored in registers on the rising edge of `clk`, so the outputs change **one clock cycle after** the inputs. `rst_n` is an asynchronous reset, active low, that clears the result and both flags.

## How to test

1. Provide a clock on `clk` (any frequency up to a few MHz is enough for manual tests), and pulse `rst_n` low to reset.
2. Put operand A on `ui[7:4]` and operand B on `ui[3:0]`.
3. Put the opcode on `uio[3:0]`.
4. Wait for one rising edge of `clk`, then read the result on `uo[7:0]`, carry on `uio[6]` and overflow on `uio[7]`.

### Examples with A = 7 (`0111`) and B = 5 (`0101`), so `ui_in = 0111 0101`

These values come from a simulation of the design.

| Opcode | Operation | `uo_out` | Decimal | Carry | Overflow |
|--------|-----------|----------|---------|-------|----------|
| `0000` | 7 + 5 | `0000 1100` | 12 | 0 | 1 |
| `0001` | 7 − 5 | `0000 0010` | 2 | 1 | 0 |
| `0010` | 7 × 5 | `0010 0011` | 35 | 1 (kept) | 0 (kept) |
| `0011` | 7 / 5 | `0010 0001` | remainder 2, quotient 1 | 1 (kept) | 0 (kept) |
| `0100` | 7 AND 5 | `0000 0101` | 5 | 1 (kept) | 0 (kept) |
| `0101` | 7 OR 5 | `0000 0111` | 7 | 1 (kept) | 0 (kept) |
| `0110` | 7 XOR 5 | `0000 0010` | 2 | 1 (kept) | 0 (kept) |
| `0111` | NOT 7 | `0000 1000` | 8 | 1 (kept) | 0 (kept) |
| `1000` | `0x75` XOR `0xAB` | `1101 1110` | 222 (`0xDE`) | 1 (kept) | 0 (kept) |

The table runs top to bottom, so "kept" flags are the ones left by the SUB in the second row. The ADD overflow is 1 because 7 + 5 = 12 does not fit in the signed 4-bit range (−8 to +7). As unsigned numbers the result 12 is correct and carry is 0.

More flag examples:

| Operation | `uo[3:0]` | Carry | Overflow | Why |
|-----------|-----------|-------|----------|-----|
| 9 + 8 (ADD) | `0001` | 1 | 1 | 17 > 15, and −7 + −8 = −15 < −8 |
| 15 + 1 (ADD) | `0000` | 1 | 0 | 16 > 15, and −1 + 1 = 0 |
| 3 − 5 (SUB) | `1110` | 0 | 0 | Borrow: 3 < 5; `1110` is −2 |
| 8 − 1 (SUB) | `0111` | 1 | 1 | −8 − 1 = −9 < −8 |

## External hardware

None. On the Tiny Tapeout demo board, set A and B with the `ui_in` DIP switches, and drive the opcode on `uio[3:0]` from the bidirectional PMOD header or from the board's RP2040 (Tiny Tapeout Commander). Read the result on `uo_out` with the RP2040, a logic analyser or LEDs.
