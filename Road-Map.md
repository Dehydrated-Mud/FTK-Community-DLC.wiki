Welcome to the road map, a place to keep track of all the goals of the mod!
## Tentative Timeline
0.2 Skill Trees - Early May 2023  
0.3 Balancing - May-August 2023  
0.4 Shadow of the Gods - ?  

# Planned Features
## A more interactive world
### Skill Trees
Adding skill trees to the game is a mammoth of a task and will be the primary feature of 0.2. The rationale behind adding skill trees to the game is
1. Allowing the player to mold their characters into something unique in every play-through. The addition of skill trees will result in many, many more builds to try and allows each character to be viable in a unique way.
2. Adding life to the characters by allowing the world to shape them, and allowing the characters' backstories to shape your play-through.

I have a rough idea on how to achieve this, but I am open to suggestions!
Rough idea:
- Each skill tree is a generic, level-based skill tree. From levels 4-10, a new branch of the tree will unlock and allow the player to choose one skill/modifier from the two offered on that branch (like an XCOM-1 skill tree)
  - one of the branches will offer a choice of active skill. I want the active skills to be unique and powerful, the character's signature move.
  - two of the branches will offer a choice of passive skill and/or a choice of special stat modifiers (+% crit chance, +max focus, etc.). 
  - three of the branches will of base-stat modifiers (strength, talent, etc.) However the stats offered will be the character's worst stats (e.g. the Blacksmith might choose between talent and intelligence). This will enable players to utilize more unique strategies. 
    - Offering "off-stat" bonuses can add character to the characters. For instance, it turns out that the Wood Cutter loves to play the lute! He is bad at it, but very enthusiastic. His skill tree could offer Talent buffs as well as a passive that perhaps increase his damage with lutes.

- The skill trees will contain more than just skills unlocked by level, however. They will also include skills unlocked by events that happen in the game (like achievements, but on a run by run basis). A few examples might be:
  - If the Hunter kills the Kraken during your play through, a "Kraken Hunter" modifier unlocks on the skill tree granting the Hunter some skill or bonus (say +% damage against water type). This being a unique unlock for the Hunter adds some life the the play through as it implies something about the Hunter's backstory and encourages you to play the game as the Hunter might, and go looking for the Kraken.
  - The Trapper might receive a special bonuses for taking down a polar bear in single combat.
  - The Gladiator could unlock a bonus for clearing an arena solo
  - etc.

I am particularly excited about this, I think it would be allot of fun to have mini-achievements for each character to add some spice. 

However with 14 characters in the game, and at least 12 unlocks per tree I am going to need allot of help designing the trees. Of course, half of those unlocks will be simple stat modifiers, and many of the rest can be special stat modifiers or existing passives (e.g. refocus, entertain, etc.). But don't hesitate to suggest new abilities! I worked hard to make a special system that allows me to add skills to the game much more easily. Not everything is doable, but I'd appreciate whatever suggestions people might have.

### Gods of Fahrul 
This is what I intend the main feature of 0.4 to be: game elements that build on the idea of the Sanctums belonging to ancient gods of Fahrul. I want to add more interaction between the character and the world around them by making the forces of the world enhance the player's abilities but also bring new challenges.

The game elements I plan on adding:
1. Special skills that the god bestows on their devotee/paragon. I have some ideas on what skills these might be: 
<img src="https://user-images.githubusercontent.com/30760231/230487596-08458fe2-cc22-435b-aeeb-1ed283b4a9d8.png" width=50% height=50%>

2. Unique and powerful enemies that have sworn to destroy the ancient gods. At some point in the game, you may encounter one of these bosses and be required to defend your sanctum from destruction. Each sanctum (ideally) would have a unique enemy (disciple) that would attempt to kill that sanctum's paragon.  
<img src="https://user-images.githubusercontent.com/30760231/230488598-63251527-70ec-4602-ab8d-6a9471579a98.png" width=20% height=20%>
<img src="https://user-images.githubusercontent.com/30760231/230488614-4dc33fa5-cbe9-4f7c-8aaf-06e236961078.png" width=20% height=20%>  

The Stone Lady and The Black Knight (enemy concepts)

## Reworking nonviable mechanics
### Firearms
Firearms are typically considered not worth the risk or the focus required to negate that risk. I believe changing the mechanic so that on a missed roll the ammo is not consumed (could add a "Fizzle" effect) could make guns more viable.

### Weapon Switching
Switching weapons in the middle of combat is only viable in emergencies. However, it may be fun to reduce the penalty for weapon switching to allow players to utilize multiple strategies in the same battle. However, whatever the design choice, we must ensure that weapon switching cannot be abused. Several possibilities:
- Switching weapons does not skip your turn, but you may only use the default attack of the weapon you switched to
- Switching weapons does not skip your turn, but there is an accuracy penalty
Problematically, I believe the reason your turn gets skipped in the first place is because the game needs to know what weapon you have *before* you get your turn in combat. Perhaps this could be solved with rush.

### Treasure Hunter
I keep forgetting she exists.

## Balancing
Progress on the mod will slow to a crawl in the summer as I prepare to defend my thesis. Over the three months I will focus development on tweaks to characters, items, and skill trees in order to maximize the play-ability of the game. In addition to overall balancing, the following areas will receive special attention:

### Speed Meta
It is universally accepted that speed is the true king of Fahrul. It is a difficult problem to solve because speed's role is fundamental to the gameplay as speed is what defines the flow of battle. However this is precisely what makes it too powerful. We will explore possibilities that allow players to make slow builds that are still viable.

One possible way to do this is to make the speed of a character in battle decay every round, with the rate of decay being determined by their vitality. Thus characters like Hunter and Gladiator would start the battle being much faster than the tanks, but the tanks' stamina will allow them to outperform the fast characters in long, drawn out battles. 
![image](https://user-images.githubusercontent.com/30760231/231039859-f2c54df5-a2d2-4b9c-b073-2ce765bd78f2.png)
https://www.desmos.com/calculator/yxqwjpob25

### Combat flow
At present the best strategy is to nuke enemies before they can do damage to you. Even with the introduction of the Paladin and the new taunt this is still largely true. This contributes to making speed king, but moreover it makes spending a turn to buff your team (armor up, evade up, etc.) almost always useless, especially when you factor in that these buffing abilities are low probability and require focus. 

A potential solution could be to slow combat down a little, perhaps be reducing damage or increasing overall HP. Limiting the player's ability to nuke enemies could open up new possibilities, as well as make weapons like muskets a little more unique.
### Slow/Reset Meta
## New Characters
There are four new characters planned, my rough ideas for what they might be are as follows:

### The Witcher
The witcher specializes in taking down enemies that no one else wants to or can. He receives a hefty damage bonus against Dark type enemies and Scourges. I would like to make the witcher a character that incentivizes a solo run, or splitting the group up and having the witcher on his own. I.e. lots of special skill tree unlocks that require the witcher to take down bosses alone.

### The Tinker
The tinker is all about enhancing the capabilities of the rest of his group.  
Possible skills:
- Energize: The party's damage, armor, and resist is increased based on the amount of focus the tinker has.
- Item repair: Can use focus to repair broken items

### The Rogue
The rogue is all about speed, counterattacks, and crits.  
Possible skills:
- Feint: When the rogue dodges an attack, she is rushed to the front of the combat queue. 

### The Musketeer
Its all in the name  
Possible skills:
- Firearms specialist: Begins every fight with 2 ammo instead of 1

### Kobold character?

## QoL Improvements
### Hildebrant's Cellar
Hildebrant's Cellar is an incomplete game-mode in the sense that there are mechanics that work fine in normal dungeons but do not behave properly in an infinite dungeon. The first of these was Find Herbs only being able to proc one time for the entire run.

The cellar does not get special treatment when it comes to goblin merchants. In normal dungeons the goblin merchant's stock is limited so that you can't shop around in dungeons and find whatever items you want. This mechanic carries over to Hildebrant's cellar where it is not needed, and hampers the player's ability to explore various strategies with different items.

When a player dies, and the life pool is empty, the player's inventory should be dropped to the other players.