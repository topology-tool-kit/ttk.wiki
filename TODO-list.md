# Features
- various state files (multi-scale mapper, mfeat, topological compression?)
- periodic grid support for all modules (fix segfault if unstructured grid)
- experimental branch: docker paraview57 build from sources
- Rips complex 
- MR grids
- experiment processLowerStar
- MDS embedding from distance matrix
- MT edit distances
- ttkHelloWorld/HelloWorld as an experimental replacement of ttkBlank/Blank:
  - -> ttkAlgorithm -> vtkAlgorithm, ttk::Wrapper
  - ttkAlgorithm: class implementation of all macros
  - from a user's perspective: RequestData, getTriangulation, ShallowCopy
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