Thanks for creating a new module for TTK!

Please take the time to review our guidelines below, which will hopefully ease your work.

# 1. Module structure
As documented in [TTK's companion paper](https://topology-tool-kit.github.io/stuff/ttk.pdf), each TTK module is organized in 3 layers:
  - Base layer <code>core/base/</code>: This directory contains the implementations of the core algorithms.
  - VTK layer <code>core/vtk</code>: This directory provides wrappers for the VTK API.
  - ParaView layer <code>paraview/</code>: This directory provides XML specifications for the ParaView support.
We provide a set of scripts which will help you create automatically all the necessary files.
To create a blank new module, enter the following command from the top of TTK's source tree: <code>scripts/createTTKmodule.sh <Name, first letter in uppercase, no space. for example: HelloWorld></code>

Assuming your module name is <code>HelloWorld</code>The above command will create the following directories:
  - <code>core/base/helloWorld</code>
  - <code>core/vtk/ttkHelloWorld</code>
  - <code>core/paraview/HelloWorld</code>
  - <code>standalone/HelloWorld</code>
The last directory (<code>standalone/HelloWorld</code>) contains 2 standalone programs using your new module (one in command line, the other one with a basic VTK-based GUI). If you do now wish to provide/maintain these standalone programs, simply remove the directory <code>standalone/HelloWorld</code>.

At this point, if you build and install TTK, your new module should be readily available and executable in ParaView.

If you wish to delete a module (for instance the above <code>HelloWorld</code> example), enter the following command: <code>$ scripts/deleteTTKmodule.sh HelloWorld</code>

# 2. Implementation recommendations
  - base layer: 
    - dMsg
  - vtk layer:
    - helloworld
  - ParaView layer: make sure to assign your module to the right category.
  - General recommendations:
    - Never use <code>new</code> (or related functions, such as VTK's <code>::New()</code>).
# 3. Authorship and references
# 4. Documentation

