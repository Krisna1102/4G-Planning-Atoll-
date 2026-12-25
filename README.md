
**4G Radio Network Planning with Atoll: Purwokerto Case Study**

An LTE 1800 MHz planning study for a sub-urban area of 15 km2, by Krisna. Work in progress.
Full slides (PowerPoint)


Design inputs

**Item	Value**

Band	                        LTE band 3 (1800 MHz), 15 MHz
Propagation model	            COST-231 Hata
Base / mobile antenna height	40 m / 1.5 m
Sites	                        5, three sectors each


Workflow
- Import map data (altitude, clutter).
- Define the computation zone and equipment.
- Create the station template and place sites.
- Run coverage predictions.
- Allocate PCI, PRACH and neighbours.
- Compare mechanical and electrical tilt.



Results

RSRP coverage
RSRP coverage

C/(I+N) coverage
CINR coverage

PCI plan
PCI plan

PRACH allocation
PRACH allocation

Neighbour plan
Neighbour plan

Tilt comparison
Tilt simulation Antenna patterns

Known issues being revised
* The slides give a cell radius of 1.11 km. A path loss of 149.445 dB with these inputs gives 2.72 km.
* The noise bandwidth used (69.54 dB) matches 50 resource blocks. 15 MHz has 75.
* The maps above are based on the original 1.11 km design.
