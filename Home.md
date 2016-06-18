# Home

_I-DLV_ is an ASP instantiator that native support the [ASP-Core-2](https://www.mat.unical.it/aspcomp2013/files/ASP-CORE-2.03c.pdf) standard language. _I-DLV_ instantiation strategy is based on semi-naive database techniques for avoiding duplicate work which proved to be reliable and efficient over a huge number of scenarios, especially when domain extensions are very large.

# Installation
You can download the latest stable release of _I-DLV_ in the [release section of github](https://github.com/DeMaCS-UNICAL/I-DLV/releases) or you can compile it.

In order to compile _I-DLV_ [boost-1.55](http://www.boost.org/doc/libs/1_55_0/doc/html/bbv2/installation.html) and g++-4.8 (or more recent) are required.

If all libraries have been installed just type:

        make

If everything goes well you can find the executable program in the _build/release_ folder.

# Usage

You can use _I-DLV_ easily interoperates with the state-of-the-art solvers [wasp](https://github.com/alviano/wasp) and [clasp](http://potassco.sourceforge.net/).

Then if wasp or clasp has been downloaded just type:

    ./idlv --silent [filename [filename [...]]] | ./wasp

or

    ./idlv --silent [filename [filename [...]]] | ./clasp


If you want to examine the ground program in textual format instead the numerical format just type:
 
    ./idlv --silent --t [filename [filename [...]]]


# Options

###Input options 


### Output options 


### Grounding options 


### General options

# Annotations

#Core Team
* [Francesco Calimeri](https://www.mat.unical.it/calimeri) 
* Davide Fuscà
* Simona Perri
* Jessica Zangari
