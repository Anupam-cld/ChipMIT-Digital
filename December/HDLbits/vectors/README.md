
# HDLBits - Vectors

## 1. Theory

The Vectors section of HDLBits introduces the representation and manipulation of multi-bit signals using Verilog.

A vector is a collection of multiple bits grouped under a single signal name. Vectors allow digital circuits to process multiple bits without declaring each signal individually.

This section focuses on vector declaration, bit selection, part selection, vector direction, bitwise operations, reduction operators, concatenation, replication, vector reversal and sign-extension.

These concepts are fundamental to the design of arithmetic circuits, data buses, registers and digital processing systems.


## 2. Verilog Syntax

The following syntactical features and operators were encountered throughout the Vectors section.

| Syntax                  | Description                                  |
|-------------------------|----------------------------------------------|
| `[7:0]`                 | Declares an eight-bit vector range.           |
| `a[3]`                  | Selects an individual bit.                   |
| `a[7:4]`                | Selects a consecutive group of bits.         |
| `wire`                  | Declares a net.                              |
| `reg`                   | Declares a procedural variable.              |
| `~a`                    | Performs bitwise negation.                   |
| `!a`                    | Performs logical negation.                   |
| `&a`                    | Performs reduction AND.                      |
| `\|a`                   | Performs reduction OR.                       |
| `^a`                    | Performs reduction XOR.                      |
| `{a, b}`                | Concatenates signals.                        |
| `{4{a}}`                | Replicates a signal four times.              |
| `4'ha`                  | Represents a four-bit hexadecimal constant.  |
| `3'd5`                  | Represents a three-bit decimal constant.      |
| `genvar`                | Declares a generate-loop index.              |
| `generate`              | Begins a generate region.                    |
| `endgenerate`           | Ends a generate region.                      |
| `for`                   | Describes repeated operations or structures. |
| `begin` and `end`       | Group statements within a block.              |
| `begin : name`          | Creates a named block.                       |
| `` `default_nettype none `` | Prevents implicit net declarations.      |


## 3. Implementation

Platform used: HDLBits

Hardware Description Language: Verilog


### Exercise 11 - Vectors

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector0)

#### Theory

A vector represents multiple bits grouped under a single signal name.

Unlike a scalar signal, which contains only one bit, a vector can contain several bits that can be accessed individually or collectively.

The bit width of a vector is determined by its declared index range.

For example:

```verilog
wire [2:0] vec;
```

This declares a three-bit vector.

#### Verilog Code

```verilog
module top_module (
    input [2:0] vec,
    output [2:0] outv,
    output o2,
    output o1,
    output o0
);

    assign outv = vec;

    assign o2 = vec[2];
    assign o1 = vec[1];
    assign o0 = vec[0];

endmodule
```

#### Concepts Learned

**Vector Declaration**

The index range specifies the number and direction of the bits contained within a vector.

The general formula for calculating vector width is:

$$
Width = |Left\ Index - Right\ Index| + 1
$$

**Whole-Vector Assignment**

During implementation, I observed that once a vector has been declared, its complete index range does not need to be specified again when assigning the entire vector.

For example:

```verilog
assign outv = vec;
```

This is equivalent to:

```verilog
assign outv[2:0] = vec[2:0];
```

The first implementation is simpler because Verilog already knows the declared width of both signals.

**Bit Selection**

An individual bit can be accessed by specifying its index within square brackets.

```verilog
assign o2 = vec[2];
```

This operation is called bit-select.

**Part Selection**

A consecutive group of bits can be accessed by specifying an index range.

```verilog
vec[2:1]
```

This operation is called part-select.

| Expression | Selected Bits    | Width  |
|------------|------------------|--------|
| `vec`      | Complete vector  | 3 bits |
| `vec[2]`   | Individual bit 2 | 1 bit  |
| `vec[2:1]` | Bits 2 and 1     | 2 bits |

The source and destination widths must be considered during assignment to avoid unintended truncation or extension.


### Exercise 12 - Vectors in More Detail

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector1)

#### Theory

Vectors can be declared using different signal types, widths and index directions.

This exercise demonstrates the separation of a sixteen-bit input vector into two eight-bit output vectors.

The upper eight bits represent the high byte, whereas the lower eight bits represent the low byte.

#### Verilog Code

```verilog
`default_nettype none

module top_module (
    input wire [15:0] in,
    output wire [7:0] out_hi,
    output wire [7:0] out_lo
);

    assign out_hi = in[15:8];
    assign out_lo = in[7:0];

endmodule
```

#### Signal Representation

| Signal   | Width   | Description           |
|----------|---------|-----------------------|
| `in`     | 16 bits | Complete input vector |
| `out_hi` | 8 bits  | Upper eight bits      |
| `out_lo` | 8 bits  | Lower eight bits      |

#### Concepts Learned

**1. General Vector Declaration**

The general syntax of a vector declaration consists of the signal type, index range and signal name.

```verilog
wire [7:0] data;
```

| Component | Description          |
|-----------|----------------------|
| `wire`    | Net type             |
| `[7:0]`   | Width and direction  |
| `data`    | Signal name          |

The indices do not necessarily have to start at zero.

| Declaration      | Width   |
|------------------|---------|
| `wire [7:0] a;`  | 8 bits  |
| `wire [0:7] b;`  | 8 bits  |
| `wire [15:0] c;` | 16 bits |
| `wire [5:2] d;`  | 4 bits  |
| `wire [3:-2] e;` | 6 bits  |

Negative indices are valid labels for bit positions and do not indicate a negative numerical value.

**2. Difference Between wire and reg**

Verilog distinguishes between nets and procedural variables.

A wire represents a driven signal or hardware connection.

A reg represents a variable that can hold an assigned simulation value and can be assigned within procedural blocks.

| Parameter                 | wire              | reg                 |
|---------------------------|-------------------|---------------------|
| Category                  | Net               | Variable            |
| Continuous assignment     | Supported         | Not supported*      |
| Procedural assignment     | Not supported     | Supported           |
| Combinational hardware    | Can represent     | Can represent       |
| Physical memory required  | No                | No                  |

*This distinction applies to traditional Verilog.

A physical hardware register is generally constructed using storage elements such as flip-flops.

However, declaring a variable using reg does not necessarily create a physical register.

The synthesized hardware depends on the behaviour described by the code.

For example, a combinational AND gate can be described using a wire:

```verilog
wire y;

assign y = a & b;
```

It can also be described using a reg and a combinational procedural block:

```verilog
reg y;

always @(*) begin
    y = a & b;
end
```

Both descriptions can synthesize into equivalent combinational hardware.

**3. Vector Direction and Endianness**

Vectors can be declared using ascending or descending index ranges.

```verilog
wire [7:0] a;
wire [0:7] b;
```

In the terminology used by HDLBits, descending indices represent little-endian indexing, whereas ascending indices represent big-endian indexing.

| Parameter       | Little-endian | Big-endian |
|-----------------|---------------|------------|
| Declaration     | `[7:0]`       | `[0:7]`    |
| Width           | 8 bits        | 8 bits     |
| MSB index       | 7             | 0          |
| LSB index       | 0             | 7          |
| Index direction | Descending    | Ascending  |

The leftmost declared bit represents the most significant bit, whereas the rightmost declared bit represents the least significant bit.

Changing the indexing direction does not necessarily change the numerical value represented by the vector.

Vector indexing direction should be distinguished from byte ordering in computer memory.

**4. Part-Select Direction**

The direction of an ordinary part-select must match the direction of the original vector declaration.

For a vector declared as:

```verilog
wire [7:0] a;
```

The following selection is valid:

```verilog
a[7:4]
```

However, the following selection is invalid:

```verilog
a[4:7]
```

Similarly, for a vector declared as:

```verilog
wire [0:7] b;
```

The selection `b[0:3]` is valid.

This restriction applies to ordinary part-selects rather than individual bit-selects.

**5. Assignment Between Different Vector Directions**

Consider:

```verilog
wire [3:0] a;
wire [0:3] b;

assign b = a;
```

The assignment connects the bits according to their significance rather than identical index numbers.

| Source | Destination |
|--------|-------------|
| `a[3]` | `b[0]`      |
| `a[2]` | `b[1]`      |
| `a[1]` | `b[2]`      |
| `a[0]` | `b[3]`      |

The most significant bit is connected to the most significant bit, and the least significant bit is connected to the least significant bit.

Maintaining consistent vector directions helps improve readability and avoid indexing errors.

**6. Implicit Nets**

Under traditional Verilog rules, undeclared signal names may automatically become implicit single-bit nets in certain contexts.

Consider:

```verilog
wire [2:0] a, c;

assign a = 3'b101;
assign b = a;
assign c = b;
```

The signal b has not been explicitly declared.

If an implicit single-bit net is created, assigning the three-bit vector to b results in truncation.

| Signal | Width  | Value |
|--------|--------|-------|
| a      | 3 bits | 101   |
| b      | 1 bit  | 1     |
| c      | 3 bits | 001   |

This can produce incorrect functionality even if the code compiles.

The directive:

```verilog
`default_nettype none
```

prevents unintended implicit net declarations.

The corrected declaration is:

```verilog
wire [2:0] a, b, c;
```

Explicit net declarations are particularly important when working with multi-bit signals.

**7. Packed and Unpacked Dimensions**

A vector declared using a range before the signal name represents a packed dimension.

```verilog
reg [7:0] data;
```

This represents one eight-bit variable.

An array dimension written after the signal name represents an unpacked dimension.

```verilog
reg mem [3:0];
```

This represents four separate one-bit variables.

Both dimensions can be combined:

```verilog
reg [7:0] mem [3:0];
```

This represents four elements, each containing eight bits.

| Expression  | Description                       |
|-------------|-----------------------------------|
| `mem[2]`    | Selects an eight-bit element.     |
| `mem[2][5]` | Selects bit 5 of element 2.        |

The total capacity of the array is:

$$
4 \times 8 = 32\ bits
$$

Such declarations are useful for modelling memory arrays and register files.

**8. Bit-Width Compatibility**

When a smaller unsigned vector is assigned to a larger vector, the value is extended with leading zeros.

This operation is called zero-extension.

When a larger vector is assigned to a smaller vector, the higher-order bits are discarded.

This operation is called truncation.

| Operation      | Input    | Output   |
|----------------|----------|----------|
| Zero-extension | 1010     | 00001010 |
| Truncation     | 10110010 | 0010     |

These concepts extend the understanding of bit-width representation introduced in the Getting Started section.

**9. Byte Separation**

A byte consists of eight bits.

A sixteen-bit vector can therefore be separated into two bytes using part-select operations.

| Selection   | Description |
|-------------|-------------|
| `in[15:8]`  | Upper byte  |
| `in[7:0]`   | Lower byte  |

This operation is useful when processing multi-byte data in digital hardware.


### Exercise 13 - Vector Part Select

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector2a)

#### Theory

Part-select operations allow specific groups of consecutive bits to be extracted from a vector.

This exercise requires the reversal of byte ordering within a thirty-two-bit input vector.

The individual bits within each byte retain their original order, while the positions of the bytes are reversed.

#### Verilog Code

```verilog
module top_module (
    input [31:0] in,
    output [31:0] out
);

    assign out[31:24] = in[7:0];
    assign out[23:16] = in[15:8];
    assign out[15:8]  = in[23:16];
    assign out[7:0]   = in[31:24];

endmodule
```

#### Byte Mapping

| Input Range | Output Range |
|-------------|--------------|
| `in[7:0]`   | `out[31:24]` |
| `in[15:8]`  | `out[23:16]` |
| `in[23:16]` | `out[15:8]`  |
| `in[31:24]` | `out[7:0]`   |

#### Concepts Learned

**Part Selection on Both Sides of Assignment**

Part-select operations can be used on both sides of a continuous assignment.

For example:

```verilog
assign out[31:24] = in[7:0];
```

The selected input bits are connected directly to the specified output positions.

**Byte Reversal**

A thirty-two-bit vector contains four bytes.

For example:

```text
Input  = 12 34 56 78
Output = 78 56 34 12
```

The hexadecimal representation is:

```verilog
Input  = 32'h12345678
Output = 32'h78563412
```

Byte reversal changes the positions of complete bytes without reversing the individual bits within each byte.

This is different from complete bit reversal.


### Exercise 14 - Bitwise Operators

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector3)

#### Theory

Bitwise operators perform operations between corresponding bits of vectors.

Logical operators evaluate complete expressions as logical conditions and produce single-bit results.

This exercise demonstrates bitwise OR, logical OR and bitwise negation using three-bit input vectors.

#### Verilog Code

```verilog
module top_module (
    input [2:0] a,
    input [2:0] b,
    output [2:0] out_or_bitwise,
    output out_or_logical,
    output [5:0] out_not
);

    assign out_or_bitwise = a | b;
    assign out_or_logical = a || b;

    assign out_not[5:3] = ~b;
    assign out_not[2:0] = ~a;

endmodule
```

#### Concepts Learned

**1. Bitwise OR and Logical OR**

The bitwise OR operator performs an OR operation between corresponding bits.

The logical OR operator evaluates whether either complete operand is logically true.

Consider:

```text
a = 101
b = 010
```

| Operation  | Result |
|------------|--------|
| Bitwise OR | 111    |
| Logical OR | 1      |

The bitwise operation produces a three-bit result, whereas the logical operation produces a single-bit result.

**2. Inversion of Multi-Bit Signals**

While implementing this exercise, I questioned whether the bitwise NOT operator or the logical NOT operator should be used to invert a three-bit vector.

The bitwise NOT operator is required when every individual bit must be complemented.

```verilog
assign out = ~a;
```

The logical NOT operator instead evaluates whether the complete input is zero.

| Input | Bitwise NOT (~) | Logical NOT (!) |
|-------|-----------------|-----------------|
| 000   | 111             | 1               |
| 001   | 110             | 0               |
| 010   | 101             | 0               |
| 011   | 100             | 0               |
| 100   | 011             | 0               |
| 101   | 010             | 0               |
| 110   | 001             | 0               |
| 111   | 000             | 0               |

During the Inverter exercise in the Basics section, both operators produced equivalent results because the input was single-bit.

However, this exercise demonstrates why the operators are not generally interchangeable when working with vectors.

Bitwise operators should be used when individual bits must be manipulated.

Logical operators should be used when an entire expression must be evaluated as a condition.


### Exercise 15 - Four-Input Gates

[Problem Statement](https://hdlbits.01xz.net/wiki/Gates4)

#### Theory

A multi-input logic gate combines several input signals to produce a single output.

Verilog provides reduction operators that perform logical operations across all bits of a vector and produce a single-bit result.

This exercise implements four-input AND, OR and XOR gates.

#### Verilog Code

```verilog
module top_module (
    input [3:0] in,
    output out_and,
    output out_or,
    output out_xor
);

    assign out_and = &in;
    assign out_or  = |in;
    assign out_xor = ^in;

endmodule
```

#### Concepts Learned

**1. Reduction Operators**

Reduction operators are unary operators that operate on a single vector.

They combine all the bits of the vector into one logical result.

| Expression | Operation     | Output Width |
|------------|---------------|--------------|
| `&in`      | Reduction AND | 1 bit        |
| `\|in`     | Reduction OR  | 1 bit        |
| `^in`      | Reduction XOR | 1 bit        |

For example:

```verilog
assign out_and = &in;
```

is equivalent to:

```verilog
assign out_and = in[3] & in[2] & in[1] & in[0];
```

Similarly:

```verilog
assign out_or = |in;
```

is equivalent to:

```verilog
assign out_or = in[3] | in[2] | in[1] | in[0];
```

The reduction XOR operation:

```verilog
assign out_xor = ^in;
```

is equivalent to:

```verilog
assign out_xor = in[3] ^ in[2] ^ in[1] ^ in[0];
```

Reduction operators eliminate the need to specify every individual bit when performing these operations.

**2. Bitwise, Logical and Reduction Operators**

The number of operands determines whether certain operators perform bitwise or reduction operations.

For example, the AND operator can be used in different ways.

| Expression | Operator Type | Result Width |
|------------|---------------|--------------|
| `a & b`    | Bitwise AND   | Vector width |
| `a && b`   | Logical AND   | 1 bit        |
| `&a`       | Reduction AND | 1 bit        |

Similarly, a single vertical bar can represent either bitwise OR or reduction OR depending on the number of operands.

**3. Other Reduction Operators**

| Operator | Function       | Output is HIGH when          |
|----------|----------------|------------------------------|
| `&`      | Reduction AND  | All bits are HIGH.           |
| `~&`     | Reduction NAND | At least one bit is LOW.     |
| `\|`     | Reduction OR   | At least one bit is HIGH.    |
| `~\|`    | Reduction NOR  | All bits are LOW.            |
| `^`      | Reduction XOR  | An odd number of bits is 1.  |
| `~^`     | Reduction XNOR | An even number of bits is 1. |

These conditions assume known binary input values.

**4. Parity**

Reduction XOR produces a HIGH output when an odd number of input bits are HIGH.

Reduction XNOR produces a HIGH output when an even number of input bits are HIGH.

| Input | AND | OR | XOR |
|-------|-----|----|-----|
| 0000  | 0   | 0  | 0   |
| 0001  | 0   | 1  | 1   |
| 0011  | 0   | 1  | 0   |
| 0111  | 0   | 1  | 1   |
| 1111  | 1   | 1  | 0   |

Reduction XOR does not require exactly one input bit to be HIGH.

It checks whether the total number of HIGH bits is odd.


### Exercise 16 - Vector Concatenation Operator

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector2)

#### Theory

Concatenation is the process of joining multiple signals or vectors to form a larger vector.

Verilog uses curly braces to perform concatenation.

The width of the resulting vector is equal to the sum of the widths of its operands.

This exercise combines six five-bit input vectors and two constant bits into four eight-bit output vectors.

#### Verilog Code

```verilog
module top_module (
    input [4:0] a, b, c, d, e, f,
    output [7:0] w, x, y, z
);

    assign {w, x, y, z} = {a, b, c, d, e, f, 2'b11};

endmodule
```

#### Bit-Width Calculation

| Component          | Width   |
|--------------------|---------|
| Six five-bit inputs| 30 bits |
| Additional constant| 2 bits  |
| Total input width  | 32 bits |
| Four eight-bit outputs | 32 bits |

The input and output widths are equal.

#### Concepts Learned

**1. Concatenation Syntax**

The general syntax is:

```verilog
{a, b}
```

For example:

```verilog
wire [3:0] a, b;
wire [7:0] c;

assign c = {a, b};
```

If:

```text
a = 1010
b = 1100
```

The resulting vector is:

```text
c = 10101100
```

Concatenation joins bit patterns without performing arithmetic addition or logical operations.

**2. Importance of Operand Order**

The leftmost operand occupies the most significant portion of the resulting vector.

The rightmost operand occupies the least significant portion.

Therefore, changing the order of operands changes the arrangement of the resulting bits.

**3. Concatenation on Both Sides of Assignment**

Concatenation can be used on both sides of a continuous assignment.

```verilog
assign {w, x, y, z} = {a, b, c, d, e, f, 2'b11};
```

The right-hand side combines the input signals into a thirty-two-bit expression.

The left-hand side distributes the corresponding bits among the four output vectors.

**4. Alternative Individual Assignments**

The same functionality can be described using separate assignments.

```verilog
assign w = {a, b[4:2]};
assign x = {b[1:0], c, d[4]};
assign y = {d[3:0], e[4:1]};
assign z = {e[0], f, 2'b11};
```

Both approaches describe equivalent hardware connections.

**5. Square Brackets and Curly Braces**

| Symbol | Purpose                      |
|--------|------------------------------|
| `[ ]`  | Selects individual bits or ranges. |
| `{ }`  | Combines or replicates signals.   |

**6. Hexadecimal Constant Representation**

During this exercise, I learned the meaning of the following numerical constant:

```verilog
4'ha
```

| Component | Meaning                 |
|-----------|-------------------------|
| `4`       | Four-bit width          |
| `h`       | Hexadecimal number base |
| `a`       | Hexadecimal digit A     |

The following representations are numerically equivalent:

| Representation | Number System |
|----------------|---------------|
| `4'ha`         | Hexadecimal   |
| `4'b1010`      | Binary        |
| `4'd10`        | Decimal       |
| `4'o12`        | Octal         |

Both uppercase and lowercase hexadecimal digits are valid.

A single hexadecimal digit represents four binary bits.

| Hexadecimal | Decimal | Binary |
|-------------|---------|--------|
| A           | 10      | 1010   |
| B           | 11      | 1011   |
| C           | 12      | 1100   |
| D           | 13      | 1101   |
| E           | 14      | 1110   |
| F           | 15      | 1111   |

Explicitly sized numerical constants should be used within concatenations to ensure that their widths are defined correctly.


### Exercise 17 - Vector Reversal 1

[Problem Statement](https://hdlbits.01xz.net/wiki/Vectorr)

#### Theory

Vector reversal rearranges the individual bits of a vector in reverse order.

Unlike byte reversal, this operation reverses the positions of every individual bit.

For an eight-bit vector, the most significant input bit becomes the least significant output bit, and vice versa.

#### Verilog Code - Concatenation Method

```verilog
module top_module (
    input [7:0] in,
    output [7:0] out
);

    assign out = {in[0], in[1], in[2], in[3],
                  in[4], in[5], in[6], in[7]};

endmodule
```

#### Bit Mapping

| Input Bit | Output Bit |
|-----------|------------|
| `in[0]`   | `out[7]`   |
| `in[1]`   | `out[6]`   |
| `in[2]`   | `out[5]`   |
| `in[3]`   | `out[4]`   |
| `in[4]`   | `out[3]`   |
| `in[5]`   | `out[2]`   |
| `in[6]`   | `out[1]`   |
| `in[7]`   | `out[0]`   |

#### Concepts Learned

**1. Limitations of Manual Concatenation**

While studying vector reversal, I questioned whether there was a more practical method than manually concatenating every individual bit.

Although concatenation is suitable for small vectors, manually specifying every bit becomes difficult when working with larger vectors.

A generate loop provides a scalable alternative.

**2. Alternative Implementation Using a Generate Loop**

```verilog
module top_module (
    input [7:0] in,
    output [7:0] out
);

    genvar i;

    generate
        for (i = 0; i < 8; i = i + 1) begin : reverse
            assign out[i] = in[7-i];
        end
    endgenerate

endmodule
```

The general relationship for an N-bit vector indexed from N-1 down to 0 is:

$$
out[i] = in[N-1-i]
$$

**3. Generate Loop Syntax**

| Syntax            | Description                        |
|-------------------|------------------------------------|
| `genvar i;`       | Declares a generate-loop index.    |
| `generate`        | Begins a generate region.          |
| `i = 0`           | Initializes the loop index.        |
| `i < 8`           | Defines the loop condition.        |
| `i = i + 1`       | Increments the index.              |
| `begin : reverse` | Begins a named generate block.     |
| `end`             | Ends the block.                    |
| `endgenerate`     | Ends the generate region.          |

**4. Hardware Elaboration and Concurrency**

A generate loop creates repeated hardware structures during elaboration.

It does not execute repeatedly during normal hardware operation like an ordinary software loop.

The generate loop is equivalent to creating the following connections:

```verilog
assign out[0] = in[7];
assign out[1] = in[6];
assign out[2] = in[5];
assign out[3] = in[4];
assign out[4] = in[3];
assign out[5] = in[2];
assign out[6] = in[1];
assign out[7] = in[0];
```

All eight continuous assignments describe concurrent hardware connections.

The circuit does not require eight clock cycles to reverse the vector.

This reinforces the distinction between concurrent hardware descriptions in Verilog and ordinary sequential software instructions in C.

**5. Named Generate Blocks**

While studying the generate loop, I questioned the purpose of:

```verilog
begin : reverse
```

The begin keyword starts a block of statements.

The name reverse identifies the generated block.

It is not a Verilog keyword and does not itself perform the reversal.

The generate loop creates named scopes such as:

```text
reverse[0]
reverse[1]
reverse[2]
...
reverse[7]
```

Meaningful block names help identify generated hardware structures during simulation and debugging.

Unnamed generate blocks are also supported in newer Verilog standards.

**6. Scalability**

| Parameter      | Concatenation | Generate Loop |
|----------------|---------------|---------------|
| Small vectors  | Convenient    | Convenient    |
| Large vectors  | Tedious       | Convenient    |
| Scalability    | Limited       | High          |
| Clock cycles   | None required | None required |
| Hardware logic | Equivalent    | Equivalent    |

Both methods describe equivalent bit connections.

Generate loops are particularly useful when implementing repeated structures or working with large vectors.

Reversing the direction of an ordinary part-select is not a valid alternative to bit reversal.


### Exercise 18 - Replication Operator

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector4)

#### Theory

Replication is the process of repeating a bit pattern a specified number of times.

Verilog uses nested curly braces to perform replication.

This exercise uses replication and concatenation to sign-extend an eight-bit input into a thirty-two-bit output.

#### Verilog Code

```verilog
module top_module (
    input [7:0] in,
    output [31:0] out
);

    assign out = {{24{in[7]}}, in};

endmodule
```

#### Bit-Width Calculation

The most significant input bit is replicated twenty-four times and concatenated with the original eight-bit input.

$$
24 + 8 = 32\ bits
$$

#### Concepts Learned

**1. Replication Syntax**

The general syntax of replication is:

```verilog
{number_of_repetitions{expression}}
```

For example:

```verilog
{3{2'b10}}
```

produces:

```verilog
6'b101010
```

Replication repeats the complete bit pattern.

It does not perform arithmetic multiplication.

The replication count must be a constant expression.

**2. Nested Concatenation and Replication**

While studying this exercise, I encountered the following expression:

```verilog
{3'd5, {2{3'd6}}}
```

The individual constants are:

| Constant | Binary Equivalent |
|----------|-------------------|
| `3'd5`   | 101               |
| `3'd6`   | 110               |

The inner replication:

```verilog
{2{3'd6}}
```

produces:

```verilog
6'b110110
```

The outer concatenation combines the two bit patterns:

```verilog
{3'b101, 6'b110110}
```

The final result is:

```verilog
9'b101110110
```

The total width is:

$$
3 + (2 \times 3) = 9\ bits
$$

This demonstrates that concatenation and replication can be nested within each other.

**3. Sign-Extension**

Sign-extension increases the width of a signed binary number while preserving its numerical value.

In two's complement representation, the most significant bit indicates the sign of the number.

- A sign bit of 0 represents a non-negative number.
- A sign bit of 1 represents a negative number.

The additional higher-order bits are filled with copies of the original sign bit.

```verilog
assign out = {{24{in[7]}}, in};
```

The original eight-bit pattern is preserved in the lower eight bits of the output.

The remaining twenty-four bits contain copies of the sign bit.

**4. Sign-Extension and Zero-Extension**

| Parameter   | Sign-Extension  | Zero-Extension   |
|-------------|-----------------|------------------|
| Added bits  | Copies of MSB   | Zeros            |
| Application | Signed values   | Unsigned values  |
| Purpose     | Preserve sign   | Preserve magnitude |

For example, consider the eight-bit binary value:

```verilog
8'b11111111
```

When interpreted as a signed two's complement number, it represents -1.

Sign-extension produces:

```verilog
32'hFFFFFFFF
```

Zero-extension produces:

```verilog
32'h000000FF
```

| Operation      | Signed Interpretation |
|----------------|-----------------------|
| Original value | -1                    |
| Sign-extension | -1                    |
| Zero-extension | 255                   |

The sign-extended bit pattern preserves the original signed numerical value when interpreted as a signed two's complement number.

The replication and concatenation operators allow sign-extension to be described explicitly, even when the ports themselves are declared as unsigned vectors.


### Exercise 19 - More Replication

[Problem Statement](https://hdlbits.01xz.net/wiki/Vector5)

#### Theory

Replication and concatenation can be combined to construct vectors containing repeated arrangements of input signals.

This exercise requires five single-bit inputs to be compared in every possible ordered pair.

The resulting twenty-five comparisons are represented using a twenty-five-bit output vector.

The output bit is HIGH when the corresponding two input bits are equal.

#### Verilog Code

```verilog
module top_module (
    input a, b, c, d, e,
    output [24:0] out
);

    assign out = ~(
        {{5{a}}, {5{b}}, {5{c}}, {5{d}}, {5{e}}}
        ^
        {5{a, b, c, d, e}}
    );

endmodule
```

#### Concepts Learned

**1. Replication of Individual Signals**

Each individual input signal can be replicated five times.

```verilog
{{5{a}}, {5{b}}, {5{c}}, {5{d}}, {5{e}}}
```

This produces the following arrangement:

```text
aaaaa bbbbb ccccc ddddd eeeee
```

The total width is:

$$
5 \times 5 = 25\ bits
$$

**2. Replication of Concatenated Signals**

A complete group of signals can also be replicated.

```verilog
{5{a, b, c, d, e}}
```

This produces:

```text
abcde abcde abcde abcde abcde
```

The resulting vector also contains twenty-five bits.

**3. Pairwise Comparison**

The two constructed vectors align every input with each of the five inputs.

The corresponding bit positions are compared to produce the required output.

| First Signal | Compared With |
|--------------|---------------|
| a            | a, b, c, d, e |
| b            | a, b, c, d, e |
| c            | a, b, c, d, e |
| d            | a, b, c, d, e |
| e            | a, b, c, d, e |

This results in twenty-five ordered comparisons.

**4. Combining Replication and Concatenation**

Replication can be applied to individual signals as well as groups of concatenated signals.

Combining these operations allows complex bit arrangements to be described without manually writing every individual connection.

This exercise consolidates the concepts of vector manipulation, replication, concatenation, bitwise operations and bit-width calculation.


## 4. Simulation and Verification

The nine exercises in the Vectors section were implemented and simulated using HDLBits.

The platform verifies the submitted Verilog modules by comparing their simulated outputs with the expected reference outputs.

| Exercise              | Expected Functionality          | Simulation Status |
|-----------------------|---------------------------------|-------------------|
| Vectors               | Whole-vector and bit selection  | Success           |
| Vectors in More Detail| Separation of upper and low bytes| Success          |
| Vector Part Select    | Reversal of byte ordering       | Success           |
| Bitwise Operators     | Correct vector logic operations | Success           |
| Four-Input Gates      | Correct reduction operations    | Success           |
| Concatenation         | Combination of input vectors    | Success           |
| Vector Reversal       | Reversal of individual bits     | Success           |
| Replication Operator  | Correct sign-extension          | Success           |
| More Replication      | Twenty-five pairwise comparisons| Success           |

The implementations were verified using the automated simulation tests provided by HDLBits.


## 5. Design Assumptions

- All implemented circuits are combinational.
- Input and output widths follow the respective problem specifications.
- Binary input values are considered when comparing logical and bitwise operations.
- Sign-extension is interpreted using two's complement representation.
- Physical gate delays and electrical characteristics are not modelled.
- No clock or memory elements are required for these implementations.


## 6. Mistakes and Solutions

The following technical doubts and observations were encountered while studying and implementing the exercises.

| Exercise              | Doubt or Observation                 | Resolution                            |
|-----------------------|--------------------------------------|---------------------------------------|
| Vectors               | Repeating the declared vector range  | Understood whole-vector assignment.   |
| Vectors in More Detail| Difference between wire and reg      | Distinguished nets and variables.     |
| Vectors in More Detail| Meaning of vector direction          | Understood MSB and LSB indexing.      |
| Vectors in More Detail| Implicit single-bit nets             | Understood explicit net declarations. |
| Vectors in More Detail| Packed and unpacked dimensions       | Distinguished vectors and arrays.     |
| Bitwise Operators     | Negation of a multi-bit input        | Used bitwise NOT for bit inversion.   |
| Four-Input Gates      | Performing operations on all bits    | Understood reduction operators.       |
| Concatenation         | Meaning of 4'ha                      | Understood hexadecimal constants.     |
| Vector Reversal       | Reversing larger vectors efficiently | Learned the generate-loop method.     |
| Vector Reversal       | Purpose of begin : reverse           | Understood named generate blocks.     |
| Replication Operator  | Nested replication syntax            | Evaluated the innermost expression.   |
| Replication Operator  | Extending signed binary values       | Understood sign-extension.            |

Detailed explanations of these observations and their resolutions are included under the respective exercises.

Technical doubts are distinguished from actual implementation errors, since not every unfamiliar concept represents a coding mistake.


## 7. Conclusion

The Vectors section of HDLBits introduced the representation and manipulation of multi-bit digital signals using Verilog.

Through these exercises, I developed an understanding of vector declaration, whole-vector assignment, bit selection, part selection, vector direction and bit-width compatibility.

The exercises also demonstrated the differences between bitwise, logical and reduction operators and their applications in digital hardware descriptions.

Concatenation and replication provided efficient methods for combining, rearranging and extending bit patterns.

The Vector Reversal exercise introduced generate loops as a scalable alternative to manually specifying individual bit connections.

I also developed an understanding of named generate blocks, hardware elaboration and the concurrent nature of generated hardware connections.

The Replication Operator exercise demonstrated the importance of sign-extension in preserving signed numerical values.

These concepts establish a foundation for multi-bit arithmetic circuits, data manipulation and hierarchical hardware design in the subsequent HDLBits sections.


## Status

Completed - All nine exercises implemented, simulated and verified.

