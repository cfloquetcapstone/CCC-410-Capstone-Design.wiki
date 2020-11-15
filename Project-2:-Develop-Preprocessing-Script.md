## Installing Requisite Software:
* While we were able to successfully install Tensorflow onto our workstation in Project 1, and create a conda environment in which to execute commands, this doesn't account for the software needed to create a consistent base of images with which our neural network can be trained. 
* Now we need to create another conda environment, one specifically for hosting/running a script aimed at standardizing both the size, color, and background interference of the images taken. 
* Some of the software we are using is only compatible with Python 3.6 (as of this writing), and since the version of Python we have installed on our host is 3.8.3 we will need to specify the version of python we want when creating our new Conda environment (which I have called 'preproc'):\
`(base) user@hostname:~$ conda create -n preproc python=3.6`
* Now that we've created our environment with a suitable version of Python, we are able to enter the conda environment we created using the following command:\
`(base) user@hostname:~$ conda activate preproc`
* Software installation requisites and sources are always changing, and for this reason I would be wary of using the specific syntax I used, but for documentations' sake I've included the exact syntax I used to install these packages (most of it was simply installed using the default apt-get method or via pip). 
`(base) user@hostname:~$ conda activate preproc`
`(preproc) user@hostname:~$ pip install python-opencv`
(preproc) user@hostname:~$
(preproc) user@hostname:~$
(preproc) user@hostname:~$
(preproc) user@hostname:~$
(preproc) user@hostname:~$

