# quantum-walk-tsp-aco
# Quantum Walk-Based Sampling for the Travelling Salesman Problem

## A Comparative Experimental Study With Ant Colony Optimization

This repository contains the code and paper for an empirical comparison between a **Continuous-Time Quantum Walk (CTQW)** sampler and a classical **Ant Colony Optimization (ACO)** solver on a **50-city Euclidean Travelling Salesman Problem (TSP)**. The quantum walk is run on the PennyLane statevector simulator and on real IBM Quantum hardware (`ibm_kingston`, 156 qubits).

> **Author:** Gyanendra Sai Potlapalli, Department of Computer Science and Engineering, Chandigarh University



## Overview

The study asks three questions under an identical budget of **6,000 candidate tour evaluations**:

1. **Solution quality** – which method finds the shorter closed tour?
2. **Computational efficiency** – how do wall-clock times compare across CPU (ACO), statevector simulation (PennyLane) and real hardware (IBM Quantum)?
3. **Hardware feasibility** – how does a 6-qubit unitary quantum-walk circuit behave on a physical superconducting processor?

**Instance:** the first 50 coordinates of the TSPLIB `a280` benchmark (cities labelled `A`–`Z`, `AA`–`AX`), modelled as a complete, symmetric, 2D Euclidean graph. No local search (2-opt / Lin–Kernighan) is used, so the raw path-construction ability of each paradigm is isolated. A fixed seed (`seed = 7`) is used for reproducibility.

## Key Results

| Metric | ACO | PennyLane CTQW | Qiskit CTQW (IBM hardware) |
|---|---|---|---|
| Platform | Classical (Python/NumPy) | Statevector simulator | `ibm_kingston` (156 qubits) |
| Qubits / state space | – | 6 qubits (64 states) | 6 qubits (64 states) |
| Runs / shots | 6,000 (40 ants × 150 iterations) | 6,000 sampled tours | 1,000 shots |
| Best tour length | **658.469** | 1,018.153 | N/A (probability distribution) |
| Time (s) | 22.9685 | **13.7050** | 14.5449 |
| Valid 50-city tour | Yes | Yes | 78.6 % valid states (786 / 1000) |

**Takeaways**

- The PennyLane CTQW ran about **40.3 % faster** than ACO (13.71 s vs 22.97 s), mainly because the unitary `U(t)` is precomputed once.
- ACO found a **much shorter tour** (658.469 vs 1018.153). The CTQW sampler is non-adaptive: its transition matrix is identical for sample 1 and sample 6,000, so it has no pheromone-style reinforcement and is forced into long "jump" edges once nearby cities are exhausted.
- On `ibm_kingston`, the transpiled circuit had **depth 14,615** and **22,906 gates**. Hardware noise pushed the measured distribution close to uniform over all 64 basis states (about 15.6 counts per state), so the hardware run did not reproduce the simulated transition structure.

## Method Summary

**Quantum walk**

1. Build the distance matrix `D` from the 2D Euclidean metric.
2. Weighted adjacency: `A_ij = 1 / d_ij` (`i ≠ j`), normalised by its maximum entry: `A_norm = A / max(A)`.
3. Hamiltonian: `H = −γ · A_norm`, with `γ = 1.0`, zero-padded from 50×50 to 64×64 (6 qubits).
4. Evolution: `U(t) = exp(−iHt)` with `t = 1.0`, computed via `scipy.linalg.expm`.
5. Transition probabilities: `P(j | i, t) = |⟨j|U(t)|i⟩|²`. Self-transitions and padded states (`j ≥ 50`) are masked and the remainder renormalised over unvisited cities to sample Hamiltonian cycles starting from city `A`.

**Ant Colony Optimization (Ant System)**

- 40 ants, 150 iterations (= 6,000 evaluations)
- `α = 1.0`, `β = 3.0`, evaporation `ρ = 0.5`, deposit constant `Q = 100`
- Heuristic `η_ij = 1 / d_ij`, initial pheromone `1.0`

## Repository Structure

A suggested layout (adjust the file names to match your repo):

```
.
├── README.md
├── requirements.txt
├── code_ibm_qw_vs_aco.py        # Main experiment script (ACO + PennyLane QW + Qiskit/IBM QW)
└── paper/
    └── Quantum_Walk_Based_Sampling_for_the_Travelling_Salesman_Problem.pdf
```

The script is organised into numbered sections:

| Section | Contents |
|---|---|
| 0 | IBM Quantum settings (`RUN_ON_IBM`, `IBM_BACKEND_NAME`, shot counts) |
| 1 | 50-city coordinates and distance matrix |
| 2 | Common TSP helpers (`route_length`, `show_route`) |
| 3 | `run_aco()` – Ant Colony Optimization |
| 4 | `run_quantum_walk()` – PennyLane CTQW sampler |
| 5 | `build_qiskit_quantum_walk()` – Qiskit circuit, Aer simulation or IBM hardware run |
| 6–12 | Execution, result printing, route comparison and validation |
| 13–15 | Plots: route comparison, transition-probability heatmap, execution-time bars |
| 16 | Final summary |

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -U qiskit qiskit-aer qiskit-ibm-runtime pennylane numpy matplotlib
pip install "scipy>=1.13,<1.15"
```

Or, with a `requirements.txt`:

```text
qiskit
qiskit-aer
qiskit-ibm-runtime
pennylane
numpy
matplotlib
scipy>=1.13,<1.15
```

```bash
pip install -r requirements.txt
```

## IBM Quantum Setup

Running on real hardware requires an IBM Quantum account and API key.

1. Create an account at <https://quantum.ibm.com> and copy your API key and instance CRN.
2. Save your credentials **once** on your own machine (do not put them in the script):

```python
from qiskit_ibm_runtime import QiskitRuntimeService

QiskitRuntimeService.save_account(
    token="<YOUR_IBM_QUANTUM_API_KEY>",
    instance="<YOUR_INSTANCE_CRN>",   # optional
    set_as_default=True,
    overwrite=True,
)
```

Alternatively, export them as environment variables (never commit them):

```bash
export QISKIT_IBM_TOKEN="<YOUR_IBM_QUANTUM_API_KEY>"
export QISKIT_IBM_INSTANCE="<YOUR_INSTANCE_CRN>"
```

> **Security note:** never commit API tokens to Git. If a token has ever been pushed or shared, revoke it from your IBM Quantum account and generate a new one. Add any local credential files to `.gitignore`.

## Usage

Run the full experiment:

```bash
python code_ibm_qw_vs_aco.py
```

To run **without** an IBM account, use the local Aer simulator by setting this near the top of the script:

```python
RUN_ON_IBM = False
```

The script will then:

1. Run the 6-qubit Qiskit quantum walk (Aer or IBM hardware).
2. Run ACO (6,000 evaluations).
3. Run the PennyLane CTQW sampler (6,000 sampled tours).
4. Print routes, distances, timings and validation checks, and show the plots.

Note: the PennyLane and ACO results are deterministic for `seed = 7`. Hardware results vary between runs, and queue time depends on the backend load.

## Configuration

| Parameter | Default | Description |
|---|---|---|
| `RUN_ON_IBM` | `True` | `True` → IBM hardware, `False` → local Aer simulator |
| `IBM_BACKEND_NAME` | `None` | `None` → least busy backend; or a name such as `"ibm_kingston"` |
| `IBM_SHOTS` | `1000` | Shots on IBM hardware |
| `AER_SHOTS` | `6000` | Shots on the Aer simulator |
| `run_aco(ants, iterations, seed)` | `40, 150, 7` | ACO budget and seed |
| `run_quantum_walk(samples, walk_time, gamma, seed)` | `6000, 1.0, 1.0, 7` | CTQW sample count, evolution time `t`, hopping rate `γ`, seed |

## Outputs

- Console report: best ACO tour, best CTQW tour, distances, timings, validity checks, and Qiskit/IBM measurement counts (valid city states are reported per city).
- Plots:
  - 2D route comparison of the best ACO and CTQW tours
  - CTQW transition-probability heatmap `P(j | i, t)` over the 50 cities
  - Execution-time bar chart (ACO vs PennyLane vs Qiskit)

## Limitations

- **Non-adaptive walk:** `t` and `γ` are fixed, and `U(t)` never changes during sampling, so there is no learning from tour cost.
- **No local search:** neither method uses 2-opt/3-opt, so tours may contain crossing edges.
- **Dense unitary:** the 64×64 matrix is passed as a generic `UnitaryGate`, so Qiskit cannot exploit sparsity or use Trotterisation. This is the cause of the very deep circuit.
- **Single instance, single seed:** results are for one 50-city instance and one seed. Statistical conclusions would need multiple seeds and instances.
- **Hardware results are noise-dominated:** the IBM run is a feasibility test, not a source of tour-quality results.





## License

Add a license of your choice (for example MIT) as a `LICENSE` file and update this section.
