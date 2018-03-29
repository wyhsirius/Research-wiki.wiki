# **Objective**
- create a single feature space in which to represent each video using all its selected frames or clips, rather than scoring separate frames/clips with classifiers and label the video based on score aggregation
- Using a new video representation to encode the entire video into a compact feature representation, called Temporal Linear Encoding(TLE).
- end-to-end learning

# **Synthesis**
## Models
### TLE
Divide a given video into K(K=3) segments, segments can be frames(Two Streams) or clips(C3D). Each segment has a feature map S extracted by the trunc CNNs. A temporal aggregation function will aggregate K CNN feature maps into a encoded feature map X, then an pooling method will perform on X reulsting in a linearly encoded feature vector y.
- 3 different aggregation functions
    - average: (S1+S2+...Sk)/K
    - maximum: max{S1, S2, S3, ..., Sk}
    - multiplication: S1 * S2 * ... Sk
- 2 different encoding method
    - Bilinear Models: compute the outer product of 2 feature maps, y = W[X * X'], X and X' are the same. Using Tensor Sketch algorithm to project the high dimensional y into low dimensional space.
    - fully connected pooling
### Two-Streams
![](https://github.com/wyhsirius/Research-wiki/blob/master/src/Screenshot%20from%202018-03-30%2000-05-15.png)
### C3D
![](https://github.com/wyhsirius/Research-wiki/blob/master/src/Screenshot%20from%202018-03-30%2000-05-44.png)

The CNNs in both models share the weights among the different segments

## Experiments:
### Two-strams
#### Training:
- two stream: using 3 pretained ImageNet trunc networks AlexNet, VGG-16, BN-Inception. BN-Inception. Input size of RGB frame and Optical Flow are both 256 x 340, randomly cropped into 224 x 224. Replace classification layer into C-way softmax, C is the number of classes. SGD, weight-decay 5 x 10-4, momentum 0.9, batch size 15, late fusion.
- biliear model: remove fully connected, encode a 8196 feature. 2 steps training: first train last layer using logistic regression, then train fine-tune the whole model. learning rate 10-3. 10frames as optical flow input.
#### Testing:
divide a video into 3 equal duration parts, each part sample 5 RGB frames and 10 optical flows. Final score are the average of these 5 groups.
### C3D
#### Training
- C3d conv: using pretrained Sports-1M C3D. video is decoposed into non-overlapping, equal duration 16 frames clips. input size is 128 x 171, randomly crop into 16 x 112 x 112, using C-way softmax, weight-decay 5x10-4, momumtum 0.9, batch size 10.
- biliear model: similar to two stream.
#### Testing
decopose video into non-overlapping 16 frames clips. divide clips into 3 equal parts. extract 3 clips from each part, average the results

## Results
multiplication is the best, TLE:Bilinear two stream achieves 95.6% on UCF101, 71.1% on HMDB51(average of 3 splits). C3D achieves 86.3% on UCF101, 60.3% on HMDB51, adding scene context embedding can imprive the result.

# **Conclusion**
TLE achieves very good result, it can perform as an embedded layer to give the global representation of the whole video.