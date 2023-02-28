The bibliography consists of different BibTeX files located in the directory `bib/`. Each BibTeX entry has a field `ANNOTE`, describing the published results. Each result is written in a separate line, ending with `\\`. A result consists of a problem name, followed by a text. At this moment, results are classified into positive and negative results, simply by searching for some patterns in the next, such as "NP" or "hard" for example.

If you want to contribute, simply upload a new annotated BibTeX file into the `bib/` directory. GitHub will run a verification script upon each `push`.   Hence if you made some error in the problem specification, you will be alerted immediatly. The BibTeX files will are pushed manually to the [schedulingzoo](http://schedulingzoo.lip6.fr/) website, so you should be patient before your results appear in the website.

If you have to extend the documentation, then you need to edit the `bib/notation.xml` file. Read the technical documentation for this.

## Example

We want to add some results related to *communication delays*. So we add a new file name `communication_delay.bib`, and add entries like this one

> @inproceedings{davies_scheduling_2021,
> 	address = {USA},
> 	series = {{SODA} '21},
> 	title = {Scheduling with {Communication} {Delays} via {LP} {Hierarchies} and {Clustering} {II}: {Weighted} {Completion} {Times} on {Related} {Machines}},
> 	isbn = {978-1-61197-646-5},
> 	abstract = {We consider the problem of scheduling jobs with precedence constraints on related machines to minimize the weighted sum of completion times, in the presence of communication delays. In this setting, denoted by Q {\textbar} prec, c {\textbar} ΣwjCj, if two dependent jobs are scheduled on different machines, then at least c units of communication delay time must pass between their executions. Our main result is an O(log4 n)-approximation algorithm for the problem. As a byproduct of our result, we also obtain an O(log3 n)-approximation algorithm for the problem of minimizing makespan Q {\textbar} prec, c {\textbar} Cmax, which improves upon the O(log5 n/ log log n)-approximation algorithm due to a recent work of Maiti et al. [MRS+20].},
> 	booktitle = {Proceedings of the {Thirty}-{Second} {Annual} {ACM}-{SIAM} {Symposium} on {Discrete} {Algorithms}},
> 	publisher = {Society for Industrial and Applied Mathematics},
> 	author = {Davies, Sami and Kulkarni, Janardhan and Rothvoss, Thomas and Tarnawski, Jakub and Zhang, Yihao},
> 	year = {2021},
> 	note = {event-place: Virtual Event, Virginia},
> 	pages = {2958--2976},
> 	ANNOTE={$Q|prec;c|\sum w_jC_j$ has a randomized expected polynomial time $O(M^2 \log^2 n)$-approxation, where $M = log(s_\max/s_\min)$ is the logarithm of the ratios between the fastest and slowest machine.\\
>             $Q|prec;c;p_j=1|\sum w_jC_j$ has a randomized expected polynomial time $O(M \log^2 n)$-approxation, where $M = log(s_\max/s_\min)$ is the logarithm of the ratios between the fastest and slowest machine.}
> }

It is a BibTeX entry, with a special field called "ANNOTE". The value of the field can consist of several lines, one for each result, separated by `\\` and newline. Each result starts with the problem name, formated exactly using the notation, followed by some text.

It appears that we need to extend the notation.

Some results hold only for an unlimited number of machines. I guess we would use the notation $m=n$, because we will never use more than one machine per job. But in the literature this was denoted as the $P\infty$ environment.

So we add a line to the `bib/notation.xml` file, in the section `<field name="number of machines"`.
   
            <choice value="\infty" requires="advanced and P" explanation="Unlimited number of machines available.">

The attribute `requires` indicates that this choice will appear in the search form only in the advanced mode (and not show in the simplified mode), and also only appear if the identical machines environment `P` is selected. The `explanation` attribute is a help text that will show when hoovering over the choice button, and also appear in the yellow explanation box, once the `search` button is pressed.

We also need to add some reduction rules. Clearly, having an unlimited number of machines is less restrictive than having a given number $m$ of machines. But beware. This only means that the objective value in the $P\infty$ environment is upper bounded by the objective value for the more restrictive $P$ environment. However for $P\infty$ we can assume that we have $n=m$ machines, one per job.  We can artificially block some machines by adding arbitrary long jobs, that need to be scheduled alone on a dedicated machines. Hence in the  $n=m$ environment we can *simulate* an environment with any smaller given number of machines. This motivates the following reduction rule, which we add the `reductions` section.

            <reduction from="" to="\infty" />

Now for communication delays, we add another field.

            `<field name="communication delay" requires="advanced and precedence relation">
                <choice value=""            explanation="no communication delay"  />
                <choice value="c=1"         explanation="unit communication delay. COMMUNICATIONDELAY" />
                <choice value="c"           explanation="communication delay. COMMUNICATIONDELAY" />
            </field>`

and the corresponding reduction rules

        <reduction from="" to="c=1" />
        <reduction from="c=1" to="c" />       

The string `COMMUNICATIONDELAY` in the choice explanations above will be replaced by a string that explains the communication delays in general. It is specified by the following line, right at the beginning of the notation file in the `aliases` section.

        <replace from="COMMUNICATIONDELAY" to="In a machine problem with communication delay for every job pair $i\prec j$ in the precedence relation, if the jobs are executed on different machines, then job $j$ can start only at least $c$ units after the completion of job $i$.  Default communication delay is zero." />


