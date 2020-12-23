# Overview

**As you read the following, please bear in mind that compatibility settings are still a work in progress.**

Chip's Challenge exists in several different forms, and while the _general_ gameplay is the same throughout, it's possible for the subtle differences to make or break levels (especially custom ones).  The three primary "rulesets" are:

- **Lynx**: Rules used by the original game, Chip's Challenge for the Atari Lynx.
- **MS**: Rules used by the game most people actually know, Chip's Challenge for Windows, a port made independently by Microsoft.
- **Steam**/**CC2**: Rules used by Chip's Challenge 2 for Windows, a sequel made by the original developer and eventually released on Steam.  Note that there's also a release of Chip's Challenge 1 on Steam, which uses the CC2 engine but contains all the original levels.

Steam and Lynx play very similarly, but a couple changes were made to accommodate new CC2 elements, and those can impact levels designed for Lynx.  (Even the Steam release of CC1 has a couple minor fixes to levels that would be impossible under CC2 rules!)  MS plays superficially the same way, but major parts of its design are fundamentally different — for example, objects move instantly rather than smoothly sliding between tiles as in Lynx, which impacts the timing of when buttons are pressed.  Many early community levels were designed for MS rules; later the community would create Tile World, a CC1 emulator supporting both the Lynx and MS rules, after which the community generally considered Lynx to be the preferred ruleset.

Lexy's Labyrinth seeks to emulate the Steam release (which the developer considers to be canonical), _but_ it also wants to be able to play the vast collection of existing community levels that were created before the Steam release even came out.  Thus, Lexy's Labyrinth offers 5 broad compatibility modes:

**Lexy** is the default mode.  It emulates Steam rules _mostly_ faithfully, but with a few changes for quality-of-life reasons and fixes to behavior that the developer considers to be bugs in Steam.  This mode also detects and automatically fixes some patterns in CC1 levels that would break with Steam rules.

**Steam/CC2** mode attempts to replicate the Steam rules more closely, at the cost of some possible gameplay frustrations.  Bugs in CC2 are not emulated.  Note that the game may not appear to run as smoothly; this is not an error in Lexy's Labyrinth, but a direct consequence of the way CC2 is designed.

**Steam/CC2 (strict)** mode extends normal Steam mode by attempting to emulate some bugs, as well.

**Lynx** mode strives to replicate the experience of the original Lynx game.  The behavior of CC2 levels in this mode is...  well, largely arbitrary.

**Microsoft** mode is, moreso than any other, a _best-effort_ attempt to recreate the experience of playing the Microsoft version of Chip's Challenge.  This exists more for nostalgia purposes than anything; none of the changes especially improve the gameplay, and the Microsoft rules are too fundamentally different to implement faithfully.

Please note that _no_ mode is guaranteed to be 100% compatible with any ruleset, and in particular, Lexy's Labyrinth is not guaranteed to be suitable for speedrun purposes.  That said, bug reports are always welcome; compatibility issues will only be rejected if fixing them would require disproportionate amounts of effort to replicate very obscure behavior.

You are also welcome to mix and match individual compatibility flags and see what happens.

# The Lexy ruleset

The default "Lexy" ruleset is the Steam ruleset, with the following deliberate changes.

- The game runs at 20 tics per second, as with Lynx, rather than Steam's 60 FPS.  (Wiring still updates at 60 FPS.)  This avoids a number of subtle and frustrating pitfalls with the Steam version, such as the possibility of becoming "misaligned" and unable to step off of a force floor in seemingly arbitrary cases, or the "jitter" visible when pushing blocks.

- The main loop is different.  Lynx and Steam have a decision phase, then an action phase (consisting of movement and cooldown).  Lexy has a cooldown phase, then a decision phase, then a movement phase.  This makes interpolation (animating the game smoothly at higher framerates) easier

- CC2 bugs are not replicated.  Known omitted bugs include spring mining and basically anything to do with the hook.

# Individual compatibility flags

## Steam and Lynx

### Use Lynx-style main loop

`use_lynx_loop`

## Steam/CC2 only

### Run at 60 FPS

`emulate_60fps`

## Steam/CC2 (strict)

## Lynx only

### Blue tanks ignore blue buttons while sliding

`sliding_tanks_ignore_button`

## Chip's Challenge 1

### Fix loaded recessed walls

`auto_convert_ccl_popwalls`

### Fix loaded blue walls

`auto_convert_ccl_blue_walls`

## Microsoft

## Not used in any mode

### Recessed walls trigger when stepped on

`popwalls_react_on_arrive`

This was the behavior in all versions of Chip's Challenge 1, but CC2 changed them to trigger when stepped _off_ of (probably to match the behavior of turtles).  The change only makes a difference in one case: when an actor _starts on_ a recessed wall and then steps off of it, the recessed wall will become a wall in CC2 but stay unchanged in CC1.  This breaks some CCLP levels.

Since the "double recessed wall" tile fixes this problem without changing the rules of the game, it's used instead.