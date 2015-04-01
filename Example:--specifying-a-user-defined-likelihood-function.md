## Background
Detection functions are often fit using a small set of likelihood functions that lend themselves to the distance sampling data (e.g., half-normal, hazard rate, etc. -- see `F.dfunc.estim`).  'Rdistance' also allows the use of user-defined likelhood functions, and here, we give an example of how to implement one.

Assuming the user-defined likelihood is named _form_, estimation of a user-defined likelihood requires that the following two functions be defined:



## Example
