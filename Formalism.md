
## Wannier functions ##

Wannier functions provide a representation of the Bloch wave-function $|\psi_{\mathbf{k}\alpha}\rangle$ of solids in terms of the Wannier representation
$$ |\psi_{\mathbf{k}\alpha}\rangle = \frac{1}{\sqrt{N}}\sum_{\mathbf{R},j} e^{i \mathbf{k}\cdot\mathbf{R}}C_{j\alpha}(\mathbf{k}) |j\mathbf{R}\rangle . $$

$$D[\rho(\mathbf{k},t)] = \frac{\rho(\mathbf{k},t) - \rho_\mathrm{eq}(\mathbf{k})}{T_1} + \left(\frac{1}{T_1} - \frac{1}{T_2}\right) \rho_\mathrm{off}(\mathbf{k},t) , $$ 

Here, $|j\mathbf{R}\rangle$ denote the Wannier orbitals with orbital (and sublattice-site) index $j$ localized at lattice site $\mathbf{R}$. We employ the supercell normalization, where the unit cell is repeated $N$ times. The coefficients $C_{j\alpha}(\mathbf{k})$ are the eigenvectors of the Wannier Hamiltonian
$$ H_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | \hat{H} | j^\prime \mathbf{R}\rangle . $$
We use the phase convention consistent with Wannier90.

The Wannier orbitals have the real-space representation $\phi_j(\mathbf{r} - \mathbf{R} - \mathbf{r}_j) = \langle \mathbf{r}| j \mathbf{R} \rangle$, where $\mathbf{r}_j$ is the position of orbital $j$ within the unit cell. Typically one would use maximally-localized Wannier functions (MLWFs) for a compact Hamiltonian. This procedure optimizes the Wannier orbitals $\phi_j(\mathbf{r})$ as well as the Wannier centers $\mathbf{r}_j$ to minimize the real-space spread 
[(Pizzi 2020)](https://doi.org/10.1088\%2F1361-648x\%2Fab51ff). For computing matrix elements beyond the capability of Wannier90 -- such as photoemission matrix elements -- the explicit real-space dependence of $\phi_j(\mathbf{r})$ is required. In this case skipping the localization and using projective Wannier functions (PWFs) is a more convenient approach. PWFs have the advantage that their orbital character is exactly given by the initial projections defined in the Wannier90 input. 

## Berry connection and light-matter coupling ##

## Berry-phase quantities ## 

## Slab construction ##

## Time-dependent dynamics ##

## Photoemission ##