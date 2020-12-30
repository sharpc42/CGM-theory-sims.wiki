# Understanding the Mesh

Athena++ is a mesh-based simulation code, which means that it is oriented around the environmental space itself rather than the particular stuff within it. Instead of following particles representing massive points of interest, we define units of space — 1D, 2D, or 3D as desired — as cells populating a larger mesh, and then follow physical quantities of interest uniform within a given cell. In other words, where physical reality is continuous, and along with it any spatially-dependent quantities (e.g., temperature), codes like Athena++ discretize all of that in accordance with the resolutions defined by the user in the input parameter file. Higher resolutions correspond to longer compute times, but often yield more physically accurate results.

To start, these cells do not correspond to physical space in any meaningful or consistent way. They are entirely for computational purposes, since there is distinct finiteness to computer memory conflicting with the idea of continuous spaces. You decide on a desired resolution and inputs it into the parameter text file via the parameter options “nx1,” “nx2,” and “nx3.” 

An important caveat: Athena++ requires that the minimum value be 1. In other words, since all three are available, if you wish a 2D instead of a 3D environment, you put desired values in for “nx1” and “nx2,” while leaving “nx3” at its minimum value of 1. The same applies for 1D; just do that as well for “nx2” so that “nx1” is the only one left unadjusted.

The code units for physical space are defined by passing different values for “x1min” and “x1max,” and similarly for x2 and x3, as if centered on an origin. This is reconciled with the cell spacing above by arithmetic. The range of cells along a given axis is divided by the physical space defined by the user, and that’s how much physical space there is in each cell (via code units, which we will illustrate shortly.)

If you are running in serial, that covers it. If instead you are running in parallel, you’ll need to divide the mesh up into “meshblocks.” The primary rule is that the cells per meshblock is an integer factor of the total cells that dimension for the whole mesh. For example, if the mesh is 32 cells across one dimension, then meshblocks with 16, 8, 4, or 2 cells each are acceptable, but 3 cells per block is not. You’ll find these quantities in the input parameter file under the mesh block sections versus the normal mesh sections covered above. How many times your meshblock cell-size evenly divides into that of the total mesh defines how many meshblocks you have: in turn how many are passed to your parallel processing.

# Code Units

Simulations running in virtual environments through a virtual timeline use arbitrary variables for both. This allows for the same simulation using scale-invariant physics to potentially be simultaneously interpreted as perhaps our circumgalactic medium, or as something small enough to exist within the solar system.

The essential question then for interpreting the output is in interpreting those variables consistently. We thus define “code units,” what each unit iteration of these variables — spatial, temporal, and mass — represent in terms of SI units. The idea is that these code units are characteristic of corresponding physical quantities within the environment of interest. From there, any other physical quantity of interest can have its dimensions represented in terms of these code units.

What we chose:

1. A code unit of space [L] is 1 kpc = 3.086 x 10^19 m
2. A code unit of time [T] is 1 Myr = 3.154 x 10^13 s
3. A code unit of mass [M] is 1 solar mass = 1.988 x 10^30 kg

Any physical quantity can be dimensionally reconstructed from these.

Let’s run through some examples.

* Velocity: v = x / t = [L] / [T] = kpc Myr<sup>-1</sup>

* Acceleration: a = dv/dt = [L] / [T]<sup>2</sup> = kpc Myr<sup>-2</sup> 

* Mass Density: rho = M / V = [M] / [L]<sup>-3</sup> = M_solar kpc<sup>-3</sup>

* Pressure: P = F / A = ( [M] [L] [T]<sup>-2</sup> ) / ( [L]<sup>2</sup> = [M] [L]<sup>-1</sup> [T]<sup>-2</sup> ) = M_solar kpc<sup>-1</sup> Myr<sup>-2</sup>

* Energy Density: u = E / V = ( [M] [L]<sup>2</sup> [T]<sup>-2</sup> ) / ( [L]<sup>3</sup> ) = [M] [L]<sup>-1</sup> [T]<sup>-2</sup> = M_solar kpc<sup>-1</sup> Myr<sup>-2</sup>
  * Note that these are the same dimensions as for pressure. This is often a physically useful fact; just because one is "thought of" as such doesn't mean it isn't still dimensionally equivalent to the other.

* Magnetic Field Strength: B = sqrt( 2 * P_B ) = [P]<sup>1/2</sup> = ([M] [L]<sup>-1</sup> [T]<sup>-2</sup>)<sup>1/2</sup> = [M]<sup>1/2</sup> [L]<sup>-1/2</sup> [T]<sup>-1</sup>
  * Here we have utilized the fact that magnetic pressure in a magnetohydrodynamic environment scales as the square of the magnetic field strength. This handily allows us to dodge the issue of how to otherwise express the units of Teslas or Gausses in terms of SI units, for our computational purposes at least.

**To be clear**: The idea with code units is that you just type in just the number of the quantity in question into the code, parameter file, etc., with the guarantee that it will be accurate _so long as_ you make sure it has been converted to _these_ physical dimensions.

# A Quick Word on Axes

# Boundary Conditions

# Density Profile and Perturbation

# Gravity

# Cooling Function

# Magnetic Fields