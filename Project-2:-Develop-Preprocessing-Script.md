## Installing Requisite Software:
* While we were able to successfully install Tensorflow onto our workstation in Project 1, and create a conda environment in which to execute commands, this doesn't account for the software needed to create a consistent base of images with which our neural network can be trained. 
* Now we need to create another conda environment, one specifically for hosting/running a script aimed at standardizing both the size, color, and background interference of the images taken. 
* Some of the software we are using is only compatible with Python 3.6 (as of this writing), and since the version of Python we have installed on our host is 3.8.3 we will need to specify the version of python we want when creating our new Conda environment (which I have called 'preproc'):\
`(base) user@hostname:~$ conda create -n preproc python=3.6`
* Now that we've created our environment with a suitable version of Python, we are able to enter the conda environment we created using the following command:\
`(base) user@hostname:~$ conda activate preproc`
* Software installation requisites and sources are always changing, and for this reason I would be wary of using the specific syntax I used, but for documentations' sake I've included the exact syntax I used to install these packages (most of it was simply installed using the default apt-get method or via pip). \
`(base) user@hostname:~$ conda activate preproc`\
`(preproc) user@hostname:~$ pip install -U scikit-learn`\
`(preproc) user@hostname:~$ pip install numpy scipy job lib matplotlib scikit-image pandas`\
`(preproc) user@hostname:~$ sudo apt-get install -y python-tqdm`\
`(preproc) user@hostname:~$ sudo apt-get install -y python-opencv`\

## Verifying Successful Software Installation:
* We are able to verify the successful installation by importing modules from these libraries in a basic python script, which will act as the starter for our Preprocessing Script:\
* First: Import Matplot Libraries for Axes3D module which we will use for plotting points:\
`from mpl_toolkits.mplot3d import Axes3D`
* Next we need to import scikit-learn libraries, which includes StandardScaler requisite for ML:\
`from sklearn.preprocessing import StandardScaler`
* We will need to import pyplot as 'plt' for later use in the script:\
`import matplotlib.pyplot as plt`
* We will need to import numpy for some linear algebra:\
`import numpy as np `
* We will import 'os' for accessing the file directory structure of the host OS:\
`import os`
* We will need to import pandas as well for data processing, and CSV file I/O:\
`import pandas as pd`
* Using pickle we can save the data we generate so that we don't have to generate it from scratch every time:\
`import pickle`
* We need to install and import opencv so that we can open and read image files:\
`import cv2`
* TQDM I've heard is a handy progress bar library, and since we will be doing beefy stuff in this project I would like a progress bar to better visualize loading times. \
`from tqdm import tqdm`
* Finally, lets import Pathlib to view stored image files for preproc and training:\
`import pathlib`



