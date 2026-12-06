FCC-QLinkCount — Paper II Code and Data
Finite-spin U(1) quantum-link dynamics with four-mode matter on a tetrahedral FCC Delaunay cluster

Author: Soham Pramod Deshmukh
ORCID: 0009-0009-3376-6719
Software version: 1.0.0
Research series: FCC-QLinkCount, Paper II code release
Release date: 5 December 2026
This repository is the code-and-data release only. It does not contain the Paper II manuscript PDF or LaTeX source. The associated manuscript is maintained and submitted separately.

Overview
This repository provides Python source code, numerical result files, generated figures, geometry checks and integrity tests for the second stage of the FCC-QLinkCount research programme. It continues the kinematic physical-sector counting of Paper I by constructing and analysing a finite-spin U(1) quantum-link Hamiltonian with four fermionic matter modes per vertex.

The numerical dynamics are calculated on one regular tetrahedral Delaunay 3-cell. Its boundary is the simple graph K4, with four vertices, six links and four triangular plaquettes. The implementation preserves the Paper I link representation, incidence orientation, matter charge convention and local Gauss-law definition.

The K4 calculation is not the periodic N_c=1 FCC quotient. That quotient has four vertices and 24 distinct link identities (four parallel links per unordered vertex pair). Nor is this release a simulation of the 108-site periodic FCC Delaunay complex. Those distinctions are essential to interpreting the Hilbert-space dimensions and spectra.
Model conventions
Each oriented link carries an integer-spin S quantum-link representation with
\[
E_e=S_e^z,\qquad U_e=\frac{S_e^+}{\sqrt{S(S+1)}}.
\]
Each vertex carries four fermionic modes, with occupation and charge
\[
n_x=\sum_{\alpha=1}^{4}\psi^\dagger_{x\alpha}\psi_{x\alpha},\qquad q_x=n_x-2.
\]
For the oriented incidence matrix B, the physical states satisfy
\[
G_x=(BE)_x-q_x=0.
\]
The Hamiltonian includes electric-field energy, gauge-covariant matter hopping, a local matter offset, and oriented triangular plaquette terms. Numerical calculations use sparse matrices and sparse low-eigenpair solvers.
Main numerical results
At the demonstration parameters
- S = 1
- g_E^2 = 0.45
- t = 0.35
- kappa = 0.12
- Delta = 0
for the complete physical K4 sector, the archived results are:
Quantity	Result
Unconstrained kinematic Hilbert-space dimension	47,775,744
Gauge-invariant physical-sector dimension	137,574
Contributing link-flux configurations	549
Sparse Hamiltonian nonzero entries	2,024,790
Ground-state energy	-3.6857228032 (model units)
Ground-state multiplicity	2
Gap above the ground-state multiplet	0.3801801939 (model units)
Maximum eigenpair residual across reported runs	3.70 × 10⁻¹⁰


A separate link-spin sweep is calculated only in the balanced flavour-number block with N_alpha = 2 for each of the four flavours. It is not a full physical-sector spectrum for S=2 or S=3.
Link spin S	Full physical dimension (Paper I count)	Balanced-block dimension	Lowest block energy	Gap above block ground multiplet
1	137,574	12,708	-3.6857228032	0.3801801939
2	739,890	72,324	-3.8025105350	0.3400179871
3	2,114,406	209,700	-3.8362935956	0.3275524811


The repository also contains a six-point hopping scan, ground-space link-flux and local-occupation distributions, charge-covariance diagnostics, plaquette expectations, and an energy decomposition. Energies are in model units, not physical mass units.
Repository contents
.
├── reproduce_paper2.py          # Basis construction, Hamiltonian, sparse eigensolvers, observables
├── make_figures.py               # Geometry and result-figure generation
├── requirements.txt              # General dependency bounds
├── requirements-tested.txt       # Versions used for the archived run
├── requirements-dev.txt          # Test dependency
├── figures/                      # 12 figures as vector PDF and PNG
├── supplementary/                # Numerical spectra, scans and diagnostics (JSON)
├── tests/                        # Release-integrity tests
├── logs/                         # Reproduction and figure-generation logs
├── .github/workflows/tests.yml   # GitHub Actions test workflow
├── .zenodo.json                  # Zenodo software-record metadata
├── CITATION.cff                  # Software citation metadata
├── CITATIONS.bib                 # BibTeX entries
├── CODE_RELEASE_VALIDATION.json  # Code/data release validation summary
├── RELEASE_CONTENTS.txt         # Included/excluded file inventory
├── ZENODO_DESCRIPTION.md         # Paste-ready Zenodo description
├── GITHUB_DESCRIPTION.txt       # Paste-ready GitHub short description
└── PUBLISHING.md                 # Code-only upload instructions
No manuscript PDF or LaTeX manuscript source is included in this repository.
Installation
Use Python 3.13.5 and the pinned dependency versions for closest reproduction of the archived calculations:
python -m pip install -r requirements-tested.txt
For a compatible environment using the declared lower bounds instead:
python -m pip install -r requirements.txt
Reproduce the calculations
From the repository root:
python reproduce_paper2.py
This command reconstructs the physical basis, assembles the sparse Hamiltonians, computes the complete S=1 physical-sector low-energy spectrum, performs the balanced-block S=1,2,3 sweep and the six-point hopping scan, and writes the machine-readable outputs under supplementary/.

Regenerate the twelve figure pairs from the archived JSON outputs:
MPLBACKEND=Agg python make_figures.py
Run the release-integrity tests:
python -m pip install -r requirements-dev.txt
pytest -q
The archived full run completed in approximately 33.3 seconds with a peak resident memory of approximately 597 MB in the recorded environment. Runtime and memory use depend on hardware and numerical-library versions.
Testing and validation
The integrity tests check the archived spectrum, balanced-block spin sweep, hopping scan, rhombic-dodecahedron geometry values, energy decomposition, charge-neutrality diagnostics, and existence of the expected source/figure/data assets. The GitHub Actions workflow runs these checks on pushes and pull requests.

The archived diagnostics report exact Hermiticity of the constructed matrices, zero missing physical transitions, and low-eigenpair residuals below 3.7e-10 across the reported calculations. These are numerical checks of the finite models, not independent experiments or evidence of a continuum theory.
Figures and numerical data
All twelve figure sets are available in figures/ in vector PDF and PNG formats. The JSON files in supplementary/ are the machine-readable plotted data and calculation outputs. Figures are regenerated from these numerical outputs and the explicit geometric construction in make_figures.py.
Relation to Paper I
Paper I established exact physical-sector counting for integer-spin U(1) quantum-link matter on periodic FCC multigraphs. This code release extends the same local representation and Gauss-law conventions to a finite tetrahedral K4 dynamical calculation.

Paper I manuscript:

Deshmukh, S. P. (2026). Exact Physical-Sector Counting for Integer-Spin U(1) Quantum-Link Matter on Periodic FCC Multigraphs (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.24786830

Paper I software archive:

FCC-QLinkCount (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24772853

These are two distinct Paper I records: one for the manuscript and one for its software. The ResearchGate listing is not a second publication and should not be cited as a duplicate.
Scientific scope and limitations
- This is a finite-cluster U(1) quantum-link calculation on one tetrahedral Delaunay K4 motif, not a periodic FCC bulk spectrum.
- The simple six-link K4 is not the periodic N_c=1 FCC multigraph with 24 distinct links.
- The 108-site periodic FCC Delaunay complex is a geometry audit target; its full quantum gauge Hamiltonian is not diagonalised here.
- The FCC Voronoi geometry is a prescribed reference geometry, not derived dynamically from information degrees of freedom in this code.
- The regular-reference discrete Hodge weights are audited separately; the demonstration K4 couplings are not calibrated to a full periodic-FCC gauge action.
- Four fermionic modes are four matter flavours in this model. They are not QCD colour, a Dirac spinor, an electron or quarks.
- No SU(3)/QCD, proton or neutron bound-state calculation, particle-mass prediction, continuum limit, thermodynamic limit or rotor-limit result is claimed.
- A Planck-length hard floor is not imposed in the Hamiltonian or numerical calculation.

Licensing

This repository uses separate licences for different components:

- **Source code:** MIT License. See `LICENSE`.
- **Numerical data, generated figures and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE-CC-BY-4.0`.

Third-party libraries retain their respective licences.

Citation

If you use this repository, its source code, numerical data, or generated figures, please cite the archived software release:
Deshmukh, S. P. (2026). FCC-QLinkCount Paper II Code and Data: Finite-Spin U(1) Quantum-Link Dynamics on a Tetrahedral FCC Delaunay Cluster (Version 1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.24886230

DOI: 10.5281/zenodo.24886230
Related work — Paper I
Paper I manuscript:

Deshmukh, S. P. (2026). Exact Physical-Sector Counting for Integer-Spin U(1) Quantum-Link Matter on Periodic FCC Multigraphs (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.24786830

Paper I software archive:

FCC-QLinkCount (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24772853

These are two distinct Paper I records: one is the manuscript and the other is its software archive. The ResearchGate listing is a mirror/listing of the manuscript, not a second publication and should not be cited as a duplicate.

The Paper II manuscript is maintained separately from this code-and-data repository and should be cited independently when its manuscript record is available.
Acknowledgements
The numerical calculations and visualisations use Python and scientific-computing libraries, including NumPy, SciPy and Matplotlib. The mathematical formulation, code, numerical results and interpretations remain the responsibility of the repository author.
