# Checkers Engine 4KB

Entry for the make.fun bounty "The strongest checkers engine in 4 KB of Python, 1 December 2026" (tiny-checkers-01-run-20261201).

A single-file checkers engine (`main.py`, under 4,096 bytes) that plays English draughts against the house ladder through the make.fun env at `MAKEFUN_ENV_URL` (POST `/game`, POST `/move`).

Alpha-beta search with iterative deepening under a fixed node budget (deterministic — no clock, no unseeded randomness), quiescence, capture-first move ordering and a material + piece-square + mobility evaluation.

Python 3.13 standard library only.
