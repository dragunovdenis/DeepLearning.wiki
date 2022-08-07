# Overview

At the moment the code base of the project is represented by a single Visual Studio (2019) solution, **DeepLearning**, containing 3 VS projects: 
1. **DeepLearning**, containing code of the actual machine learning-related algorithms; 
2. **DeepLearningTest**, containing testing functionality of the algorithms (via VSTest framework);
3. **NetrunnerConsole**, which produces a standalone executable to run training of neural networks from console;

All the functions, classes and methods have rather comprehensive summary sections. Most of the methods/components have dedicated test-suites in the testing project, which, besides the obvious validation/verification purposes, also provide examples of how the corresponding functionality is supposed to be invoked. 

# How to build a neural net

Currently there are 3 classes that represent 3 types of layers that the one can use to build a neural net:
1. `NLayer` (see NLayer.h) - a fully connected neural layer;
2. `CLayer` (see CLayer.h) - a convolution neural layer;
3. `PLayer` (see PLayer.h) - a "pooling" layer.