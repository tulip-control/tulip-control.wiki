Broad goal and design considerations
------------------------------------

Create a generic specification class that provides all features that would be expected for the purpose of formally describing complicated behaviors of dynamical systems. Alternatively, provide a Python (sub)package that is a one-stop-shop for specification representations.  (Consult summaries below.)  Coherence in using the various types of specifications should be maintained as much as possible except where doing so offends the corresponding theory.

The two major categories of things using specifications in TuLiP are (a) users and (b) solvers.  Regarding (a), the usual design concerns for user interfaces apply.  Regarding (b), the demands are as multifarious as the external tools with which TuLiP interfaces.


Issues
------

- treatment of time:
    - always uniform discrete, non-uniform discrete, continuous, or some combination?
    - semantics of time?  E.g., how should evolution of a finite automaton govern motion of a double integrator (that lives in R^2)?

- Should language recognizers (* or \omega-automata) be available for use as specifications?

- There is an obvious trade-off between flexibility and difficulty of parsing specifications.  Indeed, if we allow arbitrary LTL strings, then determining which of a special fragment the formula belongs to is hard, for instance, due to difficulties in simplifications (finding tautologies by SAT solving).  Further, this is only more difficult for reactive synthesis (QSAT?).


Summary of mass-unification approach
------------------------------------

In the "mass unification approach", there is an abstract Specification class from which all types of specifications are derived.  The Specification class also provides a collection of common virtual methods that would be reasonably expected of most specifications. E.g.,

    :::python
    Specification.env_vars()  # empty in case of deterministic or stochastic problems
                 .sys_vars()

I propose the following hierarchy (ancestry indicated by indentation).

* Specification
    * Deterministic:
        * LTL  # This one is easy due to tools like LTL2BA or LTL2DSTAR
    * Stochastic
        * PCTL  # ...or some restriction thereof?
    * Reactive
        * GR1


Summary of toolbox approach
---------------------------

Similar to mass-unification except that there is no preordained hierarchy.  There is a specification subpackage (within tulip) that has a flat layout of modules.  Each module defines a specification class and variants thereof.  The classes in each module may inherit from other classes in other specification modules.

This approach does not necessarily require more awareness from the user.  E.g., there could be an "input" module that provides abstracts interactions with several specification types at once.  This "input" module could also parse TuLiP data files, e.g., allowing code like

    :::python
    from tulip.specification.input import read_spec
    import tulip.specification.maps as smaps
    
    with open("foo.spc") as f:
        phi = read_spec(f.read())
    
    print smaps.ltl2ba(phi)