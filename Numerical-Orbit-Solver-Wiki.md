```markdown
Welcome to the CompAstro-Project-Danny wiki!

1. Goal
The primary objective of this code is to model and visualize the kinematic behaviors of stars within a galaxy of three components: the stellar disk, central bulge, and dark matter halo. These components are modeled with a Miyamoto-Nagai disk, Hernquist bulge, and Navarro-Frenk-White dark matter halo.

2. Code Architecture
The code is separated into 3 primary modules and then a test file:

**potentials.py:** Contains the mathematical definitions of each component, specifically their gravitational potentials and corresponding derivatives to find acceleration. A 'total_potential' wrapper superimposes the disk, bulge, and halo into one unified gravitational field.

**integrators.py:** Contains the logic for the 4th-Order Runge-Kutta (RK4) solver, which steps the state vector forward in time while conserving system energy to see how stellar orbits evolve.

**main.py:** The primary execution script, which handles user input/output, initializes the environment, loops the RK4 integrator over 50,000 steps, and manages plotting with Matplotlib.

3. Usage/Inputs
When executing main.py, the user will first be prompted to input their desired parameters for the simulated galaxy in the following units:

**Units:**
**Mass:** Solar Masses
**Distance/Length:** Kiloparsecs (kpc)
**Time:** Megayears (Myr)

Each of the following variables takes one of these units:

**Parameters:**
Disk: Requires total mass 'M', scale length 'a', and scale height 'b'
Bulge: Requires total mass 'M' and scale radius 'c'
Halo: Required total mass 'M' and scale radius 'r_s'

The user must then provide initial conditions, those being:
Starting position on the galactic plane (kpc)
Initial tangential velocity (km/s)

Note that the code will automatically complete the conversion from km/s to kpc/Myr

4. Outputs
The simulation produces two forms of output:

###Visual outputs

**Stellar Orbit (x-y plane):** A 2D spatial plot tracking the star's movement through the galaxy. A stable orbit will typically form a continuous ring.
**Energy Conservation Error:** A logarithmic plot tracking the change in energy over time (|dE| / E_0). A stable, physically accurate run should have an error margin well below 10^-4.

###Data Export (.txt)
add stuff