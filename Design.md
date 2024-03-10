## Narrative structure

The setting of this game is Transylvania, a European eastern region which is where Dracula stories take place. 

Christopher Belmont, a legendary vampire-hunter, killed count Dracula a century ago with his powerful whip, the Vampire Hunter. Transylvania habitants enjoyed peace, until evil men plotted to revivify count Dracula, as every century, Christ’s power weakens. These men gathered in an outskirt monastery, where they brought Dracula back to life through a black mass. As soon as the vampire breathed again, his demonic castle rose from the ground, as well as his armies of loyal minions.

But not all hope was lost. Simon Belmont, descendant of the myth Christopher Belmont, knew that as member of the Belmont clan, and actual owner of the Vampire Killer, it was his duty to reestablish peace again in Transylvania. He had to kill Dracula again.
It was said that the count’s forces enhance every resurrection, yet Simon held his whip and got alone to the heart of the castle.

## Gameplay

The goal of the game is to go through all the six stages of the game, defeating a final boss in each stage. The player wields the Vampire Killer, a powerful whip, and it will destroy all the enemies that appear through the game. There is a key in each level which opens the door to the next one, and a key to open the boss room. We need to find those keys in order to advance in the game. Moreover, we can find different items and power-ups that will help us to get more powerful and have new abilities.

### Difficulty

The difficulty of the stages gets harder as you advance in the game. This is on purpose because the game is designed to get more difficult progressively. Besides, each enemy has a different behavior, so depending on the player skills, the difficulty can be higher or lower.

### Movement

We need to advance through the castle. In each stage, there is a cyclical map filled with platform and stairs, which we must climb in order to get to the next level. Besides, our character can jump and crouch, so we can get to higher platforms and squeeze to get to lower levels.

### Attack

Our main weapon is the whip named Vampire Killer. It is a melee weapon but has certain range, so we can hit enemies that are a little bit further.

### Hit points, score and hearts

We have a life bar that shows us how many hit points we have left. We also have the score, which increases when we kill enemies, or we collect money bags. Lastly, we have a number of hearts. These hearts allow us to trade with the Old Crone.

> These are lists of all the items, power-ups, enemies and bosses that we will implement in the game.

### Items and power-ups

| Sprite | Name | Description |
| --- | --- | ---|
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Small%20Heart.png)| Heart | Power up that increases in 1 your hearts. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Big%20Heart.png)| Big heart | Power up that increases in 5 your hearts. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/White%20Money%20Bag.png)| Money bag | Power up that increases your score by 200 points. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Primary%20Weapon%20Items/Morningstar%20Whip.png)| Morningstar | Whip power up. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Invulnerability%20Ring.png)| Blue ring | Turns the player invincible for 3 seconds. |
| ![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Silver%20Cross.png)| Silver cross | Upon pickup, stops enemies from respawning for a set duration of time (Bats, Mermen, and Medusa Heads). Not limited to the current active screen. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Gold%20Key.png)| Key | Opens treasure chest. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Item%20Chest.png)| Treasure chest | Contains an item. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Silver%20Key.png)| Silver key | Opens an area door. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Black%20Bible.png) | Black Bible | Decreases heart value with the Old Crone. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Speed%20Boots.png)| Speed boots | Wearer moves faster. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Shield%20A%20(Defense%20Shield).png)| Shield | Increases defense. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Wings.png)| Wings | Wearer jumps higher. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Boss%20Orb%201.png)| Crystal | Clears all enemies from stage. |

### Enemies and bosses

| Sprite | Name | Description | Drop item | Score | Hit points | Damage |
| --- | --- | --- | --- | --- | --- | --- |
|![zomb](https://github.com/Balar05/Vampire_Killer/assets/160216430/a50307e4-3c41-4492-97db-9b304fa39dab)| Zombie| Zombies walk at a brisk pace in a straight line along the floor. They will knock their opponent back if they hit them. The Zombies spawn at either edge of the screen and from beyond walls. Maximum 2 at a time. They drop and continue in the same direction if they meet an edge of a platform. If they reach a wall while it is visible, they'll switch direction; otherwise, they'll pass off the edge of the screen. | Heart, money bag, big heart, none (random). | 100 points | 1 hit | 1 hit|
|![gifmaker_me_2](https://github.com/Balar05/Vampire_Killer/assets/160216430/0cbed3a2-9408-4177-b017-29b3593828a4)| Black leopard | When you come within a certain distance of this enemy, he charges you.He's very fast, so make sure you strike your Whip before he strikes you. | - | 200 points | 1 hit | 2 hits |
|![gifmaker_me](https://github.com/Balar05/Vampire_Killer/assets/160216430/07caae26-4d32-4d73-b683-3d205fd665c3)| Bat | As a lesser enemy, bats usually hang down from ceilings until a hero comes near. Once close enough, they'll swoop down and fly at them. Other bats will fly from off the side of the screen and travel in a relatively straight path, moving up and down slightly as they go. On rare occasions, they will fly in from an open window. There can be maximum one bat at a time. | Heart, big heart, | 100 points | 1 hit | 2 hits |
|![gifmaker_me_4](https://github.com/Balar05/Vampire_Killer/assets/160216430/1f669907-01d7-4341-b8dc-0ae940b0a781)| Phantom Vampire Bat | It flies around the room and swoops down at Simon every once in a while. It can also spew fireballs. | Crystal | 2000 points | 15 hits | 1 hit |

### Non-playable characters

| Sprites | Name | Description | Hit points|
| --- | --- | --- | ---|
|![gifmaker_me_3](https://github.com/Balar05/Vampire_Killer/assets/160216430/de6299ea-5b2d-4068-b256-c936df196dad)| Old Crone | Each merchant will behave differently after being whipped a certain amount of times. After being struck, they may offer Simon something to sell or increase/decrease his current amount of Hearts. Their prices will decrease if the player has acquired a White Bible and increase if they have a Black Bible. They will disappear after being struck eight times or if Simon uses the Gold Cross when one's on the screen. | 8 hits |

## Level analysis

### Stage 0

#### Part 1

* Difficulty: 0
* Items: None
* Power-ups: 2 hearts inside the flames
* Enemies: None
* Scenery: 2 hittable flames
* Events and actions that fire them: None
* Collision layout:

![L0_P1](https://github.com/Balar05/Vampire_Killer/assets/160216430/e2d08a80-df26-4cc5-9bbd-28e0689127cb)

#### Part 2

* Difficulty: 0
* Items: None
* Power-ups: 2 big hearts inside the flames
* Enemies: None
* Scenery: 2 hittable flames
* Events and actions that fire them: None
* Collision layout:

![L0_P2](https://github.com/Balar05/Vampire_Killer/assets/160216430/fd67087d-5aba-4fd2-81f1-dda84fae0bcd)

#### Part 3

* Difficulty: 0
* Items: 1 morningstar
* Power-ups: 0
* Enemies: None
* Scenery: 1 hittable flame, 1 door
* Events and actions that fire them: None
* Collision layout:

![L0_P3](https://github.com/Balar05/Vampire_Killer/assets/160216430/af0461e3-9073-47aa-9e88-388b63cf5493)

![Sprite-0001](https://github.com/Balar05/Vampire_Killer/assets/160216430/786efab2-bc67-4417-8d46-44045b34d176)

### Stage 1: Level 1

#### Part 1

* Difficulty: 1
* Items: A blue ring inside the first candle
* Power-ups: 1 heart inside the second candle
* Enemies: Zombies (2 at a time)
* Scenery: 2 hittable candles
* Events and actions that fire them: Being close to one part of the screen spawns zombies on the opposite side.
* Collision layout:

![L1_P1](https://github.com/Balar05/Vampire_Killer/assets/160216430/bb30e91d-9786-4983-99c9-9926710035df)

#### Part 2

Difficulty: 2
* Items: A white cross inside the second candle, a blue ring inside the third candle
* Power-ups: 1 heart inside the first candle, 1 heart inside the fourth candle
* Enemies: Zombies (2 at a time)
* Scenery: 4 hittable candles
* Events and actions that fire them: Being close to one part of the screen spawns zombies on the opposite side.
* Collision layout:

![L1_P2](https://github.com/Balar05/Vampire_Killer/assets/160216430/e4499c24-9952-4e4a-bddc-9712a2e42910)

#### Part 3

* Difficulty: 1
* Items: 1 key, 1 white key (hidden behind the wall of the treasure chest, the wall must be hitted)
* Power-ups: 3 hearts, 3 candles
* Enemies: 1 black leopard
* Scenery: 3 hittable candles, 1 chest (big heart)
* Events and actions that fire them: Getting closer to the black leopard triggers him and jumps to attack.
* Collision layout:

![L1_P3](https://github.com/Balar05/Vampire_Killer/assets/160216430/8224636a-46a7-49c6-9167-9709c9cb81b2)

#### Part 4

* Difficulty: 1
* Items: 1 Morningstar in the third candle, 
* Power-ups: 2 hearts in the first and second candles and a big heart on the third candle.
* Enemies: 1 black leopard
* Scenery: 4 hittable candles, 1 chest (?)
* Events and actions that fire them: Getting closer to the black leopard triggers him and jumps to attack.
* Collision layout:

![L1_P4](https://github.com/Balar05/Vampire_Killer/assets/160216430/6671166f-e6be-4a81-ae02-5cd55203e1da)

#### Part 5

* Difficulty: 1
* Items: 1 key, 1 morningstar (third candle), 1 wings (chest)
* Power-ups: big heart first candle, heart second candle
* Enemies: 1 black leopard
* NPC: Old Crone (hidden behind the hittable wall near the second candle)
* Scenery: 2 hittable candles, 1 zone gate
* Events and actions that fire them: Getting closer to the black leopard triggers him and jumps to attack.
* Collision layout:

![L1_P5](https://github.com/Balar05/Vampire_Killer/assets/160216430/016f5e5b-ffa6-4691-b642-46efd11e2a6d)

#### Part 6

* Difficulty: 1
* Items: Black Bible (first candle)
* Power-ups: 1 heart (second candle)
* Enemies: Zombies (2 at a time)
* Scenery: 2 hittable candles
* Events and actions that fire them:  Being close to one part of the screen spawns zombies on the opposite side.
* Collision layout:

![L1_P6](https://github.com/Balar05/Vampire_Killer/assets/160216430/8f1b8b09-be07-400e-93e4-49f252393ce1)

#### Part 7

* Difficulty: 2
* Items: 1 key, 1 boots(first chest), 1 shield (second chest)
* Power-ups: 1 heart (second candle) 1 heart (5fth candle, next to the second chest)
* Enemies: Bats (1 at a time)
* Scenery: 5 hittable candles, 2 chests
* Events and actions that fire them:  Being close to one part of the screen spawns zombies on the opposite side.
* Collision layout:

![L1_P7](https://github.com/Balar05/Vampire_Killer/assets/160216430/e3960544-0f59-4be9-bf58-83cd182a0ff8)

#### Part 8

* Difficulty: 1
* Items: -
* Power-ups: 1 heart (first candle, the one that is more up)
* Enemies: Zombies (2 at a time)
* Scenery: 2 hittable candles
* Events and actions that fire them:  Being close to one part of the screen spawns zombies on the opposite side.
* Collision layout:

![L1_P8](https://github.com/Balar05/Vampire_Killer/assets/160216430/19cc61fb-ff26-4978-a580-64e5b3c9c4b5)

![Sprite-0002](https://github.com/Balar05/Vampire_Killer/assets/160216430/9f1b6245-5db6-4990-b4c7-82a35e893561)

### First boss

* Difficulty: 3
* Items: Crystal
* Powerups: 1 heart (second candle) 1 big heart (first candle)
* Bosses: Phantom Vampire Bat
* Scenery: 2 hittable candles
* Events and actions that fire them: The Phantom Vampire Bat will throw fireballs and jum at the player following a sequential pattern and moving from one side of the room to the other.  
* Collision layout:

![Sprite-0003](https://github.com/Balar05/Vampire_Killer/assets/160216430/83432ee9-5156-4740-9fd0-4a03a34b4472)

## Controls

|**Basic controls**| |
|----------------|---------------|
| Move left | Left arrow |
| Move right | Right arrow |
| Go downstairs | Down arrow |
| Go upstairs | Up arrow |
| Crouch down | Down arrow |
| Attack | Space |
| Jump | Up arrow |

|**Specific controls**| |
|---|---|
| Flying holy water left | Left arrow while jumping |
| Flying holy water right | Right arrow while jumping |
| Pause| F1 | |
| Show map (map required) | F2 |

> Return [up](https://github.com/Balar05/Vampire_Killer/wiki/Design).