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