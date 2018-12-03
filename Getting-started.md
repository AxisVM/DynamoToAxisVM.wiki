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

## Units
All the models are exported in meters.

## Examples and templates
The *.dyn [example files](https://github.com/AxisVM/DynamoToAxisVM/tree/master/Documentation/Examples%20and%20Templates) demonstrate the use of all the components. They show how to create and export a simple beam (Beam.dyn), a one-story frame structure (Frame_one_storey.dyn), and more complex parametric structures (Gridshell.dyn, Corrugated Vault.dyn, Shukov tower.dyn). These examples are also available in the folder, where the package was installed (this folder can be found in Dynamo if you go to Packages>Manage Packages: at AxisVM Export click on the three dots>Show root Director; it is usually at: ...AppData\Roaming\Dynamo\Dynamo Revit\2.0\packages\AxisVM Export\extra\  or ...AppData\Roaming\Dynamo\Dynamo Core\2.0\packages\AxisVM Export\extra\).

It is highly recommended to start learning by looking at the Beam.dyn example file.

One of the main advantages of linking AxisVM with Dynamo is that in Dynamo, it is possible to create parametric models (templates) easily. For example, the geometry of a truss can be defined by its span, height, and structural layout parameters. Example for [Dynamo template files](https://github.com/AxisVM/DynamoToAxisVM/tree/master/Documentation/Examples%20and%20Templates) are FrameTemplate.dyn and TrussTemplate.dyn. 

<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/FrameTemplate.png" alt="Frame template" height="300"/>
</p>
<p align="center">
  <img src="https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/TrussTemplate.png" alt="Truss template" height="200"/>
</p>