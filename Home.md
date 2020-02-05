# I-DLV

_I-DLV_ is intended as the new intelligent grounder of the logic-based Artificial Intelligence system [DLV](http://www.dlvsystem.com): it is an Answer Set Programming (ASP) instantiator that natively supports the [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.03c.pdf) standard language. _I-DLV_ core instantiation mechanism is based on semi-naive database techniques that proved to be reliable and efficient over a huge number of scenarios, especially when domain extensions are very large. _I-DLV_ is also a full-fledged deductive database system, supporting query answering powered by the Magic Sets technique.

### How to cite I-DLV


[<img src="https://cdn.iconscout.com/icon/free/png-256/quote-16-433627.png" alt title="Cite" width="13" height="13" />](https://dblp.org/rec/bibtex/conf/aiia/CalimeriFPZ16)
[<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="See on dblp.org" />](https://dblp.org/rec/conf/aiia/CalimeriFPZ16) Francesco Calimeri, Davide Fuscà, Simona Perri, Jessica Zangari: I-DLV: The New Intelligent Grounder of dlv. AI*IA 2016: 192-207

[<img src="https://cdn.iconscout.com/icon/free/png-256/quote-16-433627.png" alt title="Cite" width="13" height="13" />](https://dblp.org/rec/bibtex/journals/ia/CalimeriFPZ17)
[<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="See on dblp.org" />](https://dblp.org/rec/html/journals/ia/CalimeriFPZ17) Francesco Calimeri, Davide Fuscà, Simona Perri, Jessica Zangari: I-DLV: The new intelligent grounder of DLV. Intelligenza Artificiale 11(1): 5-20 (2017)

# Download
You can download the latest stable release of _I-DLV_ in the [release section of github](https://github.com/DeMaCS-UNICAL/I-DLV/releases).

<!-- # Installation
The source code of _I-DLV_ can be downloaded [here](https://github.com/DeMaCS-UNICAL/I-DLV.git).

On Linux O.S. in order to build _I-DLV_ is required g++-4.9 (or more recent) and the tools flex and bison.

It is also required the library [HTD](https://github.com/mabseher/htd/releases), version "htd 1.1 (rc1-bugfix)". 

By typing:

        make

an _I-DLV_ executable file will be generated in the _build/release_ folder.
-->

# Usage

_I-DLV_ can interoperate with the state-of-the-art solvers [_wasp_](https://github.com/alviano/wasp) and [_clasp_](https://sourceforge.net/projects/potassco/files/clasp/). Indeed, by default _I-DLV_ output is produced in a numeric format compliant with the mentioned solvers. 

In order to interoperate with a solver type:
 
    ./idlv [filename [filename [...]]] | ./solver_executable

In order to obtain the ground program in textual format type:
 
    ./idlv --t [filename [filename [...]]]


# Command-line Options

### Output Options 
* `--silent` suppresses the startup banner and blank lines.

* `--no-facts` suppresses the printing of EDB.

* `--output-format` sets the output format: 
  * 0=smodels numeric format (Default);
  * 1=plain textual format;
  * 2=query textual format, (if the input program contains a query, only its answer(s) are printed);
  * 3=aspif numeric format.

* `--t` prints in textual mode (same behaviour of --output-format=1).

* `--filter` filters the specified predicates with the specified arity. Example: --filter=p1/2,p2/3.

* `--print-rewriting` prints the rewritten program.

* `--query` prints the results of the input query (same behaviour of --output-format=2).

### Grounding Options 

* `--check-edb-duplication` if present, duplicates in EDB are removed.

* `--choice-rewriting` sets the rewriting strategy to adopt for choice rules:
  * 0=by means of disjunction;
  * 1=by rewriting choice rules into smaller choice rules (Default);
  * 2=by rewriting choice rules in a compact way.

* `--rewrite-arith-terms ` enables the rewriting of arithmetic terms into assignment built-in atoms.

* `--align-dictionaries ` enables the dictionaries alignment mechanism.

* `--look-ahead ` enables the look ahead mechanism.

* `--ordering`  sets the body ordering criterion:
  *  0 = A basic ordering strategy that applies minor changes to the original ordering just to ensure a correct evaluation; 
  *  1 = _DLV Combined Criterion_, the ordering criterion applied in [DLV](http://www.dlvsystem.com/) (See http://dblp.org/rec/html/conf/lpnmr/LeonePS01);
  *  2 = _Combined+ Criterion_ (Default), a criterion that enhances the _Combined_ one by considering comparisons;
  *  3 = _Functional Terms Criterion_, a criterion that pushes literals with functional terms down in the body;
  *  4 = _Indexing Criterion_, a strategy that tries to improve the quality of available indices;
  *  5 = _Backjumping Criterion_, a criterion that works in synergy with backjumping procedure employed in the rule instantiation task in order to facilitate it;
  *  6 = A Combination of criteria 4 and 5.

* `--no-isolated-filter` disable the filtering mechanism of isolated variables.

* `--no-projection` disables the projection rewriting.
  *  0 = disables every projection rewriting; 
  *  1 = disables the rewriting of isolated variables; 
  *  2 = disables the rewriting of functional terms. 

* `--indexing`  sets the indexing terms for the specified predicates. Example: `--indexing=p/3={0,1};p/2={1}`.

* `--FC ` enables cautious reasoning.

* `--FB ` enables brave reasoning.

* `--no-magic-sets` disables the magic sets rewriting.

* `--decomp` configures the decomposition rewriting, inspired by [LPOPT](http://dbai.tuwien.ac.at/proj/lpopt/):
  *  0 = Always (Each decomposable rule is decomposed according to the best estimated decomposition);
  *  1 = Never (Do not decompose any rule);
  *  2 = _Heuristic mode_ (Default, Each decomposable rule is decomposed according to the best estimated decomposition only if its decomposition is estimated as convenient).

* `--decomp-algorithm` sets the decomposition algorith:
  *  0 = Minimum Degree (Default); 
  *  1 = Maximum Cardinality Search; 
  *  2 = Minimum Fill; 
  *  3 = Natural Ordering.

* `--decomp-threshold` sets the decomposition threshold (Allowed values: [0,1], Default 0.5).

* `--decomp-size-body-limit` sets the maximum allowed number of literals in rules body for which the fitness mechanism has be enabled (Default 10).

* `--decomp-limit` sets the decomposition not improvement limits (Allowed values: [0,20] and <= of decomposition iterations, Default 3).

* `--decomp-iterations`  sets the decomposition tentative iterations (Allowed values: [0,20], Default 5).
* `--decomp-no-fitness` disables the fitness mechanism of decomposition rewriting.


### Statistics Options

* `--time` the system prints the grounding time of each rule.

* `--gstats` the system displays grounding statistics.

### General Options

* `--help` the system prints this guide and exit.

* `--stdin`  the system reads input from standard input.

# Inline Customization: Annotations

_I-DLV_ introduces a new special feature for facilitating system customization and tuning: **annotations** of ASP
code. _I-DLV_ annotations allow to give explicit directions on the internal grounding process, at a more fine-grained level with respect to the command-line options: they "annotate"  the ASP code in a Java-like fashion while embedded in comments, so that the resulting programs can still be given as input to other ASP systems, without any modification. 

Syntactically, all annotation start with the prefix  "%@" and end with a dot ("."). Currently, _I-DLV_ supports annotations for customizing two of the major aspects of the grounding process, body ordering and indexing as well as further optimizations intervening in its grounding process.

A specific body ordering strategy can be explicitly requested for any rule, simply preceding it with the line:

     %@rule_ordering(@value=Ordering_Type).

where `Ordering_Type` is a number representing an ordering strategy. In addition, it is possible to specify a particular partial order among atoms, no matter the employed ordering strategy, by means of before and after directives. For instance, in the next example _I-DLV_ is forced to always put literals `a(X,Y)` and `X = #count{Z :`
`c(Z)}}` before literal `f(X,Y )` , whatever the order chosen:

     %@rule_partial_order(@before={a(X,Y),X=#count{Z:c(Z)}},@after={f(X,Y)}).

As for indexing, directives on a per-atom basis can be given; the next annotation, for instance, request that, in the subsequent rule, atom `a(X,Y,Z)` is indexed, if possible, with a double-index on the first and third arguments:

      %@rule_atom_indexed(@atom=a(X,Y,Z),@arguments={0,2}).

The projection rewriting can be customized for any rule, by preceding it with the line:

      %@rule_projection(n).

where _n_ can either 0, 1 or 2, as for the command-line projection option described above.

The rewriting of arithmetic terms, disabled by default, can be enabled for any rule, by specifying before it the following annotation:

      %@rule_rewrite_arith().

Similarly, the aligning substitutions technique disabled by default, can be enabled for a specific rule by preceding it with:

      %@rule_align_substitutions().

while, for enabling the look-ahead technique, the annotation to use is the following:

      %@rule_look_ahead().

Multiple preferences can be expressed via different annotations; in case of conflicts, priority is given to the first. In addition, preferences can also be specified at a "global" scope, by replacing the rule directive with the global one. 
While a rule annotation must precede the intended rule, global annotations can appear at any line in the input program. Both global and rule annotations can be expressed in the same program; in case of overlap on a particular rule/setting, priority is given to the rule ones.

# Core Team
* [Francesco Calimeri](https://www.mat.unical.it/calimeri) 
* Davide Fuscà
* Simona Perri
* Jessica Zangari
