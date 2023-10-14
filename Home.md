# ultradian_pulse_generators
## Setting 
We study a new mathematical model of a hormonal axis that  comprises two coupled ultradian pulse generators. One generator is located
in the hypothalamus, the second is located in the anterior pituitary.
Two integrate-and-fire schemes are used to describe the pulse generator mechanisms. 
Depending on their firing thresholds and on the coupling gains, the system exhibits a variety of periodic or quasi-periodic behaviors.

## Schematic representation of a hormonal axis
![](https://github.com/Anchurian/Ultradian_pulse_generators/blob/main/Images/scheme.png)
Arrows and bar-headed lines indicate excitatory and inhibitory connections, respectively.
Here $H(t)$ is the input from the suprachiasmatic nucleus (SCN) of the hypothalamus,
$x(t)$, $y(t)$, $z(t)$ are serum concentrations of the hypothalamic, pituitary and target gland hormones, respectively.

## Integrate-and fire model of a single peptide hormone's release

Let $x(t)$ be the serum concentration of  a peptide  hormone,
~~~math
\dot x = -\alpha x(t) +S(t)
~~~
with the clearance coefficient $\alpha>0$  and the secretion rate given by a function $S(t)$.

Let $V(t)$ be an impulsive membrane potential.
The pulsation times $t_n$ are defined from 
~~~math 
t_0=0, \quad t_{n+1} = \min\{t \;:\; t>t_n,  V(t)=\Delta\}.            
~~~
where $\Delta>0$ a given threshold. After the impulse, the potential resets to zero, i.e.
~~~math
V(t_n^+) = 0,\quad n\ge 0,
~~~
Between the impulses in membrane potential satisfies the differential equation
~~~math
\dot V = -\mu (V(t) - V_0) +  I(t),
~~~
where $I(t)$ is a consolidated input of the considered hormonal gland from some other organs,
$\mu$ and $V_0$ are positive coefficients.

The secretion rate $S(t)$ is a functional of $I(t)$ and $V(t)$, namely
~~~math
S(t)= k (I(t) + I_0) F(V(t)),
~~~
where $k$, $I_0$ are positive constants and
the $F(V)$ is a shaping function,
~~~math
F(V)  = \lambda V\,\exp(-\lambda V +1).
~~~
Here $\lambda>0$ is  a constant parameter.

## Simulations
The depository contains a MATLAB program for simulating and drawing hormonal profiles.
The simulations are illustrated with figures pic01.png, pic02.png, pic03.png given in Images folder.