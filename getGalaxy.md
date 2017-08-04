# getGalaxy()
    getGalaxy(whichGalaxy, fields, simulation='Illustris-1', snapshot=135,
      fileName='tempGal',rewriteFile=1, getHalo=0)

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

**getHalo** - Instead of pulling all the data in a subhalo you can set this to 1 to get all particle data in a halo. Roughly speaking a galaxy is synonymous with a subhalo and a cluster with a halo (don't @ me) so the data may be large!

The following two parameters are discussed in more detail [here!](https://github.com/zpenoyre/illustrisAPI/wiki/Saving-to-file)

**fileName** - generally data is stored to 'tempGal.hdf5' and overwritten frequently, but you can specify a file name and it will save to there

**rewriteFile** - if this is equal to 0 then the program will try and pull data from the file specified by **fileName** rather than re-downloading. This can save time, especially for galaxies which are large or you will work on frequently, but you will only be able to access fields you originally requested

## Outputs:

A list of numpy arrays, each one containing the data for a specific field for all particles of a given type, in the order of **fields**

## Example:

Let's pull out the stellar masses, positions, velocities and gas coordinates and temperatures for particles in a galaxy at redshift z=1 (snapshot 85) in illustris 3

    #define the fields we want
    fields=[
      [4,'Masses'], # star mass (N_star values)
      [4,'Coordinates'], # star position (N_star x 3 values)
      [4,'Velocities'], # star velocity (N_star x 3 values)
      [0,'Coordinates'], # gas position (N_gas x 3 values)
      [0,'InternalEnergy'] # gas temperature, after a simple conversion (N_gas x 3 values)
    ]
    
    #get the data
    galaxyData=iApi.getGalaxy(100, fields, simulation='Illustris-3', snapshot=85)

    #split the data into seperate numpy arrays (also a good time to fix units!)
    mStar=galaxyData[0][:]
    rStar=galaxyData[1][:,:] #don't forget this is a 2d array
    vStar=galaxyData[2][:,:]
    rGas=galaxyData[3][:,:]
    uGas=galaxyData[4][:]

