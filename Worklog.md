##Teleporter##
**EvilDonkey:** I am going to create a teleporter. I have added coin and teleport sounds.

## Map traversing ##
**UberEpicDonkey/Imran:** We are working on mapgeneration and movement in the feature-MoveToNextMapTakeOne.
Progress so far is that it's possible to move North and south. There were issues with coins and TPs rerendering and blocks not being cleared in the map array, those are fixed now. 

The map needed a little refactoring: 
* rendering is moved to theCartographer. 
* Map has an adjacentMap Dictionary with Guids to all adjacent maps, with Direction(N,S,E,W,U,D) as key. 
* MakeCaverns call is moved to constructor so it's only generated upon map creation.
* PopulateWithBlocks call is now a List<Block> that can be passed to the constructor, so the blocks are only placed once.

There is a global MapDictionary containing all generated maps with Guid as key. The problem is getting a full game map will be hard this way, but it works for now.

**Imran:** Going to work on generating proper exits, for N,S,E,W directions. Will fix issue with exits/entries to new maps being blocked.
 
**UberEpicDonkey:** Fixed the rest of the map traversing. Still needs some polish with boxing in etc. unless we want blind exits? Removed up and down, since they are basically north and south?

**Imran:** Fixed cloneExit bug, was cloning the wrong row. Clone exit now excavates the exit row or column until clear. Fixed another bug where blocked tiles at x == 0 or y == 0 worked as an exit. Changed GetAdjacentWalls, to GetAdjacentBlocks so we can use it to see if an exit actually is an exit or just a tiny pocket.

**UberEpicDonkey:** First version of world map grid is in place and did a major refactoring on the whole map and maphandling thing. ~~Bugs on random stuff not showing up anymore.~~ But overall better state than before, I think.

##Colors
**Imran:** Was bored and made TheArtist in an attempt to gather all color related stuff one place.