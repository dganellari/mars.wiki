# Introduction to MARS

Welcome to the MARS project, an innovative open-source mesh management library designed to handle N-dimensional elements (N <= 4). Developed with C++ and leveraging the power of template meta-programming, MARS provides compile-time dimensions of elements and vectors, enabling both performance optimizations and concise, reusable code.

MARS is primarily designed to facilitate Adaptive Mesh Refinement (AMR) on GPUs, utilizing Space-Filling Curves (SFC) and octree building. It offers a comprehensive suite of mesh management features, including the use of both Morton and Hilbert curves. On top of these, MARS provides finite difference and finite element features for distributed computing, including overlapping domain decomposition, Degree of Freedom (DoF) handlers, DoF maps, and sparsity patterns. All these features are performance portable with Kokkos.

## Key Features

- **Parallel Mesh Generation**: MARS supports the generation of parallel meshes, enabling efficient handling of large-scale problems.
- **Adaptive Mesh Refinement (AMR)**: Utilizing bisection algorithms, MARS provides adaptive mesh refinement capabilities.
- **Conforming Mesh Data-Structure**: MARS maintains a conforming mesh data structure, ensuring consistency and accuracy.
- **Mesh Quality Estimators**: MARS includes mesh quality estimators to evaluate the output of different mesh-refinement strategies.
- **Performance Portability**: MARS targets multi-core CPUs and GPUs using the C++ Kokkos programming model. The mesh is entirely constructed and stored on the device (GPUs), enabling further operations to be performed directly on the device, avoiding the need for host interaction.
- **Space Filling Curves Algorithms**: MARS provides performance portable space filling curves algorithms for efficient mesh management.

MARS currently supports the Longest Edge Propagation Path (LEPP) from Rivara as its performance portable, parallel, adaptive refinement-based algorithm. Mesh generation is fully supported in parallel. Future plans include the development of performance portable forest of octrees and space filling curves algorithms for adaptive mesh refinement.

Whether you're a researcher exploring N-dimensional elements, a developer working on distributed computing, or a scientist in need of a powerful mesh management tool, MARS is designed to meet your needs. We invite you to explore the capabilities of MARS and look forward to seeing what you'll create.