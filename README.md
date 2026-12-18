# Experiment 03 – Code Converter Using Logic Gates

![Experiment](https://img.shields.io/badge/EXPERIMENT-03-ec4899?style=for-the-badge)
![Domain](https://img.shields.io/badge/DOMAIN-Digital%20Electronics-2563eb?style=for-the-badge)
![Implementation](https://img.shields.io/badge/IMPLEMENTATION-Logic%20Gates-16a34a?style=for-the-badge)

**Design and Verification of Code Converters**

Binary to Gray | Gray to Binary | BCD to Excess-3

---

## ✨ Experiment Overview

A code converter is a combinational logic circuit that converts information from one binary code representation into another.

This experiment covers three converters:

| No. | Converter | Input | Output |
|---:|---|---|---|
| 1 | Binary to Gray | 4-bit binary | 4-bit Gray |
| 2 | Gray to Binary | 4-bit Gray | 4-bit binary |
| 3 | BCD to Excess-3 | 4-bit BCD | 4-bit Excess-3 |

## 🎯 1. Aim

To design and verify Binary-to-Gray, Gray-to-Binary and BCD-to-Excess-3 code converters using logic gates.

## 🧰 2. Components Required

| Component | Purpose |
|---|---|
| IC 7486 | XOR gates |
| IC 7404 | NOT gates |
| IC 7408 | AND gates |
| IC 7432 | OR gates |
| Digital trainer kit | Circuit implementation |
| Connecting wires | Circuit connections |
| Regulated DC supply | Power supply |
| LEDs | Output indication |
| Input switches | Applying input combinations |

*The exact IC quantity depends on the implemented circuit and laboratory setup. Confirm the component list against your lab manual.*

---

# PART A – BINARY TO GRAY CODE CONVERTER

## 🔵 3. Binary to Gray Code

### Theory

Gray code is a unit-distance code in which two consecutive code words differ in only one bit.

Conversion rules:

1. The most significant bit (MSB) is copied directly.
2. Each remaining Gray bit is the XOR of two adjacent binary bits.

### Boolean Expressions

Let the binary inputs be B3, B2, B1 and B0. Let the Gray outputs be G3, G2, G1 and G0.

```text
G3 = B3
G2 = B3 XOR B2
G1 = B2 XOR B1
G0 = B1 XOR B0
```

### Complete Truth Table

| Decimal | Binary Input | Gray Output |
|---:|:---:|:---:|
| 0 | 0000 | 0000 |
| 1 | 0001 | 0001 |
| 2 | 0010 | 0011 |
| 3 | 0011 | 0010 |
| 4 | 0100 | 0110 |
| 5 | 0101 | 0111 |
| 6 | 0110 | 0101 |
| 7 | 0111 | 0100 |
| 8 | 1000 | 1100 |
| 9 | 1001 | 1101 |
| 10 | 1010 | 1111 |
| 11 | 1011 | 1110 |
| 12 | 1100 | 1010 |
| 13 | 1101 | 1011 |
| 14 | 1110 | 1001 |
| 15 | 1111 | 1000 |

### Logic Gate Circuit Diagram

```mermaid
flowchart LR
    B3["B3"] --> G3["G3 (direct)"]
    B3 --> X1(("XOR"))
    B2["B2"] --> X1
    X1 --> G2["G2"]
    B2 --> X2(("XOR"))
    B1["B1"] --> X2
    X2 --> G1["G1"]
    B1 --> X3(("XOR"))
    B0["B0"] --> X3
    X3 --> G0["G0"]
```

**Gate requirement:** Three XOR gates. The MSB is connected directly to the output.

### Working Principle

- B3 is connected directly to G3.
- B3 and B2 are applied to the first XOR gate to produce G2.
- B2 and B1 are applied to the second XOR gate to produce G1.
- B1 and B0 are applied to the third XOR gate to produce G0.

### Example

Convert binary `1011` into Gray code.

```text
Binary input = 1011

G3 = 1
G2 = 1 XOR 0 = 1
G1 = 0 XOR 1 = 1
G0 = 1 XOR 1 = 0

Gray output = 1110
```

### 🎬 Animated Demonstration

![Animated Binary to Gray conversion](assets/binary-to-gray.gif)

---

# PART B – GRAY TO BINARY CODE CONVERTER

## 🟣 4. Gray to Binary Code

### Theory

Gray-to-Binary conversion recovers the binary value represented by a Gray-code word.

Conversion rules:

1. The MSB of binary is equal to the MSB of Gray code.
2. Each next binary bit is the XOR of the previous binary output and the current Gray input.

### Boolean Expressions

Let the Gray inputs be G3, G2, G1 and G0. Let the binary outputs be B3, B2, B1 and B0.

```text
B3 = G3
B2 = B3 XOR G2
B1 = B2 XOR G1
B0 = B1 XOR G0
```

Expanded expressions:

```text
B3 = G3
B2 = G3 XOR G2
B1 = G3 XOR G2 XOR G1
B0 = G3 XOR G2 XOR G1 XOR G0
```

### Complete Truth Table

| Decimal | Gray Input | Binary Output |
|---:|:---:|:---:|
| 0 | 0000 | 0000 |
| 1 | 0001 | 0001 |
| 2 | 0011 | 0010 |
| 3 | 0010 | 0011 |
| 4 | 0110 | 0100 |
| 5 | 0111 | 0101 |
| 6 | 0101 | 0110 |
| 7 | 0100 | 0111 |
| 8 | 1100 | 1000 |
| 9 | 1101 | 1001 |
| 10 | 1111 | 1010 |
| 11 | 1110 | 1011 |
| 12 | 1010 | 1100 |
| 13 | 1011 | 1101 |
| 14 | 1001 | 1110 |
| 15 | 1000 | 1111 |

### Logic Gate Circuit Diagram

```mermaid
flowchart LR
    G3["G3"] --> B3["B3 (direct)"]
    B3 --> X1(("XOR"))
    G2["G2"] --> X1
    X1 --> B2["B2"]
    B2 --> X2(("XOR"))
    G1["G1"] --> X2
    X2 --> B1["B1"]
    B1 --> X3(("XOR"))
    G0["G0"] --> X3
    X3 --> B0["B0"]
```

**Gate requirement:** Three XOR gates. The MSB is connected directly to the output.

### Working Principle

- G3 is connected directly to B3.
- B3 is XORed with G2 to obtain B2.
- B2 is XORed with G1 to obtain B1.
- B1 is XORed with G0 to obtain B0.

### Example

Convert Gray code `1110` into binary.

```text
Gray input = 1110

B3 = 1
B2 = 1 XOR 1 = 0
B1 = 0 XOR 1 = 1
B0 = 1 XOR 0 = 1

Binary output = 1011
```

### 🎬 Animated Demonstration

![Animated Gray to Binary conversion](assets/gray-to-binary.gif)

---

# PART C – BCD TO EXCESS-3 CODE CONVERTER

## 🟠 5. BCD to Excess-3 Code

### Theory

BCD (Binary Coded Decimal) represents each decimal digit using four binary bits.

Excess-3 is a non-weighted, self-complementing code. It is obtained by adding binary `0011` (decimal 3) to the BCD digit.

```text
Excess-3 = BCD + 0011
```

Only BCD inputs from `0000` to `1001` are valid decimal digits.

### Boolean Expressions

Let the BCD inputs be A, B, C and D. Let the Excess-3 outputs be W, X, Y and Z.

Using invalid BCD combinations `1010` through `1111` as don't-care conditions for minimization:

```text
W = A + BC + BD
X = B'(C + D) + BC'D'
Y = CD + C'D'
Z = D'
```

Notation:

- `'` means NOT.
- `+` means OR.
- Adjacent variables mean AND.

### Complete Truth Table

| Decimal | BCD Input | Excess-3 Output |
|---:|:---:|:---:|
| 0 | 0000 | 0011 |
| 1 | 0001 | 0100 |
| 2 | 0010 | 0101 |
| 3 | 0011 | 0110 |
| 4 | 0100 | 0111 |
| 5 | 0101 | 1000 |
| 6 | 0110 | 1001 |
| 7 | 0111 | 1010 |
| 8 | 1000 | 1011 |
| 9 | 1001 | 1100 |

### Invalid BCD Inputs

| Input | Status |
|:---:|---|
| 1010 | Invalid BCD |
| 1011 | Invalid BCD |
| 1100 | Invalid BCD |
| 1101 | Invalid BCD |
| 1110 | Invalid BCD |
| 1111 | Invalid BCD |

These invalid combinations are used as don't-care conditions during Boolean minimization. They are not valid decimal input digits.

### Gate-Level Logic Diagram

The following diagram shows the logic operations used to implement the four output equations. In an actual circuit, common inverted signals such as B', C' and D' can be shared.

```mermaid
flowchart TB
    subgraph WOUT["Output W = A + BC + BD"]
      A["A"] --> W_OR["OR"]
      B["B"] --> W_AND1["AND"]
      C["C"] --> W_AND1
      B --> W_AND2["AND"]
      D["D"] --> W_AND2
      W_AND1 --> W_OR
      W_AND2 --> W_OR
      W_OR --> W["W"]
    end
    subgraph XOUT["Output X = B'(C + D) + BC'D'"]
      B2["B"] --> NB["NOT"]
      C2["C"] --> OR2["OR"]
      D2["D"] --> OR2
      NB --> AND3["AND"]
      OR2 --> AND3
      B3["B"] --> AND4["AND"]
      C3["C"] --> NC["NOT"]
      D3["D"] --> ND["NOT"]
      NC --> AND4
      ND --> AND4
      AND3 --> OR3["OR"]
      AND4 --> OR3
      OR3 --> X["X"]
    end
    subgraph YOUT["Output Y = CD + C'D'"]
      C4["C"] --> AND5["AND"]
      D4["D"] --> AND5
      C5["C"] --> NC2["NOT"]
      D5["D"] --> ND2["NOT"]
      NC2 --> AND6["AND"]
      ND2 --> AND6
      AND5 --> OR4["OR"]
      AND6 --> OR4
      OR4 --> Y["Y"]
    end
    subgraph ZOUT["Output Z = D'"]
      D6["D"] --> NZ["NOT"]
      NZ --> Z["Z"]
    end
```

### Gate Implementation Summary

| Output | Boolean Function | Logic Operations |
|---|---|---|
| W | A + BC + BD | AND, OR |
| X | B'(C + D) + BC'D' | NOT, AND, OR |
| Y | CD + C'D' | NOT, AND, OR |
| Z | D' | NOT |

### Working Principle

1. Apply a valid four-bit BCD input.
2. The logic circuit evaluates the four Boolean expressions.
3. The outputs W, X, Y and Z form the Excess-3 code.
4. Verify the output using the truth table.

### Example

Convert BCD `0101` into Excess-3.

```text
BCD input = 0101
Decimal value = 5

Excess-3 = 5 + 3 = 8
Binary output = 1000
```

Therefore:

```text
0101 (BCD) = 1000 (Excess-3)
```

### 🎬 Animated Demonstration

![Animated BCD to Excess-3 conversion](assets/bcd-to-excess3.gif)

---

# PART D – EXPERIMENT VERIFICATION

## 📊 6. Comparison of All Three Converters

| Feature | Binary to Gray | Gray to Binary | BCD to Excess-3 |
|---|---|---|---|
| Input | Binary | Gray | BCD |
| Output | Gray | Binary | Excess-3 |
| Input bits | 4 | 4 | 4 |
| Output bits | 4 | 4 | 4 |
| Main gates | XOR | XOR | NOT, AND, OR |

## 🔄 7. Overall Experiment Flowchart

```mermaid
flowchart TD
    S(["START"]) --> I["Apply 4-bit input"]
    I --> C{"Select converter"}
    C -->|"Binary to Gray"| BG["XOR adjacent binary bits"]
    C -->|"Gray to Binary"| GB["Perform successive XOR"]
    C -->|"BCD to Excess-3"| EX["Evaluate Boolean functions"]
    BG --> O["Obtain 4-bit output"]
    GB --> O
    EX --> O
    O --> V["Verify using truth table"]
    V --> E(["END"])
```

## 🧪 8. Sample Verification

| Converter | Applied Input | Expected Output |
|---|:---:|:---:|
| Binary to Gray | 1011 | 1110 |
| Gray to Binary | 1110 | 1011 |
| BCD to Excess-3 | 0101 | 1000 |

## 🌍 9. Applications

### Binary to Gray
- Rotary encoders.
- Position measurement systems.
- Reducing errors during multi-bit transitions.

### Gray to Binary
- Encoder decoding.
- Digital measurement systems.
- Position sensing and digital data processing.

### BCD to Excess-3
- Decimal code conversion.
- Digital arithmetic systems.
- Systems that use self-complementing decimal codes.

## 🏁 10. Result

Thus, the Binary-to-Gray, Gray-to-Binary and BCD-to-Excess-3 code converters were designed and studied using logic gates. Their Boolean expressions, truth tables and circuit operations were verified.

*Edit this statement to match the circuits actually constructed and tested in the laboratory.*

## 🎓 11. Learning Outcomes

After completing this experiment, the learner will be able to:

- Understand binary, Gray, BCD and Excess-3 codes.
- Convert binary numbers into Gray code.
- Convert Gray code into binary numbers.
- Understand BCD-to-Excess-3 conversion.
- Derive Boolean expressions for code converters.
- Construct truth tables and logic diagrams.
- Implement combinational circuits using logic gates.

---

**Experiment 03 – Digital Electronics Laboratory**  
*Designed and documented by Hansika*
