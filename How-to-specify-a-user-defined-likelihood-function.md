## Background
Detection functions are often fit using a small set of likelihood functions that lend themselves to the distance sampling data (e.g., half-normal, hazard rate, etc. -- see `F.dfunc.estim`).  'Rdistance' also allows the use of user-defined likelhood functions, and here, we give an example of how to implement one.

Assuming the user-defined likelihood is named _form_, estimation of a user-defined likelihood requires that the following two functions be defined:



## Details

1. _form_.like - The likelihood: This function defines the user-defined likelihood and should
take the following inputs, in this order:  
• `a` = the parameter vector for the likelihood.  
• `dist` = the vector of observed distances.  
• `w.lo` = the left truncation (minimum distance).  
• `w.hi` = the right truncation (maximum distance).  
• `series` = the name of the expansion series. If the likelihood does not use a series, this
function still requires a parameter named `series`.  
• `expansions` = the number of expansions. If the likelihood does not use expansions, this
function still needs a parameter named `expansions`.  
• `scale` = a logical scalar. If TRUE, the likelihood should be scaled to integrate to 1.0. If
FALSE, the user defined likelihood does not need to integrate to 1.0. See `uniform.like`
for an example of how this parameter should be used.  
The likelihood function should return a vector the same length as `dist` containing the likelihood
values. That is, the i-th element of the output vector should be the likelihood of observing
`dist[i]`.


2. _form_.start.limits - The starting values, limits, and names of parameters in the likelihood.
This function takes the arguments `dist`, `w.lo`, and `w.hi`, and returns a list containing the
following components:  
• `start` = a vector of length _p_ of starting values for the parameters of the likelihood, assuming
there are _p_ parameters in the likelihood.  
• `lowlimit` = a vector of length _p_ of lower limits for parameters of the likelihood.  
• `highlimit` = a vector of length _p_ of upper limits for parameters of the likelihood.  
• `names` = a vector of length _p_ of names for the parameters of the likelihood.  

## Example
    # A user defined likelihood function: the triangular distribution on [0, b]
    
    # The likelihood
    triangular.like <- function(b, dist, w.lo, w.hi, series="",
                                expansions=0, scale=TRUE){
        L <- (2/b)*(1 - dist/b)
        L[ L < 0 ] <- 0
        L 
    }
    
    # The starting values, limits, and names of parameters in the likelihood
    triangular.start.limits <- function(dist, w.lo, w.hi){
        list(start=max(dist)*.75,
             lowlimit=w.lo,
             highlimit=w.hi,
             names="Max")
    }


    #  A function to generate triangular random deviates
    rtriang <- function(n, b){
        x <- seq(0, b, length=500)
        CDF <- 2*x/b - (x/b)^2
        u <- runif(n)
        r <- approx( CDF, x, xout=u )$y
    }
    
    # Simulated vector of distances
    d <- rtriang(500, 100)  # true b = 100
    hist(d)
![](http://i58.tinypic.com/2yl5wyb.png)
    
    # Fit detection function with user-defined "triangular" likelihood
    tri.dfunc <- F.dfunc.estim( d, likelihood="triangular", w.hi=150 )
    plot(tri.dfunc)
![](http://i60.tinypic.com/2yvsy8h.png)  
    
    # For triangular case, the true effective strip width
    # is equal to tri.dfunc$g.x.scl*tri.dfunc$param / 2.  
    # ESW(tri.dfunc) may differ slightly due to numerical integration error.