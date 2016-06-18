# Home

_I-DLV_ is an ASP instantiator that native support the [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.03c.pdf) standard language. _I-DLV_ instantiation strategy is based on semi-naive database techniques for avoiding duplicate work which proved to be reliable and efficient over a huge number of scenarios, especially when domain extensions are very large.


1. [Installation](#Installation)
2. [Options](#Options)
3. [Annotations](#Annotations)
4. [Core Team](#Core Team)

# Installation
You can download the latest stable release of _I-DLV_ in the [release section of github](https://github.com/DeMaCS-UNICAL/I-DLV/releases) or you can compile it.

In order to compile _I-DLV_ [boost-1.55](http://www.boost.org/doc/libs/1_55_0/doc/html/bbv2/installation.html) and g++-4.8 (or more recent) are required.

If all libraries have been installed just type:

        make

If everything goes well you can find the executable program in the _build/release_ folder.

# Usage

_I-DLV_ easily interoperates with the state-of-the-art solvers [wasp](https://github.com/alviano/wasp) and [clasp](http://potassco.sourceforge.net/).

Then if wasp or clasp has been downloaded just type:

    ./idlv --silent [filename [filename [...]]] | ./wasp

or

    ./idlv --silent [filename [filename [...]]] | ./clasp


If you want to examine the ground program in textual format instead the numerical format just type:
 
    ./idlv --silent --t [filename [filename [...]]]


# Options

### Output options 
* `--silent` suppress the startup banner and blank lines.

* `--no-facts` suppress the printing of EDB.

* `--output-format` set the output format: 0=Numeric, 1=Textual.

* `--filter` filter the specified predicates with the specified arity. Example: --filter=p1/2,p2/3.

* `--print-rewriting` print the rewritten program.

* `--query` print the results of the input query.

### Grounding options 

* `--hash-type ` set the hash type of objects. Possible values: STL_HASH=0, BOOST_HASH=1, JAVA_HASH=2, MUR_HASH=3, PERL_DJ=4, PERL_B=5.

* `--index-type ` set the index table of object. Possible values: DEFAULT=0, MAP=1, MULTIMAP=2, HASHSET=3, DOUBLEMAP=4.

* `--pred-index-type` set the index type for the given predicates. Example: --pred-index-type=p=1,a=2.

* `--check-edb-duplication` if present, remove duplicate EDB.

* `--rewriting` set the rewriting strategy to adopt for choice rules: 0: Native Rewriting (Default); 1: By means of disjunction.

* `--rewrite-arith-terms `enable the rewriting of arithmetic terms into assignment built-in atoms.

* `--align-dictionaries ` enable the dictionaries alignment mechanism.

* `--ordering`  set the body ordering strategy:
  *  0=BASE ORDERING,
  *  1=DLV COMBINED CRITERION,
  *  2=COMBINED+ CRITERION (Default),
  *  3=FUNCTIONAL TERMS CRITERION,
  *  4=INDEXING CRITERION,
  *  5=BACKJUMPING CRITERION,
  *  6=COMBINATION OF 4 and 5 CRITERIA.

* `--no-isolated-filter` disable the filtering mechanism of isolated variables.

* `--no-projection` disable the projection rewriting of irrelevant variables.

* `--indexing`  set the indexing terms for the specified predicates. Example: --indexing=p/1={0,1},p/2={2}.

* `--FC ` enable cautious reasoning.

* `--FB ` enable brave reasoning.

* `--no-MS` disable the Magic Sets rewriting.

* `--compact-facts` assign the fact atom a unique index.

### Statistics options

* `--time` print the grounding time of each rule.

* `--gstats` display grounding statistics.

### General options

* `--help`  print this guide and exit.

* `--stdin`  read input from standard input.

# Annotations

_I-DLV_ introduces a new special feature for facilitating system customization and tuning: **annotations** of ASP
code. _I-DLV_ annotations allow to give explicit directions on the internal grounding process, at a more fine-grained level with respect to the command-line options: they "annotate"  the ASP code in a Java-like fashion while embedded in comments, so that the resulting programs can still be given as input to other ASP systems, without any modification. 

Syntactically, all annotation start with the prefix  "%@" and end with a dot ("."). The current _I-DLV_ release supports
annotations for customizing two of the major aspects of the grounding process, body ordering and indexing; additional options are being developed.

A specific body ordering strategy can be explicitly requested for any rule, simply preceding it with the line:

     %@rule_ordering(@value=Ordering_Type).

where `Ordering_Type` is a number representing an ordering strategy. In addition, it is possible to specify a particular partial order among atoms, no matter the employed ordering strategy, by means of before and after directives. For instance, in the next example _I-DLV_ is forced to always put literals `a(X,Y )` and `X = #count{Z :`
`c(Z)}}` before literal `f(X,Y )` , whatever the order chosen:

     %@rule_partial_order(@before={a(X,Y),X=#count{Z:c(Z)}},@after={f(X,Y)}).

As for indexing, directives on a per-atom basis can be given; the next annotation, for instance, request that, in the subsequent rule, atom `a(X,Y,Z)` is indexed, if possible, with a double-index on the first and third arguments:

      %@rule_atom_indexed(@atom=a(X,Y,Z),@arguments={0,2}).


Multiple preferences can be expressed via different annotations; in case of conflicts, priority is given to the first. In addition, preferences can also be specified at a "global" scope, by replacing the rule directive with the global one. 
While a rule annotation must precede the intended rule, global annotations can appear at any line in the input program. Both global and rule annotations can be expressed in the same program; in case of overlap on a particular rule/setting, priority is given to the rule ones.

#Core Team
* [Francesco Calimeri](https://www.mat.unical.it/calimeri) 
* Davide Fuscà
* Simona Perri
* Jessica Zangari
