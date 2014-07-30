## Running the Pipeline

WARNING: The pipeline analysis for larger data sets can take many, many hours, so set it up on a computer you can leave running uninterrupted (you can still do other tasks on the computer, though I often turn off the screen and come back later), or make use of the screen command (see below)  

Change to the RedDog directory, then at the command prompt, enter:

module load python-gcc/2.7.5

You only need to load the module once per login session.  Once the module is loaded (almost immediately), enter:

rubra RedDog --config RedDog_config 

This will print out all the stages as they will be run and is useful for confirming the details of a run before commencing it. To actually run the pipeline, enter:

rubra RedDog --config RedDog_config --style run

If your connection to VLSCI is broken during the run, don't panic. Just log back into a new session on your VLSCI account and rerun the above two commands again. The pipeline should restart at the stage the pipe was at before the connection was broken. (If it doesn't, email me)

If you want a flowchart (though only svg files are currently available - open with any browser):

rubra RedDog --config RedDog_config --style flowchart

You can also run the pipeline using the 'screen' command at the command prompt:

screen       
 
This opens a new screen connection in the same terminal session, and you will get the 'welcome' message. You will be in the same directory as when you entered 'screen'. If you do want to run the pipeline in the screen session, you will have to do the two following steps when you start a new screen session:

module purge<br>
module load vlsci

Then change to the RedDog directory (using 'cd'), load the python module as usual, and then launch the pipeline. 

You can detach from the screen by entering crtl-a d (hit 'a' while holding the 'control' key, then hit 'd' by itself). This will return you to the main session you logged on with. You can exit this (and turn off your computer and go home) and the pipeline will continue to run in the 'screen' session. 

To re-attach to the session, just type in screen -r to recover the session.  You can do this from any computer, but do remember to detach if you are just checking from home, for example. Screen sessions will keep running even if your connection to VLSCI is broken for some reason. For more details on screen, including running more than one screen session and naming sessions, look at the following: [screen quick_reference](http://aperiodic.net/screen/quick_reference)

There is one important caveat to using screen; it does not hold a record of the lines as it goes so you can't scroll back to examine an error for example.<br>

[Home](https://github.com/katholt/RedDog/wiki#reddog-v049---instruction-manual)<br>


