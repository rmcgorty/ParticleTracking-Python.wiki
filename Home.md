## Particle tracking
The code we're using is based of IDL code developed by [John Crocker](http://crocker.seas.upenn.edu/index.html) and [David Grier](http://www.physics.nyu.edu/grierlab/). [Eric Weeks](http://www.physics.emory.edu/faculty/weeks/) has developed routines for this code as well and has a [nice tutorial](http://www.physics.emory.edu/faculty/weeks//idl/tracking.html) on its use. Though the tutorial is for the IDL code, it is still worthwhile to go through. 

### Loading in the data

#### Background subtraction

### Identifying features

Features within the image (e.g., images of beads) are identified and discarded or not based on a set of attributes. The first attribute to consider is:
* masscut - first threshold for the integrated intensity of features

If features are found with an intensity greater than this they are further weeded through the parameters:
* barRg -- the maximum radius of gyration (features larger will be discarded)
* barCC -- eccentricity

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
