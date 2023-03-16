# 1. INTRODUCTION TO OPENLANE EDA AND SKYWATER_130 PDK

## 1.1 Introduction to QFN-48 Package

A semiconductor package is a metal, plastic, glass, or ceramic casing containing one or more electronic components. The package provides protection against corrosion and holds the contact pins or leads which are used to connect external circuits to the device. Package dissipates heat from the device and allows it to operate at higher temperatures, providing improved performance and reliability.

![arduino board](https://user-images.githubusercontent.com/125267389/225407565-efef02cc-68d5-4dd5-bbaa-6193d04ec472.PNG)

Figure 1.a

The above figure depicts an Arduino Leonardo package with the following components:

1. Die - ATmega32u microcontroller is the brain of the package, processing logical information.

2. USB port - Can be used to program the package through your computer. 

3. Indicator LEDs - Depicts the functionality of Arduino Board.

4. DC Power - Powers the project without USB.

5. Power Pins - Connects power to the circuit.

6. ISP Connector - Updates bootloader software on the Arduino.

7. Analog Pins - Used to connect sensors to the Arduino.

8. Digital I/O - Can be used for both digital input and output (like powering LED)

9. PWM -  These pins act as normal digital pins, but can also be used for something called Pulse-Width Modulation (PWM).

10. AREF - sometimes used to set external reference voltage as the upper limit for analog input pins.


Conventionally, a package has a single die connected to it using bumps but in modern systems, packaging can be 2.5D or 3D where two or more dies are mounted on the same package and can interact via interposer.

Figure 1.b shows the basic components a die may have i.e. SRAMs, PLL, ADC, DAC, Macros, Ports, other IPs.

* Macros are IPs that are optimized for power, area and performance. They are purchased and used in ASIC or FPGA design implementation flows.
* Macros are classified into Hard Macro and Soft Macro.
* Hardware Macros are block-level designs targeted for specific IC manufacturing technology. They are silicon tested and optimized for power or area or time. Soft Macros are in synthesizable  RTL form and have more flexibility compared to hard macros. 



![Capture](https://user-images.githubusercontent.com/125267389/225401315-1117a1b7-74db-400f-bc92-8fb25164223b.PNG)

Figure 1.b


### Implementation of hardware logic by softwares

Figure 1.c shows the flow of communication between the software and the system chip.
* Application software is used to carry out a specific task by the user.
* This software is written in a high-level language like C, Java, VB.
* The high-level language is converted to low-level Assembly language by a compiler.
* Assembly language interacts with the hardware using instruction sets.
* These instruction sets are interpreted by an assembler and converted to hardware language i.e. 0s and 1s which can be understood by the hardware.

Instruction Set Architecture (ISA) is the language in which the user communicates with the microprocessor. It consists of all the 'instructions' a user can ask the processor to perform. Reduced Instruction Set Computer V (RISC-V) architecture is an open source reduced Instruction Set Architecture (ISA) i.e., it efficiently implements only the instructions that are frequently used in programs, while the less common operations are implemented as subroutines.



![software to hardware](https://user-images.githubusercontent.com/125267389/225441080-4c770a01-9e1f-4970-9cc0-ee1cae3c1a6b.PNG)

Figure 1.c

## RTL to GDS flow in OpenLane software

![openlane_flow](https://user-images.githubusercontent.com/125267389/225448351-93df5804-1e15-41b2-8bcb-22cfa7123f58.PNG)



## Introduction to Openlane - Design preparation and synthesis

Steps for design preparation and synthesis:
>> docker
>> ./flow.tcl -interactive
>> package require openlane 0.9
>> prep -design picorv32a
>> run_synthesis


Observations:

Number of cells : 23137
Area : 206893
tns : -2.95
wns : -270

![slack_voilated](https://user-images.githubusercontent.com/125267389/225540051-30d6db6d-d52a-4be2-b40e-a7631ecf9d69.PNG)




![floorplan_area](https://user-images.githubusercontent.com/125267389/225449088-8129060e-2e09-4f0f-a3ce-7130879dec3a.PNG)


![pin_pacement_and _unplaced_cells](https://user-images.githubusercontent.com/125267389/225449504-de485a1a-722c-4188-840c-c2a873f22497.PNG)


![post_floorplan](https://user-images.githubusercontent.com/125267389/225449627-cb45dbb0-f43c-4580-97a8-b5f1bf5f2843.PNG)



