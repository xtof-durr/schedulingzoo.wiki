# Abstract

The project consists of a searchable bibliography in the area of scheduling problems. Many scheduling problems can be specified in a particular $\alpha|\beta|\gamma$ notation. The Bibtex entries of the bibliography have annotations stating for each problem the published result. Results can be positive (an algorithm) or negative (an NP-hardness proof, a lower bound on approximation ratio or competitive ratio). Reduction rules define a partial order on the problems, indicating which problem generalizes which problem. Hence when you search for a particular problem, the webpage can show you results for generalizations or particular cases.

# Notation

The following reduction rules are used in order to decide if a problem A is a particular case of a problem B.  We adopted a simple mechanism which might not capture all possible reductions between the problems, but which is simple.  First the problems names are viewed as vectors, associating values to different fields.  The fields correspond the pop up selection boxes from the start page, and are called type, number of machines, precedence relation etc.  Then problem B dominates problem A if in every field the value of A dominates the value of B.

Fieldwise dominance is defined by the following relations. Some relations depend on some boolean expression formulated on the presence or absence of some values in B.  For example a problem defined on one machine is a particular of a problem B defined on 2 machines, if the specification of B allows to use dummy jobs that block one of the machines.

- See the reduction rules [here](http://schedulingzoo.lip6.fr/dot.html). They are automatically generated from the notation file.

# History

- Lageweg et al. (1981), (1982) developed a computer program MSPCLASS for an automatic classification of scheduling problems.
- In 1994, S. Plaggenborg developped new a program, which generated the content of [this](http://www2.informatik.uni-osnabrueck.de/knust/class/) webpage, hosted at the Osnabrück University, maintained by Sigrid Knust and Peter Brucker. Peter [died](https://link.springer.com/article/10.1007/s10951-013-0366-5) in 2013, we miss him.
- The scheduling zoo went first online in July 2006. It uses the bibliography of the Osnabrück webpage, and presents the results in a different, searchable form. However it does not permit to identify the maximal and minimal open problems, which an interesting feature of the Osnabrück webpage.
- A serious update was made in January 2016.
- Since February 2023 the project is hosted at GitHub, making it easier for the community to contribute.

# How to contribute

The bibliography consists of different BibTeX files located in the directory `bib/`. Each BibTeX entry has a field `ANNOTE`, describing the published results. Each result is written in a separate line, ending with `\\`. A result consists of a problem name, followed by a text. At this moment, results are classified into positive and negative results, simply by searching for some patterns in the next, such as "NP" for example.

If you want to contribute, simply upload a new annotated BibTeX file into the `bib/` directory. GitHub will run a verification script upon each `push`.   Hence if you made some error in the problem specification, you will be alerted immediatly. The BibTeX files will are pushed manually to the [schedulingzoo](http://schedulingzoo.lip6.fr/) website, so you should be patient before your results appear in the website.

If you have to extend the documentation, then you need to edit the `notation.xml` file. Read the technical documentation for this.

