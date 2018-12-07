# Known issues and limitations
For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/ETABS_Toolkit/issues).

<!-- REWRITE THE TEXT BELOW -->
<!-- There are some known limitations with the ETABS object model that might make some information get lost when pushing to the software. The known limitations are outlined below. -->

### General
- **Important!** [section properties](#Section-Properties) and [material data](#Material) currently gets changed on push-pull.
- SectionProperties must be assigned on elements to be pushed succesfully.
- Tags doesn't work in FilterQuery on pulls.

### Bar
- Bar end nodes sometimes switches position. 

 
Missing Properties:
- Name
- OrientationAngle (always returns 0)
- FEAType (always returns Flexural)

### Node Constraints
- Available Types: 'Fixed', 'Free'. All other types will be set to 'Free' with 0 stiffness. 

### Bar Release
- Available Types: 'Fixed', 'Free'. All other types will be set to 'Free' with 0 stiffness. 

### Section Properties
Missing properties:
- Corner, toe and fillet radii
- Weld size
- Following values gets modified on push-pull: Area, Asy, Asz, CentreY, CentreZ, Iw, Iy, Iz, J, Rgy, Rgz, Wely, Welz, Wply, Wplz
- All sections will be set to steel sections

### Material
- All materials is returned as Steel with changed material data

### FEMesh 
_Not supported_

### Panel Planar
Missing properties:
- Name
- PanelType (Always returned as 'Slab') 