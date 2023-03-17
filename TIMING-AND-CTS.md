# TIMING ANALYSIS AND CLOCK TREE SYNTHESIS

STA - Static Timing Analysis is the methodology to ascertain the timing performance of the design by checking all possible paths for timing voilations.

These timing violations are **setup** and **hold time**.

**Setup Time ** - It is the time for which data is required to be stable at the input of the flip-flop before the rising (or falling) edge of the clock. This is required as there is a certain amount of delay attached to the internal circuitry of a flip-flop and thus to ensure that the data is sampled correctly, it needs to arrive at the input pin of the flop before setup time.

Setup Timing analysis:

                                          Tclk > Tcomb + Tsetup + Tskew + Δ

where,

Tclk - clock period
 
Tcomb - combinational logical delay

Tsetup - setup time

Tskew - clock skew

Δ - additional delay due to variations


*Hold Time* - It is the time for which data needs to be stable after the rising (or falling) edge of the clock. This is required so that the data in the FF is not disrupted by incoming data. 

Hold time analysis:

                                          Thold < Tcomb + Tskew + Δ

where,

Thold - hold time


## Lab session

## LEF Generation from mag file


![inv_layout1](https://user-images.githubusercontent.com/125267389/225886935-6cf06948-ac4c-42c1-8291-190c0e762762.png)

> Figure 4.a



![inv_layout2](https://user-images.githubusercontent.com/125267389/225887028-ff6a390e-862c-4a3f-ac21-18d37b51e998.png)

> Figure 4.b



![grid](https://user-images.githubusercontent.com/125267389/225887186-fd008f66-e00d-4a2e-8d99-9cfe0eb5d81b.png)

> Figure 4.c



![lef_generation](https://user-images.githubusercontent.com/125267389/225887282-87130a5b-2bf1-4897-b1b3-de7a67e53f62.png)

> Figure 4.d LEF generation


