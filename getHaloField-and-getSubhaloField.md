# getHaloField() and getSubhaloField()

    getHaloField(field,simulation='Illustris-1',snapshot=135,fileName='tempCat',rewriteFile=1)

and 

    getSubhaloField(field,simulation='Illustris-1',snapshot=135,fileName='tempCat',rewriteFile=1)

Returns the data from one field for every halo/subhalo in a given snapshot.

These two commands are near identical, so I'm going to detail them both here. They have the same input and output, except one deals with halos (roughly speaking 'groups/ clusters') and the other with the subhalos in those halos (the 'galaxies' in those 'groups'). See [Intro to the Data](https://github.com/zpenoyre/illustrisAPI/wiki/Intro-To-The-Data) (or [Naming Conventions](https://github.com/zpenoyre/illustrisAPI/wiki/Naming-Conventions)) for more on the data structure/ naming conventions used.

## Inputs:

**field** - A SINGLE STRING of naming the one field to be returned.

It's a quirk I'm yet to solve that you can't yet pull multiple fields at once. This means for every field you want (e.g. the half mass radius of every subhalo ('SubhaloHalfmassRad') or the total mass of all black holes in the group ('GroupBHMass')) you'll have to call the command seperately.

The fields can be found in section 2. of [this page](http://www.illustris-project.org/data/docs/specifications/).
See below for an example

**simulation** - which simulation to pull data from

**snapshot** - which snapshot (moment in time) to pull data from

The following two parameters are discussed in more detail [here!](https://github.com/zpenoyre/illustrisAPI/wiki/Saving-to-file)

**fileName** - generally data is stored to 'tempGal.hdf5' and overwritten frequently, but you can specify a file name and it will save to there

**rewriteFile** - if this is equal to 0 then the program will try and pull data from the file specified by 
**fileName** rather than re-downloading. This can save time, especially for galaxies which are large or you will work on frequently, but you will only be able to access fields you originally requested

## Outputs:

A numpy array containing the data for a specific field for all halos/subhalos

## Example:

Let's pull out the velocity dispersion of stars in every subhalo and their DM mass, and then restrict ourselves to only looking at the primary subhalo in each halo (i.e. the most massive galaxy in each group).

    # the velocity dispersion (N_sub values)
    galaxyVelDisp=iApi.getSubhaloField('SubhaloVelDisp')

    # the mass of each different particle type in a galaxy (N_sub x 6 values, see getGalaxyData for more info on particle types)
    galaxyMassType=iApi.getSubhaloField('SubhaloMassType') 

    # the subhalo number of the primary subhalo in each halo (N_halo values)
    primarySubhalos=iApi.getHaloField('GroupFirstSub') 


    #velocity dispersion of primary subhalos
    velDisp=galaxyVelDisp[primarySubhalos]

    #total dark matter mass of primary subhalos 
    mDM=galaxyMassType[primarySubhalos,1] 
    


