# BRIEF - SPLIT THE ONE BIG TEST FILE - 21 DEC 2026

**Decided:** by the BLACK UMBRELLA GROUP Claude chat under AD-AIOS-164 (Founder 21 Dec 2026: "things like these
shouldnt need me"), from the Night shift messy-code check of 19 Dec (finding 1, priority 24, the recommended choice).
Clean-up only: no game, word, picture or rule changes.

| # | Work |
|---|---|
| 1 | Split `tests/run_tests.gd` (17,359 lines, 372 checks) into one file per chapter or feature under `tests/`, each about the size of the chapter it checks, with a small runner that runs them all in the same order |
| 2 | Every one of the 372 checks still runs exactly once and still passes; record the count before and after in the task note |
| 3 | No change to anything under `game/`; no new package or tool |

`Needs: none`. Checks: the full test run before and after (same 372 checks, all pass). Public checks A-F.
