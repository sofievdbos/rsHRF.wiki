📅 **GitHub Commit History: MATLAB (standalone + SPM plugin)**   

***

Files with:

```diff
+  Additions 
``` 
```diff
!  Modifications
``` 
```diff
-  Deletions
``` 
         
***

**2016**: First commit to the [rsHRF GitHub repository](https://github.com/compneuro-da/rsHRF)

***

<details><summary> <i>Jul 20, 2016</i> </summary>

<details><summary>

```diff
+  CODE: canon2dd
``` 
 
</summary>

MATLAB code for voxel-wise resting-state HRF estimation and deconvolution<sup>[1](#1)</sup> as well as parameter retrieval<sup>[2](#2)</sup> (RH, TTP, and FWHM) using a canonical HRF with its delay and dispersion derivatives (denoted as __*canon2dd*__); also including an option to upsample the time resolution and the temporal mask used to exclude pseudo point process events induced by motion artifacts. Some subfunctions of the MATLAB code are modified from the HRF Estimation Toolbox<sup>[3](#3)</sup> ([Lindquist, Waugh, & Wager, 2007](#ref1)). 	
   
1. <a name="1">```wgr_rshrf_estimation_canonhrf2dd_par2.m```</a> (modified from an older version: ```wgr_deconv_canonhrf_par.m```<sup>[4](#4)</sup> with the modified ```Fit_Canonical_HRF()```<sup>[3](#3)</sup> and ```CanonicalBasisSet()```<sup>[3](#3)</sup> subfunctions; not committed to the rsHRF GitHub repository)
2. <a name="2">```wgr_get_parameters.m```</a> (modified from ```get_parameters2.m```<sup>[3](#3)</sup>)
3. <a name="3"><https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2></a>
4. <a name="4"><https://users.ugent.be/~dmarinaz/wgr_deconv_canonhrf_par.m></a>

</details>

<details><summary>

```diff
+  DOCUMENTATION  
``` 
</summary>

Illustrating the pipeline for voxel-wise resting-state HRF estimation as well as parameter retrieval by means of a concise overview in Markdown<sup>[5](#5)</sup> using ```wgr_rshrf_estimation_canonhrf2dd_par2.m```<sup>[1](#1)</sup> and ```wgr_get_parameters.m```<sup>[2](#2)</sup> and a reference to a more detailed hands-on demo in MATLAB<sup>[6](#6)</sup> using ```wgr_deconv_canonhrf_par.m```<sup>[4](#4)</sup>; the latter also illustrates the voxel-wise resting-state HRF deconvolution. 

5. <a name="5">```README.md```</a> 
6. <a name="6"><https://users.ugent.be/~dmarinaz/wgr_voxelwise_HRF_deconvolution_demo.m></a> 

</details>
</details>

***

**2017**

***

<details><summary> <i>Dec 16, 2016</i> with a reference in ```README.md``` on <i>Jan 13, 2017</i> </summary>

```diff
!  DOCUMENTATION:
``` 	
The pipeline for voxel-wise resting-state HRF estimation as well as parameter retrieval as illustrated by means of a concise overview in Markdown<sup>[5](#5)</sup>, along with a brief theoretical framework, is available [here](https://guorongwu.github.io/HRF/). 

</details>

*Apr 28, 2017*

```diff
+  DOCUMENTATION: 4D NIfTI
``` 	
An updated<sup>[7a](#7a)</sup> and expanded<sup>[7b](#7b)</sup> version of the more detailed hands-on demo in MATLAB is committed to GitHub, along with a data structure example<sup>[8](#8)</sup>. 

7. demo_4d_rsHRF.m <sup>M: Aug 6, 2018: renamed to demo_4D_data.m</sup>
   a. <a name="7a">using [1] and [2] instead of [4]</a> 
   b. <a name="7b">reading and writing 4D NIfTI (.nii) files</a>

8. <a name="8">data_structure_example.txt <sup>M: Jun 19, 2018</sup></a>  





                                                                          
   

                                                            