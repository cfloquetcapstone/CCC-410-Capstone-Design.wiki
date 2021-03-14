### Introduction: 
 - Upon introducing the 1500+ picture dateset I had made using my custom camera rig to the training algorithm I soon realized that unfortunately the pictures were overfitting themselves,and thus basically useless. 
 - After doing some research, I came the conclusion that the best way to improve the differential between the background noise (and accurately crop the images) was to have a backlit background for the lego pieces to be captured ontop of. 
 - I found one relatively cheap on Amazon and got it less than a week after ordering it. 
 - Here is a picture of an arbitrary brick with the background, compared with the returned .jpg after the cropping and processing:

<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/4.3666white.jpg" height="350" width="350" ></a>
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/4.3666whiteDIff.jpg" height="350" width="350" ></a>

 - This is a major breakthrough, and will allow for immensely more accurate background images by essentially eliminating any background noise. 

***
### Updates to the Preprocessing Code:
 - I chose not to overhaul the existing preproc.py code, and rather just improve it using the new functions of OpenCV that I had learned about online.
 - This old script does a good job of iterating through all the files and keeping their names while also refitting and working them, and has nice print statements as the packages are being imported incase anything goes wrong. 
 - The real hero of this sprint is the author of  [this article](https://www.kaggle.com/pacogarciam3/lego-set-object-recognition-example/log) on Kaggle.com, who did a terrific write up on how we are able to extract the differential colors between the background and test image of an object. 
 - Additionally, it worked well with the existing script because it only requires cv2, numpy, os, and matplotlib to be imported, which they already were. 
