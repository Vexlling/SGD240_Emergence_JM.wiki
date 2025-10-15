**Goals:** <br>
[ / ] Implement A* Pathfinding <br>
[ x ] Diagonal Movement  <br>
[ x ] Finalise spawning over time script <br>
[ / ] Basic Utility AI <br>
[ / ] Basic Behaviours

*KEY: (x)complete, (/)started, (.)untouched*

 <br>

## Diagonal Movement
I wanted to allow the Pathfinder to take diagonal movement into consideration. Which with how the Search order was originally set up in the BFS, it was as simple as adding the diagonal tile direction via Vector2Int(x, y) to the searchOrder. 

So the search order should now look like this:

![search order](https://github.com/user-attachments/assets/0e5e4a61-b555-4c51-b78c-73e8a96873f6)

Unfortunately it sometimes displays zig-zaging movement in places where it would make more sense to go straight ahead, as well as the diagonal movements seeming to be quicker than straight movement. A* seems to take this into consideration by adding a light hierarchical movement cost to the diagonals, typically:

Horizontal/vertical *Hcost = 10*<br>
Diagonal *Hcost = 14*<br>

A hierarchical cost isn't present in the current BFS Pathfinder, but could be done to get "Greedy BFS".

An unfavorable behaviour the pathfinder also displays is sliding between two blocked tiles if the tiles are located diagonally to each other. There's nothing currently in the code to check for that. I wasn't entirely sure how to go about that, but this tutorial [6.10 Unity Tower defense tutorial - Corner cutting](https://www.youtube.com/watch?v=gVaAecLXHNo&list=PLX-uZVK_0K_4uNwvKian1bscP9mVvOp1M&index=30) by Inscope Studio's helped quite a bit. 
      
![diagonal fix](https://github.com/user-attachments/assets/4dbd6ab4-c50c-433a-b37b-5e96bfff4bfc)

The solution is quite obvious to me now, but with that I can later implement some more logic, to go around the blocked tiles and not move diagonally, clipping the corners.

<br>

## Spawn Over Time

<br>

## Utility AI Framework

 <br>

## Personality Factors

 <br>

## Implementing A* Pathfinding
attempting to implementing A* Pathfinding and invidual bfs pathfinding

visual communicatin path will probably have to be scrapped when mutiple creature prefabs are introduced

 <br>

## Reflection
What I wanted to get done but didn't
What I want to improve on or change
What I want to focus on next

things i want to fix that arn't necessary, Implement A*, movement not to brush corners with blocked tiles.