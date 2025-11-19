# hybrid-MD-and-MC-simulations
Hybrid molecular dynamics/Monte Carlo (MD/MC) simulations for the CuZr metallic system.
We have used this method to generated the CuZr metallic glass models with an effective 
cooling rate comparable to typical experimental conditions, which has not been possible 
by other simulation strategies. 

For using this hybrid scheme, one needs to use vcsgc-enabled LAMMPS, see the link for
installation guide: https://vcsgc-lammps.materialsmodeling.org/installation.html

Instructions on the choice of simulation parameters (which affect the efficiency of the method) 
can be found at https://docs.lammps.org/fix_sgcmc.html or the reference where this method was
first applied to the prototypical metallic glass forming system CuZr: 
Zhen Zhang, Jun Ding, and Evan Ma. Shear transformations in metallic glasses without excessive 
and predefinable defects. Proc. Natl. Acad. Sci. U.S.A. 119, e2213941119 (2022).
