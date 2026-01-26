# Simulation Mechanics

This page explains how the Hunter Sim Optimizer simulates Interstellar Hunt combat.

## Overview

The simulator recreates the Interstellar Hunt game loop:
- Spawn enemies in waves
- Combat until hunter dies or clears all stages
- Track loot, XP, kills, and damage

Our simulation is validated against [hunter-sim2](https://hunter-sim2.netlify.app/home), the community-trusted WASM simulator built from decompiled game code.

## Combat Loop

`
┌─────────────────────────────────────────────┐
│              STAGE START                     │
├─────────────────────────────────────────────┤
│  1. Spawn enemies for current stage          │
│  2. Hunter attacks based on ACD              │
│  3. Enemies attack based on their speed      │
│  4. Apply damage, check deaths               │
│  5. Trigger on-kill effects (lifesteal, etc) │
│  6. Repeat until all enemies dead            │
│  7. Award loot/XP, advance stage             │
│  8. Check hunter survival                    │
│  9. Loop until hunter dies or max stage      │
└─────────────────────────────────────────────┘
`

## Damage Calculation

### Hunter Damage
`
Base Damage = Power × (1 + Power% / 100)
Crit Damage = Base × Crit Multiplier (if crit)
Final Damage = Crit Damage × Enemy Vulnerabilities
`

### Enemy Damage  
`
Base Damage = Enemy Power × Stage Scaling
Reduced Damage = Base × (1 - Damage Reduction%)
Final Damage = max(1, Reduced Damage)
`

## Healing & Regeneration

Hunters heal through several mechanics:

| Source | Trigger | Amount |
|--------|---------|--------|
| **Regen** | Per second | Regen stat |
| **Lifesteal** | On hit | % of damage dealt |
| **Kill Healing** | On kill | Flat + % max HP |
| **Talent Healing** | Varies by talent | Talent-specific |

## Enemy Scaling

Enemies get stronger each stage:

| Stage Range | Scaling |
|-------------|---------|
| 1-50 | Linear growth |
| 51-100 | Accelerated growth |
| 100+ | Exponential growth |

Boss stages (every 10th) feature stronger enemies with more HP.

## Loot & XP Formulas

### Loot Calculation
`
Base Loot = Enemy Loot Value × (1 + Loot% / 100)
Final Loot = Base × Rarity Multiplier
`

| Rarity | Drop Rate | Multiplier |
|--------|-----------|------------|
| Common | ~50% | 1.0× |
| Uncommon | ~30% | 1.5× |
| Rare | ~20% | 2.0× |

### XP Calculation
`
Base XP = Enemy XP Value × (1 + XP% / 100)
Final XP = Base × Stage Bonus
`

## Hunter-Specific Mechanics

### Borge
- **High HP/Regen focus** - Tank and sustain
- **Lifesteal synergies** - Heals by dealing damage
- **AoE potential** - Some talents hit multiple enemies

### Ozzy
- **Crit-focused** - High burst damage
- **Evasion mechanics** - Dodge attacks
- **Speed scaling** - Benefits from attack speed

### Knox
- **Balanced stats** - Jack of all trades
- **Shield mechanics** - Damage absorption
- **Steady damage** - Consistent output

## Simulation Accuracy

We validate against multiple sources:

| Comparison | Accuracy |
|------------|----------|
| Python vs Rust | Within 0.3% |
| Python vs WASM | Within 1% |
| Rust vs WASM | Within 1% |

Differences come from:
- **RNG variance** - Random crits, drops, etc.
- **Floating point** - Tiny calculation differences
- **Engine differences** - JavaScript vs Python vs Rust

All implementations produce statistically equivalent results over many runs.

## RNG & Variance

Each simulation run uses random number generation for:
- Crit rolls
- Dodge rolls  
- Loot drops
- Enemy targeting (if multiple)

To reduce variance, the optimizer:
1. Runs multiple simulations per build
2. Averages results
3. Uses statistical comparison for ranking

## Performance

| Backend | Speed | Use Case |
|---------|-------|----------|
| Python | ~100 sims/sec | Debugging, validation |
| Rust | ~65,000 sims/sec | Optimization (default) |

The Rust backend is **650× faster** due to:
- Compiled native code
- No interpreter overhead
- Optimized memory layout
- Multi-core parallelization
