📅 GitHub Commit History: MATLAB (standalone + SPM plugin)  
----
Files with:

```diff
+  Additions (A)
!  Modifications (M)
-  Deletions (D)
``` 
         
### 2016: first commit to the [rsHRF GitHub repository](https://github.com/compneuro-da/rsHRF)

<details><summary><a href="" title="canon2dd rsHRF estimation method"><i>Jul 20, 2016</i> 💻📖</a></summary>
<br>

```diff
+  💻 CODE: canon2dd
``` 

<p align="justify">MATLAB code for voxel-wise resting-state HRF estimation and deconvolution<sup><a href="#1" title="wgr_rshrf_estimation_canonhrf2dd_par2.m">1</a></sup> as well as parameter retrieval<sup><a href="#2" title="wgr_get_parameters.m">2</a></sup> (RH, TTP, and FWHM) using a canonical HRF with its delay and dispersion derivatives (denoted as <b><i>canon2dd</b></i>); also including an option to upsample the time resolution and the temporal mask used to exclude pseudo point process events induced by motion artifacts. Some subfunctions of the MATLAB code are modified from the HRF Estimation Toolbox<sup><a href="#3" title="https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2">3</a></sup> (<a href="#ref1">Lindquist, Waugh, & Wager, 2007</a>).</p> 	

Files:

1. <a href="https://github.com/compneuro-da/rsHRF/commits/master/wgr_rshrf_estimation_canonhrf2dd_par2.m">📅</a> <a name="1">`wgr_rshrf_estimation_canonhrf2dd_par2.m`</a> (modified from an older version: `wgr_deconv_canonhrf_par.m`<sup><a href="#4" title="https://users.ugent.be/~dmarinaz/wgr_deconv_canonhrf_par.m">4</a></sup> with the modified `Fit_Canonical_HRF()`<sup><a href="#3" title="https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2">3</a></sup> and `CanonicalBasisSet()`<sup><a href="#3" title="https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2">3</a></sup> subfunctions; not committed to the rsHRF GitHub repository) 
2. <a href="https://github.com/compneuro-da/rsHRF/commits/master/wgr_get_parameters.m">📅</a> <a name="2">`wgr_get_parameters.m`</a> (modified from `get_parameters2.m`<sup><a href="#3" title="https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2">3</a></sup>)
3. <a name="3"><https://github.com/canlab/CanlabCore/tree/master/CanlabCore/HRF_Est_Toolbox2></a>
4. <a name="4"><https://users.ugent.be/~dmarinaz/wgr_deconv_canonhrf_par.m></a>
<br>

```diff
+  📖 DOCUMENTATION/DEMO
``` 

<p align="justify">Illustrating the pipeline for voxel-wise resting-state HRF estimation as well as parameter retrieval by means of a concise overview in Markdown<sup><a href="#5" title="README.md">5</a></sup> using <code>wgr_rshrf_estimation_canonhrf2dd_par2.m</code><sup><a href="#1" title="wgr_rshrf_estimation_canonhrf2dd_par2.m">1</a></sup> and <code>wgr_get_parameters.m</code><sup><a href="#2" title="wgr_get_parameters.m">2</a></sup> and a reference to a more detailed hands-on demo in MATLAB<sup><a href="#6" title="https://users.ugent.be/~dmarinaz/wgr_voxelwise_HRF_deconvolution_demo.m">6</a></sup> using <code>wgr_deconv_canonhrf_par.m</code><sup><a href="#4" title="https://users.ugent.be/~dmarinaz/wgr_deconv_canonhrf_par.m">4</a></sup>; the latter also illustrates the voxel-wise resting-state HRF deconvolution.</p>

Files:

5. <a href="https://github.com/compneuro-da/rsHRF/commits/master/README.md">📅</a> <a name="5">`README.md`</a> 
6. <a name="6"><https://users.ugent.be/~dmarinaz/wgr_voxelwise_HRF_deconvolution_demo.m></a> 

</details>

### 2017

<details><summary><i>Dec 16, 2016</i> 📖 <sub><sup>(reference in <code>README.md</code><sup><a href="#5" title="README.md">5</a></sup> on <i>Jan 13, 2017</i>)</sup></sub></summary>
<br>

```diff
!  📖 DOCUMENTATION/DEMO  
``` 

<p align="justify">The pipeline for voxel-wise resting-state HRF estimation as well as parameter retrieval as illustrated by means of a concise overview in Markdown<sup><a href="#5" title="README.md">5</a></sup>, along with a brief theoretical framework, is available on <a href="https://guorongwu.github.io/HRF/">https://guorongwu.github.io/HRF/</a>.</p>
<br>
</details>

<details><summary><a href="" title="reading and writing 4D NIfTI files"><i>Apr 28, 2017</i> 📖</a></summary>
<br>

```diff
+  📖 DOCUMENTATION/DEMO  
``` 

<p align="justify">An updated and expanded version<sup><a href="#7" title="demo_4d_rsHRF.m">7</a></sup> of the more detailed hands-on demo in MATLAB which 1) is able to read and write <b><i>4D NIfTI</i></b> (.nii) files and 2) uses <code>wgr_rshrf_estimation_canonhrf2dd_par2.m</code><sup><a href="#1" title="wgr_rshrf_estimation_canonhrf2dd_par2.m">1</a></sup> and <code>wgr_get_parameters.m</code><sup><a href="#2" title="wgr_get_parameters.m">2</a></sup> instead of <code>wgr_deconv_canonhrf_par.m</code><sup><a href="#4" title="https://users.ugent.be/~dmarinaz/wgr_deconv_canonhrf_par.m">4</a></sup>, is committed to GitHub. A data structure example<sup><a href="#8" title="data_structure_example.txt">8</a></sup> is committed as well.</p> 

Files:

7. <a href="https://github.com/compneuro-da/rsHRF/commits/master/demo_4D_data.m">📅</a> <a name="7">`demo_4d_rsHRF.m` <sup>M: <i>Aug 6, 2018</i> (renamed to `demo_4D_data.m`)</sup></a> 
8. <a href="https://github.com/compneuro-da/rsHRF/commits/master/data_structure_example">📅</a> <a name="8">`data_structure_example.txt` <sup>M: <i>Jun 19, 2018</i></sup></sup></a> 

</details>



                                                                          
   

                                                            