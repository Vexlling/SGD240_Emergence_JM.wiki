**Goals:** <br>
[ x ] Set up level <br>
[ x ] Implement Pathfinding  <br>
[ / ] Get Spores to spawn overtime / spawning script <br>
[ . ] Basic Utility structure in place <br>
[ . ] Implement associated behaviours for each basic state

*KEY: (x)complete, (/)started, (.)untouched*

<br> 

**Small Note** <br>
*I made the switch from Unreal Engine to Unity quite early on, due to feeling lost on where to begin coding with UE5's different classes. With Unity most things would have to be done from scratch, which I prefer to do, but also it has support for 2D games, which UE5 does not.*

## Tile Grid System

I didn't want to use any plug in or tool like navmesh when it came to the pathfinding.

I needed a grid in which each tile can store unique information. One way I tried to go about it was through the use of Unity's 2D tools such as the grid and tilemap, but you can't paint tiles as GameObjects. So the most you could do is have 2 tilemaps under the grid one for obstacles, the other for the floor. The reason it seemed inefficient, was you'd have to check two different tilemaps at once to move, then again the individual information that could be stored is still limited.

Ways other people have gone about a grid system is by randomly generating all the tiles on start, which does allow each tile to store information before it becomes a physical tile. The problem with this method is I want control of where the obstacles would be placed, and initialising that all by code would be tedious, especially if I wanted to modify them as I go along.


In the end I wanted each tile to be a gameobject to store individual information, such as if it was a floor or obstacle, cords and the ability to edit those aspects with ease from the editor. Using this tutorial as a guide:

StringCode's [Unity Grid Based Movement System: Part 1 Setup](https://www.youtube.com/watch?v=4JaHSLA2CKs) 

His tutorial was intended for 3D, but it was easily tweakable to get it working in 2 dimensions. From there I should be able to create a spawner for the agents. So far each tile has the config options of making it a obstacle from ticking a box and choosing the sprite for different states.

The tiles cords update automatically and can be seen updating when moving the tiles within the editor. Tiles are to be moved with grid snapping on, but adding new tiles and increasing the size of the grid in any direction is easy.

<br>

## BFS Pathfinding

Didn't want to use an existing system, wanted to start from scratch. Intention was A* pathfinding since it's better optimised, but failed to implement it on my own. Using this tutorial to get Breadth First Search. Since the pathfinding algorithms are generally built upon one another (BFS > Dijkstra > A*), I wanted at least a functional BFS of which I can modify for A*

StringCode's [Unity Grid Based Movement System: Part 2 Breadth First Search](https://www.youtube.com/watch?v=cy6CWkf9p6w)

*Again tweaked to fit 2D.

<br>

## Reflection
- What I wanted to get done but didn't <br>
Quite a bit I wanted to get done, like a spawner and the utility Ai core. Would've liked to have A* implemented as well, instead of the BFS, but at least it'll be a good jumping off point.


- What I want to improve on or change <br>
I'm not to happy with the speed of which I've implemented things, this is something I'd like to improve on. If I don't I risk not being able to get the project into, not even the final state, but just a basic one.

- What I want to focus on next <br>
A spawner to spawn the creatures and spores over time, along with A* Pathfinding.
Utility AI and using animation curves for the response curves in scoring actions.
