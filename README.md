# Competing-Risk-and-Time-Varying-Covariate
The repo tracks an ongoing study of competing outcomes that are both associated with same time-varying exposure.


Simulation Setup
---

Cloglog Link 

$$\text{cloglog}(x) = \ln\big(-\ln(1 - x)\big)$$

Hazard function 

$$\text{cloglog}\big(h_i(t)\big) = f_i(t) + \beta x_i(t) + \alpha_i$$

Probability of event/censoring

$$p_1 = P(T=1) = h_i(1)$$

$$p_t = P(T=t) = \left[ \prod_{k=1}^{t-1} \left(1 - h_i(k)\right) \right] \cdot h_i(t), \quad t = 2, 3, \ldots, 20$$

$$p_{\text{censored}} = P(T>20) = \prod_{k=1}^{20} \left(1 - h_i(k)\right) \quad \text{(censored)}$$

$$T \sim \text{Categorical}(p_1, p_2, \ldots, p_{20}, p_{\text{censored}})$$

