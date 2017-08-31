# Installing

This package was written in python (3, but should work in 2, let me know if you hit issues!) and installation should hopefully be pretty simple.

It requires a few packages, install via anaconda or whatever the kids are using these days:
- numpy
- requests
- h5py
- scipy (technically optional but recommended, used to compute times from redshifts in [getSimData](https://github.com/zpenoyre/illustrisAPI/wiki/getSimData-and-getSnapData), set getRedshifts=0 if not installed)
- matplotlib (completely optional, used in the example ipython notebook)
- ipython (again completely optional, only for the example ipython notebook)

As for installing this package, just clone or download it from github and update your PYTHONPATH. See this [article](http://www.bdnyc.org/2012/09/editing-pythonpath-to-import-modules/) and the comments for help if needed.

The routines all return numpy arrays and/or dictionaries, which hopefully are simple enough objects that even if you do not want to work in python you could open and save in a format ready to use in your language of choice.

# Other requirements

- API key: The lovely people who made the Illustris simulation want to know who's using their data. That means you need to register with them [here](http://www.illustris-project.org/data/) and get an API key.

This key will tell the server who you are and that you have permission to access the data. You can either feed your key to the package each session, using

      import iApi
      iApi.headers['api-key']='SOMELONGALPHANUMERICSTRING'

or permanently edit line 7 of iApi.py

      headers = {"api-key":"SOMELONGALPHANUMERICSTRING"}

- Internet and memory: Whilst the point of this package is to limit the data you need to download and store you may still find yourself doing some sizable downloads (of order a few hundred MB, though I'm sure you could go over that if you're really ambitious).

As such you'll want a good internet connection, with reasonable download speeds and pretty stable. That said, being the awful millennial I am I mostly wrote it on coffee shop wifi, so the bar is not very high.

Data is generally stored in temporary files ('tempGal.hdf5', 'tempCat.hdf5' and 'tempTree.hdf5') but depending on the circumstance you may also want to store the data somewhere for quick offline access (see [saving to file](https://github.com/zpenoyre/illustrisAPI/wiki/Saving-to-file) for details).

# Troubleshooting

This is a new package, trying to do something rather novel with big data, and as such there are likely a plethora of bugs and quirks. I'm happy to help anyone trying to use it, feel free to get in touch with questions and bug reports by email (zpenoyre@astro.columbia.edu).

One known issue you'll likely see occasionally is a 'Truncated end of file' message when trying to use getGalaxy or getHalo/SubhaloField. This is the package trying to open a file that didn't finish downloading successfully. It tends to happen with big files and I believe it occurs if the download is interrupted (and thus depends on the reliability of the internet connection). If it happens your best options are: find better internet, find smaller downloads or just keep trying (surprisingly effective with a bit of patience). It's a problem we're trying to fix but don't have a solution yet.