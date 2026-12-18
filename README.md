# Experiment 03 – Code Converter Using Logic Gates


\


\<p align="center">
&#x20; \<strong>DESIGN AND VERIFICATION OF CODE CONVERTERS\</strong>\<br>
&#x20; \<em>Binary to Gray | Gray to Binary | BCD to Excess-3\</em>
\</p>

---

## ✨ Experiment Overview

A code converter is a combinational logic circuit that converts data from one binary code representation into another without changing its numerical value.

This experiment covers three important code converters:

| No. | Converter       | Input        | Output         |
| --- | --------------- | ------------ | -------------- |
| 01  | Binary to Gray  | 4-bit Binary | 4-bit Gray     |
| 02  | Gray to Binary  | 4-bit Gray   | 4-bit Binary   |
| 03  | BCD to Excess-3 | 4-bit BCD    | 4-bit Excess-3 |

## 🎯 1. Aim

To design and verify Binary-to-Gray, Gray-to-Binary and BCD-to-Excess-3 code converter circuits using basic logic gates.

## 🧰 2. Components Required

| Component                 | Purpose                |
| ------------------------- | ---------------------- |
| IC 7486                   | XOR gates              |
| IC 7404                   | NOT gates              |
| IC 7408                   | AND gates              |
| IC 7432                   | OR gates               |
| Digital trainer kit       | Circuit implementation |
| Connecting wires          | Circuit connections    |
| Regulated DC power supply | Power supply           |
| LEDs                      | Output indication      |
| Digital input switches    | Applying binary inputs |

*The exact number of ICs required depends on the final gate implementation and laboratory arrangement.*

---

# PART A – BINARY TO GRAY CODE CONVERTER

## 🔵 3. Binary to Gray Code

### Theory

Gray code is a binary numeral system in which two consecutive numbers differ by only one bit.

It is also called a unit-distance code.

The conversion follows two rules:

1. The most significant bit (MSB) remains unchanged.
2. Every other Gray bit is obtained by XORing two adjacent binary bits.

### Boolean Expressions

Let the binary inputs be B3, B2, B1 and B0.

Let the Gray outputs be G3, G2, G1 and G0.

```text
G3 = B3
G2 = B3 XOR B2
G1 = B2 XOR B1
G0 = B1 XOR B0
```

### Complete Truth Table

| Decimal | Binary Input | Gray Output |
| ------: | :----------: | :---------: |
|       0 |     0000     |     0000    |
|       1 |     0001     |     0001    |
|       2 |     0010     |     0011    |
|       3 |     0011     |     0010    |
|       4 |     0100     |     0110    |
|       5 |     0101     |     0111    |
|       6 |     0110     |     0101    |
|       7 |     0111     |     0100    |
|       8 |     1000     |     1100    |
|       9 |     1001     |     1101    |
|      10 |     1010     |     1111    |
|      11 |     1011     |     1110    |
|      12 |     1100     |     1010    |
|      13 |     1101     |     1011    |
|      14 |     1110     |     1001    |
|      15 |     1111     |     1000    |

### 🔌 Logic Gate Circuit Diagram

```mermaid
flowchart LR
    B3["B3"] --> G3["G3 (Direct)"]
    B3 --> X1(("XOR"))
    B2["B2"] --> X1
    X1 --> G2["G2"]

    B2 --> X2(("XOR"))
    B1["B1"] --> X2
    X2 --> G1["G1"]

    B1 --> X3(("XOR"))
    B0["B0"] --> X3
    X3 --> G0["G0"]

    style X1 fill:#f9a8d4,stroke:#db2777,color:#111
    style X2 fill:#f9a8d4,stroke:#db2777,color:#111
    style X3 fill:#f9a8d4,stroke:#db2777,color:#111
```

**Gate requirement:** Three XOR gates. The MSB is directly connected to the output.

### Working Principle

- B3 is directly connected to G3.
- B3 and B2 are applied to the first XOR gate.
- B2 and B1 are applied to the second XOR gate.
- B1 and B0 are applied to the third XOR gate.
- The four outputs form the equivalent Gray code.

### Example Conversion

Convert binary `1011` into Gray code.

```text
Binary Input = 1011

G3 = 1
G2 = 1 XOR 0 = 1
G1 = 0 XOR 1 = 1
G0 = 1 XOR 1 = 0

Gray Output = 1110
```

### 🎬 Animated Circuit Demonstration

\<p align="center">
&#x20; \<img src="assets/binary-to-gray.gif" width="850" alt="Animated Binary to Gray conversion">
\</p>

---

# PART B – GRAY TO BINARY CODE CONVERTER

## 🟣 4. Gray to Binary Code

### Theory

Gray-to-Binary conversion is the reverse process of Binary-to-Gray conversion.

The conversion follows these rules:

1. The MSB of binary is equal to the MSB of Gray code.
2. Every subsequent binary bit is obtained by XORing the previous binary output with the corresponding Gray input.

### Boolean Expressions

Let the Gray inputs be G3, G2, G1 and G0.

Let the binary outputs be B3, B2, B1 and B0.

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
| ------: | :--------: | :-----------: |
|       0 |    0000    |      0000     |
|       1 |    0001    |      0001     |
|       2 |    0011    |      0010     |
|       3 |    0010    |      0011     |
|       4 |    0110    |      0100     |
|       5 |    0111    |      0101     |
|       6 |    0101    |      0110     |
|       7 |    0100    |      0111     |
|       8 |    1100    |      1000     |
|       9 |    1101    |      1001     |
|      10 |    1111    |      1010     |
|      11 |    1110    |      1011     |
|      12 |    1010    |      1100     |
|      13 |    1011    |      1101     |
|      14 |    1001    |      1110     |
|      15 |    1000    |      1111     |

### 🔌 Logic Gate Circuit Diagram

```mermaid
flowchart LR
    G3["G3"] --> B3["B3 (Direct)"]
    G3 --> X1(("XOR"))
    G2["G2"] --> X1
    X1 --> B2["B2"]

    B2 --> X2(("XOR"))
    G1["G1"] --> X2
    X2 --> B1["B1"]

    B1 --> X3(("XOR"))
    G0["G0"] --> X3
    X3 --> B0["B0"]

    style X1 fill:#c4b5fd,stroke:#7c3aed,color:#111
    style X2 fill:#c4b5fd,stroke:#7c3aed,color:#111
    style X3 fill:#c4b5fd,stroke:#7c3aed,color:#111
```

**Gate requirement:** Three XOR gates. The MSB is directly connected to the output.

### Working Principle

- G3 is directly connected to B3.
- B3 and G2 are XORed to obtain B2.
- B2 and G1 are XORed to obtain B1.
- B1 and G0 are XORed to obtain B0.
- The resulting four bits represent the original binary number.

### Example Conversion

Convert Gray code `1110` into binary.

```text
Gray Input = 1110

B3 = 1
B2 = 1 XOR 1 = 0
B1 = 0 XOR 1 = 1
B0 = 1 XOR 0 = 1

Binary Output = 1011
```

### 🎬 Animated Circuit Demonstration

\<p align="center">
&#x20; \<img src="assets/gray-to-binary.gif" width="850" alt="Animated Gray to Binary conversion">
\</p>

---

# PART C – BCD TO EXCESS-3 CODE CONVERTER

## 🟠 5. BCD to Excess-3 Code

### Theory

BCD stands for Binary Coded Decimal. Each decimal digit is represented using four binary bits.

Excess-3 is a non-weighted, self-complementing code. It is obtained by adding binary `0011` (decimal 3) to the corresponding BCD digit.

```text
Excess-3 = BCD + 0011
```

Only BCD inputs from `0000` to `1001` are valid decimal digits.

### Boolean Expressions

Let the BCD inputs be A, B, C and D.

Let the Excess-3 outputs be W, X, Y and Z.

Using Boolean minimization with invalid BCD combinations `1010` to `1111` treated as don't-care conditions:

```text
W = A + BC + BD

X = B'(C + D) + BC'D'

Y = CD + C'D'

Z = D'
```

Here:

- `'` represents NOT.
- `+` represents OR.
- Adjacent variables represent AND.

### Complete Truth Table

| Decimal | BCD Input | Excess-3 Output |
| ------: | :-------: | :-------------: |
|       0 |    0000   |       0011      |
|       1 |    0001   |       0100      |
|       2 |    0010   |       0101      |
|       3 |    0011   |       0110      |
|       4 |    0100   |       0111      |
|       5 |    0101   |       1000      |
|       6 |    0110   |       1001      |
|       7 |    0111   |       1010      |
|       8 |    1000   |       1011      |
|       9 |    1001   |       1100      |

### Invalid BCD Inputs

| Input | Status  |
| :---: | ------- |
|  1010 | Invalid |
|  1011 | Invalid |
|  1100 | Invalid |
|  1101 | Invalid |
|  1110 | Invalid |
|  1111 | Invalid |

These combinations are not valid decimal digits. They are treated as don't-care conditions only during Boolean simplification.

### 🔌 Gate-Level Logic Circuit Diagram

The following diagram represents the individual Boolean functions. Each AND, OR and NOT block corresponds to the indicated logic operation.

```mermaid
flowchart TB
    A["A"] --> W1["OR"]
    B["B"] --> W2["AND"]
    C["C"] --> W2
    B --> W3["AND"]
    D["D"] --> W3
    W2 --> W1
    W3 --> W1
    W1 --> WO["W"]

    B --> BN["NOT"]
    C --> X1["OR"]
    D --> X1
    BN --> X2["AND"]
    X1 --> X2

    C --> CN["NOT"]
    D --> DN["NOT"]
    B --> X3["AND"]
    CN --> X3
    DN --> X3
    X2 --> X4["OR"]
    X3 --> X4
    X4 --> XO["X"]

    C --> Y1["AND"]
    D --> Y1
    CN --> Y2["AND"]
    DN --> Y2
    Y1 --> Y3["OR"]
    Y2 --> Y3
    Y3 --> YO["Y"]

    D --> ZN["NOT"]
    ZN --> ZO["Z"]

    style WO fill:#86efac,stroke:#16a34a,color:#111
    style XO fill:#86efac,stroke:#16a34a,color:#111
    style YO fill:#86efac,stroke:#16a34a,color:#111
    style ZO fill:#86efac,stroke:#16a34a,color:#111
```

### Gate Implementation Summary

| Output | Boolean Function  | Required Operations |
| ------ | ----------------- | ------------------- |
| W      | A + BC + BD       | AND, OR             |
| X      | B'(C + D) + BC'D' | NOT, AND, OR        |
| Y      | CD + C'D'         | NOT, AND, OR        |
| Z      | D'                | NOT                 |

*The actual gate count depends on sharing common inverted signals and intermediate terms.*

### Working Principle

1. Apply the four-bit BCD input.
2. The circuit evaluates the Boolean functions.
3. The corresponding logic gates generate W, X, Y and Z.
4. The output represents the BCD digit increased by 3.
5. Compare the output with the Excess-3 truth table.

### Example Conversion

Convert BCD `0101` into Excess-3.

```text
BCD Input      = 0101
Decimal Value  = 5

Excess-3       = 5 + 3
               = 8

Binary Output  = 1000
```

Therefore:

```text
0101 (BCD) = 1000 (Excess-3)
```

### 🎬 Animated Circuit Demonstration

\<p align="center">
&#x20; \<img src="assets/bcd-to-excess3.gif" width="850" alt="Animated BCD to Excess-3 conversion">
\</p>

---

# PART D – EXPERIMENT VERIFICATION

## 📊 6. Comparison of All Three Converters

| Feature      | Binary to Gray     | Gray to Binary       | BCD to Excess-3         |
| ------------ | ------------------ | -------------------- | ----------------------- |
| Input        | Binary             | Gray                 | BCD                     |
| Output       | Gray               | Binary               | Excess-3                |
| Input bits   | 4                  | 4                    | 4                       |
| Output bits  | 4                  | 4                    | 4                       |
| Main gates   | XOR                | XOR                  | NOT, AND, OR            |
| Main purpose | Reduce bit changes | Recover binary value | Decimal code conversion |

## 🔄 7. Overall Experiment Flowchart

```mermaid
flowchart TD
    S(["START"]) --> I["Apply 4-bit Input"]
    I --> C{"Select Converter"}
    C -->|"Binary to Gray"| BG["XOR Adjacent Binary Bits"]
    C -->|"Gray to Binary"| GB["Perform Successive XOR"]
    C -->|"BCD to Excess-3"| EX["Evaluate Boolean Functions"]
    BG --> O["Obtain 4-bit Output"]
    GB --> O
    EX --> O
    O --> V["Verify Using Truth Table"]
    V --> E(["END"])

    style S fill:#86efac,stroke:#16a34a,color:#111
    style E fill:#86efac,stroke:#16a34a,color:#111
    style C fill:#fde68a,stroke:#d97706,color:#111
```

## 🧪 8. Sample Verification

| Converter       | Applied Input | Expected Output |
| --------------- | :-----------: | :-------------: |
| Binary to Gray  |      1011     |       1110      |
| Gray to Binary  |      1110     |       1011      |
| BCD to Excess-3 |      0101     |       1000      |

## 🌍 9. Applications

### Binary to Gray

- Rotary encoders.
- Position measurement systems.
- Digital communication.
- Reducing transition errors in digital systems.

### Gray to Binary

- Encoder decoding.
- Digital measurement systems.
- Position sensing.
- Digital data processing.

### BCD to Excess-3

- Decimal arithmetic circuits.
- Digital systems using self-complementing codes.
- Decimal code conversion.
- Digital computing applications.

## 🏁 10. Result

Thus, the Binary-to-Gray, Gray-to-Binary and BCD-to-Excess-3 code converters were designed and studied using logic gates. Their Boolean expressions, truth tables and circuit operations were verified.

*Update the result to reflect the circuits actually constructed and tested in the laboratory.*

## 🎓 11. Learning Outcomes

After completing this experiment, the learner will be able to:

- Understand binary, Gray, BCD and Excess-3 codes.
- Convert binary numbers into Gray code.
- Convert Gray code into binary numbers.
- Understand the working of BCD-to-Excess-3 conversion.
- Derive Boolean expressions for code converters.
- Construct truth tables.
- Implement combinational circuits using logic gates.
- Identify practical applications of code converters.

---

\<p align="center">   \<strong>EXPERIMENT 03 – COMPLETED\</strong>\<br>   Digital Electronics Laboratory\<br>   \<em>Designed and documented by Hansika\</em> \</p>

\<p align="center">   ![Digital Electronics]\([https://img.shields.io/badge/Made%20with-Logic%20Gates-ec4899?style=flat-square](https://img.shields.io/badge/Made%20with-Logic%20Gates-ec4899?style=flat-square))   ![GitHub]\([https://img.shields.io/badge/Documentation-GitHub%20README-181717?style=flat-square](https://img.shields.io/badge/Documentation-GitHub%20README-181717?style=flat-square)) \</p>
