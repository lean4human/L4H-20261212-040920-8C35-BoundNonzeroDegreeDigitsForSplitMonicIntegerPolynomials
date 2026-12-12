# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Nonzero digit bounds for split monic integer polynomials

## Original statement

    For each prime $p$, does there exist a constant $c_p\in\mathbb{Z}_{\ge 0}$, depending only on $p$, such that every polynomial $f$ satisfying the assumptions below has at most $c_p$ nonzero digits in the base-$p$ expansion of $\deg(f)+1$?

## Source or original work

    Lajos Hajdu, Robert Tijdeman, and Nóra Varga, as reported by Wieb Bosma and coauthors in Using Walnut to Solve Problems from the OEIS, Journal of Integer Sequences, 2025. Section Three, first question in the final paragraph of printed page nine.

## Definitions and assumptions

    $f(x)=\sum_{k=0}^{d}a_k x^k\in\mathbb{Z}[x]$ is monic of degree $d\ge 0$ and splits into linear factors over $\mathbb{Q}$, allowing repeated roots. For every $k$ with $0\le k\le d$, we have $p\nmid a_k$.
