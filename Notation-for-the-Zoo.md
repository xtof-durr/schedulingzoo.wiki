The $\alpha|\beta|\gamma$ notation is used slighlty differently throughout the research papers. For the Scheduling Zoo we had to make some unifying choices.

# Indices

We choose $j$ for jobs, and $i$ for machines, and $k$ for the operations of a job in the flow job problem.

# Multipurpose machines

There is this model where a job $j$ can only be scheduled on one out of an allowed set of machines $S_j\subseteq \\{1,\ldots,m\\}$.  Such a model is a special case of the unrelated machine environment $R$ with the restriction $p_{ij}\in\\{p_j,\infty\\}$.  We decide for the later notation.  BTW, this model is often used to show lower bounds for the unrelated machine model, and even though it is a special case often it captures the whole difficulty of the model.

# Preemption

Preemption is a natural in the presence of release times. However there are a bunch of results without release times and preemption, in the context of flow job or precedence relation on identical parallel machines.  We use the notation `pmtn`.

# Number of machines

Internally the manchine environement 1 is replaced by P;1. This allows the reduction rule from P;2 to P;1. When the problem name is showed in the webpage or in the BibTeX file, the semicolon is removed as in "P2|...". And for the particular case "P;1|..", the problem name becomes "1|...".

# Unlimited number of machines

Some problems assume that there is an unlimited amount of machines. It could be enough to consider as many machines as there are jobs. Some authors denoted this condition as $\overline{P}|\ldots$ or $P_{\infty}|\ldots$. We addopted the later notation.

# Parallel batches

In [[Brucker et al. 1998]](http://schedulingzoo.lip6.fr/ref2bibtex.php?ID=BruckerGladky%3A98%3AScheduling-a-batching) parallel batches were denoted as `batch(b)`. In [[Mönch et al 2011]](https://link.springer.com/article/10.1007/s10951-010-0222-9) however parallel batches were denoted as `p-batch`, and the batch capacity `b` is not explicitly stated in the notation. We decided for the later notation.

Sometimes jobs can have sizes, and then the batch capacity `b` becomes an upper bound on the total size over all jobs in a same batch. In *Polynomial-Size ILP formulations for the Total Completion Time Problem on a Parallel Batching Machine, Alessandro Druetto, Andrea Grosso, MAPSP 2022*, sizes are denoted as $\sigma_j$, while in [[Du, Leung, 1989]](http://schedulingzoo.lip6.fr/ref2bibtex.php?ID=DuLeung%3A89%3AComplexity-of-scheduling) they are denoted as $\textrm{size}_j$. We decided for the later notation.