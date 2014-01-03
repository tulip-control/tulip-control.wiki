This page provides idioms, conventions, and other notes concerning code style.  When these are sufficiently popular or demonstrated effective, they should be moved to the Developer's Guide ([recent release](http://tulip-control.sourceforge.net/doc/dev_guide.html)), i.e., `doc/dev_guide.rst` in the source tree.

***

For verbatim extraction of code into documentation, we use the following approach. The start-after and end-before options of the [literalinclude directive](http://sphinx.pocoo.org/markup/code.html#directive-literalinclude) allow finding lines automatically, based on a label.  To ensure distinctiveness of such labels (which can be an arbitrary string in the source file), use something like

    #@foobar@
    ...some awesome code...
    #@foobar_end@

That is, the `@` symbol defines a block label in the comment by convention.

***

## Branching and forking

1. If you can work directly in master branch without making the existing
API too volatile, then do so.

2. Small, quick turnaround changes, anything involving more than one
person, or anything which may be a long-term branch (e.g., ones
concerning backwards compatibility) should happen as a branch on the
main repo.

3. Large changes by a single person and external contributions should be
made via fork-and-pull-requests.

An important test about whether or not you should follow option 1 is
whether your changes break existing code.

***

## Issue labeling

This section may eventually be moved to an independent page, given its general relevance to users.  It was arrived at beginning in an [email thread](https://sourceforge.net/p/tulip-control/mailman/message/31795319/) on the [tulip-control-discuss mailing list](https://sourceforge.net/p/tulip-control/mailman/tulip-control-discuss/), which is not public.

[Issues](https://github.com/tulip-control/tulip-control/issues) are labeled according to the following meanings, in order of priority.

- **bug**: developers must read this, and these must be assigned to someone.

- **enhancement**: something not present but could be, including arguments for and against its inclusion.  "enhancement" issues should be concrete, and possibly (eventually) have a corresponding reference implementation.

- **discussion**: more open-ended than "enhancement".  This could act as the first label for issues "not otherwise specified", which may later be re-labeled, assigned, etc.

- **wontfix**: a known bug for which there are no plans of correction.

- **invalid**: mistaken issues, because I am not aware of a way to delete issues.