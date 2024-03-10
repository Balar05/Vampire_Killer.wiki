## Narrative structure

The setting of this game is Transylvania, a European eastern region which is where Dracula stories take place. 

Christopher Belmont, a legendary vampire-hunter, killed count Dracula a century ago with his powerful whip, the Vampire Hunter. Transylvania habitants enjoyed peace, until evil men plotted to revivify count Dracula, as every century, Christ’s power weakens. These men gathered in an outskirt monastery, where they brought Dracula back to life through a black mass. As soon as the vampire breathed again, his demonic castle rose from the ground, as well as his armies of loyal minions.

But not all hope was lost. Simon Belmont, descendant of the myth Christopher Belmont, knew that as member of the Belmont clan, and actual owner of the Vampire Killer, it was his duty to reestablish peace again in Transylvania. He had to kill Dracula again.
It was said that the count’s forces enhance every resurrection, yet Simon held his whip and got alone to the heart of the castle.

## Gameplay

> These are lists of all the items, power-ups, enemies and bosses that we will implement in the game.

### Items and power-ups

| Sprite | Name | Description |
| --- | --- | ---|
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Small%20Heart.png)| Heart | Power up that increases in 1 your hearts. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Big%20Heart.png)| Big heart | Power up that increases in 5 your hearts. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/White%20Money%20Bag.png)| Money bag | Power up that increases your score by 200 points. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Primary%20Weapon%20Items/Morningstar%20Whip.png)| Morningstar | Whip power up. |
|![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Passive%20Items/Invulnerability%20Ring.png)| Blue ring | Turns the player invincible for 3 seconds. |
| ![](https://github.com/Balar05/Vampire_Killer/blob/main/Sprites/Items/Items%20separated/Stage%20Items/Silver%20Cross.png)| Silver cross | - |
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
| | Zombie| Zombies walk at a brisk pace in a straight line along the floor. They will knock their opponent back if they hit them. The Zombies spawn at either edge of the screen and from beyond walls. Maximum 2 at a time. They drop and continue in the same direction if they meet an edge of a platform. If they reach a wall while it is visible, they'll switch direction; otherwise, they'll pass off the edge of the screen. | Heart, money bag, big heart, none (random). | 100 points | 1 hit | 1 hit |
| | Black leopard | When you come within a certain distance of this enemy, he charges you.He's very fast, so make sure you strike your Whip before he strikes you. | - | 200 points | 1 hit | 2 hits |
| | Bat | As a lesser enemy, bats usually hang down from ceilings until a hero comes near. Once close enough, they'll swoop down and fly at them. Other bats will fly from off the side of the screen and travel in a relatively straight path, moving up and down slightly as they go. On rare occasions, they will fly in from an open window. There can be maximum one bat at a time. | Heart, big heart, | 100 points | 1 hit | 2 hits |
| | Phantom Vampire Bat | It flies around the room and swoops down at Simon every once in a while. It can also spew fireballs. | Crystal | 2000 points | 15 hits | 1 hit |

### Non-playable characters

| Sprites | Name | Description | Hit points|
| --- | --- | --- | ---|
| | Old Crone | Each merchant will behave differently after being whipped a certain amount of times. After being struck, they may offer Simon something to sell or increase/decrease his current amount of Hearts. Their prices will decrease if the player has acquired a White Bible and increase if they have a Black Bible. They will disappear after being struck eight times or if Simon uses the Gold Cross when one's on the screen. | 8 hits |

## Level analysis

### Stage 0

#### First screen

* Difficulty: 0
* Items: None
* Power-ups: 2 hearts inside the flames
* Enemies: None
* Scenery: 2 hittable flames
* Events and actions that fire them: None
* Collision layout:

![L0_P1](https://github.com/Balar05/Vampire_Killer/assets/160216430/e2d08a80-df26-4cc5-9bbd-28e0689127cb)

#### Second screen

* Difficulty: 0
* Items: None
* Power-ups: 2 big hearts inside the flames
* Enemies: None
* Scenery: 2 hittable flames
* Events and actions that fire them: None
* Collision layout:

![L0_P2](https://github.com/Balar05/Vampire_Killer/assets/160216430/fd67087d-5aba-4fd2-81f1-dda84fae0bcd)

#### Third screen

* Difficulty: 0
* Items: 1 morningstar
* Power-ups: 0
* Enemies: None
* Scenery: 1 hittable flame, 1 door
* Events and actions that fire them: None
* Collision layout:

![L0_P3](https://github.com/Balar05/Vampire_Killer/assets/160216430/af0461e3-9073-47aa-9e88-388b63cf5493)

### Stage 1

#### Level 1

[Imatge]

### First boss

[Imatge]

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