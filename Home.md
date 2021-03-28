# Welcome to the Josephson_Junction_Neuromorphic-Raspi4- wiki!

This project involves the creation of a simple neural network by simulating Josephson junctions. Here the physics of the system will be described in greater detail. A Josephson Junction is a special circuit component that makes use of quantum tunneling to produce a macroscopic effect. The tunneling of special Cooper pairs of this component produces a current that is not based on the potential difference at the junction but rather the phase difference. The make up of a Josephson Junction is as follows: a connection of two super conductors via a weak link that is either an insulator, a non conducting material, or a physically restrained section (SIS, SNS, and SsS respectively). 

## The Josephson Junction

Current in a Josephson Junction must obey Kirkoff's Law:  
<img src="https://latex.codecogs.com/gif.latex?I = I_S+ I_N + I_D + I_F"/> 

The <img src="https://latex.codecogs.com/gif.latex?I_s" /> is our supercurrent that depends solely on the phase of the junction and the characteristic current:  
<img src="https://latex.codecogs.com/gif.latex?I_S=I_Csin{\varphi}"/>

The Josephson junction has a voltage phase relation of:  
<img src="https://latex.codecogs.com/gif.latex?\frac{d\varphi}{dt}=\frac{2eV}{\hbar}"/>

Here our normal current is a result of the quasiparticles created by the thermal break up of Cooper pairs in the junction with a voltage applied from the voltage phase relation. If there was no voltage applied these particles would not contribute to the current, but when they do we get the relation:\
<img src="https://latex.codecogs.com/gif.latex?I_N = G_N V"/> where <img src="https://latex.codecogs.com/gif.latex?G_N = 1/R_n"/> is the normal conductance.

If the voltage changes, then the junction has a displacement current from the relation: \
<img src="https://latex.codecogs.com/gif.latex?I_D=C\frac{dV}{dt}"/>

Lastly, there is also fluctation current from the thermal noise in the junction.

Using these equations, we can rewrite the current as follows for the basic equation of a Josephson Junction:  
<img src="https://latex.codecogs.com/gif.latex?I = I_csin{\varphi}+G_N(V)V+C\frac{dV}{dt}+I_F"/>  
Which can be rewritten as  
<img src="https://latex.codecogs.com/gif.latex?I = I_csin{\varphi}+G_N(V)\frac{\Phi_0}{2\pi}\frac{d\varphi}{dt}+C\frac{\Phi_0}{2\pi}\frac{d^2\varphi}{dt^2}+I_F"/>  
from  our voltage phase relation. Note that the flux quanta <img src="https://latex.codecogs.com/gif.latex?\Phi_0"/> absorbed the charge and Plank's constant.  

If the fluctuating current is negligible and normalize time by taking <img src="https://latex.codecogs.com/gif.latex?\tau = \frac{\Phi_0}{2\pi I_c R}"/>, we can nondimensionalize the entire function to be tunable by a single parameter:  

<img src="https://latex.codecogs.com/gif.latex?\ddot\varphi+\alpha\dot\varphi+sin{\varphi}=i"/>

## The Single Neuron