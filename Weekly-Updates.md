# Weekly Updates
## May 4th
### Model
We have used a basic CNN to train the model on just 50,000 points.\
Preprocessing\
-resized each image to 32x32 for faster training
results: f1 score  =0.0267, rank = 189
Results\
submitted the results to kaggle in their specified format and got a poor ranking as to be expected

The validation error was 97% which is not true.

### To-Do next week
-fix validation error

## May 15
### Model
Data:
   we implemented the data augmentation into the code with the fitting of the model
Preprocessing 64x64 images with 100,000
results: f1 score  =0.04820, rank = 150
fixed validation score to f1 score. we are getting f1 score of 0.2745

### To-Do next week
Implementing the data augmentation within the fitting of the model significantly increased training time to a point where it was unreasonable. We need to choose a fixed size and save those as npy file for faster training.

## May 29
##Model
Data:
We resized the images in 64x64 and saved them into npy files and are using 150,000 images
Model:
fixed model to work in batches
We load images in batches as well as process the data in batches.
We also implemented read-time augmentation with the use of datagen

results: uknown 
