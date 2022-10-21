The dynamics-w90 package contains the following programs:

1. [[wann_evol]] / [[wann_evol_mpi]]: Computes the time-dependent dynamics of an electron system described by a Wannier Hamiltonian upon laser excitation and computes various observables. Direct implementation of the gauge-invariant formulation from [Phys. Rev. B 103, 1155409 (2021)](https://link.aps.org/doi/10.1103/PhysRevB.103.155409) 
2. [[wann_calc]]: Calculation of band properties including orbital weights, spin texture, Berry curvature and orbital angular momentum (OAM). We implemented the modern theory of OAM to include all non-local contributions.
3. [[wann_prune]]: Compresses a Wannier Hamiltonian by cutting small hopping amplitudes. Output can be written in original Wannier90 or in hdf5 format.
4. [[wann_soc]]: Extends a Wannier Hamiltonian in spin space and adds atomic spin-orbit coupling (SOC).
5. [[arpes]] / [[arpes_mpi]]: Computes angle-resolved photoemission spectrum from Wannier functions. 