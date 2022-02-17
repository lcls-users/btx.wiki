Detectors also wear a mask. No one wants to see what they look like behind those masks :)


### Masking scripts added:

*singlet.py*     
Script for pulling a single image from a multi-event .cxi and saving it into a single .h5 file.   
`./singlet.py file.cxi`     
Output: singlet.h5

*merge-masks.py*     
Multiplies 2 masks to make a third combined mask.    
`./merge-masks.py mask1.h5 mask2.h5`    
Output: merged-mask.h5

*mask-pixels.py*  
Mask individual pixels based on thresholds. Be sure to adjust upper and lower thresholds in the script to reasonable values.   
 `./mask-pixels.py single-image.h5`      
Output: pixel-mask.h5