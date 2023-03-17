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



## SYNTHESIS OBSERVATIONS

> 'SYNTH_STRATEGY' : 'AREA 0'

![area0_area](https://user-images.githubusercontent.com/125267389/225888271-b66f5932-373a-46d5-b27a-fb3a08867e8d.PNG)

> Figure 4.d with SYTH_STRATEGY AREA 0


![area0_synth](https://user-images.githubusercontent.com/125267389/225888556-ce535253-992e-4ff5-9169-2e284981c3fa.PNG)

> Figure 4.e tns and wns with AREA 0


> set ::env(SYNTH_STRATEGY) "DELAY 1"


![vsdinv_synth](https://user-images.githubusercontent.com/125267389/225888896-0edd6fb3-421d-4bc5-8599-773a01c2d47a.PNG)

> Figure 4.f 

![tns_wns](https://user-images.githubusercontent.com/125267389/225889149-3c23ce4d-0afc-4fa4-ba6a-dce31fbfd5b6.PNG)

> Figure 4.g


settings used:

![MicrosoftTeams-image (7)](https://user-images.githubusercontent.com/125267389/225889668-b27f6dc1-d465-4af2-bcb3-ceace76b2657.png)

> Figure 4.h

### Running cts

![cts_wns_tns](https://user-images.githubusercontent.com/125267389/225890032-2e12cd1c-a63c-4073-85df-1a96baada69f.PNG)

> Figure 4.i

![cts_folder](https://user-images.githubusercontent.com/125267389/225890258-7f8dc419-36f9-4a41-8c25-2958856ada80.PNG)

> Figure 4.k generated picorv32a.cts.def

* Invoking openroad

![openroad_settings](https://user-images.githubusercontent.com/125267389/225890721-5916d6a1-56f4-4c16-b66f-2df1b3d13fc1.PNG)

Figure 4.l 


* Checking timing

![merged](https://user-images.githubusercontent.com/125267389/225892414-2c026bc7-e1bc-4b8a-818f-1e961c73fff7.jpg)

> Figure 4.m

* Setting liberty to typical

> read_liberty $::env(LIB_SYNTH_COMPLETE)

![merged2](https://user-images.githubusercontent.com/125267389/225893073-8ed1dc0c-19c9-4b1c-9d67-b3642474a423.jpg)

> Figure 4.n


![report_clk_skew_setup_hold](https://user-images.githubusercontent.com/125267389/225893772-f08b5a80-b936-4672-900d-2d28dd19f6e2.PNG)

> Figure 4.o

