The following 12 nodes are available for creating models and exporting them to AxisVM. In the following, these nodes are covered in depth. The order of the explanations follows the order of building the parametric model in Dynamo. 
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Nodes%20overview.png" alt="Nodes overview" height="400"/>
</p>

# AxModel

To start a new model, first, create an AxModel with the StartAxModel node. This will establish a new connection to AxisVM (COM server). AxisVM will not yet be visible, until either of the export options is activated (see below at Export Options). Note: once the AxisVM model is closed, the connection is lost between AxisVM and the model in Dynamo. You should start a new model by deleting the StartAxModel node and creating a new one.

# Export options
Currently, models with straight lines can be exported to AxisVM. There are two available exporting options:

* SendLines: send only lines with geometric data, useful if geometric data needs to be sent to AxisVM rapidly;
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Export%20lines%20node.png" alt="Export lines node" height="300"/>
</p>

* SendMembers: send line element called AxMember, for which the element type (truss, beam, rib), material property, and cross-section have to be defined.
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Export%20members%20node.png" alt="Export members node" height="300"/>
</p>

To activate these nodes and to start the export, add a boolean node to the SendLines/SendMembers node and set it to True. when the SendLines/SendMembers is active, changing a parameter of the model, the AxisVM model will also be updated. Parameters of the models may be:
* position and length of lines or AxMembers, 
* properties of AxMembers, 
* support conditions, 
* loads.

# Defining a line element: AxMember
The group name, element type (truss, beam, rib), material property, and cross-section should all be defined as strings. The group name helps to distinguish elements in Grasshopper. Any group name can be given (e.g. beams, columns) and this will not influence the AxisVM model. The material property and the cross-section have to be chosen from the AxisVM type libraries (see restrictions below). It is essential that the exact names are given in the strings.

<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/AxMember%20node.png" alt="AxMember node" height="300"/>
</p>

Currently, the following types can be used from the AxisvM libraries:
* material property: according to the Eurocodes (from AxisVM material library);
* cross-section: I, hollow (pipe, box), solid round and rectangular cross-sections (from AxisVM cross-section library).

# Support
These nodes enable to define nodal supports in the structure. For adding supports, the node IDs shall be defined as a list of integers. You can use the Extra nodes for finding the appropriate node IDs of the points where you want to define a support. Note, that AxisVM node IDs start with 1 and not with zero. 

# Load
These nodes enable to define either nodal loads or self-weight to the structure. Self-weight is added to each element in the structure. For adding point loads, the node IDs shall be defined. You can use the Extra nodes for finding the appropriate node IDs of the points where you want to define a support. Note, that AxisVM node IDs start with 1 and not with zero. 

# Extra
Functions that help in finding the node IDs (node indices) of any defined node in the model. PtListIndex finds the node ID of a point from a list of points. The list of points is usually the Points output of the ExportOptions.SendMembers node. 
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Extra.PtListIndex%20node.png" alt="Extra.PtListIndex node"/>
</p>
PtListIndexatHeight finds the node ID of all points with a given z coordinate.
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/Extra.PtListIndexAtHeight%20node.png" alt="Extra.PtListIndexAtHeight"/>
</p>

# Analysis
Use this node to run linear static analysis in AxisVM. This is a work in progress node. If this node is set to true, then after changing any parameter of the structure in Dynamo, the analysis will rerun. For large models, this might take long, and therefore it is suggested to set it to false, while changing several Dynamo parameters.

# Tips and notes
* Before adding lines to the SendLines or SendMembers nodes, flatten the list if it is not one-dimensional! Otherwise, multiple AxisVM models are created (one for each one-dimensional sub-list).
* Keep the boolean input of the export nodes false while changing the geometry of the model. 
* If changing the topology (number of beams), start a new AxModel! Do not change the topology of an existing AxisVM model. If changing a geometric parameter in Dynamo increases or decreases the number of lines/AxMembers of a SendLines/SendMembers node, then the AxisVM model will not be properly updated.
* Deleting a support/load/Axmember node will not erase the relevant support/load/member in AxisVM.
