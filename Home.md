## Particle tracking
The code we're using is based of IDL code developed by [John Crocker](http://crocker.seas.upenn.edu/index.html) and [David Grier](http://www.physics.nyu.edu/grierlab/). [Eric Weeks](http://www.physics.emory.edu/faculty/weeks/) has developed routines for this code as well and has a [nice tutorial](http://www.physics.emory.edu/faculty/weeks//idl/tracking.html) on its use. Though the tutorial is for the IDL code, it is still worthwhile to go through. 

### Loading in the data

#### Background subtraction

### Identifying features

Features within the image (e.g., images of beads) are identified and discarded or not based on a set of attributes. The first attribute to consider is:
* masscut - first threshold for the integrated intensity of features

If features are found with an intensity greater than this they are further weeded through the parameters:
* barRg -- the maximum radius of gyration (features larger will be discarded)
* barCC -- the maximum eccentricity accepted (eccentricity of 0 is perfect circle, greater if elliptical)
* Imin -- the minimum intensity of the brightest pixel in a feature
* IdivRg -- the minimum ratio of the integrated intensity to the square of the radius of gyration
* barI -- the minimum integrated intensity

You should use the function `test` in the module `mpretrack` to fine tune these parameters. This function will take a frame of the video and identify all features. It will display that frame with green dots on top of the features that made the cut. 

You can then use the function `run` in `mpretrack` to identify the features in _all_ frames using the parameters that you found worked well in `test`. 

### Linking features

Identifying the locations of all particles in every frame is not the end. We need to then _link_ features from frame-to-frame to build tracks. This will be done with the function `trackmem` in the `trackmem` module. 

This function to link features across frames requires the following parameters:
* max_displacement -- what is the maximum displacement a particle can make between frames
* goodenough -- how long much a trajectory be for you to keep it
* memory -- how many consecutive frames can a particle be absent in 

Once you've set those parameters, you also provide the `trackmem` function with the array of features found using `mpretrack.run`. 

The data that `trackmem` returns can now be used to do science (like calculating the mean squared displacement or the probability distribution of displacements over a given time lag). But before we get into that there are a few things that may negatively impact your data that you want to be aware of. We'll consider some below. 

### Data quality

It is a good idea to understand how this particle tracking algorithm works _before_ you start collecting data. This way, you can 

### Pixel biasing

One thing to be careful of is pixel biasing. Take a look at the two trajectories shown below (one is yellow, one in red) of ~700 nm silica particles. 
<p align="center">
<img src=https://48bdd940-a-62cb3a1a-s-sites.googlegroups.com/site/mcgortylab/partcle_tracking_pixelbias_largeview.PNG>
</p>
Those tracks might look fine. But upon closer inspection...
<p align="center">
<img src=https://48bdd940-a-62cb3a1a-s-sites.googlegroups.com/site/mcgortylab/partcle_tracking_pixelbias_zoomin.PNG>
</p>
... you can see that the found position of the bead seems to jump with steps of one pixel. It seems improbable that the bead is actually making steps that are consistently one pixel. 
