## Begin PreProcessing by Defining and Testing the Image Directory File Path:
* We are going to test the initial pathlib module by defining the folder path to the stored images:\
`folderPath = pathlib.Path('../path/to/images/folder')`

* To ensure we are in the correct directory, and to see all of the different types of images (folders) we will be processing, lets run a quick if loop to iterate through them:
```
for imgLoc in folderPath.iterdir():
	print(imgLoc)
```
* Now for some housecleaning work to get a grasp of the different types of bricks (or images) we will be processing, which should be neatly organized into their own folders before hand. 
* The command below will create an array of the different brick IDs that we will be eventually sorting:\
`brickTypes = sorted(imgLoc.name for imgLoc in folderPath.glob('*/') if imgLoc.is_dir())`

* We can see the total number of brick types that we have in our folder by issuing the following command:\
`brickTypeCount = len(brickTypes)`

* Now it's time to create the directory we will be saving our files into, we will be using the cv2.imsave function to store all of our processed images, and since this doesn't create new directories while saving we will need to create them prior to doing the actual image processing using os.mkdir():
```
# The reason I use a try/except loop here is because if the directory already exists, 
# it will throw an error, which we don't need to acknowledge or having clunking up our code running. 
try:
    os.mkdir("../PreppedJPGs")
except:
    pass
```








