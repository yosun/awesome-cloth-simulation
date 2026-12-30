# Awesome Cloth Simulation

A current curated list of research, software, datasets, and learning resources on cloth simulation. Started in December 2026.

For papers from 2025 and 2026, dates prefixed with "arXiv" are the dates of the first arXiv submission. Entries within the research sections generally run from older to newer.

## Contents

- [Foundational Papers and Methods](#foundational-papers-and-methods)
- [Collision and Contact](#collision-and-contact)
- [Adaptive Meshes and Wrinkles](#adaptive-meshes-and-wrinkles)
- [Differentiable and Inverse Simulation](#differentiable-and-inverse-simulation)
- [Neural Cloth Solvers](#neural-cloth-solvers)
- [Garments and Sewing Patterns](#garments-and-sewing-patterns)
- [Fabric Measurement and Drape](#fabric-measurement-and-drape)
- [Open-Source Engines](#open-source-engines)
- [Browser Tools and Demos](#browser-tools-and-demos)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Courses and Tutorials](#courses-and-tutorials)
- [Related Lists](#related-lists)

## Foundational Papers and Methods

- [Elastically Deformable Models](https://doi.org/10.1145/37402.37427) (Terzopoulos et al.; 1987) - Early graphics model of deformable objects based on elasticity theory.
- [Dressing Animated Synthetic Actors with Complex Deformable Clothes](https://doi.org/10.1145/142920.134017) (Carignan et al.; 1992) - Simulates deformable clothing on animated synthetic characters.
- [Deformation Constraints in a Mass-Spring Model to Describe Rigid Cloth Behaviour](https://graphicsinterface.org/proceedings/gi1995/gi1995-17/) (Provot; Graphics Interface 1995) - Corrects excessive deformation in a mass-spring cloth model to represent stiff fabric.
- [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) (Baraff and Witkin; SIGGRAPH 1998) - Uses implicit integration to take large time steps in cloth simulation.
- [Stable but Responsive Cloth](https://doi.org/10.1145/566570.566624) (Choi and Ko; 2002) - Improves the stability of cloth simulation while retaining responsive motion.
- [Discrete Shells](https://multires.caltech.edu/pubs/DS-CDROM/) (Grinspun et al.; SCA 2003) - Defines bending energies for triangular meshes with curved rest configurations.
- [Position Based Dynamics](https://matthias-research.github.io/pages/publications/posBasedDyn.pdf) (Müller et al.; VRIPHYS 2006) - Simulates deformable objects by directly adjusting positions to satisfy constraints.
- [Simulating Knitted Cloth at the Yarn Level](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html) (Kaldor et al.; SIGGRAPH 2008) - Simulates knitted fabric as interacting individual yarns.
- [Projective Dynamics: Fusing Constraint Projections for Fast Simulation](https://doi.org/10.1145/2601097.2601116) (Bouaziz et al.; SIGGRAPH 2014) - Alternates local constraint projections and a global solve for fast implicit simulation.
- [A Chebyshev Semi-Iterative Approach for Accelerating Projective and Position-Based Dynamics](https://doi.org/10.1145/2816795.2818063) (Wang; 2015) - Accelerates convergence of projective and position-based dynamics with Chebyshev iterations.
- [XPBD: Position-Based Simulation of Compliant Constrained Dynamics](https://www.physicsbasedanimation.com/2016/09/13/xpbd-position-based-simulation-of-compliant-constrained-dynamics/) (Macklin et al.; 2016) - Adds compliance to position-based dynamics and relates constraint solving to elastic energies.
- [Small Steps in Physics Simulation](https://mmacklin.com/smallsteps.pdf) (Macklin et al.; 2019) - Shows the benefit of using several small substeps with one constraint iteration each.
- [Homogenized Yarn-Level Cloth](https://doi.org/10.1145/3386569.3392412) (Sperl et al.; 2020) - Fits continuum models to the behavior of yarn-level cloth simulations.
- [A Finite Element Formulation of Baraff‐Witkin Cloth](https://doi.org/10.1111/cgf.14111) (Kim; 2020) - Reformulates the Baraff-Witkin cloth model with membrane and bending finite elements.
- [P-Cloth: Interactive Complex Cloth Simulation on Multi-GPU Systems](https://arxiv.org/abs/2008.00409) (Li et al.; 2020) - Distributes implicit cloth simulation across multiple GPUs.
- [Multi-Layer Thick Shells](https://doi.org/10.1145/3588432.3591489) (Chen et al.; 2023) - Models thick fabric structures with multiple coupled shell layers.
- [Vertex Block Descent](https://arxiv.org/abs/2403.06321) (Chen et al.; 2024) - Solves implicit dynamics with parallel vertex-level block coordinate descent.
- [MGPBD: A Multigrid Accelerated Global XPBD Solver](https://arxiv.org/abs/2505.13390) (Li et al.; arXiv 2025-05-19) - Uses multigrid to accelerate XPBD for high-resolution and stiff simulations.
- [Efficient B-Spline Finite Elements for Cloth Simulation](https://arxiv.org/abs/2506.18867) (Meng et al.; arXiv 2025-06-23) - Simulates cloth with quadratic B-spline finite elements. [Code](https://github.com/Simulation-Intelligence/BS-Cloth)
- [High-performance CPU Cloth Simulation Using Domain-decomposed Projective Dynamics](https://wanghmin.github.io/publication/lu-2025-hpc/) (Lu et al.; SIGGRAPH 2025) - Parallelizes local and global projective dynamics steps across garment domains.
- [Real-Time Cloth Simulation Using WebGPU: Evaluating Limits of High-Resolution](https://arxiv.org/abs/2507.11794) (Sung et al.; arXiv 2025-07-15) - Evaluates the performance limits of high-resolution cloth simulation with WebGPU.
- [Towards Generalized Position-Based Dynamics](https://arxiv.org/abs/2511.23131) (Chaudhary et al.; arXiv 2025-11-28) - Extends position-based dynamics beyond linearly compliant constraints, including data-driven cloth models.
- [Interactive Yarn-level Knitwear with Nested Douglas-Rachford Splitting](https://wanghmin.github.io/publication/yuan-2026-iyk/) (Yuan et al.; SIGGRAPH 2026) - Splits yarn mechanics and contact into subproblems for interactive GPU simulation of knitwear.
- [Realistic Composite Fabrics](https://arxiv.org/abs/2612.25751) (Lu et al.; arXiv 2026-12-16) - Couples fabric shells with a material point method for fillers in quilts, pillows, and down coats.

## Collision and Contact

- [Robust Treatment of Collisions, Contact and Friction for Cloth Animation](https://graphics.stanford.edu/papers/cloth-sig02/cloth.pdf) (Bridson et al.; SIGGRAPH 2002) - Handles cloth collisions, contact, and friction while accounting for cloth thickness.
- [Robust Treatment of Simultaneous Collisions](https://doi.org/10.1145/1399504.1360622) (Harmon et al.; 2008) - Resolves simultaneous collisions among deformable surfaces.
- [Robust High-Resolution Cloth Using Parallelism, History-Based Collisions, and Accurate Friction](https://doi.org/10.1109/tvcg.2008.79) (Selle et al.; 2009) - Combines parallel collision processing, collision history, and friction for high-resolution cloth.
- [Fast and Exact Continuous Collision Detection with Bernstein Sign Classification](https://doi.org/10.1145/2661229.2661237) (Tang et al.; 2014) - Detects continuous collisions using Bernstein sign classification.
- [An Implicit Frictional Contact Solver for Adaptive Cloth Simulation](https://doi.org/10.1145/3197517.3201308) (Li et al.; 2018) - Solves frictional contact implicitly for adaptively remeshed cloth. [Argus](https://github.com/lijieumn/argus-distribution)
- [Implicit Untangling: A Robust Solution for Modeling Layered Clothing](https://doi.org/10.1145/3306346.3323010) (Buffet et al.; SIGGRAPH 2019) - Removes existing intersections to simulate layered clothing.
- [Incremental Potential Contact: Intersection- and Inversion-free, Large-Deformation Dynamics](https://ipc-sim.github.io/) (Li et al.; SIGGRAPH 2020) - Prevents intersections and inversions during time stepping with a barrier-based contact formulation.
- [A Safe and Fast Repulsion Method for GPU-based Cloth Self Collisions](https://doi.org/10.1145/3430025) (Wu et al.; 2020) - Uses GPU repulsion forces to handle cloth self-collisions.
- [Codimensional Incremental Potential Contact](https://arxiv.org/abs/2012.04457) (Li et al.; 2020) - Extends incremental potential contact to cloth, rods, and other codimensional objects. [Code](https://github.com/ipc-sim/Codim-IPC)
- [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://arxiv.org/abs/2403.19272) (Lan et al.; 2024) - Uses non-distance barriers and subspace reuse for intersection-free GPU cloth simulation.
- [An Efficient Multilevel Preconditioned Nonlinear Conjugate Gradient Method for Incremental Potential Contact](https://arxiv.org/abs/2604.19892) (Zhang et al.; arXiv 2026-04-21) - Accelerates incremental potential contact with multilevel preconditioning as contact sets change.
- [Explicit Frictional Contact Modeling in Neural Garment Simulation](https://arxiv.org/abs/2610.33492) (Truong et al.; arXiv 2026-10-24) - Applies an explicit Coulomb friction correction after a neural garment prediction.
- [EPIC: Robust Self-Intersection Handling via Early Prevention in Neural Cloth Simulation](https://arxiv.org/abs/2612.16189) (Wang et al.; arXiv 2026-12-10; revised 2026-12-18) - Reduces self-intersections in neural cloth simulation by correcting shallow crossings early.

## Adaptive Meshes and Wrinkles

- [Simulation of Clothing with Folds and Wrinkles](https://graphics.stanford.edu/papers/cloth2003/) (Bridson et al.; SCA 2003) - Presents time integration and bending methods for simulating folds and wrinkles in clothing.
- [Adaptive Anisotropic Remeshing for Cloth Simulation](https://doi.org/10.1145/2366145.2366171) (Narain et al.; 2012) - Refines and coarsens cloth meshes anisotropically to capture folds and wrinkles.
- [Folding and Crumpling Adaptive Sheets](https://doi.org/10.1145/2461912.2462010) (Narain et al.; 2013) - Simulates folding and crumpling of thin sheets using adaptive meshes.
- [Real-Time Dynamic Wrinkling of Coarse Animated Cloth](https://doi.org/10.1145/2786784.2786789) (Gillette et al.; SCA 2015) - Adds dynamic wrinkles to coarse animated cloth in real time.
- [GPU-Based Simulation of Cloth Wrinkles at Submillimeter Levels](https://doi.org/10.1145/3450626.3459787) (Wang; 2021) - Simulates fine cloth wrinkles on the GPU at submillimeter resolution.
- [Neural Garment Dynamic Super-Resolution](https://arxiv.org/abs/2412.06285) (Zhang et al.; 2024) - Learns to add fine, temporally evolving wrinkle detail to low-resolution garment simulations.
- [Cloth Animation with Time-dependent Persistent Wrinkles](https://arxiv.org/abs/2502.13491) (Gong et al.; arXiv 2025-02-19) - Models wrinkles that persist and change over time.
- [Physics-inspired Estimation of Optimal Cloth Mesh Resolution](https://wanghmin.github.io/publication/zhang-2025-pie/) (Zhang et al.; SIGGRAPH 2025) - Estimates cloth mesh resolution from material stiffness and boundary conditions before simulation.
- [Self-supervised Garment Dynamics with Persistent Wrinkles](https://arxiv.org/abs/2606.25065) (Yang et al.; arXiv 2026-06-23) - Trains a self-supervised neural garment simulator that models persistent wrinkles.
- [Variational r-Adaptive Cloth Simulation](https://arxiv.org/abs/2608.17833) (Wen et al.; arXiv 2026-08-18) - Redistributes cloth vertices during simulation and on static surfaces with frictional contact.
- [Learnable Persistent Wrinkle Formation in Cloth Simulation](https://arxiv.org/abs/2609.13707) (Gong et al.; arXiv 2026-09-12) - Combines differentiable elasto-plastic simulation with Fabric-101, a dataset of more than 101 fabrics.

## Differentiable and Inverse Simulation

- [Differentiable Cloth Simulation for Inverse Problems](https://gamma.umd.edu/researchdirections/virtualtryon/differentiablecloth) (Liang et al.; NeurIPS 2019) - Differentiates cloth dynamics, contacts, and self-collisions for optimization and learning. [Code](https://github.com/williamljb/DifferentiableCloth)
- [DiffPD: Differentiable Projective Dynamics](https://arxiv.org/abs/2101.05917) (Du et al.; 2021) - Computes derivatives through projective dynamics simulations.
- [DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact](https://arxiv.org/abs/2106.05306) (Li et al.; 2021) - Differentiable cloth simulation that includes dry frictional contact. [Code](https://github.com/omegaiota/DiffCloth)
- [Fine-Grained Differentiable Physics: A Yarn-Level Model for Fabrics](https://arxiv.org/abs/2202.00504) (Gong et al.; 2022) - Differentiable yarn-level model of fabrics and yarn interactions.
- [Unphased Wrinkles: Estimating Cloth Elasticity Parameters Using a Frequency-Based Loss](https://arxiv.org/abs/2212.08790) (Larionov et al.; 2022) - Estimates cloth elasticity parameters from captured fabric using a frequency-based loss.
- [DiffXPBD: Differentiable Position-Based Simulation of Compliant Constraint Dynamics](https://arxiv.org/abs/2301.01396) (Stuyck et al.; 2023) - Derives analytical derivatives for XPBD simulations.
- [Inverse Garment and Pattern Modeling with a Differentiable Simulator](https://arxiv.org/abs/2403.06841) (Yu et al.; 2024) - Recovers a garment and its sewing pattern from a draped garment using differentiable simulation.
- [Thin-Shell Object Manipulations With Differentiable Physics Simulations](https://arxiv.org/abs/2404.00451) (Wang et al.; 2024) - Differentiable thin-shell simulation platform for robotic manipulation.
- [SpringTime: Learning Simulatable Models of Cloth with Spatially-varying Constitutive Properties](https://arxiv.org/abs/2507.21288) (Chen et al.; arXiv 2025-07-28) - Learns cloth models with spatially varying material properties from motion observations.
- [SAFT: Shape and Appearance of Fabrics from Template via Differentiable Physical Simulations from Monocular Video](https://arxiv.org/abs/2509.08828) (Stotko et al.; arXiv 2025-09-10) - Recovers fabric shape and appearance from monocular video using differentiable physical simulation.

## Neural Cloth Solvers

- [Learning-Based Animation of Clothing for Virtual Try-On](https://arxiv.org/abs/1903.07190) (Santesteban et al.; 2019) - Learns clothing animation for virtual try-on from simulated garments.
- [TailorNet: Predicting Clothing in 3D as a Function of Human Pose, Shape and Garment Style](https://arxiv.org/abs/2003.04583) (Patel et al.; 2020) - Predicts 3D clothing deformation from body pose, body shape, and garment style.
- [Learning Mesh-Based Simulation with Graph Networks](https://arxiv.org/abs/2010.03409) (Pfaff et al.; 2020) - MeshGraphNets learns the dynamics of mesh-based physical systems, including cloth.
- [PBNS: Physically Based Neural Simulator for Unsupervised Garment Pose Space Deformation](https://arxiv.org/abs/2012.11310) (Bertiche et al.; 2020) - Learns garment pose-space deformations for rigged clothing without supervised simulation data. [Code](https://github.com/hbertiche/PBNS)
- [SNUG: Self-Supervised Neural Dynamic Garments](https://arxiv.org/abs/2204.02219) (Santesteban et al.; 2022) - Self-supervised neural model for dynamic garments. [Code](https://github.com/isantesteban/snug)
- [HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics](https://arxiv.org/abs/2212.07242) (Grigorev et al.; 2022) - Predicts clothing dynamics across garments and body shapes with hierarchical graph networks. [Code](https://github.com/Dolorousrtur/HOOD)
- [Neural Cloth Simulation](https://arxiv.org/abs/2212.11220) (Bertiche et al.; 2022) - Learns cloth dynamics without supervision using physically based training objectives. [Code](https://github.com/hbertiche/NeuralClothSim)
- [GAPS: Geometry-Aware, Physics-Based, Self-Supervised Neural Garment Draping](https://arxiv.org/abs/2312.01490) (Chen et al.; 2023) - Self-supervised neural draping of garments. [Code](https://github.com/simonhfls/gaps)
- [ContourCraft: Learning to Resolve Intersections in Neural Multi-Garment Simulations](https://arxiv.org/abs/2405.09522) (Grigorev et al.; 2024) - Resolves intersections in neural simulations of multiple garments. [Code](https://github.com/Dolorousrtur/ContourCraft)
- [SENC: Handling Self-collision in Neural Cloth Simulation](https://arxiv.org/abs/2407.12479) (Liao et al.; 2024) - Trains a self-supervised neural cloth simulator with a loss for self-collision.
- [Neural Garment Dynamics via Manifold-Aware Transformers](https://arxiv.org/abs/2407.06101) (Li et al.; 2024) - Uses a mesh-agnostic representation and manifold-aware transformers for garment dynamics.
- [FNOPT: Resolution-Agnostic, Self-Supervised Cloth Simulation using Meta-Optimization with Fourier Neural Operators](https://arxiv.org/abs/2512.05762) (Chen et al.; arXiv 2025-12-05) - Learns a resolution-agnostic cloth optimizer based on Fourier neural operators.
- [CloDS: Visual-Only Unsupervised Cloth Dynamics Learning in Unknown Conditions](https://arxiv.org/abs/2602.01844) (Zhan et al.; arXiv 2026-02-02) - Learns cloth dynamics from multi-view visual observations without supervision.
- [PhysDrape: Learning Explicit Forces and Collision Constraints for Physically Realistic Garment Draping](https://arxiv.org/abs/2602.08020) (Chen et al.; arXiv 2026-02-08) - Hybrid neural-physical draping method combining learned displacements with forces and collision constraints.
- [UNIC: Neural Garment Deformation Field for Real-time Clothed Character Animation](https://arxiv.org/abs/2603.25580) (Zhao et al.; arXiv 2026-03-26) - Animates avatar garments in real time from motion sequences using a neural deformation field.
- [HyperBones: Realtime Bone-driven Neural Garment Simulation with Hypernetwork Conditioning](https://arxiv.org/abs/2605.20460) (Srivastava et al.; arXiv 2026-05-19) - Real-time reduced-space neural garment simulator with separate coarse and fine components.
- [ClothTransformer: Unified Latent-Space Transformers for Scalable Cloth Simulation](https://arxiv.org/abs/2605.27852) (Zhang et al.; arXiv 2026-05-27) - Models cloth dynamics as autoregressive sequence prediction in a latent space.
- [AnyGarment: Physics-Grounded Dynamics for Arbitrary 3D Garments via UV Diffusion Transformers](https://arxiv.org/abs/2609.18510) (Dumoulin et al.; arXiv 2026-09-16) - Uses UV-space diffusion transformers to model dynamics of different 3D garments.
- [Continuous-Time Cloth Dynamics with Physics-Informed Neural ODEs](https://arxiv.org/abs/2610.14342) (Ru et al.; arXiv 2026-10-09) - Models continuous-time cloth dynamics with a physics-informed neural ordinary differential equation.
- [Pose-based Neural Clothing for Animated Characters](https://arxiv.org/abs/2611.18253) (Heidenreich et al.; arXiv 2026-11-13) - Learns pose-based neural deformation of clothing for animated characters.
- [Neural Deformable Optimizer (NeDO)](https://arxiv.org/abs/2612.31513) (Zhou et al.; arXiv 2026-11-18) - Learned iterative solver for cloth and deformable bodies that interleaves penetration truncation with learned updates. [Code](https://github.com/zhojyu/nedo)
- [TriDO: Learning Neural Deformable Optimizers in Seconds](https://arxiv.org/abs/2612.45087) (Huang and Liu; arXiv 2026-12-28) - Separately encodes current gradients, past gradients, and past updates to learn deformable-mesh solver steps. [Code](https://github.com/MetaCircleAI/TriDO)

## Garments and Sewing Patterns

- [Sensitive Couture for Interactive Garment Modeling and Editing](https://doi.org/10.1145/1964921.1964985) (Umetani et al.; 2011) - Interactive garment modeling and editing with sensitivity analysis.
- [Parsing Sewing Patterns Into 3D Garments](https://doi.org/10.1145/2461912.2461975) (Berthouzoz et al.; 2013) - Converts sewing pattern images into 3D garments.
- [Physics-Driven Pattern Adjustment for Direct 3D Garment Editing](https://doi.org/10.1145/2897824.2925896) (Bartle et al.; 2016) - Adjusts 2D sewing patterns in response to direct edits of a 3D garment.
- [ClothCap: Seamless 4D Clothing Capture and Retargeting](https://doi.org/10.1145/3072959.3073711) (Pons-Moll et al.; 2017) - Captures clothing from performance data and retargets it.
- [NeuralTailor: Reconstructing Sewing Pattern Structures from 3D Point Clouds of Garments](https://arxiv.org/abs/2201.13063) (Korosteleva et al.; 2022) - Reconstructs sewing patterns from 3D garment point clouds.
- [Computational Pattern Making from 3D Garment Models](https://arxiv.org/abs/2202.10272) (Pietroni et al.; 2022) - Computes sewing patterns for fabrication from 3D garment models.
- [GarmentCode: Programming Parametric Sewing Patterns](https://arxiv.org/abs/2306.03642) (Korosteleva et al.; 2023) - Programming framework for parametric sewing patterns. [Code](https://github.com/maria-korosteleva/GarmentCode)
- [DressCode: Autoregressively Sewing and Generating Garments from Text Guidance](https://arxiv.org/abs/2401.16465) (He et al.; 2024) - Generates sewn garments autoregressively from text.
- [Automatic Digital Garment Initialization from Sewing Patterns](https://wanghmin.github.io/publication/liu-2024-adg/) (Liu et al.; SIGGRAPH 2024) - Initializes garment pieces around a body from sewing patterns.
- [ChatGarment: Garment Estimation, Generation and Editing via Large Language Models](https://arxiv.org/abs/2412.17811) (Bian et al.; 2024) - Estimates, generates, and edits garments using large language models.
- [Intersection-free Garment Retargeting](https://github.com/Huangzizhou/cloth-fit) (SIGGRAPH 2025) - Reference implementation for retargeting garments without intersections.
- [Progressive Outfit Assembly and Instantaneous Pose Transfer](https://wanghmin.github.io/publication/guo-2025-poa/) (Guo et al.; SIGGRAPH Asia 2025) - Assembles multilayer outfits without intersections and transfers them to new poses.
- [Image2Garment: Simulation-ready Garment Generation from a Single Image](https://arxiv.org/abs/2601.09658) (Can et al.; arXiv 2026-01-14) - Predicts sewing patterns and physical fabric parameters from a single image.
- [ReWeaver: Towards Simulation-Ready and Topology-Accurate Garment Reconstruction](https://arxiv.org/abs/2601.16672) (Li et al.; arXiv 2026-01-23) - Reconstructs 3D garments and sewing patterns from sparse multi-view images.
- [InverseDraping: Recovering Sewing Patterns from 3D Garment Surfaces via BoxMesh Bridging](https://arxiv.org/abs/2604.02764) (Jin et al.; arXiv 2026-04-03) - Recovers parametric sewing patterns from draped 3D garments.
- [PatternGSL: A Structured Specification Language for Template-Free and Simulation-Ready 3D Garments](https://arxiv.org/abs/2606.24564) (Li et al.; arXiv 2026-06-23) - Specification language for generating simulation-ready garments without templates.
- [Inverse Garment Design with Visual Agents](https://arxiv.org/abs/2610.15582) (Jiang et al.; arXiv 2026-10-11) - Recovers sewing patterns through visual-agent planning and refinement with physical simulation.
- [Towards Automatic Digital Garment Assembly](https://arxiv.org/abs/2610.20651) (Rodriguez; arXiv 2026-10-12) - Automates seam prediction and panel placement from 2D vector patterns.
- [Multi-Part Sewing Pattern Generation from Garment Images for Practical Garment Fabrication](https://arxiv.org/abs/2612.24894) (Suzuki et al.; arXiv 2026-12-15) - Generates multiple types of sewing pattern components from a garment image.

## Fabric Measurement and Drape

- [Data-Driven Elastic Models for Cloth: Modeling and Measurement](https://doi.org/10.1145/2010324.1964966) (Wang et al.; 2011) - Measures cloth samples and fits data-driven elastic models.
- [Data‐Driven Estimation of Cloth Simulation Models](https://doi.org/10.1111/j.1467-8659.2012.03031.x) (Miguel et al.; 2012) - Estimates cloth simulation models from captured data.
- [Modeling and Estimation of Internal Friction in Cloth](https://doi.org/10.1145/2508363.2508389) (Miguel et al.; 2013) - Models and estimates internal friction in cloth.
- [Modeling and Data-Driven Parameter Estimation for Woven Fabrics](https://doi.org/10.1145/3099564.3099577) (Clyde et al.; SCA 2017) - Models woven fabrics and estimates their parameters from data.
- [Learning-Based Bending Stiffness Parameter Estimation by a Drape Tester](https://doi.org/10.1145/3550454.3555464) (Feng et al.; 2022) - Estimates bending stiffness from drape tester measurements using machine learning. [Code](https://github.com/DrapeTester/ClothDrapeTester)
- [How Will It Drape Like? Capturing Fabric Mechanics from Depth Images](https://arxiv.org/abs/2304.06704) (Rodriguez-Pardo et al.; 2023) - Estimates fabric mechanical parameters from depth-camera captures.
- [Estimating Cloth Elasticity Parameters From Homogenized Yarn-Level Models](https://arxiv.org/abs/2401.15169) (Zhang et al.; 2024) - Estimates cloth elasticity parameters using homogenized yarn-level models.
- [A Comparative Study of Garment Draping Techniques](https://arxiv.org/abs/2405.11056) (Achar et al.; 2024) - Compares garment draping techniques used in fashion design, virtual try-on, and animation.
- [Can Real-to-Sim Approaches Capture Dynamic Fabric Behavior for Robotic Fabric Manipulation?](https://arxiv.org/abs/2503.16310) (Ru et al.; arXiv 2025-03-20) - Evaluates real-to-sim methods for estimating fabric parameters for robotic manipulation.

## Open-Source Engines

- [ARCSim](https://github.com/zhou13/arcsim) - Copy of the ARCSim adaptive cloth simulator, which refines and coarsens triangle meshes.
- [Argus](https://github.com/lijieumn/argus-distribution) - Adaptive cloth simulator with implicit frictional contact.
- [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) - Reusable barrier, distance, and continuous collision detection functions for adding IPC to a simulator.
- [Codimensional IPC](https://github.com/ipc-sim/Codim-IPC) - Reference implementation of codimensional incremental potential contact.
- [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) - Library for position-based simulation of deformable objects, including cloth.
- [Blender Cloth](https://docs.blender.org/manual/en/latest/physics/cloth/index.html) - Documentation for the cloth simulator built into Blender.
- [NvCloth](https://github.com/NVIDIAGameWorks/NvCloth) - Low-level cloth solver for real-time interactive applications.
- [XRTailor](https://github.com/openxrlab/xrtailor) - GPU-accelerated cloth simulation engine for large-scale data generation.
- [Velvet](https://github.com/vitalight/Velvet) - CUDA-accelerated cloth simulator based on XPBD.
- [Newton](https://github.com/newton-physics/newton) - GPU physics engine built on NVIDIA Warp, with VBD, XPBD, and Style3D solvers that support cloth.
- [Genesis World](https://github.com/Genesis-Embodied-AI/genesis-world) - Multi-physics platform with position-based and IPC cloth simulation examples.
- [EOL-Cloth](https://github.com/sueda/eol-cloth) (2018) - Implementation of Eulerian-on-Lagrangian cloth simulation.
- [libWetCloth](https://github.com/raymondyfei/libwetcloth) - Simulates liquids interacting with wet cloth or yarns.
- [Physika](https://github.com/voyager-so/physika/blob/main/docs/cloth.md) (Cloth added in version 0.4, December 2026) - Bakes cloth in Blender or as a standalone program, with sewing and presets for cotton, denim, silk, and jersey.

## Browser Tools and Demos

- [Three.js Ammo.js Softbody Cloth Demo](https://threejs.org/examples/physics_ammo_cloth.html) - Browser example of soft-body cloth using the Ammo.js port of Bullet.
- [three.js WebGPU Compute Cloth](https://threejs.org/examples/webgpu_compute_cloth.html) - three.js example simulating cloth with WebGPU compute.
- [three-simplecloth](https://github.com/bandinopla/three-simplecloth) - Lightweight three.js module that adds approximate cloth motion to skinned meshes.
- [Clothlike](https://clothlike.com) - Browser tool for draping and sewing garments in 3D and drafting patterns from photos.
- [Objects of Craft](https://vercel-nedo.vercel.app) - Interactive WebGPU cloth showcase by Vercel, powered by NeDO.
- [Humanoit](https://humanoit.dev/) - Open-source 3D character editor with pattern-based garments; its cloth simulation runs through a companion application.
- [three-drape](https://github.com/serdarozturk/three-drape) (Featured on Codrops 2026-12-18) - WebGPU port of NeDO for dressing animated Three.js characters. [Demo](https://three-drape.pages.dev/)
- [ThreadFit](https://github.com/ycwdjb599-hub/ThreadFit) (Featured on Codrops 2026-12-20) - Browser cloth simulation in C++ and WebAssembly with fabric cutting, multilayer clothing, and wind.

## Datasets and Benchmarks

- [CLOTH3D: Clothed 3D Humans](https://arxiv.org/abs/1912.02792) (Bertiche et al.; 2019) - Synthetic dataset of clothed 3D humans generated by simulating garments on animated bodies.
- [Simulated Garment Dataset for Virtual Try-On](https://github.com/isantesteban/vto-dataset) - Simulated garment sequences used for learning-based clothing animation and collision handling.
- [CAPE](https://cape.is.tue.mpg.de/) (2020) - Captures of clothed people, released with a generative model for dressing 3D bodies.
- [SoftGym: Benchmarking Deep Reinforcement Learning for Deformable Object Manipulation](https://arxiv.org/abs/2011.07215) (Lin et al.; 2020) - Deformable-object manipulation benchmark with cloth, rope, and fluid tasks. [Code](https://github.com/Xingyu-Lin/softgym)
- [Datasets of 3D Garments with Sewing Patterns](https://github.com/maria-korosteleva/Garment-Pattern-Generator) (2021) - Generator and synthetic dataset pairing sewing patterns with 3D garments.
- [CLOTH4D](https://github.com/AemikaChow/CLOTH4D) - Dataset of clothed human sequences for 4D reconstruction.
- [4D-DRESS: A 4D Dataset of Real-world Human Clothing with Semantic Annotations](https://arxiv.org/abs/2404.18630) (Wang et al.; 2024) - Dataset of real human clothing in motion with semantic annotations.
- [GarmentCodeData: A Dataset of 3D Made-to-Measure Garments With Sewing Patterns](https://arxiv.org/abs/2405.17609) (Korosteleva et al.; 2024) - Dataset of made-to-measure 3D garments with corresponding sewing patterns.
- [GarmentLab](https://github.com/GarmentLab/GarmentLab) - Isaac Sim-based simulation environment and benchmark for robotic garment manipulation.
- [Real Garment Benchmark (RGBench): A Comprehensive Benchmark for Robotic Garment Manipulation featuring a High-Fidelity Scalable Simulator](https://arxiv.org/abs/2511.06434) (Hu et al.; arXiv 2025-11-09) - Robotic garment manipulation benchmark with garment meshes and a scalable simulator.
- [FabricBench: A Standardized Policy Benchmark for Bimanual Fabric Manipulation with a Contact-Driven Deformable Simulator](https://arxiv.org/abs/2611.31577) (Hu et al.; arXiv 2026-11-23) - Benchmark for bimanual fabric manipulation using a contact-driven deformable simulator.
- [Physika Benchmarks](https://github.com/voyager-so/physika/blob/main/docs/benchmarks.md) (Cloth results from December 2026) - Physika's own comparison against Blender across 61 cloth scenes, including checks for collisions and stretching.

## Courses and Tutorials

- [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/) (Witkin and Baraff; 1997) - Introductory SIGGRAPH course notes on particles, dynamics, and numerical integration.
- [University of Freiburg: Cloth Simulation](https://cg.informatik.uni-freiburg.de/course_notes/sim_03_cloth1.pdf) - Lecture slides introducing cloth simulation.
- [Matt's Webcorner: Cloth](https://graphics.stanford.edu/~mdfisher/cloth.html) - Overview comparing cloth simulation approaches by equations, integration, collisions, and rendering.
- [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) - Short tutorials with browser demos on position-based methods and other physics simulation techniques.
- [Texas A&M CSCE 489: Cloth Simulation](https://people.engr.tamu.edu/sueda/courses/CSCE489/2021F/assignments/A5/index.html) - Programming assignment implementing linearly implicit Euler and penalty collisions for cloth.
- [CSC417/CSC2549: Physics-based Animation](https://github.com/dilevin/CSC417-physics-based-animation) - University course on physics-based animation.
- [Physics-Based Animation](https://www.physicsbasedanimation.com/) - News, papers, books, and resources on physical simulation for computer graphics.

## Related Lists

- [Awesome 3D Garments](https://github.com/Shanthika/Awesome-3D-Garments) - Research on 3D garment digitization, reconstruction, and simulation.
- [Awesome Deformable Object Simulation and Manipulation for Embodied AI](https://github.com/codeofwhite/awesome-deformable-embodied-ai) - Simulators and benchmarks for robotic manipulation of cloth, rope, and soft bodies.
- [coreqode/awesome-cloth-simulation](https://github.com/coreqode/awesome-cloth-simulation) - Earlier collection of cloth simulation papers and implementations.
- [dragonbook/awesome-cloth](https://github.com/dragonbook/awesome-cloth) - Earlier collection on cloth modeling, rendering, and simulation.

Sources were checked against the linked papers, author pages, project pages, and repositories when this list was started.
