# 4-bit ALU Simulation

Design and simulation of a 4-bit Arithmetic Logic Unit (ALU) built in **Logisim-evolution v4.0.0** for **CSE 210 (Computer Architecture Sessional)** at BUET (January 2026 semester, **Section B1 — Group 6**).

The repository includes both a **gate-level implementation** (`alu with gate.circ`) and a **74-series TTL IC-level implementation** (`alu with ic.circ`) supporting arithmetic and logic operations along with four status flags (**C, S, Z, V**).

## Functional Specification (B1 — Group 6)

| `cs2` | `cs1` | `cs0` | Operation |
| :---: | :---: | :---: | :--- |
| `0` | `0` | `1` | Transfer A |
| `0` | `1` | `1` | Sub with borrow |
| `1` | `0` | `1` | Add |
| `1` | `1` | `1` | Add with carry |
| `X` | `0` | `0` | OR |
| `X` | `1` | `0` | NOT |

### Status Flags

| Flag | Description |
| :---: | :--- |
| **C** | Carry out (`0` for `OR`; don't care for `NOT`) |
| **S** | Sign bit (MSB of the 4-bit result) |
| **Z** | Zero flag (`1` when result is `0000`) |
| **V** | Signed overflow (`0` for `OR`; don't care for `NOT`) |

## Implementations

### 1. Gate-Level Design — `B1_Group_6/alu with gate.circ`
- **`alu_1`**: Control/input-conditioning logic driven by `CS2`, `CS1`, `CS0` (uses NOT, AND, OR, and NOR gates).
- **`alu_2`**: 1-bit slice combining arithmetic (adder) and logic paths for inputs `Ai`, `Bi`.
- **`alu_3`**: Top-level 4-bit ALU instantiating one `alu_1` and four `alu_2` slices with 4-bit inputs `A`, `B`, 4-bit output `F`, and packed flag output `C_S_Z_V`.

### 2. IC-Level Design — `B1_Group_6/alu with ic.circ`
- **`alu_1`**: Control logic built from discrete 74-series TTL chips (`7404`, `7408`, `7432`).
- **`alu_2`**: Top-level 4-bit ALU instantiating `alu_1` with bit-level inputs (`A1–A4`, `B1–B4`, `CS0–CS2`), outputs (`S1–S4`), and flags (`C`, `S`, `Z`, `V`).

#### TTL IC Count (`alu with ic.circ`)

| IC | Description | `alu_1` | `alu_2` | Total |
| :--- | :--- | :---: | :---: | :---: |
| **7404** | Hex Inverter (NOT) | 1 | 2 | **3** |
| **7408** | Quad 2-input AND | 1 | 4 | **5** |
| **7432** | Quad 2-input OR | 1 | 4 | **5** |
| **74283** | 4-bit Binary Full Adder | 0 | 2 | **2** |

## Repository Structure

```text
4-bit_ALU_Simulation/
├── B1_Group_6/
│   ├── January_2026_CSE_210_Assignment_1_V0.pdf   # Assignment specification
│   ├── alu with gate.circ                         # Gate-level 4-bit ALU (Logisim-evolution)
│   └── alu with ic.circ                           # 74-series IC-level 4-bit ALU (Logisim-evolution)
└── README.md
```

## How to Run

1. Install [Logisim-evolution v4.0.0](https://github.com/logisim-evolution/logisim-evolution) (or compatible 4.x release).
2. Open either `B1_Group_6/alu with gate.circ` or `B1_Group_6/alu with ic.circ`.
3. Select the top-level subcircuit:
   - `alu_3` in `alu with gate.circ`
   - `alu_2` in `alu with ic.circ`
4. Use the **Poke Tool** to toggle `A`, `B`, and control signals (`CS2`, `CS1`, `CS0`), then inspect the 4-bit output and `C`, `S`, `Z`, `V` flags.

## Course Info

- **Course:** CSE 210 — Computer Architecture Sessional (January 2026)
- **Institution:** Bangladesh University of Engineering and Technology (BUET)
- **Group:** Section B1, Group 6
