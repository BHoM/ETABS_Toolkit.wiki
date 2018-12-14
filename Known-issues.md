# Known issues and limitations
For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/ETABS_Toolkit/issues).

There are some known limitations with the ETABS object model that might make some information get lost when pushing to the software. The known limitations are outlined below.

It is important that **all unique** section properties, materials, constraints and releases have a **unique name** assigned in order to be able to push the objects to ETABS. 

### Node
Missing properties:
- Name

### Bar
ETABS does not have a concept for a FEAType. All bars will be assumed as Flexural.  
Missing Properties:
- Name

Limitation:  
- _**The end nodes sometimes switches position**_

### Panel Planar
ETABS does not have a concept for a FEAType. All panels will be assumed as Flexural.  
Missing properties:
- Name

### FEMesh 
_Not supported_

### Material
Note that ETABS_Toolkit will try to use pre-existing materials if name of the assigned material matches the name of a material in ETABS. 

Missing properties:
- DryDensity
- CompressiveYieldStrength
- TensileYieldStrength
- StrainAtYield

### Section Properties
Missing properties:
- Corner, toe and fillet radii
- Weld size
- Reinforcement (On concrete sections)

Limitations:
- Small changes on area and other values depending on area (due to missing radii and weld size properties) 

### Surface Properties
Limitations:
- PanelType (Always set to 'Slab' on read)

### Node Constraints
Limitations:
- Translation and Rotation (X, Y, Z) DOF type is set to 'Free' or 'Fixed' only. All other constraints ('Spring', 'Damped' etc.) will all be set to 'Free' with 0 stiffness. If no constraint is set when pushing objects it will also be set to 'Free'.

### Bar Releases
Same as with the node constraints

### Rigid Links
Missing properties: 
- XXtoYY, XXtoZZ, YYtoXX, YYtoZZ, ZZtoXX, ZZtoYY