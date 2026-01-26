# Build Optimization

This page explains how the optimizer finds the best builds for your hunter.

## Overview

The optimizer uses a **progressive evolution algorithm** to search through the build space and find configurations that maximize your chosen metric.

> 📖 **Important:** See [Why Smart Search?](Why-Smart-Search) to understand why we can't test every possible build (spoiler: there are quintillions of them!)

## Optimization Metrics

You can optimize for:

| Metric | Description | Best For |
|--------|-------------|----------|
| **Total Loot** | Maximize Mat1 + Mat2 + Mat3 | Resource farming |
| **XP** | Maximize experience gained | Leveling up |
| **Stages** | Survive as many stages as possible | Pushing progression |
| **Kills** | Maximize total enemies killed | Kill-based achievements |

## The Algorithm

### Tier 1: Initial Population (Random Exploration)
- Generate 500+ random valid builds
- Evaluate each with Rust simulation
- Keep the top 50 performers
- Goal: Find promising regions of the search space

### Tier 2: Focused Exploration
- Mutate top builds with medium changes (±3-5 points)
- Add random noise to explore variations
- Keep top 100 builds
- Goal: Expand around good areas

### Tier 3: Crossover (Breeding)
- Combine traits from best builds
- "Breed" successful talent/attribute combinations
- Keep top 150 builds
- Goal: Combine strengths from different builds

### Tier 4: Fine-Tuning
- Small mutations only (±1-2 points)
- Focus on refining already-good builds
- Keep top 200 builds
- Goal: Polish the candidates

### Tier 5: Local Search (Hill Climbing)
- Try single-stat changes on best candidates
- Keep only improvements
- Exhaustive local neighborhood search
- Goal: Find local optima

### Tier 6: Final Polish
- Multiple simulation runs on top 10
- Average results to reduce RNG variance
- Return the best overall build
- Goal: Confidence in final result

## Mutation Operators

The optimizer uses several ways to modify builds:

### Point Mutation
Change a single stat by a small amount:
`+3 Regen, -2 HP`

### Swap Mutation  
Trade points between two stats:
`-5 Power, +5 ACD`

### Talent Shuffle
Redistribute talent points:
`-2 t5, +2 t8`

## Build Constraints

The optimizer respects all game rules:

| Constraint | Description |
|------------|-------------|
| **Level cap** | Total points ≤ level × points_per_level |
| **Talent prerequisites** | Some talents require minimum levels in others |
| **Stat maximums** | Respect per-stat caps |
| **Minimum stats** | Core stats can't go below starting values |

## Understanding Results

### What CAN Be Respec'd
| Category | Respec? | Optimizer Advice |
|----------|---------|------------------|
| **Talents** | ✅ Yes | "Change t5 from 3 to 5" |
| **Attributes** | ✅ Yes | "Reduce HP%, increase Regen%" |

For these, you can follow the optimizer's suggestion exactly!

### What CANNOT Be Respec'd
| Category | Respec? | Optimizer Advice |
|----------|---------|------------------|
| **Core Stats** (HP, Power, Regen, ACD) | ❌ No | "Invest future points in X" |

For core stats, use the optimizer to discover **where to invest your NEXT points**, not redistribute existing ones.

## Performance Tips

### For Faster Optimization
1. Close other CPU-intensive applications
2. Use the Rust backend (default, 10x faster)
3. Start with reasonable stat values

### For Better Results
1. **Run multiple times** - Evolution has randomness
2. **Try different metrics** - Loot vs Stages may suggest different builds  
3. **Compare to your build** - The IRL comparison shows exactly what changed

## Example Workflow

1. **Enter your current build** in the IRL Build tab
2. **Click Optimize** and wait for completion
3. **Review the optimized build** - note the differences
4. **Apply respec-able changes** (talents, attributes) in-game
5. **Note core stat recommendations** for future point investment
6. **Run again** after leveling up with new points
