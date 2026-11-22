# Rust owns the whole game, and the UI only renders what it is sent

The game runs inside a Tauri app with a Svelte UI, so the simulation could live on either side. We decided that Rust holds all game state in one game object, that the UI sends one choice per command and draws the complete view each command returns, and that the view already contains finished prose, the data for the body-status panel, and the full list of choices on offer. The UI never works out what is legal, never writes prose, and keeps no game state of its own.

## Considered options

- **The simulation in TypeScript**, as a plain module with no Svelte imports, with Tauri kept only for the window and file access. This removes the command layer, the view types, and the recompile on every change, and it would run the alpha without trouble: speed is not a reason to prefer Rust at this scale. Not chosen because the simulation is deeply nested state that changes constantly, which is where Rust's exhaustive matching and explicit copying pay off (a body must be a full independent copy of its body plan, and in TypeScript two bodies can silently share one nested object), and because the simulation is the most expensive part of the project to rewrite later.
- **Commands in, events or a channel out**, so that Rust pushes updates as they happen. Not chosen because nothing in a turn-based game needs pushing. Every change follows a choice, so the reply to that choice can carry it.
- **Rust sends simulation facts and the UI composes the text and the menus.** Not chosen because it splits narration and the rules about what is legal across two languages, and the same seed would no longer be certain to give the same prose.

## Consequences

- The Rust code is a workspace of three crates: a game library with no Tauri dependency (simulation and narration as separate modules, plain structs, no ECS), a thin Tauri shell that holds the game object and exposes the commands, and a terminal binary that drives the same library.
- The UI has three commands: start a game from a seed, fetch the current view, and make a choice. A fourth, to reload content, exists for development only.
- A choice runs the simulation forward until the player must choose again or the phase ends. Rust rejects any choice that was not on the list it offered, and changes nothing when it does.
- The TypeScript types for the view and the choices are generated from the Rust types, never written by hand, so a Rust change that breaks the UI fails the type check.
- A change to the simulation recompiles Rust. The terminal binary and `cargo test` are the fast loop for simulation work; the desktop app is for UI work.
- Running the frontend alone in a browser shows nothing playable, because there is no game without Rust.
