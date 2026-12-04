![[Pasted image 20261124181350.png]]

Suppose we wish to solve the above circuit. The differential equation of concern is $$IR + \frac{1}{C}\int Idt + L \frac{dI}{dt}= V_{0}\sin \omega t $$
we can add a complex part to the current $\mathrm{Re} (\tilde{I})= I$ and transfer the equation to $$\tilde{I}R + \frac{1}{C}\int\tilde{I}dt + L \frac{d\tilde{I}}{dt}=V_{0}\exp i\omega t$$
then we can guess the solution to look like $\tilde{I}=I_{0}\exp i\omega t$ and then we have $$I_{0}\left( R+\frac{1}{i\omega C}+ Li\omega  \right)=V_{0}$$Then $I= \mathrm{Re} \tilde{I}$ which can be found easily. We denote the quantity in the bracket by impedance. $$I_{0}Z = V_{0}$$then expressing it in polar form $$I_{0}|Z|e^{i\phi}=V_{0}$$
> [!caution]
> This is not the general solution. The solution for an LCR circuit without any driving voltage is to be added to this. In the presence of a resistor, this [[Electric Current]] will eventually die down due to power loss. Consequently, it is called the *transient* solution. When there is only [[Inductors]] and [[Capacitors]], the circuit can operate steadily, this is therefore called a watless circuit.

> [!important] Generality
> This is one of the times in mathematics where generalising the problem to a broader problem made it easier. The complex differential equation is a more generalised version containing the real equation.

