The purpose of this page is to document goals and designs for ensuring that the `polytope` subpackage is easy to use independently of most other parts of TuLiP.  The motivation is that, as far as I (Scott Livingston) know, there is no other general Python package for polytope computations.

## Goals

In no particular order,

1. Create a file format for reading and writing `Polytope` objects.
  * Previously this has been accomplished in an ad hoc fashion using [pickle](http://docs.python.org/2.7/library/pickle.html) or NumPy NPZ files (cf. [NumPy IO documentation](http://docs.scipy.org/doc/numpy/reference/routines.io.html)).
  * **Proposal (sketch):** Use a pickle or NPZ file as a container.  The contents are predictable and include at least a format version number.  While collections of `Polytope` objects can be in a single file, if there is one `Polytope`, then the file may be used to instantiate a new `Polytope` instance.