**Goals:** <br>
[ . ] Set up level <br>
[ . ] Implement Pathfinding  <br>
[ . ] Get Spores to spawn overtime <br>
[ . ] Overview of how to calculate Basic utility <br>
[ . ] Implement associated behaviours for each basic state

**Talking Points:** <br>
- switching from Ue5 to Unity
- grid system
- path finding system
- using animation curves for responsive curves in Utility AI

**From Commits:** <br>
Making a TileMap that stores information for each individual tile wasn't possible, so instead I went about creating a custom grid.

- Followed a tutorial to create a custom grid, only tweaked very mildly to fit 2d.
- I Plan to modify and edit further for my purposes, but need a functional save to work off of.

Tutorial: 
"Unity Grid Based Movement System: Part 1 Setup" by StringCode
https://www.youtube.com/watch?v=4JaHSLA2CKs

Struggling to implement A* pathfinding on my own or by looking at tutorials and since the pathfinding algorithms are generally built upon one another (BFS > Dijkstra > A*), I wanted at least a functional Breadth First Search of which I can modify for A*

- Implemented Breadth First Search by following a tutorial, tweaked to fit 2d
- Saving a functional version of the pathfinder before modification

Tutorial: 
"Unity Grid Based Movement System: Part 2 Breadth First Search" by StringCode
https://www.youtube.com/watch?v=cy6CWkf9p6w