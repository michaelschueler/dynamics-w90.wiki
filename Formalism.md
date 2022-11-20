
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
    
The second term describes the gauge-dependent derivative of the eigenvectors. Following [Yates et al.](yates_spectral_2007), the derivative is calculated from perturbation theory. For non-degenerate bands $\alpha\ne\alpha^\prime$ one finds 

$$ \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k})\partial_\mu  C_{j^\prime \alpha^\prime}(\mathbf{k}) = \frac{1}{\varepsilon_{\alpha^\prime}(\mathbf{k}) - \varepsilon_{\alpha}(\mathbf{k})} \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k}) [\partial_\mu H_{j j^\prime}(\mathbf{k})] C_{j^\prime \alpha^\prime}(\mathbf{k}) . $$

The expression for the degenerate case is analogous.

The Berry connection directly define the light-matter coupling in the minimal coupling scheme. In a (finite) band basis spanned by the Wannier functions, the time-dependent Hamiltonian becomes

$$ H_{\alpha\alpha^\prime}(\mathbf{k},t) = \varepsilon_{\alpha}(\mathbf{k}) \delta_{\alpha\alpha^\prime} - \frac{q}{m} \mathbf{A}(t)\cdot {\bf v}\_{\alpha\alpha^\prime}(\mathbf{k}) + \frac{q^2\mathbf{A}(t)^2}{2m}\delta\_{\alpha\alpha^\prime} \ . $$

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

$$ A_{\alpha \alpha^\prime}^{\mu\gamma}(\mathbf{k}) = \sum_{j j^\prime} \sum_{\sigma \sigma^\prime} C_{j\alpha\sigma}^{*}(\mathbf{k}) s_{\sigma \sigma^\prime}^{\gamma} \left[ D_{j j^\prime}^{\mu}(\mathbf{k}) + i \partial_\mu \right] C_{j^\prime \alpha^\prime \sigma}(\mathbf{k}). $$

## Slab construction ##

Having obtained the Wannier Hamiltonian for a bulk system, it is possible to construct a slab to study surface states. To this end the three-dimensional lattice vectors $\mathbf{R}$ are seperated into in-plane and out-of-plane compontents. In dynamics-w90 we assume the slab is constructed along the $\mathbf{c} = \mathbf{a}\_1\times \mathbf{a}\_2$ direction, where $\mathbf{a}_{1,2}$ are the in-plane lattice vectors. Thus, the lattice vectors can be separated into

$$ \mathbf{R} = \mathbf{R}_\parallel + l \mathbf{c} = n_1 \mathbf{a}_1 + n_2 \mathbf{a}_2  + l \mathbf{c} . $$

This decompositions ensures that each crystal plane labeled by $l$ is equivalent. The corresponding reciprocal space becomes two-dimensional: $\mathbf{k}\rightarrow \mathbf{k}\_\parallel = x_1 \mathbf{b}\_1 + x_2 \mathbf{b}\_2$, with $\mathbf{b}\_{1,2}$ denoting the two-dimensional reciprocal lattice vectors corresponding to $\mathbf{a}\_{1,2}$.

The Wannier Hamiltonian is obtained from modifying the Fourier transformation. Due to translational invariance of the bulk Hamiltonian, the hopping matrix elements obey

$$ T_{jj^\prime}^\mathrm{bulk}(\mathbf{R})\equiv \langle j 0 | \hat{H} | j^\prime \mathbf{R}\rangle = \langle j 0 | \hat{H} | j^\prime \mathbf{R}\_\parallel + (l^\prime - l)\mathbf{c}\rangle = \langle j 0 + l \mathbf{c} | \hat{H} |j^\prime \mathbf{R}\_\parallel + l^\prime\mathbf{c}\rangle \equiv T_{j j^\prime, l l^\prime}^\mathrm{slab}(\mathbf{R}\_\parallel) .  $$

Keeping the layer indices $l, l^\prime$ explictly, the Fourier transform is then modified as

 $$ H_{j j^\prime, l l^\prime}^\mathrm{slab}(\mathbf{k}\_\parallel) = \sum_{\mathbf{R}\_\parallel} e^{i \mathbf{k}\_\parallel \cdot \mathbf{R}\_\parallel} T_{j j^\prime, l l^\prime}^\mathrm{slab}(\mathbf{R}_\parallel) .
 $$

The dipole matrix elements (using vector notation here) are treated in an analogous fashion. For the slab we construct

  $$  \mathbf{D}\_{j j^\prime, l l^\prime}^\mathrm{slab}(\mathbf{R}\_\parallel)  \equiv \langle j 0 + l \mathbf{c} | \mathbf{r} \mathbf{U} |j^\prime \mathbf{R}\_\parallel + l^\prime\mathbf{c}\rangle= \langle j 0 |\mathbf{U} \mathbf{r} |j^\prime \mathbf{R}\_\parallel + (l^\prime-l)\mathbf{c}\rangle + l \mathbf{U} \mathbf{c}\delta_{l l^\prime}\delta_{j j^\prime}\delta_{\mathbf{R}\_\parallel,0} \nonumber  \\ = \mathbf{U}\left[\mathbf{D}\_{j j^\prime}^\mathrm{bulk}(\mathbf{R}) + l \mathbf{c}\delta\_{l l^\prime}\delta\_{j j^\prime}\delta\_{\mathbf{R}\_\parallel,0} \right] \ , $$


where $\mathbf{U}$ denotes a rotation matrix that transforms the cartesian coordinates to the reference frame where new $z$ axis is equivalent to the out-of-plane direction $\mathbf{c}$. The explicit definition reads

$$    \mathbf{U} = \left(\frac{\mathbf{a}_1}{|\mathbf{a}_1|} \quad \frac{\mathbf{a}_2}{|\mathbf{a}_2|} \quad \frac{\mathbf{c}}{|\mathbf{c}|}\right)^T .  $$

Conceptionally the slab Hamiltonian is equivalent to a two-dimensional system with enlarged orbital space. By identifying $m = (j l)$ as a combined orbital index, the Fourier transform for the bulk Hamiltonian is completely equivalent if $\mathbf{k} = \mathbf{k}\_\parallel$. In other words, we can understand the slab hopping matrix elements as effective (bulk) hoppings,

$$ \tilde{T}^\mathrm{bulk}\_{m m^\prime}(\mathbf{R}) \equiv  T^\mathrm{slab}\_{j j^\prime, l l^\prime}(\mathbf{R}\_\parallel) ,  $$
 
assuming that there no out-of-plane hoppings such that $\mathbf{R}=\mathbf{R}\_\parallel$. Similarly, we can identify effect bulk dipole matrix elements as

$$ \tilde{\mathbf{D}}^\mathrm{bulk}\_{m m^\prime}(\mathbf{R}) \equiv  \mathbf{D}^\mathrm{slab}\_{j j^\prime, l l^\prime}(\mathbf{R}\_\parallel) . $$

The advantage of this identification is that $\tilde{T}^\mathrm{bulk}\_{m m^\prime}(\mathbf{R})$ can be treated as a regular Wannier Hamiltonian, enabling the same functionality for input and output. For instance, writing $\tilde{T}^\mathrm{bulk}\_{m m^\prime}(\mathbf{R})$ in \\mathbf{Wannier90} format allows to directly use [postw90.x](http://www.wannier.org/ford/program/postw90.html) to compute observables. Furthermore, the functions to compute Berry-phase quantities can be directly be employed.

## Time-dependent dynamics ##

Having defined the Hamiltonian in the presence of external electromagnetic fields, we can investigate the real-time dynamics of solids described by the Wannier basis. In dynamics-w90 we solve either the free time evolution or the equation of motion including phenomenological dissipation and decoherence. Starting from the single-particle density matrix in thermal equilibrium, $\rho_{\alpha\alpha^\prime}(\mathbf{k},t) = f_\alpha(\mathbf{k}) \delta_{\alpha \alpha^\prime}$ we solve

$$    \frac{d}{dt}\rho(\mathbf{k},t) = -i [H(\mathbf{k},t) \rho(\mathbf{k},t)] + D[\rho(\mathbf{k},t)] \ , $$

where the last term accounts for the dissipation. For fully coherent evolution, $D[\rho] = 0$, the density matrix is propagated as
   
   $$ \rho(\mathbf{k},t + \Delta t) = U(\mathbf{k},t+\Delta t, t) \rho(\mathbf{k},t) U^\dagger(\mathbf{k},t+\Delta t, t) , $$

where $U(\mathbf{k},t+\Delta t, t)$ is the time-evolution operator for time step $\Delta t$. We use the 4th order commutator-free method from [Alvermann 2011](alvermann_high-order_2011) and explict matrix exponentials to construct the time-evolution operator.

Dissipation effects are captured by the scattering term

$$    D[\rho(\mathbf{k},t)] = \frac{\rho(\mathbf{k},t) - \rho_\mathrm{eq}(\mathbf{k},t)}{T_1} 
    + \left(\frac{1}{T_1} - \frac{1}{T_2}\right) \rho_\mathrm{off}(\mathbf{k},t) . $$

The relaxation and decoherence is defined with respect to the instantaneous Hamiltonian $H(\mathbf{k},t)$, which defines the Houston basis.
In the current implementation the instantaneous equilibrium is determined by the temperature as the initial state. The matrix  
$\rho_\mathrm{off}(\mathbf{k},t)$ is a purely off-diagonal matrix in the Houston basis.
%
In the ultrafast regime the Houston basis has proven to be advantagous over other schemes to incorporate phenomenological dissipation~\cite{sato_microscopic_2019-1} since spurious effects such as an unphysical persistent current can be avoided. 

Besides the time-dependent band occupations $p_\alpha(\mathbf{k},t) = \rho_{\alpha\alpha^\prime}(\mathbf{k},t)$, the induced charge current $J_\mu(t)$ is an important obserable. 
%
The charge current  is derived from the functional derivative $\hat{J}^\mu\_{\mathbf{k}} = -\delta H(\mathbf{k}) / \delta A^\mu$. One obtains two contributions for the total current,

$$    J_\mu(t) = \frac{1}{N}\sum_{\mathbf{k}} \langle\hat{J}^\mu\_{\mathbf{k}} \rangle \equiv J^\mathrm{p}\_\mu(t) + J^\mathrm{dia}\_\mu(t) , $$

known as the paramagnetic ($J_{\mu}^\mathrm{p}(t)$) and diamagnetic ($J_{\mu}^\mathrm{dia}(t)$) current. The individual currents are defined as

$$    J^\mathrm{p}\_\mu(t) = \frac{q}{N}\sum_{\mathbf{k}}\sum_{\alpha\alpha^\prime} v^\mu_{\alpha\alpha^\prime}(\mathbf{k})\rho_{\alpha^\prime\alpha}(\mathbf{k},t) \quad , \quad J^\mathrm{dia}\_\mu(t) = -\frac{q^2}{N}\sum_{\mathbf{k}}\sum_{\alpha} \rho_{\alpha\alpha}(\mathbf{k},t) . $$

Due to the coupling to the velocity matrix elements, the minimal-coupling scheme in the band basis is known as velocity gauge (VG). The velocity gauge has the advantage that inter-band and intra-band contributions to both the photoexcitions and the current can be separated directly. Furthermore, the time-dependent density matrix allows to extract occupations and coherences with respect to the equilibrium bands. The major disavantage of the velocity gauge is its broken gauge invariance upon truncating the band (or Wannier function) space. In particular, the Thomas-Reiche-Kuhn (TRK) sum rule -- derived from requiring zero DC current for a band insulator at zero temperature -- is violated due to an imbalance of paramagnetic and diamagnetic current. As detailed in [(Schüler 2021)](https://link.aps.org/doi/10.1103/PhysRevB.103.155409), there is spurious behavior in the imaginary part of the optical conductivity and a corresponding Drude peak even for insulating systems. 

This spurious behavior can be cured by a gauge-invariant formulation in the Wannier basis. An efficient route to accomplish this goal is to generalize the Peierls substitution often used for empirical tight-binding models. Expressing the time-dependent Hamiltonian in terms of the gauge-invariant momentum $\mathbf{k} - q\mathbf{A}(t)$, one obtains in the Wannier basis:

$$    H_{jj^\prime}^{\mathrm{DG}}(\mathbf{k},t) = H_{jj^\prime}(\mathbf{k} - q\mathbf{A}(t)) - q\mathbf{E}(t)\cdot \mathbf{D}_{jj^\prime}(\mathbf{k} - q \mathbf{A}(t)) . $$

Due to the coupling of the electric field $\mathbf{E}(t)$ to the dipole matrix elements this Hamiltonian is known as the dipole gauge (DG). 

The time-dependent charge current is obtained in an analogous fashion. One finds two contributions $J_\mu(t) = J_{\mu}^\mathrm{grad}(t) + J_{\mu}^\mathrm{dip}(t)$, where

$$    J_{\mu}^\mathrm{grad}(t) = \frac{q}{N}\sum_{\mathbf{k}} \sum_{j j^\prime} \left(\partial_\mu H_{jj^\prime}^{\mathrm{DG}}(\mathbf{k},t)\right) \rho^\mathrm{DG}_{j^\prime j}(\mathbf{k},t) $$

is the current associated to the momentum derivative of the Hamiltonian, while

$$    J_{\mu}^\mathrm{dip}(t) = \frac{d}{dt} P_\mu(t) \quad , \quad P_\mu(t) =  \frac{q}{N}\sum_{\mathbf{k}} \sum_{j j^\prime} 
    D^\mu_{j j^\prime}(\mathbf{k}-q \mathbf{A}(t)) \rho^\mathrm{DG}_{j^\prime j}(\mathbf{k},t) $$

is the current generated by the temperoral variation of the dipole moment $P_\mu(t)$.

Note that introducing the gauge-invariant momentum $\mathbf{k}\rightarrow \mathbf{k}-q\mathbf{A}(t)$ corresponds to a gauge transformation of the underlying Wannier functions. For this reason, the density matrix obtained from the equation of motion in dipole gauge is different from the velocity gauge. In particular, the population 

$$ p_{\alpha}^\mathrm{DG}(\mathbf{k},t)= \sum_{j j^\prime} C_{j\alpha}^{*}(\mathbf{k}) \rho_{j j^\prime}^\mathrm{DG}(\mathbf{k},t) C_{j^\prime \alpha}(\mathbf{k}) $$

can not be interpreted as the occupation of the equilbrium state $|\psi_{\mathbf{k}\alpha}\rangle$ as long as the field is nonzero.


## Photoemission ##

The intensity of angle-resolved photoemission spectroscopy (ARPES) is described by Fermi's Golden rule

 $$   I(\mathbf{k},E) = \sum_{\alpha} f_{\alpha}(\mathbf{k}) |M_\alpha(\mathbf{k},E)|^2 \delta(\varepsilon_\alpha(\mathbf{k}) + \omega - E) . $$

Here, the energy of the photoelectron (final-state energy) is denoted by $E$, while $\omega$ stands for the photon energy. Consistent with the geometry of ARPES experiments, we assume a two-dimensional system or a slab here ( $\mathbf{k}$ denotes the momentum parallel to the surface).

Besides the band structure $\varepsilon_\alpha(\mathbf{k})$, the central ingredient to compute ARPES is the photoemission matrix element $M_\alpha(\mathbf{k},E)$, defined as

$$    M_\alpha(\mathbf{k},E) = \langle \chi_{\mathbf{k},E} | \mathbf{e}\cdot \hat{\mathbf{O}} | \psi_{\mathbf{k}\alpha}\rangle .   $$

The dipole operator $\hat{\mathbf{O}}$ can be treated either in velocity gauge $\hat{\mathbf{O}} = \hat{\mathbf{p}}$ or in dipole gauge $\hat{\mathbf{O}} = \hat{\mathbf{r}}$. The final state is denoted by $|\chi_{\mathbf{k},E}\rangle$. For convenience we also introduce the cell-periodic final state $|\tilde{\chi}_{\mathbf{k},E}\rangle$. The dipole gauge involves a sublety: the ill-definedness of the position operator $\hat{\mathbf{r}}$ in the Bloch basis. The modern theory of polarization [(Resta 1998)](resta_quantum-mechanical_1998) solves this problem and provides a rigorous definition of the matrix elements in the language of Berry connections. Adopting the results from [Resta](resta_quantum-mechanical_1998), the photoemission matrix element in dipole gauge can be expressed as

$$     M_{\alpha}^\mathrm{DG}(\mathbf{k},E) = i  \mathbf{e} \cdot \langle \tilde{\chi}\_{\mathbf{k},E} | \nabla_{\mathbf{k}} u_{\mathbf{k}\alpha}\rangle . $$

In dynamics-w90 we compute the matrix elements directly from the Wannier representation of the Bloch-wave functions. Exploiting the out-of-plane momentum conservation, one finds 

$$    M_\alpha^\mathrm{VG}(\mathbf{k},E) = \sum_{j} C_{j\alpha}(\mathbf{k}) \int d \mathbf{r}\, \chi^*_{\mathbf{k},E}(\mathbf{r} + \mathbf{r}_j) \mathbf{e}\cdot \hat{\mathbf{p}}
    \phi_j(\mathbf{r}) $$

in velocity gauge, and

$$    M_\alpha^\mathrm{DG}(\mathbf{k},E) = \sum_{j} C_{j\alpha}(\mathbf{k}) \int d \mathbf{r} \ [\chi_{\mathbf{k},E}(\mathbf{r} + \mathbf{r}\_j)]^* \mathbf{e}\cdot \mathbf{r}
    \phi_j(\mathbf{r}) + i \sum_{j} \mathbf{e} \cdot \nabla_{\mathbf{k}} C_{j\alpha}(\mathbf{k}) \int d \mathbf{r}\ [\chi_{\mathbf{k},E}(\mathbf{r} + \mathbf{r}_j)]^*
    \phi_j(\mathbf{r})  $$

for the dipole gauge. 

### Approximation schemes ###

So far we have not used any approximation (if the Wannier representation is accurate). As the first simplification we ignore the second term in the matrix elements in dipole gauge, corresponding to the atom-centered approximation (ACA). Note the existence of this term has been overlooked in most of the literature until the modern theory of polarization provided the complete picture of dipole moments in solids. Nevertheless, the ACA is a good approximation in many systems, in particular in the typical case where the ARPES signal at specific momenta can be associated to a single atomic site within the unit cell.  

The second major approximation concerns the final states. In dynamics-w90 we approximate them either by damped plane waves (PWs) or as Coulomb waves (CWs) scattered from each atom separately:
 
$$    \chi_{\mathbf{k},E}(\mathbf{r}) = 4\pi e^{\lambda z}\sum_{l m} i^l e^{i \sigma_l} \xi_{l}(p r) Y_{lm}(\Omega_{\mathbf{r}})Y_{l m}^{*}(\Omega_{\mathbf{p}}) . $$

We introduced the three-dimensional momentum vector $\mathbf{p}$ whose in-plane compontent is equivalent is to $\mathbf{k}$, whiles its out-of-plane component is defined by the kinetic energy $E$: $p_\perp = \sqrt{2E}$. The finite escape depth of the photoelectrons is described by an expontential decay for negative $z$ (the vacuum is assumed to be located at $z\rightarrow +\infty$). For plane waves, the radial part is given by the spherical Bessel function, $\xi_l(\rho) = j_l(\rho)$ with $\sigma_l=0$. Coulomb waves are defined by the regular Coulomb function $\xi_l(\rho) = F_l(\eta,\rho)$ and the Coulomb phase shifts $\sigma_l = \mathrm{arg}[\Gamma(l + 1 + i \eta)]$. The positive residual charge of the atom $Z$ defines the Sommerfeld parameter $\eta = -Z/p$.

We further use the following property

$$ \chi_{\mathbf{k},E}(\mathbf{r} + \mathbf{r}_j) = e^{i \mathbf{p}\cdot \mathbf{r}\_j} e^{\lambda z_j} \chi\_{\mathbf{k},E}(\mathbf{r}) , $$

which holdes for PWs, but is an approximation for CWs. Thus we obtain the ACA expansion of the photoemission matrix elements 

$$    M_\alpha^\mathrm{VG,DG}(\mathbf{k},E) = 4\pi \sum_{j} C_{j\alpha}(\mathbf{k}) e^{i \mathbf{p}\cdot \mathbf{r}\_j} e^{\lambda z_j}  \sum_{lm} i^{-l} e^{-i \sigma_l} Y_{l m}(\Omega_{\mathbf{p}}) F^\mathrm{VG,DG}_{lm}(p) ,  $$

where $F_{lm}^\mathrm{VG,DG}(p)$ is the atomic scattering amplitude:

$$     F_{lm}^\mathrm{VG,DG}(p) = \int d \mathbf{r}\ Y_{lm}^{*}(\Omega_{\mathbf{r}}) \xi_l(pr) e^{\lambda z} \mathbf{e}\cdot \hat{\mathbf{O}}^\mathrm{VG,DG} \phi_j(\mathbf{r}). $$

If the exponential decay term $e^{\lambda z}$ does not change much over the extend of the orbital $\phi_j(\mathbf{r})$, one can employ the commonly used approximation of neglecting it in the scattering amplitude $F_{lm}^\mathrm{VG,DG}(p)$. In this case, the finite escape depth of the photoelectrons is entering only the matrix elements $M_{\alpha}^\mathrm{VG,DG}(\mathbf{k},E)$, where the contribution of each orbital is suppressed by the factor $e^{\lambda z_j}$ with $z_j$ denoting the $z$ coordinate of the Wannier center $\mathbf{r}_j$.

In summary, the following options and approximations for the calculation of the photoemission matrix elements are available in dynamics-w90:

| gauge | final states | escape depth                   |
|-------|--------------|--------------------------------|
| VG    | PW           | explictily in scatt. amplitude |
| DG    | CW           | not in scatt. amplitude        |

Taking the Wannier Hamiltonian as fixed input, the photoemission matrix element are determined by the Wannier orbitals $\phi_j(\mathbf{r})$. In dynamics-w90 we assume PWFs and represent the orbitals as by hyrodgen-like wave-functions:

$$    \phi_j(\mathbf{r}) = R_{n_j \ell_j}(Z_j; r) X_{\ell_j m_j}(\Omega_{\mathbf{r}}) \ , $$

where $R_{n\ell}(Z;r)$ denotes the hydrogenic radial function with charge $Z$ and principal quantum number $n$. The angular dependency is typically given by real spherical harmonics $X_{\ell m}(\Omega_{\mathbf{r}})$ (we follow the conventions of Wannier90). The option of using the complex spherical harmonics $X_{\ell m}(\Omega_{\mathbf{r}}) \rightarrow Y_{\ell m}(\Omega_{\mathbf{r}})$ is also available, which is useful in case the Wannier Hamiltonian has been constructed in the complex orbital basis. 

In practice, the parameters $(n_j,Z_j)$ can be regarded as fitting parameters that determine the radial cross sections. 

### Numerical details ###

The explit form of the Wannier functions assumed here allows to compute the scattering amplitude efficiently using the Clebsch-Gordan algebra. In what follows we will present the expansions in complex spherical harmonics for brevity. The real basis is obtained by

$$    X_{\ell_j m_j}(\Omega_{\mathbf{r}}) = \sum_{q=-m_j,m_j} A_{m_j q}Y_{\ell q}(\Omega_{\mathbf{r}})  , $$

where $A_{m q}$ are the coefficients transforming real to complex spherical harmonics. Assuming an expression $C_m$ has been computed in the complex basis (with respect to the Wannier orbitals) can be transformed to the real basis by 

$$ R_m = \sum_{q=-m,m} A_{m q} C_q .  $$

If the escape depth is explictly included in the scattering amplitude, we proceed by expanding

$$    e^{\lambda z} R_{n_j\ell}(Z_j;r) Y_{\ell_j q}(\Omega_{\mathbf{r}})  = \sum_{k=0}^{k_\mathrm{max}} B^{(j)}_{k}(\lambda,r) Y_{kq}(\Omega_{\mathbf{r}}) , $$

which is exact in the limit $k_\mathrm{max} \rightarrow \infty$. In practice, this expansion is controlled by choosing $k_\mathrm{max}$ large enough, and by the contraint $\lambda < Z_j$ (which is typically fulfilled). The new radial functions $B^{(j)}_{k}(\lambda,r)$ are computed numerically by Lebedev quadrature.

In case the escape depth is not taken into account in the scattering amplitude, we can identify 

$$    B_{k}^{(j)}(\lambda,r)  = R_{n_j\ell}(Z_j;r) \delta_{k,\ell_j} . $$

As the next step we apply the light-matter coupling operator $\hat{\mathbf{O}}$. Due to the selection rules, the angular momentum can only change by $\pm 1$. In the velocity gauge we express the action of the momentum operator $\hat{p}\_\mu$ (cartesian direction $\mu=x,y,z$) as follows:

$$    \hat{p}\_\mu B_k(\lambda,r) Y_{kq}(\Omega_{\mathbf{r}}) = \sum_{n=k-1,k+1} \sum_{p=-n}^{n} P^\mu_{np,kq}(\lambda,r) Y_{np}(\Omega_{\mathbf{r}}) . $$

For brevity we drop the orbital superscript $(j)$ in what follows. Using the Clebsch-Gordan algebra, we can evaluate the coefficients:

$$    P^\mu_{np,kq}(\lambda,r) = -i \sqrt{\frac{4\pi}{3}}(-1)^p\left[\partial_r B_k(\lambda,r) + \left(\frac{k(k+1) - n(n+1)}{2} + 1\right)\frac{B_k(\lambda,r)}{r}\right]C_\mu(np,kq) . $$

The angular coefficients $C_\mu(np,kq)$ are the given in terms of the Gaunt coefficients:

$$    C_\mu(np,kq) = \sum_{s=-1}^{1} u^\mu_{s}\begin{bmatrix}
        n & 1 & k \\ 
        -p & s & q
    \end{bmatrix}  . $$

The vectors $\mathbf{u}\_s$ (with components $u^\mu_{s}$) are defined as follows: $\mathbf{u}\_{-1} = (1,i,0) / \sqrt{2}$, 
$\mathbf{u}\_{+1} = (-1,i,0) / \sqrt{2}$, $\mathbf{u}\_0 = (0,0,1)$.

The action of the dipole operator $\hat{r}\_\mu$ can be expressed in an analogous fashion. One finds

$$    \hat{r}\_\mu B_k(\lambda,r) Y_{kq}(\Omega_{\mathbf{r}}) = \sum_{n=k-1,k+1} \sum_{p=-n}^{n} D^\mu_{np,kq}(\lambda,r) Y_{np}(\Omega_{\mathbf{r}}) , $$

where 

$$    D^\mu_{np,kq}(\lambda,r) = \sqrt{\frac{4\pi}{3}} r B_k(\lambda,r) C_\mu(np,kq) . $$


In summary, the scattering amplitude of the form

 $$   F_{lm}(p) = \int d\mathbf{r}\ Y_{lm}^{*}(\Omega_{\mathbf{r}}) \xi_l(p r) e^{\lambda z} \mathbf{e}\cdot \hat{\mathbf{O}} R_{n\ell}(Z;r) Y_{\ell q}(\Omega_{\mathbf{r}}) $$

is computed as the sum

$$    F_{lm}(p) = \sum_{\mu} e_\mu \sum^{k_\mathrm{max}}_{k=0} \sum_{n=k-1,k+1} \sum_{p=-n}^{n} \delta_{ln}\delta_{mp} \int^\infty_0 dr \ r^2 O^\mu_{np,kq}(\lambda,r)\xi_l(pr) , $$

where $O$ stands for $P$ (VG) or $D$ (DG).  

In dynamics-w90 the integrals

$$    I^\mu_{np,kq}(p) = \int^\infty_0 dr \ r^2 O^\mu_{np,kq}(\lambda,r)\xi_n(pr)  $$

are precomputed over a grid of equidistant points $p_i$, $i=1,\dots, N_E$ corresponding the range of final state energies $E$. The scattering amplitude and thus the photoemission matrix element at a specific value of the momentum $p$ is then computed from cubic interpolation of the integrals $I^\mu_{np,kq}(p_i)$.