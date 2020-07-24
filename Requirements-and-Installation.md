# Requirements
## Hardware
This program was written for a supercomputer Cray system that uses the Bright Cluster Manager, running SUSE Linux Enterprise Server. 

However, it can also be run locally by changing a very short portion of the code, which will utilize multiprocessing for its execution. I would recommend at least 16 GB of RAM for this program, as the water test files will utilize that fully.

## Software
This is a python script written for Python 3.7 using the Anaconda distribution. Other distributions will likely work, but you will need the numpy library.

# Installation and Basic Execution
Clone this repo into where you want it to be executed, using `git clone https://github.com/mvee18/FCPlot.git` If you wish to run it locally, then you can simply execute the python script using `python main.py` from the commandline. [Some parts of the code need to be commented out, but this will be changed once commandline args are added.]

Running on a supercomputer requires the use of a job scheduler. The supercomputer that this program was built for uses PBS (Portable Batch System). As a result, from the commandline, `qsub fcplot.pbs` can be used, but the specific job options may need to be changed depending on your hardware specifics.