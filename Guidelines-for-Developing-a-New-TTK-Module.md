Thanks for creating a new module for TTK!

Please take a few minutes to review our guidelines below, which will hopefully ease your work.

# 1. Module structure
As documented in [TTK's companion paper](https://topology-tool-kit.github.io/stuff/ttk.pdf), each TTK module is organized in 3 layers:
  - Base layer <code>core/base/</code>: This directory contains the implementations of the core algorithms.
  - VTK layer <code>core/vtk</code>: This directory provides wrappers for the VTK API.
  - ParaView layer <code>paraview/</code>: This directory provides XML specifications for ParaView plug-ins.
We provide a set of scripts which will help you create automatically all the necessary files.
To create a blank new module, enter the following command from the top of TTK's source tree: <code>$ scripts/createTTKmodule.sh <Name, first letter in uppercase, no space. for example: HelloWorld></code>

Assuming your module name is <code>HelloWorld</code>, the above command will create the following directories:
  - <code>core/base/helloWorld</code>
  - <code>core/vtk/ttkHelloWorld</code>
  - <code>paraview/HelloWorld</code>
  - <code>standalone/HelloWorld</code>

The last directory (<code>standalone/HelloWorld</code>) contains 2 standalone programs using your new module (one in command line, the other one with a basic VTK-based GUI). If you do not wish to provide/maintain these standalone programs, simply remove the directory <code>standalone/HelloWorld</code>.

At this point, if you build and install TTK, your new module should be readily available and executable in ParaView.

If you wish to delete a module (for instance the above <code>HelloWorld</code> example), enter the following command: <code>$ scripts/deleteTTKmodule.sh HelloWorld</code>

You can also create a new module by cloning an already-existing module (which is particularly useful to copy a specific configuration of the VTK layer, in terms of inputs and outputs):
<code>scripts/cloneTTKmodule.sh <SourceTTKmodule> <DestinationTTKmodule></code>

If you created your module with the <code>createTTKmodule.sh</code> script, you can start to adjust the module to your needs by typically updating the input and output specification at the VTK/ParaView layers. For this, follow the <code>TODO</code> comments, in increasing order, from the file <code>core/vtk/ttkHelloWorld/ttkHelloWorld.h</code>. Note that modifications made to the VTK layer will probably have to be reported to the ParaView and standalone components.

Once you have adjusted the inputs and outputs of your TTK module, you can proceed with the implementation of the core algorithm in the base layer. For this, follow the <code>TODO</code> comments, in increasing order, from the file <code>core/base/helloWorld/HelloWorld.h</code>. Note that this file contains many other comments providing useful recommendations (in particular regarding interactions with TTK's internal triangulation data structure).

Note that by default, new modules will use TTK's internal triangulation data structure for efficient mesh traversals. Please review this [class documentation](https://topology-tool-kit.github.io/doc/html/classttk_1_1Triangulation.html) before using it, as it uses an original pre-conditioning mechanism.

Now, before diving in the implementation of your module, we invite you to read carefully the following recommendations.

# 2. Implementation recommendations
  - Base layer: 
    - The base TTK classes (implementing the core of your module) should be implemented as **templatized functors** (as initially declared with the above scripts). This means that your base class should **not** store data. It should only be passed a pointer to an input buffer to read, and a pointer to an output buffer to fill. It is recommend to templatize the core functions of your class to be generic to the type of data considered on the input and the output (float, double, char, etc., as initially declared with the above scripts).
    - By default (as initially declared with the above scripts), each TTK base class inherits from the [<code>ttk::Debug</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Debug.html), which holds some information about:
      - the current debug level (<code>debugLevel_</code>, setup by the calling program with the function <code>setDebugLevel()</code>)
      - the current thread number (<code>threadNumber_</code>, setup by the calling program with the function <code>setThreadNumber()</code>, default value: number of cores on the system).
      - a pointer to the calling wrapper (used by the VTK layer)
    - To print some messages on the standard outputs, **please do not use std::cout or std::cerr**. Please use the <code>dMsg()</code> function of your TTK class instead (see the [doxygen documentation of the <code>ttk::Debug</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Debug.html))
    - TTK provides a number of general-purpose classes that may make your life easier in the development of the base classes of your module:
      - To measure time in your code, please use the [<code>ttk::Timer</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Timer.html).
      - To perform some geometrical computation (dot products, cross products, barycentric coordinates, etc), please checkout the doxygen documentation of the [<code>ttk::Geometry</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Geometry.html). It is likely that what you need is already implemented there. If it is not, this class is the right place to implement new, low-level, geometry related functions.
      - The [<code>ttk::CommandLineParser</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1CommandLineParser.html) provides a full featured command line parser (used by the standalone components of your module).
      - Several other classes from the base layer can be useful for the development of your own module (see for instance: [<code>ttk::Dijkstra</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Dijkstra.html), [<code>ttk::DimensionReduction</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1DimensionReduction.html), [<code>ttk::Laplacian</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1Laplacian.html), [<code>ttk::UnionFind</code> class](https://topology-tool-kit.github.io/doc/html/classttk_1_1UnionFind.html)). Please have a quick look at the list of available classes before implementing a new algorithm your module may need. Note that if your module needs a specific functionality, it may be useful to implement it as a separate base layer class (for instance the <code>ttk::HarmonicField</code> class uses the <code>ttk::Laplacian</code> class, which uses itself the <code>ttk::Geometry</code> class). 
      - If you use an already-existing base layer class B in the base class A of your own module, please update A's <code>CMakeLists.txt</code> file accordingly to make sure that it links against B (see for instance [<code>core/base/scalarFieldCriticalPoints/CMakeLists.txt</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/scalarFieldCriticalPoints/CMakeLists.txt), where the class <code>ttk::ScalarFieldCriticalPoints</code> links against the <code>ttk::UnionFind</code> class in addition to the default <code>ttk::Triangulation</code> one).
    - We recommend to use OpenMP as soon as possible. Please wrap any OpenMP call around <code>#ifdef TTK_ENABLE_OPENMP</code> and <code>#endif</code> statements.
    - At the beginning of each function, wrap the check of the validity of its parameters around <code>#ifdef TTK_ENABLE_KAMIKAZE</code> and <code>#endif</code> statements (see [<code>core/base/blank/Blank.h</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/blank/Blank.h) for an example). When built in KAMIKAZE mode, TTK will skip these sanity checks for faster performances.
    - Function prototypes in the base layer are based on the following conventions:
      - Functions return an error code (0 if success).
      - Inputs are passed as function arguments with const references (const pointers if not possible otherwise).
      - Outputs are passed as function arguments with references (pointers if not possible otherwise).
  - Third-party dependencies:
    - Third-party dependencies **should be handled at the base layer**. 
    - If a third-party dependency is not found, **your module should still build and run**. At run time, an error message can be reported about the missing dependency.
    - To add a third-party dependency in your code, follow the example of the inclusion of ZLIB:
      - Add the necessary <code>find_package</code> instructions in [<code>core/CMakeLists.txt</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/CMakeLists.txt) and position a CMake option <code>TTK_ENABLE_\<NAME OF YOUR DEPENDENCY\></code> with a description
      - Add a status message regarding the presence of your third-party library in [<code>functions.cmake</code>](https://github.com/topology-tool-kit/ttk/blob/master/functions.cmake)
      - Add the necessary compile instructions in [<code>core/functions.cmake</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/functions.cmake)
      - Add the necessary compile instructions in [<code>core/base/functions.cmake</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/functions.cmake)
      - Add the necessary dependency handling instructions in 
[<code>core/base/TTKBaseConfig.cmake.in</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/TTKBaseConfig.cmake.in)
      - In your base class, protect the usage of the calls to the third-party library (with <code>TTK_ENABLE_\<NAME OF YOUR DEPENDENCY\></code>) and return an error message if it has not been installed. See the files [<code>core/base/topologicalCompression/TopologicalCompression.h</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/topologicalCompression/TopologicalCompression.h) and [<code>core/base/topologicalCompression/TopologicalCompression.cpp</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/topologicalCompression/TopologicalCompression.cpp) for an example (applied to ZLIB, see <code>TTK_ENABLE_ZLIB</code>).
  - **TODO** VTK layer:
    - pointer to VTK documentation 
    - by default shallowcopy, deepcopy only for data which needs to be modified (smoother version of an input field)
    - GetVoidPointer
    - SetVoidPointer
  - **TODO** ParaView layer: make sure to assign your module to the right category.

  - **TODO** General recommendations:
    - **Never** use <code>new</code> (or related functions, such as VTK's <code>::New()</code>).
    - Use performance profilers (perf+hotspot, 1 thread, with CMAKE_CXX_FLAGS="--ggdb -fno-omit-frame-pointer") and memory leak trackers (heaptrack)

# 3. Documentation
  - TTK uses [Doxygen](http://www.doxygen.nl/) to generate online documentations.
  - Please provide a general documentation for each class you write.
  - Within each class, please provide a documentation for each function. See the [<code>ttk::Triangulation</code> class](https://github.com/topology-tool-kit/ttk/blob/master/core/base/triangulation/Triangulation.h) for an example.
# 4. Authorship and references
  - To track down original authorship directly from the source, please add your name and email address (with the <code>\author</code> Doxygen command) at the beginning of your header files (see for instance [<code>core/base/blank/Blank.h</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/blank/Blank.h))
  - If your work implements a specific research paper, please mention that:
    - in your header files, with a Doxygen paragraph called "Related publication". See [<code>core/base/topologicalSimplification/TopologicalSimplification.h</code>](https://github.com/topology-tool-kit/ttk/blob/master/core/base/topologicalSimplification/TopologicalSimplification.h) for an example.
    - in the online help of the ParaView layer of your module. See [<code>paraview/TopologicalSimplification/TopologicalSimplification.xml</code>](https://github.com/topology-tool-kit/ttk/blob/master/paraview/TopologicalSimplification/TopologicalSimplification.xml) for an example.


