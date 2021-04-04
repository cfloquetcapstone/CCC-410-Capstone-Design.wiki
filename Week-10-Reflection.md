## Summary of accomplishments, tasks worked on, tasks completed:
 - Added 3,600+ images of nearly 60 different pieces to the existing data set, uploaded them to gdrive and preprocessed them as well. 
 - Wrote organization.py that takes the default format those pictures come in and makes it legible for preproc2.py and train.py
 - Ultimately I did not have time to effectively clean the enormous data set before I trained the model, and I think that cost me dearly because the end accuracy never got above 80%.
## Issues encountered and how you addressed them:
 - My current way of taking lots of pictures very quickly is setting the PiCamera to take pictures automatically every 3 seconds for a certain number of pictures, and then save them using a certain naming convention that I can define each time. 
 - What I needed to fix was how to pull all of the pictures from those individual folders and simplify it by putting differently colored pictures in the same folder for processing and eventually training later on. 
 - I fixed this by adding a very simple and barebones script that can strip away the ID from any folder and then use that to make a new folder and categorize all of the pieces that were photographed by ID and not by color. 
## Skills acquired or strengthened and lessons learned:
 - No damage was done by training the model using the uncleaned data, but it did teach me a valuable lesson about always making sure tat the data is absolutely pristine before embarking on anything that involves intense scrutiny of that data through ML algorithms. 
## Thoughts/ideas that may impact the next week of work on your Capstone:
 - I will need to work very diligently on cleaning the data set to be able to actually expect better results going forward. I don't know how I could make the images better other than eliminating the one-offs so that's what I have to do. 