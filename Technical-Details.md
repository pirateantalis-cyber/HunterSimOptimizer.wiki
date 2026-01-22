# Technical Details

This page covers the technical architecture of the Hunter-Sim Optimizer.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    GUI (Python/Tkinter)                 │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │   Borge     │ │    Knox     │ │    Ozzy     │       │
│  │   Panel     │ │   Panel     │ │   Panel     │       │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘       │
│         │               │               │               │
│         ▼               ▼               ▼               │
│  ┌─────────────────────────────────────────────────┐   │
│  │              Battle Arena (Canvas)               │   │
│  │         Animated hunters vs enemies              │   │
│  └─────────────────────────────────────────────────┘   │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│              Rust Backend (PyO3 bindings)               │
│  ┌─────────────────────────────────────────────────┐   │
│  │               hunter_sim_lib.pyd                 │   │
│  │  ┌─────────┐ ┌───────────┐ ┌──────────────┐    │   │
│  │  │ Hunter  │ │ Simulation│ │  Optimizer   │    │   │
│  │  │ Module  │ │  Engine   │ │   (Rayon)    │    │   │
│  │  └─────────┘ └───────────┘ └──────────────┘    │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| GUI | Python 3.12 + Tkinter |
| Animation | Canvas widgets |
| Simulation | Rust + Rayon |
| Python Binding | PyO3 |
| Packaging | PyInstaller |
| Distribution | GitHub Releases |

## Rust Backend

### Why Rust?

- **Performance**: 10-100x faster than pure Python
- **Parallelism**: Rayon for work-stealing thread pool
- **Safety**: No segfaults, no data races
- **PyO3**: Easy Python integration

### Key Modules

#### `hunter.rs`
Defines hunter structs and combat logic:
```rust
pub struct Hunter {
    pub hp: f64,
    pub max_hp: f64,
    pub power: f64,
    pub regen: f64,
    pub acd: f64,
    // ...
}
```

#### `simulation.rs`
Runs the battle simulation:
```rust
pub fn simulate(hunter: &Hunter) -> SimResult {
    let mut state = SimState::new(hunter);
    while state.hunter_alive() {
        state.tick();
    }
    state.into_result()
}
```

#### `python.rs`
PyO3 bindings for Python:
```rust
#[pyfunction]
fn run_simulation(config: PyDict) -> PyResult<PyDict> {
    let hunter = Hunter::from_config(config)?;
    let result = simulate(&hunter);
    Ok(result.to_py_dict())
}
```

### Parallel Simulation

Using Rayon for parallel iteration:
```rust
use rayon::prelude::*;

pub fn batch_simulate(configs: Vec<Config>) -> Vec<SimResult> {
    configs.par_iter()
        .map(|cfg| simulate(&Hunter::from(cfg)))
        .collect()
}
```

## File Structure

```
hunter-sim/
├── hunter-sim/          # Python package
│   ├── gui_multi.py     # Main GUI application
│   ├── hunters.py       # Hunter class definitions
│   ├── sim.py           # Python simulation (fallback)
│   └── units.py         # Unit/stat definitions
├── hunter-sim-rs/       # Rust library
│   ├── Cargo.toml       # Rust dependencies
│   └── src/
│       ├── lib.rs       # Library entry point
│       ├── hunter.rs    # Hunter structs
│       ├── simulation.rs# Sim engine
│       └── python.rs    # PyO3 bindings
├── builds/              # Build configurations
│   ├── empty_borge.yaml
│   ├── empty_knox.yaml
│   └── empty_ozzy.yaml
└── dist/                # Built executable
    └── HunterSimOptimizer.exe
```

## Building from Source

### Prerequisites
- Python 3.12+
- Rust toolchain (cargo)
- PyInstaller

### Build Rust Library
```bash
cd hunter-sim-rs
cargo build --release
cp target/release/hunter_sim_lib.pyd ../hunter-sim/
```

### Build Executable
```bash
python -m PyInstaller hunter_sim_gui.spec
```

### Run from Source
```bash
python hunter-sim/gui_multi.py
```

## Configuration Files

### Build YAML Format
```yaml
meta:
  level: 100
  name: "My Build"
  hunter: "borge"

stats:
  hp: 200
  power: 150
  regen: 50
  acd: 1.2

talents:
  t0: 5
  t1: 3
  # ...

inscryptions:
  i0: 2
  i33: 5  # XP bonus for Ozzy
```

## Performance Benchmarks

| Operation | Python Only | Rust Backend |
|-----------|-------------|--------------|
| Single simulation | 50ms | 0.5ms |
| 1000 simulations | 50s | 0.5s |
| Full optimization | 10+ min | 30s |

## Threading Model

```
Main Thread (GUI)
    │
    ├── Animation loop (60fps)
    │
    └── Optimization Thread
            │
            └── Rust Thread Pool (Rayon)
                    ├── Worker 1
                    ├── Worker 2
                    ├── ...
                    └── Worker 22
```

The GUI remains responsive during optimization because:
1. Optimization runs in a separate Python thread
2. Rust uses its own thread pool via Rayon
3. Results are queued back to the main thread
