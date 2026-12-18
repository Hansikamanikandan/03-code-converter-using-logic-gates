# Experiment 03 – Code Converter Using Logic Gates

\<p align="center">   \<img src="[https://img.shields.io/badge/EXPERIMENT-03-ec4899?style=for-the-badge](https://img.shields.io/badge/EXPERIMENT-03-ec4899?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/DOMAIN-Digital%20Electronics-blue?style=for-the-badge](https://img.shields.io/badge/DOMAIN-Digital%20Electronics-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/IMPLEMENTATION-Logic%20Gates-success?style=for-the-badge](https://img.shields.io/badge/IMPLEMENTATION-Logic%20Gates-success?style=for-the-badge)" /> \</p>

\<p align="center">   \<b>Design and Verification of Binary and BCD Code Converters\</b>   \<br/>   Binary to Gray | Gray to Binary | BCD to Excess-3 \</p>

---

## 1. Aim

To design and verify code converter circuits using basic logic gates for the following conversions:

1. Binary to Gray Code
2. Gray Code to Binary
3. BCD to Excess-3 Code

## 2. Experiment Description

A code converter is a combinational logic circuit that converts information from one binary code representation into another.

Different digital systems use different binary codes to represent numerical information. Code converters are used to translate one representation into another without changing the actual numerical value.

This experiment covers three code conversion techniques:

- Binary to Gray Code conversion
- Gray Code to Binary conversion
- BCD to Excess-3 Code conversion

The circuits are designed using Boolean expressions and implemented using appropriate logic gates.

## 3. Components Required

| Component                 | Purpose                |
| ------------------------- | ---------------------- |
| IC 7486                   | XOR gates              |
| IC 7404                   | NOT gates              |
| IC 7408                   | AND gates              |
| IC 7432                   | OR gates               |
| Digital trainer kit       | Circuit implementation |
| Connecting wires          | Connections            |
| Regulated DC power supply | Power supply           |
| LEDs                      | Output indication      |

*The exact IC requirements depend on the simplified Boolean expressions and the laboratory implementation.*

---

# PART A – BINARY TO GRAY CODE CONVERTER

## 4. Binary to Gray Code Converter

### Aim

To design and verify a 4-bit Binary-to-Gray code converter using XOR gates.

### Theory

Gray code is a binary numeral system in which two successive values differ in only one bit.

It is also known as a unit-distance code.

In Binary-to-Gray conversion:

- The most significant bit (MSB) remains unchanged.
- Each remaining Gray bit is obtained by XORing two adjacent binary bits.

### Boolean Expressions

Let the binary inputs be B3, B2, B1 and B0.

Let the Gray outputs be G3, G2, G1 and G0.

[
G_3=B_3
]

[
G_2=B_3\oplus B_2
]

[
G_1=B_2\oplus B_1
]

[
G_0=B_1\oplus B_0
]

### Truth Table

| Binary Input | Gray Output |
| ------------ | ----------- |
| 0000         | 0000        |
| 0001         | 0001        |
| 0010         | 0011        |
| 0011         | 0010        |
| 0100         | 0110        |
| 0101         | 0111        |
| 0110         | 0101        |
| 0111         | 0100        |
| 1000         | 1100        |
| 1001         | 1101        |
| 1010         | 1111        |
| 1011         | 1110        |
| 1100         | 1010        |
| 1101         | 1011        |
| 1110         | 1001        |
| 1111         | 1000        |

### Logical Circuit Diagram

```text
 B3 ───────────────────────────────► G3

 B3 ──────┐
          XOR ─────────────────────► G2
 B2 ──────┘

 B2 ──────┐
          XOR ─────────────────────► G1
 B1 ──────┘

 B1 ──────┐
          XOR ─────────────────────► G0
 B0 ──────┘
```

### Working Principle

1. The MSB is directly connected to the Gray output.
2. XOR operation is performed between B3 and B2.
3. XOR operation is performed between B2 and B1.
4. XOR operation is performed between B1 and B0.
5. The resulting outputs form the Gray code.

### Example

Convert binary 1011 into Gray code.

```text
Binary = 1011

G3 = 1
G2 = 1 XOR 0 = 1
G1 = 0 XOR 1 = 1
G0 = 1 XOR 1 = 0

Gray = 1110
```

### Animation – Binary to Gray Conversion



---

# PART B – GRAY TO BINARY CODE CONVERTER

## 5. Gray to Binary Code Converter

### Aim

To design and verify a 4-bit Gray-to-Binary code converter using XOR gates.

### Theory

Gray-to-Binary conversion is the reverse process of Binary-to-Gray conversion.

The most significant binary bit is the same as the most significant Gray bit.

Each subsequent binary bit is obtained by XORing the previous binary bit with the corresponding Gray bit.

### Boolean Expressions

Let the Gray inputs be G3, G2, G1 and G0.

Let the binary outputs be B3, B2, B1 and B0.

[
B_3=G_3
]

[
B_2=B_3\oplus G_2
]

[
B_1=B_2\oplus G_1
]

[
B_0=B_1\oplus G_0
]

Expanded expressions:

[
B_2=G_3\oplus G_2
]

[
B_1=G_3\oplus G_2\oplus G_1
]

[
B_0=G_3\oplus G_2\oplus G_1\oplus G_0
]

### Truth Table

| Gray Input | Binary Output |
| ---------- | ------------- |
| 0000       | 0000          |
| 0001       | 0001          |
| 0011       | 0010          |
| 0010       | 0011          |
| 0110       | 0100          |
| 0111       | 0101          |
| 0101       | 0110          |
| 0100       | 0111          |
| 1100       | 1000          |
| 1101       | 1001          |
| 1111       | 1010          |
| 1110       | 1011          |
| 1010       | 1100          |
| 1011       | 1101          |
| 1001       | 1110          |
| 1000       | 1111          |

### Logical Circuit Diagram

```text
 G3 ───────────────────────────────► B3

 G3 ──────┐
          XOR ─────────────────────► B2
 G2 ──────┘

 B2 ──────┐
          XOR ─────────────────────► B1
 G1 ──────┘

 B1 ──────┐
          XOR ─────────────────────► B0
 G0 ──────┘
```

### Working Principle

1. The MSB of Gray code is directly connected to the MSB of binary.
2. The first XOR operation generates B2.
3. The next XOR operation combines B2 and G1 to generate B1.
4. The final XOR operation combines B1 and G0 to generate B0.
5. The resulting outputs represent the original binary number.

### Example

Convert Gray code 1110 into binary.

```text
Gray = 1110

B3 = 1
B2 = 1 XOR 1 = 0
B1 = 0 XOR 1 = 1
B0 = 1 XOR 0 = 1

Binary = 1011
```

### Animation – Gray to Binary Conversion



---

# PART C – BCD TO EXCESS-3 CODE CONVERTER

## 6. BCD to Excess-3 Code Converter

### Aim

To design and verify a BCD-to-Excess-3 code converter using logic gates.

### Theory

BCD (Binary Coded Decimal) represents each decimal digit using a 4-bit binary code.

Excess-3 is a non-weighted self-complementing code obtained by adding 3 (0011) to the corresponding BCD digit.

Therefore:

[
Excess\text{-}3=BCD+0011
]

### Boolean Expressions

Let the BCD input be A, B, C and D.

Let the Excess-3 output be W, X, Y and Z.

The valid input range is 0000 to 1001.

The conversion table is used to derive the simplified Boolean expressions.

Using K-map minimization with invalid BCD combinations 1010 to 1111 treated as don't-care conditions, one valid minimized implementation is:

[
W=A+BC+BD
]

[
X=\overline{B}(C+D)+B\overline{C}\overline{D}
]

[
Y=CD+\overline{C}\overline{D}
]

[
Z=\overline{D}
]

### Truth Table

| Decimal | BCD Input | Excess-3 Output |
| ------- | --------- | --------------- |
| 0       | 0000      | 0011            |
| 1       | 0001      | 0100            |
| 2       | 0010      | 0101            |
| 3       | 0011      | 0110            |
| 4       | 0100      | 0111            |
| 5       | 0101      | 1000            |
| 6       | 0110      | 1001            |
| 7       | 0111      | 1010            |
| 8       | 1000      | 1011            |
| 9       | 1001      | 1100            |

### Invalid BCD Inputs

BCD inputs from 1010 to 1111 are invalid decimal digit representations.

They may be treated as don't-care conditions during Boolean simplification, but they are not valid decimal inputs to the converter.

### Logical Circuit Diagram

The following diagram shows the gate-level structure corresponding to the simplified expressions.

```text
                 ┌───────────────┐
 A ─────────────►│               │
 B ─────────────►│ W = A + BC+BD │────────► W
 C ─────────────►│               │
 D ─────────────►│               │
                 └───────────────┘

                 ┌────────────────────────┐
 B,C,D ─────────►│ X = B'(C+D)            │
                 │     + BC'D'            │────────► X
                 └────────────────────────┘

                 ┌────────────────────────┐
 C,D ───────────►│ Y = CD + C'D'          │────────► Y
                 └────────────────────────┘

 D ─────────────► NOT ────────────────────► Z
```

*The diagram is a Boolean-function block representation. The individual NOT, AND and OR gates should be connected according to the equations when drawing the physical circuit.*

### Working Principle

1. Four BCD input bits are applied to the converter.
2. The circuit performs the required Boolean operations.
3. The output represents the corresponding decimal digit plus 3.
4. Four output bits form the Excess-3 code.

### Example

Convert BCD 0101 into Excess-3.

```text
BCD        = 0101
Excess-3   = 0011
             ----
             1000
```

Therefore:

[
0101\_{BCD}=1000\_{XS-3}
]

### Animation – BCD to Excess-3 Conversion



---

# PART D – COMPARISON AND VERIFICATION

## 7. Comparison of Code Converters

| Converter       | Input Code | Output Code | Main Logic   |
| --------------- | ---------- | ----------- | ------------ |
| Binary to Gray  | Binary     | Gray        | XOR          |
| Gray to Binary  | Gray       | Binary      | XOR          |
| BCD to Excess-3 | BCD        | Excess-3    | NOT, AND, OR |

## 8. Overall Conversion Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Apply Input Code]
    B --> C{Select Converter}
    C -->|Binary to Gray| D[XOR Adjacent Binary Bits]
    C -->|Gray to Binary| E[Successive XOR Operations]
    C -->|BCD to Excess-3| F[Add 0011 to BCD Digit]
    D --> G[Generate Output Code]
    E --> G
    F --> G
    G --> H[Verify Conversion Table]
    H --> I([End])
```

## 9. Applications

### Binary to Gray Code

- Rotary and position encoders
- Digital communication
- Reducing transition errors
- Analog-to-digital conversion systems

### Gray to Binary Code

- Digital measurement systems
- Encoder decoding
- Position sensing
- Digital processing systems

### BCD to Excess-3 Code

- Decimal arithmetic circuits
- Digital systems using self-complementing codes
- Decimal code conversion
- Digital computing applications

## 10. Result

Thus, Binary-to-Gray, Gray-to-Binary and BCD-to-Excess-3 code converters were studied and designed using logic gates. Their Boolean expressions, truth tables and logical circuit operations were verified.

*Update this statement according to the actual circuits constructed and tested in the laboratory.*

## 11. Learning Outcomes

After completing this experiment, the learner will be able to:

- Understand different binary code representations.
- Convert binary numbers into Gray code.
- Convert Gray code into binary numbers.
- Understand BCD and Excess-3 representations.
- Derive Boolean expressions for code converters.
- Construct truth tables for different code conversions.
- Implement code converters using logic gates.
- Understand the applications of code converters in digital systems.

---

\<p align="center">
&#x20; \<b>EXPERIMENT 03\</b>
&#x20; \<br/>
&#x20; Digital Electronics Laboratory
&#x20; \<br/>
&#x20; \<i>Designed and documented by Hansika\</i>
\</p>
