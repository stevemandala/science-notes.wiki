# Hypothesis Testing
Sampling
Random, stratified, and cluster

Test statistics
p-values
Type I vs Type II error tradeoffs
1-sided vs 2-sided hypothesis tests

Analysis techniques
Randomization/simulation

Ordinary Least Squares (OLS)
Gauss-Markov assumptions and theorem

Estimator Properties
1) Unbiased
2) Consistent

Unbiased Estimators
Def: Expected value = population parameter[?]
Generalized Least Squares (GLS)
Multivariate normal r.v.

Confidence Interval
Order statistics

Stationarity

Protip: Alway estimate with errors

Covariance vs Correlation
* Corellation: Index of linearity, unit free
* Covariance: Not unit free

Exponential smoothing

Monte Carlo
Brownian bridge

Covariance matrix: Positive semidefinite (?)


Units, Treatments, Outcomes
Randomized trials as probability distributions over treatments

Bayesian vs frequentist methods
Ref: https://ocw.mit.edu/courses/mathematics/18-05-introduction-to-probability-and-statistics-spring-2014/readings/MIT18_05S14_Reading20.pdf


## Shrinkage/Regularization
Why: Introduce bias to reduce variance
Ridge
Lasso


# Regression

## Linear regression
Formulation: y_i = X_i * B_i + epsilon

OLS
If homescedastic + independent, normally distributed errors, then OLS = MLE

## Maximum Likelihood Estimation
Idea: Choose parameter \theta s.t. joint probability of observed data is maximized  
Special case of MAP with uniform prior  
Likelihood => max theta over P(parameter | data)  
Equiv: Minimizing uncertainty (entropy) given data 
Equiv: Minimizing the KL divergence

Why MLE > LR?
 * MLE is more prone to overfitting

Properties
Asymtotically unbiased: E(p_hat) -> p as n->inf
Asymtotically minimal variance: Minimal var among all unbiased estimators
Under smoothness + identifiability => consistency (i.e. convergence to true param)
Asymptotically normal: Diff from true param is N(0, I^-1)
Statistical efficient

Bias/Variance

PDFs -> Likelihood functions

MLE
Assumes homoscedastic in covariates


## Bayesian linear regression
Subsumes MLE, Ridge regression
Why BLR > MLE, etc
* Able to quantify uncertainty
* Thus, can optimize loss function

MLE and Optimization
MLE model -> optimization loss function

Ridge regression
Intuition: Bayes prior s.t. B_hat is close to 0

Convolution of 2 Gaussians = Gaussian

Prediction = Integral[P(predict| model, covar) * P(model| data)]

# Misc
How randn works
Take uniform dist, inverts it w.r.t cdf of normal
