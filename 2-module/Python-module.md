
**sids** as a module is like any other Python module, simply
issue

     import sids

to get access to **sids** in your Python script.

There are several high-class objects that are the basis for
many operations and functionality. To utilise sids there are
3 basic objects that requires attention:

 - [[Atom]|python-atom]]

   This object handles atomic information such as, 1) atomic number,
   2) atomic specie tag, 3) number of orbitals, 4) range of each orbital.

   To create a new [[Atom|python-atom]] object one can call via one
   of these methods

       C1 = sids.Atom(Z=6)
       C2 = sids.Atom[6]

    which results in a similar object.

    Any atom defaults to 1 orbital and with a negative orbital range
    to denote it being undefined.

 - [[SuperCell|python-supercell]]

   This object handles the unit cell and its replicas in the larger,
   super cell.

   The super cell contains information regarding the unit cell vectors
   and the number of super cells along each unit cell vector.

   To create a super cell

       sc = sids.SuperCell([5,10,20],[5,3,1])

   which creates a super cell of `5x10x20` Angstrom and with a super cell
   with 5 auxiliary super cells in the *x* direction (2 on each side),
   3 auxiliary super cells in the *y* direction (1 on each side) and
   only the simple unit cell in the *z* direction.

   The resulting super cell structure can be seen here:

   [[sids-python-supercell.png]]

   where the *z* direction has been removed for better visualisation.
   

<!---
Local variables for emacs to turn on flyspell-mode
% Local Variables:
%   mode: flyspell
%   tab-width: 4
%   indent-tabs-mode: nil
% End:
-->
