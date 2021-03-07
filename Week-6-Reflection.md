## Summary of accomplishments, tasks worked on, tasks completed
 - Lots to report on, several road bumps, but also very interesting lessons learned. 
 - Firstly, I began taking hundreds of pictures using a new (wider) angle that could take pictures of larger bricks. 
 - This worked well practically, but after training the background was too drawn out, so I needed to develop a separate python script to be able to create a contrast of the background compared with the Lego brick. 
 - I found a [helpful guide online](https://www.kaggle.com/pacogarciam3/lego-set-object-recognition-example?scriptVersionId=8354124) for doing this, and combining some of that code with some of my own that I wrote last semester for preprocessing I completely overhauled my processing script to significantly improve accuracy and reduce background noise. 
 - I am currently waiting for a backlit drawing board to arrive from Amazon, which allows me to take pictures of the brick with a lit background as well as some lighting in the foreground. I'm learning lots about cameras and lighting, and how sensitive these algorithms are to shadows and similar colors, thats for sure. 
 - I've also created a google drive folder to store all my scripts and related resources for this project, since my picture database will be growing quickly, and I've now got 4+ different python scripts I'm using for this project.
 - Lastly on the API side of things I discovered that to get an API with the king of Lego marketplace sellers (BrickLink.com) I need to become a verified seller. This includes me submitting photos proving my residence at my house, government issued ID, as well as proof of material to sell (which in this case will be my old bins of Legos). 
 - I will compile all of those documents in the next week and send them off for approval so that I'm able to use the API in about 2 weeks, but until then I can focus on improving the accuracy of my algorithm and dataset. 
 - Finally I did some very trivial work on outlining how the API with Bricklink will work, basically using OAuth and NodeJS as the programming language to interact with their website and fetch prices to download to CSV. 

(identify which part of the picture actually had the Lego piece, 
## Issues encountered and how you addressed them
 -  The 1600 pictures I took over the course of one afternoon proved to effectively be useless (due to improper lighting techniques and over saturated background. This was a big bummer, but I'm glad I caught this relatively early. 
 - I found out these pictures wouldn't work through testing, with the algorithm not ever being able to surpass 80% validation accuracy even after thousands of training steps, this is likely due to overfitting, and will be fixed using the backlit drawing pad. 
- Another tough break was finding out that you need to be a verified seller on BrickLink to even interact with their API, and learning that you need to be verified through a semi-lengthy process before being able to retrieve any data. 
 - As I mentioned above, I looked into other API's that could prove useful, but none are as robust as BrickLinks and all require some sort of sign in and verification so I figure I might as well use BrickLink and create a seller account. 
## Skills acquired or strengthened and lessons learned
 - I've gotten much better at Python programming throughout this project, that's for sure. 
 - Lessons learned are mainly that data is king, you are only as good as your data and if you don't take pride in ensuring that your data is as accurate and clean as possible you can never hope of achieving 98%+ accuracy in production. 
## Thoughts/ideas that may impact the next week of work on your Capstone
 - Mainly improving the existing accuracy of the model, and getting more pictures once the backlight comes. 
 - I've got lots of work to do, and that's a good thing! The problems that are left aren't as much impossible to surmount but more will take a long time to accomplish, which I'm very comfortable with given how I've enjoyed pouring hundreds of hours into this project so far. 