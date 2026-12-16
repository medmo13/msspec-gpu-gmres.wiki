# Matrix-Free Formulation

## Rotated $z$-Axis Rehr--Albers Operator

The solver evaluates $\mathbf{y} = (\mathbf{I} - \mathbf{G}_0\mathbf{T})\mathbf{x}$ matrix-free using rotated $z$-axis Rehr--Albers pair propagation paired with singularity-free double-precision Risbo $\mathrm{SU}(2)$ Wigner tables and first-order $\mathrm{SU}(2)$ Taylor displacement clustering for thermal disorder.

## Defect Correction & Preconditioning

- **Outer Loop**: Unpruned exact residual evaluation combined with analytical optical and curved-wave Born angular-momentum pruning inside the Krylov inner space.
- **GPU Preconditioners**: Spanning-tree backward/forward substitution, nearest-neighbor polynomial smoothing, and coupled eight-atom core block-Jacobi inversion for strongly backscattering regimes ($\rho(\mathbf{K}) \ge 1$).
