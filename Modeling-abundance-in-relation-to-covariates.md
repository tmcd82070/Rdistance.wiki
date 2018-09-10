This R script is a tutorial on the "2-step" distance sampling process.  Often, the goal of a distance-sampling study is to relate abundance to other variables, e.g., a covariate describing the habitat at each survey site. `Rdistance` can provide you with site-level estimates of abundance that are corrected for imperfect detection (using `bySite=TRUE` in `abundEstim`). You can then use these estimates as the response variable in one of the many modeling frameworks available in Program R that you’re likely already familiar with (e.g., `lm`, `glm`, `lme4`, etc.).  This is what we call the "2-step" analysis. One step estimates the distance function and site-level abundance, the second step relates those abundances to covariates. 

## Important
During 2-step analyses it is important to incorporate variation in the distance function into subsequent estimates of covariate coefficients and abundances. That is, it is important to carry step 1 variation into step 2.  This is a well-feature of 2-step distance analyses and a number of methods can be used (e.g., full likelihood, Bayesian, etc.).  This R script demonstrates the bootstrap method of carrying forward variation in the distance function.    

## R script
This script is a part of the `Rdistance` workshops that we (the authors of `Rdistance`) teach on a sporadic basis. For more information on these workshops, contact the authors (tmcdonald at west-inc.com or jcarlisle at west-inc.com). 

We are in the process of making this into a nicely-formatted vignette for beginning R users. Vignettes are pre-run and show all the output, so R beginners can read the script without having to walk through the commands in R.  Until it is a vignette, you will need to download the following script, change its extension to `.R`, and step through all its commands one-by-one. (The `.txt` extension is required by GitHub on non-repository files) 

[Example_3_TwoStage.R.txt](https://github.com/tmcd82070/Rdistance/files/2367771/Example_3_TwoStage.R.txt)  

