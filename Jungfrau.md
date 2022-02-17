### CXILZ0720
### Date: 20220204 - 20220207
### Submitted by Sabine Botha (sbotha@asu.edu)

* 20220207-cxilz0720crystFEL.geom
* 20220207-cxilz0720crystFEL.mask

Detector edges were very noisy, and the rings of dead pixels insufficiently masked. Masked both more aggressively.
Occasionally pixels recorded super negative values. Used 1000 random images from throughout the beamtime and masked individual pixels that ever recorded a value <20.

Detector geometry was optimized with CrystFEL's geoptimiser using 10,000 indexed lysozyme patterns.