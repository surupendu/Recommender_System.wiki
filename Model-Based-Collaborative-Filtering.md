
**Matrix Factorization**
In this approach we use Matrix Factorization to solve the problem of estimating the unknown rating values. Using matrix factorization we try to obtain latent vectors which can be used to estimate the values in the rating matrix. Consider a rating matrix R. R is matrix of size m x n. We express R using latent vectors U and V as shown below:
                                       R ~ UV^T

We consider latent features k for matrices U and V. U is a m x k matrix and V is a n x k matrix. U indicates the association of users to k concepts. V indicates the association of items to k concepts. We need a method that will approximately calculate the values of the rating matrix. So for that purpose we consider a error matrix J:
J = 0.5||E-R||^2
The norm here denotes the Frobenius norm. We need to minimize this function J.

We can minimize the function J and obtain a near estimate of the matrix R. This can be done using Gradient Descent or Stochastic Gradient Descent. When we perform partial derivative over the given equation we obtain the update equation:
1. ui = ui + eij*vj
2. vj = vji + eij*ui 

where ui = row of matrix U
vj = row of matrix V
eij = error cell of matrix E

This expression can be easily obtained by performing partial derivation. We will not go into the derivation in this page.
Now we perform Stochastic Gradient Descent

**Stochastic Gradient Descent**
In this approach we use only the observed values of R for performing the estimation. Let S be matrix which contains the observed values of R. We will use a sparse matrix representation for better implementation. Following are the steps for SGD:

1. Initialize U and V using random values.
2. Randomly select values in S.
3. eij = rij - ui*vj
4. ui = ui + eij*vj      vj = vji + eij*ui

Repeat Step 2 to 4 till convergence

Multiply U and V to obtain R.



