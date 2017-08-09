# getTree
## WORK IN PROGRESS

Ideally, eventually, I'll have tools ready for you to track the whole merger history of any galaxy at any time. That's not where this function is yet.

That's not to say it's not useful, it's just not finished. For a specific subhalo it returns where and when to find the main progenitor at earlier times. It does not go forward in time however, so it's most useful used on z=0 (snapshot=135) subhalos.

    iApi.getTree(whichSubhalo, simulation='Illustris-1', snapshot=135)

## Inputs

**whichSubhalo** - the INTEGER subhalo number of the galaxy you want to track

**snapshot** - INTEGER snapshot number. It will only return the history previous to this snapshot number (higher redshift) so chances are you'll want to leave this as 135

**simulation** - which simulation to draw from

## Outputs

2 numpy arrays, the first is the snapshot numbers of earlier progenitors and the second is the subhalo number. With these two pieces of information it should be possible to analyse the galaxy through time.

The merger tree may not be complete (make it all the way back in time), it may skip some snapshots and currently there's no way to get data about merging galaxies. All work in progress

## Example

    #returns the tree for subhalo 100
    snapNum,subhaloNum=getTree(100)

