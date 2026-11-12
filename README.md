# Simple Color Sort

**Ball sort and water sort puzzles for Unity that are generated, solved exactly and rated.**

Simple Color Sort deals a sort puzzle from your settings, then proves it can be sorted and works out its **par**, the
fewest moves it takes. It plays as ball sort (one piece a move) or water sort (the whole run of one colour a move), on
2 to 15 colours, and it can add tubes of different heights, locked tubes and hidden pieces. Every puzzle is rated 1 to 5
stars and 1 to 5 for Traps, and can be saved as a ScriptableObject, exported as a PNG or SVG picture, or played in the
included 3D demo.

*Documentation:* `Window > Living Failure > Simple Color Sort > Documentation` (offline HTML, in `Documentation/`).

---

## Ball sort and water sort

| Rule | A move |
|---|---|
| **One** (ball sort) | takes the top piece of a stack onto a stack that has room and is empty or has the same kind on top. |
| **Run** (water sort) | pours the whole run of one kind on top, as much of it as fits, onto a stack that is empty or has the same kind on top. |

A puzzle is sorted when every stack is empty or holds one kind, and no kind is split over two stacks. Boards go up to
15 kinds, stacks 2 to 12 pieces tall and 24 stacks. Every kind has one of 15 shapes as well as its colour, in the
pictures and in the demo, so colour-blind players can tell them apart.

---

## What makes it "verified"

- **The par is real.** The solver searches every position a puzzle can reach, so a 30-move puzzle really takes 30 moves.
- **Getting stuck is measured.** Every puzzle reports whether a player can reach a position that can never be sorted,
  and what share of its positions are such dead ends. `NoSoftLocks` only accepts puzzles where that never happens.
- **Two ratings.** Difficulty (1 to 5 stars) from the par and the dead ends, and Traps (1 to 5) for how easy it is to go
  wrong. Ask for either and the generator keeps dealing until it gets it.
- **Locks are part of the proof.** A locked tube's key colour never starts on a locked tube, so every lock can open.
- **Misses are reported.** When a target, a par window or a proof can't be met, the puzzle's notes say what happened and
  what you got instead.

---

## Quick start

1. Open **Window > Living Failure > Simple Color Sort > Color Sort Generator**.
2. Press **Presets**, pick one (for example *Classic/Ball sort*) and press **Generate**. Puzzles are dealt and solved on
   a background thread, with a progress bar and a Cancel button.
3. Read the analysis pane: the par, the difficulty and Traps, a picture of the puzzle, and a slider that steps through
   the best solution.
4. **Save** the selected puzzle as an asset, or the whole set as a pack, and **Export** PNG or SVG pictures.
5. Open `Scenes/SimpleColorSortDemo.unity` and press Play.

### From code

```csharp
using SimpleColorSort;

var settings = new SortSettings
{
    Kinds = 8,
    Rule = SortRule.Run,         // water sort: a move pours the whole run of one colour on top
    Locks = 1,
    TargetDifficulty = 3,        // keep dealing until it rates 3 stars
};
SortData puzzle = SortGenerator.GenerateVerified(settings);
Debug.Log($"Par {puzzle.Par} moves, {puzzle.Difficulty} stars, solvable: {puzzle.Solvable}");
```

Run your own game on it with the same rules the solver used, so your game always agrees with the par:

```csharp
SortPlay play = SortRules.NewGame(puzzle);
if (SortRules.TryMove(puzzle, play, 0, 8, out string reason))   // stack 0 onto stack 8
{
    if (SortRules.IsSolved(puzzle, play)) Debug.Log("Sorted!");
}
else Debug.Log(reason);                                         // why not: full, another colour on top, locked...
```

`SortGenerator` also has `Generate`, `GenerateBatch` and an `Async` version of each, which run on a background thread and
can be cancelled. `SortRules.Hint` gives the first move of a best way on from any position.

---

## The demo

One scene and one component, `SortDemo`, which builds everything in code: no prefabs, models, textures or audio files.
It opens on a welcome screen, then four modes:

| Mode | What you play |
|---|---|
| **Classic** | Plain ball sort and water sort. |
| **Locked** | Padlocked tubes that stay shut until you sort the colour shown on the padlock. |
| **Hidden** | Only the top of each tube shows, and the pieces under it turn over as you dig down. |
| **Odd Tubes** | Colours of different sizes in tubes to match, and short spare tubes. |

Each mode has **Endless** puzzles dealt to your choice of ball or water sort and difficulty, and a **Level Pack**. The
demo ships with 42 levels. Play has undo, restart, hints, a solver that can play the rest for you, a moves against par
score, and sounds and effects made in code.

Controls: tap or click a tube, then the tube to move to. U undo, R restart, H hint, F solve, M mute, Esc for the menu.

---

## Layout

```
SimpleColorSort/
├─ Runtime/
│  ├─ Api/               SortGenerator, SortPresets (and Auto), SortAudit
│  ├─ Data/              SortSettings, SortData
│  ├─ Generation/        the dealer (SortBuilder), Rng
│  ├─ Solving/           solver, difficulty and Traps
│  ├─ Rules/             SortRules and SortPlay: the play rules
│  ├─ Presentation/      SortExport (PNG and SVG), SortLook (colours and shapes)
│  ├─ ScriptableObjects/ puzzle asset, pack, IPuzzleProvider
│  └─ Demo/              3D board, game, HUD, hub, sounds, effects, HDRP look
├─ Editor/               Color Sort Generator window, analysis pane, inspectors, documentation menu, build look keeper
├─ Documentation/        offline HTML docs
├─ Generated/            the demo's four level packs
└─ Scenes/               the demo scene
```

Three assemblies: `SimpleColorSort` (the core, with no package dependencies), `SimpleColorSort.Demo` (Input System and
Unity UI, plus HDRP when it is installed) and `SimpleColorSort.Editor`.

---

## Requirements

- Unity **6000.6** or newer.
- **URP** (recommended), **HDRP** and the **Built-in** pipeline. The demo uses the active pipeline's default lit shader
  and keeps it in builds, and on HDRP it adds a small volume so it looks the same.
- Demo only: the Input System package (set Active Input Handling to *Input System Package* or *Both*) and Unity UI.

## Limits, honestly

- Up to 15 kinds, 24 stacks and stacks 12 pieces tall, and at most 2 locks (one needs 3 kinds, two need 5).
- Puzzles with no way to get stuck only exist on small boards: about 5 kinds with 2 spares, or 6 with 3. Hidden pieces
  ask for that by default, so bigger hidden boards need **Allow stuck**.
- Locks give a puzzle an order to work in but don't make it harder, measured.
- The solver has a state budget (1,000,000 positions by default, up to 5,000,000). Three spares on a big board, kinds of
  different sizes on more than 8 kinds, or spares taller than the stacks need the most, and **Auto** turns them down. A
  puzzle that runs past the budget is marked as not fully proven rather than guessed.
- Measured on a desktop PC: 6 kinds generate in about 10 ms or less, and the biggest boards in about half a second to 1.4
  seconds. A hint on a big board costs about as much, so the demo asks for hints on a background thread.

## Support

**livingfailuregames@gmail.com**. Please include your Unity version and, for anything about a particular puzzle, its seed
and settings, since a seed rebuilds the puzzle exactly.

Licensed under the Unity Asset Store EULA. © Living Failure.
