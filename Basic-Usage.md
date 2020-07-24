# Usage
On the previous page, we discussed the most basic usage. The program has the force constants for water already installed. Most likely, you would like to run it on your own molecules.

## Requirements
In order to do so, the program **requires a fort.15, fort.30, and fort.40 file in the fort_files directory.** Simply overwrite the program's fort files with your own. 

(If you don't know what this is, refer to <i>SPECTRO: A Theoretical Spectroscopy Package</i> Jan 1994.) 

Ensure that the top line is included, as this is also necessary for proper execution of the program.

## Running the Program
Once you have overwritten the fort files with your own, then utilize the PBS script to submit the job. This can be accomplished with `qsub fcplot.pbs` from the commandline, and the program should run.