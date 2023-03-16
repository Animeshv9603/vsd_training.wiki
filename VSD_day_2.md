# INTRODUCTION TO FLOORPLAN AND PLACEMENT

Floorplanning - Floorplanning is a methodology to determine the shape, and dimensions of modules thus determining the area and timing in a design. Floorplanning has the following objectives:
* minimize the area
* minimize timing
* reduce the wire length
* make routing easy
* reduce IR drop

Placement - It is the process of finalizing the location for each cell, macro, IP in the design to meet the timing, power, and area constraints.

###Floorplanning and Placement involve the following steps:

* Determining **Utilization Factor** i.e. defining the width and height of the core.
  Utilization factor - Area_occupied_by_netlist/Total_area_of_the_core
 
![area](https://user-images.githubusercontent.com/125267389/225558351-0240668f-a909-4995-b635-dc77ff39d796.PNG)

Figure 2.a

* Defining locations of **Preplaced Cells** (cells placed before routing )
 The IPs/blocks have user-defined locations, and hence are placed in the chip before automated placement-and-routing and are called **Pre-placed Cells**.
 Automated placement and routing tools place the remaining logical cells in the design onto the chip.

* Surround pre-placed cells with de-coupling capacitors
 During switching operation, the circuit demands switching current i.e. peak current (Ipeak).
 Due to the presence of Rdd, Ldd there will be a voltage drop across the cell and the voltage would drop to VDD' from VDD, thus affecting timing and 
 functionality.
 Decoupling capacitors provides charge to the switching cell during switching.

![image](https://user-images.githubusercontent.com/125267389/225572001-545691d0-30cf-4796-872d-97e1b5aed969.png)

Figure 2.b
 
* **Power Planning** is done to ensure each component of the die has access to a reliable source of power supply. 
  Bad powerplanning may cause **ground bounce** or **voltage droop** when large number of caps charge and discharge at the same time.

* 
  

 

## RUNNING FLOORPLAN AND PLACEMENT IN OPENLANE

> run_floorplan




Figure 2.a

![info1](https://user-images.githubusercontent.com/125267389/225558400-af43834c-a1f9-4d9d-abc5-93493f7a67ee.PNG)

Figure 2.b




![pin_pacement_and _unplaced_cells](https://user-images.githubusercontent.com/125267389/225558526-e6a5bf6d-21b9-489f-83d1-c3c8c75d2966.PNG)




![post_floorplan](https://user-images.githubusercontent.com/125267389/225558622-0cd8cd6c-9dc4-4fb6-9a91-c61907da3116.PNG)
