Overhaul planning page for abstraction operations
====


This page contains information on how discrete abstractions will be represented using the new transition system module and how these transition systems should be interpreted for different type of hybrid systems.


Defining intended interpretation for transition systems
-------------------------------------------------------

Despite the richness of the current draft [`transys` module](Transition-systems), it is insufficient in some contexts for deciding how to execute the final output of TuLiP.  For example, if a transition system is obtained as a discrete abstraction of a continuous-time system, this history must be remembered somehow in order to make the transition system useful for control in the original context with continuous-time.  Insofar as one goal of the TuLiP "overhaul" is to treat transition systems as the means of unification, adding annotation about whence and how the transition system was created in the transition system itself could be useful.  Some ideas about how this may be achieved follow.

* Create a collection of labels corresponding to methods (implemented in TuLiP) by which a transition system (TS) may be created.  These could be global constants (by convention) from the `hybrid` module, e.g., `hybrid.TS_FIXEDTIMESTEP`.  A TS object would then have an attribute that is merely equal to one of these labels, or None if no history is specified.
* Embed stuff in a dictionary that is an attribute of each TS object.

Creating transition systems
---------------------------

As for moving from transition matrices to transition systems, it will be very useful to have a constructor in TS module of the following form:

    :::python
    ofts = ts.OpenFiniteTransitionSystem()
    ofts.add_trans(a1, transmat1)
    ofts.add_trans(a2, transmat2)

where ai is an action (edge label -> possibly empty) and transmati is the transition matrix (sparse scipy matrix->possibly lil format) that corresponds to transitions that can occur on action ai. For an hybrid system, actions correspond to discrete modes (controllable or uncontrollable). 

- If add_trans is used when ofts is empty, it should create states with unique ids as integers, where the node corresponding to column/row i gets the state id i.
- If add_trans(ai,transmati) is used when ofts already has some states, it should require a transition matrix, transmati, consistent with the number of states in ofts and (i,j)^th entry of transmati being one means that an edge between state i to state j with action ai should be added. If action ai already exists, there could be a flag to allow over-writing old transmati or combining the two.

Representing hybrid/switched systems as transition systems
----------------------------------------------------------

Different types of hybrid systems will have different abstractions:

- For standard tulip (0.x) discretization (see papers by Nok), there will be a single transition matrix with empty label. All transitions are treated as deterministic (system can force that transition).
- For switching protocols (``overapproximation" in papers by Jun. Fei's work creates similar objects.), there will be multiple transition matrices, one for each mode. Edge labels correspond to modes. Here modes are the control inputs or system variables and the states should be treated as environment. Given a state and a mode, there could be a set of next states the environment can non-deterministically choose to go. This is consistent with nondeterministic transition systems Eric uses.
- For environment switching systems (see Petter's paper), there will be multiple transition matrices, one for each mode. Edge labels correspond to modes, which in this case are uncontrollable. Here modes should be treated as environment variables and the states should be treated as system variables. Once environment decides on a mode envi, from a given state, the system can deterministically choose which next state to go from the transitions labelled by envi. 
- For general hybrid systems (see HybridSysDyn class), there will be an array of transition matrices, one for each mode, which in this case is a tuple of environment and system actions (e.g, ('env_act_i','sys_act_i')). Initially supported abstraction (Oscar is working on), will be similar to the environment switching case with states being system variables. Once environment decides on a mode, from a given state, the controller can deterministically choose which next state to go. Discrete part of the control will be read from the edge label (sys_act_i); a continuous transition under the mode ('env_act_i','sys_act_i') will exist by construction.

There will be appropriate flags denoting which type of abstraction a given transition system object comes from. The way to interpret those flags should be clear from the documentation.