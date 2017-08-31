# Intro to Illustris data

Illustris is just a huge pile of numbers really. And as long as you know which numbers you want and where to find them, you're set.

This page is not an introduction to the simulation and the methods, that can be found [here](http://www.illustris-project.org/about/). Nor should this be thought of as a full reference, if you want that look [here](http://www.illustris-project.org/data/docs/specifications/) which encompasses everything I know about the data (and much more).

Instead this page is hopefully a quick and scruffy intro to most of what you need to know and understand to start using these tools and digging into the data.

## Simulations

There are a few different versions of the Illustris simulation. There are 3 different resolutions, each differing by a factor of ~10 in particle mass. Illustris-1 is the highest resolution and probably the one you'll want to analyze. Illustris-3 is the lowest and is a good option if you want smaller data sets and faster computation.

Each simulation also has a dark matter only run (i.e. no baryons or associated effects).

Finally there are the sub-boxes. These are small parts of the larger simulations for which the data was recorded more frequently. Unfortunately these don't have a halo/subhalo catalog (see below) so most of these tools will not work for them. If you want those you'll have to work with the [raw data](http://www.illustris-project.org/data/).

## Particles

The raw data from the simulation is just a bunch of particles with positions, velocities, masses etc. for a huge number of particles. "Particles" here means things like black holes (or BHs), dark matter (or DM), stars and gas.

One particle in the simulation is a long way from one particle in real life, for example each star particle represents ~1 million stars. Only super massive black holes are created and tracked. And each unit of gas is technically some irregularly shaped boxy cell (but for almost all analysis can be thought of as a point particle).

A milky way sized galaxy (in Illustris-1) probably contains around 10 thousand each of stars, DM and gas particles and one or two BHs. Particles are relatively uniform in mass, and hence a galaxy 100 times more massive (some of the most massive in the simulation) has a few million of each.

The raw data would just be a patchy sea of billions of these particles, but for these tools they've been separated into individual "galaxies" and "groups/clusters" (or subhalos and halos to be consistent with the terminology I'll use elsewhere).

Periodically the properties of all the particles in the simulation are saved to file, and this is the data we're working with. Each of these we'll call a *snapshot* and there are 136 per simulation stretching from redshift 50 to z=0 (roughly equally spaced in time).

For more information on how particle data can be accessed and used look at [getGalaxy](https://github.com/zpenoyre/illustrisAPI/wiki/getGalaxy)

## Subhalos and Halos

We want to break up this huge sea of data into meaningful and manageable chunks. The simulation data has been separated into dark matter *halos* and *subhalos*.

Halos are gravitationally bound DM structures (and their associated baryons). Subhalos are subdivisions of this structure into all the material gravitationally bound to smaller clumps. Rephrasing this as astronomical objects, a halo equates (roughly) to a group/cluster, one monolithic if patchy gravitating structure. The subhalos then equate to individual galaxies in that halo, a single tightly bound clump of stars, gas, DM and BHs.

Bulk properties can be calculated for the subhalos and halos, such as the mass of gas in a subhalo or the virial radii of a halo. These properties are stored in a separate structure, called the halo and subhalo catalogs. You can either pull out *all* the data for *one* halo/subhalo (see [here](https://github.com/zpenoyre/illustrisAPI/wiki/getHaloData-and-getSubhaloData)) OR *one* property of *all* the halos/subhalos in a snapshot (see [here](https://github.com/zpenoyre/illustrisAPI/wiki/getHaloField-and-getSubhaloField)).

Most halos tend to have one dominant central subhalo and then a bunch of satellites. The smaller halos may not host satellites and may not even have enough stars and gas to be identified as subhalos (meaning some halos may be without subhalos).

Halos are listed in (roughly) mass order. Subhalos are listed in the order of their halos, and the subhalos in a halo are again listed in (roughly) mass order. Thus halo 0 is huge, and so is subhalo 0. Subhalo 1 is smaller, 2 smaller again etc. Eventually we've gone through all the halos in subhalo 0 and the next subhalo is the most massive in subhalo 1 (which is probably huge again). The index of each halos first (most massive) subhalo is recorded in the halo catalogs. Often it's these primary/central subhalos you'll want to examine rather than the satellites.

We've said above that a subhalo and galaxy are synonomous. This is pretty much true for most applications, the only major caveat is that a subhalo is generally much larger than any disky or ellipsoid stellar structure we might call a galaxy. Thus for some applications we may want to restrict our attention to only material close to the center. A common way to do this is to find the radii that encloses half the stellar mass (which can be found in the group catalog) and restricting our analysis to data within twice that radii from the galaxy center.

## Merger trees

When halos and subhalos are found, they are done so at each snapshot independently. Thus the order of halos/subhalos in the catalog changes snapshot to snapshot. It's a tricky business but we can trace which subhalos merger and grow over time.

This allows us to track a galaxy through time, seeing it evolve. Some of this evolution will be gradual and undisturbed, and sometimes mergers with other galaxies will drastically change the properties.

It is possible to track most subhalos with these tools (see getTree) but it's not a perfect system, and doesn't include mergers. I'm working on a better solution and will hopefully add it soon!

