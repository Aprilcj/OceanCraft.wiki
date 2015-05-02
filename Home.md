## Game Design
### Objective
This is an interesting shooting game in the ocean scene. A brave dolphin is fighting against amazing marine creatures in the deep ocean. It gains new abilities by beating down the monsters.

### Gameplay Mechanics
* Generate monsters by configure files.
* Hero increase score by shooting down the monsters.
* Hero has to survive;
* Equipments are generated randomly to power up the hero.

### Level Design
1. Boss: octopus, shoots; Equipments: Medication, new bullet shapes;
2. Boss: swordfish, fast speed; Equipments: Medication, new bullet shapes, fast bullet;
3. Boss: fugu, bigger damage; Equipments: Medication, new bullet shapes, fast bullet, bigger damage;
4. Boss: sea snail, scattergun; Equipments: Medication, new bullet shapes, fast bullet, bigger damage，scattergun;
5. Boss: turtle, reduce damage; Equipments: Medication, new bullet shapes, fast bullet, bigger damage，scattergun, reduce damage;
6. Boss: shark, life steal; Equipments: Medication, new bullet shapes, fast bullet, bigger damage，scattergun, reduce damage, life steal;
7. infinity

## Technical
### Scenes
MainScene: scene for choose different levels.
Gameplay: scene for game playing.

### Controls/Input
Hero moves following touch movement, response to whole screen 
Single hand control

### Classes/CCBs
* Scenes
  * [MainScene, Gameplay]
* Nodes/Sprites
  * [Hero, life_indicator, explosion_ring, explosion_smoke, bullet1]


## MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]
### Week 1 (Mar 24 ~ Mar 31)
* Design game model

### Week 2 (Apr 1 ~ Apr 8) 
* playable build

### Week 3 (Mar 24 ~ Mar 31)
* add enemy model, bullet model, equipment model
* implement collision mechanism

### Week 4 (Apr 1 ~ Apr 8)
* combine all the characters
* begin level design

