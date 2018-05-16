**Model Based Collaborative Filtering**

Matrix Factorization
In this approach we use Matrix Factorization to solve the problem of estimating the unknown rating values. Using matrix factorization we try to obtain latent vectors which can be used to estimate the values in the rating matrix. Consider a rating matrix R. R is matrix of size m x n. We express R using latent vectors U and V as shown below:
                                       R ~ UV^T

We consider latent features k for matrices U and V. U is a m x k matrix and V is a n x k matrix. U indicates the association of users to k concepts. V indicates the association of items to k concepts. We need a method that will approximately calculate the values of the rating matrix. So for that purpose we consider a error matrix J:
J = 0.5||E-R||^2
The norm here denotes the Frobenius norm. We need to minimize this function J.

We can iteratively minimize the function J and obtain a near estimate of the matrix R. This can be done using Gradient Descent or Stochastic Gradient Descent