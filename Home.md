![alt text](https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/AxisVM%20logo.bmp)
# Dynamo to AxisVM with *AxisVM Export*

The *AxisVM Export* Dynamo plugin enables creating structural models and exports them to [AxisVM](https://axisvm.eu/index.html) structural analysis and design software. 

The *AxisVM Export* plugin communicates with AxisVM through its API ([COM interface](http://axisvm.eu/axisvm_products_programming.html)). The export requires that AxisVM and Dynamo programs are all installed on the same computer. After starting the export, AxisVM will automatically launch, showing the exported model.

![](https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/overview.png)

## Prerequisites
* [AxisVM X4](https://axisvm.eu/index.html)
* [Dyanamo 2.0 or above](http://dynamobim.org): either Dynamo Studio or Dynamo extension of Revit 

## Download and install
Install Dynamo and AxisVM X4. AxisVM COM server has to be registered within the operating system. Registration makes AxisVM COM objects available for other programs. COM server is registered after installation of AxisVM. Older versions of AxisVM must be unregistered first. See details in the [AxisVM COM Server Reference Guide](http://ftp2.myaxisvm.com/downloads.axisvm/com/axisvm_com%209.3.pdf).

Download and install the *AxisVM Export* package using Dynamo's Package Manager.

## Nodes
The following 12 nodes are available for creating and exporting models to AxisVM:
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Nodes%20overview.png" alt="Nodes overview"/>
</p>

In the following, these nodes are covered in depths. the order of the exlanations folllow the logic of building the parametric model. 

### Start a new model: AxModel

First, create an AxisVM model with the StartAxModel node. This will establish a new connection to AxisVM (new instance of the interface). 

Note: once the AxisVM model is closed, the connection is lost between AxisVM and the model in Dynamo. You should start a new model by deleting the StartAxModel node and creating a new one.

### Export options
Currently, models with straight lines can be exported to AxisVM. There are two available exporting options:

* SendLines: send only lines with geometric data, useful if geometric data needs to be sent to AxisVM rapidly;
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Export%20lines%20node.png" alt="Export lines node"/>
</p>

* SendMembers: send line element called AxMember, for which the element type (truss, beam, rib), material property, and cross-section have to be defined.
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Export%20members%20node.png" alt="Export members node"/>
</p>

To start the export, add a boolean node to the nodes and set them to True.

### Defining a line element: AxMember
The group name, element type (truss, beam, rib), material property, and cross-section should all be defined as strings. The group name helps to distinguish elements in Grasshopper. Any group name can be given (e.g. beams, columns) and this will not influence the AxisVM model. The material property and the cross-section have to be chosen from the AxisVM type libraries (see restrictions below). It is essential that the exact names are given in the strings.

<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/AxMember%20node.png" alt="AxMember node"/>
</p>

Currently, the following types can be used from the AxisvM libraries:
* material property: according to the Eurocodes (from AxisVM material library);
* cross-section: I, hollow (pipe, box), solid round and rectangular cross-sections (from AxisVM cross-section library).

### Support
These nodes enable to define nodal supports in the structure. For adding supports, the node IDs shall be defined as a list of integers. You can use the Extra nodes for finding the appropriate node IDs of the points where you want to define a support. Note, that AxisVM node IDs start with 1 and not with zero. 

### Load
These nodes enable to define either nodal loads or self weight to the structure. Self weight is added to each element in the structure. For adding point loads, the node IDs shall be defined. You can use the Extra nodes for finding the appropriate node IDs of the points where you want to define a support. Note, that AxisVM node IDs start with 1 and not with zero. 

### Extra
Functions that help in finding the node IDs (node indeces) of any defined node in the model. PtListIndex finds the node ID of a point from a list of points. The list of points is usually the Points output of the ExportOptions.SendMembers node. 
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/PtListIndex.png" alt="Extra.PtListIndex node"/>
</p>
PtListIndexatHeight finds the node ID of all points with a given z coordinate.
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/PtListIndexatHeight.png" alt="Extra.PtListIndexAtHeight"/>
</p>

## Tips
* Before adding lines to the SendLines or SendMembers nodes, flatten the list if it is not one-dimensional! Otherwise, multiple AxisVM models are created (one for each one-dimensional sub-list).
* Keep the boolean input of the export nodes false while changing the geometry of the model. 

## Units
All the models are exported in meters.

## Examples and templates
The *.dyn [example files](https://github.com/AxisVM/DynamoToAxisVM/tree/master/Documentation/Examples%20and%20Templates) demonstrate the use of all the components. They show how to create and export a simple beam and a more complex parametric 3D gridshell structure. These examples are also available in the folder, where the package was installed (...AppData\Roaming\Dynamo\Dynamo Core\2.0\packages\AxisVM Export\extra\).

One of the main advantages of linking AxisVM with Dynamo is that in Dynamo, it is possible to create parametric models (templates) easily. For example, the geometry of a truss can be defined by its span, height, and structural layout parameters. Example for [Dynamo template files](https://github.com/AxisVM/DynamoToAxisVM/tree/master/Documentation/Examples%20and%20Templates) are FrameTemplate.dyn and TrussTemplate.dyn. 

![Frame template](https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/FrameTemplate.png)
![Truss template](https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/TrussTemplate.png)