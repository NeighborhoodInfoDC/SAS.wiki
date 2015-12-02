Welcome to the NeighborhoodInfo DC SAS resources wiki!

## 12/2/2015 - Revised basic defaults for local and remote libraries
Updated standard setup so that remote libraries are **read-only** unless doing a **remote batch submit**. A remote batch submit whenever you run a SAS batch submit with a program saved on SAS1, that is either: 
* Running a batch submit in a local (PC) session with a program saved in an L: drive library.
* Running a batch submit in a remote (SAS1) session with a program saved in an F: drive library.

Additionally, for a **local session** (both interactive and batch), default is to read data sets and autocall macros from the local (D:) library first, and L: second. For macros, this allows you to make local changes to your D: library macros for testing. 
