# Upgrade Advisor

The **Upgrade Advisor** helps you decide which stat to upgrade next by simulating the impact of adding +1 to each stat.

## The Problem It Solves

In Hunter, you're constantly earning stat points but **core stats can't be respec'd**. So the question is always:

> "Should I put my next point into HP, Power, Regen, or something else?"

The Advisor answers this by actually simulating each option!

## How It Works

```
Your Current Build
       │
       ├──► Simulate baseline
       │
       ├──► Simulate with +1 HP
       ├──► Simulate with +1 Power
       ├──► Simulate with +1 Regen
       ├──► Simulate with +1 ACD
       ├──► ... (all stats)
       │
       ▼
Compare all results → Rank by improvement
```

For each stat, the Advisor:
1. Creates a copy of your build with +1 to that stat
2. Runs simulations (100-200 recommended)
3. Compares results to your baseline
4. Calculates an improvement score

## Understanding the Results

### Score Components

The overall score is calculated from multiple factors:

| Factor | Weight | Why It Matters |
|--------|--------|----------------|
| Stage improvement | High | More stages = more loot overall |
| Loot/hour improvement | Medium | Efficiency of farming |
| Damage taken reduction | Low | Better survivability |
| Survival rate improvement | Medium | Consistency matters |

### Example Output

```
📊 UPGRADE RECOMMENDATIONS
════════════════════════════════════════════

Baseline: Stage 47.3, Loot 1,234/hr, Survival 92%

RANK  STAT      STAGE  LOOT/HR  SCORE
────────────────────────────────────────
 1.   Regen     +0.8   +45/hr   ⭐⭐⭐⭐⭐
 2.   Power     +0.5   +38/hr   ⭐⭐⭐⭐
 3.   HP        +0.3   +22/hr   ⭐⭐⭐
 4.   ACD       +0.2   +15/hr   ⭐⭐
 5.   Evade     +0.1   +8/hr    ⭐

💡 RECOMMENDATION: Put your next point into Regen!
```

## Settings

### Simulations per Test
- **10-50**: Quick but noisy results
- **100-200**: Good balance of speed and accuracy ✅
- **300-500**: Very accurate but slower

### Use Best Build from Optimizer
When enabled, the Advisor uses your **optimized talents/attributes** as the baseline instead of whatever you have in the Build tab. This is useful for planning ahead - "If I had the optimal talent setup, where should I put stats?"

## Tips for Best Results

### 1. Run After Optimization
The Advisor is most useful when combined with the optimizer:
1. Run optimizer to find best talents/attributes
2. Enable "Use best build from optimizer"
3. Run Advisor to see where core stats matter most

### 2. Context Matters
The "best" upgrade depends on your current build:
- **Low HP builds**: HP upgrades might score higher
- **High HP builds**: Offensive stats might be better
- **Near a breakpoint**: One stat might suddenly become much more valuable

### 3. Diminishing Returns
Stats often have diminishing returns. If you've invested heavily in one stat, the Advisor might suggest diversifying.

### 4. Re-run Periodically
As your build evolves, the optimal next upgrade changes. Run the Advisor every few levels to stay on track.

## Why Not Just Use the Optimizer?

The optimizer explores **all possible builds** and finds the theoretical best. But for core stats, you can't respec - you can only add points.

The Advisor is specifically designed for the question: **"Given my current permanent stats, what's the single best upgrade?"**

| Tool | Question It Answers |
|------|---------------------|
| **Optimizer** | "What's the best possible build at my level?" |
| **Advisor** | "What should I upgrade next with my current build?" |

Use both together:
1. Optimizer → ideal talent/attribute setup (can respec to match!)
2. Advisor → where to invest your next stat point (permanent choice!)
