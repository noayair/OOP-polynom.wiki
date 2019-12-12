Function_GUI can hold a collection of functions, write and read the functions to file and show them on GUI.

1. Constructor:
* consists of linked list of functions.

2. function:
* **initFromFile-** Read from file.
* **saveToFile-** Save functions in given file.
* **drawFunctions-** Function that get parameters and draw the functions.
                  width - the width of the window - in pixels
                  height - the height of the window - in pixels
                  rx - the range of the horizontal axis
                  ry - the range of the vertical axis
                  resolution - the number of samples with in rx: the X_step = rx/resulution.
* **drawFunctions(String json_file)-** Function that read the parameters from a json file.
                                   json_file - the file with all the parameters for the GUI window.

additionally We also have "Unit test" for Function_GUI.