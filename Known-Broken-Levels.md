These levels are known to be unbeatable on Lexy's Labyrinth for reasons that are difficult to fix, generally because of a subtle change in behavior between Lynx and CC2 (see [[Compatibility]]).  Playing them with Lynx compatibility will generally fix them.

As LL targets CC2 behavior (which is similar to Lynx), levels that are designed for MS and also unbeatable under Lynx rules are not listed here.

Currently this list is limited to Chip's Challenge 1 levels, as Chip's Challenge 2 support is still incomplete.

# Impossible

## CCLXP2 #17 ([Double Trouble](https://wiki.bitbusters.club/Double_Trouble))

The level starts with Lexy standing immediately next to a glider on a trap.  Behind the glider is a ball in a small area, initially on top of a brown button wired to the trap.

Because the button is held down as the level starts, the trap is initially open, and the glider immediately collides with Lexy.  There is no way to make even a single move.  This is consistent with CC2 rules.

This seems to happen because Lynx doesn't actually activate brown buttons at the start of the level; instead, it activates them after each actor attempts to move, as long as the actor is now stationary.  That means a monster which starts on a brown button won't press it, but any immobile monster — a block, a teeth or blue tank in a dead end, or another monster that can't move at all — will press it after its turn during the first tic.

## CCLXP2 #53 ([Security Breach](https://wiki.bitbusters.club/Security_Breach) \*)

In Lynx, open traps are treated as sliding tiles (similar to ice), and moving onto or off of one takes 3 tics rather than the usual 4.  In CC2, open traps act like plain floor, so speed is unaffected.

Unfortunately, this level's entire gimmick is that the player must avoid disturbing a precisely-timed mechanism, or the blue tank will press a green button that softlocks the level.  Due to the timing changes in CC2, the green button is pressed within seconds of the level's start, regardless of what the player does.

## CCLXP2 #120 (Frost Rings LX)

This level starts with a block sitting on a teleporter (which is only placed there so MS players can't beat this level, which is faster to play on MS than the original).  In Lynx, every actor checks whether it's sitting on a teleporter every single tic (which is also why entering a teleporter with no valid exits softlocks the player), so the block will teleport away near the end of the first tic.  In CC2, actors only attempt to teleport as they _move onto_ a teleporter, and since the block does not move onto the teleporter, it never teleports.

As the block is deliberately placed to prevent the player from advancing if it hasn't teleported, this level is impossible.

## CCLP3 #94 ([Mistakes](https://wiki.bitbusters.club/Mistakes))

Just past the socket is a small hallway with a green button on one end, a green toggle wall and red key on the other, and a ball bouncing back and forth.  The idea is to sneak in as the ball is moving north, grab the key, wait for the ball to bounce off the toggle wall, and then escape as soon as it hits the green button again.

In CC2, this move is impossible; there is not enough time to get out of the hallway before the ball collides with you.  Lynx handles movement in a fundamentally different way that happens to put the player a single tic ahead of the ball, giving them just enough time to escape.

(For the curious: in Lynx, each actor gets a movement turn, during which they start moving (if not already doing so), continue moving, then land on a tile.  Thus, the ball continues onto the button, presses it, and doesn't get a chance to start moving again until next tic; the player, meanwhile, gets to start moving when their turn comes later in the same tic, so they're a tic ahead.  In CC2, the "continue" and "land" parts happen in an entirely separate pass at the start of the tic, so the ball lands on the button, and then _both_ the ball and player get the opportunity to start moving, which keeps them in sync.)

## CCLP4 #50 (Secret Underground Society)

The very beginning of this level has a contraption with two tanks; the intended solution is to take advantage of the ice to desync them, because blue tanks in Lynx ignore blue button presses while moving.  Unfortunately, CC2 removed this oversight, and desyncing them is impossible under either Lexy or Steam rules.

## CCLP4 #69 ([Ball in an Awkward Place](https://wiki.bitbusters.club/Ball_in_an_Awkward_Place))

Near the start of the level, after acquiring two red keys, you end up with two balls bouncing vertically in a path that includes an open trap.  Similar to Fireworks Factory, the intended result is that one ball passes the trap, then the next one enters the trap and gets blocked by the first, resulting in both being stuck permanently.  Under CC2 rules, they are free to bounce indefinitely, and there's not enough free space to get past them.

## CCLP4 #142 ([Stratagem](https://wiki.bitbusters.club/Stratagem))

The player starts on top of a heart with a beetle circling it.  Under Lexy and Steam rules, standing on an item doesn't protect the player from being trampled, so the beetle kills you before you have a chance to do anything at all.

## Chip's Challenge 1 #70 ([Nightmare](https://wiki.bitbusters.club/Nightmare))

Near the upper right is a contraption where the player presses a brown button, releasing a ball that activates a fireball cloner.  Similar to Fireworks Factory, the ball bounces back into the trap it was released from, facing a wall, so under Lynx behavior it can never be released again.  Under CC2 rules, the ball will bounce back and forth forever, releasing an endless stream of fireballs and blocking the player's access to the red key.

The Steam release of Chip's Challenge 1 (which runs on the CC2 engine) adds a water tile which kills the ball after it activates the cloner, thus fixing the level.

# More difficult

## CCLXP2 #54 ([Killer Rooms](https://wiki.bitbusters.club/Killer_Rooms) \*)

On the left side of the level is a block of chips surrounded by a swarm of bugs.  The bugs are too closely packed together to proceed in a line as placed, so they exhibit some chaotic behavior before stabilizing.  On both MS and Lynx (albeit differently), the stable pattern proceeds clockwise, with the bugs following along the outer wall.  Unfortunately, in LL, the stable behavior has the bugs circling counter-clockwise around the _chips/hearts_, so naïvely collecting them is impossible — once only two hearts remain, there won't be enough room left in the swarm to swipe one without being hit.

That said, the bugs _can_ be disrupted and the level beaten, but it requires slightly more thought (and timing) than the designer intended.

CC2 exhibits the same behavior with a similar setup, though it's not clear to me what precisely is causing the difference.

## CCLP4 #56 ([Fireworks Factory](https://wiki.bitbusters.club/Fireworks_Factory))

Under Lynx rules, an actor in an open trap is automatically ejected in its facing direction — even if the trap was open when the actor stepped onto it.  This is a compulsory move, so if the actor can't leave the trap in that direction, it can't move at all.  (This doesn't apply to the player, who is allowed to turn even while in a _closed_ trap.)  Under CC2 rules, actors are still ejected from traps if the trap opens _while_ they were in it, but an open trap otherwise acts like regular floor.

This level has a row of traps near the top and a number of red buttons that spawn blocks to hold the traps open.  After this is done, a fireball cloner activates, and it relies on the first fireball turning right, going north into the leftmost trap, and getting stuck facing a recessed wall.  This would created a corner, so all other fireballs turn _left_ instead of right and ultimately detonate a number of mines.

Unfortunately, under CC2 rules, the first fireball is allowed to simply turn right again and continue on through the row of traps, ultimately making a loop.  The level _is_ still possible, but it requires waiting for several minutes for the upper area to clog with enough fireballs that several of them get redirected southwards and into the mines as intended.

