### Context & Challenges:
 - The last few sprints have mainly centered around the end goal of improving object detection by first capturing many different photos of the pieces we are referring to, and then cleaning those data sets prior to training to improve the quality and accuracy of those data sets. 
 - Despite having captured well over 3000 images (around 50-80 for each type of piece depending on the colors available), and coming up with some clever ways to crop around the brick and even subtract the whitespace background using image gradients (differential patterns) in OpenCV. 

### Recognizing the Problem:  
 - While I originally thought finding and developing an algorithm capable of training itself to recognize Lego bricks would be the hardest part, I've learned that any algorithm is completely useless without having a robust and accurate data set to apply to it to get intended results. 
 - I spent tens of hours tweaking and training the algorithm and data set to finally get above the 90% accuracy threshold that I had been limited by before, but ultimately was never actually able to attain that mark using strictly my own data. I have my own reasons as to why this never actually worked the way that I wanted it to but those will be discussed later.

### Testing of Various Methods:
 - After slightly modifying my preproc2.py I reuploaded that script as preproc-nodiff-squarecrop.py, to keep the older one incase I needed it for something. 
 - What this new script does is basically alters the color scheme where it no longer converts to the subtracted (greyscale) color and instead keeps it's original color in the image. 
 - This script also detects whenever it recognizes two or zero objects in the image, and removes those images rather than saves them with the others. This will save me lots of time in the data cleaning phase. 
 - Shown below is what the original image looks like, and then how the image looks after we've done a rectangle crop around it and kept its original color. 

<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/2.3001bgray_original.jpg" height="250" width="250" ></a>
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/2.3001bgray.jpg" height="250" width="250" ></a>

 - Even after this, I was unable to get an accurate algorithm trained based on this data, so I decided to truly trim down the training process and over the course of several days and different data cleaning strategies I ended up being pretty hopeless. 
 - My last idea to maybe give the algorithm a better shot at recognizing these images was to standardize the image dimensions or shapes in some way that would make it less inconsistent. 
 - Right now, images can come out being oddly cropped (very skinny or flat) because of how the piece was oriented, and if it was straight up and down then OpenCV only cropped in the very skinny picture of what is needed. I thought that these differing dimensions could be what's causing the inaccuracy so here was my solution:
 - Rather than cropping into a rectangle, I changed around the code and added a new line that crops a square around the piece, no matter what it's shape or orientation is:

<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/2.3001bgray_original.jpg" height="250" width="250" ></a>
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/2.3001bgray_Square.jpg" height="250" width="250" ></a>

 - This seems like a very small fix when comparing the two images, but to me it seemed like it could make a big difference across the span of thousands of images. 

### Results of Troubleshooting & Decision to Import
 - Unfortunately the accuracy did not improve, and I actually ran into the same overfitting issue that I had before I started doing the OpenCV cropping.
 - At this point I decided I needed to find another data set that I could either replace or meld with my own to improve the accuracy of my algorithm.  
 - That is what led me to [this dataset I found on Kaggle](https://www.kaggle.com/joosthazelzet/lego-brick-images) that I promptly downloaded and submitted to my own preprocessing script to remove duplicates and bad pictures. 
 - After cleaning and preparing the new dataset, I uploaded it (about 4500 images in total) to my shared gdrive for more permanent storage. 
 - I'm feeling much more confident about the accuracy of this model simply because the amount of images they used (150-200 pictures) for each piece should really help improve the accuracy. 

### Testing the New Data:
 - The first test of the new data went extremely well, with 95% confidence
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/accuracy.png" height="250" width="350" ></a>

 - The second one was accurate in its prediction, but had very low confidence compared to the first one. I will need to investigate to see about fixing this bug. 
<a href="url"><img src="https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/accuracy2.png" height="250" width="350" ></a>


