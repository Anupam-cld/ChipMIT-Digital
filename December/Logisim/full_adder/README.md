
# Full Adder

## 1. Objective

To design and implement a Full Adder using basic logic gates in Logisim Evolution and verify its functionality using a truth table.

## 2. Theory

A Full Adder is a combinational logic circuit that performs the addition of three single-bit binary inputs.

It consists of two binary inputs, A and B, and a carry input (Cin).

It produces two outputs, Sum (S) and Carry Output (Cout).

Unlike a Half Adder, a Full Adder can accommodate a carry input from a previous stage of binary addition.

A Full Adder can be implemented using two Half Adders and an OR gate.

## 3. Boolean Expressions

Sum:

$$
S = A \oplus B \oplus C_{in}
$$

Carry Output:

$$
C_{out} = AB + AC_{in} + BC_{in}
$$

Alternatively,

$$
C_{out} = BC_{in} + A(B \oplus C_{in})
$$

## 4. Implementation

Software used: Logisim Evolution

Components used:

- 2 XOR gates
- 2 AND gates
- 1 OR gate
- 3 input pins
- 2 output pins
- Connecting wires

The first XOR gate calculates the intermediate Sum of inputs B and Cin.

The second XOR gate combines the intermediate Sum with A to obtain the final Sum.

The AND gates generate the intermediate Carry outputs, which are combined using an OR gate to obtain Cout.

## 5. Circuit Diagram

[Logisim Simulation File](full_adder.circ)

## 6. Truth Table Verification

| A | B | Cin | Expected S | Observed S | Expected Cout | Observed Cout |
|---|---|-----|------------|------------|---------------|---------------|
| 0 | 0 | 0   | 0          | 0          | 0             | 0             |
| 0 | 0 | 1   | 1          | 1          | 0             | 0             |
| 0 | 1 | 0   | 1          | 1          | 0             | 0             |
| 0 | 1 | 1   | 0          | 0          | 1             | 1             |
| 1 | 0 | 0   | 1          | 1          | 0             | 0             |
| 1 | 0 | 1   | 0          | 0          | 1             | 1             |
| 1 | 1 | 0   | 0          | 0          | 1             | 1             |
| 1 | 1 | 1   | 1          | 1          | 1             | 1             |

## 7. Design Assumptions

- All inputs and outputs are single-bit.
- All logic gates have two inputs.

## 8. Mistakes and Solutions

Using the truth table of the full adder and some boolean algebra rules, we can find the minimal SOP form to implement the full adder in
logisim simulator.

## 9. Conclusion

The Full Adder was successfully implemented using two XOR gates, two AND gates and one OR gate in Logisim Evolution. The circuit was tested for all eight possible input combinations, and the observed Sum and Carry outputs matched the expected truth table.

## Status

Completed - Implemented, tested and verified.
