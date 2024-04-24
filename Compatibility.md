# Overview

**Chip's Challenge**¹ has had several releases, and while the _general_ gameplay remains the same, each version of the game has subtle different behavior (or bugs) that can make or break particular levels — especially custom ones.

The behavior of each release is called a "ruleset", and is generally referred to by the name of the platform it was released on.  Lexy's Labyrinth supports three rulesets to varying degrees.

## Steam

The rules from [Chip's Challenge 2](https://store.steampowered.com/app/348300/Chips_Challenge_2/), thusfar only available on Steam.  The ruleset is sometimes also called **CC2**, but that's a little misleading since there's also a [Chip's Challenge 1](https://store.steampowered.com/app/346850/Chips_Challenge_1/) release on Steam that uses the same engine, so the rules are perfectly suitable for both games.

This ruleset has the best support by far.  Lexy's Labyrinth has three compatibility modes based on the Steam rules:

**Lexy** is the default mode, reflected by having all compatibility flags turned off.  It's modeled after the Steam rules (which the developer considers to be canonical-ish), but with some bugs fixed and some small tweaks to fix aesthetic issues or confusing edge cases in the game's behavior.  This mode also detects and automatically fixes a few design patterns in CCL/DAT-format levels (designed for Lynx or MS) that would otherwise break under Steam rules.

If a level can be solved in the original Steam engine, it can _almost certainly_ be solved under Lexy rules.

**Steam** is a middle-ground compatibility mode for Steam.  It plays the game more faithfully, but preserves fixes for bugs that _should_ make the experience strictly better (and have very low risk of making levels unsolvable or more difficult).  It also preserves the automatic fixes to CCL levels.

**Steam (strict)** adheres to Steam rules as closely as I know how, bugs and all.  This mode is intended to faithfully play back recorded solutions, but is not really recommended for general play.


## Lynx

The very first iteration of the game was Chip's Challenge for the Atari Lynx, an ill-fated handheld system from the 80s.  The Steam rules are still broadly similar to the original Lynx rules, but with some changes to accommodate new puzzle elements added in CC2.

Complicating the situation somewhat is that many players' experience with "Lynx" rules are actually with the Lynx mode from Tile World, a Chip's Challenge emulator written many years later and which is not perfectly bug-for-bug compatible.  Where the two diverge, Lexy's Labyrinth's **Lynx** mode prefers to target the original Lynx behavior, even at the cost of compatibility with recorded solutions.


## Microsoft

The best-known release of Chip's Challenge was the Windows port released in Microsoft Entertainment Pack 4 and later the Best of Windows Entertainment Pack (or BOWEP).  Unfortunately, this port was dramatically different from the source material — objects move discretely rather than smoothly animating (or animating at all), the rules for where monsters can step are different, and there are a number of significant bugs around movement.

Lexy's Labyrinth does have an **MS** mode, but it's relatively superficial.  It should reasonably replicate the experience of playing the Microsoft port, but there are several fundamental design differences that cannot be covered by compatibility flags in any practical way.  MS compatibility is considered a low priority.


----

The _vast_ majority of levels should work under Lexy mode.  If you suspect a level is unbeatable with the default behavior (or it's listed in [[Known Broken Levels]]), try using the rules for the game it was designed for.

Please note that _no_ mode is guaranteed to be 100% compatible with any ruleset (though Steam should get pretty close), and in particular, Lexy's Labyrinth is **not** guaranteed to be suitable for speedrun purposes.  That said, bug reports are always welcome; compatibility issues will only be rejected if fixing them would require disproportionate amounts of effort to replicate very obscure behavior.

You're also welcome to mix and match individual compatibility flags and see what happens, especially if you like the Lexy experience and want a particular level to work with minimal changes.


# Status

The only way to measure compatibility is against testcases.  Thankfully, the Steam releases of Chip's Challenge 1 and 2 come with "replays" (recordings of player input) embedded in all the levels, and the community has a [public archive](https://davidstolp.com/old/chips/tws/) of best known solutions to Chip's Challenge 1 for both Lynx and MS rules.  So a reasonable way to measure compatibility is by simply playing back these recordings under the appropriate mode and seeing if the level is solved by the end.  If the game doesn't behave the same way as it did when the recording was originally made, the player will generally end up in the wrong position, and either bumble around until the recording runs out or just run directly into something fatal.

Current status, as of sometime in April 2024:

**Steam (strict)** — Successfully plays back all 200 levels of Chip's Challenge 1, all 200 levels of Chip's Challenge 2, and 199/200 levels of [Chip's Challenge 2 Level Pack 1](https://wiki.bitbusters.club/Chip%27s_Challenge_2_Level_Pack_1).  The sole outlier is [Bringin' Down the House](https://wiki.bitbusters.club/Bringin%27_Down_the_House), a level based around using the hook on force floors.

There is also a very large and raucous pack called CC2LP1-Voting, a collection of all 1400 levels that were submitted for possible inclusion in CC2LP1.  Many of these even rely on obscure CC2 bugs.  LL still manages to successfully play back 1328/1400, or 94.9%.

**Lynx** — Successfully plays back all but 36~40 of the solutions for Chip's Challenge 1, CCLP1, CCLXP2, CCLP3, and CCLP4, a total of ~706/745 levels, or around 95%.

**MS** — Absolute garbage.  Barely plays back anything but the simplest levels.


# Lexy mode

The default Lexy ruleset is _very_ similar to the Steam ruleset, and can even successfully play back the vast majority of CC2 and CC2LP1 solutions.  The differences are very subtle and mostly affect obscure behavior that would be surprising or feel unfair to a casual player.  You can find a full list by just looking for the compat flags that are turned on in Steam mode, but the most obvious changes are:

- The game updates 20 times per second, like Lynx did, rather than Steam's 60.  (Wire still updates at the Steam rate.)  This fixes some inherent visual glitches and prevents an obscure issue in Steam where a player can become trapped on a force floor loop.

    Note that Lexy's Labyrinth always _animates_ at your monitor's refresh rate, regardless of compatibility mode; this is only about how frequently objects interact.

- The hook's behavior has been simplified; it can't "catch" on moving objects and prevent you from moving.  The advanced (and awkward) "hook slapping" and "monster hooking" techniques are not possible.

- Blue tanks on clone machines don't turn around when a blue button is pressed.

- Pushing a block off of a recessed wall will turn the recessed wall into a normal wall, but in some circumstances, Steam rules cause you to follow the block _onto_ the wall (so-called "[spring mining](https://wiki.bitbusters.club/Spring_mining)").  Since this causes a softlock even in the level it's named after, it's not possible in Lexy mode.

- Levels in CCL format are adjusted slightly on load to make some common constructions work with CC2 rules.


# Individual compatibility flags

## Level loading

### Recessed walls under actors in CCL levels are left alone
`no_auto_convert_ccl_popwalls` — Steam (strict only), Lynx, MS

In Lynx, recessed walls changed into normal walls when they were stepped _onto_, but the Steam release changed this to when they're stepped _off of_.  (Likely to match the behavior of turtles, which would look strange if they vanished when stepped on.)  This rarely affects gameplay, except when a level begins with an actor already placed on a recessed wall.  Under Lynx rules, the actor could leave without affecting the recessed wall, so it could be stepped on again; Steam rules would leave behind a wall, which could make the level unbeatable.

By default, when this construct appears in a CCL level, it's fixed by replacing the recessed wall with a custom "doubly recessed wall" tile, which reverts to a standard recessed wall when stepped off of.  This flag disables that fix.

### Blue walls under blocks in CCL levels are left alone
`no_auto_convert_ccl_blue_walls` — Steam (strict only), Lynx

In Lynx, it was possible to push a block off of a fake blue wall.  Arguably, this was a bug, since it wasn't possible to push a block off a regular wall, and Steam fixed it.  Unfortunately, some old levels rely on this behavior.

By default, when this construct appears in a CCL level, it's fixed by replacing the blue wall with a recessed wall.  This flag disables that fix.

## Basic game functionality

### Actors may cooldown twice in one tic
`allow_double_cooldowns` — Steam, Lynx

When an actor starts to move, it's given a "cooldown", a number of tics before it'll be able to move again.  Most commonly this is 4, meaning it takes ⅕ of a second to take a single step.  Every actor's cooldown is decreased by 1 at the end of each tic, and when it reaches 0, the actor may try to move again.

Under some circumstances (usually when the actor is moved by some external force), Lynx and Steam will decrease an actor's cooldown in the middle of a tic.  That causes the actor to cool down _twice_ in the same tick, because it also cools down at the end of the tic along with every other actor.  The effect is that an object will jump ahead of where it should be, and arrive in its new tile one tic earlier.  This is why pushing blocks in CC2 looks off; the block skips ahead by a step, so it's slightly ahead of the player, and then it waits for a moment for the player to catch up to it before pushing it again.

This is also why actors move into traps at double speed in Lynx: the trap performs an extra cooldown.

This all seems to be an oversight, so by default Lexy's Labyrinth will never let an actor cool down more than once per tic.  This flag restores the original behavior.

### Actors teleport immediately after moving
`no_separate_idle_phase` — Steam

The original Lynx game updates actors in two passes.  First, every actor moves and cools down.  Then, every actor "idles" — it's affected by whatever terrain it's standing on (as long as it's finished moving).  That looks like this:

move A / move B / move C / idle A / idle B / idle C

In the Steam release, these were collapsed into a single pass: every actor moves, cools down, and idles before the next actor is processed.  That looks like this:

move A / idle A / move B / idle B / move C / idle C

Surprisingly, this creates a problem with pushing blocks through teleporters.  On the tic the player steps on the teleporter, we have the following situation:

- The player is moving onto the teleporter, and has a cooldown of 1.
- The block is moving _out_ of some destination teleporter, onto some cell C, and has a cooldown of 1.

If the block moves first, then it will cool down and fully "arrive" in C.  Then the player will "arrive" in the teleporter and be allowed to teleport to the destination, since she's allowed to push the block.

But if the _player_ moves first, then the player will "arrive" in the teleporter first, and _not be able_ to teleport to the same destination!  This is because the player can only teleport if she's able to continue out of the teleporter, and the game sees that there's a block which _is still moving_ in the way.  The player can't immediately push a moving block, so that destination is considered blocked, and she'll go somewhere else instead (or not teleport at all!)

Comically, this situation is "fixed" in the Steam release by the _previous_ change; a pushed block is always a tic ahead of the player, so it'll finish moving in time for the player to teleport.

Obviously being unable to push blocks through teleporters is extremely bad, and behavior that depends on actor order is not ideal either, so Lexy's Labyrinth defaults to the Lynx update structure.  This flag restores the Steam behavior.  I can only assume it was changed experimentally to "simplify" the update loop, and then kept when it didn't seem to break anything, because the primary fallout was covered up by a different bug.

### Players always move last
`player_moves_last` — Lynx, MS

Surprisingly, both editions of Chip's Challenge 1 agree on one thing: the player should always update last.  Lexy's Labyrinth defaults to the CC2 behavior, where players are placed within the update order the same way as every other actor.

### Players can't be trampled when standing on items
`player_protected_by_items` — Lynx

Most monsters (including all CC1 monsters) are blocked by items, so logically, a player can't be killed by monsters if she's standing on an item.  In Lynx you always pick up an item you step onto, so this only matters in mid-step, or if you start a level already standing on something.

Unfortunately, this would create some degenerate behavior in CC2; you could simply drop an item and become immortal.  Since this comes up very rarely in Lynx anyway, Lexy's Labyrinth defaults to the CC2 behavior, where monsters will kill you before even noticing you're standing on a pair of boots.  Use this flag if you'd like to be able to inscribe Elbereth.

### Players can't be trampled at decision time
`player_safe_at_decision_time` — Lynx

This is the other half of the previous flag.  In CC2, monsters can't wait until they actually move to kill the player, or the player could be protected by an item.  So instead, if a monster even _checks_ whether it can move into a cell and it sees the player (before an item), the player dies instantly.

This is a little weird, of course, and it's not the case in Lynx.  But for the sake of CC2 gameplay, it's also the default in Lexy's Labyrinth.

This flag has no effect unless `no_early_push` ("Pushing blocks happens at move time") is also enabled.

### Game runs at 60 FPS
`emulate_60fps` — Steam

Run at 60 frames per second like Steam, rather than the 20 tics per second of Lynx.

The difference is subtle.  I suspect that Steam tripled the game update rate because the rendering is tied to the game update loop.  (Wire also updates 60 times per second, and it propagates one tile per tic, so it might be noticeably slower at Lynx speed.)  Speeds within the game itself were also tripled, so for example, a normal move gets a cooldown of 12 frames instead of 4 tics, and finishes in the same amount of time.  Actors also only get a chance to move every third frame, so it _seems_ like everything happens at the same speed.

Unfortunately, this scheme has some cracks.  For example, if the player starts the level on a force floor loop, she'll start moving on the _first_ frame of the game.  Normally, she could step sideways off of a force floor, but she can only do this just after landing on a force floor tile.  But since she started moving on the _first_ frame and her input is only checked every _third_ frame, and since force floors take six frames to move her, she'll never actually be aligned to a tile on the same frame as she's allowed to try to move, and she'll be trapped indefinitely.

Since this causes obscure bugs and the Lexy's Labyrinth renderer is decoupled from the update speed, it defaults to Lynx speed, which is what Steam is trying to emulate anyway.

Note that the display will update at your monitor's refresh rate (possibly _faster_ than Steam!) regardless of this flag.

### Game reuses slots in the actor list
`reuse_actor_slots` — Lynx

In Lynx, if an actor is destroyed and then a new actor is spawned, the new actor will take the place of the destroyed one.  In Lexy's Labyrinth and all other versions, new actors are always added to the end of the list.

The difference is very minor and unlikely to affect normal play, but the change in actor order does affect demo playback.

### Animations use Lynx duration
`force_lynx_animation_lengths` — Lynx

Here, "animation" refers to things like water splashes or explosions, which play out an animation and then automatically disappear.  For some reason, Lynx adjusts the lengths of those animations so that they always end on an odd-numbered tic.  It's not clear why.


## Tile behavior

### Tiles react when approached
`tiles_react_instantly` — MS

Tiles generally take effect when an actor _finishes_ moving into them, at which point they become, visually, on the tile.

Because the Microsoft port didn't animate movement (all moves were immediate and then followed by a brief delay), tiles likewise took effect immediately.

This may cause unexpected visual behavior unless animation is disabled (which is not yet implemented).

### Random force floors are actually random
`rff_actually_random` — MS

In Lynx and Steam, the behavior of random force floors is not actually very random — random force floors use the same sequence of four directions in a loop.  A level in Chip's Challenge 2 even specifically relies on this and requires the player to learn and exploit the order.

The Microsoft port takes "random" to heart and consults an RNG.

The MS behavior seems more expected, but since it makes a canonical level effectively unplayable, Lexy's Labyrinth defaults to the predictable sequence.

### Players can't override backwards on a force floor
`no_backwards_override` — Lynx

The player is allowed to step off of a force floor in any (other) direction, but in Lynx, this ability was specifically restricted to stepping off _sideways_.  It's not clear why, and Lexy's Labyrinth defaults to the CC2 behavior.

### Force floors don't trigger on the first tic
`force_floors_inert_on_first_tic` — Lynx, MS

The CC1 implementations agree: on the first tic of the game, force floors don't do anything, even to actors that start out on force floors.

### Traps eject faster, and even when already open
`traps_like_lynx` — Lynx

You might expect open traps to behave like plain floor, and in most versions of the game, they do.

But Lynx's implementation is a little buggy.  See, when something is stuck in a trap and then the trap is opened, it gets pushed out, similar to how actors in teleporters get pushed out automatically.  But in Lynx, traps push whatever's in them even if they're open the whole time.  The effect of this is that actors walk _into_ open traps at double speed (because an actor moving into a cell is considered to be in that cell, and the open trap does an extra cooldown every tic), and actors aren't allowed to turn on an open trap (because the open trap functions like a forced slide, which can't be overridden).

These are obviously bugs, so they are not enabled by default.

### Fake blue walls vanish on arrival
`blue_floors_vanish_on_arrive` — Lynx

In Lynx, a fake blue wall doesn't disappear until the player finishes stepping on it.  This is visually weird, since the player appears to be moving into something that looks very much like a wall, so it's not the case in any other version, or in Lexy's Labyrinth.

Note that this flag _does_ have some minor gameplay impact, since it causes blue walls to last longer and thus block monsters for longer.

### Green teleporters sometimes fail
`green_teleports_can_fail` — Steam (strict only)

CC2 has green teleporters, which pick a random other green teleporter in the level to exit from.  The _idea_ is to do this:

1. Get a list of all the green teleporters
2. Roll a random teleporter from that list
3. Roll a random exit direction
4. Try that exit on that teleporter, then other exits from the same teleporter
5. If that didn't work, continue trying other teleporters until you find an open exit

Unfortunately, there are two serious bugs in how this works in CC2.

- If a green teleporter has no usable exit, CC2 will move on to the next one (in reverse reading order, i.e., blue teleporter order) and try that instead.  Unfortunately it will give up completely as soon as it reaches the entry teleporter.  That means if the list of green teleporters is A B C D E F, an actor enters teleporter E, and the one chosen at random is C, the game will only check C and D and then reach E and give up!  It won't look at the others at all.  On average, it won't check half the teleporters in the level.

    (This only matters if green teleporters tend to become blocked on all sides, but that's not an unreasonable way to use them in a level — green teleporters surrounded by a couple recessed floors can force the player to visit several areas in random order, each only once.)

- CC2 seems to count up all green teleporters except the one you entered, then roll a random index up to that number.  But then when it goes to count up to the teleporter with that index, it _skips over_ teleporters that currently have an actor in them.  In most cases this will cause teleporters closer to the top of the level to be more likely than ones near the bottom.

Since the teleporter selection is random anyway, this misbehavior is only useful for replay compatibility, so it's limited to strict mode.


## Items

### Mines under non-player actors don't explode at level start
`no_immediate_detonate_bombs` — Lynx, MS

In Steam, when an actor starts the level already on top of a mine/bomb, both immediately explode.  This flag reverts to the original Lynx behavior, where the actor is left unharmed and the mine only explodes when something steps _onto_ it.

### Mines under players explode at level start
`detonate_bombs_under_players` — Steam

Obey the Steam behavior for mines even for players, by blowing them up and failing the level as soon as it starts.

Lexy's Labyrinth doesn't do this by default because it has no level design utility whatsoever, and some CC1 levels (that are otherwise playable under the default rules) do start the player on top of a mine.

### Bowling balls on cloners are destroyed when fired at point blank
`cloned_bowling_balls_can_be_lost` — Steam (strict only)

Contrary to appearances, the way a clone machine works is to attempt to eject the "template" that's already _on_ the clone machine.  If that's successful, a duplicate is made, and that becomes the new "template".  If the object can't move, nothing happens, no harm done.

CC2 introduces an oversight: if something (e.g. a block) is in front of a bowling ball cloner, then attempting to clone the ball will cause it to destroy the block, _and itself_!  Worse, the ball will report that it failed to move, so no duplicate will be made — meanwhile, the original ball turns into an explosion, animates, and disappears.  The result is an empty clone machine!

This obviously violates a number of player expectations, and probably designer expectations too, so it is banished to strict mode.


### Monsters ignore keys
`monsters_ignore_keys` — MS

In Lynx, blue keys could be "eaten" by monsters, red keys could be passed over by monsters, and green and yellow keys blocked monsters.  This behavior was retained (and made even more convoluted) in CC2.

The bobbins down at Microsoft didn't get this memo, probably because it virtually never comes up in the game, and so monsters can walk over every color of key with no effect.

Lexy's Labyrinth defaults to the CC2 behavior, since it comes up a bit more in CC2 levels.


## Blocks

### Pushing blocks happens at move time (block slapping is disabled)
`no_early_push` — Lynx, MS

"Block slapping" is the ability to push a block sideways as you walk past it, without ever moving into its space, by holding two directions at once.  It doesn't exist in the MS release, but it's frequently useful.

### Pulling blocks with the hook happens at decision time
`use_legacy_hooking` — Steam (strict only)

Steam prevents you from moving if you have the hook and you try to move away from a block that you can't pull (most commonly, because it's already in motion).  Steam also prevents you from moving if you try to move away from a _monster_ that's in motion.

This is horrendously unintuitive and makes the hook even worse than it already is, so it's banished to strict mode.  I'm not aware of any levels that make use of this behavior, or any good way you _could_ make use of this behavior, although I have seen a replay that relies on it.

### Ice blocks emulate pgchip rules
`use_pgchip_ice_blocks` — MS

"pgchip" is a binary patch to MSCC that [adds ice blocks to the game](https://wiki.bitbusters.club/Ice_block#Use_in_CC1).  However, they lack many of the extra abilities that CC2's ice blocks have, though they do have the unique ability to be pushed by teeth and blue tanks.

This flag attempts to emulate the pgchip behavior, and should only be used for levels intended to be played in pgchip.

### Blocks may be pushed off of blue (fake), invisible, and revealing walls
`allow_pushing_blocks_off_faux_walls` — Lynx

This one is fairly self-explanatory.

### Spring mining is possible
`emulate_spring_mining` — Steam (strict only)

Steam has a bug wherein the player can push a block off of a recessed wall and follow along behind it, even though the block's movement causes the recessed wall to pop up, resulting in the player walking directly onto a solid wall.

This is obviously not intended, and it even causes softlocks in the level it's named for, so onto the strict pile it goes.


## Monsters

### Blue tanks on cloners obey blue buttons
`tanks_always_obey_button` — Steam (strict only)

In Steam, blue tanks respond to blue buttons even if they're on clone machines.  This tends to make the clone machines not work so good any more and smells very much like a bug.

### Blue tanks ignore blue buttons while moving
`sliding_ignore_button_while_moving` — Lynx

In Lynx, pressing a blue button while a blue tank is in mid-motion will cause it to completely ignore the press and continue on in that direction.  Blue tanks are frequently intended to stay synchronized, so this is often very bad; it just doesn't come up much in the original levels, where blue tanks generally didn't cover much distance.

### Blobs use the Tile World RNG
`blobs_use_tw_prng` — Lynx

The random number generator changed between Lynx and Steam, which breaks demo playback.  This has no real gameplay effect, but there's no "Lynx (strict)" category, so.

### Teeth target the player's internal position
`teeth_target_internal_position` — Lynx

In CC2, both varieties of teeth respond to where a player _appears_ to be — that is, if a player has only just started to move, a teeth will move towards/away from the cell she's departing.

The original Lynx behavior was to use the player's internal position, which is always the cell being moved into, even if the move has only just begun.

This mostly affects demo playback, but the default behavior feels slightly better.

### Random force floors block monsters
`rff_blocks_monsters` — MS

For reasons no one can fathom, the Microsoft port forbids monsters from stepping onto random force floors.  All other force floors are fine.

### Bonking while sliding doesn't apply instantly
`bonking_isnt_instant` — Lynx, MS

Under CC2 rules, an actor that slides on ice headfirst into a wall will turn around _immediately_ and start moving backwards.  Under CC1 rules, the actor doesn't start sliding back until the next tic.

### Fire doesn't block monsters, except bugs and walkers
`fire_allows_most_monsters` — MS

Monsters are supposed to avoid fire, but for some reason the Microsoft folks decided to let them walk right into it and die instantly.  Except bugs and walkers, for some reason.

----

¹ **Chip's Challenge** is a registered trademark of Bridgestone Media Group LLC, and is used here for purposes of identification only.  Not affiliated with, sponsored, or endorsed by Bridgestone Media Group LLC.