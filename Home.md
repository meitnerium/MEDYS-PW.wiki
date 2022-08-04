Welcome to the MEDYS-PW wiki!

# Code compilation

Compilation of the code can be done with the following command : 

- aclocal 
- mkdir ./build-aux
- automake --add-missing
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
- Enter the atomic number for this atom:1
- Enter the label for this atom: <H >
- Enter the Cartesian coordinates for one of these atoms:
   --> 0 0 -0.7
- Is this correct? <YES>
- Which? <LIBRARY>
- Which one? <return to menu> 28
- Is this correct? <YES>
- Which? <PROCEED>
- Which? <PROCEED>
- Which? <ADD>
- Enter the atomic number for this atom:1
- Enter the label for this atom: <H >
- Enter the Cartesian coordinates for one of these atoms:
   --> 0 0 0.7
- Is this correct? <YES>
- Which? <LIBRARY>
- Which one? <return to menu> 28
- Is this correct? <YES>
- Which? <PROCEED>
- Which? <PROCEED>
- Which? <PROCEED>
- Is EVERYTHING now correct? <YES>
- Reorder atoms for geometry optimization? <YES> NO
- Enter the title:
 --> H2
- 2 (for SCF calculation)
- Do you want a closed shell calculation ? <YES> 
- Is this correct? <YES>
- Would you like to change the default program parameters? <NO>
  Input a title: <Default SCF Title>
 --> H2
-  5) Set up job control
- 1) Job control for single point or gradient calculation
- 1) single point calculation
- select 2) [X] SCF and then      1) (Done with selections)
-  8) Exit
- 7) Exit the input facility

Colinp will create various input file. In the same repertory, run the command runc. A collection of output file will be created. The next step is to prepare electron integral file. In the WORK repertory, run iwfmt.x > integral_1e_2e.dat, using files aoints and aoints2. Choose  Print 1e integral record structure (1) as option. 

# Preparation of the input
create a directory and enter them. Create the directory BASIS/H2/1.
- mkdir -p BASIS/H2/1
Copy file WORK/integral_1e_2e.dat, argosls.sp and mocoef_scf.sp from columbus calculation in this repertory. 

# Interpretation of results









