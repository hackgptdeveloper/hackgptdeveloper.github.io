https://arxiv.org/pdf/2310.10075?utm_source=consensus
https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.129.115001?utm_source=consensus

The paper’s explicit formulas, definitions, and numerical relations are:

1. **Shear/rotation-profile parameter**  
   \[
   q \equiv -\frac{r}{\Omega}\frac{\partial \Omega}{\partial r}.
   \]
   Conditions discussed: azimuthal/helical MRI analogues require \(q>3/2\); quasi-Keplerian flow has \(q<2\).

2. **Ideal Couette profile** for infinitely long cylinders with \(\partial\Omega/\partial z=0\):  
   \[
   \Omega(r)=a+br^{-2},
   \]
   with constants \(a,b\) determined by cylinder rotations. It is hydrodynamically linearly stable by Rayleigh’s criterion.

3. **Fig. 1 shear-profile quantity**:  
   \[
   q-2=-\frac{r}{\Omega}\frac{\partial\Omega}{\partial r}-2.
   \]

4. **Experimental rotation ratios**:  
   \[
   \Omega_1:\Omega_2:\Omega_3=1:0.19:0.58.
   \]

5. **Magnetic Reynolds number and Lehnert number**:  
   \[
   Rm=\frac{r_1^2\Omega_1}{\eta},\qquad
   B_0=\frac{B_i}{r_1\Omega_1\sqrt{\mu_0\rho_g}}.
   \]
   Ranges studied: \(0.5\lesssim Rm\lesssim4.5\), \(0.05\lesssim B_0\lesssim1.2\).

6. **Magnetic Prandtl number and hydrodynamic Reynolds number**:  
   \[
   Pm=\frac{\nu}{\eta}=1.2\times10^{-6},\qquad
   Re=\frac{r_1^2\Omega_1}{\nu}=10^3
   \]
   in simulation, versus \(Re\sim10^6\) in experiment.

7. **Measured normalized radial magnetic field** with reference subtraction:  
   \[
   \frac{\langle B_r\rangle}{B_i}
   -
   \frac{\langle B_{r,\mathrm{ref}}\rangle}{B_{i,\mathrm{ref}}}.
   \]
   Here \(\langle\cdots\rangle\) denotes time and azimuthal averages.

8. **Eq. (1), SMRI amplitude/order parameter**:  
   \[
   \psi=H(\xi)\xi,
   \]
   with
   \[
   \xi=
   \frac{\langle B_r\rangle}{B_i}
   -S\frac{\langle B_{r,\mathrm{ref}}\rangle}{B_{i,\mathrm{ref}}}
   -(\beta_0+\beta_1 Rm).
   \]
   \(H(x)\) is the Heaviside function; \(S=1\) for experimental data and \(S=0\) for simulation data. \(\beta_0+\beta_1Rm\) is a linear fit at \(Rm\lesssim2.5\) for fixed \(B_0\), with \(|\beta_0|\lesssim0.002\). The SMRI-prominence criterion used is  
   \[
   \psi\gtrsim0.005.
   \]

9. **Fig. 3 normalized meridional speed**:  
   \[
   \sqrt{\frac{u_r^2+u_z^2}{r_1\Omega_1}}.
   \]

10. **Eq. (2), radial flux of axial angular momentum per unit mass**:  
   \[
   \begin{aligned}
   F_r(r,z)&=F_H(r,z)+F_M(r,z)\\
   &=r\left(
   \delta u_r\delta u_\phi
   -\nu r\frac{\partial}{\partial r}\delta\Omega
   -\frac{B_rB_\phi}{\rho\mu_0}
   \right),
   \end{aligned}
   \]
   where
   \[
   F_H=r\left(
   \delta u_r\delta u_\phi
   -\nu r\frac{\partial}{\partial r}\delta\Omega
   \right),
   \qquad
   F_M=-\frac{rB_rB_\phi}{\rho\mu_0}.
   \]
   \(\delta u_r,\delta u_\phi,\delta\Omega\) are differences between the \(\phi\)-averaged MHD state and hydrodynamic state; \(B_r,B_\phi\) are \(\phi\)-averaged magnetic fields in the saturated MHD state.

11. **Fig. 5 bulk-averaged normalized angular-momentum flux**:  
   \[
   \frac{F_r}{r_1^3\Omega_1^2},
   \]
   averaged over \(1\le r/r_1\le3\) and \(-0.25\le z/H\le0.25\). The criterion for significant positive/outward flux is  
   \[
   \frac{F_r}{r_1^3\Omega_1^2}\gtrsim10^{-4}.
   \]

12. **Fig. 4 stability-analysis region**: global linear analysis uses \(\Omega(r)\) averaged over the bulk  
   \[
   -0.25\le z/H\le0.25,
   \]
   for a base flow with \(q<2\); blue crosses/dots indicate \(m=0\) stable/unstable.

13. **Appendix A geometry ratios**:  
   \[
   \frac{r_2}{r_1}=3,\qquad
   \frac{r_3}{r_1}=2,\qquad
   \frac{H}{r_1}=4,\qquad
   \frac{r_{\mathrm{rim}}}{r_1}=1.15.
   \]

14. **Appendix A normalization**: length, time, velocity, magnetic field, and conductivity are normalized respectively by  
   \[
   r_1,\quad \Omega_1^{-1},\quad \Omega_1 r_1,\quad
   \Omega_1 r_1\sqrt{\mu_0\rho_g},\quad \sigma_g.
   \]

15. **Appendix A conductivity ratios**:  
   \[
   \sigma_c=19.4\,\sigma_g \quad(\text{copper}),\qquad
   \sigma_s=0.468\,\sigma_g \quad(\text{stainless steel}).
   \]

16. **Appendix B velocity contribution to angular-momentum flux**:  
   \[
   \frac{F_H(Rm)}{r_1^3\Omega_1^2}
   \]
   is analyzed as a function of \(Rm\); a “knee” exists for \(0.2\lesssim B_0<0.35\). Also, \(F_H\) is found to be an order of magnitude larger than \(F_M\).
