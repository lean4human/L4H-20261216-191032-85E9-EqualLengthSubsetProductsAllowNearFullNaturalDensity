# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Near-full natural density with equal lengths for equal subset products

## Original statement

    For every real $\varepsilon>0$, does there exist an infinite set $A$ of positive integers with property $P$ and natural density strictly greater than $1-\varepsilon$?

## Source or original work

    Paul Erdős, A survey of problems in combinatorial number theory, Annals of Discrete Mathematics 6 (1980), 89–115. Printed page 114, PDF page 26. Property P paragraph, from the definition by subset products to the first density question and the following report.

## Definitions and assumptions

    A set $A$ of positive integers has property $P$ if for every two finite subsets $B,C\subseteq A$, the equality $\prod_{b\in B}b=\prod_{c\in C}c$ implies $|B|=|C|$. Each element occurs at most once in each product, and an empty product is $1$. The natural density is the limit $\lim_{n\to\infty}|A\cap\{1,\ldots,n\}|/n$, when it exists.
