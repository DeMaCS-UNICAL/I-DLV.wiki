# I<sup>2</sup>DLV

_I<sup>2</sup>DLV_ is intended as the _**incremental**_ version of the intelligent grounder _I-DLV_: as its standard version, _I<sup>2</sup>DLV_ is an Answer Set Programming (ASP) instantiator that natively supports the [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.03c.pdf) standard language. The _I<sup>2</sup>DLV_  instantiation mechanism 
allows repeated "shots" in which previous instantiations are reused and updated according to the so-called "overgrounding technique". 

## How to Cite _I<sup>2</sup>DLV_ 
<a name="papers"></a>
[<img src="https://magentaorg.com/wp-content/uploads/2019/05/cropped-Pink-Square@20x-250x250.png" alt title="Journal Article" width="12" height="12" />](https://dblp.org/rec/journals/tplp/CalimeriIPPZ19) [<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="Download Article" />](https://doi.org/10.1017/S1471068419000292) [<img src="https://dblp.org/img/download.dark.hollow.16x16.png" alt title="Export Citation" />](https://dblp.org/rec/bibtex/journals/tplp/CalimeriIPPZ19) [Francesco Calimeri, Giovambattista Ianni, Francesco Pacenza, Simona Perri, Jessica Zangari: Incremental Answer Set Programming with Overgrounding. TPLP 2019: 957-973](https://doi.org/10.1017/S1471068419000292)

[<img src="https://magentaorg.com/wp-content/uploads/2019/05/cropped-Pink-Square@20x-250x250.png" alt title="Journal Article" width="12" height="12" />](https://dblp.org/rec/journals/tplp/IanniPZ20) [<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="Download Article" />](https://doi.org/10.1017/S147106842000040X) [<img src="https://dblp.org/img/download.dark.hollow.16x16.png" alt title="Export Citation" />](https://dblp.org/rec/bibtex/journals/tplp/IanniPZ20) [Giovambattista Ianni and Francesco Pacenza and Jessica Zangari: Incremental maintenance of overgrounded logic programs with tailored simplifications. TPLP 2020: 719-734](https://doi.org/10.1017/S147106842000040X)

<a name="download"></a>

## ICLP 2020 Submission - Additional Material
Please, refer to this [page](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications/wiki) for the additional material related to ICLP 2020 paper.

# Download
You can download a _beta_ release of _I<sup>2</sup>DLV_ [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/idlv-incremental.zip).


<a name="usage"></a>
# Usage

It is possible to use the _I<sup>2</sup>DLV_ system in different ways:

 * Run the system without any command-line options. The system will wait for user input. The default incremental grounding policy is the one described in the [TPLP2019](https://doi.org/10.1017/S1471068419000292) paper.

        ./i2dlv

 * Forces output to be printed in textual format (see all the available options below).
 
        ./i2dlv -t

 * Run the system enabling simplification and desimplification steps as described in the [ICLP2020](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications/wiki) submission. The system will wait for user input.

        ./i2dlv --isd 

 * Run the system with an associate XML file containing a set of instructions that has to be executed. The output will be printed in textual format.

        ./i2dlv -t < file.xml

<a name="xmlscripts"></a>

# XML Command Scripts

_I<sup>2</sup>DLV_ is intended to be executed as a process which is kept alive in memory. Users can communicate with the process by simply piping XML commands specifying the desired tasks. A permanent in-memory instantiation can be created, updated and piped to a given ASP solver. 

Currently, the following XML commands are available:

<a name="load"></a>

## Load Command
The tag `load` can be used to form an XML element that requests to load input programs or data; the admitted attribute is:
 
 * `path` a file path pointing to the data to be loaded, in ASP-CORE-2 format.

#### **Example of <span style="color:#b80000">load</span> tag**
    <load path="./recursion.0.asp"/>

<a name="ground"></a>

## Ground Command
The tag `ground` can be used to form an XML statement that instructs _I<sup>2</sup>DLV_ to ground/update the current logic program and, possibly, send the current instantiation to a solver; the admitted attributes are:

 * `run_mode`, which can be set to the following 3 values:
   * `print`: the current ground program is updated and the result is printed on **stdout** _(default)_;
   * `updateonly`: the current ground program is updated in memory and no output is provided;
   * `solve`: the current ground program is updated in memory and, then, piped to a solver. By default, the ground program is sent to the `wasp` solver (it is assumed that `wasp` is reachable in the default user `PATH`). The solver output will be printed on **stdout**. 
     * `solve_with`: the default solver and its command-line options can be overriden when this value is specified. 


#### **Example of <span style="color:#b80000">ground</span> tag**

 * _I<sup>2</sup>DLV_ updates the ground program and prints the result on **stdout**:
                    
        <ground/>
 
 * _I<sup>2</sup>DLV_ produces the ground program without printing the result

        <ground run_mode="updateonly"/>

 * _I<sup>2</sup>DLV_ produces the ground and pipes the result to a solver (`wasp` in this example). <br/> Note that `--mode=wasp` and `--printonlyoptimum` are options of the `dlv2` system.

        <ground run_mode="solve" solve_with="./dlv2 --mode=wasp --printonlyoptimum"/>

<a name="reset"></a>

## Reset Command
The tag `reset` can be used to form an XML element that requests to reset all data loaded so far. No attribute is admitted.

#### **Example of <span style="color:#b80000">reset</span> tag**
    <reset/>

<a name="exit"></a>

## Exit command
The tag `exit` can be used to form an XML element that requests to close the process. No attribute is admitted.

#### **Example of <span style="color:#b80000">exit</span> tag**
    <exit/>

<a name="commandline"></a>

# Command-line Options

### Grounding Options 
* `--isd`, `--incremental-simpl-desimpl` enable simplification and desimplification steps during grounding.

### Output Options 
* `-t`, `--textual` prints in textual mode (same behaviour of `--output=1`), instead of the default numeric.

* `--filter` filters the specified predicates with the specified arity. Example: --filter=p1/2,p2/3.

* `--print-rewriting` prints in STDERR the rewritten program as preprocessed by IDLV.

### Statistics Options

* `--time` the system prints the grounding time of each rule.

* `--istats` the system displays incremental grounding statistics.

### General Options

* `--help` the system prints this guide and exit.

* `--stdin` the system reads input from standard input _(default)_.

* `--mode` set the execution mode:
  * `0 = Console`: the user provides commands via standard input.
  * `1 = Server`: the user provides commands via a connection over the IP and port numbers at which the system is reachable.

    By default `--mode` is set to `0`. 

* `--port` set the port number in server mode (by default, it is set to `4790`).

<a name="example"></a>

# Full Working Examples
A zip archive with a full working example can be download [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/idlv-incremental.zip). File included in the zip archive are listed in the following.

 * **`test`** folder containing: 
   * `recursion/recursion.*.asp`: ASP files given in input to _I<sup>2</sup>DLV_.
   * `disjunction/disjunction.*.asp`: ASP files given in input to _I-DLV Incremental_.
   * `template.xml`: it is an XML file containing all the instructions that have to be executed by _I<sup>2</sup>DLV_.
 * **`solver`** folder containing: 
   * `dlv2`: binaries of systems that integrate an ASP solver.

 
 ## Example 1 - Disjunction test case

    <load path="test/disjunction/disjunction.0.asp"/>
    <load path="test/disjunction/disjunction.1.asp"/>
    <ground run_mode="solve" solve_with="./solver/dlv2 --mode=wasp --silent -n0"/>
    <load path="test/disjunction/disjunction.2.asp"/>
    <ground run_mode="solve" solve_with="./solver/dlv2 --mode=wasp --silent -n0"/>
    <load path="test/disjunction/disjunction.3.asp"/>
    <ground run_mode="solve" solve_with="./solver/dlv2 --mode=wasp --silent -n0"/>
    <load path="test/disjunction/disjunction.4.asp"/>
    <ground run_mode="solve" solve_with="./solver/dlv2 --mode=wasp --silent -n0"/>
    <reset/>
    <exit/>


## Example 2 - Recursion test case

    <load path="test/recursion/recursion.0.asp"/>
    <ground run_mode="updateonly"/>
    <load path="test/recursion/recursion.1.asp"/>
    <ground run_mode="solve" solve_with="./solver/dlv2 --mode=wasp --silent"/>
    <load path="test/recursion/recursion.2.asp"/>
    <ground run_mode="solve" solve_with="./solver/clingo5.4 --mode=clasp --verbose=0"/>
    <reset/>
    <exit/>

 ## How to run the examples
    ./idlv-incremental/i2dlv < test/disjunction/template.xml
    ./idlv-incremental/i2dlv < test/recursion/template.xml


# Benchmarks
For more details about benchmarks performed with I<sup>2</sup>DLV check the GitHub wiki page [I<sup>2</sup>DLV](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications/wiki/Incremental-IDLV)

The benchmarks `Pacman-10`, `Pacman-20` and `Pacman-30` differ in the extension of the predicate distance, which is limited to a grid of respectively 10x10, 20x20 and 30x30 tiles. Results of the benchmark `Pacman-30` are those presented in our paper. 

## **Content Caching**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_size.png" width="455"/>|

Detailed _mmedia.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/mmedia.csv).


## **Pacman size 10**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_size.png" width="455"/> |

Detailed _pacman10.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman10.csv).


## **Pacman size 20**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_size.png" width="455"/>|

Detailed _pacman20.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman20.csv).



## **Pacman size 30**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_size.png" width="455"/>|

Detailed _pacman30.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv).

## **N-queens choice points**
_I<sup>2</sup>DLV+SOLVER WITH SIMPLIFICATIONS_ | _I<sup>2</sup>DLV+SOLVER WITHOUT SIMPLIFICATIONS_
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/nqueens_choicePoints_isd.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/nqueens_choicePoints_no_isd.png" width="455"/>

# Additional Material

<a name="encodings"></a>

## Encondings
The encodings used in the plots are available online - [Download encodings](https://www.mat.unical.it/pacenza/storage/incremental-idlv/encodings/encodings.zip)

<a name="csv"></a>

## CSV data
All the data used in the plots can be found at the following links.
* [mmedia.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/mmedia.csv)
* [pacman10.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman10.csv)
* [pacman20.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman20.csv)
* [pacman30.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv)

<a name="team"></a>

# Core Team [<img src="https://link.springer.com/springerlink-static/images/svg/email.svg" alt title="Send e-mail" width="20" height="20" />](mailto:calimeri@mat.unical.it,ianni@mat.unical.it,pacenza@mat.unical.it,perri@mat.unical.it,zangari@mat.unical.it)

* Francesco Calimeri
* Giovambattista Ianni
* Francesco Pacenza
* Simona Perri
* Jessica Zangari
