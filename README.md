# Albert

A small, readable UCI chess engine in safe Rust (~1,500 lines, no dependencies).
Designed to be easy to test, and easy to extend.

Rust 1.70+ is required.

## Build

    cargo build --release          # binary: target/release/Albert
    cargo test --release           # perft + hash-consistency tests: RUN THESE FIRST

Option: `Hash` (MB, default 16).

## What's inside

| Part | Approach |
|---|---|
| Board | 64-square mailbox, `Copy` struct, make by copy (no unmake needed) |
| Moves | pseudo-legal generation + king-safety filter; 16-bit packed moves |
| Hashing | incremental Zobrist keys |
| Search | iterative deepening, negamax alpha-beta with PVS, quiescence, check extensions |
| Pruning | transposition table, null move, reverse futility, late-move reductions |
| Ordering | TT move, MVV-LVA, killers, history |
| Eval | material + piece-square tables, tapered king, bishop pair, tempo |
| Time | soft/hard limits from `wtime/btime/winc/binc/movestogo/movetime` |
| Draws | repetition and fifty-move rule |
