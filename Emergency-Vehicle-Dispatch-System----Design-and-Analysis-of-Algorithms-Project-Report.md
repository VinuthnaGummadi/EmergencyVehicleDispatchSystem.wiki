# Design and Analysis of Algorithms Project Report:

## Emergency Vehicle Dispatch System

The project is built on Dijkstra's shortest path algorithm using min heap.

### Below is the pseudo-code of the algorithm:

1. Construct a Min Heap with object (vertex, distance and path) as nodes.
2. Iterating through the nodes, extract minimum node, calculate the distance between the
other linked nodes and update in the Min Heap.
3. Delete the minimum node and Re-heapify.
4. Continue the steps 2 and 3 until all nodes are visited and return the min node.

### Below is the example 

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/diagram.jpeg)

### Below is the calculation for closest available Ambulance for 64153:
_Note: Path and distance between two zip codes are retrieved from a dataset._

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/Calc1.JPG)

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/Calc2.JPG)

From the calculations above we can conclude that for an ambulance to reach 64153
from 64156 (56-->55-->54-->53) the distance is 5.9
from 64159 (59-->58-->53) the distance is 6.6
from 64150 (50-->56-->55-->54-->53) the distance is 7.5
Out of all these, the minimum is 5.9 and thus algorithm chooses 56-->55-->54-->53 path.

### Implementation of Algorithm:

Font End Angular 4 JS.

Back End Spring boot integrated with Mongo DB.

### Below are the sample document entries in mlab:

Ambulance availability document
 
![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/Ambulance-mlab.JPG)

Distance between zip codes

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/Distance-mlab.JPG)

### Case 1:

If the requested vehicle is available in same zip code:

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/1.JPG)

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/2.JPG)

### Case 2:

If the requested vehicle is in neighboring zip code:

Vehicle will be sent to the requested zip code. That is it's entry will be added to requested zip and deleted from the other.

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/3.JPG)

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/4.JPG)

### Case 3:

Choose shortest zip between two neighboring zips. 50 to 52 is 3.2 and 51 to 52 is 5.5, so vehicle will be sent from 50.

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/5.JPG)

### Case 4:

Now lets revert the data test the shortest distance for 53, where the vehicle should choose the path 56-->55-->54-->53 as calculated above

![](https://github.com/VinuthnaGummadi/EmergencyVehicleDispatchSystem/blob/master/documentation/6.JPG)



