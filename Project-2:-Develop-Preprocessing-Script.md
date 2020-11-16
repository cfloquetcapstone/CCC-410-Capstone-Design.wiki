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

* Now it's time to create the directory we will be saving our files into, we will be using the cv2.imwrite() function to store all of our processed images, and since this doesn't create new directories while saving we will need to create them prior to doing the actual image processing using os.mkdir():
```
# The reason I use a try/except loop here is because if the directory already exists, 
# it will throw an error, which we don't want, to keep up our code running well. 
try:
    os.mkdir("../PreppedJPGs")
except:
    pass
```

## Resizing, Recoloring, and Saving Images 
* Initially, we are going to define an image width and height of 150px. This may change as the project evolves:\
`imgSize = 150`

* We are going to create a function that imports this imgSize variable called "developTrainingData":\
```
def developTrainingData(imgSize):
    # iterate through the different types of pieces (folders)
    for piece in brickTypes:
        #define path to training images, and combine it with the specific piece we are going to preprocess
        imgLoc = os.path.join(folderPath,piece) 
        #define the unique file structure for the specific piece
        pieceFilePath = "../PreppedJPGs/"+piece
        #define the folder path to save image to, once again we are going to use the try loop to avoid errors coming from creating repeated folders. 
        try: 
             os.mkdir(pieceFilePath)
        except:
             pass
        # Just so we know which piece is being processed while the loading bar is going, I am inserting a print statement. 
        print("Processing Images for: ",piece)
        #go through each category and resize and recolor each image within that piece folder, before exporting it using cv2.imwrite()
        for picture in tqdm(os.listdir(imgLoc)): 
                #convert to grayscale array prior to resizing, use os.path.join() to find the correct path. 
                grayArray = cv2.imread(os.path.join(imgLoc,picture) ,cv2.IMREAD_GRAYSCALE)
                #resize the image according to passed 'imgSize' variable we passed as an argument. 
                resizedArray = cv2.resize(grayArray, (imgSize, imgSize)) 
                #define the more specific ID file path
                idFilePath = os.path.join(pieceFilePath, str(picture))
                #export as JPG image to the correct file path
                cv2.imwrite(idFilePath, resizedArray)
               
developTrainingData(imgSize)
```



















