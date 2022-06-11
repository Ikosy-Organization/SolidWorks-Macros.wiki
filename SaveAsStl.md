# About
This macro is used for exporting geometry to STLs.  It automates several manual steps.  It also has advanced features for modifying the output and working with configurations.

For use with:
* Parts
* Assemblies

# Use
* The macro can be used on any part or assembly file.  The behavior will automatically adapt to if it is called on a part or assembly.
* The behavior can further be controlled by providing coordinate system(s) that start with the prefix **_3D Printing_**.

## Part
* If no **_3D Printing_** coordinate system is provided.
    * The part is processed the same as if exported as an STL by using _File->Save As_.
* If one or more **_3D Printing_** coordinate system is provided.
    * The part is processed according to the switches provided.

## Assembly
Assemblies can be processed so that the assembly, subassemblies, and parts that are in use are exported.  The processing only includes active configurations.  This allows all STLs for a given configuration to be exported in one step.

When called on an assembly, the dialog box below will appear.  This allows you to select which components are processed.
<p align="center">
<img src="https://github.com/Ikosy-Organization/SolidWorks-Macros/blob/main/Documentation/Assembly%20Processing%20Options.png" width="475" alt="Menu bar access to macros.">
</p>

Starting with the top most assembly, each assembly and part is checked to see if they meet the criteria selected from the dialog box and, if so, processed.

# Syntax
The general syntax is:

**3D Printing | A/C | Y | S | X |**

- **A** : Optional.  A configuration switch that specifies the coordinate system should be applied to all configurations.  **Y** is omitted for this option.
- **C** : Optional. A configuration switch that specifies the coordinate system applies to a specific configuration, **Y**.
- **Y** : Required if **C** is used.  It is the configuration name to apply the coordinate system to.
- **S** : Optional when one **_3D Printing_** coordinate system is provided and required when multiple are used.  It specifies that the suffix **X** is to be appended to the output file name.  **S** and **X** must always be used together.
- **X** : Required if **S** is used.  The suffix to use for the coordinate system.  Must be used in conjunction with **S**.

## Limitations
* Configuration names must not start or end in a space.
* The **A** and **C** switches are mutually exclusive.
* The suffix switch **S** must always follow the configuration switches (**A** or **C**).

## Examples
The behavior for each option is explained below.  For the example outputs, assume the following information.

Solidworks file name: _file_name.sldprt_

Configuration names: _configuration_a, configuration_b_

#### No Coordinate System
The STL is output using the default coordinate system.

Output:

_file_name.stl_

#### 3D Printing
The STL is output using this coordinate system.

Output:

_file_name.stl_

#### 3D Printing | S | suffix_a |
#### 3D Printing | S | suffix_b |
The STL is output using each coordinate system with the suffixes appended to the part name.  The use of multiple coordinate systems allows, for example, creating mirrored output without having to create another part or configuration.

Output:

_file_name - suffix_a.stl_

_file_name - suffix_b.stl_

#### 3D Printing | A |
The coordinate system is applied to every configuration.

Output:

_file_name - configuration_a.stl_

_file_name - configuration_b.stl_

#### 3D Printing | C | configuration_a |
The coordinate system is applied to the specified configuration.

Output:

_file_name - configuration_a.stl_

#### 3D Printing | A | S | suffix_a |
#### 3D Printing | A | S | suffix_b |
The STL is output using each coordinate system with the suffix appended to the part name.  The coordinate system is applied to every configuration.

Output:

_file_name - configuration_a - suffix_a.stl_

_file_name - configuration_b - suffix_a.stl_

_file_name - configuration_a - suffix_b.stl_

_file_name - configuration_b - suffix_b.stl_

#### 3D Printing | C | configuration_a | S | suffix_a |
The STL is output using the coordinate system and applied to the specified configuration.  The suffix is appended to the part name.

Output:

_file_name - configuration_a - suffix_a.stl_

# Defining Coordinate Systems

The process of defining a coordinate system to use for 3D printing is mostly straight forward, but there is one odd behavioral issue.  After adding a coordinate system (from _Reference Geometry_), the following options are presented.

<p align="center">
<img src="https://github.com/Ikosy-Organization/SolidWorks-Macros/blob/main/Documentation/Creating Coordinate System.png" width="350" alt="">
</p>

## Rotation
The green section is for the coordinate system orientation.  Typically, all that is required for 3D printing output is to rotate the output.  In such cases, this section is all you need.  For each axis (direction), specify a plane orthogonal to the axis.

## Translation
Occasionally, translating the output is required.  Usually, this is when two parts must be mated in the slicer.  Use the yellow highlighted section to specify a point to use as the output origin.  However, the part must reside entirely in the positive side of the coordinate system (X+, Y+, Z+).  If the part is in the negative side of any of the axis, the offset will be ignored.

<p align="center">
<img src="https://github.com/Ikosy-Organization/SolidWorks-Macros/blob/main/Documentation/Coordinate System Translation.png" width="350" alt="">
</p>