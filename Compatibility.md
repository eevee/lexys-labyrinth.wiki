# Overview

**As you read the following, please bear in mind that compatibility settings are still a work in progress.**

**Chip's Challenge**¹ exists in several different forms, and while the _general_ gameplay is the same throughout, it's possible for the subtle differences to make or break levels (especially custom ones).  The three primary "rulesets" are:

- **Lynx**: Rules used by the original game, Chip's Challenge for the Atari Lynx.
- **MS**: Rules used by the game most people actually know, Chip's Challenge for Windows, a port made independently by Microsoft.
- **Steam**/**CC2**: Rules used by Chip's Challenge 2 for Windows, a sequel made by the original developer and eventually released on Steam.  Note that there's also a release of Chip's Challenge 1 on Steam, which uses the CC2 engine but contains all the original levels.

Steam and Lynx play very similarly, but a couple changes were made to accommodate new CC2 elements, and those can impact levels designed for Lynx.  MS plays superficially the same way, but major parts of its design are fundamentally different.  Many early community levels were designed for MS rules, as the original Lynx game wasn't readily accessible; later the community would create Tile World, a CC1 emulator supporting both the Lynx and MS rules, after which the community generally considered Lynx to be the preferred ruleset.

Lexy's Labyrinth seeks to emulate the Steam release (which the developer considers to be canonical), _but_ it also wants to be able to play the vast collection of existing community levels that were created before the Steam release even came out.  Thus, Lexy's Labyrinth offers 5 broad compatibility modes:

**Lexy** is the default mode.  It's modeled after the Steam rules, but with bugs fixed _and_ some small tweaks to avoid confusing edge cases in game behavior.  This mode also detects and automatically fixes some patterns in CCL-format levels (designed for Lynx or MS) that would break with Steam rules.

**Steam/CC2** mode replicates the Steam rules more faithfully, but keeps some bugfixes.  It also preserves the CCL fixes.

**Steam/CC2 (strict)** mode emulates Steam as closely as possible, bugs and all.  CCL fixes are _not_ applied, so those levels will load exactly as they were designed.  This mode is recommended for replay compatibility with Steam levels, but not for general play.

**Lynx** mode strives to replicate the experience of the original Lynx game.  The behavior of CC2 levels and elements in this mode is largely arbitrary.

**Microsoft** mode is, moreso than any other, a _best-effort_ attempt to recreate the experience of playing the Microsoft version of Chip's Challenge.  This exists more for nostalgia purposes than anything; none of the changes especially improve the gameplay, and the Microsoft rules are too fundamentally different to implement in their entirety.

The _vast_ majority of levels should work under Lexy mode.  If you suspect a level is unbeatable with the default behavior (or it's listed in [[Known Broken Levels]]), try using the rules for the game it was designed for.

----

Please note that _no_ mode is guaranteed to be 100% compatible with any ruleset (though Steam should get pretty close), and in particular, Lexy's Labyrinth is **not** guaranteed to be suitable for speedrun purposes.  That said, bug reports are always welcome; compatibility issues will only be rejected if fixing them would require disproportionate amounts of effort to replicate very obscure behavior.

You're also welcome to mix and match individual compatibility flags and see what happens, especially if you like the Lexy experience and want a particular level to work with minimal changes.

# Default deviations from Steam rules

The default Lexy ruleset is _very_ similar to the Steam ruleset, and can even successfully play back the vast majority of CC2 and CC2LP1 replays.  The differences are very subtle and mostly affect obscure behavior that would be surprising or feel unfair to a casual player.  The most obvious changes are:

- The game runs at 20 tics per second, like Lynx did, rather than Steam's 60 FPS.  (Wire still updates at the same rate.)  This fixes some inherent visual glitches and prevents an obscure case in Steam where a player can become unable to step off of force floors.

- The hook's behavior has been simplified; it can't "catch" on moving objects and prevent you from moving.  The advanced "hook slapping" and "monster hooking" techniques are not possible.

- Blue tanks on clone machines ignore blue button presses.

- Spring mining (a bug where the player can walk onto a recessed wall while pushing a block off of it) is fixed.

- Levels in CCL format are adjusted slightly on load to make some common constructions work with CC2 rules.

For full details, see the descriptions of the compatibility flags that are turned on in the Steam modes.  (Lexy mode has all flags turned off.)




The game runs at 20 tics per second, like the Lynx version, rather than Steam's 60 FPS.  (Wiring updates three times per tic, so circuits still run at the intended speed.)  This makes the game run more efficiently, fixes some visual artifacts like the jitter when pushing a block, and avoids an obscure issue in Steam where a player can become unable to step off of force floors.

The hook has been simplified.  In Steam, the hook activates while the player is deciding where to move, so it can prevent the player from moving at all (e.g. when trying to walk away from a block that's still in motion).  In Lexy mode, the hook activates as the player is actually moving, so it can never prevent you from moving.  As a result, "hook slapping" (pulling a block perpendicular to your movement) and "monster hooking" are not possible.

Blue tanks on clone machines ignore blue button presses.  In Steam, the next cloned tank would come out of the cloner, immediately turn around, and stop.  This seems like an oversight from a quality-of-life change made from Lynx, and the behavior is highly unintuitive.

If the player starts the level standing on top of a bomb/mine, nothing happens, rather than the player instantly losing.  This improves compatibility with CC1 levels and doesn't seem like a useful construction.

The main loop is slightly different.  Lynx and Steam have a decision phase, then an action phase (in which each actor moves, then cools down).  Lexy mode has a decision phase, then a movement phase, then a _separate_ cooldown phase.  This rarely matters, but I think it avoids a couple cases where interactions depend on actor order.


# Individual compatibility flags

## Level loading

### Don't fix populated recessed walls in CC1 levels
`no_auto_convert_ccl_popwalls` — Steam (strict only), Lynx, MS

In Lynx, recessed walls changed into normal walls when they were stepped _onto_, but the Steam release changed this to when they're stepped _off of_.  (Likely to match the behavior of turtles, which would look strange if they vanished when stepped on.)  This rarely affects gameplay, except when a level begins with an actor already placed on a recessed wall.  Under Lynx rules, the actor could leave without affecting the recessed wall, so it could be stepped on again; Steam rules would leave behind a wall, which could make the level unbeatable.

By default, when this construct appears in a CCL level, it's fixed by replacing the recessed wall with a custom "doubly recessed wall" tile, which reverts to a standard recessed wall when stepped off of.  This flag disables that fix.

### Don't fix populated blue walls in CC1 levels
`no_auto_convert_ccl_blue_walls` — Steam (strict only), Lynx

In Lynx, it was possible to push a block off of a fake blue wall.  Arguably, this was a bug, since it wasn't possible to push a block off a regular wall, and Steam fixed it.  Unfortunately, some old levels rely on this behavior.

By default, when this construct appears in a CCL level, it's fixed by replacing the blue wall with a recessed wall.  This flag disables that fix.

## Basic game functionality

### Use Lynx-style update loop
`use_lynx_loop` — Steam, Lynx, MS

Run slightly more faithfully to Lynx:

- Actors move, cool down, and teleport in a single pass, rather than having those happen in three separate passes.

- Actors might move twice in a single tic/frame when moved by some external influence, such as emerging from a clone machine or being pushed.  This can cause some visual artifacts, such as a block not quite being aligned with whatever's pushing it.

### Run at 60 FPS
`emulate_60fps` — Steam

Run at 60 FPS like Steam, rather than the 20 tics per second of Lynx.  This flag has no effect unless using the Lynx-style update loop.

### Tiles react instantly
`tiles_react_instantly` — MS

Have tiles respond to being stepped on as soon as a move is initiated, rather than waiting for its completion.  This may cause some unexpected visual behavior unless animation is disabled (which is not yet implemented).

## Items

### Don't immediately detonate populated mines
`no_immediate_detonate_bombs` — Lynx, MS

In Steam, when an actor starts the level already on top of a mine/bomb, both immediately explode.  This flag reverts to the original Lynx behavior, where the actor is left unharmed and the mine only explodes when something steps onto it.

### Detonate mines populated by players
`detonate_bombs_under_players` — Steam

Obey the Steam behavior for mines even for players, by blowing them up and failing the level as soon as it starts.

### Monsters ignore keys
`monsters_ignore_keys` — MS

## Blocks

### Player doesn't push at decision time
`no_early_push` — Lynx, MS

### Player pulls blocks at decision time
`use_legacy_hooking` — Steam (strict only)

### Emulate spring mining
`emulate_spring_mining` — Steam (strict only)

## Monsters

### Blue tanks and teeth can push ice blocks
`tanks_teeth_push_ice_blocks` — MS

### Blue tanks ignore blue buttons while sliding
`sliding_tanks_ignore_button` — Lynx

### Blue tanks on cloners respond to blue buttons
`cloner_tanks_react_button` — Steam (strict only)


----

¹ **Chip's Challenge** is a registered trademark of Bridgestone Media Group LLC, and is used here for purposes of identification only.  Not affiliated with, sponsored, or endorsed by Bridgestone Media Group LLC.