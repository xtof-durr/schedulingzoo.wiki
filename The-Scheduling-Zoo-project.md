# Abstract

The project consists of a searchable bibliography in the area of scheduling problems. Many scheduling problems can be specified in a particular $\alpha|\beta|\gamma$ notation. The Bibtex entries of the bibliography have annotations stating for each problem the published result. Results can be positive (an algorithm) or negative (an NP-hardness proof, a lower bound on approximation ratio or competitive ratio). Reduction rules define a partial order on the problems, indicating which problem generalizes which problem. Hence when you search for a particular problem, the webpage can show you results for generalizations or particular cases.

# Notation

The following reduction rules are used in order to decide if a problem A is a particular case of a problem B.  We adopted a simple mechanism which might not capture all possible reductions between the problems, but which is simple.  First the problems names are viewed as vectors, associating values to different fields.  The fields correspond the pop up selection boxes from the start page, and are called type, number of machines, precedence relation etc.  Then problem B dominates problem A if in every field the value of A dominates the value of B.

Fieldwise dominance is defined by the following relations. Some relations depend on some boolean expression formulated on the presence or absence of some values in B.  For example a problem defined on one machine is a particular of a problem B defined on 2 machines, if the specification of B allows to use dummy jobs that block one of the machines.

## Extension of the scheduling zoo to fixed parameter results

- the bibtex sources allow a problem name to have four fields `alpha|beta|gamma [delta]`, where delta are the fixed parameters. Note that the space before the bracket is mandatory. 
- the notation.xml file add a section devoted to fixed parameters. In order to avoid two choice fields, one empty and one for the actual fixed parameter, maybe we can introduce checkboxes. Then the first section can have a checkbox "advanced notation" as well.
- we allow reduction from a vector of field values to another vector of values (for the same field). In particular we could allow a reduction only in the absence of preemption. An example (which formally does not make sense), could be ("P", "") generalizes to ("R", ""). Here the empty string stands for no preemption. But since we cannot figure out which field is meant only by looking at the empty string, we allow to write that ("P", "not pmtn") generalizes to ("R", "not pmtn").
- we move the "m" in the number of machines to the fixed parameter section. Corresponding bibtex files have to be changed, ie. "Pm|beta|gamma" into "P|beta|gamma|m".



- See the [reduction rules](http://schedulingzoo.lip6.fr/dot.html). They are automatically generated from the notation file.
- See the [statistics](http://schedulingzoo.lip6.fr/stat.html) on the number of usages of the different values in the notation.

# History

- Lageweg et al. (1981), (1982) developed a computer program MSPCLASS for an automatic classification of scheduling problems.
- In 1994, S. Plaggenborg developped new a program, which generated the content of [this](http://www2.informatik.uni-osnabrueck.de/knust/class/) webpage, hosted at the Osnabrück University, maintained by Sigrid Knust and Peter Brucker. Peter [died](https://link.springer.com/article/10.1007/s10951-013-0366-5) in 2013, we miss him.
- The scheduling zoo went first online in July 2006. It uses the bibliography of the Osnabrück webpage, and presents the results in a different, searchable form. However it does not permit to identify the maximal and minimal open problems, which is an interesting feature of the Osnabrück webpage.
- A serious update was made in January 2016.
- Since February 2023 the project is hosted at GitHub, making it easier for the community to contribute.

# Most results are taken from the following books.

![](https://raw.githubusercontent.com/xtof-durr/schedulingzoo/main/images/brucker.jpg)
![](https://raw.githubusercontent.com/xtof-durr/schedulingzoo/main/images/brucker-knust.jpg)
![](https://raw.githubusercontent.com/xtof-durr/schedulingzoo/main/images/pinedo.jpg)