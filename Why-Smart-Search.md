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

Imagine the search space as a **mountain range**:

> **Peaks** = Great builds (high loot, many stages)
> 
> **Valleys** = Bad builds (die early, low loot)
> 
> **The Tallest Peak** = The optimal build we're searching for

**Exhaustive search** would walk every inch of every mountain - impossible when the range has quintillions of square feet!

**Smart search** is like having a helicopter:

| Step | Strategy | What Happens |
|------|----------|--------------|
| 1️⃣ | **Aerial Survey** | Drop random samples across the landscape |
| 2️⃣ | **Spot the Peaks** | See which samples landed on high ground |
| 3️⃣ | **Climb Up** | From high spots, walk uphill to find summits |
| 4️⃣ | **Hop Between Peaks** | Jump to other mountains to find taller ones |

### Real-World Analogy

Finding the best build is like finding the highest mountain on Earth:

| Approach | Method | Time Required |
|----------|--------|---------------|
| ❌ Exhaustive | Walk every square meter of Earth's surface | ~50,000 years |
| ✅ Smart | Fly over, spot tall peaks, climb promising ones | Days |

We can't guarantee we found THE highest peak, but we definitely found one of the very tall ones!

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
