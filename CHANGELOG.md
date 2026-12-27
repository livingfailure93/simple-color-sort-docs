# Changelog: Simple Color Sort

All notable changes to this package.

---

## [1.1.0]

### Changed

- **A new look for the demo: a potion shop.** Ball sort's pieces are shiny balls with bigger shapes, and water sort's are
  bubbling potions, in tubes on a wooden table with starry wallpaper behind. A ball is 440 triangles, down from about
  950. The menus are lilac panels with brass, and real stars show the difficulty and the rating. Puzzles,
  seeds and saved level progress are unchanged.
- **The generator's pictures match.** The window, the inspectors, the PNG and SVG exports and the demo's mode cards draw the
  same balls and potions on a wooden shelf. Printable is still plain black on white.
- **The marked move is not shown by colour alone.** An arrow under the tubes points up where the pieces left and down where
  they went.
- **The answer key lists its moves in columns.**
- **For your code:** nothing is renamed or removed. `SortMeshes.Detail` makes the demo's meshes smoother for close-up pictures.

### Fixed

- **A message stays with its board.** One such as "That tube is full." could still show on the next puzzle.
- **The whole board is in view.** In the Generate window the picture could be taller than the space for it. It now fits the
  height too, and Zoom still enlarges it.
- **You can always reach the next puzzle.** In a narrow Inspector a long title pushed the ▶ button of a pack out of view.
- **"Can get stuck: 0% of the positions" now reads "less than 1%".** A few dead ends were rounded down to none.
- **Stars and letters have no seams.** Thin lines showed through them in exported pictures.
- **The demo no longer turns white in HDRP.** If its scene had been open in the editor before you pressed Play, HDRP had
  already made the light far too bright, and the demo made it brighter still. The demo now sets the light's brightness
  itself. Built-in and URP were never affected.
- **A long re-roll no longer locks the editor.** Hard settings could take half a minute or more; the puzzle and pack
  inspectors now show a progress bar with Cancel, and Cancel keeps the old puzzle. In code, `SortAudit.Reroll` also takes a
  CancellationToken.
- **Verify All says how far it got when you cancel it, not that every verdict was confirmed.**
- **The Generate window fits its space.** The settings column was wider than the window had planned for, which could push
  the right edge of the puzzle, with its Copy seed button, out of view.
- **Verify and Re-roll in the puzzle inspector leave the layout alone.** Their dialog or progress bar could make Unity log
  a layout error.

---

## [1.0.0]

First release.

### Puzzles

- **Two rules:** One (ball sort: a move takes the top piece) and Run (water sort: a move pours the whole run of one kind
  on top, as much as fits).
- **Boards:** 2 to 15 kinds, stacks 2 to 12 pieces tall, up to 24 stacks, with any number of empty stacks to work with.
- **Tubes of different heights:** kinds of different sizes, each dealt into a tube its own height (Kind spread), and spare
  tubes shorter or taller than the rest (Spare height).
- **Locked tubes:** up to 2 starting tubes that take no move on or off until their key kind is sorted, each with its own
  key, placed so every lock can open.
- **Hidden pieces:** only each tube's top piece shows at the start, and a piece shows once it reaches the top.
- Every kind has a colour and one of 15 shapes, so colour-blind players can tell them apart.

### Solving and rating

- An exact solver over every reachable position, locks included. It gives the **proven par**, one best solution, the
  number of best solutions with a completeness flag, whether a player **can get stuck**, and the share of positions that
  are dead ends.
- **Difficulty** (1 to 5 stars) from the par and the dead-end share, with bands measured over 1,463 puzzles, and
  **Traps** (1 to 5) from the dead-end share alone.
- A state budget (1,000,000 positions by default, up to 5,000,000). A puzzle that runs past it is marked as not fully
  proven, never guessed.

### Generation

- `SortGenerator.Generate`, `GenerateVerified` (keeps dealing until a puzzle is proven, solvable, inside the par window,
  free of dead ends when asked, and on its star and Traps targets) and `GenerateBatch`, each with a background-thread
  `Async` version that can be cancelled.
- Deterministic: the same settings and seed always give the same puzzle, and every puzzle stores the seed that made it.
- Every miss is written to the puzzle's notes. Nothing is quietly downgraded.
- 13 presets, and **Auto**, which fixes settings that fight each other and says what it changed. Every fix comes from a
  measurement.

### Playing

- `SortRules`: the play rules your game uses, the same ones the solver counted with. It covers moves, why a move isn't
  allowed, the legal moves, hints from any position (`Hint`), locks, the win check and a data validator.

### Editor

- The **Color Sort Generator** window: every setting with tooltips, a live warning of what Auto would change, presets, a
  seed you can keep, batches of up to 50 dealt on a background thread with progress and Cancel, Only on target, and Save
  as a puzzle or a pack.
- The **analysis pane**, in the window and in both inspectors: the verdict, a picture of the puzzle with a slider that
  steps through the best solution, hover to read a stack, zoom, the move list with Copy solution, the facts, and the
  generation report.
- **Export** as PNG or SVG: the colour view, a printable black on white sheet that draws every kind by its shape alone, or
  an answer key. A pack exports every puzzle with its answer key in one go.
- **Inspectors** with Verify (solve again and restamp the verdict) and Re-roll (a new puzzle from the same settings),
  including re-rolling every puzzle in a pack that missed its request.

### Demo

- One scene and one component, `SortDemo`, which builds everything in code with no prefabs, models, textures or audio
  files. The tubes are open at the front, so every piece shows without a glass shader.
- A welcome screen, then four modes: Classic, Locked, Hidden and Odd Tubes. Each has Endless puzzles dealt to your choice
  of ball or water sort and difficulty, and a level pack. The demo ships with 42 levels.
- Balls fly and water pours, locks open, hidden pieces turn over, with undo, restart, hints, a solver that can play the
  rest, and moves against par with a rating.
- Sounds and effects made in code, the same in every render pipeline.
- Works in URP, HDRP and the Built-in pipeline. On HDRP a small volume gives it the same look, and a build step keeps the
  demo's shader in builds so it never draws pink.

### Documentation

- Offline HTML documentation (Home, Quick Start, Generating, API Reference, Demos, Troubleshooting and About, plus a
  single-page version), opened from **Window > Living Failure > Simple Color Sort > Documentation**.
