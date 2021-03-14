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
 - I also finally broke down and downloaded Visual Studio for Ubuntu, which after using for a while is a terrific IDE and I should have used it for many other things as well!\
```
    
  # it might be possible we have more than 1 validcontour, iterating through them here
  # if there is zero contours, this most likely will error out
  img_withrectangle=img_example.copy()
  for i in validcontours:
     x,y,w,h = cv2.boundingRect(arr_cnt[i])
     # Use the cv2.rectangle function to draw a rectangle around the guessed piece
     cv2.rectangle(img_withrectangle,(x-10,y-10),(x+w+10,y+h+10),(255,0,0),2)
     # We need to add 5 pixels to each side to give some cushion to the edges
     cropped = img_withrectangle[y-5:y+h+5,x-5:x+w+5]
```

![Contours](https://www.kaggleusercontent.com/kf/8354124/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..VeIRg_I3CPR8i_1qxCKFjw.8YZqQx4DGkKzIJNT1lCQklSOjn5UcDOB3ZUkT0uIOa6a3uqwkiUPvtP3ytYpHZDfouk7EBAQPySigeMED1XUndpTCaJM7gifhimwDaswNvr0GbOGfJJiXcdiRugHVouwLY7WeG3OYgGn8TSdMyUUZdr7bje6X0c2lvMnzVSsnUhKE8nDm51eFvL04055ua5qPn_QSeZGirwPxoOUIB27ltJ_RJBlWInI05krTCmh9ExHUO54yISXe0m0Vsi2kEQzhFCBCF4fOJgi0wbRI_3Goqdka3uxGcRR0h7whg2rbVTkoYDQ3LhClidonjjKoHb29Dt3rd9G6aHqanqOwtfOkwIICVriM47SGE0m2qvVCB7xmt2cygvHqmxqCjTdy69M-wSS4AtxO12E-fsdPyFnQnKcJff3oL3X0f8ejyHb-D2PHkZTMxP9qKgxTUHHYuTgFYFth-ELWSsI7tyVZbQAgtaMKzKcN1PDwEB60A-f9VFsZ_4I0II3dvHb9OlxecHjGyVS59BpWdZKHS4dUpdHDK9dXYqc7jaYUsy-pwKnzHaZIedK2jC1Z-PdofvBghInIHLeqlmUlG-YfxPQgcGMerjND9D47-5VO8UcLC8ZwRlObVn0uWfYSFojiCmsZeQf9r-mcj2UcTBqA_2zKgiWeo5QR8RfVHvJ_mt7zhOu_0LVbQamVH7ik7MDWm2sLyWm.qI-xm4phuz9Us-03QIlrYA/__results___files/__results___17_0.png)
