---
title: 'Exploring the Collatz Conjecture Through Geometry: A Human–AI Mathematical Experiment'
description: 'An accessible account of a mathematical experiment using geometry, information theory, and computation to investigate the Collatz conjecture.'
date: 2026-12-12
updated: 2026-12-12
tags: [Mathematics, Collatz Conjecture, AI, Research]
category: Mathematics
slug: exploring-collatz-conjecture
draft: false
language: en
---

## A mathematical problem anyone can understand

Choose any positive integer. If it is even, divide it by 2. If it is odd, multiply it by 3 and add 1. Repeat.

Starting with 7, for example:

`7 → 22 → 11 → 34 → 17 → 52 → 26 → 13 → 40 → 20 → 10 → 5 → 16 → 8 → 4 → 2 → 1`

Once the number reaches 1, it enters the loop 1 → 4 → 2 → 1.

The Collatz conjecture asks: **Does every positive integer eventually reach 1?**

The rules are remarkably simple, but proving the conjecture is exceptionally difficult. Computers can test enormous numbers of starting values, yet there are infinitely many positive integers. No finite collection of successful tests can establish the conjecture on its own.

I wanted to experience mathematical research firsthand, so I proposed an idea: could geometry help us investigate this problem? Working with ChatGPT and Codex, I created the Collatz Research Lab. ChatGPT assisted with mathematical reasoning and review, Codex implemented computational experiments and some formal proofs, and I proposed research directions and made decisions about the project.

**We have neither proved the Collatz conjecture nor found a counterexample. This article describes our investigation and its findings, not a solution to the problem.**

## Turning numbers into a geometric path

An odd number becomes even after multiplication by 3 and addition of 1, so we can combine that operation with the following division by 2. Under this shortcut rule, even numbers are divided by 2 and odd numbers become (3n+1)/2. This does not change whether a starting value eventually reaches 1.

Imagine drawing a coordinate system. The horizontal axis records the total number of steps, and the vertical axis records how many of those steps began with an odd number. An even step moves one square to the right; an odd step moves one square diagonally upwards and to the right.

Temporarily ignoring the addition of 1, an odd step multiplies a number by 1.5 and an even step multiplies it by 0.5. A straight line with a slope of approximately 0.63093 separates growth from contraction of the multiplicative coefficient.

If more than about 63.09% of the steps are odd, the multiplicative coefficient exceeds 1. If the proportion is lower, it is less than 1. But the actual rule includes the addition of 1, so crossing this line does not automatically mean that the number has decreased. We introduced a third coordinate to account for that correction and obtained an exact boundary plane.

The problem can then be expressed geometrically: must the path associated with every integer greater than 1 eventually enter the region of genuine decrease?

## A finite certificate covering 100,000 steps

Instead of merely testing larger and larger integers, we investigated whether a path falls below its starting value when it first crosses the multiplicative boundary.

For a fixed sequence of odd and even steps, the cumulative additive correction can be calculated exactly. The project derived its maximum at the first crossing and used that result to bound the possible starting values of exceptions. Integers above this bound need not be tested individually.

The project reports the following results:

| Experiment | Result |
| --- | ---: |
| First-crossing limit, in shortcut steps | 100,000 |
| Upper bound on candidate starting values | 1,044,289,613 |
| Starting values checked after modular filtering | 21,014,594 |
| Crossings without a decrease | 0 |

The finite certificate says that if an integer greater than 1 first crosses the multiplicative boundary within 100,000 shortcut steps, its value at the crossing is smaller than its starting value. It does not show that every integer crosses within that time, and it is not a proof of the conjecture.

## What if an infinitely growing trajectory really exists?

We then assumed that a positive integer trajectory never repeats a value and eventually tends to infinity. What properties would such a trajectory have to possess?

Using the binary entropy function from information theory, the project derived a bound on how many integers the hypothetical trajectory could visit. Imagine marking every number it visits on the number line. Among the integers from 1 to X, the number of marked positions grows at most like X raised to approximately the power 0.94996, with an additional logarithmic correction.

Since the exponent is smaller than 1, the fraction of occupied integers approaches zero as the observation range expands. The hypothetical trajectory must be sparse. The bound also implies that the sum of the reciprocals of its values converges, and that the cumulative logarithmic correction arising from the addition of 1 remains bounded.

These conclusions restrict how a counterexample could grow, but they do not rule one out. A sparse infinite set can still contain infinitely many elements.

There is earlier work on trajectory sparsity and related convergence properties, including García and Tal's 1999 paper. Whether our particular exponent and logarithmic refinement are original requires independent literature review and peer scrutiny.

## One path, two mathematical spaces

We also explored a less intuitive approach: encoding the positions of odd steps as an infinite series and studying it in both the real numbers and the 2-adic numbers.

In the real numbers, distance depends on the ordinary difference between two values. In the 2-adic setting, two integers are closer when their difference is divisible by a higher power of 2. For instance, 1 and 17 agree modulo 16 and are close in this alternative notion of distance.

If a positive integer Collatz trajectory tends to infinity, our analysis shows that the associated series converges to a positive real number in the real setting, while its 2-adic sum equals the negative of the starting integer.

This may sound contradictory, but it is not. Different mathematical spaces can give different limits to the same series. We also derived a 2-adic irrationality criterion for certain specially structured nonperiodic parity sequences, excluding them as possible trajectories of ordinary positive integers. General nonperiodic sequences, however, remain unresolved.

## What remains unsolved?

If the Collatz conjecture is false, some positive integer must either enter a different cycle or follow a trajectory with no repeated values that tends to infinity. We derived necessary conditions for both possibilities, including bounds on hypothetical cycles, but neither possibility has been fully excluded.

The research code includes exact-integer Python experiments, C/GMP search programs, and a Lean 4 formalization project. Some algebraic results have accompanying Lean verification records. The analytical results have not all been formalized, and the work has not undergone independent peer review.

Initially, I tried to organize the research into a series of stages. I later realized that investigating an unsolved mathematical problem is fundamentally different from developing software. Nobody knows when the next theorem will emerge, and there is no justification for assuming that completing a predetermined number of stages will produce a proof. I decided to stop imposing an artificial endpoint and instead document the mathematical findings and unsuccessful attempts.

This experiment gave me a better understanding of mathematical research: **the goal is not to make a computer produce an answer that looks correct, but to understand why a conclusion holds and where a proof is still missing.**

## Further reading

- [Bernstein and Lagarias: The 3x+1 Conjugacy Map](https://doi.org/10.4153/CJM-1996-060-x) — parity encoding and 2-adic dynamics.
- [García and Tal: A note on the generalized 3n+1 problem](https://doi.org/10.4064/aa-90-3-245-250) — related research on trajectory sparsity.
- [Terence Tao: Almost all orbits of the Collatz map attain almost bounded values](https://arxiv.org/abs/1909.03562) — results concerning almost all Collatz trajectories.

This article was prepared and translated with AI assistance. The research findings remain subject to independent review; no claim of mathematical priority or a complete proof is made.
