# getHaloData() and getSubhaloData()

    getHaloData(whichHalo, simulation='Illustris-1', snapshot=135)

and 
  
    getSubhaloData(whichSubhalo, simulation='Illustris-1', snapshot=135, addTree=0)

Returns all the data from all fields in the halo/subhalo catalog for a single halo/subhalo.

These two commands are effectively identical. They have the same input and output, except one deals with halos (roughly speaking 'groups/ clusters') and the other with the subhalos in those halos (the 'galaxies' in those 'groups'). See [Intro to the Data](https://github.com/zpenoyre/illustrisAPI/wiki/Intro-To-The-Data) (or [Naming Conventions](https://github.com/zpenoyre/illustrisAPI/wiki/Naming-Conventions)) for more on the data structure/ naming conventions used.

## Inputs

**whichHalo/whichSubhalo** - The INTEGER halo/subhalo number of the galaxy you wish to get data for

**simulation** - which simulation to pull data from

**snapshot** - which snapshot (moment in time) to pull data from

(**addTree** - soon to be deprecated, but can be used to get the main progenitors of this subhalo in earlier snapshots. A separate, better functioning getTree() command should be coming soon)

## Outputs

A dictionary of data, with an entry for each field (with field names from section 2. of [this page](http://www.illustris-project.org/data/docs/specifications/) )
