# Home

_I-DLV_ is an ASP instantiator that native support the [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.03c.pdf) standard language. _I-DLV_ instantiation strategy is based on semi-naive database techniques for avoiding duplicate work which proved to be reliable and efficient over a huge number of scenarios, especially when domain extensions are very large.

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



### General options

# Annotations

#Core Team
* [Francesco Calimeri](https://www.mat.unical.it/calimeri) 
* Davide Fuscà
* Simona Perri
* Jessica Zangari
