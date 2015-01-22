This page provides idioms, conventions, and other notes concerning code style.  When these are sufficiently popular or demonstrated effective, they should be moved to the Developer's Guide ([recent release](http://tulip-control.sourceforge.net/doc/dev_guide.html)), i.e., `doc/dev_guide.rst` in the source tree.

***

For verbatim extraction of code into documentation, we use the following approach. The start-after and end-before options of the [literalinclude directive](http://sphinx.pocoo.org/markup/code.html#directive-literalinclude) allow finding lines automatically, based on a label.  To ensure distinctiveness of such labels (which can be an arbitrary string in the source file), use something like

    #@foobar@
    ...some awesome code...
    #@foobar_end@

That is, the `@` symbol defines a block label in the comment by convention.

***

## Branching and forking

temporarily saved to allow time for links to be updated.  The new section is [Committing guidelines](https://github.com/tulip-control/tulip-control/wiki/Drafts-of-code-conventions#Committing_guidelines).  Please update your references.

## Committing guidelines

**meta:**  From an email by Richard Murray on the tulip-control-discuss mailing list on 3 Mar 2014: "Not that any of this should stop people from exploring new directions in branches and trying things out.  The mechanism below will help make sure that merging back into master gets at least some level of review."

The usual conventions for the meaning of terms like "must", "should", and "may" are used below.  Cf. [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

On master branch,

1. bugfixes, corrections or additions to documentation, and trivial whitespace changes may be made without restraint;

2. substantial additions of new code must be reviewed by someone or be preceded by a ping to the mailing list to avoid redundant effort; additions must also be accompanied by unit tests or examples;

3. substantial changes must be reviewed by someone, and should include tests or examples.

In the above, changesets that are "reviewed by someone" must be on a different branch or fork before appearing on master.  An exception to all of the above is `contrib/`, which is not a part of tulip per se, and under which commits can be made without restraint.

Concerning items 2 and 3 above, what constitutes sufficient code test coverage or demonstrating examples is difficult to declare generally, so should be decided as part of review.  Notice that documentation requirements are omitted in items 2 and 3.  This is because tests and examples may provide a sort of executable documentation.

The guidelines above apply only to master branch.  Work may proceed without restraint in any branches or forks.  Creation of branches should include an email to the tulip-control-discuss mailing list indicating what the plan is for the branch.

***

## Issue labeling

This section may eventually be moved to an independent page, given its general relevance to users.  It was arrived at beginning in an [email thread](https://sourceforge.net/p/tulip-control/mailman/message/31795319/) on the [tulip-control-discuss mailing list](https://sourceforge.net/p/tulip-control/mailman/tulip-control-discuss/), which is not public.

[Issues](https://github.com/tulip-control/tulip-control/issues) are labeled according to the following meanings, in order of priority.

- **bug**: developers must read this, and these must be assigned to someone.

- **enhancement**: something not present but could be, including arguments for and against its inclusion.  "enhancement" issues should be concrete, and possibly (eventually) have a corresponding reference implementation.

- **discussion**: more open-ended than "enhancement".  This could act as the first label for issues "not otherwise specified", which may later be re-labeled, assigned, etc.

- **wontfix**: a known bug for which there are no plans of correction.

- **invalid**: mistaken issues, because I am not aware of a way to delete issues.

- **candidate**: despite a corresponding solution not appearing yet on `master` branch, at least one person considers it implemented (on a different branch or fork) and the discussion stabilized, so it is candidate to be closed/merged. (Following and quoting from emails on 31 Aug 2014 that led to this label on the tulip-control-discuss mailing list.)

## Draft coding style

The purpose of this section is to collect new coding styles under consideration before they are added to the official [TuLiP Developer's Guide](http://tulip-control.sourceforge.net/doc/dev_guide.html).

### Whitespace, blank-lines
Whitespace used to preserve indentation on blank lines should be regarded as trailing whitespace, as expounded by Ioannis in [a message](https://sourceforge.net/p/tulip-control/mailman/message/32903471/) on the tulip-control-discuss mailing list.  (N.B., the archives of that mailing list are not available for anonymous reading.)

### Inline imports
As recommended by @johnyf in [issue 94](https://github.com/tulip-control/tulip-control/issues/94#issuecomment-52112823), imports that are made inline (i.e., within functions that need them) should have a comment placed near the top of the file. E.g., [line 63 of abstract/discretization.py as of 537249](https://github.com/tulip-control/tulip-control/blob/5372498b6dfa5eec912a4e65142d9d44598303b5/tulip/abstract/discretization.py#L63)