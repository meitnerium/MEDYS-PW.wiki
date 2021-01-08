Welcome to the MEDYS-PW wiki!

# Code compilation

Compilation of the code can be done with the following command : 

- aclocal 
-  automake --add-missing
- autoconf
- ./configure
- make

# Execution of $H_2$ exemple

In order to run a a calculation on a molecule, a quantum calculation must be done in firtt time. Using columbus, running a scf calculation for H2 can be performed with colinp command :

- colinp
- 1 for Integral program input (for argos/dalton/turbocol/molcas)
- Run the preparation program (prepinp)? (y|n) n
- Would you like to do an interactive input? <NO> YES
- Do you wish to use spherical basis functions? <YES> YES
- Use bohrs (a.u.) rather than Angstroms? <YES> YES
-  Writing input files for
 DALTON (1)      ARGOS (2)    TURBOCOL (3)
 enter your choice <1> 2
- What is the point-group symmetry?  <> c1
- Enter one of the following options:
   ADD     a set of symmetry-related atoms
   PROCEED
   QUIT
 Which? <ADD> ADD
-Enter the atomic number for this atom:1
-Enter the label for this atom: <H >
-  Enter the Cartesian coordinates for one of these atoms:
   --> 0 0 -0.7


