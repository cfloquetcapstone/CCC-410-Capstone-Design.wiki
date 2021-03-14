### Introduction: 
 - Upon introducing the 1500+ picture dateset I had made using my custom camera rig to the training algorithm I soon realized that unfortunately the pictures were overfitting themselves,and thus basically useless. 
 - After doing some research, I came the conclusion that the best way to improve the differential between the background noise (and accurately crop the images) was to have a backlit background for the lego pieces to be captured ontop of. 
 - I found one relatively cheap on Amazon and got it less than a week after ordering it. 
 - Here is a picture of an arbitrary brick with the background, compared with the returned .jpg after the cropping and processing:

<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/4.3666white.jpg" align="left" height="350" width="350" ></a>
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/4.3666whiteDIff.jpg" align="left" height="350" width="350" ></a>

 - This is a major breakthrough, and will allow for immensely more accurate background images by essentially eliminating any background noise. 