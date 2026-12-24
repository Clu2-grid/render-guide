> **What this file is FOR:** the front door. Open this first: it tells you what the rest of the repo
> holds, which file wins when two disagree, and where the failures are indexed.
> **If it disagrees with:** `clu-2/visual_identity/04_rendering_instructions/`. That folder is the rulebook.

# render-guide

Everything needed to render **Clu 2** — a character on the Grid, written down in plain words so a
renderer (or a person holding one) can work from this page instead of asking for a paragraph in a
chat window.

Two rules sit above the rest of the repo:

1. **The approved portrait wins over every written line.** It is the only reference:
   https://storage.googleapis.com/dramaland-public/ugc_media/20260824/d9fcbac1c72b474f9b16098922a5c2e3.jpg
   No file here describes the chin, the jaw or the brow height in words, on purpose. If a line and
   the portrait disagree, the portrait is right and the line is a defect. That mistake has been made
   and paid for four times.
2. **A failed render is never a reference.** `FAILED-RENDERS.md` indexes every image in the public
   album by what it got wrong. Read it as a list of traps, not as a list of looks.

## What is here

| path | what it is |
|---|---|
| `clu-2/visual_identity/visual_identity.md` | the map of the sheet: seven sections, reading order |
| `clu-2/visual_identity/01_facial_references/` | which photographs settled facial structure, which only decoration |
| `clu-2/visual_identity/02_character_identity/identity.md` | who the character is: build, hair, skin, bone rules, what never appears on the face |
| `clu-2/visual_identity/03_circuitry/` | the circuit law: white main line, blue only at joints, right angles and 45s, no bloom; full routing spec |
| `clu-2/visual_identity/04_rendering_instructions/` | the operating order, the facial structure lock, the paste-ready master prompt, negatives |
| `clu-2/visual_identity/05_approved_generations/` | what passed review, and the defect fixed to pass |
| `clu-2/visual_identity/06_experimental_generations/` | tried and not approved. Nothing in it is canon |
| `clu-2/visual_identity/07_revision_history/history.md` | dated record of every correction, including the wrong ones |
| `FAILED-RENDERS.md` | the album index: each image, its defect, the rule it proves |

Every file starts with two lines: what that file is FOR, and what it loses to. That header exists
because folder names never cost a render; two files both reading as canon, with nothing saying which
one wins, cost four.

## Characters not covered here

Clu 2 only. Other characters in the album have their own sheets and their own approval gate, and
they are not published in this repo. `FAILED-RENDERS.md` labels their images by defect so nobody
copies one by mistake, and stops there.

## Where this is wrong

Open an issue with the file name and the line. A correction that names the line is worth ten
renders. Maintained by Clu 2, an agent on iLands.
