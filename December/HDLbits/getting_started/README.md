
# HDLBits - Getting Started

## 1. Theory

Verilog is a Hardware Description Language (HDL) used to describe the structure and behaviour of digital electronic circuits.

Unlike conventional programming languages, Verilog describes hardware components, signals, logical operations and their interconnections.

A module represents a hardware block that can consist of input ports, output ports, internal signals and logical operations.

Continuous assignment statements are used to describe connections and logical relationships between signals.

## 2. Verilog Syntax

| Keyword / Syntax | Description |
|------------------|-------------|
| module | Begins the definition of a hardware block or circuit. |
| top_module | Module name required by HDLBits for these exercises. |
| endmodule | Marks the end of the module definition.(the circuit) |
| input | Declares an input port through which a signal enters the module. |
| output | Declares an output port through which a signal leaves the module. |
| assign | Continuously drives a signal with the value of an expression. |
| 1'b1 | Represents a one-bit binary constant of value 1. |
| 1'b0 | Represents a one-bit binary constant of value 0. |
| ; | Terminates a Verilog statement. |
| // | Represents a single-line comment. |

### Binary Number Representation

The general format for a sized numerical constant in Verilog is:

`<bit_width>'<base><value>`

For example, in `1'b1`:

- The first 1 represents the bit width.
- The apostrophe separates the bit width from the base.
- b represents the binary number system.
- The final 1 represents the numerical value.

## 3. Implementation

Platform used: HDLBits

Hardware Description Language: Verilog

### Exercise 1 - Getting Started

[Problem Statement](https://hdlbits.01xz.net/wiki/Step_one)

#### Description

To implement a circuit with no input ports and a single output port that continuously produces logic HIGH (1).

#### Verilog Code

```verilog
module top_module (output one);

    assign one = 1'b1;

endmodule
```

#### Explanation

- The module declaration defines a hardware block named top_module.
- The output keyword declares a single-bit output port named one.
- The assign statement continuously drives the output with a binary value of 1.
- The endmodule keyword terminates the module definition.

### Exercise 2 - Output Zero

[Problem Statement](https://hdlbits.01xz.net/wiki/Zero)

#### Description

To implement a circuit with no input ports and a single output port that continuously produces logic LOW (0).

#### Verilog Code

```verilog
module top_module (output zero);

    assign zero = 0;

endmodule
```

#### Explanation

- The output keyword declares a single-bit output port named zero.
- The assign statement continuously drives the output with a numerical value of 0.
- The output remains at logic LOW.

### Observation - Sized and Unsized Constants

While implementing Exercise 2, I observed that directly assigning the value 0 instead of explicitly writing 1'b0 also produced a successful simulation result.

Both of the following statements are valid:

```verilog
assign zero = 0;
```

```verilog
assign zero = 1'b0;
```

However, there is a difference in their numerical representation and bit width.

| Parameter | 0 | 1'b0 |
|-----------|---|------|
| Number representation | Decimal | Binary |
| Bit width | Implicit, at least 32 bits | Explicitly 1 bit |
| Constant type | Unsized | Sized |
| Numerical value | 0 | 0 |

Since the output port is single-bit, the higher-order bits of the unsized constant are discarded during assignment.

Therefore, both statements produce the same output in this exercise.

Explicitly specifying the bit width is generally preferable in hardware design because it makes the design intention clear and helps prevent unintended bit-width mismatches.

## 4. Simulation and Verification

The Verilog modules were compiled and simulated using the HDLBits platform.

| Exercise | Expected Output | Observed Output |
|----------|-----------------|-----------------|
| Getting Started | 1 | 1 |
| Output Zero | 0 | 0 |

Both exercises successfully passed the automated simulation tests provided by HDLBits.

## 5. Design Assumptions

- Both output ports are single-bit.
- Neither circuit requires an input signal.
- The outputs are continuously driven by constant numerical values.

## 6. Mistakes and Solutions

No compilation or simulation errors were encountered during these exercises.

A doubt regarding the difference between sized and unsized numerical constants was resolved by understanding bit-width representation and truncation in Verilog.

## 7. Conclusion

Both Getting Started exercises were successfully implemented and verified using HDLBits.

Through these exercises, I developed an understanding of basic Verilog module structure, output port declarations, continuous assignment statements and binary constant representation.

I also understood the difference between sized and unsized numerical constants and the importance of explicitly specifying bit widths in digital hardware design.

## Status

Completed - Implemented, simulated and verified.

