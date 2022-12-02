The dynamics-w90 package contains the following programs:

1. [wann_evol](#wann_evol) / [wann_evol_mpi](#wann_evol_mpi): Computes the time-dependent dynamics of an electron system described by a Wannier Hamiltonian upon laser excitation and computes various observables. Direct implementation of the gauge-invariant formulation from [Phys. Rev. B 103, 1155409 (2021)](https://link.aps.org/doi/10.1103/PhysRevB.103.155409) 
2. [wann_calc](#wann_calc): Calculation of band properties including orbital weights, spin texture, Berry curvature and orbital angular momentum (OAM). We implemented the modern theory of OAM to include all non-local contributions.
3. [wann_prune](#wann_prune): Compresses a Wannier Hamiltonian by cutting small hopping amplitudes. Output can be written in original Wannier90 or in hdf5 format.
4. [wann_soc](#wann_soc): Extends a Wannier Hamiltonian in spin space and adds atomic spin-orbit coupling (SOC).
5. [arpes](#arpes) / [arpes_mpi](#arpes_mpi): Computes angle-resolved photoemission spectrum from Wannier functions. 

 Computes the time-dependent dynamics of an electron system described by a 
 Wannier Hamiltonian upon laser excitation and computes various observables.

## wann_evol ##

Computes the time-dependent dynamics of an electron system described by a 
Wannier Hamiltonian upon laser excitation and computes various observables.

### Description ###

Computes the time evolution of the density matrix $\rho(\mathbf{k},t)$ in the
presence of an external electric field $\mathbf{E}(t)$ (dipole approximation).
The evolution can treated as fully coherent or as dissipative. 
The initial state $\rho_\mathrm{eq}(\mathbf{k},t)$ is computed in thermal equilibrium.

In the coherent case the evolution is computed by the unitary time-stepping 

$$\rho(\mathbf{k},t_{n+1}) = U(\mathbf{k},t_{n+1},t_n) \rho(\mathbf{k},t_{n}) U^\dagger(\mathbf{k},t_{n+1},t_n), $$ 

where $U(\mathbf{k},t_{n+1},t_n)$ is the time-evolution operator for time step 
$t_{n+1} = t_n + \Delta t$. We use the 4th order commutator-free method from
[J. Comp. Phys. 230, 5930 (2011)](http://www.sciencedirect.com/science/article/pii/S0021999111002300).

In the dissipative case we solve 

$$ \frac{d}{dt}\rho(\mathbf{k},t) = -i [H(\mathbf{k},t),\rho(\mathbf{k},t) ] + D[\rho(\mathbf{k},t)] $$

as an ODE using the 5th order Runge-Kutta-Fehlberg method. The dissipation term is given by

$$D[\rho(\mathbf{k},t)] = \frac{\rho(\mathbf{k},t) - \rho_\mathrm{eq}(\mathbf{k})}{T_1} + \left(\frac{1}{T_1} - \frac{1}{T_2}\right) \rho_\mathrm{off}(\mathbf{k},t) , $$ 
where $\rho_\mathrm{off}(\mathbf{k},t)$ is a purely off-diagonal matrix in the basis of the
instantaneous Hamiltonian $H(\mathbf{k},t)$ (Houston basis).

The time-dependent Hamiltonian $H(\mathbf{k},t)$ is constructed in velocity gauge (VG) or dipole gauge (DG).
In case of VG, both the Hamiltonian and the density matrix are presented in the band basis, while
the basis of Wannier orbitals is used in the DG. Check 
[Phys. Rev. B 103, 1155409 (2021)](https://link.aps.org/doi/10.1103/PhysRevB.103.155409) 
for more details.

### How to run ###

Run the `wann_evol` program by
```
./exe/wann_evol.x input_file output_prefix
```
If no output file is provided as the second argument, the program will run, but
no output will be produced.

@Note OpenMP parallization is used for some internal routines. Set `OMP_NUM_THREADS` 
   to control the number of threads used.

### Input variables ###
Input variables are read from `input_file` in Fortran name list format. The following
name list tags and variables are read:
#### HAMILTONIAN ####
* `MuChem`: the chemical potential (a.u.)
* `FixMuChem`: if `.true.`, the input chemical potential will be used. Otherwise the 
chemical potential will be recalculated to match the given filling.
* `Filling`: Filling of the bands, corresponding to the total number of electrons per unit cell 
(per spin without SOC).
* `Beta`: inverse temperature (a.u.)
* `file_ham`: File with the Wannier Hamiltonian. This is the `_tb.dat` file obtained from Wannier90,
           or an hdf5 file procuded by [wann_prune](#wann_prune) or [wann_soc](#wann_soc).
* `lm_gauge`: Velocity gauge (`lm_gauge=0`), dipole gauge (`lm_gauge=1`), empirical velocity gauge (`lm_gauge=2`), 
Peierls substitution (`lm_gauge=3`)
#### TIMEPARAMS ####
* `Nt`: The number of time steps.
* `Tmax`: The propagation time (a.u.)
* `output_step`: Calculate observables every `output_step` time steps.
* `relaxation_dynamics`: If set to `.true`, the equation of motion for the density matrix with
                      phenomenological damping `T1_relax` and decoherence `T2_relax` will be solved.
* `T1_relax`: diagonal relaxation towards the instantaneous equilibrium density matrix.
* `T2_relax`: decay time of off-diagonal elements of the density matrix.
* `file_field`: Data file with three-dimensional electric field. The following format is expected: 
time (1st column), Ex (2nd column), Ey (3rd column), Ez (4th column). 
The time and field strength is expected in atomic units.

!! #### OUTPUT ####
!! * `spin_current`: Triggers the calculation of spin currents for systems with SOC. The Hamiltonian
!!                   supports \(n_b = 2 n_\mathrm{orb}\) bands, where \(n_\mathrm{orb}\) is the
!!                   number of Wannier functions without spin. 
!! * `Output_Occ_KPTS`: If `.true.`, the momentum-dependent band occupation will be written to file.
!!                      This can produce large output file size; hdf5 support is recommended.
!!

#### KPOINTS ####
Specification of the k-points, which can be along a path, a Monkhorst-Pack grid, or a user-supplied. 
[K-points input](#K-points-input) for details.

### Output ###
If compiled with HDF5 support, after running the code the hdf5 file `output_prefix_observables.h5` will be produced. 
The observables can be plotted by using the script `python_utils/plot_obs.h5`.
Without HDF5 support there will be several output files `output_prefix_etot.txt`, `out/output_prefix_curr.txt` 
etc. that can directly be plotted or read by numpy's `loadtxt`.

## wann_evol_mpi ##

Computes the time-dependent dynamics of an electron system described by a 
Wannier Hamiltonian upon laser excitation and computes various observables.
This is the MPI parallelized version of [wann_evol](#wann_evol); the input and output are identical.

## wann_calc ##
Computes various Berry-phase related quantities from a Wannier Hamiltonian.
The Hamiltonian can also be extended to a slab geometry.

## wann_prune ##
Compresses a Wannier Hamiltonian by cutting small hopping amplitudes. 
Output can be written in original Wannier90 or in HDF5 format.

### How to run ###
Run the `wann_prune` program by
```
./exe/wann_prune.x input_file output_file
```
If no output file is provided as the second argument, the program will run, but
no output will be produced.

### Input variables ###
Input variables are read from `input_file` in Fortran name list format. The following
name list tags and variables are read:
#### HAMILTONIAN ####
* `file_ham` : File name for reading the Hamiltonian. Can be hdf5 format (`*.h5`) or
            Wannier90 format (`*.dat` or `*.tb`)
* `file_xyz` : File name for reading the Wannier centers. Only relevant if the 
            Hamiltonian is given in Wannier90 format. If not provided,
            the Wannier centers are not read and the output Hamiltonian will not
            contain the Wannier centers.
* `energy_thresh`: Threshold for cutting hopping amplitudes. Unit: atomic units.

### Output ###
The pruned Hamiltonian will be written to `output_file` (if given). The file extension
is used to determine the file format: `h5` triggers hdf5 output (if compiled with hdf5 support),
otherwise the Wannier90 plain text format is used.

## wann_soc ##

Extends a Wannier Hamiltonian in spin space and adds atomic spin-orbit coupling (SOC).

### Description ###

Atomic SOC is incorporated by adding an on-site term to the Wannier Hamiltonian 
$H_{m\mathbf{R},m^\prime\mathbf{R}^\prime}$:

$$\tilde H_{m\mathbf{R},m^\prime\mathbf{R}^\prime} = H_{m\mathbf{R},m^\prime\mathbf{R}^\prime} \delta_{\sigma, \sigma^\prime} + \delta_{\mathbf{R},\mathbf{R}^\prime} \sum_{i=1}^{n_g} \lambda_i \langle m \sigma | \mathbf{L}^{(i)}\cdot \mathbf{S} | m^\prime \sigma^\prime \rangle .$$

Here, we assume that the orbitals $m$ of the original Hamiltonian are grouped into $n_g$ groups that are represented
by the same orbital angular momentum operator $\mathbf{L}^{(i)}$. Typically this corresponds to a including
all 3 p, 5 d, ... orbitals per atom in the Wannier basis.

The program reads the original Wannier Hamiltonian, a file containg the orbital angular momentum operators
$\mathbf{L}^{(i)}$, and a plain text file with the $n_g$ values of $\lambda_i$. The helper script
`SOCInput.py` (for hdf5 format) or `SOCInput_txt.py` (plain text format) in the `python_utils` directory
can be used to create the corresponding input files.

### How to run ###
Run the `wann_soc` program by
```
./exe/wann_soc.x input_file output_file
```
If no output file is provided as the second argument, the program will run, but
no output will be produced.

### Input variables ###
Input variables are read from `input_file` in Fortran name list format. The following
name list tags and variables are read:
#### HAMILTONIAN ####
* `file_ham` : File name for reading the Hamiltonian without SOC. Can be hdf5 format (`*.h5`) or
            Wannier90 format (`*.dat` or `*.tb`)
* `file_xyz` : File name for reading the Wannier centers. Only relevant if the 
            Hamiltonian is given in Wannier90 format. If not provided,
            the Wannier centers are not read and the output Hamiltonian will not
            contain the Wannier centers.
* `file_lam` : File name for reading the SOC parameters $\lambda_i$ from plain text format.
* `file_soc` : File name for reading the orbital angular momentum operators $\mathbf{L}^{(i)}$. 
            hdf5 or plain text format.

### Output ###
The Hamiltonian including SOC will be written to `output_file` (if given). The file extension
is used to determine the file format: `h5` triggers hdf5 output (if compiled with hdf5 support),
otherwise the Wannier90 plain text format is used.

## arpes ##

Computes angle-resolved photoemission spectrum from Wannier functions.

### Description ###

## arpes_mpi ##

Computes angle-resolved photoemission spectrum from Wannier functions.
This is the MPI parallelized version of [arpes](#arpes); the input and output are identical.

## K-points input ##

Some of the programs require k-point input, which is controlled by the `KPOINTS` namelist. There are three formats of specifying k-points:
* A row-by-row list of points. Triggered by `kpoints_type="list"`.
* A path specified by the special points and the number of points in between. Triggerd by `kpoints_type="path"`.
* A grid covering the full Brillouin zone. Triggerd by `kpoints_type="grid"`.

If `kpoints_type="list"` the code expects a list of k-points with kx (1st column),
ky (2nd column), and kz (3d column), to be read from the input variable `file_kpts`. Input in reduced coordinates is expected.
If `kpoints_type="path"` a path in k-space will be constructed from the input. 
In this case, `file_kpts` file has the following format:
```
 npoints ndim
 nseg1 nseg2 ...
 point1 
 point2
 ..
```
Here, `npoints` is the number of points to pass through, while `nseg1` is the number 
of segments between `point1` and `point2` and so on. Below the special points are listed.


For `kpoints_type="grid"`, the number of points along the reciprocal lattice directions 
`nk1`, `nk2`, `nk3` is read from the `KPOINTS` name list.
