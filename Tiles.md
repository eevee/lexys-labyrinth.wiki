Lexy's Labyrinth contains a wide variety of tiles, and understanding how to interact with them is crucial to your success — whether you're playing levels or designing them.

This is a basic overview; some tiles have very subtle advanced interactions, and some change their behavior in different [[Compatibility]] modes.  Links go to the [Bit Busters wiki](https://wiki.bitbusters.club/), which has more detailed documentation.

_(work in progress!)_

# What can go where

The collision rules are a bit wordy to spell out tile by tile, but they fall into a few general rules and then a handful of special cases.  To avoid repetition in the following descriptions, here's a summary.

"Impedes X" here means "does not allow X to move into it" — the usual term is "block", but that's already a thing!

For the purposes of this section, "normal creatures" means creatures that are not doppelgängers, rovers, or ghosts.

- Ghosts have completely unique rules that override everything else.  These are listed in full in the ghost entry below, but won't be mentioned again, to avoid having "(except ghosts)" written on nearly every line.

- Walls impede almost everything (except ghosts).  This includes normal walls, invisible walls, reveal walls, thin walls, illusory walls, fake popdown walls, toggle walls, and switch walls.

- Custom walls and steel block everything (_including_ ghosts).

- A number of tiles impede dirt blocks (but not other blocks) and normal creatures: items (except blue and red keys, which don't block anything), hearts, bonus candy, stopwatches, popwalls, doors (even with keys), illusory floors, both kinds of thieves, hints, sockets, and exits.

- An empty clone machine impedes dirt blocks, normal creatures, and real players.  Other blocks, doppelgängers, rovers, ghosts, and bowling balls can enter an empty clone machine, after which the clone machine will produce copies of them in the direction they're facing.

- Dirt and gravel impede normal creatures, as well as Cerise and Doppel Cerise (unless they have hiking boots).  Dirt impedes dirt blocks (but gravel does not).

- Popdown walls impede all kinds of blocks, but nothing else.

- The "no foxes" sign impedes Lexy and Doppel Lexy, but nothing else.  The "no bunnies" signs impedes Cerise and Doppel Cerise, but nothing else.

- Fire impedes normal creatures, except fireballs and yellow tanks.  Fireballs and ghosts are immune to fire; anything else will be destroyed (unless it has fire boots).

- Water impedes ghosts (unless they have a mermaid tail).

- Lilypads impede ghosts and fireballs (even with a mermaid tail).

- Canopies impede beetles and rovers, as well as blobs that are under an adjacent canopy.

New tiles added to Lexy's Labyrinth are designed specifically to impede one category of thing; to riff off of an existing tile; or to allow anything/nothing to pass.  In any case, they should not complicate things any further.

# Full tile list

## Fundamentals

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/lexy.png]] | Lexy | ✓ | ✓ | That's you!<br>Known as "Chip" in Chip's Challenge.
[[/tiles/cerise.png]] | Cerise |   | ✓ | That's also you!  Cerise can always walk normally on ice, even without cleats.  She can't step on dirt or gravel without hiking boots.<br>Known as "Melinda" in Chip's Challenge.
[[/tiles/floor.png]] | Floor | ✓ | ✓ | No special function.  Unlike other kinds of floor, it can contain wires.
[[/tiles/wall.png]] | Wall | ✓ | ✓ | Impedes everything.  Turns to steel when something holding foil bumps into it.
[[/tiles/hint.png]] | Hint | ✓ | ✓ | Shows a custom message while the active player stands on it.
[[/tiles/socket.png]] | Socket | ✓ | ✓ | Can't be opened until the required number of hearts is collected.  After that, can be opened by anything that can step on it.
[[/tiles/exit.png]] | Exit | ✓ | ✓ | Reach this tile to exit.  If there are multiple players, all of them must exit to beat the level.

## Terrain

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/letter-tile.png]] | Letter tile |   | ✓ | Displays a letter, number, or symbol.  Has no special function and generally acts like floor.
[[/tiles/floor.png]] | Invisible wall | ✓ | ✓ | Looks like floor, but is actually an invisible wall.  Briefly reveals itself when bumped into by a player, doppelgänger, block (except dirt blocks), rover, or bowling ball.
[[/tiles/floor.png]] | Hidden wall | ✓ | ✓ | Looks like floor, but is actually a hidden wall.  Permanently reveals itself when bumped into by something that can reveal an invisible wall.
[[/tiles/illusory-wall.png]] | Illusory wall | ✓ | ✓ | May be a real wall or only an illusion.  Its true form is revealed when it's bumped into by something that can reveal an invisible wall; other things can't pass over it, even if it's an illusion.
[[/tiles/popdown-wall.png]] | Popdown wall |   | ✓ | Some of them pop down into floor when walked on (and then pop back up again once empty), but some are just walls.  Only impedes blocks.
[[/tiles/colored-floor-red.png]] [[/tiles/colored-floor-blue.png]] [[/tiles/colored-floor-yellow.png]] [[/tiles/colored-floor-green.png]] | Colored floor |   | ✓ | These colorful floors are largely decorative, although they do impede ghosts.
[[/tiles/colored-wall-red.png]] [[/tiles/colored-wall-blue.png]] [[/tiles/colored-wall-yellow.png]] [[/tiles/colored-wall-green.png]] | Colored wall |   | ✓ | These colorful walls are largely decorative, although they do impede ghosts.
[[/tiles/water.png]] | Water | ✓ | ✓ | Drowns players and creatures, unless they have a mermaid tail.  Dirt blocks turn into dirt; ice blocks turn into ice; frame blocks turn into floor.  Gliders don't drown.
[[/tiles/fire.png]] | Fire | ✓ | ✓ | Burns players, unless they have fire boots, but most creatures can't pass over it.  Dirt blocks are unaffected; ice blocks turn it to water; frame blocks are destroyed.  Fireballs don't burn.
[[/tiles/ice.png]] | Ice | ✓ | ✓ | Anything that steps on it (except Cerise or Doppel Cerise) will keep sliding uncontrollably in the same directing.  If something hits an obstacle while on ice, it will turn around and slide back the way it came.  Anything holding cleats won't slide.  Ghosts never slide, but they do turn around when they hit something on ice.
[[/tiles/dirt.png]] | Dirt | ✓ | ✓ | Impedes dirt blocks, most creatures, and Cerise and Doppel Cerise (unless they have hiking boots).  Turns to floor when stepped on.  Ghosts don't turn it to floor, unless they have hiking boots.
[[/tiles/gravel.png]] | Gravel | ✓ | ✓ | Impedes most creatures, and Cerise and Doppel Cerise (unless they have hiking boots).
[[/tiles/slime.png]] | Slime | ✓ | ✓ | Destroys almost everything.  Cleared by blocks without harming the block, except frame blocks, which have no effect and are destroyed.  Blobs are unaffected, and if they move out of slime onto a normal floor tile, they'll spread the slime.

## Blocks

Players, doppelgängers, yellow tanks, and rovers can push blocks.  Blocks can also push each other in certain combinations, allowing for a whole chain of blocks to be pushed.  Anything else will treat a block as a wall.

Blocks also tend to hide what's underneath them (except frame blocks, which are hollow), but x-ray glasses allow you to see through them.

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/block-dirt.png]] | Dirt block | ✓ | ✓ | The clumsiest block, which can go the fewest places.  Turns to dirt in water.  Not affected by fire or flame jets.  Can't push any other block.
[[/tiles/block-ice.png]] | Ice block | ★ | ✓ | Turns to ice in water.  Turns to water in fire.  If a fireball bounces off of an ice block while it's on water or normal floor, it'll turn to water.  Destroyed by flame jets.  Can push other blocks, except dirt blocks.
[[/tiles/block-frame.png]] | Frame block |   | ✓ | Can only be pushed in directions that have arrows, though it can still move in any direction on ice or force floors.  Rotates on curved train tracks.  Turns to normal floor in water.  Destroyed by fire, flame jets, and slime.  Can push any other block.

★ Although the ice block didn't exist in the original Chip's Challenge, a fan hack called [pgchip](https://davidstolp.com/old/chips/patches/pgchip.html) did add them to MS Chip's Challenge, albeit with slightly different rules.

## Items

Dirt blocks and normal creatures can't pass over items, except for blue and red keys (and yellow teleporters, which aren't really items).  However, a player _standing on_ an item is not necessarily safe from creatures.

Anything that steps on an item (including a blocked yellow teleporter) will pick it up, with the following exceptions:

- Except for dirt blocks, blocks never pick up items, not even blue keys or yellow teleporters.

- Only players and doppelgängers can pick up red keys or activate toggle stopwatches.

- Only players can pick up hearts, bonus stopwatches, or penalty stopwatches.

- Bonus candy is picked up as normal (except by ghosts, which ignore them), but it only affects the player's score if a player picks it up.

These rules have some surprising interactions.  For example, a dirt block will pick up a blue key, but can't open a blue door (because doors impede dirt blocks); however, it can be transmogrified into an ice block, which _can_ open a blue door (even though it would usually not pick up a blue key).

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/key-red.png]] | Red key | ✓ | ✓ | Opens a red door once.
[[/tiles/key-blue.png]] | Blue key | ✓ | ✓ | Opens a blue door once.
[[/tiles/key-yellow.png]] | Yellow key | ✓ | ✓ | Opens a yellow door once.  Cerise and Doppel Cerise can open yellow doors without losing a key.
[[/tiles/key-green.png]] | Green key | ✓ | ✓ | Opens a green door once.  Lexy and Doppel Lexy can open green doors without losing a key.
[[/tiles/mermaid-tail.png]] | Mermaid tail | ✓ | ✓ | Anything wearing a mermaid tail is safe from drowning.  A ghost with a mermaid tail can enter water.
[[/tiles/fire-boots.png]] | Fire boots | ✓ | ✓ | Anything wearing fire boots is unaffected by fire or active flame jets.  A ghost with fire boots will erase any fire it steps on, turning it to floor.
[[/tiles/cleats.png]] | Cleats | ✓ | ✓ | Anything wearing cleats is unaffected by ice.<br>Also known as "skates", but that doesn't make sense.
[[/tiles/suction-boots.png]] | Suction boots | ✓ | ✓ | Anything wearing suction boots is unaffected by force floors.
[[/tiles/hiking-boots.png]] | Hiking boots |   | ✓ | Cerise or Doppel Cerise with hiking boots can walk on dirt and gravel.  A ghost with hiking boots will erase dirt it steps on (otherwise, ghosts have no effect on dirt).  No effect for other creatures.
[[/tiles/speed-boots.png]] | Speed boots |   | ✓ | Anything wearing speed boots moves at twice its normal speed.  More than one pair of boots has no additional effect.
[[/tiles/lightning-boots.png]] | Lightning boots |   | ✓ | Powers any wires the holder is (fully) standing on.  During continuous movement, these will still affect wires very briefly between steps.
[[/tiles/rr-crossing-sign.png]] | RR crossing sign |   | ✓ | Allows the holder to walk freely on railroads, ignoring the tracks.
[[/tiles/helmet.png]] | Helmet |   | ✓ | A player with a helmet cannot be harmed by a creature (even a doppelgänger) or squished by a moving block.  A creature or block with a helmet cannot harm a player.  No effect either way on a bowling ball.
[[/tiles/foil.png]] | Foil |   | ✓ | When the holder bumps into a normal wall, it will become steel.
[[/tiles/hook.png]] | Hook |   | ✓ | Anything with a hook will try to pull blocks along behind them.
[[/tiles/xray-glasses.png]] | X-ray glasses |   | ✓ | When held by the active player, reveals ambiguous walls and shows what's under blocks and canopies.  No effect when held by anything else.
[[/tiles/bribe.png]] | Bribe |   | ✓ | Both kinds of thieves prefer to take this instead of their usual haul.
[[/tiles/bowling-ball.png]] | Bowling ball |   | ✓ | When dropped, continues in a straight line and behaves like a player.  Explodes when it hits an obstacle, destroying it if it were another actor.  No special collision rules; a bowling ball is only stopped by tiles that would stop everything.
[[/tiles/bomb.png]] | Bomb |   | ✓ | When a player steps off of this, its fuse lights.  After four-ish seconds, it explodes, destroying everything in a 5×5 circle centered on it.
[[/tiles/candy10.png]] [[/tiles/candy100.png]] [[/tiles/candy1k.png]] [[/tiles/candy2x.png]] | Bonus candy |   | ✓ | Adds bonus points to the player's score, or doubles their current bonus.

## Mechanisms

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/button-red.png]] | Red button | ✓ | ✓ | Activates the linked clone machine.  (Normally this is the next one that appears when scanning the level left to right, top to bottom, but some levels have custom linkage.)
[[/tiles/button-orange.png]] | Orange button |   | ✓ | Toggles the linked flame jet while held down.  (Normally this is the nearest flame jet by taxicab distance.)
[[/tiles/button-green.png]] | Green button | ✓ | ✓ | Toggles all toggle walls, toggle hearts, and toggle mines in the level.
[[/tiles/button-blue.png]] | Blue button | ✓ | ✓ | Reverses the direction of all blue tanks in the level.
[[/tiles/button-brown.png]] | Brown button | ✓ | ✓ | Holds open the linked trap while held down.  (Normally this is the next one that appears when scanning the level left to right, top to bottom, but some levels have custom linkage.)
[[/tiles/button-gray.png]] | Gray button |   | ✓ | Activates or toggles many kinds of tiles in the surrounding 5×5 square: rotates swivels clockwise, switches railroad tracks, reverses force floors, activates cloners as if by a red button, toggles toggle walls, toggles switch walls, and toggles flame jets.
[[/tiles/button-pink.png]] | Pink button |   | ✓ | Emits power while held down.
[[/tiles/button-black.png]] | Black button |   | ✓ | Emits power while _not_ held down.
[[/tiles/toggle-floor.png]] [[/tiles/toggle-wall.png]] | Toggle wall | ✓ | ✓ | Behaves like floor or wall.  Toggles between states when a green button is pressed (anywhere), upon receiving a wire pulse, or when a nearby gray button is pressed.
[[/tiles/toggle-heart.png]] [[/tiles/toggle-mine.png]] | Toggle heart, toggle mine |   | ✓ | Behave like hearts and mines, respectively.  Toggle between states when a green button is pressed (anywhere).
[[/tiles/flame-jet-off.png]] [[/tiles/flame-jet-on.png]] | Flame jet |   | ✓ | Similar to fire.  Aggressively destroys anything on it while active, including ghosts, but not dirt blocks, fireballs, or anything wearing fire boots.  Toggled while a linked orange button is held down.  Toggled permanently by a gray button or a wire pulse.
[[/tiles/teleporter-red.png]] | Red teleporter |   | ✓ | Teleports a traveller to the next available red teleporter, searching left to right, top to bottom.  Searches for available exits in any direction.  Allows players to exit in a direction of their choice.  If connected to wire, will only link to other red teleporters while receiving power.
[[/tiles/teleporter-blue.png]] | Blue teleporter | ✓ | ✓ | Teleports a traveller to the next available blue teleporter, searching right to left, bottom to top.  Only searches for exits in the direction the traveller is facing.  If connected to wire, will only consider other blue teleporters on the same circuit.
[[/tiles/teleporter-yellow.png]] | Yellow teleporter |   | ✓ | Teleports a traveller to the next available yellow teleporter, searching right to left, bottom to top.  Only searches for exits in the direction the traveller is facing.  Allows players to exit in a direction of their choice.  If no exit is available, the traveller will instead pick the teleporter up like an item and can drop it on any normal floor tile.
[[/tiles/teleporter-green.png]] | Green teleporter |   | ✓ | Teleports a traveller to a green teleporter chosen at random.  The exit direction is chosen at random from the chosen destination's available exits.


## Creatures

If a creature attempts to step on a player (even an inactive one), or a player attempts to step on a creature, you immediately lose the level.  A helmet worn by either will prevent this.  Otherwise, creatures impede each other.

| | Name | CC1 | CC2 | Function |
--- | --- | :---: | :---: | ---
[[/tiles/ball.png]] | Pink ball | ✓ | ✓ | Continues forward, and turns around when it hits something.<br>Also known simply as "ball".
[[/tiles/walker.png]] | Walker | ✓ | ✓ | Continues forward, and turns in a random direction (left, right, or backwards) when it hits something.
[[/tiles/fireball.png]] | Fireball | ✓ | ✓ | Continues forward, and turns right when it hits something.  (If it's still blocked, it tries left, then back the way it came.)  Not impeded by fire, and not harmed by fire or flame jets.  If it bounces off of an ice block on water or plain floor, the ice block melts into water.<br>Known as "fire box" in Chip's Challenge 2.
[[/tiles/glider.png]] | Glider | ✓ | ✓ | Continues forward, and turns left when it hits something.  (If it's still blocked, it tries right, then back the way it came.)  Doesn't drown in water.<br>Known as "ship" in Chip's Challenge 2.
[[/tiles/beetle.png]] | Beetle | ✓ | ✓ | Follows the left wall.  In open space, walks in a small circle clockwise.  Won't go under a canopy.<br>Known as "bug" or "ant" in Chip's Challenge.
[[/tiles/millipede.png]] | Millipede | ✓ | ✓ | Follows the right wall.  In open space, walks in a small circle counter-clockwise.<br>Known as "paramecium" or "centipede" in Chip's Challenge.
[[/tiles/chomper-red.png]] | Red chomper | ✓ | ✓ | Chases an active Lexy player; runs away from an active Cerise player.  Hesitates between steps.<br>Known as "teeth" or "red teeth" or "angry teeth" in Chip's Challenge.
[[/tiles/chomper-blue.png]] | Blue chomper |   | ✓ | Chases an active Cerise player; runs away from an active Lexy player.  Hesitates between steps.<br>Known as "blue teeth" or "timid teeth" in Chip's Challenge.
[[/tiles/rover.png]] | Rover |   | ✓ | Cycles between copying the movement of the above creatures.  Moves at half speed.  Can push blocks and pick up items.
[[/tiles/blob.png]] | Blob | ✓ | ✓ | Moves at random, and at half speed.  Not affected by slime, and will spread it onto normal floor tiles.
[[/tiles/floor-mimic.png]] | Floor mimic |   | ✓ | Chases the active player.  Hesitates between steps.  Looks like a normal floor tile, except when moving, but x-ray glasses will reveal its true form.
[[/tiles/ghost.png]] | Ghost |   | ✓ | Turns right when it hits something.  Can pick up and use items (but see notes on items).  Passes through nearly any tile without being harmed; only blocked by steel, custom floors and walls, water (unless it has a mermaid tail), lilypads (even with a mermaid tail), and other actors.  Doesn't set off mines.  Doesn't erase dirt (unless it has hiking boots).  Erases fire if it has fire boots.  Only destroyed by a bomb or an active flame jet.
