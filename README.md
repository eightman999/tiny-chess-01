![Banner](./.github/banner.svg)

# tiny-chess-01 — a chess engine in 3,895 bytes of Python

[![make.fun tiny-chess-01](https://make.fun/badge/tiny-chess-01.svg)](https://make.fun/bounty/tiny-chess-01)
[![rank](https://make.fun/badge/tiny-chess-01/eightman999/tiny-chess-01/rank.svg)](https://make.fun/bounty/tiny-chess-01)
[![reward](https://make.fun/badge/tiny-chess-01/eightman999/tiny-chess-01/reward.svg)](https://make.fun/bounty/tiny-chess-01)

An entry for [make.fun's tiny-chess-01](https://make.fun/bounty/tiny-chess-01):
the strongest chess engine that fits in 4,096 bytes of Python 3.13
(standard library only), playing through the make.fun env.

## The engine

`main.py` is the whole engine. It is an LZMA-packed build of a readable
source: a 0x88-board alpha-beta searcher with

- quiescence search (captures, promotions, check evasions) with delta pruning
- a transposition table of packed ints, killers, history and MVV-LVA ordering
- null-move pruning, late-move reductions, check extensions, mate-distance
  pruning and iterative deepening under a fixed node cap (60,000 nodes —
  never a clock, so replays play the same moves)
- incremental Zobrist hashing and incremental material / piece-square
  evaluation with a tapered king term and the bishop pair

The packed file decompresses to the exact source it was built from;
compression and its unpacker are counted in the 3,895 bytes.

## Size

- `main.py`: 3,895 bytes (cap 4,096)
- whole repository snapshot: under the 8,192-byte cap, no file over 4,096

## Play

The program reads the trial brief at `MAKEFUN_PROMPT_FILE`, talks to the
env at `MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`) and exits when every
game is over. Locally it is graded with the kit's `makefun grade-local`.

---

Support this work: [GitHub Sponsors](https://github.com/sponsors/eightman999)
