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

unitmanager to store all the world positions of the intractable prefabs
npc controller to act as the hub / preferences
trackers to track all the values for scoring
utility ai to to take those values and calculate scores to dictate the actions

actions to store all the possible actions and what to execute once selected
should probably throw a few crroutines in there so even once an action is executed, the decison could still change on the whim.

like eat closest, but on the way to the closest something else comes closer, so redirecting to that instead.

Unit manger in scene to be the main parent
All creatures need the ability to do the exact same things
Utility Ai, Trackers, Actions, Npc Controller
Mostly just notes, still trying to figure it out, foractions wasn’tsure about case/while loops

Attached spanwer and preafb creatures to unit manager so could use get component or get parents instead of having to use find object of type which is quite ineffecient


I wanted to intelligencly code it so you could drag and drop what ever into the desired and will eat slot.

## Personality Factors

perosnality slider in the inspector that you coulD ALSO make random, small and simple. how it works is by producing a random value which could then be used in the calcualtions of the utiltiy scores. hence why its stored in the utiltuy Ai script for easy access. done in a way so you could make everything have the exact same value for debugging or for each prefab to be completly random.

 <br>

## Implementing A* Pathfinding
attempting to implementing A* Pathfinding and invidual bfs pathfinding

issues encountered failing to implemtn mutiple times, issues probaly.

[Heuristics](https://theory.stanford.edu/~amitp/GameProgramming/Heuristics.html)

function heuristic(node) options =

**Manhattan Distance:** <br>
- dx = abs(node.x - goal.x)  <br>
- dy = abs(node.y - goal.y)  <br>
   - return D * (dx + dy)  <br>
<br>

**Chebyshev Distance:** <br>
- dx = abs(node.x - goal.x) <br>
- dy = abs(node.y - goal.y) <br>
   - return D * (dx + dy) + (D2 - 2 * D) * min(dx, dy) <br>
<br>

**Euclidean Distance:** <br>
- dx = abs(node.x - goal.x) <br>
- dy = abs(node.y - goal.y) <br>
   - return D * sqrt(dx * dx + dy * dy) <br>
<br>

visual communicatin path will probably have to be scrapped when mutiple creature prefabs are introduced

 <br>

## Reflection
- What I wanted to get done but didn't <br>
Implement A* Pathfinding, Have the basic Utility Ai up and running. 

- What I want to improve on or change <br>
i'm going to have to make the decision to leave a* alone, until everything else is up and running, because it's just a time sink, and in this case just optimization. I small tweak i'd like to make if time allows is fixing the movement of brushing against the corners of blocked tiles. wouln't really fix anything except visuals.

- What I want to focus on next <br>
just get the basic utiltiy Ai up and working with mutliple creatures then move into the factors that could acutally create emrgence, like the personality factors.

I kept trying to came at all this from a stand point of modulairty and flexability, have evrything set up so you could use any prefab and it should all run smoothly, which took quite a bit of time, when instead i should have gotten everything into a working state, b
