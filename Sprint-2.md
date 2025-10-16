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

In the available tiles of the grid what ever is assigned to the spawner, spawn that prefab until hitting the max population. Currently only assigned to the spores, but could be used for creature prefabs too.

<br>

## Utility AI Framework

Framework: 
 <br>
- **UnitManager** to store all the world positions of the intractable prefabs.  <br>
- **NpcController** to act as the hub / preferences.  <br>
- **Trackers** to track all the values for scoring.  <br>
- **UtilityAI** to to take those values and calculate scores to select the most appropriate action at that moment in time.  <br>
- **Actions** to store all the possible actions and what to execute once selected.  <br>

*Should probably throw a few StartCoroutines in there so even once an action is executed, the decision could still change on the whim. Like eat closest, but on the way to the closest something else comes closer, so redirecting to that instead.*

Unfortunately most are just in a state of notes and random variables, still trying to figure it out, for instance wasn’t sure whether using cases/while loops was the best option of going about executing actions.  <br>

Attached Spawner script and prefab creatures to unit manager so GetComponent and GetComponentInParent could be used instead of having to use FindObjectOfType which is quite inefficient.  <br>

I wanted to code it so you could drag and drop what ever into the desired and will eat slot.

 <br>

## Personality Factors

Personality interface with sliders in the inspector that allow you to control how intimating or brave a creature is. Small and simple to implement. How it works is by producing a random value which could then be used in the calculations of the utility scores. Hence why its stored in the utility Ai script for easy access. done in a way so you could make everything have the exact same value for debugging or for each prefab to be completely random.
Unnecessary at this stage, if the core is not there.
 <br>

## Implementing A* Pathfinding


[A* Algorithm Outline](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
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


Numerous attempts to implementing A* pathfinding, but to no success. In the end just had to modify the existing Breadth First Search pathfinder to work on an individual level along with being able to target and travel towards spores.

Visual communication path will probably have to be scrapped when multiple creature prefabs are in scene, since the pathfinders are now individual.
 <br>

## Reflection
- What I wanted to get done but didn't <br>
Implement A* Pathfinding, have the basic utility Ai up and running. 

- What I want to improve on or change <br>
I'm going to have to make the decision to leave A* alone, until everything else is up and running, because it's just a time sink and in this case just optimization. A small tweak I'd like to make if time allows is fixing the movement of brushing against the corners of blocked tiles. Wouldn't really fix anything except visuals.

- What I want to focus on next <br>
just get the basic utility Ai up and working with multiple creatures then move into the factors that could actually create emergence, like the personality factors.

I kept trying to came at all this from a stand point of modularity and flexibility, have everything set up so you could use any prefab and it should all run smoothly, which took quite a bit of time, when instead I should have gotten everything into a working state.
