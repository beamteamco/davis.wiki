# Before starting the experiment
1. First we will use a "test" specimen to get a relation between strain and displacement. Mount the test specimen on the load frame.
2. Start NCORR 2D DIC software in MATLAB.
3. Take a few DIC images. Select the first image as the reference in NCORR and load the rest of the images.
4. Calculate strain in the loading direction.
5. Since we are at the unloaded state, the average strain should be 0 with a very small standard deviation (0.05%).
6. If you are getting a large error or mean, the pattern on the sample is not suitable for DIC and you should (re)speckle the sample.
7. Unmount the sample. Speckle the sample with toner powder and alcohol solution. Mount it back.
8. Redo steps 3-5. If you get zero mean strain and small stdev, you are good.
9. To determine the relation between displacement and strain, load the specimen to a displacement that corresponds to say 1% strain (you can estimate this based on the gauge length etc.).
10. Take a few DIC images. Calculate the strain NCORR. Based on the mean strain value that you get, calculate the strain-displacement relation.
11. Design your displacement controlled experiment using the relation.