Welcome to the CompAstro-Project-Danny wiki!

# Goal
The primary objective of this code is to model and visualize the kinematic behaviors of stars within a galaxy of three components: the stellar disk, central bulge, and dark matter halo. These components are modeled with a Miyamoto-Nagai disk, Hernquist bulge, and Navarro-Frenk-White dark matter halo.


# Code Architecture
The code is separated into 3 primary modules and then a test file:

**potentials.py:** Contains the mathematical definitions of each component, specifically their gravitational potentials and corresponding derivatives to find acceleration. A 'total_potential' wrapper superimposes the disk, bulge, and halo into one unified gravitational field.

**integrators.py:** Contains the logic for the 4th-Order Runge-Kutta (RK4) solver, which steps the state vector forward in time while conserving system energy to see how stellar orbits evolve.

**main.py:** The primary execution script, which handles user input/output, initializes the environment, loops the RK4 integrator over 50,000 steps, and manages plotting with 'Matplotlib'.

**test.py:** Contains a testing suite, mainly for potentials.py.


# Usage/Inputs
When executing 'main.py', the user will first be prompted to input their desired parameters for the simulated galaxy in the following units:

### **Units:**


**Mass:** Solar Masses


**Distance/Length:** Kiloparsecs (kpc)


**Time:** Megayears (Myr)

Each of the following variables takes one of these three units (except initial velocity):

### **Parameters:**


**Disk:** Requires total mass 'M', scale length 'a', and scale height 'b'


**Bulge:* Requires total mass 'M' and scale radius 'c'


**Halo:** Required total mass 'M' and scale radius 'r_s'



The user must then provide initial conditions, those being:


*Starting position on the galactic plane (kpc)


*Initial tangential velocity (km/s)

Note that the code will automatically complete the conversion from km/s to kpc/Myr


# Outputs
The simulation produces two forms of output:

### Visual Outputs

**Stellar Orbit (x-y plane):** A 2D spatial plot tracking the star's movement through the galaxy. A stable orbit will typically form a continuous ring.

**Energy Conservation Error:** A logarithmic plot tracking the change in energy over time (|dE| / E_0). A stable, physically accurate run should have an error margin well below 10^-4.

### Text Outputs

**Data Export (.txt)**
Data Table: A data table showing the first 1000 rows of values for the given simulation.


# Testing
This project includes an automated testing file ('test.py') that validates the math within 'potentials.py'.

Three tests are performed:


**Miyamoto-Nagai:** Evaluates the disk potential and acceleration at x = 8 kpc and compares the output with expected values.


**Hernquist:** Evaluates the bulge potential and acceleration within the galaxy's core (x = 1 kpc) and compares the output with expected values.


**NFW Halo:** Evaluates the dark matter halo potential and acceleration (x = 16 kpc) and compares the output with expected values (partially to ensure infinity or null values are not returned).

At the end, a plot of potentials for each component will be shown (potential energy vs. distance). A stable simulation should exhibit curves remaining below y = 0 (phi is 0 at infinity and becomes more negative as one moves deeper into the well, which shows an attractive force. If a curve is positive, that would imply an anti-gravity situation.) All three curves should show an asymptotic decay to 0 without discontinuities, with the NFW halo dominating at larger radii and the Hernquist bulge exhibiting a steep gradient near x = 0, flattening out at larger distances.


# Extensibility
The 'total_potential' wrapper allows for easy modification or extension of individual components of the existing code. New gravitational components can be added, and any predetermined environmental variables can be changed easily.

To extend the code:
First, define a new function in 'potentials.py' that returns an 'evaluate(x, y, z)' and 'acceleration(x, y, z)' dictionary.
Second, initialize the new component in 'main.py' and pass it into the `total_potential([disk_pot, bulge_pot, halo_pot, **NEW_POTENTIAL**])` array. The RK4 integrator will automatically adapt to these changes without requiring modifications to the integrator's logic itself.

'test.py' can also be modified and run with different default values, which will automatically verify the math within the suite itself and output a plot for review.