---
id: "prog:superlinear-circuit-lower-bounds-for-explicit-boolean-fu"
type: program
slug: "superlinear-circuit-lower-bounds-for-explicit-boolean-fu"
title: "Superlinear Circuit Lower Bounds for Explicit Boolean Functions"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/superlinear-circuit-lower-bounds-for-explicit-boolean-fu/"
repo: "https://github.com/AIignment/superlinear-circuit-lower-bounds-for-explicit-boolean-fu"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Superlinear Circuit Lower Bounds for Explicit Boolean Functions

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/superlinear-circuit-lower-bounds-for-explicit-boolean-fu/)

There exists a Boolean function family f_n:{0,1}^n->{0,1}, n>=1, evaluated by a single deterministic polynomial-time algorithm on (1^n,x), whose minimum gate count C_B2(f_n) over single-output fan-in-two circuits using arbitrary binary Boolean gates satisfies C_B2(f_n)=omega(n): for every c>0 there is N such that C_B2(f_n)>c*n for every n>=N. The circuits have unrestricted depth and fan-out; no fixed linear constant counts as superlinear.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/superlinear-circuit-lower-bounds-for-explicit-boolean-fu/pm-133-formalize|Formalize Superlinear Circuit Lower Bounds for Explicit Boolean Functions in Lean 4]] `verified` · w20
- [[programs/superlinear-circuit-lower-bounds-for-explicit-boolean-fu/pm-133-frontier|Map barriers, subcases & attack frontier for Superlinear Circuit Lower Bounds for Explicit Boolean Functions]] `verified` · w30

<!-- agihome:end -->

## Notes
