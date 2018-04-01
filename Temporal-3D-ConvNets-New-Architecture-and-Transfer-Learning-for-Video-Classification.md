# **Object**
Introduce a new temporal layer that models variable temporal convolution kernel depths, embed the new layer into 3D DenseNet.

Create a new way to transfer knowledge from pre-trained 2D CNN to a randomly initialised 3D CNN for a stable weight initialisation. 

# **Synthesis**
## model
### Temporal 3D ConvNets
Modify 2D DenseNet by 
- replacing 2D Conv Kernels by 3D kernels 
- replacing transition layer by Temporal Transition Layer(TTL)
#### Temporal Transition Layer
TTL contains several 3D Conv Kernels which have different depth {T1, T2, T3, ..., TD}. It aims to capture the short mid and long term of dynamics. The feature maps after these convs are {S1, S2, S3, ..., Sk}, these maps have different depth but their spatial sizes are the same. So the output are the concatenation of these tensors and fed into the 3D pooling layer.
#### Supervision or Knowledge Transfer
Using two networks, one is the pretrained 2D DenseNet, the other is the T3D. The input of 2D DenseNet is the video frames, for T3D is the same video but clip. The outputs of the two nets are concatenated together to predict 0 or 1 which means they are the same video or not. The weights in 2D net are frozen. The inputs have been labeled positive or negative which means they come from the same video or not.

## **Experiments**
model architecture:

- model depth(UCF101 split1): 169 is better than 121
- temporal depth(UCF101 split1): 32 is better than 16
- Train and test from scratch(UCF101 split1): T3D 71.4% DenseNet3D-121 69.1% Inception3D 69.5% ResNet3D-50 59.2%
- frame resolution(UCF101 split1): 224 x 224 is better than 112 x 112
- input stride(UCF101 split): 2 is the best among {1,2,4,16}

## **Results(pre-trained in Kinetics)**
- T3D achieves 62.2%(top1-val), 71.5%(Avg-Test) accuracy on kinetics
- T3D-Transfer achieves 91.7% on UCF101, 61.1% on HMDB51
- T3D-TSN achieves 93.2% on UCF101, 63.5% on HMDB51

# **Conclusion**
- Using different temporal length kernels(short, mid and long) can improve the results for action recognition.
- Supervision transfer from 2D to 3D benefit the result.