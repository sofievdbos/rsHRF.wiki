📖 Manual: MATLAB (standalone + SPM plugin)  
----
✏️ LAST UPDATED ON: <i>Oct 24, 2019</i><br>
based on ppt (see!!);link titles to sidepage index!! 

### Overview: <abbr title="hemodynamic response function">HRF</abbr> & Connectivity
---
--> add explanations for these + see doc!! 

1. Denoising

2. Resting-state HRF deconvolution
    * Voxel-wise
    * ROI-wise, with as input: <i>whole_brain.nii</i>
    * ROI-signal, with as input: <i>signal.mat/.txt<i>

3. Connectivity analysis (Seed to Voxels, ROI to ROI)
    * FC: Correlation
        * Pearson
        * Spearman correlation        
    * EC: Granger Causality (GC; <a href="#ref1">Wu, Liao, Stramaglia, & Marinazzo, 2013</a>)
        * Pairwise GC
        * Conditional GC
        * Partially conditioned GC 



