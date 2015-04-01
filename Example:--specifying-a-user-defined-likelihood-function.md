Detection functions are often fit using a small set of likelihood functions that lend themselves to the distance sampling data (e.g., half-normal, hazard rate, etc. -- see `F.dfunc.estim`).  'Rdistance' also allows the use of user-defined likelhood functions, and here, we give an example of how to implement one.

Assuming the user-defined likelihood is named _form_, estimation of a user-defined likelihood requires that the following two functions be defined:



## Example
`#   ------ A user defined likelihood function: the triangular distribution on [0,b]`
`triangular.like <- function(b, dist, w.lo, w.hi, series = "", expansions = 0, scale = TRUE){`
    `L <- (2/b)*(1 - dist/b)`
    `L[ L < 0 ] <- 0`
    `L `
`}`

`triangular.start.limits <- function(dist, w.lo, w.hi){`
    `list(start=max(dist)*.75,`
         `lowlimit=w.lo,`
         `highlimit=w.hi,`
         `names="Max")`
`}`

`#   A function to generate triangular random deviates`
`rtriang <- function(n, b){`
    `x<-seq(0,b,length=500)`
    `CDF <- 2*x/b - (x/b)^2`
    `u <- runif(n)`
    `r <- approx( CDF, x, xout=u )$y`
`}`

`d <- rtriang(500,100)  # true b = 100`
`tri.dfunc <- F.dfunc.estim( d, likelihood="triangular", w.hi=150 )`
`plot(tri.dfunc)`

`#   For triangular case, true effective strip width = tri.dfunc$g.x.scl*tri.dfunc$param / 2.  `
`#   ESW(tri.dfunc) may differ slightly due to numerical integration error.`
