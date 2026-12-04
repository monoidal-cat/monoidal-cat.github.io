The electric flux is defined as the surface integral $\oiint_{\partial V} \mathbf E \cdot d\mathbf A$. This definition is motivated by fluids.

> [!intuition]+
> Consider a sphere $S$ and a charge $q$ enclosed in it at the center. The flux is easy to calculate $$\oiint \mathbf E\cdot d\mathbf A = \frac{q}{4\pi\epsilon_0r^2}\cdot 4\pi r^2 = \frac{q}{\epsilon_0}$$
> Now consider a surface $S'$ surrounding the sphere. All [[Electric Field Lines]] passing through $S$ also pass through $S'$ and hence the electric flux does not change.
## Formalisation

A *gaussian surface* $\partial V$ is defined to be an imaginary closed surface  not passing through any singularities like point charges. The areal vector point outside is taken as the positive direction for closed surfaces.

> [!theorem] 
> For any surface, the electric flux through it is the algebraic sum of charges divided by $\epsilon_0$. In other words, $$\oiint_{\partial V}\mathbf{E}\cdot d\mathbf{A}=\frac{1}{\epsilon_0} \underbrace{\sum q_i}_{q_i\in V}$$

> [!proof]+
> We can formally prove [[Gauss' Law]] law by taking solid angles. If we consider a sphere of radius $r$ with an area element $\Delta A$, then the solid angle is defined as $$\Delta \Omega = \frac{\Delta A}{r^2}$$ The total solid angle is $4\pi$ steradians. 
>
> Using [[Coulomb's Law]] and [[Electric Field]], if we consider a point charge $q$ closed by an arbitrary surface, the total flux through it $$\Phi_e = E\cdot \Delta A = kq \frac{\Delta A\cos \theta}{r^2}$$ the quantity $\Delta A\cos\theta$ is the component of the area in the face of the sphere, then $$\Phi_e = kq \oiint \frac{dA\cos\theta}{r^2}=kq\oiint d\Omega = \frac{q}{\epsilon_0}$$

> [!example]+ Electric Field due to Infinite Wire
> Suppose we wish to find the field due to an infinite wire of charge density $\lambda$. By symmetry arguments, the field is radial. Selecting the gaussian surface to be a cylinder whose axis lies along the wire of radius $r$ and height $h$, then applying [[Gauss' Law]], we have $$\oiint \mathbf E \cdot d\mathbf A = E(r) 2\pi r h = \frac1{\epsilon_0}\lambda h$$
Finally, this implies $$E(r) = \frac{1}{2\pi\epsilon_0}\frac{\lambda}{r}$$
