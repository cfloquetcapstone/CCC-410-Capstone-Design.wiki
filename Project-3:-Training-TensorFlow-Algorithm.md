## Training Algorithm Parameters:
 - There are quite literally thousands of parameters that machine learning/image recognition programs are able to consider when developing their own algorithms, these are the ones I found to be useful, and most important when working with the public train.py file: 
 - The public retrain.py (called gistfile1.py) is [linked here](https://gist.github.com/AlejoCR/4c147e83894e51b757884bd872222f0b), and the public imageMatch python script can be [found here](https://gist.github.com/AlejoCR/ae1339c47e71814fcd84663607ba8df6#file-label_image-py). 

`--image-dir`: Defines the directory holding the folders of images, with each folder name being the ID of that image, and the contents being used to train for that ID. \
`tfhub_module:`: Specifies the TFHub module that we will be using for training. In my case I decided to use mobilenet, largely because of my limited hardware resources. \
`--random_crop:` This randomly crops slices of the images out, which seems counterintuitive but apparently improves the accuracy of the model as a whole. I kept this low at a level of 5. \
`--random_brightness:` Similar to random crop, this adds in random brightness to the trained model to account for the light fluctuations that we may see when comparing future images.  \
`--random_scale:` This is mainly used to polish the model, and to improve accuracy above 95-96% which isn't necessarily important right now, but will be down the line. \
`--flip_left_right:` This basically flips the images using for training on their axis to account for any reverse images that may be submitted for recognition. Unlikely for our scenario but I'm keeping it in as it does improve accuracy for the very fringe cases. \
`--summaries_dir:` Since we downloaded and are using mobilenetv2 for our training algorithm, we will simply link the folder for mobilenetv2 here. \
`--learning-rate` Very important! Low learning rates take significantly longer, but produce much more refined and accurate training models. We want to keep this below 0.05. \
`--how_many_training_steps:` This outlines how many steps the training algorithm should take before stopping and outputting to .pbtxt. Bare minimum should be 100 and to get an accurate model you probably want more like 4000-5000. \
`--output_graph:` Very important, this allows us to save the trained data in a .pbtxt file to be used by our guessing program later on. Completely illegible and gibberish. \
`--output_labels:` Defines a .txt file to store the labels for the folders being read and trained with. Extremely important for making correct matches, stored in plaintext. \