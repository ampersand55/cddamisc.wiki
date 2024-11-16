- [General tips](#general-tips)
  - [Avoid fighting whenever possible if](#avoid-fighting-whenever-possible-if)
- [Combat tactics](#combat-tactics)
  - [Pulling](#pulling)
  - [Kiting](#kiting)
  - [Reach attacks from a safe position](#reach-attacks-from-a-safe-position)
- [Using terrain and move cost mechanics](#using-terrain-and-move-cost-mechanics)
  - [Calculate move cost for moving](#calculate-move-cost-for-moving)
    - [Move cost modifiers](#move-cost-modifiers)
    - [Example](#example)
  - [Common move costs](#common-move-costs)
    - [Action move cost](#action-move-cost)
    - [Tiles with 400 move cost](#tiles-with-400-move-cost)
    - [Other tiles with their movecost](#other-tiles-with-their-movecost)
  - [Misc move cost tips](#misc-move-cost-tips)
- [Clearing large groups of enemies](#clearing-large-groups-of-enemies)
  - [Fire](#fire)
  - [Explosives](#explosives)
  - [Make them fight each other](#make-them-fight-each-other)
  - [Ram them with a vehicle](#ram-them-with-a-vehicle)
  - [Lure them away](#lure-them-away)

# General tips

## Avoid fighting whenever possible if

* You are encumbered. Ideally you should be below 6 encumbrance on your torso and legs and 5 or below on your feet for max attack speed and dodge. Most backpacks take 300 moves to remove, meaning you want to be more than 3 squares away from an enemy when you remove it. 
* You don't have a safe route to flee. Make sure to have an escape route if there's a risk of being surrounded.
* You are in an unexplored area where unknown enemies could be attracted by the sound and join the fight.
* You are not at normal speed/move cost (usually 100). this includes: 
    * When you have negative status effects (e.g. pain, glare, drunk, tired, winded etc)
    * When you don't have max stamina. This is one of the most common mistakes I see new people do.
* More than 1 enemy at the same time. 
* Standing on a tile with higher move cost than an nearby enemy. 
* You are grabbed. You almost always want to break the grab first. 
* Enemies stronger than you. Avoid mi-gos and mutated insects the first day. 

Generally try to maximize your dodge chance. See the section about [dodge chance modifiers in the game mechanics page](Game-mechanics#modifiers) for more info.

# Combat tactics

## Pulling

Try to "pull" only 1-3 hostiles at a time and run back to a safe area (and preferably with advantageous terrain). You can press `Shift + v` to see which hostiles can see you. 

## Kiting

If you have a fast weapon or a weapon with range attack you can usually kite enemies without getting hit. 

If you press wait `5` until they are near you, you should be able to get a free hit on every starting zombie except runners and dogs. You'll also get +1/+2 to hit bonus from brawling. After hitting them, walk or run away until they are more than 1 square away and repeat. It's best to have them come at you diagonally. Firstly it has a higher move cost to move diagonally, and secondly its harder to get surrounded. 

If you have a fast attack speed weapon (<90 movecost) you can do kite most hostiles when they are at the square next to you. If you have a reach attack weapon, such as a spear, with 180 movecost or less, you can do this when they are two tiles away. 

Some flying quick enemies, such as wasps, manhacks and flesh raptors, can't be kited.

Some quick enemies such as runners, dogs and mi-gos can be kited using the terrain.

## Reach attacks from a safe position

Weapons with a [reach attack](https://cdda-guide.nornagon.net/json_flag/REACH_ATTACK) you can attack hostiles from 2 tiles away, and from higher z-level. 

* You can attack monster from behind terrain and furniture with the [THIN_OBSTACLE](https://cdda-guide.nornagon.net/json_flag/THIN_OBSTACLE) flag. This includes:
  * wire gate
  * chainlink fence
  * picket fence
  * road barricade
* You can climb up buildings and trees with `>`.
  * Trees in particlar are great for this.
  * Many city buildings have a downspout that can be climbed.
  * You can climb up a roof if you have something to brace against. That is if you stand on a tile in between what you want to climb and some support, this includes:
    * Trees
    * Fences
    * Bookshelves and similar furniture
    * Inside corners of buildings where you canstand between two diagonal tiles
    * Bicycles, rolling trash cans and other vehicles
    * You can fold up a vehicle made from a single foldable light frame or skateboard deck with you so to always have something to climb


# Using terrain and move cost mechanics

You should always try to use terrain to your benefit. Lure them into a high move cost tile that you can hit standing on a low cost move tile. If you have a fast weapon and they stand on a 400 move cost tile, you generally get several free hits in before they can attack you. At the start it can be worth it to drag a bike/motorcycle along just to have access to it's 400 move cost tiles.

You can press `x` to move over the tile to se its move cost, or hover the tile with your mouse.

## Calculate move cost for moving

Move cost is calculated as follows:

$\text{move cost} = (\text{move cost} + \text{move cost}) / 2$

### Move cost modifiers

| Action | Percent of original movecost |
| -- | --: |
| Moving diagonally | 142 % |
| Running | 50 % |
| Crouching | 200 % |
| Crawling | 600 % | 

### Example

We move orthogonality over a two tile table with 200 move cost starting from a regular floor with 100 move cost:

| Step no | Start tile  | End Tile    | Step move cost     | Total move Cost |
| --:     | --          | --          | --:                | --:             |                 
| 1       | Floor (100) | Table (200) | (100+200)/2 = 150  | 150             |
| 2       | Table (200) | Table (200) | (200+200)/2 = 200  | 350             |
| 3       | Table (200) | Floor (100) | (200+100)/2 = 150  | 500             |

## Common move costs

### Action move cost

* Move orthogonality base cost (100)
* Move diagonally base cost (142)
* Move up/down stairs (100)
* Open door/window (100)
* Close door/window (90)
* Retrieving something from most backpacks (300)
* Climb up downspout (750)
* Climb down downspout (200)
* Climb down by lowering yourself of the ledge (200)
* Climb up chain link fence (450)
* Climb down chain link fence (50)
* Climb up tree (1000)
* Climb up using vehicle to brace yourself with (950)
* Climb up using furniture to brace yourself with (1050)
* Open/close mechanical winch (1800)
* Eating a pill base cost (500)
* Dropping what's in your hand (0)

### Tiles with 400 move cost

* Most vehicle tiles
* Most shrubs and bushes
* Window frame with shattered glass
* Deep water
* Shallow pit
* Pile of rubble

### Other tiles with their movecost

* Empty window frame (200)
* Dumpster (250)
* Stone half wall (200)
* Fence/railing (150)
* Pit (500)
* Outdoors
  * Underbush (300)
  * Mound of rocks (250)
  * Tall grass (200)
  * Ferns/Long grass (150)
  * Shallow water (250)
  * Shallow water with cattails (300)
* Furniture
   * Bed (250)
   * Most tables and counters (200)
   * Most chairs and benches (150)
   * Most other furniture (200)

## Misc move cost tips

It's always good to know the move cost for things you might want to do in combat. Time them in a safe environment before heading out. Some examples you of actions you might want to know the precise timing of:

* How long it takes to reload the gun you are using.
* How long it takes to draw your weapon from a sheath, holster or bag.
* How long it takes to equip your weapon from the ground.
* How long it takes to equip light, and throw a Molotov grenade.
* How long it takes to drop an encumbering backpack and pick it up again.

# Clearing large groups of enemies

## Fire

Generally the best way to clear large groups of enemies is by fire. To clear towns, set a 2x2 fire in every third building. Most hostiles will be attracted by the noise and suicide into the fire. Fire can spread via bushes, trees and wooden fences, so if you don't want the fire to spread you might want to make sure the building you set on fire is isolated.

Molotovs are also a great way to kill hostiles with fire. You might want to pick up all glass bottles you can find at the start and use the practice recipe to get your throwing skill upp to 3 before you use one.

Note that fire can damage or destroy items. Don't expect to get loot from zombies killed in fire.

## Explosives

I find pipebombs the most useful type of explosive due to its high shrapnel damage. You can often find canvas sacks of commercial fertilizer in hardware stores which you can make into ammonium nitrate pellets enough for two pipebombs if you use the recipe with a volatile explosive. 

If you find HEAD or HE rounds, they can be disassembled into composition B which can be used to make military explosive pipebombs.

Makayla Sanchez (Arsonist) in the refugee center to the left of the entrance sells fuses, pipebombs, molotov cocktails and commercial fertilizer. 

A pipebomb can kill *any* hostile in the game if they stand on it when it explodes.

Dynamite bombs are similar to pipebombs. They do more damage, have a longer fuse (20 seconds) and can't be thrown that long. 

They are best used utilized by throwing/dropping them out of a vehicle. Honk your horn as you drop them to lure zombies to the location. 

Another way to use them is at night. Go to the middle of an intersection, make a loud noise, drop the dynamite bomb at your location and run away. Hostiles will be lured to the location where you made the noise and hopefully stand on top of the dynamite bomb as it goes of.

They can be used to kill chasing hostiles if you time it right. 

For making the dynamite, you can get sulfuric acid from disassembling vehicle batteries, nitric acid can be made using sulfuric acid + saltpater (applied science 4) or from liquid ammonia (applied science 5). The recipes can be found in books. You can get 2L metal tanks by disassembling lawnmowers or small fire extinguishers.

Note that fire can damage or destroy items and that explosives are loud and will attract hostiles from far away.

Tip: If a grenade or pipebomb is about to explode near you, lie down to not get hit by shrapnel. 

## Make them fight each other

You can often pull mi-gos, triffids, fungals, wasps and other mutated wildlife etc into a town and make them fight the zombies there. Enemies in the game will usually attack the closest of any hostile faction. Just make sure you are not within sight range when they've cleared the zombies.

## Ram them with a vehicle

The vehicle will get damaged, so don't use your only vehicle to ram enemies. This can be a good option if you have a spare APC, Humvee or Road Roller. At 3 tiles per turn your vehicle will take minimal damage, but the hostiles will too. At 10 tiles per turn you will do good damage to the hostiles, but your vehicle will get damaged too.

## Lure them away

Often it's simplest to just lure the enemies away. This works best using a vehicle, a truck horn makes a lot of noise and can lure hostiles from far away.