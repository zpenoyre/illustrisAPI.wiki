# getGalaxy()
    getGalaxy(whichGalaxy, fields, simulation='Illustris-1', snapshot=135, fileName='tempGal',rewriteFile=1, getHalo=0)

This pulls particle data for a particular galaxy for a list of specified fields and particle types. To be more exact it downloads, opens and returns data from a hdf5 file.

## Inputs:

**whichGalaxy** - The INTEGER subhalo number (SubfindId to be exact) of the galaxy you wish to get data for.

**fields** - A LIST of fields to be returned. Can have as many entries as wanted but must be in the specified format.
For each desired field (e.g. positions of stars) you must specify a particle type and desired field. 
The particle types are labelled by the numbers 0 through 5:

0. Gas
1. Dark matter
2. Empty (don't ask)
3. Tracers (if you don't know what this means you probably can ignore it)
4. Stars
5. Black holes (bear in mind a galaxy may have none)

The fields can be found in section 1. of [this page](http://www.illustris-project.org/data/docs/specifications/).
See below for an example

**simulation** - which simulation to pull data from

**snapshot** - which snapshot (moment in time) to pull data from

**fileName** - generally data is stored to 'tempGal.hdf5' and overwritten frequently, but you can specify a file name and it will save to there

**rewriteFile** - if this is equal to 0 then the program will try and pull data from the file specified by **fileName** rather than re-downloading. This can save time, especially for galaxies which are large or you will work on frequently, but you will only be able to access fields you originally requested

**getHalo** - Instead of pulling all the data in a subhalo you can set this to 1 to get all particle data in a halo. Roughly speaking a galaxy is synonymous with a subhalo and a cluster with a halo (don't @ me) so the data may be large!

## Outputs:

A list of numpy arrays, each one containing the data for a specific field for all particles of a given type, in the order of **fields**

## Example:

To-do