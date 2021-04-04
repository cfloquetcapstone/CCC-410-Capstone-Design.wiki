## Problem:
 - My current way of taking lots of pictures very quickly is setting the PiCamera to take pictures automatically every 3 seconds for a certain number of pictures, and then save them using a certain naming convention that I can define each time. 
 - What I needed to fix was how to pull all of the pictures from those individual folders and simplify it by putting differently colored pictures in the same folder for processing and eventually training later on. 

## Solution:
 - A very simple and barebones script that can strip away the ID from any folder and then use that to make a new folder and categorize all of the pieces that were photographed by ID and not by color. 

### Imports
`import os `
 - For accessing the file directory structure of the host OS  

`from collections import OrderedDict`
 - Lets import OrderedDict to remove duplicates from ID list  

`import re`
 - We will use RE to discern between ID and color in the folders within 'OriginalImages' folder.  

`from distutils.dir_util import copy_tree`
 - Finally we will be using copy_tree to copy folder contents to their new organized location

### Code
 - Fully commented code (organize.py) is available within the code uploads section [linked here](https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/organize.py)

## Resources Used:
 - [Stack Overflow](https://stackoverflow.com/questions/430079/how-to-split-strings-into-text-and-number)
 - [Python Docs - High Level File Operations](https://docs.python.org/3/library/shutil.html)