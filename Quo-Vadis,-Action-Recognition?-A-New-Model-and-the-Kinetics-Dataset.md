# **Objective**
- Create a new dataset, much larger than current UCF101 and HMDB-51 to identify new video architecture. 
- Introduce a new Two-stream Inflated 3D ConvNet(I3D). It is based on 2D ConvNet inflation and its filters and poolings are expanded into 3D so that we can use the models and their parameters pre-trained on ImageNet.
- Introduce Kinetics dataset, it contains 400 human classes, over 400 clips per class from realistic, challenging YouTube videos. Training set contains 240k videos, each clip last around 10s, no untrimmed videos. The test set contains 100 clips for each class.

# **Synthesis**
### inflating 2D to 3D
- Normally the 2D networks have the conv kernels and pooling kernels with the dimension of N x N. The 3D networks' kernels become N x N x N, the additional one is the temporal stride. The input of the 3D conv is a clip(which contains successive frames from a video)
- To fully use the parameters pre-trained on ImageNet. the idea is to inflate the 2D kernels into 3D by copying the kernels N times to add another temporal dimension. 
### bootstrapping 3D filters from 2D filters
Construct a 'boring' video to satisfy the 3D settings. It means copying the same image N times to create a video sequence. The 3D conv kernel copies the 2D kernel on ImageNet N times along the temporal dimension. Also the pooled activate results on 'boring' video should be the same as on original image (e.g., the fixed point). To satisfy this, we have to:
- rescale the weights by dividing them by N. Because the original results of 2D conv kernel is p, the 3D conv kernel is N x p. To achieve the fixed point, the 3D result should time 1/N, which means the kernels in 3D conv should divide by N.
- pooling and activation layers should be the same
### I3D settings
- the input videos were processed at 25 frames per second
- found it helpful not perform temporal pooling in the first two max-pooling layers (using 1x3x3 kernels and stride 1 in time), all other max-pooling layers have symmetric kernels ans strides. 
- the final max-pooling layer uses a 2x7x7 kernel
- training input is a 64-frames clip, test input is the whole video
### why 3D on optical flow stream ?
normally 3D conv should be able to learn motion directly from RGB, but optical flow can still improve the results in the experiments. One possible explanation is that optical flow algorithm is recurrent, but the 3D conv is not. 

# Experiments
### implementation details:
- pretrained inception V1 on ImageNet, Conv + BN
- SGD, momentum 0.9
- random cropping both spatial(resize to 256 and random crop to 224 x 224) and temporal (start early to ensure it has enough frames, shorter videos looping many times)
- random left-right flipping for each video during training
- during test time, 224 x 224 center crop and conv on the whole videos, 256 x 256 didn't imrpove the results
- TV-L1 for optical flow
### results
with ImageNet(from scratch): 
- UCF-101(train,test,1st split): 93.4%
- HMDB-51(train,test,1st split): 66.4%
- Kinetics: 74.2%(top-1), 91.3(top-5)

without ImageNet(from scratch):
- UCF-101(train,test,1st split): 88.8%
- HMDB-51(train,test,1st split): 62.2%
- kinetics: 71.6%(top-1), 90.0%(top-5)

with ImageNet(from Kinetics features, fine-tune the last layer): 
- UCF-101(train,test,1st split): 97.7%
- HMDB-51(train,test,1st split): 79.7%

without ImageNet(from Kinetics features, fine-tune the last layer): 
- UCF-101(train,test,1st split): 97.4%
- HMDB-51(train,test,1st split): 78.6%

with ImageNet(from Kinetics features, fine-tune all the layer): 
- UCF-101(train,test,1st split): 98.0%
- HMDB-51(train,test,1st split): 81.2%

without ImageNet(from Kinetics features, fine-tune the last layer): 
- UCF-101(train,test,1st split): 97.6%
- HMDB-51(train,test,1st split): 81.3%

With average over 3 splits of UCF101 and HMDB-51:
- UCF101(Imagenet + Kinetics pretraining): 98.0%(best)
- HMDB-51(Kinetics pretraining): 80.9%(best)

# **Conclusions**
Prtrained on large dataset has a benefit in transfer learning from videos

Future work(the relationship between space and time):
- action tube
- attention mechanisms