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

## Important: What Can Be Respec'd?

| Category | Can Respec? | Optimizer Advice |
|----------|-------------|------------------|
| **Talents** | ✅ Yes | "Redistribute from X to Y" |
| **Attributes** | ✅ Yes | "Redistribute from X to Y" |
| **Core Stats** (HP, Power, Regen, ACD, etc.) | ❌ No | "Invest your next points in X" |

The optimizer explores builds with different stat distributions to find optimal configurations. For stats you **can't** respec, use the optimizer to discover **where to invest your next points** rather than expecting to redistribute existing ones.

## Performance Tips

### For Faster Optimization
1. **Start with reasonable stats** - Don't use 0s everywhere
2. **Set appropriate level** - Higher levels = more possibilities
3. **Close other applications** - More CPU for simulation

### For Better Results
1. **Run multiple times** - Evolution has randomness
2. **Compare to your build** - Sometimes manual tweaks help
3. **Check edge cases** - Very high/low stats may behave unexpectedly

## Example: Using Optimizer Results

### For Talents/Attributes (CAN respec)
If optimizer suggests different talent allocation:
```
Your build:    t5=5, t8=0, t12=3
Optimized:     t5=2, t8=5, t12=1
→ You CAN respec to match this exactly!
```

### For Core Stats (CANNOT respec)
If optimizer shows higher Regen performing better:
```
Your build:    HP=100, Power=50, Regen=25
Optimized:     HP=100, Power=50, Regen=40
→ Invest your next 15 points into Regen!
```

The optimizer helps you discover that **with more Regen, your build becomes significantly stronger** - so prioritize Regen with your upcoming stat points.
