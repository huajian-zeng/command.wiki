# Steps
- Reading the Dataset

- Defining the Model  
给input feature dimension 和 output feature dimension

- Initializing Model Parameters (normally predefine in deep learning framework)

- Defining the Loss Function  
e.g. MSE

- Defining the Optimization Algorithm  
e.g. Stochastic gradient descent(随机梯度下降)

- Training
1. Generate predictions by calling net(X) and calculate the loss l (the forward propagation).
通过调用net(X)生成预测并计算损失l（前向传播）。
2. Calculate gradients by running the backpropagation.
通过进行反向传播来计算梯度。
3. Update the model parameters by invoking our optimizer.
通过调用优化器来更新模型参数。

- calculate loss for each epoch