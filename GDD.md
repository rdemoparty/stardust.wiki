# Backfire Game Design Document

## Game Overview

### Philosophy

Backfire’s development process is, above all, a learning tool, a way of gaining experience in designing video games. However, just because it’s an experimental game this doesn’t mean it should suck.

### Project’s goals

* learning how game developing works
* creating a fully functional and fun game to play
* creating additional dev tools (level editor, etc)
* introducing at least a few innovative elements in the design (see the evo/rewards system)

### The game at a glance

Backfire is a sci-fi shoot-em up top-down scroller that takes place in an uncertain distant future.
- **Game-world** Outer space – among stars, planets, asteroids, shipwrecks and a hostile alien race set to extinguish humankind.
- **Player** You are in control of a ship that will evolve as the game progresses.
- **Type of control** Movement (all directions) and weapons (fire).
- **Goal** Defend the human occupied Universe and eliminate the alien threat.

---

## Feature Set

### General features

* Story driven Singleplayer campaign
* 2D Graphics
* 10 different Sectors (maps)
* Boss battles
* Centralized stats tracking such as score / history on website

### Gameplay

You are in charge of a state of the art ship and the immediate task is to make your way through hostile environment to a series of Gateways and destroy them. Enemy ships encountered will try to destroy your ship. In return, you can open fire to destroy or move about to avoid enemy ships/devices. Asteroids are also harmful (deal damage on collision), but they can also be destroyed or avoided. Near the ending of a sector you’ll encounter a Boss ship that has to be neutralized in order for you to proceed to the next sector. Boss ships guard the Gateways through which the aliens travel to our world. Destroy the Bosses, destroy the gates, cut their means of travel, buy enough time so the humankind can reorganize itself and launch a counter attack - that's your primary objective.

Same thing as above, in slightly other words:
_Taken from an older Backfire document._

Your ship is traveling through universe from a jumpgate to another, destroying them as you pass through. Each gate marks the begining of a new sector (level), with tougher enemies, but also with an improved ship. The ship evolves in time, enabling you to use better weapons and defense systems. You don't really do anything to equip your ship. When you jump into a new sector time passes more rapidly. The onboard computers and robots build new modules and adapt your ship on the fly (this is not seen, the modules simply "appear" on the ship in the next level). The first sector begins when the ship is launched from the base and it's the easiest map. When you reach the end of a sector, a boss that defends the jumpgate will appear. After you kill the boss, you automatically jump through and destroy the gate behind you so nobody could use it again. Next level begins, with slightly tougher enemies and so on. The goal of the game is to destroy all the jumpgates (meaning that you must destroy all the bosses).

### A possible scene
_Taken from an older Backfire document._

The player's ship should usually be in the lower part of the screen (not completely at the bottom, but close). Enemies are (maybe always?) coming from the top and slide to the bottom of the screen (they enter at the top and exit at the bottom) on a (e.g. sinusoidal) path that can be wider or narrower (depending on the type of the ship). Enemy ships fire their weapons automatically at pre-established intervals and depending of the player's ship state (e.g. they don't fire when you're invisible). When the enemy ships are entering the screen they'll begin their fire cycle (fire, wait, fire, wait, etc). The player can try to avoid their projectiles and their trajectory, or fire back and destroy the enemy ships. If the player collides with an enemy ship, the enemy is destroyed and the player loses a some of the ship's "health points". However, this rule does not apply to miniboss or boss ships (the boss won't be destroyed, but rather receive a quantity of damage and as well deal a quantity of damage back to the the player, so the both ships will lose some HP). Asteroids and space debris must be avoided. Same rules apply as when colliding with an ordinary enemy ship.

---

## The Game World

### Overview

Space themed world. The sector scenery varies from tiny planets to huge stars and galaxies, sprinkled with debris and artificial devices.

### The physical world

- **Key locations** Each sector has a starting and an ending point. The player has to reach the end of a sector in order to advance.
- **Travel** Move the ship around by pressing the assigned keys. Possible directions: left, right, forward and backward, plus on diagonals.
- **Objects** Two type of objects can be found in the game world – _collidable_ and _non-collidable_. See the Object Library for a complete list.