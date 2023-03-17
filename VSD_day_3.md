# DESIGNING LIB CELL USING MAGIC AND NGSPICE


## Slew and delay characterization of a cell

**Slew** is the time taken by a signal to transition from high to low or low to high.
Slew is characterized as follows:
* **slew_low_rise_threshold** - It is the time taken by the signal waveform to reach 20% of the VDD when it transitions from LOW to HIGH.
* **slew_high_rise_threshold** -It is the time taken by the signal waveform to reach 80% of the VDD when it transitions from LOW to HIGH.
* **slew_low_fall_threshold** - It is the time taken by the signal waveform to reach 20 % of the VDD when it transitions from HIGH to LOW.
* **slew_high_fall_threshold** - It is the time taken by the signal waveform to reach 80 % of the VDD when it transitions from HIGH to LOW.

                                   _rise_slew_ = _slew_high_rise_threshold_ - _slew_low_rise_threshold_
                                   
                                   _fall_slew_ =  _slew_low_fall_threshold_ - _slew_high_fall_threshold_

**Propagation delay** is defined as the difference between the time when the output reaches 50% of the VDD and input reaches 50% of the VDD.
Propagation delay can be classified into rise delay when output is rising and fall delay when output is falling.


##CMOS Fabrication Steps:

1. selecting a substrate that is p-type moderately doped 10^15 cm^-3. The orientation of the wafer is <100> as this orientation has the highest electron-hole mobility.

2. Creation of active region for transistors. Layer of SiO2 and Si3N4 is created over the wafer. Subsequent photolithography and etching to remove Si3N4. SiO2 layer at boudaries is thickened using LOCOS (LOCal Oxidation of Silicon)

3. N-well and P-well formation is done using ion-implantation. Phosphorous ions are imparted larger energy as they are heavier than Boron. This is followed by an annealing process at high temperature.

4. Formation of Gate is done by blanket deposition of polysilicon over the wafer. Polysilicon is etched away to form gates at the desired sites.

5. Lightly Doped Drain formation is carried to prevent hot electron effect and short channel effects. Low energy ion implantation is done to create LDD regions. Plasma anisotropic etching is used to create side-wall spacers of Si3N4.

5. Source and drain formation: Thin layer of SiO2 (called screen oxide) is added to prevent the channeling effect through lightly doped regions during ion implantation. Ion implantation of phosphorous (nMOS) and boron (pMOS) is done and annealed at high temperature.

6. Local Interconnect (locali) formation starts with etching away of screen. Then titanium is sputtered over the wafer, which is heated to 650-700 celsius in N2 ambient to form salicide contacts.

7. Higher-level metals are formed by first depositing phosphosilicate glass over the wafer and etching using Chemical Mechanical Polishing (CMP).
Tungsten is deposited over entire wafer and CMP is done till only Tungsten filled holes remain. Al is deposited and photolithography is done to remove extra Al. Multiple layers of SiO2, TiN2, Tungsten and ALuminium are deposited and etched in a similar fashion to create higher metal layers. Finally, the chip is coated with Si3N4 for protection and holes are drilled to make final contacts of CMOS.


## LAB SESSION

![capture](https://user-images.githubusercontent.com/125267389/225856168-46723d50-c4c4-42ac-9fe8-f9ae8d1abe72.PNG)


> magic -T sky130A.tech sky130_inv.mag


![inv_layout](https://user-images.githubusercontent.com/125267389/225601548-9261ff44-c9c9-4e00-911f-f870c2d6563c.PNG)

Figure 3.a 



spice deck

![spice_](https://user-images.githubusercontent.com/125267389/225599884-1af98beb-91fd-4dfd-b2e8-c7a2d05f82b3.PNG)

Figure 3.b

> ngspice sky130A_vsdinv.spice
> plot y vs time a

![plot y vs time a](https://user-images.githubusercontent.com/125267389/225600003-a91485c3-8088-4a7e-a50f-0437dfac6c65.PNG)

Figure 3.c plot y vs time a for Cout 0.24fF

plot y vs time a for high output cap



![y vs time a 6fF](https://user-images.githubusercontent.com/125267389/225601014-271f4a99-4441-498b-a8c6-4c844d2ed8a2.PNG)

Figure 3.d plot y vs time a for Cout 2fF


Table summarizing rise-fall slew 

1. Cout = 0.24 fF

** rise_slew - 42.25 ps

** fall_slew - 27.55 ps


2. Cout = 2fF

** rise_slew - 64 ps

** fall_slew - 43 ps


3. Cout = 6fF

** rise_slew = 146 ps

** fall_slew - 50.72 ps

