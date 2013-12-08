This page provides idioms, conventions, and other notes concerning code style.  When these are sufficiently popular or demonstrated effective, they should be moved to the [Developer's Guide](), i.e., `doc/dev_guide.rst` in the source tree.

***

For verbatim extraction of code into documentation, we use the following approach. The start-after and end-before options of the [literalinclude directive](http://sphinx.pocoo.org/markup/code.html#directive-literalinclude) allow finding lines automatically, based on a label.  To ensure distinctiveness of such labels (which can be an arbitrary string in the source file), use something like

    #@foobar@
    ...some awesome code...
    #@foobar_end@

That is, the `@` symbol defines a block label in the comment by convention.
