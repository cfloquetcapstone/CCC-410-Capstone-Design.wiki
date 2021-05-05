
## Background:
In the doldrums of quarantine I pulled out dusty old bins of Lego bricks from my childhood, and thought about spending some time sorting them. In about 5 minutes, I gave up on the idea of sorting the hundreds of pounds of Lego by hand, and entertained the idea of building a machine learning algorithm to both ID the individual brick, and then have some sort of sorting mechanism. 
I’ve been interested in image processing, machine learning, and building neural networks ever since I graduated highschool, but I never had a project that seemed to fit and I never had the knowledge of how to get started.
## Objective:
Firstly, build a python program that is able to import a picture of a Lego piece (currently there are over 1,200 unique Lego pieces indexed, so scope could be an issue here) and be able to effectively guess the associated ID of that lego piece. 
Next, I’d slowly like to add functionality like growing the size of the database used for pictures to hundreds of pictures for each individual picture. 
Finally, I’d like to leverage arduino and other hardware technologies to bring this sorter to life, and actually be able to sort some Lego with it. 
Obviously this sounds like a massive scale project, but I’ve given it a good deal of thought and there’s already decent projects on blogs and github that go through the broad strokes of implementing something like this. 
This is a project I am going to be doing whether it is deemed relevant to capstone or not, so I’ve already purchased a Raspberry Pi, CanaKit Camera, NVIDIA RTX 2070 (capable of running python scripts via CUDA to speed up the building of neural networks and image processing). 
## Methods:
I have ordered the parts for a seperate host that will do the grunt work, that the raspberry Pi camera will communicate with remotely to exchange information. 
Tensorflow is an open source language to create neural networks with NVIDIA, and I will be running the scripts from a host using Ubuntu Desktop.
