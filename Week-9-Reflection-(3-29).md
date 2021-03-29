### Summary of accomplishments, tasks worked on, tasks completed:
 - Well over 1500 images of pieces now taken, and approaching the milestone of required images needed to be able to train the algorithm effectively. 
 - I'm working on a python script that can take the images in folders where they are saved and automatically save them in a larger subfolder for their specific piece. 
- For example: I take a picture of a piece ID 4051 and color dark gray, so I name the folder 4051dgray, but I need a script to be able to parse through those folders and combine images of the same piece but different colors. This can be done with a simple string splicing loop, and will be implemented in the next sprint. 
### Issues encountered and how you addressed them:
- I ran into an issue with the new preproc2.py program using absolute paths for saved files and then referencing files that are saved locally by the program. 
### Skills acquired or strengthened and lessons learned:
- I learned the lesson that I need to be consistent with how I store files and decided to make everything relative to the folder the python script is run from.
- I'm also learning about how to best train the algorithm using the optimal number of images (60-80) to train with.  
### Thoughts/ideas that may impact the next week of work on your Capstone:
 - This next week I should hit the milestone of having enough (~2000) pictures to be able to run the training algorithm and see how accurate it is, or if the overfitting is gone. 
 - I'm very confident in the data cleansing process through automatic cropping will improve the accuracy and eliminate the overfitting issue I was having earlier, but only time will tell!