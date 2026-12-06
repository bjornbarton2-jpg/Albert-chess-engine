# Albert

A small, readable UCI chess engine in safe Rust (~1,500 lines, no dependencies).
Designed to be easy to test, easy to submit to rating lists, and easy to extend.

Rust 1.70+ is required.

## Build

    cargo build --release          # binary: target/release/Albert
    cargo test --release           # perft + hash-consistency tests: RUN THESE FIRST

Then, from any UCI GUI (Arena, Cute Chess, Lucas Chess) add `Albert`, or try it by hand:

    $ ./target/release/Albert
    uci
    position startpos moves e2e4
    go movetime 1000
    go perft 5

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

## Before you release it (CCRL-style checklist)

1. Change `AUTHOR` in `src/uci.rs`, and check the name `Albert` isn't already used by another engine.
2. `cargo test --release` passes (perft proves move generation is correct).
3. Play it against itself and against a few known engines with cutechess-cli to make sure it never
   crashes, loses on time, or plays illegal moves, e.g.:

       cutechess-cli -engine cmd=./Albert name=Albert -engine cmd=stockfish name=sf option.UCI_LimitStrength=true option.UCI_Elo=1800 \
         -each proto=uci tc=10+0.1 -rounds 100 -games 2 -repeat -concurrency 2 -pgnout games.pgn

   Use that result to quote a rough Elo in your announcement.
4. For each change you make later, A/B it with an SPRT test (cutechess-cli `-sprt` or OpenBench).
5. Build release binaries for Windows x86-64 and Linux x86-64
   (`--target x86_64-pc-windows-gnu`, `--target x86_64-unknown-linux-musl`).
   Don't use `target-cpu=native` for binaries you distribute.
6. Publish a tagged GitHub release with the binaries and source, then post in the TalkChess
   new-engines forum with: name, version, author, country, "UCI, classical eval", download link,
   and your rough Elo estimate.

## Where the Elo is (suggested order)

1. Bitboards + magic bitboards for move generation (big speed-up)
2. Aspiration windows, SEE-based capture ordering, history malus, countermove heuristic
3. Better eval: pawn structure, mobility, king safety, passed pawns
4. Tune eval parameters with Texel tuning or self-play data
5. NNUE evaluation
6. Multi-threaded search (Lazy SMP)
