Due to a restriction in the Nipype interface, which wraps the segmentation of tissues using SPM functions, a "new" MatLab file was created based on running SPM Segment in the MatLab GUI.
Basically, this "new" segmentation procedure allows **_multiple modalities_** (T1 and Flair image) to be used instead of just a single T1 image per ID. This makes for greater accuracy in calculating the GM, WM and CSF tissues. More accurate tissues in this case should then provide better binary masks for skull-stripping.

The number of gaussians were initially chosen to be the default values which are discussed in the SPM manual ([http://www.fil.ion.ucl.ac.uk/spm/doc/manual.pdf#page=43](http://www.fil.ion.ucl.ac.uk/spm/doc/manual.pdf#page=43)). 
The CSF gaussian was reduced to 1 since the CSF segmentation tended to find too much tissue which was not recognizeable as the brain.

As a consequence of this limitation with Nipype, this MatLab script had to be called through the Terminal which then forced the workflow to be divided into multiple pieces. Pieces which should be possible to unify through another script.