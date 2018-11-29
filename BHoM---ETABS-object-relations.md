The following outlines what BHoM type that corresponds to each of the ETABS types supported

## Elements

|BHoM type | Etabs type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Frame:<br>* Beam</br><br>* Brace</br><br>* Column</br>  | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Node | Node | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li> [ ] Delete </li></ul>  | 
| FeMesh | _Not Supported_ |  | <ul><li>[ ] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | Link |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PanelPlanar | Floor<br>Wall</br>| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | Etabs type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Material |   |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[ ] Delete </li></ul>  | 
| SteelSection |   | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ConcreteSection |    | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ExplicitSection | General | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CableSection | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CompositeSection | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConstantThickness |   | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadingPanelProperty |   | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Waffle |   | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Ribbed |   | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint |  | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Section Properties



#### Steel profiles

If a matching Standard section can't be found the following parametric section will be created. Note that some properties such as:
- Corner, toe and fillet radii
- Weld size

will be lost when creating these parametric sections.

|BHoM Type | Etabs Type | Notes | Implementation |
|:---|:---|:---|:---|
| AngleProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BoxProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ChannelProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CircleProfile|    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedBoxProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedISectionProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> |
| FreeFormProfile |  |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ISectionProfile|    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| KiteProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| TSectionProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ZSectionProfile |    |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

#### Concrete profiles

The following concrete profiles are supported in ETABS.... _To be written_

## Loading

|BHoM Type | Etabs  Type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Loadcase |  | Loadcase can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombinations |  | Load combination can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity |   || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad |   |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad |   |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type | Etabs  Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction |   | Global | | <ul><li>[ ] Read </li></ul>  | 
| NodeDisplacement |   | Global | |  <ul><li>[ ] Read </li></ul>  | 
| BarForce |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarDeformation |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStress |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStrain |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| MeshResults |   | Local |  |  <ul><li>[ ] Read </li></ul>  | 
| GlobalReactions |   | Global |   |  <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics |   | - | |  <ul><li>[ ] Read </li></ul>  | 
