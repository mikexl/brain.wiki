Welcome to the brain wiki!
===
um, wiki wiki

[deep learning .ai on youtube][dl_youtube]   
[fast .ai on youtube][fast_youtube]  


Linear and logistic regression are special case of neural network, when no activation function or sigmoid as activation function with single perceptron of three layer configuration. 

hyperparameter tuning

learning rate
epoch
iterations

CNN
RNN

Latest research on capsule? 

## Software and tools

#### mxnet  
#### tensorflow  
[here][tf_play] is the playground.
```
docker run -it -p 8888:8888 tensorflow/tensorflow
```
then get into terminal
```
curl https://codeload.github.com/fastai/fastai/zip/master > fastai.zip
pip install keras
```

#### Caffe2
#### CNTK
Easiest way to do this together with spark
```
docker run -it -p 8888:8888 -e ACCEPT_EULA=yes microsoft/mmlspark
```
or else start an instance of _deep learning virtual machine_ on _azure_, 
K80 may not be the latest GPU, but works charmingly though I have to bump up from NC6 -> NC12.
Odd m$ft would give half of the GPU in NC6, cannot complain due to the low price tag.


[tf_play]: http://playground.tensorflow.org  
[dl_youtube]: https://www.youtube.com/channel/UCcIXc5mJsHVYTZR1maL5l9w
[fast_youtube]: https://www.youtube.com/user/howardjeremyp/videos