The purpose of this page is to document goals and designs for ensuring that the `polytope` subpackage is easy to use independently of most other parts of TuLiP.  The motivation is that, as far as I (Scott Livingston) know, there is no other general Python package for polytope computations.

## Goals

In no particular order,

1. Create a file format for reading and writing `Polytope` objects.
  * Previously this has been accomplished in an ad hoc fashion using [pickle](http://docs.python.org/2.7/library/pickle.html) or NumPy NPZ files (cf. [NumPy IO documentation](http://docs.scipy.org/doc/numpy/reference/routines.io.html)).
  * **Proposal (sketch):** Use a pickle or NPZ file as a container.  The contents are predictable and include at least a format version number.  While collections of `Polytope` objects can be in a single file, if there is one `Polytope`, then the file may be used to instantiate a new `Polytope` instance.

2. Restructure the package to be more object oriented with memory efficiency in mind. It is suggested that the separate `Polytope` and `Region` classes be replaced by a single `Polytope` class. A `Polytope` object represents a (possibly non-convex) polytope comprised of convex polytopes.

The current implementation operates at the basic level on convex polytopes using convex optimization.
So it might be advantageous to:

- rename `Polytope` to `ConvexPolytope` to be explicit and recommend that users use it only if they want to enforce convexity or have special interest in detailed handling of geometric operations.

- rename `Region` to `Polytope` and expose that as the main object of computation. A `Region` currently is a non-convex polytope which is represented as the disjoint union of convex polytopes. In that respect a `Region` is a partition of a set into `ConvexPolytope` objects. As such it can also contain adjacency information, which could help optimize some operations. For this reason it could be subclassed from the `MetricPartition` class, however it will be specialized and optimized for polytope operations, so it is presumably better to keep it as a separate `Polytope` object. Other reasons for keeping it separate is that usually want polytopes to be connected and could provide `separate` as a method for that purpose. In any case, if it proves a better design choice in the future, we can subclass it from `MetricPartition`. So eventually a `SymbolicPartition` will be a partition of a Euclidean space subset into `Polytope` objects, which themselves are connected partitions comprised of `ConvexPolytope` objects.

These are stored as a list of matrices, in halfspace representation. Some possible magic methods are:

- `__contains__` for checking if a point is inside the polytope. It may be possible to make this function accept a matrix whose columns are the points, for vectorization purposes.
- `__le__`, `__ge__`, `__lt__`, `__gt__` operations for comparing `Polytopes` with each other with respect to the subset relation.
- `__add__` for Minkowski sum
- `__sub__` for set difference
- `__and__` for set intersection
- `__or__` for set union
- `__div__` for projection
- `__len__` return the number of convex polytopes comprising this `Polytope`
- `__copy__`

and `@property`:

- `dim`
- `volume` (calculated on first access)
- `x` maximum Chebyshev center (calculated on first access)
- `r` maximum Chebyshev radius (calculated on first access)
- `bbox` (calculated on first access)
- `fulldim` (calculated on first access)

other methods:

- `is_convex`
- `is_empty`
- `reduce`
- `envelope`
- `extreme`
- `qhull`
- `plot` for plotting in given axes (or `gca` in case no axes provided)
- `text` to annotate with text the plot, placed at the given point, or at the Chebyshev center if none provided.

and hidden attributes:

- `_polytopes` list of H representations of convex polytopes comprising this `Polytope`

The methods involving substantial code are suggested to be wrappers of functions, to reduce memory usage when a large number of instances are created.

The polytope package provides computational geometry facilities, so it is better that it remain agnostic of atomic propositions. Therefore the existing `Region.list_prop` attribute will probably be better defined after importing `polytope` in `tulip` and subclassing the `Polytope` object, adding information about annotations.

`Polytope.from_box` can be replaced by the `box2poly` function.

Functions:

- `separate`
- `are_adjacent`
- `box2poly`