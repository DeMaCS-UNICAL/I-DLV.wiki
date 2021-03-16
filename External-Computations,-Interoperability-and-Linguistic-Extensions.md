I-DLV is intended as a tool to ease the interoperability of ASP with external sources of
knowledge. To comply with this purpose, its input language, still supporting [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.01c.pdf), has also been enriched with explicit constructs for demanding computations to external components as well as internally handled facilities for handling list terms, strings, etc.

Further details are reported hereafter and in the related literature:

[<img src="https://cdn.iconscout.com/icon/free/png-256/quote-16-433627.png" alt title="Cite" width="13" height="13" />](https://dblp.org/conf/aiia/CalimeriFPZ17)
[<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="See on dblp.org" />](https://dblp.org/conf/aiia/CalimeriFPZ17) Francesco Calimeri, Davide Fuscà, Simona Perri, Jessica Zangari. External Computations and Interoperability in the New DLV Grounder. AI*IA 2017: 172-185

# Download
Different binaries are available; please, have a look at the [release section](https://github.com/DeMaCS-UNICAL/I-DLV/releases).

Please note that Python external atoms and native directive are only provided with I-DLV releases supporting Python, whereas list terms and default external atoms are supported also by standalone I-DLV releases (starting from version 1.1.5).

# Python External Atoms

Users can provide via python scripts with ".py" extension externally defined functionalities. 

## Syntax and Intuitive Semantics

_I-DLV_ supports the call to external sources of computations within ASP programs by means of _external atoms_ in the rule bodies. 

An external atom is of the form:

        &p (t_0 ,..., t_n ; u_0 ,..., u_m)

where:

  1. **&p** is an _external predicate_ (the name must start with a *&* symbol)
  2. **t_0, ..., t_n** are _input terms_
  3. **u_0, ..., u_m** are _output terms_  
  4. a semicolon symbol (";") separates input from output terms.

Note that each instance of an external predicate must appear with the same number of input and output terms throughout the program.

Currently, _I-DLV_ supports as output and input terms either _constants_ or a _variables_ (the support for _functional terms_ is under development).

An external literal is either **not e** or **e**, where **e** is an external atom, and the symbol **not** represents default negation. An external literal be either true or false, hence, they are completely evaluated by _I-DLV_ and never appear in the produced instantiation. 

Intuitively, output terms are computed on the basis of the input ones, according to a semantics which is externally defined via Python scripts. 

In particular, for each external predicate **&p** featuring **n/m** input and output terms, respectively, the user must define a Python function whose name is **p**, and featuring **n/m** input and output parameters, respectively. The function has to be compliant with [Python version 3](https://docs.python.org/3).

External atoms can be both **functional** and **relational**, i.e., they can return a single tuple or a set of tuples, as output.

An external atom is said **functional** if the associated Python function returns a single value for each combination of the input values. In general, a functional external atom with _m>0_ output terms must return a [sequence](https://docs.Python.org/3/library/stdtypes.html#sequence-types-list-tuple-range) containing _m_ values. If _m=1_, the output can be either a sequence containing a single value, or just a value; if _m=0_, the associated Python function must be boolean.

A **relational** external atom with _m>0_ is defined by a Python function that returns a sequence of _m-sequences_, where each inner sequence is composed by _m_ values.

Notably, the functions defining the semantics of external atoms appearing in an input program can be defined in a unique python file or multiple ones, and the python files can be given to _I-DLV_ without no particular command-line option. 

## Output Terms Mapping Policy

Each value returned by the Python function defining an external predicate can be of one of these [types](https://docs.python.org/3/library/stdtypes.html): _numeric_, _boolean_ or _string_. These values are internally mapped to ground values accordingly to the following default policy: a integer returned value is mapped to a corresponding _numeric constant_; all other values are either associate to a _symbolic constant_, if the form is compatible according to the ASP-Core-2 syntax, otherwise are associated to a _string constant_ in case of failure.

However, _I-DLV_ allows the user to customize the mapping policy of a particular external predicate by means of a [directive] statement of the form

        #external_predicate_conversion(&p,type:T_1, ..., T_N)

that specifies the sequence of conversion types for an external predicate **&p** featuring **n** output terms.

A conversion type can be: 

  * _U_INT_, the output value is converted to an unsigned integer; 
  * _UT_INT_, the output value is truncated to an unsigned integer; 
  * _UR_INT_, the output value is rounded to an unsigned integer;
  * _T_INT_, the output value is truncated to an integer; 
  * _R_INT_, the output value is rounded to an integer; 
  * _CONST_, the output value is converted to a string without quotes; 
  * _Q_CONST_, the output value is converted to a string with quotes. 

In cases 1, 2, 3 the value is mapped to a _numeric term_, in case 4 to a _symbolic constant_, while in case _5_ to a _string constant_. Such directives have a global impact: they are applied to each occurrence of the external predicate they are referring to, and can be specified at any point within an ASP program.

We remark that, in previous _I-DLV_ versions, this conversion policies were allowed by means of global [annotations](https://github.com/DeMaCS-UNICAL/I-DLV/wiki#inline-customization-annotations) of the form:

        %@global_external_predicate_conversion(@predicate=&p,@type=@T_1, ..., @T_N)

with an identical meaning. 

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

By applying the simplification process, since the program is a stratified and non-disjunctive, _I-DLV_ will determine its unique answer set.

Hence, supposing that the ASP program is contained in a file called "file.asp", while the python function _sum_ is defined in file called "python_file.py" by invoking:

    ./idlv file.asp python_file.py 

It will be obtained as output from _I-DLV_:

    compute_sum(1,1,2). compute_sum(1,2,3). compute_sum(1,3,4).
    compute_sum(2,2,4). compute_sum(2,3,5). compute_sum(3,3,6).

Notably, if in the program the following annotation is added: 

    @global_external_predicate_conversion(@predicate=&sum,@type=@Q_CONST).

Then, the unique answer sets of the program would be, instead:

    compute_sum(1,1,"2"). compute_sum(1,2,"3"). compute_sum(1,3,"4").
    compute_sum(2,2,"4"). compute_sum(2,3,"5"). compute_sum(3,3,"6").

# Native Directives

## SQL Directives

We extend _I-DLV_ with an ODBC interface by adding two new directives to import and export relations (predicates) from/to a DBMS. These commands take a number of arguments providing the information needed for DBMS authentication, the relational predicate to import/export from/to the DBMS, and the name of the table in the DBMS.

## Import SQL Directive

The _#import_sql_ directive reads tuples from a specified table of a relational database and stores them as facts (EDB) with a predicate name _p_ provided by the user. The name of the imported atoms is set to _p_, and defines a part of the EDB program. Further EDB predicates can be added by providing input via text files. Since _I-DLV_ supports only integer and constant data types, the _#import_sql_ commands takes a parameter which specifies a type conversion for every column of the table.

The _#import_sql_ command is of the form:

    #import_sql (databasename,"username","password","query", predname[, typeConv]).

where:

  1. _databasename_ is the name of the ODBC DSN (Data Source Name);
  2. _username_ defines the name of the user who connects to the database (the string must be enclosed by " ");
  3. _password_ defines the password of that user (the string must be enclosed by " ");
  4. _query_ is an SQL statement that constructs the table that will be imported (and must be quoted by " ");
  5. _predname_ defines the name of the predicate that will be used;

typeConv is optional and specifies the conversion for mapping DBMS data types to _I-DLV_ data type; it provides a conversion for each column imported by the database. 

The typeConv parameter is a string with the following syntax:type: Conv [, Conv], where "type:" is a string constant and Conv is one of several conversion types:

   * U_INT: the column is converted to an unsigned integer;
   * UT_INT: the column is truncated to an unsigned integer;
   * UR_INT: the column is rounded to an unsigned integer;
   * T_INT: the column is truncated to an integer;
   * R_INT: the column is rounded to an integer;
   * CONST: the column is converted to a string without quotes;
   * Q_CONST: the column is converted to a string with quotes. 

The number of the entries in the conversion list has to match the number of columns in the selected table. Strings converted as CONST should be valid ASP-Core-2 symbolic constants. 

## Export SQL Directives

The #export_sql directive allows exporting the facts of a predicate in a DB. The #export_sql command comes in two variants. The first is of the form:

    #export_sql(databasename, "username", "password", predname, predarity, tablename).

The second variant adds another parameter, "REPLACE where SQL-Condition", which replaces the tuples in the table tablename for which SQL-Condition holds. It allows adding tuples to the table without creating conflicts whenever such tuples would violate some integrity constraint of the database (e.g. duplicate values for a key attribute).

    #export_sql(databasename,"username","password", predname, predarity, tablename,"REPLACE where SQL-Condition").

where

  1. _databasename_ is the name of the database server;
  2. _username_ is the name of the user who connects to the database (the string must be enclosed by " ");
  3. _password_ provides the password of that user (the string must be enclosed by " ");
  4. _predname_ and predarity defines the predicate that will be exported;
  5. _tablename_ defines the name of the table;
  6. "REPLACE where SQL-Condition" contains the key words REPLACE and where followed by an SQL-Condition which indicates the tuples which shall be deleted from the relational table before the export takes place. 

## SPARQL Directives
_I-DLV_ supports two type different of directives.
The _#import_local_sparql_ directive can be adopted to import data from a local RDF file, while the _#import_remote_sparql_ directive can be adopted to import data from a remote RDF End Point, and both directives store the imported date as facts (EDB) of a predicate _p_ provided by the user. 
The behaviour of these directives is very similar to the _#import_sql_ one. The imported ground atoms define a part of the EDB program. Further EDB predicates can be added by providing input via text files. Since _I-DLV_ supports only integer and constant data types, the directives take a parameter which specifies a type conversion for every argument of the predicate _p_.

The _#import_local_sparql_ command is of the form:

    #import_local_sparql (“rdf_file”, “quey”,predname, predarity, [, typeConv]).

While, the _#import_remote_sparql_ command is of the form:

    #import_remote_sparql (“endpoint_url”, “quey”,predname, predarity, [, typeConv]).

where:

  1. _rdf_file_ is the path of the RDF file (the string must be enclosed by “ ”);
  2. _endpoint_url_ is the path of the RDF file (the string must be enclosed by “ ”);
  3. _query_ is an SPARQL statement (and must be quoted by " ");
  4. _predname_ and _predarity_ define, respectively, the name and the arity of the predicate that will be used;

typeConv is optional and specifies the conversion for mapping RDF data types to _I-DLV_ data type. 
The conversion policy is the same of the _#import_sql_ directive.

It is worth to point out that for the local import directive, _rdf_file_ can be either a local or remote URL pointing to an RDF: in this latter case, the file is downloaded and treated as a local RDF file. In this case the import is handled by a C++ module that builds the graph model in memory before performing the query. 

The remote import instead in intended to query a remote endpoint and hence building the graph is up to the remote server. 
Moreover, this directive is implemented through a rewriting strategy that adopts external atoms and, thus python functions, to perform the query. More in details, for each remote SPARQL import directive, an auxiliary rule of the following form is added to the input program:

    predname(X_0, ...,X_N) :- &sparqlEndPoint(“endpnt_url”,“query”;X_0, ...,X_N).

The head atom has predname as name, and contains a number of variables that corresponds to predarity, while the body contains an external atom &sparqlEndPoint in charge of performing the remote query. 

Regards the efficiency, we observed that, typically, even if the remote directive involves the invocation of external python code, it might be convenient in case of large datasets with an intrinsic complex graph model. 

# Default External Atoms and List Terms

From version 1.1.5, _I-DLV_ provides a wide set of <i>built-in</i> functions with predefined semantics: their syntax is in line with that of **python external atoms** and as in the case of **python external atoms**, default external atoms are completely evaluated at grounding time. Default external atoms provides ready-to-use features to manage integers, strings and list terms. They can be used as assignments, i.e., to generate new values for output variables, or in comparisons, i.e., to check if the specified conditions holds. However, since all these functionalities, described below, are intenally implemented within the system, for their usage it is not needed any python script.

An default external literal is either not e or e, where e is a default external atom, and the symbol not represents default negation.

Nevertheless, users can redefine the semantics of such default external atoms. In particular, a built-in function can be redefined by providing as input to _I-DLV_ a python script with .py extension, specifying a function with the same name and parameters; in this case, the user externally provided sematics is used in place of the default internal one. In this case, one can still force the system to adopt the default semantics via the command line option `--default-external-atom`.

## Arithmetic Facilities

| Atom  | Semantics in Assignment | Semantics in Comparison | Constraints|
| ---------- | ---------- | ---------- | ---------- |
|`&abs(X;Z)`| assigns the absolute value of _X_ to _Z_| true iff <img src="https://latex.codecogs.com/svg.latex?&space;Z=\vert X\vert" /> holds| _X_ must be an integer|
| `&int(X,Y;Z)`| generates all _Z_ integers s.t. <img src="https://latex.codecogs.com/svg.latex?&space;X\leq Z\leq Y" /> | true iff <img src="https://latex.codecogs.com/svg.latex?&space;X\leq \textbf{Z} \leq Y" /> holds| _X_ and _Y_ must be integers and <img src="https://latex.codecogs.com/svg.latex?&space;X\leq Y" />|
| `&mod(X,Y;Z)`<sup>1</sup>| assigns the result of <img src="https://latex.codecogs.com/svg.latex?&space;X\%Y" /> to _Z_| true iff <img src="https://latex.codecogs.com/svg.latex?&space;\textbf{Z}=X\%Y" /> holds| _X_ and _Y_ must be integers and <img src="https://latex.codecogs.com/svg.latex?&space; Y\neq0" />|
| `&rand(X,Y;Z)`| assigns a random number to _Z_ s.t. <img src="https://latex.codecogs.com/svg.latex?&space;X\leq Z\leq Y" /> | true iff _Z_ is equal to the selected random number| _X_ and _Y_ must be integers and <img src="https://latex.codecogs.com/svg.latex?&space;X\leq Y" />|
| `&sum(X,Y;Z)`<sup>2</sup>| assigns the result of <img src="https://latex.codecogs.com/svg.latex?&space;X+Y" /> to _Z_| true iff <img src="https://latex.codecogs.com/svg.latex?&space;\textbf{Z} =X+Y" /> holds| _X_ and _Y_ must be integers|

<sup>1</sup> It can also be expressed using a built-in atom of form: `Z=X\Y`. Notice that in this case _Z_ must be bounded in order to make the rule safe, i.e., it must be contained within a positive literal or involved within an assignment. <br>
<sup>2</sup> It can also be expressed using a standard built-in atom of form: `Z=X+Y`.

**Example**

Input program:
```asp
number(Z) :- &int(-3,3;Z).
even(Z) :- number(Z), &mod(Z,2;0).
odd(Z) :- number(Z), not &mod(Z,2;0).
```
Instantiation output:
```asp
number(-3). number(-2). number(-1). number(0). number(1). number(2). number(3).
even(-2). even(0). even(2).
odd(-3). odd(-1). odd(1). odd(3).
```

## Strings Facilities

| Atom  | Behaviour in Assignment | Behaviour in Comparison | Constraints|
| -------------------- | ---------- | ---------- | ---------- |
| `&append_str(X,Y;Z)`| appends _Y_ to _X_, the resulting string is assigned to _Z_ | true iff _Z_ is equal to the string obtained appending _Y_ to _X_|_X_, _Y_ and _Z_ can be numeric, symbolic or string constants |
| `&length_str(X;Z)`<sup>1</sup>| assigns the length of _X_ to _Z_ | true iff <img src="https://latex.codecogs.com/svg.latex?&space;Z=len(X)" />holds| _X_ can be numeric, symbolic or string constant. _Z_ must be an integer|
| `&member_str(X,Y;)`| - | true iff _Y_  contains _X_| _X_ and _Y_ can be numeric, symbolic or string constants |
| `&reverse_str(X;Z)`<sup>1</sup>| computes the reverse of _X_, the resulting string is assigned to _Z_| true iff _Z_ is equal to the reverse of _X_| _X_ and _Z_ can be numeric, symbolic or string constants |
| `&sub_str(X,Y,W;Z)`| generates a substring of _W_ starting from _X_ to _Y_, the resulting string is assigned to _Z_ | true iff _Z_ is equal to the substring of _W_ starting from _X_ to _Y_| _X_ and _Y_ must be integers s.t. <img src="https://latex.codecogs.com/svg.latex?&space;1 \leq X \leq Y \leq len(W)" />. _W_ must be either a symbolic or string constant, _Z_ must be a string constant|
| `&to_qstr(X;Z)`| if necessary, transforms _X_ to a "quoted" string (i.e. a string constant) and assigns it to _Z_ | true iff _Z_ is equal to the quoted version of _X_| _X_ can be numeric, symbolic or string constant. _Z_ must be a string constant |

<sup>1</sup> it is able to deal with strings containing special characters performing an internal conversion from the UTF-8 encoding to the UTF-16 one. The command line option `--no-string-conversion` can be used to disable this conversion.

**Example**

Input facts:
```asp
str(123). str("23"). str(abc). str("xyz").
```
Input program:
```asp
sub_str(W,Z) :- str(W), &length_str(W;Z1), Z1>=3, &to_qstr(W;W1), &sub_str(2,3,W1;Z).
rev_str(X,Z) : -str(X), &reverse_str(X;Z).
```
Instantiation output:
```asp
str(123). str("23"). str(abc). str("xyz").
sub_str(123,"23"). sub_str(abc,"bc"). sub_str("xyz","yz").
rev_str(123,"321"). rev_str("23","32"). rev_str(abc,cba). rev_str("xyz","zyx").

```

## List Terms
List terms belong to the class of _complex terms_. In particular, a **list term** is a sequence of any size
composed both by "normal" and complex terms and can be of two forms:
* <img src="https://latex.codecogs.com/svg.latex?&space;[t_1; \cdots ; t_n]"/>, where <img src="https://latex.codecogs.com/svg.latex?&space;t_1; \cdots ; t_n"/> are terms;
* <img src="https://latex.codecogs.com/svg.latex?&space;[h|t]"/>, where _h_ is a term (the head of the list), while, _t_ is a list of terms (the tail
of the list).

From version 1.1.5, _I-DLV_  fully supports these list terms and provides several default external atoms designed to facilitate their usage.

| Atom  | Behaviour in Assignment | Behaviour in Comparison | Constraints|
| ---------- | ---------- | ---------- | ---------- |
| `&append(L1,L2;LR)`| appends _L2_ to _L1_, the resulting list is assigned to _LR_ | true iff _LR_ is equal to the list obtained appending _L2_ to _L1_| _L1_ and _L2_ must be list terms, _LR_ must be either a variable or a list term|
| `&delNth(L,P;LR)`| deletes the element at position _P_ in _L_, the resulting list is assigned to _LR_ | true iff _LR_ is equal to the list obtained deleting the _P_-th element from _L_| _L_ must be a list terms, _LR_ must be either a variable or a list term and _P_ must be an integer s.t. <img src="https://latex.codecogs.com/svg.latex?&space;1\leq P \leq len(L)" />|
| `&flatten(L;LR)`| flattens _L_ and assigns the resulting list to _LR_ | true iff _LR_ is equal to the list obtained by flattening the list term _L_| _L_ must be a list term, _LR_ must be either a variable or a list term|
| `&head(L;E)`| assigns the head of _L_ to _E_ | true iff _E_ is equal to the head of _L_| _L_ must be a list term|
| `&insLast(L,E;LR)`| appends _E_ to _L_, the resulting list is assigned to _LR_ | true iff _LR_ is equal to the list obtained appending _E_ to _L_| _L_ must be a list term, _LR_ must be either a variable or a list term|
| `&insNth(L,E,P;LR)`| inserts _E_ at position _P_ of _L_,the resulting list is assigned to _LR_|is true iff _LR_ is a list obtained by inserting the term _E_ into _L_ at position _P_| _L_ must be a list term, _LR_ must be either a variable or a list term, _P_ must be an integer s.t. <img src="https://latex.codecogs.com/svg.latex?&space;1 \leq P \leq len(L)" />|
| `&last(L;E)`| assigns the last element of _L_ to _E_ | true iff _E_ is equal to the last element of _L_| _L_ must be a list term|
| `&length(L;Z)`| assigns the len of _L_ to _Z_ | true iff  <img src="https://latex.codecogs.com/svg.latex?&space;Z=len(X) " /> holds| _L_ must be a list term, _Z_ must be either a variable or an integer|
| `&member(E,L;)`| - | true iff _L_  contains the term _E_|_L_ must be a list term|
| `&memberNth(L,P;E)`| assigns to _E_ the term contained at position _P_ of _L_ | true iff _E_ is equal to the element at position _P_ in _L_|_L_ must be a list terms and _P_ must be an integer s.t. <img src="https://latex.codecogs.com/svg.latex?&space;1\leq P \leq len(L)" />|
| `&reverse(L;LR)`| computes the reverse of _L_, the reversed string is assigned to _LR_| true iff _LR_ is equal to the reverse of _L_| _L_ must be a list term, _LR_ must be either a variable or a list term|
| `&reverse_r(L;LR)`| computes the reverse of _L_ and of all nested list terms, the reversed L is assigned to _LR_| true iff _LR_ is equal to the list obtained by reversing _L_ and all nested list terms| _L_ must be a list term, _LR_ must be either a variable or a list term|
| `&delete(E,L;LR)`| delete all occurrences of _E_ in _L_, the resulting list is assigned to _LR_ | true iff _LR_ is equal to the list obtained by removing all occurrences of _E_ in _L_ |_L_ must be a list term, _LR_ must be either a variable or a list term|
| `&delete_r(E,L;LR)`| delete all occurrences of _E_ in _L_ and in all the nested list, the resulting list is assigned to _LR_ | true iff _LR_ is equal to the list obtained by removing all occurrences of _E_  in _L_ and in all nested list terms|_L_ must be list term, _LR_ must be either a variable or a list term|
| `&subList(L1,L2;)`| - | true iff _L1_ is a subL of _L2_|_L1_ and _L2_ must be list terms|
| `&tail(L;E)`| assigns the tail of _L_ to _E_ | true iff _E_ is equal to the tail of _L_| _L_ must be a list term|

**Example**

Input facts:
```asp
list([1,2,3]). list([[1,2]|[3,4,[5,6]]]).
```
Input program:
```asp
flattened_list(Z):-list(L),&flatten(L;Z).
reverse(Z):-list(L),&reverse(L;Z).
recursive_reverse(Z):-list(L),&reverse_r(L;Z).
delete_element(Z):-list(L),&delete(2,L;Z).
recursive_delete_element(Z):-list(L),&delete_r(2,L;Z).
head(Z):-list(L),&head(L;Z).
tail(Z):-list(L),&tail(L;Z).
```
Instantiation output:
```asp
list([1,2,3]). list([[1,2],3,4,[5,6]]).
flattened_list([1,2,3]). flattened_list([1,2,3,4,5,6]).
reverse([3,2,1]). reverse([[5,6],4,3,[1,2]]).
recursive_reverse([3,2,1]). recursive_reverse([[6,5],4,3,[2,1]]).
delete_element([1,3]). delete_element([[1,2],3,4,[5,6]]).
recursive_delete_element([1,3]). recursive_delete_element([[1],3,4,[5,6]]).
head(1). head([1,2]).  
tail([2,3]). tail([3,4,[5,6]]).
```

