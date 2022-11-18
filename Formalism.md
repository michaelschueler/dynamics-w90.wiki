
## Wannier functions ##

Wannier functions provide a representation of the Bloch wave-function $|\psi_{\mathbf{k}\alpha}\rangle$ of solids in terms of the Wannier representation

$$ |\psi_{\mathbf{k}\alpha}\rangle = \frac{1}{\sqrt{N}}\sum_{\mathbf{R},j} e^{i \mathbf{k}\cdot\mathbf{R}}C_{j\alpha}(\mathbf{k}) | j\mathbf{R}\rangle . $$  

Here, $|j\mathbf{R}\rangle$ denote the Wannier orbitals with orbital (and sublattice-site) index $j$ localized at lattice site $\mathbf{R}$. We employ the supercell normalization, where the unit cell is repeated $N$ times. The coefficients $C_{j\alpha}(\mathbf{k})$ are the eigenvectors of the Wannier Hamiltonian

$$ H_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | \\mathbf{H} | j^\prime \mathbf{R}\rangle . $$

We use the phase convention consistent with Wannier90.

The Wannier orbitals have the real-space representation $\phi_j(\mathbf{r} - \mathbf{R} - \mathbf{r}_j) = \langle \mathbf{r}| j \mathbf{R} \rangle$, where $\mathbf{r}_j$ is the position of orbital $j$ within the unit cell. Typically one would use maximally-localized Wannier functions (MLWFs) for a compact Hamiltonian. This procedure optimizes the Wannier orbitals $\phi_j(\mathbf{r})$ as well as the Wannier centers $\mathbf{r}_j$ to minimize the real-space spread 
[(Pizzi 2020)](https://doi.org/10.1088\%2F1361-648x\%2Fab51ff). For computing matrix elements beyond the capability of Wannier90 -- such as photoemission matrix elements -- the explicit real-space dependence of $\phi_j(\mathbf{r})$ is required. In this case skipping the localization and using projective Wannier functions (PWFs) is a more convenient approach. PWFs have the advantage t\mathbf their orbital character is exactly given by the initial projections defined in the Wannier90 input. 

## Berry connection and light-matter coupling ##

External electricmagnetic fields, described by the electric field $\mathbf{E}(t)$ and the vector potential $\mathbf{A}(t)$ (we use the dipole approximation here), couple to the dipole transition matrix elements. In the Wannier basis we define the cell-centered dipole elements are given by

$$ D^\mu_{jj^\prime}(\mathbf{k}) = \sum_{\mathbf{R}} e^{i \mathbf{k}\cdot\mathbf{R}} \langle j 0 | r_\mu | j^\prime \mathbf{R}\rangle , $$

where $\mu=x,y,z$ labels the cartesian directions. The matrix elements $\langle j 0 | r_\mu | j^\prime \mathbf{R}\rangle$ are directly available from Wannier90.

Apart from the orbital transitions governed by the dipole matrix elements, the motion of Wannier centeres as a function of $\mathbf{k}$ gives rise to another transition matrix element. Both effects are captured on equal footing by introducting the Berry connection

$$ A^\mu_{\alpha\alpha^\prime}(\mathbf{k}) = i \langle u_{{\bf k}\alpha} | \partial_\mu u_{{\bf k}\alpha^\prime} \rangle ,  $$

where $|u_{\mathbf{k}\alpha}\rangle$ denotes the cell-periodic part of the Bloch wave-function and where we abbreviated $\partial_\mu = \partial / \partial \mu$. As shown by [Resta](https://link.aps.org/doi/10.1103/PhysRevLett.80.1800), the off-diagonal elements of the Berry connection can directly be interpreted as dipole matrix elements with respect to the Bloch states: $\langle \psi_{\mathbf{k}\alpha} | r_\mu | \psi_{\mathbf{k}\alpha^\prime} \rangle =  A^\mu_{\alpha \alpha^\prime}(\mathbf{k})$.

In Wannier representation the Berry connection is computed as 

$$ A_{\alpha \alpha^\prime}^{\mu}(\mathbf{k}) = \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k}) \left[ D^\mu_{j j^\prime}(\mathbf{k}) + i \partial_\mu \right] C_{j^\prime \alpha^\prime}(\mathbf{k}). $$
    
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

The Berry connection $A^{\mu}_{\alpha \alpha^\prime}(\mathbf{k})$ is fundamental to the Berry-phase quantities, in particular the modern theory of polarization and magnetiztion. In dynamics-w90 we derive other Berry-phase quantities directly from the Berry connection.

### Berry curvature ###

The Berry curvature for band $\alpha$ and direction $\mu$ is defined as 

$$\Omega^\mu_\alpha(\mathbf{k}) = i \epsilon_{\mu\nu\gamma} \langle \partial_\nu u_{\mathbf{k}\alpha} | \partial_{\gamma} u_{\mathbf{k}\alpha} \rangle \ , $$

where $\epsilon_{\mu\nu\gamma}$ denotes the Levi-Civita tensor (Einstein sum convention over cartesian indices implied here). Inserting a complete set of bands we can recast the Berry curvature in terms the Berry connections:

$$\Omega^\mu_\alpha(\mathbf{k}) = i \epsilon_{\mu\nu\gamma} \sum_{\alpha^\prime\ne\alpha} A_{\alpha\alpha^\prime}^{\nu}(\mathbf{k}) A_{\alpha^\prime \alpha}^{\gamma}(\mathbf{k}), $$

which is the expression implemented in dynamics-w90. 

From formal point of view all bands $\alpha^\prime$ are included in the above sum. However, to relate the Berry curvature to the anomalous Hall effect via the Kubo formula, the sum over the intermediate states $\alpha$ needs to be modified. For occupied bands $\alpha$, $\alpha^\prime$ should run over unoccupied states only. Both the calculation of the formal and the Kubo Berry curvature are available in dynamics-w90.

### Quantum metric ###

The quantum metric, also known as Fubini-study metric, corresponds to the hermitian part of the quantum geometric tensor. For the cell-periodic Bloch state with band index $\alpha$, the quantum metric is defined as

$$ g_{\alpha}^{\mu\nu}(\mathbf{k}) = \frac{1}{2}\langle \partial_\mu u_{\mathbf{k}\alpha} | \partial_\nu u_{\mathbf{k}\alpha} \rangle
    + \frac{1}{2}\langle \partial_\nu u_{\mathbf{k}\alpha} | \partial_\mu u_{\mathbf{k}\alpha} \rangle -  \langle\partial_\mu u_{\mathbf{k}\alpha} |  u_{\mathbf{k}\alpha} \rangle\langle u_{\mathbf{k}\alpha} | \partial_\nu u_{\mathbf{k}\alpha} \rangle . $$

Inserting a complete set of Bloch states and using the definition of the Berry connection we find the compact expression

$$g_{\alpha}^{\mu\nu}(\mathbf{k}) = - \mathrm{Re}\sum_{\alpha^\prime \ne \alpha} A^\mu_{\alpha\alpha^\prime}(\mathbf{k}) 
    A^\nu_{\alpha^\prime\alpha}(\mathbf{k}) . $$

The quantum metric can be connected current noise [(Neupert 2013)](https://link.aps.org/doi/10.1103/PhysRevB.87.245103) or to the linear dichroism in photoabsorption
[(Von Gersdorff 2021)](https://link.aps.org/doi/10.1103/PhysRevB.104.195133) via a Kubo formula. To obtain the definition of the quantum metric compatible with the Kubo formula, the sum over intermediate bands $\alpha^\prime$ needs to be restricted to unoccupied states (assuming the band $\alpha$ is occupied).

### Orbital angular momentum  ###

The modern theory of orbiral magnetization provides a Berry-phase interpretation of orbital angular momentum (OAM) of Bloch states and the associated magnetic moment [(Resta 2010)](https://doi.org/10.1088/0953-8984/22/12/123201). Starting from a wave-packet picture, [Chang and Niu](https://link.aps.org/doi/10.1103/PhysRevB.53.7010) showed t\mathbf the OAM of the Bloch state $|u_{\mathbf{k}\alpha}\rangle$ can be obtained from

$$L_{\alpha}^\mu(\mathbf{k}) = i \epsilon_{\mu \nu \gamma} \langle \partial_\nu u_{\mathbf{k}\alpha}| H(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k}) | \partial_{\gamma} u_{\mathbf{k}\alpha}\rangle . $$

Inserting a complete set of Bloch states, the OAM can be recasted in terms of the Berry connections as

$$ L_{\alpha}^\mu(\mathbf{k})= -i \epsilon_{\mu \nu \nu^\prime} \sum_{\alpha^\prime\ne \alpha} 
    \left(\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k}) \right) A_{\alpha\alpha^\prime}^{\nu}(\mathbf{k}) A_{\alpha^\prime \alpha}^{\gamma}(\mathbf{k}). $$

The OAM and the Berry curvature are thus very similar share the identical transformation properties under symmetry operations. In case there are only two (relevant) bands, the sum over $\alpha^\prime$ reduces to a single term, in which case one obtains the direct proportionality $L^\mu_\alpha(\mathbf{k}) = (\varepsilon_{\alpha}(\mathbf{k})  - \varepsilon_{\alpha^\prime}(\mathbf{k}) ) \Omega^\mu_\alpha(\mathbf{k})$.

### Spin extensions ###

In systems with spin-orbit coupling (SOC) external fields can induce a spin response, such as the spin-Hall effect. In dynamics-w90 we treat the full non-collinear spin texture by constructing the Wannier Hamiltonian in spin space. The eigenvector of band $\alpha$ are then to be understood to carry an explicit spin index: $C_{j\alpha}(\mathbf{k})\rightarrow C_{j\sigma\alpha}(\mathbf{k})$. To compute spin-resolved quantities, we define the spin Berry connection

$$A_{\alpha\alpha^\prime}^{\mu\gamma}(\mathbf{k}) = i \langle u_{\mathbf{k}\alpha}| s^{\gamma} | \partial_\mu u_{\mathbf{k}\alpha} \rangle ,$$

where $s^\gamma$ denote the Pauli matrices with $\gamma=x,y,z$. The expression for the spin Berry connection is evaluated from the straightforward generalization

$$ A_{\alpha \alpha^\prime}^{\mu\gamma}(\mathbf{k}) = \sum_{j j^\prime} \sum_{\sigma \sigma^\prime} C_{j\alpha\sigma}^{*}(\mathbf{k}) [s^\gamma]_{\sigma \sigma^\prime} \left[ D_{j j^\prime}^{\mu}(\mathbf{k}) + i \partial_\mu \right] C_{j^\prime \alpha^\prime \sigma}(\mathbf{k}). $$

## Slab construction ##

## Time-dependent dynamics ##

## Photoemission ##