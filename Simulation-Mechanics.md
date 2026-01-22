# Simulation Mechanics

This page explains how the battle simulation works.

## Overview

The simulation runs a complete "hunt" for a hunter, calculating:
- How many stages they survive
- Total enemies killed
- Damage dealt and taken
- Loot and XP earned

## Battle Flow

```
┌─────────────────────────────────────────┐
│              START STAGE                │
│         (10 enemies spawn)              │
└─────────────────┬───────────────────────┘
                  ▼
┌─────────────────────────────────────────┐
│            COMBAT LOOP                  │
│  ┌─────────────────────────────────┐   │
│  │ 1. Hunter attacks enemy          │   │
│  │ 2. Apply damage, check kill      │   │
│  │ 3. Enemy attacks hunter          │   │
│  │ 4. Apply damage, regen           │   │
│  │ 5. Check hunter death            │   │
│  └─────────────────────────────────┘   │
└─────────────────┬───────────────────────┘
                  ▼
         ┌───────┴───────┐
         │ Hunter alive? │
         └───────┬───────┘
           Yes   │   No
         ┌───────┴───────┐
         ▼               ▼
   Next Stage      END SIMULATION
```

## Stage Mechanics

### Enemy Scaling

Enemies get stronger each stage:

| Stat | Scaling |
|------|---------|
| HP | Increases per stage |
| Damage | Increases per stage |
| Count | 10 per stage (boss at stage 10, 20, etc.) |

### Boss Stages

Every 10th stage includes a **boss enemy** with:
- Higher HP multiplier
- Higher damage
- Better loot drop

## Hunter Stats

### Core Stats

| Stat | Description |
|------|-------------|
| **HP** | Maximum health |
| **Power** | Damage per attack |
| **Regen** | HP restored per tick |
| **ACD** | Attack cooldown (lower = faster) |
| **Evade** | Chance to dodge attacks |
| **Crit** | Chance for critical hit |
| **Crit Damage** | Multiplier on critical hits |

### Damage Calculation

```python
damage = power × crit_multiplier × damage_bonuses
actual_damage = damage × (1 - enemy_reduction)
```

### Survival Calculation

```python
effective_hp = hp / (1 - damage_reduction)
sustain = regen × combat_duration
survivability = effective_hp + sustain
```

## Hunter Differences

### Borge

- **Tank playstyle** - High HP, high regen
- **Lifesteal** - Heals on damage dealt
- **Damage Reduction** - Takes less damage

### Knox

- **Glass cannon** - High damage, lower HP
- **Momentum** - Stacks that increase damage
- **Speed** - Lower attack cooldown

### Ozzy

- **Balanced** - Middle ground stats
- **XP Bonus** - Inscription i33 gives +75% XP/level
- **Versatile** - Can be built multiple ways

## Tick System

Combat operates on a tick system:

1. **Hunter tick** - Attack if cooldown ready
2. **Enemy tick** - Enemies attack
3. **Regen tick** - Apply regeneration
4. **Status tick** - Check buffs/debuffs

## Simulation Speed

The Rust backend runs simulations in parallel:
- **All available cores** utilized via Rayon's work-stealing scheduler
- **~10,000+ simulations/second** throughput (scales with core count)
- **Batch processing** for efficient memory usage
