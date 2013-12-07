The Temporal Logic Planning (TuLiP) Toolbox is a collection of Python-based code for automatic synthesis of correct-by-construction embedded control software.

Overhaul structure
==================
These are the basic elements of TuLiP v1.0, along with the people who are taking primary responsibility for implementation.  Feel free to turn these into links to wiki pages to put notes on plans for the class/function.

[Dependencies](Dependencies)

User interface
--------------

* `synthesize()`. Desired capabilities and relevant issues:
    * Automatic selection of output type of transition system based on given arguments.
    * Inference of system variables and corresponding domains from a given (incomplete) LTL formula and labeled transition system.
    * Available as `tulip.synthesize` or `from tulip import synthesize`.

Classes
-------
* [Transition systems](Transition systems) (Ioannis)
* [Specifications](overhaul_planning_specifications) (Scott)
    * This work will be contained at the level of or under `tulip.spec`.
    * Temporal logic formula syntax; **update:** the wiki page https://sourceforge.net/p/tulip-control/wiki/TL_formula_syntax has been deleted.  The normative source of specification syntax is under `doc/` in the repository, in particular `doc/specifications.rst`.
* Hybrid systems (Necmiye) (preliminary version committed) 
* MDP (Nok??)

Functions (modules and subpackages)
---------
* Rewards, optimization (Eric)
    * Pre-requisites: Transition system and Hybrid system
    * abstraction2costs: pre-reqs +2 weeks
    * add_costs, choose_solver, check_solver: pre-reqs +1 week
* Polytope operations (Scott, Necmiye)
    * from_box: (preliminary version committed)
* Synthesis interfaces: JTLV (TBD), gr1c (Scott), SPIN (TBD), NuSMV (TBD)
    * Pre-requisites: Transition systems and specifications
* [Abstraction operations](Abstraction operations) (Necmiye): prop2part, discretize, "get input"
    * prop2part: (preliminary version committed)
    * discretize: incorporate code from TuLiP 0.x, Fei and Petter
        * Prerequisites: Transition system, working version of robot_discrete
        * Functionality in TuLiP 0.4: pre-reqs + 2 weeks
        * Additional code: pre-reqs + 4 weeks
    * get_input:
        * Prerequisites: discretize
        * get_input for different discretization functions: pre-reqs + 2 weeks
* Later:
    * optimization interfaces,
    * [SMT-LIB](http://www.smtlib.org/) interfaces -- simple interfaces already exist for Yices and [CVC4](http://cvc4.cs.nyu.edu/).
    * simulation,
    * visualization.

Repository structure
====================
* README
* contrib/ - standalone code that works with TuLiP
    * aes/ - aerospace electric systems
    * optsyn/ - optimal synthesis
* doc/ - package documentation
* examples/ - working examples
    * robot_{discrete,continuous,disturbance} - simple 6 cell robot examples
* tests/ - unit tests
* tulip/ - main python directory
    * `__init__.py` - package initialization; add imports to working code here
    * transys.py - transition system class
    * spec.py - specification class
    * hybrid.py - hybrid systems class
    * reward.py - reward functions (for optimization)
    * abstract/ - functions for doing system abstractions
        * discretize.py, prop2part.py
    * polytope/ - polytope class and utilities
    * gr1cint.py, jtlvint.py, etc - interfaces to synthesis tools
    * gridworld.py - functions for creating grid worlds
    * rhtlp/ - subpackage for implementing receding horizon temporal logic planning
* old/ - archived files that are no longer used, but might be scavenged for code