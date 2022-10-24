<p align="center">
![dynamics-w90-logo](https://user-images.githubusercontent.com/53534090/197502799-cdeefb8c-6de6-4f3b-b52c-17af09db9849.svg)
</p>

The **dynamics-w90** package is a collection of codes for describing light-matter coupling and related properties from Wannier functions. The code is under active development by [Michael Schüler](https://sites.google.com/view/schueler-research-group/home) and collaborators.

The programs are written in modern Fortran, while interface and plotting scripts are written in python.

## Features ##

### Current features ###
* Simulation time-dependent dynamics in the presence of electric fields, implementing the gauge-invariant formulation from [Phys. Rev. B 103, 1155409 (2021)](https://link.aps.org/doi/10.1103/PhysRevB.103.155409) 
* Simple manipulation of Wannier Hamiltonians: including atomic spin-orbit coupling, compression of the hoppings
* Calculation of band properties including orbital weights, spin texture, Berry curvature and orbital angular momentum (OAM). We implemented the modern theory of OAM to include all non-local contributions.
* Calculation of the quantum metric.
* Slab construction from the bulk Wannier Hamiltonian to study surfaces.
* Calculation angle-resolved photoemission spectra.

### Planned future features ###
* Electron-phonon scattering dynamics within the Boltzmann equation approach.
* Implementation of the generalized Kadanoff-Baym ansatz.

See the [[Programs]] section for more details on the available programs and how to run them.

## Installation ## 

Details on how to install **dynamics-w90** can be found on the [[Installation]] page.

## Description ##

The **dynamics-w90** package builds on the [Wannier90](http://www.wannier.org) code for obtaining projective or maximally localized Wannier functions. The [[Formalism]] section describes the methodology in more detail.

## License ##

This project is licensed under the MPL 2.0 License - see the [[LICENSE]] file for details.
