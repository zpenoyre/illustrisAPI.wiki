# getHaloField() and getSubhaloField()

    getHaloField(field,simulation='Illustris-1',snapshot=135,fileName='tempCat',rewriteFile=1)

and 

   getSubhaloField(field,simulation='Illustris-1',snapshot=135,fileName='tempCat',rewriteFile=1)

These two commands are near identical, so I'm going to detail them both here. They have the same input and output, except one deals with halos (roughly speaking 'clusters') and the other with the subhalos in those halos (the 'galaxies' in those 'clusters')

## Inputs:

**field** - A SINGLE STRING of naming the one field to be returned.

It's a quirk I'm yet to solve that you can't yet pull multiple fields at once. This means for every field you want (e.g. the half mass radius of every subhalo ('SubhaloHalfmassRad') or the total mass of all black holes in the group ('GroupBHMass')) you'll have to call them command.

The fields can be found in section 2. of [this page](http://www.illustris-project.org/data/docs/specifications/).
See below for an example

**simulation** - which simulation to pull data from

**snapshot** - which snapshot (moment in time) to pull data from


**rewriteFile** - if this is equal to 0 then the program will try and pull data from the file specified by 
**fileName** rather than re-downloading. This can save time, especially for galaxies which are large or you will work on frequently, but you will only be able to access fields you originally requested

There's a separate example showing the use of saving to a file HERE (except I haven't written it yet)

## Outputs:

A numpy array, each one containing the data for a specific field for all halos/subhalos

## Example:

Let's pull out the velocity dispersion of stars in every subhalo and their DM mass, and then restrict ourselves to only looking at the primary subhalo in each halo (i.e. the most massive galaxy in each group)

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


