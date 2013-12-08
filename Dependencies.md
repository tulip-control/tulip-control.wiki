## Required and Recommended Dependencies of TuLiP v1.0

This page aims to keep track of dependencies of TuLiP v1.0. Feel free to add dependencies or modify this page. Information on where to obtain these dependencies and what type of license they require might be particularly useful. 


### Solvers

In what follows synthesis tools and model-checkers are referred to as solvers. In most of the cases TuLiP just provides an interface to the corresponding tool and the tool itself should be separately downloaded and installed unless mentioned otherwise.

#### Main Solvers ####
* [gr1c](http://slivingston.github.io/gr1c/)
* jtlv : comes with TuLiP distribution, no additional installation needed, requires java version 1.6 or newer to run.
* Explicit game solvers for LTL fragments (by Eric)


#### Additional Solvers ####
* [nuSMV](http://nusmv.fbk.eu/)
* [spin](http://spinroot.com/spin/whatispin.html)

### Required (Core)

* python (version 2.7 or newer) (Canopy Express - Anaconda)
* numpy and scipy (Canopy Express - Anaconda)
* [cvxopt](http://cvxopt.org/)
* [networkx](http://networkx.github.io/) (Canopy - Anaconda)
* [pyparsing](http://pyparsing.wikispaces.com/) (Canopy - Anaconda)

A note from one of Richard's earlier emails: "we should make sure that "core" TuLiP can be run with nothing more than [EPD Free](https://enthought.com/products/epd/package-index/) (superseded by [Canopy Express](https://www.enthought.com/products/canopy/package-index/)) if at all possible.  This will make the package *much* more usable." Currently, we have three core dependencies, namely cvxopt, networkx and pyparsing, that are not part of Canopy Express, the free version of Canopy. [Anaconda](http://docs.continuum.io/anaconda/) is an alternative free scientific python distribution. Some others can be found [here](http://www.scipy.org/install.html). If you know of other python distributions (free for general public), please list them here.


### Recommended

* GLPK (for faster and more accurate solutions to optimization problems)
* matplotlib (for visualization)
* pydot (for visualization)
* PyYAML (for more organized input format/problem description for facilitating reuse)

***

## Concerning dependencies before version 1.0

Here is a first cut on classifying dependencies for version 0.4a.

### Required (Core)

* python (version 2.5 or newer)
* [numpy and scipy](http://numpy.scipy.org/) (EPD)
* [matplotlib](http://matplotlib.sourceforge.net/), at least version 1.1 (EPD) (maybe not core but we need to modify examples if we declare so)
* [pyparsing](http://pyparsing.wikispaces.com/) (EPD)
* [cvxopt](http://abel.ee.ucla.edu/cvxopt/)
* java (version 1.6 or newer)

Packages labeled with "(EPD)" are available as part of the [http://enthought.com Enthought Python Distribution].  If you don't already have ipython and scipy installed, using the EPD distribution will save you a lot of time.  The (free) EPD-lite distribution together with cvxopt and pyparsing is sufficient to run TuLiP.

### Recommended because of additional functionality related to control synthesis

* [yices](http://yices.csl.sri.com/) (for receding horizon planning and Aircraft Electric Systems (AES) problems)
* [gr1c](http://slivingston.github.com/gr1c) (for live simulations, gridworld compatible - I think incremental synthesis methods will be integrated soon, not in 0.4a as of 12/1/12.)
* [spin](http://spinroot.com/spin/whatispin.html) (for non-reactive synthesis, gridworld benchmarks)
* [NuSMV](http://nusmv.fbk.eu/) (for non-reactive synthesis, gridworld benchmarks)
* [NetworkX](http://networkx.lanl.gov/index.html) (for now required only due to AES - will be part of core after automaton overhaul)

### Recommended because of speed-ups

* [python-graph](http://code.google.com/p/python-graph/) (for simplifying automaton - will be obsolete after automaton overhaul) 
* [GLPK](http://www.gnu.org/software/glpk/) (for faster solutions to optimization problems)
* [PyYAML](http://pyyaml.org/) (for more organized input format/problem description for facilitating reuse)

### Optional (additional functionality not directly related to control synthesis)

* [Gephi](https://gephi.org/) (visualization of large automata and discrete simulations)
* [ROS](http://www.ros.org) (to be used with tulip_ros which provides several TuLiP services through ROS)

### Optional (no loss of functionality)

* [MPT](http://control.ee.ethz.ch/~mpt/) (see [install notes](http://tulip-control.sourceforge.net/doc/install.html#mpt))
* MATLAB (due '''only''' to MPT)

### Dependencies of Examples

* autonomous_car_road (core, yices, Gephi-optional)
* example_parallelsim (core)
* robot_discrete_simple (core, Gephi-optional)
* robot_discrete_simple2 (core, Gephi-optional)
* robot_discrete_static (core, SPIN, Gephi-optional)
* robot_simple_disturbance (core, Gephi-optional)
* robot_simple_gr1c (core, gr1c, Gephi-optional) 
* robot_simple_live (core, gr1c)
* robot_simple_pwa (core)
* robot_simple_xml (core, Gephi-optional, PyYAML-optional)
* robot_simple (core, Gephi-optional)
* robot_simple2 (core, Gephi-optional)
