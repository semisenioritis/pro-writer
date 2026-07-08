
- so i see that a total of 3 models will be neded for this project to work. 

1. unicode to custom handwriting image model
    - initially just trained on a buch of mnist data or other datasets which just train it on how to recreate images 
    - then probably associate that with labels and then when i give it a label, it generates an image based on the mnist data etc. at this point it knows what an 8 looks like or what an m looks like
    - finally partially freeze above model and fine tune on the single user data and now given a unicode charachter, it spits out a similar looking image. here it knows how this users 8 or m looks like
2. handwriting image to single path model
    - this is a one time train model
    - takes in the images of single charachters generated above and overlays a single path preferably starting from the left side and ending on the right. 
    - the starting and ending is not compulsory and preferably will be fixed if i have enough annotated training data
    - an alternative would be some form of algorithm that fits the best path to the image, but i cant think of one yet so we'll figure it out on the go. 
3. handwiting image to vertical gap identification model. 
    - once the custom charachters are generated, they need to be stitched together.
    - although that part will be algorithmic, it will be usefull to know where the letter actually starts and where it ends. 
    - again might not need a model for this and probably will be able to do this using a simple convolution, but lets see. 
        - the general idea would be that id just increate teh contrast, make the blacks more black and whites more white. then just remove vertical slices from both sides that have zero blocks of black
        - the only issue with this "simple" solution is that if the image training data has noise, the generated image will also have noise. and that means noise is mistaken for the charachter, making the gaps on both sides way too thin. 
