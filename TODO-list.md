# Features
- switch to asserts #274 (?)
- switch to ttkAlgorithm API (TODO: legacy triangulation shipping support by default)
- switch to generalized periodic grid support for all modules
- replace "preprocess" by "precondition"
- templatize base classes by triangulation type (avoids low level check for explicitness, see ttk-dev). marginal gain for vti (if any), about 30% for vtu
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