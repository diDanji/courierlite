# courierlite
TEST II
# CourierLite — Mini Campus Delivery Engine

This CourierLite implementation includes three custom campus pickup points I designed—BugujjuKiosk, KirowoozaLocker, and WandegeyaDesk—to subtly influence parcel assignment order based on priority bias, reflecting realistic campus delivery preferences.

## Student Info
- **Student ID:** B35669  
- **Checksum:** Calculated as `sum(ord(c) for c in student_id) % 97` → used as a seed for tie-breaking NORMAL parcels.

Example code snippet for seeding RNG in assignment:
```python
import random
student_id = "B35669"
checksum = sum(ord(c) for c in student_id) % 97
rng = random.Random(checksum)  # tie-breaker for NORMAL parcels with same priority and bias



Pickup Points (Custom / Personalized)

I created three pickup types to influence parcel assignment order within hubs:

BugujjuKiosk — base_priority_bias = +1 

Represents small kiosks around the Bugujju. Parcels destined here are slightly prioritized when multiple parcels have the same NORMAL priority.

WandegeyaDesk — base_priority_bias = -1

Represents secure lockers at Wandegeya. Neutral bias; does not affect ordering.


KirowoozaLocker — base_priority_bias = 0 
Represents standard desk pickup points at Kirowooza. Parcels to this desk are slightly deprioritized when competing with other NORMAL parcels.


Effect on ordering:
When assigning parcels with the same NORMAL priority from the same hub, parcels going to pickups with higher base_priority_bias are assigned first. 
EXPRESS parcels are always assigned before NORMAL, ignoring bias.


Flags explained:

--assign → Perform parcel assignment.

--threshold → Weight threshold for heavy_first generator in preview.

--preview → Show parcel packing preview with cumulative loads.

--rider → Preview only for the given rider (optional).

--student-id → Used for tie-breaking NORMAL parcels.


The system respects rider capacity and hub restrictions.

EXPRESS parcels are assigned before NORMAL parcels.

Round-robin allocation is used when multiple riders share a hub.

Parcels exceeding rider capacity or with no available rider are listed as UNASSIGNED.

The tie-breaker for NORMAL parcels ensures outputs differ slightly per student using the checksum seed.



