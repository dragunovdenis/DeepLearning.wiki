At the moment the code base of the project is represented by a single Visual Studio (2019) solution, **DeepLearning**, containing 3 VS projects: 
1. **DeepLearning** which contains code of the actual machine learning-related algorithms; 
2. **DeepLearningTest** which contains testing functionality of the algorithms (via VSTest framework);
3. **NetrunnerConsole**, which produces a standalone executable to run training of neural networks from console;

All the functions, classes and methods have rather comprehensive summary sections. Most of the methods/components have dedicated test-suites in the testing project, which, besides the obvious validation/verification purposes, also provide examples of how the corresponding functionality is supposed to be invoked. 