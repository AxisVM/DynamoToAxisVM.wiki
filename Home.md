![alt text](https://github.com/AxisVM/DynamoToAxisVM/blob/master/Documentation/images/AxisVM%20logo.bmp)
# Dynamo to AxisVM with *AxisVM Export*

The *AxisVM Export* Dynamo plugin enables creating structural models and exports them to [AxisVM](https://axisvm.eu/index.html) structural analysis and design software. 

The *AxisVM Export* plugin communicates with AxisVM through its [COM interface](http://axisvm.eu/axisvm_products_programming.html). The export requires that AxisVM and Dynamo programs are all installed on the same computer. After starting the export, AxisVM will automatically launch, showing the exported model.

## Prerequisites
* [AxisVM X4](https://axisvm.eu/index.html)
* a version of [Dyanamo](http://dynamobim.org): Dynamo Studio or Dynamo extension of Revit 

## Installation
Install Dynamo and AxisVM X4. AxisVM COM server has to be registered within the operating system. Registration makes AxisVM COM objects available for other programs. COM server is registered after installation of AxisVM. Older versions of AxisVM must be unregistered first. See details in the [AxisVM COM Server Reference Guide](http://ftp2.myaxisvm.com/downloads.axisvm/com/axisvm_com%209.3.pdf).

Download the *AxisVM.dll* package.

## Export options
Currently, models with straight lines can be exported to AxisVM. There are two available exporting options:
* SendLines: send only lines with geometric data;
* SendMember: send line element called AxMember, for which the element type (truss, beam, rib), material property, and cross-section have to be defined.

## Defining a line element: AxMember
The group name, element type (truss, beam, rib), material property, and cross-section should all be defined as strings. The group name helps to distinguish elements in Grasshopper. Any group name can be given (e.g. beams, columns) and this will not influence the AxisVM model. The material property and the cross-section have to be chosen from the AxisVM type libraries (see restrictions below). It is essential that the exact names are given in the strings.

Currently, the following types can be used from the AxisvM libraries:
* material property: according to the Eurocodes (from AxisVM material library);
* cross-section: I, hollow (pipe, box), solid round and rectangular cross-sections (from AxisVM cross-section library).