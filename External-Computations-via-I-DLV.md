I-DLV is intended as a tool to ease the interoperability of ASP with external sources of
knowledge. To comply with this purpose, its input language, still supporting [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.01c.pdf), has also been enriched with explicit constructs for demanding external computations to external components.

# Download
You can download the latest stable release of _I-DLV_ in the [release section of github](https://github.com/DeMaCS-UNICAL/I-DLV/releases).

# Installation
The source code of an _I-DLV_ version supporting external computations is avaliable [here](https://github.com/DeMaCS-UNICAL/I-DLV/tree/external).

On Linux O.S. in order to build _I-DLV_ are required:
  1. g++-4.9 (or more recent);
  2. the libraries unixodbc, libodbc1, librdf0-dev;
  3. the library python3.4-dev (or more recent).

By typing:

        make external

an _I-DLV_ executable file will be generated in the _build/external_ folder.

# Python External Atoms

## Syntax and Intuitive Semantics

_I-DLV_ supports the call to external sources of computations within ASP programs by means of _external atoms_ in the rule bodies. 

An external atom is of the form:

        &p (t_0 ,..., t_n ; u_0 ,..., u_n)

where:

  1. **&p** is an _external predicate_ (the name must start with a *&* symbol)
  2. **t_0, ..., t_n** are _input terms_
  3. **u_0, ..., u_m** are _output terms_  
  4. a semicolon symbol (";") separates input from output terms.

Currently, _I-DLV_ supports as output and input terms either _constants_ or a _variables_ (the support for _functional terms_ is under development).

An external literal is either **not e** or **e**, where **e** is an external atom, and the symbol **not** represents default negation. An external literal be either true or false, hence, they are completely evaluated by _I-DLV_ and never appear in the produced instantiation. 

Intuitively, output terms are computed on the basis of the input ones, according to a semantics which is externally defined.

Currently, _I-DLV_ supports such definition via Python scripts. 

In particular, for each external predicate **&p** featuring **n/m** input and output terms, respectively, the user must define a Python function whose name is **p**, and featuring **n/m** input and output parameters, respectively. The function has to be compliant with [Python version 3](https://docs.python.org/3).

Note that each instance of an external predicate must appear with the same number of input and output terms throughout the program.

## Output Terms Mapping Policy

Each value returned by the Python function defining an external predicate can be of one of these [types](https://docs.python.org/3/library/stdtypes.html): _numeric_, _boolean_ or _string_. These values are internally mapped to ground values accordingly to the following default policy: a integer returned value is mapped to a corresponding _numeric constant_; all other values are either associate to a _symbolic constant_, if the form is compatible according to the ASP-Core-2 syntax, otherwise are associated to a _string constant_ in case of failure.

However, _I-DLV_ allows the user to customize the mapping policy of a particular external predicate by means of a global [annotation](https://github.com/DeMaCS-UNICAL/I-DLV/wiki#inline-customization-annotations) of the form

        @global_external_predicate_conversion(@predicate=&p,@type=@T_1, ..., @T_N)

that specifies the sequence of conversion types for an external predicate **&p** featuring **n** output terms.

A conversion type can be: 

  1. _@U_INT_, the output value is converted to an unsigned integer; 
  2. _@UT_INT_, the output value is truncated to an unsigned integer; 
  3. _@UR_INT_, the output value is rounded to an unsigned integer; 
  4. _@CONST_, the output value is converted to a string without quotes; 
  5. _@Q_CONST_, the output value is converted to a string with quotes. 

In cases 1, 2, 3 the value is mapped to a _numeric term_, in case 4 to a _symbolic constant_, while in case _5_ to a _string constant_.

External atoms can be both **functional** and **relational**, i.e., they can return a single tuple or a set of tuples, as output.

An external atom is said **functional** if the associated Python function returns a single value for each combination of the input values. In general, a functional external atom with _m>0_ output terms must return a [sequence](https://docs.Python.org/3/library/stdtypes.html#sequence-types-list-tuple-range) containing _m_ values. If _m=1_, the output can be either a sequence containing a single value, or just a value; if _m=0_, the associated Python function must be boolean.

A **relational** external atom with _m>0_ is defined by a Python function that returns a sequence of _m-sequences_, where each inner sequence is composed by _m_ values.

## Example
As an example, let us consider the following program, that makes use of an external predicate with two input and one output terms:

    compute_sum(X,Y,Z) :- &sum(X,Y;Z), number(X), number(Y), X<=Y. 
    number(1..3).

A program containing this rule must come along with the proper definition of _sum_ Python function, as, for instance:

    def sum(X,Y):
        return X+Y

When grounding the program _I-DLV_ will invoke the python function _sum_ for each couple of numbers, obtaining:

    compute_sum(1,1,2) :- sum(1,1;2), number(1), number(1).
    compute_sum(1,2,3) :- sum(1,2;3), number(1), number(2).
    compute_sum(1,3,4) :- sum(1,3;4), number(1), number(3).
    compute_sum(2,2,4) :- sum(2,2;4), number(2), number(2).
    compute_sum(2,3,5) :- sum(2,3;5), number(2), number(3).
    compute_sum(3,3,6) :- sum(3,3;6), number(3), number(3).

By applying the simplification process, since the program is a stratified and non-disjunctive, _I-DLV_ will determine its unique answer set:

    compute_sum(1,1,2). compute_sum(1,2,3). compute_sum(1,3,4).
    compute_sum(2,2,4). compute_sum(2,3,5). compute_sum(3,3,6).

Notably, if in the program the following annotation is added: 

    @global_external_predicate_conversion(@predicate=&sum,@type=@Q_CONST).

Then, the unique answer sets of the program would be, instead:

    compute_sum(1,1,"2"). compute_sum(1,2,"3"). compute_sum(1,3,"4").
    compute_sum(2,2,"4"). compute_sum(2,3,"5"). compute_sum(3,3,"6").

# Internal Directives

[under construction]

## SQL Directives

[under construction]

## SPARQL Directives

[under construction]