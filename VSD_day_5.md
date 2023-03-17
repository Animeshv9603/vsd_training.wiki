# POWER PLANNING AND ROUTING

A routing algorithm aims to connect 2 points in best possible way such that it has least parasitics.

One such routing algorithm is maze routing (lee's algorithm)

A grid is created. The algorithm marks a source and destination. We start from source give a number "1" to each adjacent cell. Now cells adjacent to all number "1" cells are marked as "2". This process keeps on going until we reach destination. After reaching destination it sees which is the smallest path with the least number of twists and turns. One thing to note is that hard macros act as blockages.

![image](https://user-images.githubusercontent.com/125267389/225950251-58c17693-5c8c-4273-9cb5-77b6595fd953.png)

> Figure 5.a

There is a trade-off between tracing best path and performance.

![image](https://user-images.githubusercontent.com/125267389/225950474-975bb37b-a4b3-4b0a-87aa-eca30acbfed8.png)
> Figure 5.b

Design Rule Checks: Design rule checks are defined by the foundry for a particular technology node.

* Min width metal rule
* Min spacing rule
* Min metal pitch
* Min via pitch
* Minimum area
* Shorts voilation

## Power Distribution network and Routing

PDN is already created during floorplan step in the latest openLANE version used.


## Global Routing and Detailed Routing

Goals of routing:

* Minimize total interconnect length.

* Minimize the critical path delay. 

* Complete the connection without increasing the total area of the block.

* Minimizing congestion and hotspot.


**GLobal Routing** - Global routing aims at identifying routable for nets in a shortest distance. It does not consider DRC rules.

**Detailed Routing** - It performs DRC and timing aware routing on the net segments. It is the final routing for the design after CTS and timing.

> Settings

![routing_settings](https://user-images.githubusercontent.com/125267389/225896814-94c21926-e4e3-487b-9557-5953d85648c9.PNG)

> Figure 5.c 




![run_routing_completed](https://user-images.githubusercontent.com/125267389/225895202-5a3fb54f-2ec3-4ced-8e0e-5dfa2114675a.PNG)

> Figure 5.d




![routing_dir](https://user-images.githubusercontent.com/125267389/225895224-81c4a7ae-2cb5-4833-8c56-c88091247365.PNG)

> Figure 5.e



![generated_spef](https://user-images.githubusercontent.com/125267389/225895099-baefc575-9915-494e-b4c1-66702306817a.PNG)

> Figure 5.f

