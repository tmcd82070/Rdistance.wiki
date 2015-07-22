**How does `Rdistance` compare to other methods for analyzing distance sampling data?**
- See [How does `Rdistance` relate to other distance sampling software?](https://github.com/tmcd82070/Rdistance/wiki/How-does-Rdistance-relate-to-other-distance-sampling-analysis-software%3F)

**What format do my data need to be in to use `Rdistance`?**
- Data requirements and format are described within the [`Rdistance` tutorial for beginners](https://github.com/tmcd82070/Rdistance/wiki/Rdistance-tutorial-for-beginners) vignette.  The vignette will also introduce you to properly formatted example datasets contained within the package.

**Can `Rdistance` model detection in relation to covariates?**
- Sort of, yes.  Current functionality does not allow modeling detection as a function of a continuous covariate.  However, you can always split your data and fit a detection function for each group of sites (e.g., fit a detection function for data from transects surveyed by observer A, and a separate function for those surveyed by observer B).  We are in the process of providing more advanced tutorials to step through analysis workflows for analytical needs more advanced than those described in the [`Rdistance` tutorial for beginners](https://github.com/tmcd82070/Rdistance/wiki/Rdistance-tutorial-for-beginners) vignette.  This topic will be covered in more depth there. 

**Can `Rdistance` model abundance in relation to covariates?**
- Not by itself, but we think that's a good thing. `Rdistance`can provide you with transect-level estimates of abundance that are corrected for imperfect detection.  If you want to relate abundance to some covariate of interest, simply use these estimates as the response variable in one of the many modeling frameworks available in Program R that you're likely already familiar with (e.g., `lm`, `glm`, `lme4`, etc.).  See [Modeling abundance in relation to covariates](https://github.com/tmcd82070/Rdistance/wiki/Modeling-Abundance-in-Relation-to-Covariates).

**Can `Rdistance` model abundance using a mixed model?**
- Not by itself, but we think that's a good thing. `Rdistance`can provide you with transect-level estimates of abundance that are corrected for imperfect detection.  If you want to analyze abundance in a mixed model framework, simply use these estimates as the response variable in whatever mixed modeling framework you prefer (e.g., `lme4`).  See [Modeling abundance in relation to covariates](https://github.com/tmcd82070/Rdistance/wiki/Modeling-Abundance-in-Relation-to-Covariates) for an example workflow for a simple linear regression.
