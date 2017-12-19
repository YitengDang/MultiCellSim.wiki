## Features to add
* Pause button. Pressing "pause" should halt the simulation, but upon pressing "run" the simulation should continue rather than start from a new initial configuration.
* Graphics like the phenotype diagram, the Hamiltonian gradient field, the entropy map, to help us predict the behavior of the automaton with the set of parameters that we have choosen.

YD: This will probably go into other apps (a separately one for each feature).
* Statistics about the simulation like p(t) or I(t).

YD: Could be integrated into the same app.

## Troubleshooting
The following is a list of possible errors the MATLAB application could give. The errors below are displayed as "Error msg. #" in the MATLAB command window.

* Error msg. 1: Folder could not be made. To save simulation time, computed distance between cells are stored as .mat files in a subfolder "./data/dist_matrix_hex" of the root directory from which the application is run (typically the current directory in MATLAB). If this folder does not exist, MATLAB will attempt to create such a folder. The error message indicates that the folder could not be created.

   * **Possible solution**: Check whether you have permission to edit the folder, possibly as admin.

If you are unable to run the simulation after installing as app into MATLAB, it could also be due to the following issues: 
* Pop-up window displays "Function '(filename)' in the current folder shadows the app. There is a function in the current MATLAB folder that has the same name as the application. 
   * **Solution**: Either change folder or change the name of the function.
* Error in one of the dependent functions (see list of dependent functions). This might be due to having a file of the same name in your MATLAB directory. 
   * **Solution**: Check whether you have any files in the current MATLAB directory which have the same name as one the dependent functions. If so, either change filename or run from a different directory.