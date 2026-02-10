# FOSDEM 2026 Trip Report - Sunday (HPC)

## Talk Summaries

### 1. Observability for AI Workloads on HPC: Beyond GPU Utilization Metrics
*   **Speaker(s)**: samuel desseaux
*   **Summary**: This talk addresses the limitations of traditional HPC monitoring for AI workloads (LLMs, large-scale ML training) by introducing "Cognitive SLIs." It covers model-aware metrics, GPU observability beyond utilization, and energy/cost accountability. A demo will showcase an open-source stack with Victoria Metrics, Grafana, and OpenTelemetry for PyTorch/JAX workloads.

### 2. A Brief* overview of what makes modern accelerators interesting for HPC
*   **Speaker(s)**: FelixCLC
*   **Summary**: This presentation evaluates different types of accelerators for HPC workloads, discussing when they are beneficial and when a CPU might be a better option. It also touches upon the utility of FPGAs for scientific endeavors.

### 3. Zero‑Touch HPC Nodes: NetBox, Tofu and Packer for a Self‑Configuring SLURM Cluster
*   **Speaker(s)**: Erich Birngruber, Ümit Seren, Leon Schwarzäugl
*   **Summary**: This talk presents a "zero-touch" pipeline for deploying HPC nodes, enabling a new server to go from racked to running jobs in a SLURM cluster without manual intervention. It details the use of NetBox for DCIM, Tofu/Terragrunt for provisioning OpenStack/Ironic and SLURM infrastructure, and Packer/Ansible for image-based deployment, emphasizing reproducibility and open-source tooling.

### 4. ROCm™ on TheRock(s)
*   **Speaker(s)**: Jan-Patrick Lehr
*   **Summary**: This talk discusses the evolution of AMD's ROCm™ software platform for HPC and AI, focusing on its transition to a modular, flexible SDK with domain-specific add-ons. It introduces TheRock, an open-source build system enabling component-level integration, nightly/weekly builds, and streamlined delivery, and explains the development and delivery pipeline for ROCm™.

### 5. Scaling Gmsh-based FEM on LUMI: Efficiently Handling Thousands of Partitions
*   **Speaker(s)**: Boris Martin
*   **Summary**: This presentation details the challenges and solutions in scaling Gmsh-based Finite Element Method (FEM) simulations to massively parallel HPC systems like LUMI, handling up to 30,000 MPI ranks. It covers optimizing the MSH file format, reducing data duplication, and a new API for partitioned meshes to improve efficiency for high-frequency wave simulations.

### 6. Package management in the hands of users: dream and reality
*   **Speaker(s)**: Ludovic Courtès
*   **Summary**: This talk explores the autonomy of HPC users in deploying software, examining how tools like EasyBuild, Spack, Guix, and Apptainer have influenced the situation. It highlights the Guix-HPC effort's successes and challenges in providing reproducible package management directly to users on supercomputers, including supporting rootless execution and CPU micro-architecture optimizations.

### 7. Track Energy & Emissions of User Jobs on HPC/AI Platforms using CEEMS
*   **Speaker(s)**: Mahendra Paipuri
*   **Summary**: This talk introduces the Compute Energy & Emissions Monitoring Stack (CEEMS), an open-source solution for tracking energy consumption and carbon emissions of user workloads on SLURM, Openstack, and Kubernetes platforms. CEEMS leverages Linux perf and eBPF for real-time performance monitoring and continuous profiling, supporting CPU and GPU metrics, and is built with Prometheus and Grafana.

### 8. Partly Cloudy with a Chance of Zarr: A Virtualized Approach to Zarr Stores from ECMWF's Fields Database
*   **Speaker(s)**: Tobias Kremer
*   **Summary**: This presentation introduces a virtualized Zarr store implementation for ECMWF's petabytes of meteorological data, allowing users to access GRIB data as native Zarr datasets. It leverages the MARS language to define virtual Zarr v3 stores, bridging GRIB and Zarr for dynamic, cloud-native access, and discusses architecture, performance, and integration with open-source workflows.

### 9. Developing software tools for accelerated and differentiable scientific computing using JAX
*   **Speaker(s)**: Matt Graham
*   **Summary**: This lightning talk introduces JAX, an open-source Python package for high-performance numerical computing. It highlights JAX's NumPy-style interface, its ability to dispatch computations to accelerators (GPUs, TPUs), and its support for automatic differentiation, vectorization, and JIT compilation, making it ideal for scientific computing tasks beyond machine learning. The talk also covers the Python Array API standard for portable code.

### 10. JUBE: An Environment for systematic benchmarking and scientific workflows
*   **Speaker(s)**: Thomas Breuer
*   **Summary**: This talk presents JUBE (Jülich Benchmarking Environment), a free and open-source Python-based environment for automating and systematizing scientific workflows, benchmarking, and testing in HPC. It uses a declarative configuration (XML/YAML) to generate shell scripts and job submission files, promoting reproducibility, reusability, and continuous benchmarking, with use cases including exascale supercomputer procurement and energy system modeling.

### 11. Productive Parallel Programming with Chapel and Arkouda
*   **Speaker(s)**: Jade Abraham
*   **Summary**: This talk introduces Chapel, a programming language designed for productive parallel programming that scales from laptops to supercomputers, bridging the gap between high-level productivity and low-level parallel performance. It also presents Arkouda, an exploratory data science tool built in Chapel, enabling Python programmers to perform supercomputer-scale data analysis.

### 12. Spack v1.0 and Beyond: Managing HPC Software Stacks
*   **Speaker(s)**: Harmen Stoppels
*   **Summary**: This talk provides an overview of Spack v1.0 and v1.1, a flexible multi-language package manager for HPC, Data Science, and AI. It highlights significant architectural changes and new features, including modeling compilers as first-class dependencies, the separation of the package repository, and a new jobserver-aware parallel installer for efficient resource sharing across build processes.

### 13. High Performance Jupyter Notebooks with Zasper
*   **Speaker(s)**: Prasun Anand
*   **Summary**: This talk introduces Zasper, an IDE for Jupyter notebooks built in Go, designed to significantly boost performance with up to 5x less CPU and 40x less RAM compared to traditional Jupyter environments, while remaining within the Python ecosystem.

### 14. Status update on EESSI, the European Environment for Scientific Software Installations
*   **Speaker(s)**: Helena Vela Beltran
*   **Summary**: This talk provides an update on EESSI, a project for improving scientific software distribution and deployment across HPC, cloud, and personal environments. It highlights EESSI's wide adoption, new CPU/GPU targets, expanded software ecosystem (600+ unique projects), and integration with tools like Spack and Open OnDemand, showcasing its role in managing and deploying software in real-world HPC settings.

### 15. Using OpenMP's interop for calling GPU-vendor libs with GCC
*   **Speaker(s)**: Tobias Burnus
*   **Summary**: This talk demonstrates how OpenMP's `interop` directive (OpenMP 5.2, extended in 6.0) can be used with GCC to integrate GPU-vendor optimized libraries (e.g., for FFT, BLAS/LAPACK) into OpenMP offloading code. It explains how to reduce vendor-specific code, combine OpenMP offloading with these libraries, and use features like `declare variant` with `adjust_args` and `append_args` for cleaner code.

### 16. Update on the High Performance Software Foundation (HPSF)
*   **Speaker(s)**: Xavier Delaruelle
*   **Summary**: This talk provides an update on the High Performance Software Foundation (HPSF), an organization fostering open-source, high-performance software. It covers new member projects and organizations, plans for upcoming community summits, and how HPSF supports its members and builds collaborations to advance the HPC open-source community.

### 17. Accelerating scientific code on AI hardware with Reactant.jl
*   **Speaker(s)**: Mosè Giordano, Jules Merckx
*   **Summary**: This talk introduces Reactant.jl, a free and open-source optimizing compiler framework for Julia, based on MLIR and XLA. It enables scientific models to leverage AI-driven supercomputing (tensor accelerators, AI compiler stacks) by preserving high-level semantics for aggressive optimizations and generating efficient code for various backends (CPU, GPU, TPU). A demonstration with Oceananigans.jl shows seamless retargeting to distributed TPUs for significant throughput increases.

### 18. Accelerating complex Bioinformatics AI pipelines with Kubernetes
*   **Speaker(s)**: Alessandro Pilotti
*   **Summary**: This session explores how Kubernetes can accelerate complex bioinformatics AI pipelines, specifically for fine-tuning Protein Language Models (PLMs) and Antibody Language Models (AbLMs) for SARS-CoV-2 spike protein classification. It covers best practices for sharing Nvidia GPUs (MIG, Time Slicing, MPS) within an open-source stack orchestrated by Apache Airflow, focusing on leveraging on-premise hardware infrastructure.
