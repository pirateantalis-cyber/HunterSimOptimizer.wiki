# Technical Details

Architecture, performance, and implementation details for developers.

## Architecture Overview

`
┌────────────────────────────────────────────────────────────┐
│                    GUI (Tkinter)                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                   │
│  │  Borge   │ │   Ozzy   │ │   Knox   │  Hunter Tabs      │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                   │
│       │            │            │                          │
│       └────────────┼────────────┘                          │
│                    ▼                                       │
│         ┌─────────────────────┐                           │
│         │   Optimizer Engine   │                           │
│         │  (Python + Rust)     │                           │
│         └──────────┬──────────┘                           │
│                    │                                       │
│         ┌──────────┼──────────┐                           │
│         ▼          ▼          ▼                           │
│    ┌────────┐ ┌────────┐ ┌────────┐                       │
│    │ Core 1 │ │ Core 2 │ │ Core N │  Parallel Sims       │
│    └────────┘ └────────┘ └────────┘                       │
└────────────────────────────────────────────────────────────┘
`

## Project Structure

`
hunter-sim/
├── hunter-sim/           # Python simulation & GUI
│   ├── gui_multi.py      # Multi-hunter optimizer GUI
│   ├── gui.py            # Single hunter GUI (legacy)
│   ├── sim.py            # Python simulation engine
│   ├── hunters.py        # Hunter definitions (stats, talents)
│   └── run_optimization.py  # Optimization runner
│
├── hunter-sim-rs/        # Rust simulation backend
│   ├── src/
│   │   ├── lib.rs        # PyO3 bindings
│   │   └── sim.rs        # Rust simulation engine
│   └── Cargo.toml        # Rust dependencies
│
├── scripts/              # Utility scripts
│   └── count_builds.py   # Build combination calculator
│
└── builds/               # Sample builds
    └── sanity-checks/    # Validation builds
`

## Rust Backend (PyO3)

The Rust backend uses [PyO3](https://pyo3.rs/) to expose native Rust functions to Python.

### Building from Source

`powershell
cd hunter-sim-rs
cargo build --release
maturin build --release --interpreter python
pip install target/wheels/*.whl
`

### Performance Comparison

| Operation | Python | Rust | Speedup |
|-----------|--------|------|---------|
| Single Sim | 10ms | 0.015ms | 667× |
| 1000 Sims | 10s | 0.015s | 667× |
| Full Optimization | 2+ hours | 3 minutes | 40× |

### Parallelization

Rust uses [Rayon](https://docs.rs/rayon) for data-parallel simulation:

`ust
builds.par_iter()
    .map(|build| simulate(build))
    .collect()
`

This automatically distributes work across all CPU cores.

## Data Persistence

### EXE Users
Builds saved to: `%LOCALAPPDATA%\HunterSimOptimizer\`
- `my_borge_build.json`
- `my_knox_build.json`  
- `my_ozzy_build.json`

### Source Users
Builds saved to: `hunter-sim/IRL Builds/`

### Build Format (JSON)
`json
{
  "level": 69,
  "hp": 1500,
  "power": 800,
  "regen": 200,
  "acd": 100,
  "talents": {
    "t5": 5,
    "t8": 3,
    "t12": 7
  },
  "attributes": {
    "hp_percent": 10,
    "power_percent": 15
  }
}
`

## PyInstaller Packaging

The exe is built with PyInstaller:

`powershell
pyinstaller hunter_sim_gui.spec
`

### Frozen Mode Handling

PyInstaller apps run in "frozen" mode where:
- `sys.executable` points to the exe, not Python
- `__file__` points to temp extraction folder
- `sys.stderr` may be `None` (GUI apps)

We handle this with:
`python
if getattr(sys, 'frozen', False):
    # Use AppData for persistence
    # Use threading instead of subprocess
    # Safe logging wrapper
`

## Validation & Testing

### Comparison Script
`powershell
python compare_all_three.py
`

Compares Python, Rust, and WASM (via hunter-sim2) results.

### Unit Tests
`powershell
python -m pytest tests/
`

### Build Counting
`powershell
python scripts/count_builds.py
`

## API Reference

### Python Simulation
`python
from sim import Simulation

sim = Simulation(hunter_build)
result = sim.run()
print(result.stage, result.total_loot, result.xp)
`

### Rust Simulation
`python
import rust_sim

results = rust_sim.run_batch(builds, num_sims=100)
for r in results:
    print(r['stage'], r['loot'], r['xp'])
`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run validation tests
5. Submit a pull request

### Submitting Build Data

Help validate our formulas by submitting your in-game stats:

**[Submit Your Build](https://github.com/pirateantalis-cyber/HunterSimOptimizer/issues/new?template=build_submission.yml)**

## Dependencies

### Python
- `tkinter` - GUI framework
- `pyyaml` - YAML export
- `maturin` - Rust/Python bindings (build only)
- `pyinstaller` - Executable packaging (build only)

### Rust
- `pyo3` - Python bindings
- `rayon` - Parallelization
- `rand` - RNG
- `serde` - Serialization
