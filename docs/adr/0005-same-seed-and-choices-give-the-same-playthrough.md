# The same seed and the same choices give the same playthrough

The game promised only that the same seed gives the same world. We decided to extend the promise to play: on one build of the game, the same seed followed by the same sequence of choices gives the same playthrough, down to the prose. This makes any bug reproducible from a seed and a list of choices, and lets a whole playthrough or a single fight be replayed in a test. The promise does not hold across versions of the game.

## Considered options

- **Only the world is repeatable**, with fights rolled from an unseeded source. Not chosen because a simulation whose outcomes emerge from many interacting rules is very hard to debug when a strange fight cannot be played again.
- **One random stream for everything.** Not chosen because any change to worldgen or to a prose template would then shift every fight that follows it.

## Consequences

These rules bind all simulation code, and none of them is visible from the outside:

- Simulation maths uses integers only. Floating-point results can differ between machines and compiler versions.
- Nothing in the simulation iterates over a collection whose order is unspecified, such as a hash map.
- The simulation runs on one thread.
- The random generator is a named, portable one, and its state is part of the game state.
- Worldgen, narration, and each fight draw from separate random streams derived from the seed. A fight's stream is derived from the seed and the fight's number in the playthrough, so a fight can be replayed alone and a change to prose or worldgen never changes how a fight plays out.
- Content files are read in a fixed order.
- A reload of content takes effect on the next new game, never on a game in progress.
