The electric dipole is composed of two point [[Electric Charge|charges]] $+q$ and $-q$ separated by a distance $d$. It is represented as a vector whose tail is at the negative charge and head is at the positive charge. Dipoles are observed in polar molecules. The dipole moment vector has magntiude $p=q\times d$.

## Field of Dipole
We will assume the dipole is centered at $(0,0)$ with the positive charge at $(a,0)$. Take some point $(x,0)$ such that $x\gg a$. We wish to deduce the field at this point. Then using [[Coulomb's Law]], we get 

$$E=\frac{q}{4\pi\epsilon_0}\left[ \frac{1}{(x-a)^2} - \frac{1}{(x+a)^2} \right] = \frac{2p}{4\pi\epsilon_0 x^3}$$

> [!important]
To calculate the [[Electric Field]] at an arbitrary point, we use the [[Potential Gradient]], this is a much easier way computationally for the case of the dipole.

## Dipole in Uniform Electric Field

The force on the dipole in a constant [[Electric Field]] is trivially zero. Suppose the vector is oriented at angle $\theta$ to the field, then we wish to find the [[Torque]]. The torque is given by $2\cdot a \cdot qE\sin\theta = pE\sin\theta$. We can express the same in vector notation using the cross product. $$\vec{\tau} = \mathbf{p}\times \mathbf{E}$$
Next, we wish to find the [[Energy]] of the dipole, $$U=-\int \tau\cdot d\theta = - \int (-pE\sin\theta)d\theta$$ where the negative sign is to indicate that torque in the opposite direction from $\theta$ increasing.