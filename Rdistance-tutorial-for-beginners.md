#Rdistance Tutorial for Beginners
**Jason D. Carlisle and Trent L. McDonald**

**April 06, 2015**

***

This tutorial is meant to be a beginner's guide to using `Rdistance`.  It is assumed that you have some familiarity with using Program R, but not necessarily with distance-sampling analysis.  This beginning tutorial focuses on input data requirements, fitting a detection function, and estimating abundance (or density).  This tutorial is current as of version 1.2.2.

***
## 1: Install and load Rdistance
***
If you haven't already done so, install the latest version of `Rdistance`.  In the R console, issue `install.packages("Rdistance")`.  After the package is installed, it can be loaded into the current session as follows.
```{r}
require(Rdistance)
```
***
## 2: Read in input data
***
`Rdistance` requires two input datasets.  These can be prepared outside of `R` and read in as data.frames using, for example, `read.csv`.  Here, we make use of example datasets already contained within `Rdistance`, so you can complete this tutorial without having any data of your own.

The first required dataset is a data.frame with a row for each detection, and the following required columns, named as follows:

* `siteID` = Factor, the site or transect where the detection was made.
* `groupsize` = Numeric, the number of individuals within the detected group.
* `dist` = Numeric, the perpendicular distance (also known as off-transect distance) from the transect to the detected group.

If the observers recorded sighting distance and sighting angle instead of perpendicular distance (as is often common in line transect surveys), you can use the `perp.dists` function (detailed in Section 3) to calculate the perpendicular distances based on the sighting distances and sighting angles.

The second required dataset is a data.frame with a row for each transect surveyed, and the following required columns, named as follows:

* `siteID` = Factor, the site or transect surveyed.
* `length` = Numeric, the length of the transect.  Use the same units as the detection distances.
* `...` = Any additional transect-level covariate columns.

***
## 3: Fit a detection function
***
After prepping the input data, the first step is to explore your data and fit a detection function.  First, load the example dataset of sparrow detections and their distances from the package using `data(sparrow.dists)`.  Be sure that you have installed and loaded `Rdistance` prior to issuing these commands.
```{r}
data(sparrow.dists)
head(sparrow.dists)
```

Note that the observers recorded sighting distances and sighting angles.  Use the `perp.dists` function to calculate the perpendicular distance from each detected group to the transect, then remove the `sightdist` and `sightangle` columns.

```{r}
sparrow.dists$dists <- perp.dists(obs.dist=sparrow.dists$sightdist, obs.angle=sparrow.dists$sightangle)
sparrow.dists <- sparrow.dists[, -which(names(sparrow.dists) %in% c("sightdist", "sightangle"))]
head(sparrow.dists)
```

Create some exploratory histograms and summary of the distances.
```{r}
hist(sparrow.dists$dists, col="grey", main="", xlab="distance (m)")
hist(sparrow.dists$dists, col="grey", main="", xlab="distance (m)", breaks=35)
summary(sparrow.dists$dists)
```

Next, fit a detection function (plotted as a red line) using `F.dfunc.estim`.  For now, we will proceed using the half-normal likelihood as the detection function, but in Section 5 of this tutorial, we demonstrate how to run an automated process that fits multiple detection functions and compares them using AICc.  Note that distances greater than 150 m are quite sparse, so here we right-truncate the data, tossing out detections where `dist` > 150.
```{r}
dfunc <- F.dfunc.estim(sparrow.dists, likelihood="halfnorm", w.hi=150)
plot(dfunc)
dfunc
```

The effective strip width (ESW) is the key information from the detection function that will be used to next estimate abundance (or density).  The ESW is calculated by integrating under the detection function.  A survey with imperfect detection
and ESW equal to *X* effectively covers the same area as a study with perfect detection out to a distance of *X*.  See the help documentation for `ESW` for details.

***
## 4: Estimate abundance given the detection function
***
Estimating abundance requires the additional information contained in the second required dataset, described earlier, where each row reprensents one transect. Load the example dataset of surveyed sparrow transects from the package.
```{r}
data(sparrow.covs)
head(sparrow.covs)
```

Next, estimate abundance (or density in this case) using `F.abund.estim`.  If `area`=1, then density is given in the squared units of the distance measurements -- in this case, sparrows per square meter.  Instead, we set `area`=10000 in order to convert to sparrows per hectare (1 ha == 10,000 m^2^).  The equation used to calculate the abundance estimate is detailed in the help documentation for `F.abund.estim`.

Confidence intervals for abundance are calculated using a bias-corrected bootstrapping method (see `F.abund.estim`), and the detection function fit in each iteration of the bootstrap is plotted as a blue line (if `plot.bs=TRUE`).

```{r}
fit <- F.abund.estim(dfunc, distdata=sparrow.dists, covdata=sparrow.covs, area=10000, R=50, ci=0.95, bs.method="transects", plot.bs=TRUE)
fit
```


Results of interest (such as the abundance estimate and confidence interval) can be extracted from the resulting object (here called `fit`).
``` {r}
fit$n.hat
fit$ci
```



***
## 5: Use AIC to select a detection function and estimate abundance
***
Alternatively, steps 3 (fitting a detection function) and 4 (estimating abundance) can be automated using the function `F.automated.CDA`.  This function attempts to fit multiple detection functions, uses AICc (by default) to find the 'best' detection function, then proceeds to estimate abundance using that detection function.  By default, `F.automated.CDA` tries dozens of detection functions, but you can restrict the process to fewer detection functions if you choose (see help documentation for `F.automated.CDA`).  Specifying `plot=TRUE` would return a plot of each detection function. 


```{r}
auto <- F.automated.CDA(distdata=sparrow.dists, covdata=sparrow.covs, area=10000, R=50, ci=0.95, plot.bs=TRUE, bs.method="transects", w.hi=150, plot=FALSE)
```


That concludes this tutorial.  You are now ready to read in your own data, fit a detection function, and estimate abundance.