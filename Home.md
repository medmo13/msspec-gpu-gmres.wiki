<p align="center"><img src="https://raw.githubusercontent.com/medmo13/msspec-gpu-gmres/main/docs/assets/msspec-gpu-gmres_banner.svg" alt="MsSpec GPU GMRES" width="100%"/></p>

# MsSpec GPU Matrix-Free Restarted GMRES

`msspec-gpu-gmres` solves the real-space Lippmann--Schwinger multiple-scattering equation $(\mathbf{I} - \mathbf{G}_0\mathbf{T})\mathbf{X} = \mathbf{B}$ on CUDA GPUs without storing dense $16 N^2$ matrices.

## Repository Layout

- `gpu_solver/`: Matrix-free axial propagation (`kernels_matvec.cuh`), preconditioning (`precond_gpu.cuh`), post-processing (`post_gpu.cuh`), GMRES driver (`gmres_gpu.cu`), and hardware probe (`device_probe.cu`).
- `msspec_src/`: Integrated `MsSpec` Python/Fortran tree (`phd_gm_noso_nosp_nosym`), vectorized cluster loading, and SHA-256 `PHAGEN` disk cache.
- `benchmarks/`, `results/`: Experimental XPD/LEPD comparisons (`Sb/Ag(111)`, `Au2Sn/Au(111)`, `Ag(001)`, `Cu(111)`) and cluster-size scaling archives.
- `tests/`: Unit, integration, and `tests/e2e_suite/` checks.
