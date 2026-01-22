# Loot & XP Formulas

This page documents the **exact loot and XP formulas** reverse-engineered from the CIFI Tools WASM.

## Per-Kill Formulas

Each enemy kill grants loot and XP based on the current stage:

| Resource | Formula | % of Total Loot |
|----------|---------|-----------------|
| **Mat1 (Obsidian)** | `stage × 0.347 × multiplier` | 37.5% |
| **Mat2 (Behlium)** | `stage × 0.330 × multiplier` | 35.7% |
| **Mat3 (Hellish-Biomatter)** | `stage × 0.247 × multiplier` | 26.7% |
| **XP** | `stage × 0.0755 × multiplier × xp_bonus` | — |

## Loot Multiplier

The `multiplier` includes bonuses from:
- **Talents** (t0-t39)
- **Attributes** (a0-a39)
- **Inscryptions** (i0-i39)

## XP Bonus

The `xp_bonus` includes inscription bonuses:

| Inscription | Effect |
|-------------|--------|
| **i33** | +75% XP per level (Ozzy only) |

For example, with `i33 = 5` on Ozzy:
```
xp_bonus = 1 + (5 × 0.75) = 4.75x XP
```

## WASM Technical Details

The formulas were derived from base arrays found in the CIFI Tools WASM:

### Base Arrays

| Resource | Base Array | Average |
|----------|------------|---------|
| Mat1 | `[1.0, 1.1, 1.3, 1.5, 1.7, 2.0, 3.2]` | 1.686 |
| Mat2 | `[1.0, 1.2, 1.4, 2.8]` | 1.600 |
| Mat3 | `[0.8, 1.0, 1.8]` | 1.200 |
| XP | `[1.0, 1.2]` | 1.100 |

### Divisor Calculation

The divisor normalizes across all arrays:
```
divisor = (1.686 + 1.6 + 1.2 + 1.1) / 4 × 1.05 = 1.4558
```

### Final Formula Derivation

```
Mat1 = stage × 0.3 × 1.686 / 1.4558 = stage × 0.347
Mat2 = stage × 0.3 × 1.600 / 1.4558 = stage × 0.330
Mat3 = stage × 0.3 × 1.200 / 1.4558 = stage × 0.247
XP   = stage × 0.1 × 1.100 / 1.4558 = stage × 0.0755
```

## Example Calculation

For a hunter at **Stage 50** with **278 kills** and no multipliers:

| Resource | Per Kill | Total (278 kills) |
|----------|----------|-------------------|
| Mat1 | 17.35 | 4,823.30 |
| Mat2 | 16.50 | 4,587.00 |
| Mat3 | 12.35 | 3,433.30 |
| XP | 3.77 | 1,048.06 |

## Verification

Run the test script to verify formulas:
```bash
cd hunter-sim
python test_sim_output.py
```

Expected output shows correct ratios:
```
Loot ratios (should be ~37.5% : 35.7% : 26.7%):
  Mat1/Total: 37.6%
  Mat2/Total: 35.7%
  Mat3/Total: 26.7%
  XP/Mat3: 0.31x (should be ~0.31)
```
