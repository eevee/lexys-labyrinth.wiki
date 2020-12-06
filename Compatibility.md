# The problem

There are three different canonical versions of Chip's Challenge:

- Chip's Challenge for the Atari Lynx, the original game, referred to as _Lynx_.

- Chip's Challenge for Windows, a port made independently by Microsoft, referred to as _MS_.

- Chip's Challenge 2 for Windows, a sequel made by the original developer and eventually released on Steam, thus referred to as _Steam_.

Steam and Lynx play very similarly, which makes sense since they have the same author, but they do have the occasional difference.  MS appears similar enough on the surface, but unfortunately it deviates in a number of ways, some of which are deeply fundamental and can't really be emulated.  That wouldn't be a problem, except that MS CC was the canonical version of the game for a long time, so a lot of community levels were designed for it.  Later on the community created Tile World, a CC1 emulator that could emulate either MS or Lynx, and the community shifted more towards using Lynx rules, but use of MS persists to this day.

Lexy's Labyrinth is designed to target Chip's Challenge 2, _but_ it still attempts to play the vast existing collection of community levels made for MS.  That raises several questions:

- How hard should LL try to support levels designed around oddball MS behaviors?
- How hard should LL try to support levels designed around Lynx behaviors that happened to change in CC2?
- When the CC2 behavior is clearly a bug with no sensible use, should LL fix it or emulate it?

# Current approach

All levels run with CC2 rules.  To improve compatibility, the following changes are automatically made to DAT/CCL levels (the format MS uses) on load:

- Recessed walls that start with an actor on top of them are replaced with a new tile, the "doubly recessed wall", which becomes a recessed wall when stepped off of.

- Blue walls that start with a block on top of them are replaced with a recessed wall, which allows the block to be pushed off.

- Tanks in mid-slide (on ice or force floors) ignore blue button presses.

Some levels, even within the CCLPs, are still not playable even with these fixes.