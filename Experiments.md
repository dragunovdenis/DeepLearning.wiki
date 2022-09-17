Below you can find some results of neural networks training using [MNIST](https://en.wikipedia.org/wiki/MNIST_database) data set.

## 2 Layer Neural Networks
 
### Network description

| Network ID  | Neurons in the input layer | Neurons in the hidden layer | Activation in hidden layer | Neurons in the output layer | Activation in output layer | Cost function | Regularization factor | Learning rate |
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ | ------------| ------------ | ------------ |
| F-30-1  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | CROSS ENTROPY  |  0.0  | 0.5 |
| F-30-2  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | CROSS ENTROPY  |  5.0  | 0.1 |
| F-30-3  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | CROSS ENTROPY  |  5.0  | 0.5 |
| F-30-4  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | SQUARED_ERROR  |  0.0  | 3.0 |
| F-30-5  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | SQUARED_ERROR  |  5.0  | 0.3 |
| F-30-6  | 784  | 30  | SIGMOID  | 10  | SIGMOID  | SQUARED_ERROR  |  5.0  | 3.0 |
| F-100-1  | 784  | 100  | SIGMOID | 10  | SIGMOID  | CROSS ENTROPY |   0.0  | 0.5 |
| F-100-2  | 784  | 100  | SIGMOID | 10  | SIGMOID  | CROSS ENTROPY |   5.0  | 0.1 |
| F-100-3  | 784  | 100  | SIGMOID | 10  | SIGMOID  | CROSS ENTROPY |   5.0  | 0.5 |
| F-100-4  | 784  | 100  | SIGMOID | 10  | SIGMOID  | SQUARED_ERROR |   0.0  | 3.0 |
| F-100-5  | 784  | 100  | SIGMOID | 10  | SIGMOID  | SQUARED_ERROR |   5.0  | 0.3 |
| F-100-6  | 784  | 100  | SIGMOID | 10  | SIGMOID  | SQUARED_ERROR |   5.0  | 3.0 |

### Training result

| Network ID  | Mini-batch size | Epochs | Iterations | Max Success Rate On Test Set, % (during all iterations) | Max Average Success Rate on Test Set, % | 
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ |
| F-30-1  | 10  | 60  | 10  | 96.44  | 95.8927  | 
| F-30-2  | 10  | 60  | 10  | 96.96  | 96.6727  |
| F-30-3  | 10  | 60  | 10  | 96.77  | 96.2227  |
| F-30-4  | 10  | 60  | 10  | 96.29  | 95.916  |
| F-30-5  | 10  | 60  | 10  | 96.25  | 95.8847  |
| F-30-6  | 10  | 60  | 10  | 95.49  | 94.814  |
| F-100-1 | 10 | 60 | 10 | 98.14 | 97.9527 |
| F-100-2 | 10 | 60 | 10 | 98.19 | 98.0027 |
| F-100-3 | 10 | 60 | 10 | 98.04 | 97.8273 |
| F-100-4 | 10 | 60 | 10 | 98.11 | 97.842 |
| F-100-5 | 10 | 60 | 10 | 97.21 | 96.9807 |
| F-100-6 | 10 | 60 | 10 | 96.65 | 96.1847 |

### Visual Data

<details><summary>F-30-1</summary>
<p>

![net_1_script_Wed-Aug-24-13-58-35-2022_Wed-Aug-24-14-20-50-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190656315-9196e6bf-6247-4601-ad02-e8d770e81e87.png)

![net_1_script_Wed-Aug-24-13-58-35-2022_Wed-Aug-24-14-20-50-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190656413-33d763c8-890f-421b-aa41-dbb8b9104c64.png)

![net_1_script_Wed-Aug-24-13-58-35-2022_Wed-Aug-24-14-20-50-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190656684-55399d5e-da8c-43ab-993b-660236ff0bcc.png)

[net_1_script_Wed-Aug-24-13-58-35-2022_Wed-Aug-24-14-20-50-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585824/net_1_script_Wed-Aug-24-13-58-35-2022_Wed-Aug-24-14-20-50-2022_report.txt)

</p>
</details>

<details><summary>F-30-2</summary>
<p>

![net_1_script_Thu-Aug-25-08-28-35-2022_Thu-Aug-25-08-50-17-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190668621-b5568be1-40f2-42bc-87d5-67473606eae9.png)

![net_1_script_Thu-Aug-25-08-28-35-2022_Thu-Aug-25-08-50-17-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190668643-412f9409-a0e1-4fc8-96e8-54e6fc803447.png)

![net_1_script_Thu-Aug-25-08-28-35-2022_Thu-Aug-25-08-50-17-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190668663-6f35a9bf-46d1-4e38-9d15-aea8584d72ee.png)

[net_1_script_Thu-Aug-25-08-28-35-2022_Thu-Aug-25-08-50-17-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585825/net_1_script_Thu-Aug-25-08-28-35-2022_Thu-Aug-25-08-50-17-2022_report.txt)

</p>
</details>

<details><summary>F-30-3</summary>
<p>

![net_1_script_Wed-Aug-24-15-25-04-2022_Wed-Aug-24-15-47-15-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190669937-92ef9af5-3c7e-48fd-9b1e-c7999dda6d40.png)

![net_1_script_Wed-Aug-24-15-25-04-2022_Wed-Aug-24-15-47-15-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190669958-d2c218dd-c9ad-4964-a081-376058fbf8dc.png)

![net_1_script_Wed-Aug-24-15-25-04-2022_Wed-Aug-24-15-47-15-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190669985-5de16ece-e723-47ac-bb3e-f3996a3086df.png)

[net_1_script_Wed-Aug-24-15-25-04-2022_Wed-Aug-24-15-47-15-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585828/net_1_script_Wed-Aug-24-15-25-04-2022_Wed-Aug-24-15-47-15-2022_report.txt)

</p>
</details>

<details><summary>F-30-4</summary>
<p>

![net_1_script_Wed-Aug-24-09-15-04-2022_Wed-Aug-24-09-37-20-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190685853-4344b7a8-9b07-4d3f-aeee-06c7c4fcbe2f.png)

![net_1_script_Wed-Aug-24-09-15-04-2022_Wed-Aug-24-09-37-20-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190685878-00f4f1bf-348c-4d03-bc83-e77519379203.png)

![net_1_script_Wed-Aug-24-09-15-04-2022_Wed-Aug-24-09-37-20-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190685899-f25fe8eb-5c40-4ae6-8c8f-514754ad4507.png)

[net_1_script_Wed-Aug-24-09-15-04-2022_Wed-Aug-24-09-37-20-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585830/net_1_script_Wed-Aug-24-09-15-04-2022_Wed-Aug-24-09-37-20-2022_report.txt)

</p>
</details>

<details><summary>F-30-5</summary>
<p>

![net_1_script_Wed-Aug-24-20-04-25-2022_Wed-Aug-24-20-26-18-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190686500-0566a689-bdb6-415e-931c-9a6038371dd0.png)

![net_1_script_Wed-Aug-24-20-04-25-2022_Wed-Aug-24-20-26-18-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190686519-373d4da0-73ac-4372-bc7d-eda89bceeb20.png)

![net_1_script_Wed-Aug-24-20-04-25-2022_Wed-Aug-24-20-26-18-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190686539-8155f569-a34b-4e08-8180-d0ab69e3f1fe.png)

[net_1_script_Wed-Aug-24-20-04-25-2022_Wed-Aug-24-20-26-18-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585831/net_1_script_Wed-Aug-24-20-04-25-2022_Wed-Aug-24-20-26-18-2022_report.txt)

</p>
</details>

<details><summary>F-30-6</summary>
<p>

![net_1_script_Wed-Aug-24-10-41-29-2022_Wed-Aug-24-11-09-17-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190686884-b8eab6ad-c53e-4d1e-b6e7-74c50776aada.png)

![net_1_script_Wed-Aug-24-10-41-29-2022_Wed-Aug-24-11-09-17-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190686895-373b153c-cc06-4c2d-86b6-63ac03ef29b0.png)

![net_1_script_Wed-Aug-24-10-41-29-2022_Wed-Aug-24-11-09-17-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190686909-3adcd4b7-9142-46ee-9aac-b8bd4dee42aa.png)

[net_1_script_Wed-Aug-24-10-41-29-2022_Wed-Aug-24-11-09-17-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585833/net_1_script_Wed-Aug-24-10-41-29-2022_Wed-Aug-24-11-09-17-2022_report.txt)

</p>
</details>

<details><summary>F-100-1</summary>
<p>

![net_2_script_Wed-Aug-24-14-20-50-2022_Wed-Aug-24-15-25-04-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190666014-be7d773b-27a0-4312-80f2-bc0a11806fec.png)

![net_2_script_Wed-Aug-24-14-20-50-2022_Wed-Aug-24-15-25-04-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190666068-6f59bc77-5841-4a23-8378-5cef0c159cdd.png)

![net_2_script_Wed-Aug-24-14-20-50-2022_Wed-Aug-24-15-25-04-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190666101-642e10cd-f700-453e-aec3-acace6dabb4c.png)

[net_2_script_Wed-Aug-24-14-20-50-2022_Wed-Aug-24-15-25-04-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585837/net_2_script_Wed-Aug-24-14-20-50-2022_Wed-Aug-24-15-25-04-2022_report.txt)

</p>
</details>

<details><summary>F-100-2</summary>
<p>

![net_2_script_Thu-Aug-25-09-51-45-2022_Thu-Aug-25-10-53-28-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190687287-d5b0c1d2-6f57-462b-8d7e-03cd1340c518.png)

![net_2_script_Thu-Aug-25-09-51-45-2022_Thu-Aug-25-10-53-28-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190687300-88829da8-0251-4913-bd3a-906d722d0daf.png)

![net_2_script_Thu-Aug-25-09-51-45-2022_Thu-Aug-25-10-53-28-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190687316-7687141b-2426-4edc-9df9-241ff5b82737.png)

[net_2_script_Thu-Aug-25-09-51-45-2022_Thu-Aug-25-10-53-28-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585838/net_2_script_Thu-Aug-25-09-51-45-2022_Thu-Aug-25-10-53-28-2022_report.txt)

</p>
</details>

<details><summary>F-100-3</summary>
<p>

![net_2_script_Thu-Aug-25-08-50-18-2022_Thu-Aug-25-09-51-45-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190687643-f7a0bfb9-2170-4cf6-9392-277016807ef5.png)

![net_2_script_Thu-Aug-25-08-50-18-2022_Thu-Aug-25-09-51-45-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190687668-735eda2a-64f5-44db-a2fd-923f5a94c3b7.png)

![net_2_script_Thu-Aug-25-08-50-18-2022_Thu-Aug-25-09-51-45-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190687685-f5c32b32-7162-4d70-ae9a-7e497b00a6b2.png)

[net_2_script_Thu-Aug-25-08-50-18-2022_Thu-Aug-25-09-51-45-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585839/net_2_script_Thu-Aug-25-08-50-18-2022_Thu-Aug-25-09-51-45-2022_report.txt)

</p>
</details>

<details><summary>F-100-4</summary>
<p>

![net_2_script_Wed-Aug-24-09-37-21-2022_Wed-Aug-24-10-41-28-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190688154-0bed845e-8f7b-48be-a9fb-b310f5c0a79f.png)

![net_2_script_Wed-Aug-24-09-37-21-2022_Wed-Aug-24-10-41-28-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190688177-ae19bd13-596e-43f5-b48e-97159763aace.png)

![net_2_script_Wed-Aug-24-09-37-21-2022_Wed-Aug-24-10-41-28-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190688193-acf1c078-ea87-4c40-8ebd-f996944cbe43.png)

[net_2_script_Wed-Aug-24-09-37-21-2022_Wed-Aug-24-10-41-28-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585840/net_2_script_Wed-Aug-24-09-37-21-2022_Wed-Aug-24-10-41-28-2022_report.txt)

</p>
</details>


<details><summary>F-100-5</summary>
<p>

![net_2_script_Wed-Aug-24-20-26-19-2022_Thu-Aug-25-08-28-33-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190688542-5afd9147-da5c-471a-8205-e65b51744592.png)

![net_2_script_Wed-Aug-24-20-26-19-2022_Thu-Aug-25-08-28-33-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190688555-9b375ad3-becf-44dd-a60a-d3492425c115.png)

![net_2_script_Wed-Aug-24-20-26-19-2022_Thu-Aug-25-08-28-33-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190688589-6a31330c-3fc3-4fe0-b267-3c5d0bac0271.png)

[net_2_script_Wed-Aug-24-20-26-19-2022_Thu-Aug-25-08-28-33-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585842/net_2_script_Wed-Aug-24-20-26-19-2022_Thu-Aug-25-08-28-33-2022_report.txt)

</p>
</details>

<details><summary>F-100-6</summary>
<p>

![net_2_script_Wed-Aug-24-11-09-17-2022_Wed-Aug-24-13-58-34-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190688869-9d249064-cca3-4d21-9081-00fbcb066d00.png)

![net_2_script_Wed-Aug-24-11-09-17-2022_Wed-Aug-24-13-58-34-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190688885-6ec00077-d438-43c0-974c-02d716212785.png)

![net_2_script_Wed-Aug-24-11-09-17-2022_Wed-Aug-24-13-58-34-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190688909-f6ee816f-769b-4f4a-8f51-e4b608bb6c1f.png)

[net_2_script_Wed-Aug-24-11-09-17-2022_Wed-Aug-24-13-58-34-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9585847/net_2_script_Wed-Aug-24-11-09-17-2022_Wed-Aug-24-13-58-34-2022_report.txt)

</p>
</details>

## 6 Layer Neural Networks (no transformations)

### Network description

| Network ID  | Neurons in the input layer | Conv. Layer 1, filter dim/out dim/activation | Pool Layer 1, window size/out dim/type | Conv. Layer 2, filter dim/out dim/activation | Pool Layer 2, window size/out dim/type | Full Layer 1, out dim/activation | Full Layer 2, out dim/activation | Regularization factor | Learning rate |
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ | ------------| ------------ | ------------ | -------------- |
| C-1 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 1.0 | 0.03 |
| C-2 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 0.1 | 0.03 |
| C-3 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MIN | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MIN | 100/SIGMOID | 10/SIGMOID | 0.1 | 0.03 |
| C-4 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/AVERAGE | 20x5x5/40x8x8/RELU | 2x2/40x4x4/AVERAGE | 100/SIGMOID | 10/SIGMOID | 0.1 | 0.03 |
| C-5 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/SIGMOID | 10/SIGMOID | 0.1 | 0.03 |


### Training result

| Network ID  | Mini-batch size | Epochs | Iterations | Max Success Rate On Test Set, % (during all iterations) | Max Average Success Rate on Test Set, % | 
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ |
| C-1  | 10  | 60  | 10  | 99.3  | 99.0493  | 
| C-2  | 10  | 60  | 10  | 99.28  | 98.9587  | 
| C-3  | 10  | 60  | 10  | 99.02  | 98.84  | 
| C-4  | 10  | 60  | 10  | 99.25  | 99.117  | 
| C-5  | 10  | 60  | 10  | 99.3  | 99.197  | 

### Visual Data

<details><summary>C-1</summary>
<p>

![net_script_Sun-Aug-28-08-29-35-2022_Sun-Aug-28-19-32-35-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190844574-7f1c1c20-5b87-4a34-af5c-5d928b0c7901.png)

![net_script_Sun-Aug-28-08-29-35-2022_Sun-Aug-28-19-32-35-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190844582-9320fe29-840a-4839-9d72-0c9ea0a5b8cb.png)

[net_script_Sun-Aug-28-08-29-35-2022_Sun-Aug-28-19-32-35-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591131/net_script_Sun-Aug-28-08-29-35-2022_Sun-Aug-28-19-32-35-2022_report.txt)

</p>
</details>

<details><summary>C-2</summary>
<p>

![net_script_Fri-Aug-26-08-58-45-2022_Sat-Aug-27-11-25-34-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190844710-947a66ef-698d-439f-9b1f-51a1db4dfae3.png)

![net_script_Fri-Aug-26-08-58-45-2022_Sat-Aug-27-11-25-34-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190844715-bdb9beb6-b080-4619-9178-311832f2edff.png)

[net_script_Fri-Aug-26-08-58-45-2022_Sat-Aug-27-11-25-34-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591141/net_script_Fri-Aug-26-08-58-45-2022_Sat-Aug-27-11-25-34-2022_report.txt)

</p>
</details>

<details><summary>C-3</summary>
<p>

![net_script_Fri-Sep-9-09-37-21-2022_Fri-Sep-9-16-07-01-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190844799-fed07558-e1fa-4230-a9cb-434e434dfc60.png)

![net_script_Fri-Sep-9-09-37-21-2022_Fri-Sep-9-16-07-01-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190844802-3dd72f87-7cc2-4a8c-aecc-b25d0e7d6a22.png)

![net_script_Fri-Sep-9-09-37-21-2022_Fri-Sep-9-16-07-01-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190844805-1a903089-16db-4eb9-8979-8c2bfcf971c3.png)

[net_script_Fri-Sep-9-09-37-21-2022_Fri-Sep-9-16-07-01-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591144/net_script_Fri-Sep-9-09-37-21-2022_Fri-Sep-9-16-07-01-2022_report.txt)

</p>
</details>

<details><summary>C-4</summary>
<p>

![net_script_Thu-Sep-8-14-39-17-2022_Fri-Sep-9-09-02-31-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190844902-708d8437-f6e7-4236-8ffb-1c3c98837025.png)

![net_script_Thu-Sep-8-14-39-17-2022_Fri-Sep-9-09-02-31-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190844907-060a8640-8dd7-4f26-a8a7-ef4b3ee4130e.png)

![net_script_Thu-Sep-8-14-39-17-2022_Fri-Sep-9-09-02-31-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190844913-50da1cd5-49fd-4782-b071-d953b373f00d.png)

[net_script_Thu-Sep-8-14-39-17-2022_Fri-Sep-9-09-02-31-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591150/net_script_Thu-Sep-8-14-39-17-2022_Fri-Sep-9-09-02-31-2022_report.txt)

</p>
</details>

<details><summary>C-5</summary>
<p>

![net_script_Thu-Sep-8-07-31-05-2022_Thu-Sep-8-14-04-40-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845025-30a34f0e-7997-4544-874f-54df84233d90.png)

![net_script_Thu-Sep-8-07-31-05-2022_Thu-Sep-8-14-04-40-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845030-d65c3a05-54ab-459c-915c-c99e0b0c5a34.png)

![net_script_Thu-Sep-8-07-31-05-2022_Thu-Sep-8-14-04-40-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845032-5ff1f387-6521-43d9-9e37-13bc2ef7e264.png)

[net_script_Thu-Sep-8-07-31-05-2022_Thu-Sep-8-14-04-40-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591158/net_script_Thu-Sep-8-07-31-05-2022_Thu-Sep-8-14-04-40-2022_report.txt)

</p>
</details>

## 6 Layer Neural Networks (with transformations)

### Network description

| Network ID  | Neurons in the input layer | Conv. Layer 1, filter dim/out dim/activation | Pool Layer 1, window size/out dim/type | Conv. Layer 2, filter dim/out dim/activation | Pool Layer 2, window size/out dim/type | Full Layer 1, out dim/activation | Full Layer 2, out dim/activation | Regularization factor | Learning rate |
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ | ------------| ------------ | ------------ | -------------- |
| CT-1 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/SIGMOID | 10/SIGMOID | 1.0 | 0.03 |
| CT-2 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/SIGMOID | 10/SIGMOID | 1.0 | 0.03 |
| CT-3 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 1.0 | 0.03 |
| CT-4 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 1.0 | 0.006 |
| CT-5 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 1.0 | 0.006 |
| CT-6 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 3.0 | 0.006 |
| CT-7 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 3.0 | 0.006 |
| CT-8 | 28x28 | 1x5x5/20x24x24/RELU | 2x2/20x12x12/MAX | 20x5x5/40x8x8/RELU | 2x2/40x4x4/MAX | 100/RELU | 10/SOFTMAX | 5.0 | 0.002 |

### Transformation
| Network ID  | Transform 1, rot./trans. | Transform 2, rot./trans. | Transform 3, rot./trans. | Transform 4, rot./trans. | 
| ------------- | ------------- | --------- | ------------ | ----------- |
| CT-1  | 0.0/(1.0, 1.0)  | 0.0/(1.0, -1.0)  | 0.0/(-1.0, -1.0)  | 0.0/(-1.0, 1.0)  | 
| CT-2  | 0.0/(2.0, 2.0)  | 0.0/(2.0, -2.0)  | 0.0/(-2.0, -2.0)  | 0.0/(-2.0, 2.0)  | 
| CT-3  | 0.0/(1.0, 0.0)  | 0.0/(-1.0, 0.0)  | 0.0/(0.0, 1.0)  | 0.0/(0.0, -1.0)  | 
| CT-4  | 0.0/(1.0, 0.0)  | 0.0/(-1.0, 0.0)  | 0.0/(0.0, 1.0)  | 0.0/(0.0, -1.0)  | 
| CT-5  | 0.17/(1.0, -1.0)  | -0.17/(1.0, -1.0)  | 0.17/(-1.0, -1.0)  | -0.17/(-1.0, -1.0)  | 
| CT-6  | 0.0/(1.0, 1.0)  | 0.0/(-1.0, -1.0)  | 0.0/(-1.0, 1.0)  | 0.0/(1.0, -1.0)  | 
| CT-7  | 0.0/(1.0, 0.0)  | 0.0/(-1.0, 0.0)  | 0.0/(0.0, 1.0)  | 0.0/(0.0, -1.0)  | 
| CT-8  | 0.0/(1.0, 1.0)  | 0.0/(-1.0, -1.0)  | 0.0/(-1.0, 1.0)  | 0.0/(1.0, -1.0)  | 


### Training result

| Network ID  | Mini-batch size | Epochs | Iterations | Max Success Rate On Test Set, % (during all iterations) | Max Average Success Rate on Test Set, % | 
| ------------- | ------------- | --------- | ------------ | ----------- | ------------ |
| CT-1  | 10  | 60  | 10  | 99.58  | 99.494  | 
| CT-2  | 10  | 60  | 10  | 99.6  | 99.459  | 
| CT-3  | 10  | 60  | 5  | 99.35  | 99.224  | 
| CT-4  | 10  | 60  | 5  | 99.42  | 99.33  | 
| CT-5  | 10  | 60  | 5  | 99.48  | 99.304  | 
| CT-6  | 10  | 60  | 5  | 99.47  | 99.396  | 
| CT-7  | 10  | 60  | 5  | 99.48  | 99.39  | 
| CT-8  | 10  | 60  | 5  | 99.44  | 99.296  | 


### Visual Data

<details><summary>CT-1</summary>
<p>

![net_script_Fri-Sep-9-19-50-49-2022_Mon-Sep-12-08-56-32-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845174-a114078b-dd05-4a91-aa19-0c1f756b54c8.png)

![net_script_Fri-Sep-9-19-50-49-2022_Mon-Sep-12-08-56-32-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845176-b0f1ab3a-a76a-44d6-ad5a-dbee51f6396a.png)

![net_script_Fri-Sep-9-19-50-49-2022_Mon-Sep-12-08-56-32-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845179-cc510da7-8372-4b03-bb43-8c815daaf822.png)

[net_script_Fri-Sep-9-19-50-49-2022_Mon-Sep-12-08-56-32-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591165/net_script_Fri-Sep-9-19-50-49-2022_Mon-Sep-12-08-56-32-2022_report.txt)

</p>
</details>


<details><summary>CT-2</summary>
<p>

![net_script_Wed-Sep-14-08-49-36-2022_Fri-Sep-16-10-55-38-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845258-0ad58d63-bebd-45fe-a388-4647d231bc61.png)

![net_script_Wed-Sep-14-08-49-36-2022_Fri-Sep-16-10-55-38-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845262-decc1d28-056e-42de-bdd3-ee8460f94d7e.png)

![net_script_Wed-Sep-14-08-49-36-2022_Fri-Sep-16-10-55-38-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845270-e49ca0e1-0e49-49c0-a873-d15faa2bf11e.png)

[net_script_Wed-Sep-14-08-49-36-2022_Fri-Sep-16-10-55-38-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591172/net_script_Wed-Sep-14-08-49-36-2022_Fri-Sep-16-10-55-38-2022_report.txt)

</p>
</details>

<details><summary>CT-3</summary>
<p>

![net_script_Mon-Aug-29-07-54-44-2022_Tue-Aug-30-10-19-23-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845442-8d0c777a-87e8-4a70-9d53-e93377da909f.png)

![net_script_Mon-Aug-29-07-54-44-2022_Tue-Aug-30-10-19-23-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845444-d1fc22a2-d3e2-4885-95f2-f6fd34270ce8.png)

[net_script_Mon-Aug-29-07-54-44-2022_Tue-Aug-30-10-19-23-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591180/net_script_Mon-Aug-29-07-54-44-2022_Tue-Aug-30-10-19-23-2022_report.txt)

</p>
</details>

<details><summary>CT-4</summary>
<p>

![net_script_Tue-Aug-30-10-55-43-2022_Wed-Aug-31-15-53-05-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845554-54292b4c-c142-442a-9656-498044eb6871.png)

![net_script_Tue-Aug-30-10-55-43-2022_Wed-Aug-31-15-53-05-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845556-79d08973-e7f5-4d82-8654-a985e9d82ee1.png)

![net_script_Tue-Aug-30-10-55-43-2022_Wed-Aug-31-15-53-05-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845557-a37d5615-588f-424b-b429-ea4023fc23c7.png)

[net_script_Tue-Aug-30-10-55-43-2022_Wed-Aug-31-15-53-05-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591182/net_script_Tue-Aug-30-10-55-43-2022_Wed-Aug-31-15-53-05-2022_report.txt)

</p>
</details>

<details><summary>CT-5</summary>
<p>

![net_script_Sun-Sep-4-11-59-40-2022_Mon-Sep-5-14-10-59-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845632-8392975e-58b2-4e3d-8298-f37eb5cc654c.png)

![net_script_Sun-Sep-4-11-59-40-2022_Mon-Sep-5-14-10-59-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845642-b04c8de9-c9eb-4899-8878-f1380dfdd894.png)

![net_script_Sun-Sep-4-11-59-40-2022_Mon-Sep-5-14-10-59-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845650-b171d3b3-9b12-472e-b898-4854d472dbdd.png)

[net_script_Sun-Sep-4-11-59-40-2022_Mon-Sep-5-14-10-59-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591185/net_script_Sun-Sep-4-11-59-40-2022_Mon-Sep-5-14-10-59-2022_report.txt)

</p>
</details>

<details><summary>CT-6</summary>
<p>

![net_script_Thu-Sep-1-18-03-31-2022_Fri-Sep-2-18-24-34-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845797-6bbc2a89-d9f8-43a1-beaa-43b329e66953.png)

![net_script_Thu-Sep-1-18-03-31-2022_Fri-Sep-2-18-24-34-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845800-72b41001-993a-4336-8101-010d8f9d4ede.png)

![net_script_Thu-Sep-1-18-03-31-2022_Fri-Sep-2-18-24-34-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845802-bb60e2e5-856e-4ba0-9a85-6e6dcbf67ac7.png)

[net_script_Thu-Sep-1-18-03-31-2022_Fri-Sep-2-18-24-34-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591194/net_script_Thu-Sep-1-18-03-31-2022_Fri-Sep-2-18-24-34-2022_report.txt)

</p>
</details>

<details><summary>CT-7</summary>
<p>

![net_script_Wed-Aug-31-16-15-25-2022_Thu-Sep-1-17-48-05-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845892-f53d2d05-a39e-4a9d-a149-cdc3dc803788.png)

![net_script_Wed-Aug-31-16-15-25-2022_Thu-Sep-1-17-48-05-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845898-bc60fbc7-9bf0-4a5c-8f11-6258b2e99060.png)

![net_script_Wed-Aug-31-16-15-25-2022_Thu-Sep-1-17-48-05-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845900-19a6d0c1-e416-4c53-90ab-72c2ed0e42ec.png)

[net_script_Wed-Aug-31-16-15-25-2022_Thu-Sep-1-17-48-05-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591199/net_script_Wed-Aug-31-16-15-25-2022_Thu-Sep-1-17-48-05-2022_report.txt)

</p>
</details>


<details><summary>CT-8</summary>
<p>

![net_script_Fri-Sep-2-19-17-38-2022_Sun-Sep-4-11-47-38-2022_report Cost function value](https://user-images.githubusercontent.com/4552159/190845987-fd6afcf2-a25e-401e-9a7c-7ee50902868e.png)

![net_script_Fri-Sep-2-19-17-38-2022_Sun-Sep-4-11-47-38-2022_report Success rate on the test data set](https://user-images.githubusercontent.com/4552159/190845988-aae7b80c-13a1-4c9c-940d-da3d2125c68d.png)

![net_script_Fri-Sep-2-19-17-38-2022_Sun-Sep-4-11-47-38-2022_report Success rate on the training data set](https://user-images.githubusercontent.com/4552159/190845990-4340306a-3a4e-414a-86be-e07e395b77db.png)

[net_script_Fri-Sep-2-19-17-38-2022_Sun-Sep-4-11-47-38-2022_report.txt](https://github.com/dragunovdenis/DeepLearning/files/9591201/net_script_Fri-Sep-2-19-17-38-2022_Sun-Sep-4-11-47-38-2022_report.txt)

</p>
</details>
