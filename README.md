# AxioM — Equation Showdown v0.1.0

This standalone HTML build replaces Target Number as the active AxioM prototype.

## Run
Open `index.html` in a modern browser, or upload it to a static web host. No server, build commands, dependencies or external assets are required. On GitHub Pages, publish the folder containing `index.html`. The build is local-only; it does not implement online multiplayer or accounts.

## Play
1. Choose 2–8 total players, an AI difficulty, match format, starting chips and construction timer.
2. Pay a one-chip ante. Receive a private number and two public numbers. Special draws are public and replaced by a number; choose which + or − to replace if you draw ×. Division is protected.
3. Check, call, raise or fold. A third public number arrives after the first street; another betting street follows.
4. Build a Low (target 1) or High (target 20) equation using all numbers and retained operators. Tap cards in sequence. Select √ before a number to apply it. Save the equation; optionally switch tabs and build the other one.
5. Declare Low, High or Swing (requires both expressions). Review results and continue.

## Prototype rule decisions
- Fixed raises of two chips, at most two raises per street, capped at the smallest active stack at the start of that street. There are no side pots.
- No parentheses or number concatenation. Each root applies to a distinct number. Duplicate × cards can replace both + and −; extras are discarded. All special draws are replaced by number draws, including specials encountered in the private deal.
- A Swing must win both categories outright, including tie-breaks. Failed Swings are removed from both categories before payouts. If no declaration is eligible, refund all round contributions. Odd chip goes to High, with seat-order rotation for any tied split.
- If the timer expires, the currently selected valid saved expression is declared, or the other saved expression if available; a valid current draft is automatically saved. Swing always requires explicit declaration. No saved valid expression means no declaration.
- High tiebreak: highest number, then Gold > Silver > Bronze > Black. Low: lowest number, then reversed colors. Floating-point values are compared with a small tolerance (1e-9).
- Classic ends at a chosen round count; Survival ends when one player remains; Tournament ends when three or fewer survive. Human elimination ends the local match.
- AI decisions are heuristic; bots do not read the human's private cards. All chips are virtual, free, and non-transferable.

## Interface
Recreated from the recovered WorD styling: slate gradient panels, rounded controls, compact navigation, typography and an AxioM-specific electric-blue accent. Four art styles, local statistics, match history, responsive layout. No external network requests. Theme and statistics persist where browser local storage is available.

## Validation
JavaScript syntax checked. The HTML was loaded in Chromium using an in-memory test page because direct file navigation is blocked in the test environment. Tested actual UI controls through a full round and simulated 120 matches / 1,114 settled rounds with 2–8 players across three AI difficulties, checking valid solver outputs, chip conservation, nonnegative balances and duplicate card IDs. Includes special draws, folds and successful/failed Swings. Live multiplayer, account integration and ranked play remain future work. This is a prototype, not a balanced release.
