## Installation of Ubuntu 18.04 LTS on PC:
- Using a great free software called "Rufus" I created a bootable USB drive from an ISO I downloaded. 
- I then plugged the USB into the PC I built and upon boot, and pressed F9/DEL to get to the BIOS Menu on the ASUS Motherboard
- To boot from the USB we've prepped, we need to change the boot order of the device within the BIOS to "USB" while disabling legacy mode. 
- Upon saving and exiting, the computer should automatically restart, booting from your USB and giving you a nice welcome screen where you are prompted to select your preferred language. 
- The rest of the installation is fairly straightforward, and [this guide](https://phoenixnap.com/kb/how-to-install-ubuntu-18-04) explains the entire process I used from start to finish. 

## Installing and Preparing Tensorflow, Anaconda, and Python:
### We need to make sure we have the correct version of the NVIDIA Stack, as Tensorflow v2.1 only works with CUDA 10.1, run the following as root:
* Add NVIDIA package repositories\
`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-repo-ubuntu1804_10.1.243-1_amd64.deb`\
`sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub`\
`sudo dpkg -i cuda-repo-ubuntu1804_10.1.243-1_amd64.deb`\
`sudo apt-get update`\
`wget http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1804/x86_64/nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb`\
`sudo apt install ./nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb`\
`sudo apt-get update`
* Install NVIDIA driver
`sudo apt-get install --no-install-recommends nvidia-driver-430`\
* Reboot. Check that GPUs are visible using the command: \
`nvidia-smi`
* Install development and runtime libraries (~4GB)\
`sudo apt-get install --no-install-recommends \`\
    `cuda-10-1 \`\
    `libcudnn7=7.6.4.38-1+cuda10.1  \`\
    `libcudnn7-dev=7.6.4.38-1+cuda10.1`
- Install TensorRT. Requires that libcudnn7 is installed above.\
`sudo apt-get install -y --no-install-recommends libnvinfer6=6.0.1-1+cuda10.1 \`\
    `libnvinfer-dev=6.0.1-1+cuda10.1 \`\
    `libnvinfer-plugin6=6.0.1-1+cuda10.1`

### Freeze CUDA to prevent us losing our precious supported version, and add line to BASHRC. 
`sudo apt-mark hold cuda-10.1`\
`sudo apt-mark hold cuda`\
`sudo apt-mark showhold`\
`echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/extras/CUPTI/lib64" > $HOME/.bashrc`
* After adding that line to .bashrc, you'll need to reboot the machine for the changes to take effect. 

### After reboot, run the following commands to verify your NVIDIA GPU is accessible, and at the correct version:
`nvidia-smi `\
`nvcc --version`

## Installing Anaconda & Creating Environment:
### We need to create a programming environment where we can execute commands to be run on our GPU.
* We will use the 'conda create' function and name the environment 'tf-gpu' using our installed python 3.7 package. \
`$ conda create --name tf-gpu python=3.7`
* Now activate the environment we just created (tf-gpu)\
`$ conda activate tf-gpu`
* Once we have activated the environment, the prompt will change to (tf-gpu) as below\
`(tf-gpu) user@host:~ >`

### Installing Tensorflow & Jupyter
* If you aren't already in your tf-gpu environment, enter it by issuing the following command:\
`$ conda activate tf-gpu`
* Now that we are in the activated environment, we need to install our machine learning toolkits:\
`$ conda install -y numpy pandas matplotlib seaborn scikit-learn scipy jupyterlab`
* Now finally we can install Tensorflow:\
`$ conda install -y tensorflow-gpu`

## Testing Tensorflow Package and Anaconda Environment:
* First we need to make sure we are in the right environment:\
`$ conda activate tf-gpu`
* Now we are going to start our python terminal prior to importing tensorflow:\
`$ python`
* Now we test our installation by typing the following commands:
`>> import tensorflow as tf`\
`>> tf.__version__`\
* The second command should return a decimal value (in my case it was 2.1.0 which it the version we are hoping to maintain
* If you receive no errors from either of those commands than the installation was successful and you're ready to move on!
