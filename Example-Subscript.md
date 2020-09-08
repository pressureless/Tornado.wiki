In this example, we'll show how to use subscripts.
```
B_i = A_i
C = sum_j A_j
D = sum_i (A_i + B_i)
E = sum_i A_i sum_j w_j
T_ij = P_ij P_ij

Q = P
Q_ii = sum_(j for j ≠ i ) Q_ij

where
A_i: ℝ ^ (2 × 2): a sequence
B_i: ℝ ^ (2 × 2): a sequence
w_j: scalar: a sequence 
P: ℝ ^ (2 × 2): a matrix
```

The output Eigen code is as follows.
```C++
B_i = A_i
C = sum_j A_j
D = sum_i (A_i + B_i)
E = sum_i A_i sum_j w_j
T_ij = P_ij P_ij

Q = P
Q_ii = sum_(j for j ≠ i ) Q_ij

where
A_i: ℝ ^ (2 × 2): a sequence
B_i: ℝ ^ (2 × 2): a sequence
w_j: scalar: a sequence 
P: ℝ ^ (2 × 2): a matrix
```
The output Numpy code is as follows.
```Python
B_i = A_i
C = sum_j A_j
D = sum_i (A_i + B_i)
E = sum_i A_i sum_j w_j
T_ij = P_ij P_ij

Q = P
Q_ii = sum_(j for j ≠ i ) Q_ij

where
A_i: ℝ ^ (2 × 2): a sequence
B_i: ℝ ^ (2 × 2): a sequence
w_j: scalar: a sequence 
P: ℝ ^ (2 × 2): a matrix
```
Here is the Latex ouput.
```Latex
\documentclass[12pt]{article}
\usepackage{mathdots}
\usepackage[bb=boondox]{mathalfa}
\usepackage{mathtools}
\usepackage{amssymb}
\DeclareMathOperator*{\argmax}{arg\,max}
\DeclareMathOperator*{\argmin}{arg\,min}
\begin{document}
\[
B_{i} = A_{i}\]
\[
C = \sum_j A_{j}\]
\[
D = \sum_i (A_{i} + B_{i})\]
\[
E = \sum_i A_{i} \cdot \sum_j w_{j}\]
\[
T_{i,j} = P_{i,j} \cdot P_{i,j}\]
\[
Q = P\]
\[
Q_{i,i} = \sum_{j != i} Q_{i,j}
\]

where

\begin{itemize}
\item $A_{i} \in \mathbb{R}^{ 2 \times 2 }:$a sequence
\item $B_{i} \in \mathbb{R}^{ 2 \times 2 }:$a sequence
\item $w_{j} \in \mathbb{{R}}:$a sequence 
\item $P \in \mathbb{R}^{ 2 \times 2 }:$a matrix
\end{itemize}

\end{document}
```