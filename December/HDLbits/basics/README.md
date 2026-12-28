
# HDLBits - Basics

## 1. Theory

The Basics section of HDLBits introduces the implementation of fundamental combinational digital circuits using Verilog.

This section focuses on input and output port declarations, continuous assignments, bitwise and logical operators, operator precedence, internal signals and concurrent hardware behaviour.

The exercises progressively demonstrate how individual logic gates, interconnected circuits and existing integrated circuits can be described using Verilog.


## 2. Verilog Syntax

The following keywords, operators and syntactical features were encountered throughout the Basics section.

| Syntax                 | Description                                      |
|------------------------|--------------------------------------------------|
| `input`                | Declares an input port.                          |
| `output`               | Declares an output port.                         |
| `wire`                 | Declares a net representing a signal.            |
| `assign`               | Continuously drives a signal with an expression. |
| `=`                    | Assignment operator.                             |
| `==`                   | Equality comparison operator.                    |
| `!=`                   | Inequality comparison operator.                  |
| `~`                    | Bitwise NOT.                                     |
| `!`                    | Logical NOT.                                     |
| `&`                    | Bitwise AND.                                     |
| `&&`                   | Logical AND.                                     |
| `\|`                   | Bitwise OR.                                      |
| `\|\|`                 | Logical OR.                                      |
| `^`                    | Bitwise XOR.                                     |
| `~^` or `^~`           | Bitwise XNOR.                                    |
| `()`                   | Groups expressions.                              |
| `,`                    | Separates ports or individual net assignments.   |
| `;`                    | Terminates a statement.                          |
| `` `default_nettype none `` | Prevents implicit net declarations.         |


## 3. Implementation

Platform used: HDLBits

Hardware Description Language: Verilog


### Exercise 3 - Simple Wire

[Problem Statement](https://hdlbits.01xz.net/wiki/Wire)

#### Theory

A direct connection between an input and an output allows the output to continuously follow the input signal without performing any logical transformation.

#### Verilog Code

```verilog
module top_module (
    input in,
    output out
);

    assign out = in;

endmodule
```

#### Truth Table

| in | out |
|----|-----|
| 0  | 0   |
| 1  | 1   |

#### Concepts Learned

**Input Port Declaration**

The input keyword declares an incoming signal within a hardware module.

The names in and out are signal identifiers, whereas input and output are Verilog keywords.

**Continuous Assignment**

A continuous assignment establishes an ongoing relationship between signals using the assign keyword.

Whenever a signal in the right-hand-side expression changes, the expression is re-evaluated and the destination signal is updated automatically.

Unlike an ordinary assignment in C, which transfers a value when the statement executes, a continuous assignment describes a hardware relationship that remains active throughout the simulation.

The statement:

```verilog
assign out = in;
```

is equivalent to directly connecting an input pin to an output pin using a wire in Logisim.


### Exercise 4 - Four Wires

[Problem Statement](https://hdlbits.01xz.net/wiki/Wire4)

#### Theory

A hardware module can contain multiple independent input and output connections.

A single input signal can also drive multiple outputs.

#### Verilog Code

```verilog
module top_module (
    input a,
    input b,
    input c,
    output w,
    output x,
    output y,
    output z
);

    assign w = a;
    assign x = b;
    assign y = b;
    assign z = c;

endmodule
```

#### Signal Connections

| Input | Connected Output |
|-------|------------------|
| a     | w                |
| b     | x                |
| b     | y                |
| c     | z                |

#### Concepts Learned

- Multiple input and output ports can be declared within a single module.
- Port declarations are separated using commas.
- A single input can drive more than one output.
- Multiple continuous assignments describe independent hardware connections.
- Continuous assignments operate concurrently rather than as sequential software instructions.


### Exercise 5 - Inverter

[Problem Statement](https://hdlbits.01xz.net/wiki/Notgate)

#### Theory

An inverter is a combinational logic circuit that produces the complement of its input signal.

#### Boolean Expression

$$
out = \overline{in}
$$

#### Verilog Code

```verilog
module top_module (
    input in,
    output out
);

    assign out = !in;

endmodule
```

#### Truth Table

| in | out |
|----|-----|
| 0  | 1   |
| 1  | 0   |

#### Concepts Learned

**Bitwise NOT and Logical NOT**

Verilog provides two different negation operators.

- Bitwise NOT (~) inverts every individual bit of a signal.
- Logical NOT (!) evaluates the entire expression as a logical condition and produces a single-bit result.

For known binary values, logical NOT produces 1 when the entire input is zero and 0 otherwise.

| Input   | Bitwise NOT (~) | Logical NOT (!) |
|---------|-----------------|-----------------|
| 1'b0    | 1               | 1               |
| 1'b1    | 0               | 0               |
| 4'b0000 | 1111            | 1               |
| 4'b0001 | 1110            | 0               |
| 4'b1010 | 0101            | 0               |
| 4'b1111 | 0000            | 0               |

Since the inverter exercise uses a single-bit input, both operators produce equivalent results for binary input values.

Therefore, both of the following implementations are valid for this exercise:

```verilog
assign out = !in;
```

```verilog
assign out = ~in;
```

However, bitwise NOT is generally preferable when the intention is to invert individual bits.

**Assignment and Comparison Operators**

During implementation, I initially attempted to use:

```verilog
assign out != in;
```

This statement is invalid because the inequality operator (!=) compares two expressions rather than assigning a value.

The correct implementation is:

```verilog
assign out = !in;
```

| Operator | Purpose                  |
|----------|--------------------------|
| `=`      | Assignment               |
| `==`     | Equality comparison      |
| `!=`     | Inequality comparison    |
| `!`      | Logical negation         |
| `~`      | Bitwise negation         |

**Similarities Between C and Verilog**

This exercise also introduced the similarities between C and Verilog syntax.

Verilog shares several logical, bitwise and comparison operators with C.

However, similar syntax does not imply identical behaviour. Verilog supports explicitly defined signal widths, four-state logic and concurrent hardware descriptions.


### Exercise 6 - AND Gate

[Problem Statement](https://hdlbits.01xz.net/wiki/Andgate)

#### Theory

An AND gate produces logic HIGH only when both input signals are HIGH.

#### Boolean Expression

$$
out = AB
$$

#### Verilog Code

```verilog
module top_module (
    input a,
    input b,
    output out
);

    assign out = a & b;

endmodule
```

#### Truth Table

| a | b | out |
|---|---|-----|
| 0 | 0 | 0   |
| 0 | 1 | 0   |
| 1 | 0 | 0   |
| 1 | 1 | 1   |

#### Concepts Learned

**Bitwise AND and Logical AND**

The bitwise AND operator (&) performs an AND operation between corresponding bits of its operands.

The logical AND operator (&&) evaluates whether both operands are logically true and produces a single-bit result.

For single-bit binary inputs, both operators produce equivalent results.

However, their behaviour differs for multi-bit signals.

For example, consider two four-bit signals:

```text
a = 1010
b = 1100
```

| Operation   | Result |
|-------------|--------|
| Bitwise AND | 1000   |
| Logical AND | 1      |

Bitwise operators are generally preferable when describing individual logic gate operations or bit-level hardware functionality.

Logical operators are useful when evaluating conditions.


### Exercise 7 - NOR Gate

[Problem Statement](https://hdlbits.01xz.net/wiki/Norgate)

#### Theory

A NOR gate performs an OR operation followed by a NOT operation.

The output is HIGH only when both inputs are LOW.

#### Boolean Expression

$$
out = \overline{A+B}
$$

#### Verilog Code

```verilog
module top_module (
    input a,
    input b,
    output out
);

    assign out = ~(a | b);

endmodule
```

#### Truth Table

| a | b | out |
|---|---|-----|
| 0 | 0 | 1   |
| 0 | 1 | 0   |
| 1 | 0 | 0   |
| 1 | 1 | 0   |

#### Concepts Learned

**Operator Precedence and Expression Grouping**

While implementing the NOR gate, I observed the importance of using parentheses to specify which expression must be negated.

Consider the following statement:

```verilog
assign out = ~a | b;
```

Since the NOT operator has higher precedence than the OR operator, only input a is inverted.

This represents:

$$
out = \overline{A}+B
$$

The correct NOR implementation is:

```verilog
assign out = ~(a | b);
```

Here, parentheses ensure that the entire OR expression is inverted.

This represents:

$$
out = \overline{A+B}
$$

The difference between the two expressions can be observed in the following table.

| a | b | Without Parentheses | With Parentheses |
|---|---|---------------------|------------------|
| 0 | 0 | 1                   | 1                |
| 0 | 1 | 1                   | 0                |
| 1 | 0 | 0                   | 0                |
| 1 | 1 | 1                   | 0                |

**Relative Operator Precedence**

The following table shows the relative precedence of the operators discussed in these exercises, from highest to lowest.

| Priority | Operator       | Operation            |
|----------|----------------|----------------------|
| 1        | `()`           | Expression grouping  |
| 2        | `~`, `!`       | Unary negation       |
| 3        | `&`            | Bitwise AND          |
| 4        | `^`, `~^`, `^~`| Bitwise XOR and XNOR |
| 5        | `\|`           | Bitwise OR           |
| 6        | `&&`           | Logical AND          |
| 7        | `\|\|`         | Logical OR           |

Parentheses explicitly define the intended grouping of operations.

Incorrect expression grouping can result in describing a completely different hardware function.


### Exercise 8 - XNOR Gate

[Problem Statement](https://hdlbits.01xz.net/wiki/Xnorgate)

#### Theory

An XNOR gate produces logic HIGH when both inputs have identical binary values.

It represents the complement of the XOR operation.

#### Boolean Expression

$$
out = \overline{A \oplus B}
$$

Alternatively,

$$
out = AB+\overline{A}\overline{B}
$$

#### Verilog Code

```verilog
module top_module (
    input a,
    input b,
    output out
);

    assign out = a ~^ b;

endmodule
```

#### Truth Table

| a | b | out |
|---|---|-----|
| 0 | 0 | 1   |
| 0 | 1 | 0   |
| 1 | 0 | 0   |
| 1 | 1 | 1   |

#### Concepts Learned

**Alternative Implementations**

XNOR functionality can be described using different Verilog expressions.

```verilog
assign out = a ~^ b;
```

```verilog
assign out = a ^~ b;
```

```verilog
assign out = ~(a ^ b);
```

For single-bit binary inputs, an equality comparison also produces equivalent functionality.

```verilog
assign out = (a == b);
```

However, the XNOR operator performs bitwise equivalence, whereas the equality operator compares entire expressions and produces a single-bit result.

This demonstrates that different Verilog expressions can describe equivalent hardware functionality under the specified input conditions.

### Exercise 9 - Declaring Wires

[Problem Statement](https://hdlbits.01xz.net/wiki/Wire_decl)

#### Theory

Combinational circuits can contain intermediate logical results that need to be connected to other parts of the circuit.

The wire keyword declares a net that can represent such an internal signal.

The given circuit consists of:

- Two AND gates.
- One OR gate.
- One NOT gate.
- Four input signals.
- Two output signals.

#### Boolean Expressions

$$
out = AB+CD
$$

$$
out_n = \overline{AB+CD}
$$

#### Verilog Code - My Implementation

```verilog
`default_nettype none

module top_module (
    input a,
    input b,
    input c,
    input d,
    output out,
    output out_n
);

    wire w;

    assign out = w, out_n = !w;
    assign w = (a & b) || (c & d);

endmodule
```

#### Explanation

A single intermediate wire named w is declared to represent the combined AND-OR expression.

The output out follows the value of w, whereas out_n represents its logical complement.

#### Concepts Learned

**1. Declaring and Driving Internal Signals**

The statement:

```verilog
wire w;
```

declares an internal single-bit net.

The statement:

```verilog
assign w = (a & b) || (c & d);
```

defines the expression that continuously drives the net.

Declaring a wire does not itself assign a value to it.

An internal wire carries a signal and does not independently store information like a memory element.

**2. Necessity of Intermediate Wires**

While studying the introductory example involving two consecutive NOT gates, I questioned whether an intermediate wire was necessary.

The same functionality can be represented directly using:

```verilog
assign out = ~(~in);
```

Alternatively, an intermediate wire can be declared:

```verilog
wire w;

assign w = ~in;
assign out = ~w;
```

Both implementations produce equivalent results for binary inputs.

Intermediate wires are not compulsory when the complete Boolean function can be expressed directly.

However, they are useful for:

- Improving code readability.
- Reusing intermediate logical results.
- Inspecting internal signals during debugging.
- Representing connections between hardware components.
- Connecting different modules in hierarchical designs.

**3. Multiple Continuous Assignments**

In my implementation, multiple net assignments were included within a single continuous assignment statement.

```verilog
assign out = w, out_n = !w;
```

This is equivalent to:

```verilog
assign out = w;
assign out_n = !w;
```

Multiple net assignments can be separated using commas within a continuous assignment statement.

**4. Concurrent Behaviour of Continuous Assignments**

In my implementation, the output assignments appear before the statement that drives the intermediate wire.

```verilog
assign out = w, out_n = !w;
assign w = (a & b) || (c & d);
```

Despite their textual order, the circuit functions correctly.

This is because continuous assignments operate concurrently rather than sequentially.

Whenever the input signals change, the expression driving w is re-evaluated, and the corresponding outputs are updated.

Unlike ordinary C programs, in which statements within a sequential block are executed in order, continuous assignments in Verilog describe hardware relationships that operate concurrently.

Therefore, the textual order of continuous assignment statements does not determine the functionality of the combinational circuit.

This exercise helped me understand the fundamental difference between conventional software programming and hardware description.

However, Verilog also supports procedural blocks containing sequential statements. The concurrent behaviour discussed here specifically applies to continuous assignments.

**5. Logical OR and Bitwise OR**

My implementation uses the logical OR operator:

```verilog
assign w = (a & b) || (c & d);
```

The equivalent bitwise implementation for this circuit is:

```verilog
assign w = (a & b) | (c & d);
```

The logical OR operator evaluates whether either operand is logically true and produces a single-bit result.

The bitwise OR operator performs an OR operation between corresponding bits.

For example, consider two four-bit signals:

```text
a = 1010
b = 0100
```

| Operation  | Result |
|------------|--------|
| Bitwise OR | 1110   |
| Logical OR | 1      |

Since the operands in this exercise are single-bit, both operators produce equivalent binary results.

Bitwise operators are generally preferable when explicitly describing gate-level operations, whereas logical operators are useful for evaluating conditions.

**6. Explicit Net Declaration**

The following compiler directive is used:

```verilog
`default_nettype none
```

This prevents implicit net declarations in contexts where Verilog would otherwise automatically create undeclared nets.

It helps identify typographical errors and unintended signal names during compilation.

Explicit net declaration is a useful engineering practice when developing larger hardware descriptions.

#### Comparison with HDLBits Reference Implementation

The reference implementation uses two intermediate wires to represent the outputs of the two AND gates.

```verilog
wire w1, w2;

assign w1 = a & b;
assign w2 = c & d;
assign out = w1 | w2;
assign out_n = ~out;
```

My implementation uses one intermediate wire to represent the combined AND-OR result.

| Parameter                        | My Implementation | Reference Implementation |
|----------------------------------|-------------------|--------------------------|
| Declared internal wires          | 1                 | 2                        |
| Continuous assignment statements | 2                 | 4                        |
| Individual net assignments       | 3                 | 4                        |
| OR operator                      | Logical OR        | Bitwise OR               |
| NOT operator                     | Logical NOT       | Bitwise NOT              |
| Binary output functionality      | Equivalent        | Equivalent               |

### Exercise 10 - 7458 Chip

[Problem Statement](https://hdlbits.01xz.net/wiki/7458)

#### Theory

The 7458 is a combinational digital logic integrated circuit belonging to the 7400 series.

It contains two independent AND-OR logic circuits.

The first circuit combines the outputs of two three-input AND gates using an OR gate.

The second circuit combines the outputs of two two-input AND gates using an OR gate.

The circuit consists of:

- Two three-input AND gates.
- Two two-input AND gates.
- Two two-input OR gates.
- Ten logical input signals.
- Two logical output signals.

#### Boolean Expressions

$$
p1y = p1a \cdot p1b \cdot p1c
+ p1d \cdot p1e \cdot p1f
$$

$$
p2y = p2a \cdot p2b
+ p2c \cdot p2d
$$

#### Verilog Code

```verilog
module top_module (
    input p1a,
    input p1b,
    input p1c,
    input p1d,
    input p1e,
    input p1f,
    output p1y,
    input p2a,
    input p2b,
    input p2c,
    input p2d,
    output p2y
);

    assign p1y = (p1a & p1b & p1c)
               | (p1d & p1e & p1f);

    assign p2y = (p2a & p2b)
               | (p2c & p2d);

endmodule
```

#### Concepts Learned

**Sum of Products Logic**

The 7458 implements Sum of Products (SOP) logic.

In Boolean algebra, a product represents an AND operation, whereas a sum represents an OR operation.

The final outputs are obtained by performing OR operations on the corresponding product terms.

**Hardware Modelling**

This exercise demonstrates how an existing integrated circuit can be described using Verilog.

Instead of implementing an individual logic gate, multiple interconnected gates and independent output functions are represented within a single hardware module.

Both continuous assignments describe independent combinational circuits that operate concurrently.

The exercise consolidates the concepts of multiple ports, Boolean expressions, continuous assignments, operator precedence and concurrent hardware behaviour.


## 4. Simulation and Verification

All eight exercises were implemented and simulated using HDLBits.

The platform verifies the functionality of the submitted Verilog modules by comparing their simulated outputs with the expected reference outputs.

| Exercise        | Expected Functionality                 | Simulation Status |
|-----------------|----------------------------------------|-------------------|
| Simple Wire     | Direct input-to-output connection      | Success           |
| Four Wires      | Correct independent signal connections | Success           |
| Inverter        | Complement of the input                | Success           |
| AND Gate        | AND operation                          | Success           |
| NOR Gate        | Complement of the OR operation         | Success           |
| XNOR Gate       | HIGH for identical binary inputs       | Success           |
| Declaring Wires | AND-OR result and its complement       | Success           |
| 7458 Chip       | Two independent AND-OR functions       | Success           |

All submitted implementations successfully passed the automated verification tests provided by HDLBits.


## 5. Design Assumptions

- All input and output ports are single-bit.
- All implemented circuits are combinational.
- Comparisons between logical and bitwise operators consider known binary input values.
- Physical gate delays and electrical characteristics are not modelled.


## 6. Mistakes and Solutions

The following mistakes and technical doubts were encountered during the exercises.

| Exercise        | Mistake or Doubt                         | Resolution                                  |
|-----------------|------------------------------------------|---------------------------------------------|
| Simple Wire     | Meaning of continuous assignment         | Understood persistent signal relationships. |
| Inverter        | Incorrect use of != in an assignment     | Used = followed by the negation expression. |
| Inverter        | Difference between logical and bitwise NOT| Compared single-bit and multi-bit results.  |
| NOR Gate        | Incorrect grouping of the NOR expression | Used parentheses around the OR expression.  |
| Declaring Wires | Necessity of intermediate wires          | Understood signal reuse and debugging.      |
| Declaring Wires | Order of continuous assignments          | Understood concurrent hardware behaviour.   |
| Declaring Wires | Code length and hardware efficiency      | Distinguished code length from hardware size.|
| 7458 Chip       | Purpose of modelling an existing IC      | Understood multiple-output hardware modelling.|

Detailed explanations of these observations and their resolutions are included under the respective exercises.


## 7. Conclusion

All eight exercises in the Basics section of HDLBits were successfully implemented, simulated and verified.

Through these exercises, I developed an understanding of continuous assignments, input and output port declarations, bitwise and logical operators, operator precedence, internal wire declarations and concurrent hardware behaviour.

The Declaring Wires exercise provided an opportunity to develop an independent implementation and compare it with the reference solution.

This helped me understand that shorter Verilog code does not necessarily represent more efficient hardware and that correctness, readability and design clarity are important engineering considerations.

The 7458 chip exercise demonstrated how multiple interconnected logic gates and independent output functions can be described within a single Verilog module.

These exercises established a foundation for working with multi-bit signals, vectors and hierarchical hardware designs.


## Status

Completed - All eight exercises implemented, simulated and verified.

