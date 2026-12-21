# XOR Using NAND Gates

## Objective

To implement an XOR gate using only NAND gates
and verify its functionality using Logisim Evolution.

## Theory

NAND is a universal logic gate. An XOR gate
can be constructed using four NAND gates.

The XOR gate produces a HIGH output when
its two inputs are different. It is also an ODD 1s detector.

## Implementation

- Software: Logisim Evolution
- Number of NAND gates: 9
- Number of inputs: 2
- Number of outputs: 1
           OR
- Number of NAND gates: 4
- Number of inputs: 2
- Number of outputs: 1

## Circuit Diagrams

[Logisim Simulation File](circuit1.circ)
               OR
[Logisim Simulation File](circuit2.circ)


## Truth Table

| A | B | Expected Output | Observed Output |
|---|---|-----------------|-----------------|
| 0 | 0 | 0               | 0               |
| 0 | 1 | 1               | 1               |
| 1 | 0 | 1               | 1               |
| 1 | 1 | 0               | 0               |

## Design Assumptions

- All signals are single-bit.
- All NAND gates have two inputs.

## Mistakes and Solutions

No mistake in implementation, but surely inefficient design made in terms of cost, power consumption, delay and area.

## Learning Outcomes

What I learnt through this task is that: 
1) Not only arriving at solution is important, but also designing efficient chips using 
already known techniques like boolean alegbra, K-MAPS, truth tables and designing in software simulations like Logisim before implementing
are important. 

## Conclusion

XOR gate was successfully implemented on Logisim evolution simulator and verified.

## Status

Completed.
