
The `SuperCell` object handles settings of a unit cell.
Only the lattice vectors and their corresponding super cell
is contained in this object.

The super cell can be understood as a unit cell object with
attached auxilliary information about its super cell range.

## Creating a super cell

Super cells are created simply by passing either of 3 cell
options:

1. Pass a `cell` 3x3 matrix where `cell[i,:]` is the _i_th
   lattice vector.
2. Pass a `cell` vector of length 3 which corresponds to a diagonal
   Cartesian unit cell with the diagonal elements.
3. Pass a `cell` vector of length 6 which corresponds to a skewed
   unit cell with _a_, _b_, _c_, _alpha_, _beta_, _gamma_ 
   as commonly defined.

The object also contains information regarding the size of the auxiliary
super cell. I.e. it knows the number of neighbouring interaction cells.
When creating an object an optional keyword (`nsc=[<int>]*3`) is allowed
which describes the total number of interaction cells.
Initialising a `SuperCell([5,10,20],[5,3,1])` yields a super cell as shown below.

[[python-supercell.png]]

Note that the integers describe the _total_ number of auxiliary cells and _not_
only in one direction. This means that `nsc` must only contain uneven numbers
(an error is raised if any even integers are used).


<!---
Local variables for emacs to turn on flyspell-mode
% Local Variables:
%   mode: flyspell
%   tab-width: 4
%   indent-tabs-mode: nil
% End:
-->
