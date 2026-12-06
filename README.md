
# Closed-Form Solutions

A quick study of matrix diagonalization and partial fraction decomposition together with generating functions as techniques for deriving closed-form solutions.

## Overview

This repository contains the LaTeX source code for the final project report of an undergraduate **Programming Algebra** course. The document investigates two classical algebraic approaches for solving homogeneous linear recurrence relations of order two (such as the Fibonacci sequence):

1. **Matrix Diagonalization:** Expressing the recurrence relation as a discrete dynamical system via a companion matrix $A$, computing its eigenvalues and eigenvectors to write $A = P D P^{-1}$, and evaluating $A^n = P D^n P^{-1}$.
2. **Generating Functions & Partial Fraction Decomposition:** Encoding the sequence as a formal power series $G(x) = \sum_{n \ge 0} a_n x^n$, deriving its rational representation $P(x)/Q(x)$, decomposing it into partial fractions, and extracting the $n$-th coefficient via geometric series expansion.

Finally, the report demonstrates step-by-step that both techniques yield the exact same closed-form expression.

## Repository Structure

```text
Closed-Form-Solutions/
└── source/
    └── <main-file>.tex   # Main LaTeX source file for the report
```

## References

- **Graham, R. L., Knuth, D. E., & Patashnik, O.** (1994). *Concrete Mathematics: A Foundation for Computer Science* (2nd ed.). Reading, MA: Addison-Wesley. ISBN: 978-0201558029.
- **Lopez Pereira, J. V., & Paixão, J. A. R. da** (2026). *Computação Científica e Análise de Dados*. Rio de Janeiro. *(Shared edition provided to course students).*
- **Paixão, J. A. R. da** (2026). *Álgebra para Programação*. Lecture notes, Institute of Computing, Federal University of Rio de Janeiro (UFRJ). *(Sequences, streams, and the cons operator $\prec$ presented in the September 2, 2026 lecture).*
- **Rochford, A.** (2013, November 1). *Generating Functions and the Fibonacci Numbers*. Available at: <https://austinrochford.com/posts/2013-11-01-generating-functions-and-fibonacci-numbers.html> (Accessed: November 26, 2026).
- **Strang, G.** (2016). *Introduction to Linear Algebra* (5th ed.). Wellesley, MA: Wellesley-Cambridge Press. ISBN: 978-0980232776.
- **Wilf, H. S.** (1994). *generatingfunctionology* (2nd ed.). Boston: Academic Press. ISBN: 978-0127519562.
