Welcome to the ParticleBalance wiki!

# Code Purpose

Post processing routine for converged EMC3-EIRENE solutions that provides particle balance information that can be used for calculating effective confinement time in the scrape off layer and fueling/exhaust ratios.

# Current Features

* Provides the total number of plasma particles, recycling flux, and effective confinement time in the modeled domain by grid zone.

# Planned Features

* Provide particles/flux/tau_p by species.
* Provide Neutral Particle number for each species for each zone.

# Required Packages

* Adds into the EMC3 half of EMC3-EIRENE. No other required software or packages at the moment.

# Installation Instructions

1. Add the part_bal.f90 file to /emc3/USER/
2. Add the following lines of code to post_user.f:

>     case(3141)
>          call part_bal (I2, I3)

3. Add a reference to part_bal.f90 and part_bal.o in the emc3 make file in /emc3/COMP/ . Don't forget that you'll need to add a reference to part_bal.o in "# additional elements" in "MD3 = " too.
4. Recompile emc3.
5. Celebrate.

# Use Instructions

part_bal runs as a Post Processing routine in emc3-eirene. Once you have a converged solution, you'll have to run one more iteration of emc3_eirene with the following control block in your input.ctr file:

     * Program control                                              
     1    63410               ! Global iteration, RANSET
     * here begin *
     * SUB. ITER  TRANSPORT 
     1     1                 ! interations, calculations included
     POST_PROCESSING
     -3141  1 3 0 !I1=-3141 calls part_bal, I2=2 means 2 species
     0 0 0 0
     END
     FIN

The "3" in the first input line is the number of zones in your modeled domain. For example, a lower single null configuration has 3 zones, labeled 0, 1, and 2. The code will provide outputs with the same naming convention as FLARE produces grids, but don't use the last zone # (ie. 2 for LSN, 5 for DDN, etc...), instead use the total zone # (3 for LSN, 6 for DDN, 18 for 3 toroidal zones of DDN, etc....)

# Known Issues

Right now you have to manually input the number of species in the model. Will eventually fix that so it automatically writes out all species available.