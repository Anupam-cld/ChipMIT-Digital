
# 4:1 Multiplexer

## 1. Objective

To design and implement a 4:1 Multiplexer using basic logic gates in Logisim Evolution and verify its functionality using a truth table.

## 2. Theory

A Multiplexer (MUX) is a combinational logic circuit that selects one of several input signals and forwards it to a single output based on the values of the selection lines.

A 4:1 Multiplexer consists of four data inputs (I0, I1, I2 and I3), two selection lines (S0 and S1), and one output (Y).

The combination of the selection lines determines which data input is transmitted to the output.

A 4:1 Multiplexer can be implemented using AND, OR and NOT gates.

## 3. Boolean Expression

$$
Y = I_0\overline{S_1}\overline{S_0}
+ I_1\overline{S_1}S_0
+ I_2S_1\overline{S_0}
+ I_3S_1S_0
$$

## 4. Implementation

Software used: Logisim Evolution

Components used:

- 4 AND gates (three-input)
- 1 OR gate (four-input)
- 2 NOT gates
- 6 input pins
- 1 output pin
- Connecting wires

The NOT gates generate the complements of the selection lines.

Each AND gate combines a data input with the corresponding combination of selection signals.

The outputs of all four AND gates are connected to the OR gate to obtain the final output Y.

## 5. Simulation File

[Logisim Simulation File](MUX.circ)

## 6. Truth Table Verification

| S1 | S0 | Expected Y | Observed Y |
|----|----|------------|------------|
| 0  | 0  | I0         | I0         |
| 0  | 1  | I1         | I1         |
| 1  | 0  | I2         | I2         |
| 1  | 1  | I3         | I3         |

## 7. Design Assumptions

- All inputs and outputs are single-bit.
- S1 is the most significant selection bit.
- S0 is the least significant selection bit.

## 8. Mistakes and Solutions

In simulation take input pins and selection pins as input. Using same concept of making truth table and finding SOP but this time with the
minterms containing a variable output. Finally, using the boolean expression to simulate in Logisim.

## 9. Conclusion

The 4:1 Multiplexer was successfully implemented using AND, OR and NOT gates in Logisim Evolution. The circuit was tested for all four selection-line combinations, and the output correctly followed the corresponding selected data input.

## Status

Completed - Implemented, tested and verified.
