
# Half Adder

## 1. Objective

To design and implement a Half Adder using basic logic gates in Logisim Evolution and verify its functionality using a truth table.

## 2. Theory

A Half Adder is a combinational logic circuit that performs the addition of two single-bit binary numbers.

It consists of two inputs, A and B, and two outputs, Sum (S) and Carry (C).

The Sum is obtained using an XOR gate, whereas the Carry is obtained using an AND gate.

## 3. Boolean Expressions

Sum:

$$
S = A \oplus B
$$

Carry:

$$
C = AB
$$

## 4. Implementation

Software used: Logisim Evolution

Components used:

- 1 XOR gate
- 1 AND gate
- 2 input pins
- 2 output pins
- Connecting wires

Both inputs A and B are connected to the XOR and AND gates to obtain the Sum and Carry outputs respectively.

## 5. Circuit Diagram

[Logisim Simulation File](half_adder.circ)

## 6. Truth Table Verification

| A | B | Expected S | Observed S | Expected C | Observed C |
|---|---|------------|------------|------------|------------|
| 0 | 0 | 0          | 0          | 0          | 0          |
| 0 | 1 | 1          | 1          | 0          | 0          |
| 1 | 0 | 1          | 1          | 0          | 0          |
| 1 | 1 | 0          | 0          | 1          | 1          |

## 7. Design Assumptions

- All inputs and outputs are single-bit.
- All logic gates have two inputs.

## 8. Mistakes and Solutions

Using the truth table, the SOP form was first found and then appropriate gates were used to simulate the half adder on Logisim.

## 9. Conclusion

The Half Adder was successfully implemented using an XOR gate and an AND gate in Logisim Evolution. The circuit was tested for all four possible input combinations, and the observed Sum and Carry outputs matched the expected truth table.

## Status

Completed - Implemented, tested and verified.
