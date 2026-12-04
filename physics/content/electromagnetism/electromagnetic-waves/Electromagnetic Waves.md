See [[Strategy of Proof]] first. We assume for simplicity $$\mathbf{E}=\hat{k}E(y,t) \quad \mathbf{B}=\hat{i}B(y,t)$$that the fields vary in a single direction and are perpendicular to each other. This already obeys the flux equations since the dot product is non-zero in a single direction and the opposite faces cancel.

For the circulation, we only demonstrate the case that is not satisfied without imposing extra conditions. We take the yz plane. $$\oint E \cdot dl=\Delta [E(y+\Delta y)-E(y)]=\Delta z\Delta y  \frac{dE}{dy}$$Equating it to -1 times the mangetic flux change, we have $$\frac{\partial E}{\partial y}=- \frac{\partial B}{\partial t}$$Similarly, in the same manner, we have $$\frac{\partial B}{\partial y}=-\mu_{0}\epsilon_{0} \frac{ \partial E }{ \partial t } $$
Take the partial derivative with respect to y in the first equation to get $$\frac{ \partial^2 E }{ \partial y^2 } = - \frac{ \partial^2 B }{ \partial y \cdot \partial t } =  - \frac{ \partial^2 B }{ \partial t \cdot \partial y} = \mu_{0}\epsilon_{0}  \frac{ \partial^2 E }{ \partial t^2 }  $$This is the wave equation and it shows that the velocity of the wave is given by $$c=\frac{1}{\sqrt{ \mu_{0}\epsilon_{0} }}$$
## Sinusoidal Waves

The sinusoidal function satisfies the wave equation so we write down the solution in the following form.
$$\mathbf{E}=\hat{k}E_{0}\sin(ky-\omega t)$$ $$\mathbf{B}=\hat{i}B_{0}\sin(ky-\omega t)$$
Then from the equations derived, we have the relation $k=\pm \omega / c$ and $$E_{0}=cB_{0}$$

