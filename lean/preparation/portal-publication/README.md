# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Cofinite positive differences of the Mian–Chowla sequence

## Original statement

    Let $A$ be the set of terms of the Mian–Chowla sequence defined below. The comment following Erdős Problems #340 says, “It may be true that all or almost all integers are in $A-A$.” The fixed Lean formalization takes “almost all” in the cofinite sense, allowing at most finitely many positive integers to be missing from the difference set.
    
    Does every sufficiently large positive integer occur as a difference of two terms of $A$? In other words, is the following statement true?
    
    $$
    \exists N\in\mathbb{N},\quad 1\le N\ \land\ \bigl(\forall d\in\mathbb{N},\ d\ge N\ \Longrightarrow\ \exists a,b\in A,\ a+d=b\bigr).
    $$
    
    For $d>0$, the equation $a+d=b$ forces $b>a$ and is equivalent to $b-a=d$ in the natural numbers. Truncation in natural-number subtraction can only contribute the value $0$, which is below the threshold $N$.

## Source or original work

    T. F. Bloom (index editor), Erdős Problems #340, comment immediately after the main statement. Page last edited 18 November 2025.

## Definitions and assumptions

    Start with the empty set and scan the positive integers $m=1,2,3,\ldots$ in increasing order. Admit $m$ exactly when the sums $x+y$, one for each pair $x\le y$ of elements of the enlarged set, are pairwise distinct. The test includes pairs with $x=y$. The admitted terms start with $1,2,4,8,13,21,31,45,66,81,97,\ldots$. A natural number $a$ belongs to $A$ exactly when it is in the admitted set at the end of step $a$, with step $0$ giving the empty set.
