# UFT-F Quantum Architecture: Base-24 Qudits with CGU Pruning

[![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.17970790.svg)](https://doi.org/10.5281/zenodo.17970790)

Open-source simulations demonstrating the Complexity-Gated Unitary (CGU) for O(1) average complexity in fault-tolerant quantum computing. Grounded in Unified Field Theory-F (UFT-F), this architecture uses Base-24 qudits, ACI for topological stability, and Hopf calibration for drift immunity.

## Key Results
- **Efficiency**: ~48.8% gate reduction via Redundancy Cliff pruning (QE2.py).
- **Stability**: 99.83% fidelity under ±50 kHz drift; perfect crosstalk rejection (F=1.0000 at 20% leakage) via ACI quadratic residues (crosstalk.py/crosstalk2.py).
- **Algorithms**: 100% Grover amplification; Shor's factorization of 15 (shorFactors.py).
- **Proofs**: Base-24 axiomatic necessity (proofByImpossibility.py); ACI derives 8 stable lanes for 3-qudit registers.

## Setup
1. Clone: `git clone https://github.com/yourusername/uftf-quantum-architecture.git`
2. Install: `pip install -r requirements.txt` (numpy, matplotlib, qutip).
3. Run: `python src/QE2.py` (or others—see outputs/).

## Full Paper
[Manuscript PDF](docs/QuantumComputer_(3).pdf) | [Zenodo DOI](https://doi.org/10.5281/zenodo.17970790)

## License
MIT for code; CC-BY-4.0 for paper/docs.

For collaboration (e.g., Project Genesis/IC labs), contact brendan.lynch@uftf.org.
