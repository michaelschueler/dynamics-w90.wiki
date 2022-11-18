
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

$$ {\mathbf{H}}_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | \hat{H} | j^\prime \mathbf{R}\rangle . $$

$$ \mathbf{D}_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | \mathbf{r} | j^\prime \mathbf{R}\rangle . $$

The matrix elements $\langle j 0 | \mathbf{r} | j^\prime \mathbf{R}\rangle $ are directly available from \textsc{Wannier90}.

Apart from the orbital transitions governed by the dipole matrix elements, the motion of Wannier centeres as a function of $\mathbf{k}$ gives rise to another transition matrix element. Both effects are captured on equal footing by introducting the Berry connection

$$ \mathbf{A}_{\alpha\alpha^\prime}(\mathbf{k}) = i \langle u_{\mathbf{k}\alpha^\prime} | \nabla_{\mathbf{k}} u_{\mathbf{k}\alpha^\prime} \rangle ,  $$

where $|u_{\mathbf{k}\alpha}\rangle$ denotes the cell-periodic part of the Bloch wave-function. As shown by [Resta](https://link.aps.org/doi/10.1103/PhysRevLett.80.1800), the off-diagonal elements of the Berry connection can directly be interpreted as dipole matrix elements with respect to the Bloch states: $\langle \psi_{\mathbf{k}\alpha} | \mathbf{r} | \psi_{\mathbf{k}\alpha^\prime} \rangle =  \mathbf{A}_{\alpha \alpha^\prime}(\mathbf{k})$.

In Wannier representation the Berry connection is computed as 

$$ A_{\alpha \alpha^\prime}^{\mu}(\mathbf{k}) = \left[\mathbf{C}^\dagger(\mathbf{k})\mathbf{D}^\mu(\mathbf{k})\mathbf{C}(\mathbf{k}) \right]_{\alpha\alpha^\prime}
    + i\left[\mathbf{C}^\dagger(\mathbf{k}) \partial_{\mu} \mathbf{C}(\mathbf{k})  \right]_{\alpha\alpha^\prime} , $$
    
where $\mu$ denote the cartesian directions ( $\partial_\mu = \partial/\partial \mu$) and where we used compact matrix notation $[\mathbf{C}(\mathbf{k})]_{j\alpha} = C_{j\alpha}(\mathbf{k})$. Following [Yates et al.](yates_spectral_2007), the second term is calculated from perturbation theory. For non-degenerate bands one finds 

$$ [\mathbf{C}^\dagger(\mathbf{k}) \nabla_{\mathbf{k}} \mathbf{C}(\mathbf{k})]_{\alpha\alpha^\prime} = 
    \frac{[\mathbf{C}^\dagger(\mathbf{k}) \nabla_{\mathbf{k}} \mathbf{H}(\mathbf{k}) \mathbf{C}(\mathbf{k})]_{\alpha\alpha^\prime}}{\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k})} .  $$

Here, $\mathbf{H}(\mathbf{k})$ is the Wannier Hamiltonian. The expression for the degenerate case is analogous.

The Berry connection directly define the light-matter coupling in the minimal coupling scheme. In a (finite) band basis spanned by the Wannier functions, the time-dependent Hamiltonian becomes

$$ H_{\alpha\alpha^\prime}(\mathbf{k},t) = \varepsilon_{\alpha}(\mathbf{k}) \delta_{\alpha\alpha^\prime} - \frac{q}{m} \mathbf{A}(t)\cdot\mathbf{v}_{\alpha\alpha^\prime}(\mathbf{k}) + \frac{q^2\mathbf{A}(t)^2}{2m}\delta_{\alpha\alpha^\prime} \ . $$

Here, the vector potential couples to the velocity matrix elements $\mathbf{v}_{\alpha\alpha^\prime}(\mathbf{k}) = \langle \psi_{\mathbf{k}\alpha} | \hat{\mathbf{p}} | \psi_{\mathbf{k}\alpha^\prime}\rangle$. The velocity matrix elements can be expressed in terms of the Berry connections via

$$ \mathbf{v}_{\alpha\alpha^\prime}(\mathbf{k}) = \nabla_{\mathbf{k}} \varepsilon_{\alpha}(\mathbf{k}) \delta_{\alpha\alpha^\prime}  
    -i(\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k})) \mathbf{A}_{\alpha\alpha^\prime}(\mathbf{k}) . $$


## Berry-phase quantities ## 

## Slab construction ##

## Time-dependent dynamics ##

## Photoemission ##