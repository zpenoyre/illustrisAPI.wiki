# Saving raw data to file

All of the commands in this package that download a significant amount of data ([getGalaxy](https://github.com/zpenoyre/illustrisAPI/wiki/getGalaxy) and [getHalo/SubhaloField](https://github.com/zpenoyre/illustrisAPI/wiki/getHaloField-and-getSubhaloField)) have the option of saving the downloaded data to a specified file.

A lot of users probably won't need this, but there's two good reasons you might:
1. Working offline - saving to a file allows you to re-read from that file (using exactly the same commands) without needing to access the internet
2. Working with a small subset of data often - if you know you'll be wanting to load up the same galaxies (or same parts of the halo/subhalo catalogs) often you might want to save them somewhere. Then you can access them quickly without redownloading the whole thing.

Normally the data (which is stored in hdf5 files) is saved as 'tempGal.hdf5' or 'tempCat.hdf5'. However you can change this by setting the optional parameter **fileName** to a path of your choice.

Then, once it's saved there, you can access that data with exactly the same functions, setting **rewriteFile** = 0 (i.e. telling the function not to redownload and overwrite the data).

Be warned, that file only contains the fields you already requested. If you decide you want different data (particularly relevant for getGalaxyData() ) you'll have to redownload from online.

## An example

Let's say I know I'm going to want the masses of all subhalos, as well as their positions, between redshift z=1 (snapshot 85) and z=0 (snapshot 135). I could save them in a directory '~/Users/Zephyr/Data/IllustrisCatalogs/' using:

    for snapNum in np.arange(85,136):
      iApi.getSubhaloField('SubhaloMassType',snapshot=snapNum,
        fileName='~/Users/Zephyr/Data/IllustrisCatalogs/SubhaloMassType.'+str(snapNum) ) # the '.hdf5' is added automatically
      iApi.getSubhaloField('SubhaloPos',snapshot=snapNum,
        fileName='~/Users/Zephyr/Data/IllustrisCatalogs/SubhaloPos.'+str(snapNum) )

Now the data's all saved in those files, and if I want the data for a particular snapshot, say 100, i can use:

    masses=iApi.getSubhaloField('SubhaloMassType',snapshot=100,rewriteFile=0,
             fileName='~/Users/Zephyr/Data/IllustrisCatalogs/SubhaloMassType.100' )
    positions=iApi.getSubhaloField('SubhaloMassType',snapshot=100,rewriteFile=0,
                fileName='~/Users/Zephyr/Data/IllustrisCatalogs/SubhaloPos.100' )
      
And voila, instant access to that data, without needing to reconnect to the internet, and because I only downloaded the fields I care about the files are manageably sized!
