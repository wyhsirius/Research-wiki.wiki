# **Objective**
- To determine whether current video datasets have sufficient data for training data for very deep convolutional neural networks with spatio-temporal 3D kernels. 
- Using deep 3D ResNet + Kinetics(larger than UCF101, HMDB-51) to get a model good for action recognition

# **Synthesis**
## models
![](https://github.com/wyhsirius/Research-wiki/blob/master/Screen%20Shot%202018-03-19%20at%2011.01.13%20PM.png)
![](https://github.com/wyhsirius/Research-wiki/blob/master/Screen%20Shot%202018-03-19%20at%2011.53.03%20PM.png)
1. ResNet block(basic): 2 convolutional layers, each is followed by a BN and a ReLU. A shortcut pass connects the top of the block to the layer just before the last ReLU in the block. (ResNet-18, ReNet-34)  
2. ResNet block(bottleneck blocks): 3 convolutional layers, kernel size of 1th and 3rd layers are 1x1x1, 2nd is 3x3x3. short pass is the same as basic onee. (REsNet-50, ResNet-101, ResNet-152, ResNet-200)
2. pre-activation ResNet: similar but not the same to bottleneck, the order of BN and ReLU are different.
3. wide ResNet: similar to bottleneck, but number of features maps are more than bottelneck
4. ReNeXt: using group convolutional, divide the feature maps into small groups
5. DenseNet: connections from early layers to later layers using concatenation

## Experiments 
data augmentation: 
1. temporal: select temporal position by uniformly sampling. 16-frame clip is generated around the selected position. if shorter than 16, loop more times.
2. spatial: randomly select spatial position from 4 corners or center. multi-scale cropping, resize into 112 x 112

input data: 3 channels x 16 frames x 112 pixels x 112 pixels, horizontally flipped with 0.5 probability, mean subtraction(from activityNet)

training parameters: SGD, cross-entropy, weight-decay 0.001, momentum 0.9, 
1. scratch: learning rate from 0.1 and divide by 10 after validation loss saturates
2. finte tuning: leaning rate from 0.001, weight decay 1e-5

datasets: UCF101, HMDB-51, ActivityNet, Kinetics

## Results
1. it is difficult to train deep 3D CNNs from scrath on UCF101, HMDB-51 and ActivityNet, overfitting
2. to train ResNet-18 on Kinetics did not result overfitting
3. ResNet-152 is better than ReNet-18 on Kinetics
4. ResNet-200 is pretty much the same as ResNet-152 on kinetics, start to overfit

## Comparisons
1. train on Kinetics
- ResNet-200, ResNet-152 achieves the best performance on Kinetics, 73.7% average accuracy
- ResNeXt-101 achieves 78.4% average accuracy (input: 3x64x112x112), outperforms RGB-I3D (input: 3x64x224x224) 78.2%, the input size of ResNeXt-101 is smaller than inception
- Two-stream I3D achieves the highest score, 80.8% average accuracy
2. fine-tuning on UCF101 and HMDB-51:train conv5_x + fully connected layer
- ResNeXt-101 achieve the best result 90.7%(UCF101) and 63.8%(HMDB-51) outperforms training from scratch ResNet-18 42.4%(UCF101) and 17.1(HMDB-51), which indicates that deep 3D resnet can perfom well when doing fin-tune
- compared wiht other methods, Two-stream I3D got the best accuracy(98.0% on UCF101 and 80.7% on HMDB51,averaged 3 splits, pretrained on Kinetics and ImagNet), ResNeXt-101 is the 2nd(94.5% on UCF101 and 70.2% on HMDB-51, averaged 3 splits).
- DenseNet-121 were lower than those of ResNet-50, which indicates that its greter efficiency did not contribute on fine-tuning of 3D CNNs.

## Conclusions
- ResNet-18 training resulted in significant overfitting for UCF-101, HMDB-51, and ActivityNet but not for Kinetics.
- The Kinetics dataset has sufficient data for training of deep 3D CNNs, and enables training of up to 152 ResNets layers, interestingly similar to 2D ResNets on ImageNet
- Kinetics pretrained simple 3D architectures outperforms complex 2D architectures on UCF-101 and HMDB-51, and the pretrained ResNeXt-101 achieved 94.5% and 70.2% on UCF-101 and HMDB-51, respectively.