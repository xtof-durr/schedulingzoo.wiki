# Aneesha Anjali Nair

... contributed with a bunch of results on fixed parameter tractability, in March-April 2026.

## [Hanen, Munier Kordon, 2024]

They introduce new parameters to the zoo, namely

* $\textrm{pw}(I)$ pathwidth of the interval graph associated to the time intervals $(r_j,d_j)$. Note that the intervals are open on both ends.
* $\mathcal{M}_j(\text{type})$, already exists in the zoo under the notation $M_j$. Here $M_j$ stands for a set of machines, and job $j$ must be scheduled in one of them.
* $s\ell_{\max}$, defined as the maximum over all jobs $j$ of $d_j-r_j-p_j$. We decided to use the notation $\textrm{slack}_{\max}$ instead.
* They give a fixed parameter algorithm in the parameters $(\textrm{pw}(I), \rho)$ with $\rho = \min\{p_{\max}, \textrm{slack}_{\max}\}$. Instead of introducing another symbol $\rho$ in the zoo, we replace this result by two results. 

They also have a result of the form
* $P|M_j;\textrm{prec};r_j,d_j=d|C_{\max} [\textrm{pw}(I),p_{\max}]$ is fixed parameter tractable.
The problem is that in the zoo, currently $d_j$ stands for due-dates, and we cannot enter results with deadlines yet, which are denoted by $\bar d_j$ by the way.

