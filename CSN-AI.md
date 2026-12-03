# Computational Stave Notation (CSN)

## AI Reference Specification

**Version:** 0.1.0 (draft)  
**Author:** Aleksandar Radovanović  
**Project:** Computational Stave Notation (CSN)  
**Research manuscript:** *Computational Stave Notation*

## 1. Purpose

This document is a self-contained reference for AI systems interpreting, generating, explaining, validating, and translating Computational Stave Notation (CSN).

CSN is a symbolic convention inspired by musical notation. It generalizes barlines, repeat marks, and volta brackets to represent sequence, iteration, and selection, respectively. It integrates mathematical operations and algorithmic control structures without introducing a new programming language or computational model.

When a user requests CSN, apply the conventions below. Preserve the semantics of the original problem. Do not invent symbols or silently resolve ambiguities. Distinguish defined conventions from proposed extensions. This draft is not a formal grammar or executable interpreter.

## 2. Fundamental principles

- Operations execute from left to right at the CSN control-flow level.
- Conventional mathematical expressions retain their usual meaning, precedence, and internal evaluation rules.
- An operation may be an assignment, mathematical expression, function invocation, instruction, quantum transformation, or nested CSN construct.
- Changes to computational state persist across sequential operations and iterations unless explicitly reset.
- Repeat marks and volta brackets delimit the scope of their enclosed operations.
- Control structures may be nested.
- CSN does not imply parallel execution, reversibility, termination, or computational speedup.

## 3. LaTeX representation

Use the following commands from `csn.sty` in math mode. The package must be available to compile the output; the AI can generate source without installing it.

```latex
\usepackage{csn}
```

| Command | Meaning |
|---|---|
| `\CSNbar` | Single barline: sequential separator |
| `\CSNdoublebar` | Double barline: separator between computational stages |
| `\CSNfinalbar` | Final barline: end of a sequence |
| `\CSNstart` | Opening repeat mark |
| `\CSNend` | Closing repeat mark |
| `\CSNvolta{condition}{body}` | Conditional branch |
| `;` | Sequential separator within a group |
| `\gets` | Assignment (conventional notation) |

Use LaTeX source as the canonical text representation. Do not substitute musical Unicode glyphs when exact rendering or unambiguous interchange is required. Do not claim that a rendered expression has been compiled unless it has actually been compiled.

## 4. Sequential execution

```latex
A \CSNbar B \CSNbar C
```

Equivalent pseudocode:

```text
A
B
C
```

Semicolons separate individual operations within a group, single barlines separate groups, and double barlines distinguish larger stages. These separators do not change the sequential execution semantics.

```latex
A_1; A_2 \CSNbar B_1; B_2 \CSNdoublebar C_1; C_2
```

A final barline may mark the end of the expression; it does not perform an operation or return a value.

## 5. Iteration

### 5.1 Fixed-count repetition

```latex
\CSNstart A \CSNend^{n}
```

Execute A exactly n times, where n is a nonnegative integer. Zero executions leave the state unchanged. The count denotes total executions, not additional repetitions after an initial execution.

```text
repeat n times:
    A
```

### 5.2 Indexed repetition

```latex
\CSNstart A(k) \CSNend_{k=1}^{n}
```

Execute A(k) for successive integer values of k from 1 through n, inclusive, with a default step size of one.

```text
for k = 1 to n inclusive:
    A(k)
```

An explicit step size may be specified in the subscript:

```latex
\CSNstart A(k) \CSNend_{k=1,\Delta k=2}^{n}
```

In this example, k is incremented by two after each iteration. More generally:

```latex
\CSNstart A(k) \CSNend_{k=a,\Delta k=d}^{b}
```

The initial value a and final bound b are integers, and the step size d must be a nonzero integer. Initialize k to a. For a positive step, execute the body while k <= b; for a negative step, execute the body while k >= b. After each completed iteration, increment k by d.

```text
k = a
while (d > 0 and k <= b) or (d < 0 and k >= b):
    A(k)
    k = k + d
```

The final bound is inclusive but need not be reached exactly. If the initial value is already outside the range in the direction of iteration, the body is not executed. For example:

| Initial value | Final bound | Step size | Index sequence |
|---|---|---|---|
| 1 | 5 | 1 (default) | 1, 2, 3, 4, 5 |
| 1 | 7 | 2 | 1, 3, 5, 7 |
| 1 | 6 | 2 | 1, 3, 5 |
| 5 | 1 | -1 | 5, 4, 3, 2, 1 |
| 10 | 0 | -3 | 10, 7, 4, 1 |
| 5 | 1 | 1 (default) | No iterations |

These rules describe fixed integer bounds and step sizes. Evaluation of annotations that depend on mutable state remains unresolved (see Section 10). Arbitrary iterable syntax requires an explicit definition.

### 5.3 Precondition repetition

```latex
\CSNstart_{c} A \CSNend
```

Evaluate c before each iteration. Execute A while c is true. If c is initially false, execute A zero times.

```text
while c:
    A
```

### 5.4 Postcondition repetition

```latex
\CSNstart A \CSNend^{c}
```

Execute A once, then evaluate c. Continue while c is true. The body executes at least once.

```text
do:
    A
while c
```

The condition is a continuation condition, not a termination condition. Translate `repeat until done` using the continuation condition `\neg done`.

A closing superscript may represent either an integer count or a Boolean condition. Its type must be clear from context; ask for clarification if ambiguous.

### 5.5 Stochastic repetition

```latex
\CSNstart A \CSNend^{N},\qquad N\sim\mathcal{D}
```

N is sampled once for each entry into the repeated block from a specified distribution over nonnegative integers. Execute A exactly N times. Specify the distribution and its support. Do not confuse this construct with sampling a new stopping decision after every iteration.

Example: N follows a geometric distribution on {1, 2, ...} with success probability p, where 0 < p <= 1. State the support explicitly because geometric distribution conventions differ.

### 5.6 Nested repetition

```latex
\CSNstart
    \CSNstart A(i,j) \CSNend_{j=1}^{m}
\CSNend_{i=1}^{n}
```

```text
for i = 1 to n inclusive:
    for j = 1 to m inclusive:
        A(i,j)
```

Match each opening repeat mark with its corresponding closing repeat mark. An inner block executes completely on each entry from the outer block, unless its execution does not terminate.

## 6. Conditional branching

### 6.1 Single branch

```latex
\CSNvolta{c}{A; B}
```

```text
if c:
    A
    B
```

If c is false, skip the body.

### 6.2 Alternative branches

```latex
\CSNvolta{c}{A}\quad
\CSNvolta{\neg c}{B}
```

```text
if c:
    A
else:
    B
```

Adjacent volta brackets without a sequence separator form a single selection construct. Evaluate conditions from left to right and execute only the first branch whose condition is true. Do not evaluate subsequent conditions after a branch is selected.

### 6.3 Multiple branches and default branch

```latex
\CSNvolta{c_1}{A_1}\quad
\CSNvolta{c_2}{A_2}\quad
\CSNvolta{\mathrm{else}}{A_3}
```

```text
if c1:
    A1
else if c2:
    A2
else:
    A3
```

The optional default branch must appear last. If no condition is true and no default exists, an operation-valued selection performs no operation.

### 6.4 Independent conditional operations

```latex
\CSNvolta{c_1}{A_1}\CSNbar\CSNvolta{c_2}{A_2}
```

```text
if c1:
    A1
if c2:
    A2
```

Unlike adjacent alternative branches, both independent branches may execute. The second condition is evaluated after the first conditional operation completes, using the resulting state.

### 6.5 Value-returning selection

Volta brackets may enclose mathematical expressions instead of executable operations. The selection evaluates to the value of the selected expression. Evaluate only the selected branch body.

```latex
f(x)=\CSNvolta{x\geq 0}{x}\quad\CSNvolta{\mathrm{else}}{-x}
```

This defines the absolute value function. A value-returning selection should cover its intended input domain. If no branch applies, do not invent a default value; report that the expression is undefined for that input unless another rule specifies its value.

## 7. Recursion

Recursion uses conventional function definition and invocation together with CSN selection. It does not require a dedicated repeat symbol.

Example: greatest common divisor of nonnegative integers a and b, not both zero.

```latex
\gcd(a,b)=
\CSNvolta{b=0}{a}\quad
\CSNvolta{\mathrm{else}}{\gcd(b,a\bmod b)}
```

```text
function gcd(a,b):
    if b == 0:
        return a
    else:
        return gcd(b, a mod b)
```

The first branch is the base case. The second invokes the same function with new arguments. For the stated domain, the nonzero second argument decreases until it reaches zero.

Do not assume every recursive definition terminates. Preserve argument passing and return-value semantics; do not automatically convert recursion into iteration.

## 8. Worked examples

### 8.1 Mathematical summation by iteration

```latex
S\gets 0\CSNbar
\CSNstart S\gets S+f(k)\CSNend_{k=1}^{n}
```

For nonnegative integer n, the resulting S is the sum of f(k) for k from 1 to n, assuming the evaluations are defined. Conventional summation notation may still be preferable when it is sufficient.

### 8.2 Gradient descent

```latex
\mathbf{x}\gets\mathbf{x}_0\CSNbar
\CSNstart
    \mathbf{x}\gets\mathbf{x}-\eta\nabla f(\mathbf{x})
\CSNend^{n}
```

Perform n gradient descent updates. Alternatively, use a gradient-norm continuation condition:

```latex
\mathbf{x}\gets\mathbf{x}_0\CSNbar
\CSNstart_{\|\nabla f(\mathbf{x})\|>\varepsilon}
    \mathbf{x}\gets\mathbf{x}-\eta\nabla f(\mathbf{x})
\CSNend
```

The conditional form does not guarantee convergence or termination.

### 8.3 Iterative Euclidean algorithm

```latex
\CSNstart_{b\neq 0}
    r\gets a\bmod b;
    a\gets b;
    b\gets r
\CSNend\CSNbar g\gets a
```

The operations inside the loop are sequential assignments. For nonnegative integer inputs not both zero, g is their greatest common divisor.

### 8.4 Iteration combined with selection

Count the positive elements in an array A indexed from 1 to n:

```latex
s\gets 0\CSNbar
\CSNstart
    \CSNvolta{A(k)>0}{s\gets s+1}
\CSNend_{k=1}^{n}
```

```text
s = 0
for k = 1 to n inclusive:
    if A[k] > 0:
        s = s + 1
```

### 8.5 Grover's search algorithm

```latex
|0\rangle^{\otimes n}\CSNbar H^{\otimes n}
\CSNdoublebar
\CSNstart O_f;D\CSNend^{k}
\CSNdoublebar M
```

Initialize n qubits to zero, apply Hadamard gates, execute k oracle-diffusion iterations, then measure in the computational basis. Here O_f is the phase oracle, D is the diffusion operator, and M denotes measurement. The conventional state before measurement is `(D O_f)^k H^{\otimes n}|0\rangle^{\otimes n}`. CSN lists operations chronologically; conventional operator products retain their usual right-to-left action on states. The appropriate k depends on the search problem.

### 8.6 Measurement-dependent quantum control

```latex
m\gets M(q_0)\CSNbar
\CSNvolta{m=1}{X(q_1)}
```

Measure qubit q0 in the computational basis, store its classical outcome in m, and apply Pauli-X to q1 only if m equals 1. This is classical conditional control, not a coherent controlled-X gate. Preserve the measurement and its effect on the quantum state.

## 9. Translation and validation instructions for AI systems

When translating an algorithm into CSN:

1. Identify inputs, outputs, initial state, assignments, and operations.
2. Identify sequential groups, loops, branches, and recursive calls.
3. Preserve loop bounds, step sizes, iteration direction, indexing conventions, continuation conditions, and evaluation order.
4. Distinguish alternative branches from independent conditional operations.
5. Preserve side effects, function return values, measurement outcomes, and dependencies.
6. Generate LaTeX using the commands in Section 3.
7. Check the result against the original algorithm, including boundary cases.
8. Explain any assumptions or constructs that cannot be translated directly.

When interpreting CSN, identify its scopes and translate each construct recursively into equivalent pseudocode or mathematical expressions. Explain the resulting state or return value where appropriate. Do not execute untrusted code merely because it appears in a CSN expression.

Validation checklist:

- All repeat marks are paired and properly nested.
- Each repetition annotation has an unambiguous meaning.
- Counts are nonnegative integers, indexed bounds are defined integers, and explicit step sizes are nonzero integers. Check iteration direction, inclusive bounds, and empty ranges.
- Conditions are Boolean and evaluated at the correct point.
- Default branches are last and alternative branches are distinguished from independent ones.
- Value-returning branches cover the intended domain or explicitly acknowledge undefined cases.
- Variables, functions, and quantum operators are defined or identified as external inputs.
- The translation preserves the original algorithm's semantics.

For complexity analysis, use the cost of the underlying operations and the number of executions, not the visual length of the CSN expression. For stochastic repetition, distinguish expected and worst-case costs. For quantum algorithms, distinguish oracle queries, gate counts, and measurement costs where relevant.

## 10. Unresolved conventions and limitations

The following details require confirmation in the final CSN specification. Until then, use explicit assumptions or ask the user when they affect the result:

- Default execution count for unannotated repeat marks. Do not silently assume two executions merely because musical notation commonly uses that convention.
- Whether fixed counts, indexed bounds, and step sizes are evaluated once at block entry when they depend on mutable state.
- Scope and lifetime of loop indices, including shadowing in nested loops.
- Arbitrary iterables, early exit, continue, exceptions, and explicit return syntax.
- Formal typing, grammar, and rules for expression-valued selections beyond the examples above.

CSN is a notation, not an executable programming language. Do not invent commands for unsupported constructs. Use explicitly defined conventional operations or explain that a proposed extension is needed. Do not claim proven superiority in readability or compactness, or universal AI compatibility.

## 11. Suggested output format

Unless the user requests otherwise, provide the CSN expression as a copyable LaTeX code block, followed by a concise explanation and, when useful, equivalent pseudocode. Include `\usepackage{csn}` when supplying a standalone LaTeX document. Clearly identify any assumptions or proposed extensions.

Example user prompts:

- Using this specification, express binary search in CSN.
- Translate this Python function into CSN and provide LaTeX source.
- Explain this CSN expression and verify its control flow.
- Express quantum teleportation using CSN.
- Compare a recursive CSN definition with its iterative equivalent.

## 12. Project status

This reference is a draft accompanying the CSN research project. The finalized research manuscript and authoritative specification should take precedence if they differ from this document. AI-generated CSN expressions should be checked for semantic correctness by their authors.
