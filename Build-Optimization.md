# Build Optimization

This page explains how the optimizer finds the best builds for your hunter.

## Overview

The optimizer uses a **progressive evolution algorithm** to search through millions of possible build configurations and find the one that maximizes your chosen metric.

## Optimization Metrics

You can optimize for:

| Metric | Description |
|--------|-------------|
| **Total Loot** | Maximize combined Mat1 + Mat2 + Mat3 |
| **XP** | Maximize experience gained |
| **Stages** | Survive as many stages as possible |
| **Kills** | Maximize total enemies killed |

## Progressive Evolution Algorithm

The optimizer uses 6 tiers of increasingly refined search:

### Tier 1: Initial Population
- Generate 500 random builds
- Evaluate each build with simulation
- Keep the top 50 performers

### Tier 2: Focused Exploration
- Mutate top builds with large changes (±5 points)
- Add random noise to escape local optima
- Keep top 100 builds

### Tier 3: Crossover
- Combine traits from best builds
- "Breed" successful builds together
- Keep top 150 builds

### Tier 4: Fine-Tuning
- Small mutations (±1-2 points)
- Focus on refining good builds
- Keep top 200 builds

### Tier 5: Local Search
- Hill-climbing on best candidates
- Try single-stat changes
- Keep improvements only

### Tier 6: Final Polish
- Exhaustive local search on top 10
- Verify with multiple simulation runs
- Return best overall build

## Mutation Operators

### Point Mutation
Change a single stat by a small amount:
```python
build.power += random(-3, +3)
```

### Swap Mutation
Trade points between two stats:
```python
build.hp -= 5
build.power += 5
```

### Talent Mutation
Enable/disable a talent:
```python
build.talents['t5'] = not build.talents['t5']
```

## Constraints

The optimizer respects build constraints:

| Constraint | Description |
|------------|-------------|
| **Level cap** | Total stat points ≤ level × points_per_level |
| **Talent prerequisites** | Some talents require others |
| **Stat minimums** | Certain stats can't go below 1 |

## Parallel Processing

The Rust backend enables massive parallelism:

```
┌────────────────────────────────────────────┐
│              OPTIMIZER                      │
│  ┌────────┐ ┌────────┐ ┌────────┐          │
│  │ Core 1 │ │ Core 2 │ │ Core 3 │ ... ×22  │
│  │  Sim   │ │  Sim   │ │  Sim   │          │
│  └────────┘ └────────┘ └────────┘          │
│       │          │          │              │
│       ▼          ▼          ▼              │
│  ┌─────────────────────────────────────┐   │
│  │         Results Aggregator           │   │
│  └─────────────────────────────────────┘   │
└────────────────────────────────────────────┘
```

## Performance Tips

### For Faster Optimization
1. **Start with reasonable stats** - Don't use 0s everywhere
2. **Set appropriate level** - Higher levels = more possibilities
3. **Close other applications** - More CPU for simulation

### For Better Results
1. **Run multiple times** - Evolution has randomness
2. **Compare to your build** - Sometimes manual tweaks help
3. **Check edge cases** - Very high/low stats may behave unexpectedly

## Example Optimization

Starting build (Level 50):
```
HP: 100, Power: 50, Regen: 25, ACD: 1.5
```

After optimization:
```
HP: 85, Power: 65, Regen: 30, ACD: 1.2
Result: +23% more loot!
```

The optimizer found that:
- Slightly less HP is fine with more regen
- Higher power kills faster = less damage taken
- Lower ACD means more attacks per enemy
