# Screenshots

Real terminal captures of the program running — not mockups. The
output is deterministic for a given input script, so re-take these
only if the console UI changes.

| File | What it shows | How it was produced |
| --- | --- | --- |
| `session.png` | Display Records after adding Teacher Ada (salary 50000), Student Grace (GPA 3.9), and cloning peep 1: the clone is still a Teacher with salary intact, above the main menu | Release build, menu inputs `1,1,Ada,50000` / `1,2,Grace,3.9` / `3,1` / `2`, captured in a dark terminal (90-column pty, DejaVu Sans Mono) |

Captured 2026-12-07 against commit `3618c1f`. The animated demo
lives at `docs/assets/demo.gif` (see Sample session in the README).
