Lexy's Labyrinth has a few extra features not present in any canonical version of Chip's Challenge.

# New play features

* LL has rewind and undo, which have never been present in CC.  (As a nod to this, your score for a level shows a star if you beat it without using rewind or undo.)

# New editor features

* LL supports custom camera regions, which lock the camera to within a given rectangle as long as the player is within that rectangle.  Useful for levels made out of multiple small rooms from which the others aren't meant to be visible, or levels that have machinery outside of the play area that's awkward to hide.  Please use responsibly.

    They are stored in a custom `LXCM` lump, each one encoded as four bytes: `x, y, width, height`.

    The behavior of overlapping camera regions is currently undefined, though in the future may be extended to make L-shaped camera regions possible.

# New game elements

These tiles are entirely new in LL.  Loading a level containing these tiles in CC2 will almost certainly break the level, if not the game.

## Gift bow

_C2M encoding: `0xE0`, next tile_

This goes on the same layer as the "no" sign.  When a gift bow is on top of an item, _any_ actor may pick it up, which will also destroy the bow.  A bow with no item underneath has no effect, but an item may be dropped underneath it.

## Circuit block

_C2M encoding: `0xE1`, standard wire modifier, facing direction, next tile_

This is a pushable block with wires in it, which allows extending or altering the existing circuitry in a level.  A circuit block on top of a wired floor tile takes priority over the wires underneath, effectively "hiding" them until it moves.  Circuit blocks have the same collision rules as ice/frame blocks, may be cloned, and may be rotated on train tracks.