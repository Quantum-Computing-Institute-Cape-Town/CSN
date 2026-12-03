# Computational Stave Notation (CSN)

## Technical Specification

**Version:** 0.1.0 (draft)  
**Author:** Aleksandar Radovanović  
**Research manuscript:** *Computational Stave Notation for Computer Science and Mathematics*

## 1. Scope and status

Computational Stave Notation (CSN) is a symbolic convention inspired by musical scores for expressing mathematical operations and algorithmic control structures within a common notation. Barlines, repeat marks and volta brackets represent sequence, iteration and selection, respectively.

CSN is not a new programming language, computational model or algebraic formalism. This document specifies its currently described constructs and their operational interpretation. It is a draft technical reference, not a complete formal grammar. Unresolved conventions are identified in Section 10.

The companion [AI reference](CSN-AI.md) adapts these conventions for AI-assisted interpretation and generation. The [LaTeX package](csn.sty) implements their graphical representation.

## 2. Fundamental principles

- Operations execute from left to right at the CSN control-flow level.
- Conventional mathematical expressions retain their usual meaning, precedence, and internal evaluation rules.
- An operation may be an assignment, mathematical expression, function invocation, instruction, quantum transformation, or nested CSN construct.
- Changes to computational state persist across sequential operations and iterations unless explicitly reset.
- Repeat marks and volta brackets delimit the scope of their enclosed operations.
- Control structures may be nested.
- CSN does not imply parallel execution, reversibility, termination, or computational speedup.

## 3. LaTeX representation

Use the following commands from `csn.sty` in math mode. The package must be available to compile the output.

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

LaTeX source is the canonical textual representation for this draft. Musical Unicode glyphs are not normative interchange syntax. The LaTeX commands describe presentation, not an executable implementation.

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

A closing superscript may represent either an integer count or a Boolean condition. Its type must be clear from context; an ambiguous annotation is not well-defined.

### 5.5 Stochastic repetition

```latex
\CSNstart A \CSNend^{N},\qquad N\sim\mathcal{D}
```

N is sampled once for each entry into the repeated block from a specified distribution over nonnegative integers. Execute A exactly N times. Specify the distribution and its support. This differs from sampling a new stopping decision after every iteration.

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

This defines the absolute value function. A value-returning selection should cover its intended input domain. If no branch applies, the expression is undefined for that input unless another rule specifies its value.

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

Recursive definitions retain conventional argument-passing and return-value semantics and need not terminate.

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

Measure qubit q0 in the computational basis, store its classical outcome in m, and apply Pauli-X to q1 only if m equals 1. This is classical conditional control, not a coherent controlled-X gate. Measurement updates the quantum state according to the applicable measurement semantics.

## 9. Composition and well-formedness

A CSN construct may be an elementary operation, a sequence of constructs, a repetition containing a construct, or a selection whose branches contain constructs. These categories describe recursive composition informally; they do not constitute a complete grammar. Function definitions and calls retain their conventional semantics.

A well-formed expression must satisfy the following requirements:

- Opening and closing repeat marks must be matched and properly nested.
- Repetition annotations must identify an unambiguous repetition mode.
- Fixed counts must be nonnegative integers; indexed bounds must be defined integers and explicit step sizes must be nonzero integers.
- Continuation and branch conditions must be Boolean.
- Alternative branches must be distinguished from independent conditional operations by the presence or absence of sequence separators.
- A default branch, if present, must occur last in its selection construct.
- Value-returning selections must define a value for each input in their intended domain, or explicitly identify undefined cases.
- Elementary operations, variables and functions must have a defined interpretation in the application domain.

CSN represents finite descriptions of computational processes, not necessarily terminating executions. The complexity of a represented algorithm depends on its underlying operations and their execution counts, rather than the length of its notation.

## 10. Open conventions and limitations

The following conventions remain unresolved in version 0.1.0:

| Topic | Status |
|---|---|
| Unannotated repeat marks | Default execution count not yet specified. |
| Mutable counts, bounds and step sizes | Whether these are evaluated once at entry remains to be confirmed. |
| Loop indices | Scope, lifetime and shadowing remain to be specified. |
| Extended indexing | Arbitrary iterables are not yet standardized. |
| Additional control flow | Early exit, continue, exceptions and explicit return syntax are not standardized. |
| Expression semantics | Full typing, precedence and embedding rules for value-returning selections remain to be formalized. |
| Formal grammar | A complete machine-processable grammar is future work. |

Expressions depending on these details must state their assumptions explicitly. Proposed extensions are not part of the established notation merely because they can be rendered using the LaTeX package.

The examples illustrate representational capabilities; they do not establish empirical superiority in compactness or readability. The notation itself does not guarantee termination, convergence, correctness or computational speedup.

## 11. Supporting resources and versioning

- [README.md](README.md): project overview and installation instructions.
- [csn.sty](csn.sty): LaTeX rendering commands.
- [CSN-AI.md](CSN-AI.md): companion reference for AI assistants.
- `examples.tex` and `examples.pdf`: planned illustrative examples.

This draft is intended to remain consistent with the research manuscript. Any discrepancy should be resolved explicitly before a stable release. Changes to syntax or semantics should be reflected in both this specification and the AI reference.

## 12. License

See [LICENSE](LICENSE) for the repository license.
