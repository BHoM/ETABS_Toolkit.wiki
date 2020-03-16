The following outlines what BHoM type that corresponds to each of the ETABS types supported

- [Elements](#elements)
- [Properties](#properties)
- [Section Properties](#section-properties)
- [Loading](#loading)
- [Results](#results)

## Elements

|BHoM type | Etabs type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar         | Frame:<ul><li> Beam </li><li> Brace</li><li> Column</li></ul>  | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Node        | Joint Object|  | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li> [ ] Delete </li></ul>  | 
| FeMesh      | AreaElement |  | <ul><li>[ ] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink   | Link            |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Panel | Floor<br>Wall</br>| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Diaphragm (ETABS_oM) | Diaphragm</br>| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 


## Properties

|BHoM type | Etabs type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Material | Material | ETABS does not support all types of material (Timber), materials of those types will be created as `NoDesign` and read as either `GenericIsotropicMaterial` or `GenericOrthotropicMaterial` |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| SteelSection | Frame Property | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConcreteSection | Frame Property | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ExplicitSection | General Frame Section Property | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CableSection | _Not Implemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CompositeSection | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConstantThickness | <ul><li>Wall (specified)</li><li> Slab</li></ul> | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadingPanelProperty | _Not Implemented_ | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Waffle | Waffle | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Ribbed | Ribbed | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint | Link Property | Linear only | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Section Properties

If a matching Standard section can't be found the following parametric section will be created. Note that some properties such as:
- Corner, toe and fillet radii
- Weld size

will be lost when creating these parametric sections.

|BHoM Type | Etabs Type | Notes | Implementation |
|:---|:---|:---|:---|
| AngleProfile     | <ul><li>Angle</li><li>Steel Angle</li><li>Concrete L</li></ul> |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BoxProfile       | Tube      |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ChannelProfile   | Channel   |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CircleProfile    | Circle    |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedBoxProfile | Tube  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedISectionProfile | I-Section |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> |
| FreeFormProfile                 | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ISectionProfile| I-Section   |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| KiteProfile                     | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile | Rectangle |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| TSectionProfile  | <ul><li>Tee</li><li>Steel Tee</li><li>Concrete Tee</li></ul> |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile      | Pipe      |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ZSectionProfile                 | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 


## Loading

|BHoM Type | Etabs  Type | Notes | Implementation |
|:---------|:------------|:------|:---------------|
| Loadcase           | Load Case | Loadcase cannot have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombination    | Load Combination | Load combination cannot have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad        | Self Weight Multiplier | Self Weight Multiplier is applied to all objects per load case. | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce         | Joint Load |         | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement  | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration  | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity      | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad   | Frame Distributed Load |    | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad     | Frame Distributed Load |    | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad       | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad   | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad | Area Uniform Load |       | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad           | _Not Implemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| MassSource         | Mass Source | Global | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type | Etabs  Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction     |   | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement |   | Global | | <ul><li>[x] Read </li></ul>  | 
| BarForce         |   | Local  | | <ul><li>[x] Read </li></ul>  | 
| BarDeformation   | _Not Implemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| BarStress        | _Not Implemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| BarStrain        | _Not Implemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| MeshForce        |   | Local  | | <ul><li>[x] Read </li></ul>  | 
| GlobalReactions  | _Not Implemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics    | _Not Implemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
