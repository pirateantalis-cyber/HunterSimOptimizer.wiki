# Frequently Asked Questions

## General Questions

### What is Hunter Sim Optimizer?
A build optimization tool for Interstellar Hunt in CIFI (Cell Idle Factory Incremental). It simulates millions of build configurations to find the best talent and attribute allocations for your hunter.

### Which hunters are supported?
- **Borge** - Fully supported, validated up to stage 300+
- **Ozzy** - Fully supported, validated up to stage 200+
- **Knox** - Fully supported, validated up to stage 100+

### Is it safe to use?
Yes! This tool only runs simulations locally on your computer. It does not:
- Connect to game servers
- Modify game files
- Send any data anywhere (unless you submit a build via GitHub)

---

## Optimization Questions

### Why can't I test EVERY possible build?
**Because there are too many!** At level 69, Borge alone has **347 quintillion** possible builds. Testing all of them at 65,000/second would take **170 billion years**.

See [Why Smart Search?](Why-Smart-Search) for the full explanation.

### How long should optimization take?
- **Quick scan:** 5-10 minutes
- **Thorough search:** 30-60 minutes
- **Exhaustive (recommended):** 2-4 hours

Longer runs explore more of the search space and find better builds.

### Should I run optimization multiple times?
Yes! Each run uses different random seeds. Running 3-5 times and comparing results helps ensure you've found a good build.

### Why do different runs give different results?
The optimizer uses randomness:
1. Random initial population
2. Random mutations
3. Random crossover

This exploration is intentional - it helps avoid getting stuck in local optima.

---

## Build Questions

### Can I apply all optimizer suggestions?
**Partially.** The optimizer finds optimal stat distributions, but not all stats can be respec'd in-game:

| Category | Can Respec? | Action |
|----------|-------------|--------|
| Talents | ✅ Yes | Change to match optimizer |
| Attributes | ✅ Yes | Change to match optimizer |
| Core Stats | ❌ No | Use for future investment guidance |

### What optimization metric should I use?
Depends on your goals:

| Goal | Metric |
|------|--------|
| Farming resources | Total Loot |
| Leveling up | XP |
| Pushing further | Stages |
| Kill achievements | Kills |

### My build isn't saving, what's wrong?
**EXE users:** Builds save to `%LOCALAPPDATA%\HunterSimOptimizer\`. Make sure you have write access.

**Source users:** Builds save to `hunter-sim/IRL Builds/`. Check the folder exists.

---

## Accuracy Questions

### How accurate is the simulation?
Very accurate! We validate against [hunter-sim2](https://hunter-sim2.netlify.app/home):

| Comparison | Accuracy |
|------------|----------|
| Our Python vs Our Rust | 99.7% |
| Our sims vs WASM | 99%+ |

### Why are there small differences from the game?
Several factors cause minor variance:
- **RNG** - Random crits, dodges, drops
- **Floating point** - Tiny calculation differences
- **Rounding** - Different languages round differently

These differences are <1% and don't affect optimization quality.

### Can I help improve accuracy?
Yes! Submit your in-game build data:

**[Submit Your Build](https://github.com/pirateantalis-cyber/HunterSimOptimizer/issues/new?template=build_submission.yml)**

We use community submissions to validate and refine our formulas.

---

## Technical Questions

### Why is Rust faster than Python?
- **Compiled vs Interpreted:** Rust compiles to native machine code
- **No GIL:** Rust uses true multi-threading
- **Memory layout:** Rust has cache-friendly data structures
- **Zero overhead:** No runtime type checking

Result: **650× faster** simulations.

### Can I run this on Mac/Linux?
Currently the exe is Windows-only. However, you can run from source:

`ash
git clone https://github.com/pirateantalis-cyber/HunterSimOptimizer.git
cd HunterSimOptimizer
pip install -r requirements.txt
python hunter-sim/gui_multi.py
`

The Rust backend needs to be compiled for your platform.

### How do I build the Rust backend?
`powershell
cd hunter-sim-rs
cargo build --release
maturin build --release --interpreter python
pip install target/wheels/*.whl
`

Requires Rust toolchain and maturin.

---

## Troubleshooting

### The exe won't start
1. Make sure you extracted it (don't run from inside a zip)
2. Try running as Administrator
3. Check antivirus isn't blocking it

### Optimization completes instantly with 0 results
Check that your build has valid stats (level > 0, HP > 0, etc.)

### The GUI is frozen during optimization
Normal! Optimization is CPU-intensive. Progress updates as it runs.

### I get an error about missing rust_sim
The Rust backend may not be installed. Either:
1. Download the pre-built exe (includes everything)
2. Build the Rust library from source (see Technical Questions)

---

## Still have questions?

Open an issue on GitHub: [Report an Issue](https://github.com/pirateantalis-cyber/HunterSimOptimizer/issues/new)
