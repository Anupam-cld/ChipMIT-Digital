
# HDLBits - Modules: Hierarchy

## 1. Theory

Module hierarchy is a hardware design approach in which smaller reusable modules are interconnected to construct larger digital circuits.

A module defines hardware functionality, whereas an instance represents a particular occurrence of that module within another module.

Module instantiation establishes connections between the ports of the instantiated module and the signals of the parent module.

## 2. Verilog Syntax

| Syntax              | Description                         |
|---------------------|-------------------------------------|
| Module name         | Identifies the predefined module.   |
| Instance name       | Identifies a particular instance.   |
| `.port(signal)`     | Named port connection.              |
| `always @(*)`       | Combinational procedural block.     |
| `reg`               | Procedurally assigned variable.     |
| `case`              | Selects between multiple cases.     |
| `endcase`           | Terminates a case statement.        |
| `default`           | Handles unmatched case values.      |
| `? :`               | Conditional operator.               |

## 3. Implementation

Platform used: HDLBits

Hardware Description Language: Verilog

### Exercise 20 - Modules

[Problem Statement](https://hdlbits.01xz.net/wiki/Module)

#### Verilog Code

```verilog
module top_module (
    input a,
    input b,
    output out
);

    mod_a instance1(a, b, out);

endmodule
```

#### Concepts Learned

- Module instantiation allows predefined hardware to be reused.
- The instance name identifies a particular copy of the module and is not the name of the outer module.
- Module ports can be connected directly to signals belonging to the parent module.
- The internal functionality of a predefined module need not be implemented again.

### Exercise 21 - Connecting Ports by Position

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_pos)

#### Verilog Code

```verilog
module top_module (
    input a, b, c, d,
    output out1, out2
);

    mod_a instance1(out1, out2, a, b, c, d);

endmodule
```

#### Concepts Learned

Positional port connections must follow the exact declaration order of the instantiated module.

If output ports are declared before input ports in the predefined module, the corresponding output signals must also appear first during positional instantiation.

The declaration order of the parent module does not determine the connection order.

### Exercise 22 - Connecting Ports by Name

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_name)

#### Verilog Code

```verilog
module top_module (
    input a, b, c, d,
    output out1, out2
);

    mod_a instance1(
        .out1(out1),
        .out2(out2),
        .in1(a),
        .in2(b),
        .in3(c),
        .in4(d)
    );

endmodule
```

#### Concepts Learned

Named port connections explicitly associate an inner module port with a parent module signal.

The identifier following the dot belongs to the instantiated module, whereas the signal inside the parentheses belongs to the parent module.

| Parameter       | By Position | By Name      |
|-----------------|-------------|--------------|
| Order matters   | Yes         | No           |
| Port names used | No          | Yes          |
| Readability     | Lower       | Higher       |

Named connections are particularly useful in larger hardware designs.

### Exercise 23 - Three Modules

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_shift)

#### Verilog Code

```verilog
module top_module (
    input clk,
    input d,
    output q
);

    wire w1, w2;

    my_dff dff1(clk, d, w1);
    my_dff dff2(clk, w1, w2);
    my_dff dff3(clk, w2, q);

endmodule
```

#### Concepts Learned

A D flip-flop captures its input at the active clock edge and retains its value until the next active edge.

Three D flip-flops connected in series form a three-stage shift register.

Each module instance has a unique instance name.

The output port of one instance can directly drive an intermediate wire connected to the input of another instance.

Additional continuous assignments are not required because module instantiation establishes the specified connections.

All three flip-flops receive the same clock signal.

### Exercise 24 - Modules and Vectors

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_shift8)

#### Verilog Code

```verilog
module top_module (
    input clk,
    input [7:0] d,
    input [1:0] sel,
    output reg [7:0] q
);

    wire [7:0] w1, w2, w3;

    my_dff8 dff1(clk, d, w1);
    my_dff8 dff2(clk, w1, w2);
    my_dff8 dff3(clk, w2, w3);

    always @(*) begin
        case (sel)
            2'b00: q = d;
            2'b01: q = w1;
            2'b10: q = w2;
            2'b11: q = w3;
            default: q = 8'b0;
        endcase
    end

endmodule
```

#### Multiplexer Selection

| sel | Selected Signal |
|-----|-----------------|
| 00  | d               |
| 01  | w1              |
| 10  | w2              |
| 11  | w3              |

#### Concepts Learned

**Always Block**

The always block describes procedural hardware behaviour.

The sensitivity list @(*) automatically includes relevant signals read by the combinational block.

The block is evaluated when these signals change.

**Procedural Assignment**

The output q is declared as reg because it is assigned within a procedural block.

Declaring reg does not necessarily create physical memory.

The multiplexer remains a combinational circuit.

Since q is already the output port of top_module, no additional assign statement is required.

**Case and Default**

The case statement selects an operation according to the value of sel.

The default case is selected when none of the specified cases match.

It does not indicate that the system is switched off.

Verilog supports four-state logic.

| State | Meaning        |
|-------|----------------|
| 0     | Logic LOW      |
| 1     | Logic HIGH     |
| x     | Unknown        |
| z     | High impedance |

Providing an output assignment in every possible branch helps prevent unintended latch inference.

**Procedural Blocks and Module Instantiation**

An always block describes behaviour within the current module.

Module instantiation incorporates hardware defined in another module.

An always block is not a separate module and does not require instantiation.

### Exercise 25 - Adder 1

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_add)

#### Verilog Code

```verilog
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

    wire carry;

    add16 low(a[15:0], b[15:0], 1'b0, sum[15:0], carry);
    add16 high(a[31:16], b[31:16], carry, sum[31:16], );

endmodule
```

#### Concepts Learned

Two sixteen-bit adders can be cascaded to construct a thirty-two-bit adder.

The carry output of the lower adder becomes the carry input of the upper adder.

The carry signal requires only one bit.

Module outputs can directly drive different portions of an output vector.

Unused output ports can be intentionally left unconnected.

If separate intermediate sum wires are used, their values must be explicitly concatenated and assigned to the final output.

Verilog does not automatically concatenate separate wires.

The requirement for an additional assignment depends on the signal connections rather than the number of wires declared.

### Exercise 26 - Adder 2

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_fadd)

#### Verilog Code

```verilog
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

    wire carry;

    add16 low(a[15:0], b[15:0], 1'b0, sum[15:0], carry);
    add16 high(a[31:16], b[31:16], carry, sum[31:16], );

endmodule

module add1 (
    input a,
    input b,
    input cin,
    output sum,
    output cout
);

    assign sum = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);

endmodule
```

#### Concepts Covered

A single-bit Full Adder forms the fundamental building block of a multi-bit adder.

Multiple levels of module hierarchy can exist within a hardware design.

The add1 module is defined separately and is used internally by the predefined add16 module.

### Exercise 27 - Carry-Select Adder

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_cseladd)

#### Verilog Code

```verilog
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

    wire carry;
    wire [15:0] s0, s1;

    add16 low(a[15:0], b[15:0], 1'b0, sum[15:0], carry);
    add16 high0(a[31:16], b[31:16], 1'b0, s0, );
    add16 high1(a[31:16], b[31:16], 1'b1, s1, );

    assign sum[31:16] = carry ? s1 : s0;

endmodule
```

#### Concepts Covered

A carry-select adder calculates the upper sum for both possible carry inputs concurrently.

A multiplexer selects the correct result after the actual carry becomes available.

This architecture can reduce carry propagation delay at the cost of additional hardware.

The conditional operator uses the following syntax:

```verilog
condition ? true_value : false_value
```

### Exercise 28 - Adder-Subtractor

[Problem Statement](https://hdlbits.01xz.net/wiki/Module_addsub)

#### Verilog Code

```verilog
module top_module (
    input [31:0] a,
    input [31:0] b,
    input sub,
    output [31:0] sum
);

    wire [31:0] modified_b;
    wire carry;

    assign modified_b = b ^ {32{sub}};

    add16 low(a[15:0], modified_b[15:0], sub, sum[15:0], carry);
    add16 high(a[31:16], modified_b[31:16], carry, sum[31:16], );

endmodule
```

#### Concepts Covered

Addition and subtraction can be implemented using the same adder hardware.

Subtraction is performed using two's complement representation.

$$
A-B=A+\overline{B}+1
$$

The replication operator extends the subtraction control signal to thirty-two bits.

The XOR operation conditionally complements the second operand.

| sub | Operation   |
|-----|-------------|
| 0   | Addition    |
| 1   | Subtraction |

## 4. Simulation and Verification

The implementations are verified using the automated simulation tests provided by HDLBits.

| Exercise          | Simulation Status |
|-------------------|-------------------|
| Modules           | Success           |
| Ports by Position | Success           |
| Ports by Name     | Verify            |
| Three Modules     | Verify            |
| Modules and Vectors | Verify          |
| Adder 1           | Verify            |
| Adder 2           | Verify            |
| Carry-Select Adder | Verify           |
| Adder-Subtractor  | Verify            |

## 5. Design Assumptions

- Port widths follow the problem specifications.
- Flip-flop functionality is provided by HDLBits.
- Arithmetic outputs are limited to thirty-two bits.
- Physical timing, power and area are not evaluated.

## 6. Mistakes and Solutions

| Exercise          | Doubt or Mistake          | Resolution                 |
|-------------------|---------------------------|----------------------------|
| Modules           | Meaning of instance       | Understood module reuse.   |
| Ports by Position | Output ports listed first | Followed inner port order. |
| Three Modules     | Driving intermediate wires| Used direct connections.   |
| Modules and Vectors | Purpose of default      | Handles unmatched values.  |
| Modules and Vectors | Assigning output q      | Used procedural assignment.|
| Adder 1           | Incorrect carry width     | Declared a single-bit wire.|
| Adder 1           | Output tied to a constant | Left unused port open.     |
| Adder 1           | Missing final sum         | Connected output slices.   |
| Adder 1           | Automatic concatenation   | Understood explicit wiring.|

## 7. Conclusion

The Modules section introduced hierarchical hardware design, module instantiation, positional and named port connections, intermediate signals and procedural blocks.

The exercises demonstrated how smaller hardware components can be interconnected to construct shift registers, multiplexers and multi-bit arithmetic circuits.

The section also introduced carry propagation, carry-select architecture and subtraction using two's complement representation.

## Status

Completed.

