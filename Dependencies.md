Required and Recommended Dependencies of TuLiP v1.0
====

This page aims to keep track of dependencies of TuLiP v1.0. Feel free to add dependencies or modify this page. Information on where to obtain these dependencies and what type of license they require might be particularly useful. 


Solvers
-------

In what follows synthesis tools and model-checkers are referred to as solvers. In most of the cases TuLiP just provides an interface to the corresponding tool and the tool itself should be separately downloaded and installed unless mentioned otherwise.

#### Main Solvers ####
* [gr1c](http://slivingston.github.io/gr1c/)
* jtlv : comes with TuLiP distribution, no additional installation needed, requires java version 1.6 or newer to run.
* Explicit game solvers for LTL fragments (by Eric)


#### Additional Solvers ####
* [nuSMV](http://nusmv.fbk.eu/)
* [spin](http://spinroot.com/spin/whatispin.html)

Required (Core)
---------------

* python (version 2.7 or newer) (Canopy Express - Anaconda)
* numpy and scipy (Canopy Express - Anaconda)
* [cvxopt](http://cvxopt.org/)
* [networkx](http://networkx.github.io/) (Canopy - Anaconda)
* [pyparsing](http://pyparsing.wikispaces.com/) (Canopy - Anaconda)

A note from one of Richard's earlier emails: "we should make sure that "core" TuLiP can be run with nothing more than [EPD Free](https://enthought.com/products/epd/package-index/) (superseded by [Canopy Express](https://www.enthought.com/products/canopy/package-index/)) if at all possible.  This will make the package *much* more usable." Currently, we have three core dependencies, namely cvxopt, networkx and pyparsing, that are not part of Canopy Express, the free version of Canopy. [Anaconda](http://docs.continuum.io/anaconda/) is an alternative free scientific python distribution. Some others can be found [here](http://www.scipy.org/install.html). If you know of other python distributions (free for general public), please list them here.


Recommended
-----------

* GLPK (for faster and more accurate solutions to optimization problems)
* matplotlib (for visualization)
* pydot (for visualization)
* PyYAML (for more organized input format/problem description for facilitating reuse)