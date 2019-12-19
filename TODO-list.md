# TTK christmas hackathon
- discuss new API:
  - put the "Use all available cores again"
  - helloworld example showcase setvoidpointer to avoid data copy (not copy)
  - base class for helloWorld?
  - XML automatic generation for general features (Debug, ThreadNumber, Periodic, etc)
  - macro for triangulation templating (ttkTriangulationMacro, ttkTriangulationMacro1, ttkTriangulationMacro2 reimplemented from vtkTemplateMacro)

- ttk module for turning a vtkImageData into a periodic grid (that would turn the triangulation flag on)

- default installation path for paraview plugin (in CMAKE_INSTALL_PREFIX)?

- triangulation transport management (current method, registry)





[READY] - templatize base classes by triangulation type (avoids low level check for explicitness, see ttk-dev). marginal gain for vti (if any), about 20% for vtu. [start with blank module, replicate for all others]

- move preconditioning check to dedicated function in the AbstractTriangulationClass [julien], to be called from all child classes in KAMIKAZE MODE.

- switch to generalized periodic grid support for all modules. [start with blank module, replicate for all others]
- switch to ttkAlgorithm API (TODO: legacy triangulation shipping support by default) [start with helloworld, replicate for all others]
- add interaction elements with the gui [start with blank module, replicate for all others]

- update CONTRIBUTING.md (dev branch)
- switch to asserts #274 (?)
- notify ttk-dev with edits to installation procedure
- wait for 0.9.9 release before updating the website 
[DONE] - replace "preprocess" by "precondition" [todo for all]

# Features
- various state files (multi-scale mapper)
- experimental branch: docker paraview57 build from sources
- experiment processLowerStar
- MDS embedding from distance matrix
- Rips complex 
- MR grids
- MT edit distances
- experiment with anaconda?
- High dimensional simplicial complexes (generic support d > 3)
- Improve multiple input handling
- Combinatorial vector field data topology
- TTK_ENABLE_OPENMP_1, TTK_ENABLE_OPENMP_LATEST (to enable at least openmp 1 calls on Windows)
- Branch decomposition
- automatic docker build in travis

# Fixes
- fix restriction on vtu for topological simplification?
- topological simplification upon image resampling
- fix double-templating (check for VTKIDTYPE)