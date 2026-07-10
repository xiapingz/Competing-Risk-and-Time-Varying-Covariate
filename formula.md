```math
\begin{aligned}
\eta_{it} &= b_t + \beta\,x_{it} + \alpha_i \\
h_{it} &= 1 - \exp\!\bigl(-\exp(\eta_{it})\bigr)
\qquad\Longleftrightarrow\qquad
\log\!\bigl(-\log(1 - h_{it})\bigr) = \eta_{it} \\
1 - h_{it} &= \exp\!\bigl(-\exp(\eta_{it})\bigr) \\
S_{it} &= \prod_{k=1}^{t}\bigl(1 - h_{ik}\bigr)
       = \exp\!\Bigl(-\sum_{k=1}^{t}\exp(\eta_{ik})\Bigr) \\
\Pr(T_i = t) &=
\begin{cases}
h_{it}\displaystyle\prod_{k=1}^{t-1}\bigl(1 - h_{ik}\bigr), & t = 1,\dots,n, \\
\displaystyle\prod_{k=1}^{n}\bigl(1 - h_{ik}\bigr), & t = n+1,
\end{cases}
\qquad \Bigl(\textstyle\prod_{k=1}^{0} \equiv 1\Bigr) \\
T_i &\sim \mathrm{Categorical}\bigl(p_{i,1},\dots,p_{i,n+1}\bigr).
\end{aligned}
```
