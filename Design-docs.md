# "Thunder Lizard" design docs

## Overview

A traditional roguelike set in Jurassic times where the player must learn to navigate and identify the rich ecosystem of multiple dinosaur types in order to climb the ladder of evolution to king of the dinosaurs before the volcano causes full extinction.

### Principles

- Deducing if a dinosaur is prey or predator to you is central to the game play. Observing dinosaur behaviors is the only source of clues.
- Gameplay time is limited.
- Death can come at any time. The only way to win is to get to the top before time runs out.

### Representation

Game is played on a ? x ? grid. Each mob or terrain entity is a single unicode character.

### Gameplay

The player sees a portion of the island and is free to travel in any direction. Other dinosaurs will be frequently encountered to observe or hide from. The player must learn to identify which dinosaurs are a higher or lower level than the player's current level, which starts as the lowest. Other dinosaurs will attempt to eat each other as well as the player. The other dinosaurs know the levels of all others and the player and will act accordingly.

When the player eats a dinosaur with a level equal to their current level, the action will identify the eaten dinosaur's level and special abilities. The player gains a level and gains the identified abilities.

Attempting to eat a dinosaur of a higher level will instantly kill the player and stop the run (unless the player has a bonus trait to save them).

Reaching the highest level will trigger an end-game goal of escaping the island to ultimately win.

A volcano slowly starts to erupt when the run starts, and will engulf the island within a set time. Any dinosaur caught in the lava will instantly die, including the player.

## Biomes

See [Biomes].

## Dinosaur types

Dinosaurs come in 9 (?) levels. Higher levels eat lower levels. Each level can have various randomized behaviors.

See [Behaviors and Abilities].
Ex: Can enter water or travels in groups.

## Bonus traits

Special abilities are limited in terms of discovery and activation, but are key to a successful run.

See [Bonus traits].
Ex: Armor that gets damaged or camouflage.