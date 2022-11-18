
## Wannier functions ##

Wannier functions provide a representation of the Bloch wave-function $|\psi_{\mathbf{k}\alpha}\rangle$ of solids in terms of the Wannier representation

$$ |\psi_{\mathbf{k}\alpha}\rangle = \frac{1}{\sqrt{N}}\sum_{\mathbf{R},j} e^{i \mathbf{k}\cdot\mathbf{R}}C_{j\alpha}(\mathbf{k}) | j\mathbf{R}\rangle . $$  

Here, $|j\mathbf{R}\rangle$ denote the Wannier orbitals with orbital (and sublattice-site) index $j$ localized at lattice site $\mathbf{R}$. We employ the supercell normalization, where the unit cell is repeated $N$ times. The coefficients $C_{j\alpha}(\mathbf{k})$ are the eigenvectors of the Wannier Hamiltonian

$$ H_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | \hat{H} | j^\prime \mathbf{R}\rangle . $$

We use the phase convention consistent with Wannier90.

The Wannier orbitals have the real-space representation $\phi_j(\mathbf{r} - \mathbf{R} - \mathbf{r}_j) = \langle \mathbf{r}| j \mathbf{R} \rangle$, where $\mathbf{r}_j$ is the position of orbital $j$ within the unit cell. Typically one would use maximally-localized Wannier functions (MLWFs) for a compact Hamiltonian. This procedure optimizes the Wannier orbitals $\phi_j(\mathbf{r})$ as well as the Wannier centers $\mathbf{r}_j$ to minimize the real-space spread 
[(Pizzi 2020)](https://doi.org/10.1088\%2F1361-648x\%2Fab51ff). For computing matrix elements beyond the capability of Wannier90 -- such as photoemission matrix elements -- the explicit real-space dependence of $\phi_j(\mathbf{r})$ is required. In this case skipping the localization and using projective Wannier functions (PWFs) is a more convenient approach. PWFs have the advantage that their orbital character is exactly given by the initial projections defined in the Wannier90 input. 

## Berry connection and light-matter coupling ##

External electricmagnetic fields, described by the electric field $\mathbf{E}(t)$ and the vector potential $\mathbf{A}(t)$ (we use the dipole approximation here), couple to the dipole transition matrix elements. In the Wannier basis we define the cell-centered dipole elements are given by

$$ D^\mu_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | r_\mu | j^\prime \mathbf{R}\rangle , $$

where $\mu=x,y,z$ labels the cartesian directions. The matrix elements $\langle j 0 | r_\mu | j^\prime \mathbf{R}\rangle$ are directly available from Wannier90.

Apart from the orbital transitions governed by the dipole matrix elements, the motion of Wannier centeres as a function of $\mathbf{k}$ gives rise to another transition matrix element. Both effects are captured on equal footing by introducting the Berry connection

$$ A^\mu_{\alpha\alpha^\prime}(\mathbf{k}) = i \langle u_{{\bf k}\alpha} | \partial_\mu u_{{\bf k}\alpha^\prime} \rangle ,  $$

where $|u_{\mathbf{k}\alpha}\rangle$ denotes the cell-periodic part of the Bloch wave-function and where we abbreviated $\partial_\mu = \partial / \partial \mu$. As shown by [Resta](https://link.aps.org/doi/10.1103/PhysRevLett.80.1800), the off-diagonal elements of the Berry connection can directly be interpreted as dipole matrix elements with respect to the Bloch states: $\langle \psi_{\mathbf{k}\alpha} | r_\mu | \psi_{\mathbf{k}\alpha^\prime} \rangle =  A^\mu_{\alpha \alpha^\prime}(\mathbf{k})$.

In Wannier representation the Berry connection is computed as 

$$ A_{\alpha \alpha^\prime}^{\mu}(\mathbf{k}) = \sum_{j j^\prime} C^{*}_{j\alpha}(\mathbf{k}) \left[ D^\mu_{j j^\prime}(\mathbf{k}) + i \partial_\mu \right] C_{j^\prime \alpha^\prime}(\mathbf{k}). $$
    
The second term describes the gauge-dependent derivative of the eigenvectors. Following [Yates et al.](yates_spectral_2007), the derivative is calculated from perturbation theory. For non-degenerate bands one finds 

$$ \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k})\partial_\mu  C_{j^\prime \alpha^\prime}(\mathbf{k}) = \frac{1}{\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k})} \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k}) [\partial_\mu H_{j j^\prime}(\mathbf{k})] C_{j^\prime \alpha^\prime}(\mathbf{k}) . $$

The expression for the degenerate case is analogous.

The Berry connection directly define the light-matter coupling in the minimal coupling scheme. In a (finite) band basis spanned by the Wannier functions, the time-dependent Hamiltonian becomes

$$ H_{\alpha\alpha^\prime}(\mathbf{k},t) = \varepsilon_{\alpha}(\mathbf{k}) \delta_{\alpha\alpha^\prime} - \frac{q}{m} \mathbf{A}(t)\cdot {\bf v}_{\alpha\alpha^\prime}(\mathbf{k}) + \frac{q^2\mathbf{A}(t)^2}{2m}\delta_{\alpha\alpha^\prime} \ . $$

Here, the vector potential couples to the velocity matrix elements $v^\mu_{\alpha\alpha^\prime}(\mathbf{k}) = \langle \psi_{\mathbf{k}\alpha} | p_\mu | \psi_{\mathbf{k}\alpha^\prime}\rangle$ with $p_\mu$ denoting the momentum operator.
The velocity matrix elements can be expressed in terms of the Berry connections via

$$ v^\mu_{\alpha\alpha^\prime}(\mathbf{k}) = \partial_\mu \varepsilon_{\alpha}(\mathbf{k}) \delta_{\alpha\alpha^\prime}  
    -i(\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k})) A^\mu_{\alpha\alpha^\prime}(\mathbf{k}). $$


## Berry-phase quantities ## 

The Berry connection $A^{\mu}_{\alpha \alpha^\prime}(\vec{k})$ is fundamental to the Berry-phase quantities, in particular the modern theory of polarization and magnetiztion. In dynamics-w90 we derive other Berry-phase quantities directly from the Berry connection.

### Berry curvature ###

The Berry curvature for band $\alpha$ and direction $\mu$ is defined as 

$$\Omega^\mu_\alpha(\vec{k}) = i \epsilon_{\mu\nu\nu^\prime} \langle \partial_\nu u_{\vec{k}\alpha} | \partial_{\nu^\prime} u_{\vec{k}\alpha} \rangle \ , $$

where $\epsilon_{\mu\nu\nu^\prime}$ denotes the Levi-Civita tensor (Einstein sum convention implied here). Inserting a complete set of bands we can recast the Berry curvature in terms the Berry connections:

$$\Omega^\mu_\alpha(\vec{k}) = i \epsilon_{\mu\nu\nu^\prime} \sum_{\alpha^\prime\ne\alpha} A^{\nu}_{\alpha\alpha^\prime}(\vec{k}) A^{\nu^\prime}_{\alpha^\prime \alpha}(\vec{k}), $$

which is the expression implemented in dynamics-w90. 



## Slab construction ##

## Time-dependent dynamics ##

## Photoemission ##