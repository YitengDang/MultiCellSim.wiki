## Possible features to add
* Graphics like the phenotype diagram to help us predict the behavior of the automaton with the set of parameters that we have chosen.
  * Plot I_max in (p,I) trajectories.
* Input initial lattice by hand (e.g. by clicking cells).
* Plot of the density of states in p,I space.
* Simultaneous plotting of both signals in the 2 signals case.

## Troubleshooting
The following is a list of possible errors the MATLAB application could give, which are not listed under "Issues". The errors below are displayed as "Error msg. #" in the MATLAB command window.

* Error msg. 1: Folder could not be made. To save simulation time, computed distance between cells are stored as .mat files in a subfolder "./data/dist_matrix_hex" of the root directory from which the application is run (typically the current directory in MATLAB). If this folder does not exist, MATLAB will attempt to create such a folder. The error message indicates that the folder could not be created.

   * **Possible solution**: Check whether you have permission to edit the folder, possibly as admin.