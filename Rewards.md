The reward system is completely experimental and has yet to be discussed.
After each stage, the ship and its subsystems will automatically evolve. However, some of these subsystems will receive an extra boost (a bonus), and that's determined by the player's actions. The system relies on a score gathered by the player for destroying enemy ships. Analyzing this score will roughly tell us if the player was offensive - has destroyed a lot of enemy ships, balanced - destroyed some enemy ships, but also avoided some of the confrontations, defensive - avoided a good deal of confrontations and destroyed just a few ships.

(picture) Score thresholds with a possible evolution line.

# Enhancements

There are three subsystems that will evolve with each passing sector: health points, speed and firepower. While they all evolve with a basic amount (or maybe not at all???), some subsystems will get boosted more than others depending on the player's actions.
Firepower bonus - Weapons deal more damage. This bonus is gained if the player gets an Offensive score.
Health points bonus - The hull is capable of sustaining more damage. This bonus is gained if the player gets a Balanced score.
Speed bonus - Increased movement speed. This bonus is gained if the player gets a Defensive score.
The whole idea behind this is that when a player chooses, for example, a defensive approach, we can help by giving him or her the extra speed needed to avoid the bad guys. Same goes for the offensive play: increase the firepower, because that's what's most needed when taking the enemy head-on. Balanced players get HP.

Note: Now I realized that maybe we should drop the balanced behavior which is linked to the HP bonus. It doesn't make much sense to give a "balanced" guy more HP than to an "offensive" guy. That's why we should maybe increase the HP by default, with each passing stage, and keep only the Speed and Firepower bonuses linked to player behavior.

#Calculating the score

Each sector has a predefined number of entities so we know the maximum possible score for any given sector. The maximum score differs between sectors (some sectors have simply more enemy ships than others), that's why we have to work with percents.
For example, if a player gets a score of 75% in a sector, that player is being Offensive. Roughly, the score ranges and thresholds are: 0-33% Defensive, 33%-66% Balanced, 66%-100% Offensive.

---
This article is unfinished.