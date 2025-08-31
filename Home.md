<em>SGD240</em>
<h2>Designing for Emergent Behaviour</h2>

<br>

<h3>Stats</h3>

**Engine:** <em>UE5</em> <br>
**Language:** <em>C++</em> <br>
**Pathfinding Algorithm:** <em>A*</em> <br>
**Decision Making System:** <em>Utility AI</em> <br>

<br>
<h3>Steps</h3>

1. Basic Internal Elements <br>
     - **Entities:** <em>Spores (edible), Creature A (edible), Creature B </em><br>
     - Need: Eat when hungry <br>
     - Want: Creature A wants to eat spores, Creature B wants to eat creature A <br>
     - Actions: Wander, Eat A, Eat spore <br>
     - Track: Hunger, Proximity to spores, Proximity to A <br>

2. Safety Element <br>
     - Need: Don’t get eaten <br>
     - Personality trait: Brave—Anxious (How they perceive others) Intimidating—Non intimidating (How others perceive them) <br>
     - Actions: Runaway <br>
     - Track: Safety, Proximity to B <br>

3. Health Element <br>
     - Physical Trait: Health, Damage <br>
     - Actions: Fight <br>
     - Track: Health <br>

4. Social Element <br>
     - Want: to stay within personal social range <br>
     - Personality trait: Social—Anti Social <br>
     - Actions: Seek others <br>
     - Track: Social level <br>


<br>
<h3>Progress</h3>

[Sprint 1](https://github.com/Vexlling/SGD240_EmergentBehaviour_JM/wiki/Sprint-1) <br>

[Sprint 2](https://github.com/Vexlling/SGD240_EmergentBehaviour_JM/wiki/Sprint-2) <br>

<br>

Markdown [Guide](https://www.markdownguide.org/basic-syntax/#overview)