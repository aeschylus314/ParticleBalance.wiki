Welcome to the ParticleBalance wiki!

# Code Purpose

Post processing routine for converged EMC3-EIRENE solutions that provides particle balance information that can be used for calculating effective confinement time in the scrape off layer and fueling/exhaust ratios.

# Current Features

* Provides the total number of plasma particles in the modeled domain for each species being modeled.
* Provides the total volume source in Amps for the bulk species.

# Planned Features

* Provide total number of plasma particles in each zone of the modeling grid (confined region, SOL, PFR, etc...)
* Provide Volume Recycling source by species, by grid zone.
* Provide Neutral Particle number for each species for each zone.

# Required Packages

* Adds into the EMC3 half of EMC3-EIRENE. No other required software or packages at the moment.

# Installation Instructions

1. Add the part_bal.f90 file to /emc3/USER/
2. Add the following lines of code to post_user.f:

>     case(3141)
>          call part_bal (I2)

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
     -3141  2 0 0 !I1=-3141 calls part_bal, I2=2 means 2 species
     0 0 0 0
     END
     FIN

# Known Issues

Right now you have to manually input the number of species in the model. Will eventually fix that so it automatically writes out all species available.