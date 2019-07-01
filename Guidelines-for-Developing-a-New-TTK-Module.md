Thanks for creating a new module for TTK!

Please take the time to review our guidelines below, which will hopefully ease your work.

# 1. Module structure
As documented in [TTK's companion paper](https://topology-tool-kit.github.io/stuff/ttk.pdf), each TTK module is organized in 3 layers:
  - Base layer <code>core/base/</code>:
  - VTK layer <code>core/vtk</code>:
  - ParaView layer <code>paraview</code>:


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

