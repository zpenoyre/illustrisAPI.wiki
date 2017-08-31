# Naming conventions

The Illustris data struggles a little in having multiple names for the same things.

I've tried my best not to add to the confusion, but here are a few quick caveats:

## Halos and subhalos

In the most basic terms you can take *subhalo* to mean a galaxy and *halo* to mean a group/cluster of galaxies. These are hopefully the ONLY terms I use to refer to these objects (though synonyms proliferate throughout the literature!).

*Subhalos* (sometimes called subgroups)

 These are self-gravitating objects which, if massive enough host a central aglomeration of stars (i.e. what we might blazenly call a galaxy), whilst extending out significantly further and hosting significant amounts of dark matter and circumgalactic gas.


*Halos* (sometimes called groups)

 Larger self gravitating objects, containing many subhalos (ideally one for each galaxy and satellite galaxy).

Most halos will have numerous subhalos, but even if not any significantly sized galaxy should be in it's own subhalo (itself in a larger halo). I.e. if you want a galaxy, look for a subhalo!

## Field names

As far as possible I've used exactly the same field names as one [this page](http://www.illustris-project.org/data/docs/specifications/#sec1b) and I recommend you use that for reference.

Where I've had to make up names I've tried to keep them as close as possible to these.

## Particle types

The different types of particles in Illustris are numbered

0. Gas
1. Dark matter
2. Empty (don't ask)
3. Tracers (if you don't know what this means you probably can ignore it)
4. Stars
5. Black holes (bear in mind a galaxy may have none)

This is particularly relevant for pulling particle data (i.e. getGalaxy) and anywhere masses are returned (often an array with 6 values, one for each mass type) 