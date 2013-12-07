Note: under construction

The following are changeset comments from my branch (before copying to overhaul).

currently supported
===================
Class hierarchy (normal linestyle is inheritance, dotted is usage as an object within the class)

![hierarchy](https://raw.github.com/wiki/tulip-control/tulip-control/img/hierarchy.png)

Todo: briefly explain what is available and what not.

Examples created by transys_test.

![FTS](https://raw.github.com/wiki/tulip-control/tulip-control/img/test_fts.png)
![openFTS](https://raw.github.com/wiki/tulip-control/tulip-control/img/test_ofts.png)
![BA](https://raw.github.com/wiki/tulip-control/tulip-control/img/test_ba.png)

minimal examples
================
closed TS

    :::python
    fts = ts.FTS()
    fts.states.add_from(['s0', 's1'] )
    fts.states.add_initial('s0')
    
    fts.atomic_propositions.add_from({'green', 'not green'})
    fts.atomic_propositions.label_state('s0', {'not green'})
    fts.atomic_propositions.label_state('s1', {'green'})
    
    fts.transitions.add('s0', 's1')
    fts.transitions.add('s1', 's0')
    
    if save_fig:
        fts.write_pdf_file('small_fts.pdf')

and a BA
    :::python
    ba = ts.BuchiAutomaton()
    ba.states.add_from({'q0', 'q1', 'q2'})
    ba.states.add_initial('q0')
    ba.states.add_final('q1')
    
    # TODO auto negation alphabet closure ?
    #aps = {'true', '!green', 'green'}
    #a = powerset(aps)
    
    true = frozenset([True])
    green = frozenset(['green'])
    not_green = frozenset(['not green'])
    ba.alphabet.add_from([true, green, not_green] )
    
    ba.transitions.add_labeled('q0', 'q0', true)
    ba.transitions.add_labeled('q0', 'q1', not_green)
    ba.transitions.add_labeled('q1', 'q1', not_green)
    ba.transitions.add_labeled('q1', 'q2', green)
    ba.transitions.add_labeled('q2', 'q2', true)
    
    if save_fig:
        ba.write_pdf_file('small_ba.pdf')

product of (closed) TS x BA
===========================
![FTS](https://raw.github.com/wiki/tulip-control/tulip-control/img/small_ba.png)
![FTS](https://raw.github.com/wiki/tulip-control/tulip-control/img/small_fts.png)
![FTS](https://raw.github.com/wiki/tulip-control/tulip-control/img/prod.png)

implemented: transitions uniquely identified by label combination
======================

By definition from now on, transitions identified by
the combination of labels (e.g. sys_actions and env_actions)
used to annotate the transition.

Transition creation, removal and labeling tightly controlled
by Transitions.add, remove, remove_from
and LabeledTransitions .remove_labeled, label, relabel, add_labeled,
add_labeled_from

Transitions class checks if label annotations are defined,
via __transition_label_def__, __transition_label_order__
which define the particular action sets /alphabets available
in each class (e.g. a closed TS has a single action set,
an open TS has a sys_actions and an env_actions set,
an automaton has an alphabet set, and other custom
combinations are easy to create in 10 lines, using the
building blocks provided).

post, pre (and single versions) for states

added more complete comments to methods of
States, Transitions, APs, Actions, FTS, Alphabet.

Examples for most of the available methods
added to test_transition_system.

dot export for open/closed fts, automata
========================================
Implemented common dot support for all classes.

Requires pydot:
   https://code.google.com/p/pydot/

Uses conversion networkx.to_pydot().
Note two things:
1. networkx.multidigraph.write_dot saves to dot using pygraphviz,
but pydot has been preferred as providing much richer set of
functions. However, these are not used. Node/edge labels,
shapes, styles are all set as keyword annotations in a new
networkx graph, which is then converted to pydot.
2. pydot provides export directly to pdf, etc. so no need
to export to dot and then issue intermediate shell commands
(pydot takes care of that).

So still working with networkx while setting dot attributes,
which makes life easier in terms of the variety of different
functions used (i.e., direct reference to pydot is minimized,
apart from just the final write_dot, write_pdf etc.).
This also allows freedom to easily switch backend in the future,
if we want to replace pydot.

Added examples exporting FTS, open FTS, BA to PDFs.

implementation details /architecture discussion
------------------------------------------------
Conversion is defined in LabeledStateDiGraph, although no labeling
actually exists for states or transitions of this class.
LabeledStateDiGraph is intended as a superclass only,
not to be instantiated itself.

FTS, open FTS, automata do have labeling briefly defined
in 1-line during __init__, by a dict. So they enable export.
Still, the export code is none of the above classes.

Exporting methods are defined in States, LabeledTransitions
and  called by the export method of LabeledStateDiGraph
to format states and transitions,
based on the labeling and formatting defined in the
respective FTS, open FTS, and automata classes.
Look for States.__dot_str__ (and LabeledTransitions.__...),
which does the formatting, LabeledStateDiGraph.__to_pydot__,
.dump_dot, dot_str, write_dot_file, write_pdf_file
and the formatting definition using __state_label_def__,
__transition_label_def__, dot_node_shape in FTS, open FTS, automata.

Other notes
============
* I have started feeling that transys should break into subpackages for building blocks, transition systems, automata and finite state machines.
* Apologies for still using {} for sets, but the code will become unreadable otherwise.
Does anyone know of a workaround to add {} functionality in python 2.6 ?
Please let me know if I need to fix them by changing to set([...] ).