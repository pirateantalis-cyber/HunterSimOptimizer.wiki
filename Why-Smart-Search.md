# Why Smart Search? (The Build Explosion Problem)

A common question: **"Why can't the optimizer just test every possible build?"**

The answer: **the search space is astronomically large**.

## 🧮 The Math

At a given level, you have:
- **Talent Points** = Your Level (e.g., 69 points at level 69)
- **Attribute Points** = Level × 3 (e.g., 207 points at level 69)

Each point can be distributed across 9 talents and 10-15 attributes. The number of ways to distribute these points follows combinatorial mathematics, and the explosion is **staggering**.

### Real Numbers from Our Optimizer

| Hunter | Level | Talent Combos | Attribute Combos | **Total Builds** |
|--------|-------|---------------|------------------|------------------|
| Borge | 69 | 1.25 billion | 278 trillion | **347 quintillion** |
| Ozzy | 67 | 416 million | 51 trillion | **21 quintillion** |
| Knox | 30 | 59 million | 14 billion | **845 quadrillion** |

That's **347,509,000,000,000,000,000** possible Borge builds at level 69.

## ⏰ Time Perspective

Our Rust backend runs at **65,000 simulations per second** - that's incredibly fast!

But even at that speed:

| Hunter | Time to Test ALL Builds |
|--------|------------------------|
| Borge (L69) | **170 billion years** |
| Ozzy (L67) | **10 billion years** |
| Knox (L30) | **412 million years** |

For reference, the universe is only **13.8 billion years old**.

## 💡 Our Solution: Progressive Evolution

Instead of exhaustive search (impossible), we use **smart sampling**:

### Phase 1: Random Exploration
- Test thousands of random builds
- Find promising "regions" of the search space
- Identify which stat combinations tend to perform well

### Phase 2: Genetic Evolution
- Take the best performers and "breed" them
- Mutate slightly to explore nearby builds
- Natural selection keeps the strongest builds

### Phase 3: Local Optimization
- Fine-tune the top candidates
- Hill-climb to find local optima
- Verify with multiple simulation runs

### The Result
**Testing ~50,000 builds over a few hours finds results likely within a few percent of the theoretical optimum.**

The optimizer focuses on promising build regions rather than wasting time on obviously bad combinations (like 0 HP, 0 Power builds).

## 📊 Visualizing the Search Space

Imagine the search space as a vast landscape with **peaks** (good builds) and **valleys** (bad builds):

`
                    🏔️ OPTIMAL BUILD
                         ⬆
                        /|\
                       / | \
                      /  |  \
          🏔️        /   |   \        🏔️
         /  \      /    |    \      /  \
        /    \    /     |     \    /    \
       /      \  /      |      \  /      \
      /  Good  \/  Best |       \/  Good  \
     /  Builds    Build |        Builds    \
    ────────────────────┴───────────────────
              Bad Builds (Valley)
`

**Exhaustive search** would check every single point on this landscape - impossible with quintillions of points!

**Smart search** works differently:

| Step | What It Does |
|------|--------------|
| 🎯 Random Sampling | Drop pins randomly across the landscape |
| 🔍 Find Hills | Identify which random samples performed well |
| ⬆️ Climb Peaks | From good spots, try nearby builds to find local peaks |
| 🦘 Jump Around | Occasionally jump to new areas to avoid missing better peaks |

### Mountain Analogy

Think of it like searching for the highest mountain on Earth:

| Approach | Method | Time |
|----------|--------|------|
| ❌ Exhaustive | Walk every square meter of the planet | Centuries |
| ✅ Smart | Fly over, spot tall peaks, climb the promising ones | Days |

## 🔧 Try It Yourself!

Run this script to see the numbers for your levels:

`powershell
python scripts/count_builds.py
`

This reads your saved builds and calculates exactly how many combinations exist at your level.

## 🤔 FAQ

**Q: If we can't test everything, how do we know the result is good?**

A: Statistical sampling! Testing 50,000 random samples from a space of quintillions gives high confidence that we've found a build in the top percentiles. The evolution phases then refine this further.

**Q: Should I run the optimizer multiple times?**

A: Yes! Each run has different random seeds. Running 3-5 times and comparing results helps find better builds.

**Q: Why does higher level = more combinations?**

A: More points to distribute = exponentially more ways to distribute them. It's like: with 5 points across 3 stats you have limited options, but with 69 points across 9 talents, the possibilities explode.

---

*The search space problem is why tools like this exist - finding good builds manually is nearly impossible, but smart algorithms can find excellent solutions in practical time.*
