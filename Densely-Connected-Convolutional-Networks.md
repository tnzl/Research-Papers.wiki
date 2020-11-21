**START**\
DenseNets is an improvement on and inspiration from ResNets.

**Implementation**:
[repository](https://github.com/tnzl/DenseNet-TensorFlow)

**Idea of paper:**
* In resnets we add skip connections so as if layer doesnt learns atleast information is not lost. Here we explicitly concatenate pass initial features forward.

**Hyperparams of arch:**
> 1. no of dense blocks = 3 or 4
> 2. growth rate, k = 12, 24 or 40
> 3. zero layer-----paper idea?? = 3x3 conv with channels = 2*growth rate with padding = same
> 4. bottleneck features = 4*k
> 5. compression theta = 0.5



**Notes:**
* “conv” layer shown in thetable corresponds the sequence BN-ReLU-Conv
* traditional archs preserve some info and update some. resnets make it explicit by adding skip connections.
* densenets can have very small growth rates as small as 12 for imgnets
* implicit deep supervision: i.e each layer gets direct connection to gradients
* problems of grads in general:
> vanisshing or exploding\
> grads drying up in middle layer\
* Regularizing effect by densenets. How?
* less params; mostly better results
* H(x) + x -- skip connection, how does it help to pass gradients easily?
* Features of architecture:
> DenseNet
> Bottleneck before each conv3X3
> Compression during transition
* zero layer has twice growth rate number of channels


Other links:\
 

