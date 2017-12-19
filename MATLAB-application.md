
## Troubleshooting
The following is a list of possible errors the MATLAB application could give. The errors below are displayed as "Error msg. #" in the MATLAB command window.

* Error msg. 1: Folder could not be made. To save simulation time, computed distance between cells are stored as .mat files in a subfolder "./data/dist_matrix_hex" of the root directory from which the application is run (typically the current directory in MATLAB). If this folder does not exist, MATLAB will attempt to create such a folder. The error message indicates that the folder could not be created. 
**Possible solution**: Check whether you have permission to edit the folder, possibly as admin.

Other errors might include:
* Unable to run the simulation after installing as app into MATLAB. Pop-up window displays "Function '(filename)' in the current folder shadows the app. There is a function in the current MATLAB folder that has the same name as the application. **Solution**: Either change folder or change the name of the function.