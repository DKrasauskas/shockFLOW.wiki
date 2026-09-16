This entire solver is based on a Lattice Boltzman Method for representing the Navier Stokes equations,  a mesoscopic approach. Typically, in fluid simulations, models fall into three categories:

microscopic (directly simulating particles)
mesoscopic (Lattice Boltzman Methods)
macroscopic (traditional Navier Stokes solvers)

The current model utilizes an extended Lattice Boltzman technique. While the best known model in the LBM world, the D2Q9 with a BGK collision operator, is weakly compressible and capable of simulating flows up to Mach 0.3, the current implementation uses an extension -> a D2Q49 model, with entropic stabilization and collision.

Unlike in the traditional BGK D2Q9 model, where conservation equations (mass and momentum) are enforced by approximating the fluid populations via Hermite Polynomials, this implementation enforces the equilibrium moments directly (by solving a constrained entropy minimization problem). This, combined with a larger lattice stencil (D2Q49 as opposed to D2Q9), allows for the model to simulate transonic and sonic flows. 
The large increase in the computational cost, as well as the massive parallelization capability (as the streaming and collision steps are essentially local), makes the problem ideal for a GPU implementation -> leveraging the massive parallelizability of the GPU, combined with the incredible compute power in the GPUs. This allows for extremely fast sonic flow simulations, capable of achieving 1Billion Lattice updates per second (1000MLUPs). 